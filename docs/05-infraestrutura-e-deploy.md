# 05 · Infraestrutura e deploy

Retrato de novembro de 2026. Tudo roda na AWS, numa conta dedicada à área de dados, em us-west-2.

## Serviços e configuração

| Serviço | Uso | Configuração relevante |
|---|---|---|
| **Aurora PostgreSQL** | banco operacional único | motor 18.4; writer `db.r7g.large`; réplica Serverless v2 de 0,5 a 16 ACU com prioridade de promoção 2; armazenamento I/O-Optimized desde novembro de 2026; sem acesso público; autenticação IAM; agendamento fora do banco |
| **Aurora Serverless v2 (ensaio)** | clone de produção para ensaiar migration antes do merge | restaurado toda madrugada; de 0 a 4 ACU com pausa automática em 5 minutos sem conexão; grupo de parâmetros próprio, sem replicação lógica, para conseguir pausar de verdade |
| **Lambda (Python)** | cerca de 65 funções | as que tocam o banco ficam na VPC; receptores e dispatcher de WhatsApp ficam fora, para cold start mínimo; teto de 900 s nos jobs; retentativa assíncrona explícita (0 ou 1) nos jobs agendados; logs com retenção de 90 dias |
| **ECS Fargate** | envio de e-mail em massa e runner de migration | tarefa assíncrona para disparos acima de ~30 mil destinatários; o runner aplica migration longa sem o teto de 15 minutos da Lambda (até 30 minutos por arquivo) |
| **API Gateway HTTP API** | portas de evento, formulário e API do painel | sempre atrás da CloudFront |
| **CloudFront + AWS WAF** | borda de tudo que é público | regra de limite de taxa por IP; regras gerenciadas (common rule set, known bad inputs, reputação de IP); cabeçalho secreto de origem conferido pela função; CSP e HSTS no painel |
| **SQS** | filas de cada trilho de evento, fila de retorno de envio, filas FIFO de campanha | DLQ por destino com `maxReceiveCount` 3; consumidores em lote (ex.: lote de 100 numa janela de 5 s, concorrência máxima 10 no trilho de analytics) |
| **SNS** | eventos do SES e alertas | assinado pelas filas de retorno |
| **Kinesis Data Firehose** | histórico de eventos de analytics e do SES em S3 | Parquet com partição hive |
| **EventBridge (regras e Scheduler)** | todo job agendado e todo disparo em massa | cerca de 60 agendas no grupo padrão do Scheduler; cada agenda tem alarme de entrega |
| **Step Functions** | atribuição orientada a dados em três etapas | uma invocação por etapa, uma nova tentativa após pausa, alarme se falhar de novo; custo desprezível |
| **Amazon SES** | e-mail de marketing, transacional e recebimento de respostas | IPs dedicados, configuration sets por rota, regra de recebimento que grava a mensagem crua em S3 e invoca a função de entrada |
| **S3** | painel, assets e bundles de formulário, listas de campanha, exportações e importações do warehouse, arquivo de DLQ, mensagens recebidas | acesso da CloudFront por Origin Access Control |
| **Cognito** | login do painel | pool próprio; MFA; login com Google do Workspace corporativo; guarda que recusa cadastro fora do domínio; gatilho de migração de usuário |
| **Secrets Manager e SSM Parameter Store** | segredos de HMAC por porta e credenciais de terceiros | um segredo por porta; cache de 5 minutos na função, para rotacionar sem novo deploy |
| **CloudWatch** | logs, métricas, alarmes, filtros de métrica sobre log | ver [07 · Observabilidade](07-observabilidade-e-operacao.md) |
| **Amazon Inspector** | varredura de vulnerabilidade | só nas 8 funções expostas à internet; as demais são excluídas por tag |
| **ECR** | imagens do runner de migration e do sender de e-mail | scan on push desligado para não ser cobrado a cada push |
| **Route 53 e ACM** | zona do domínio do painel e certificados | certificado da CloudFront em us-east-1, por exigência do serviço |

## Rede

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
    internet["Internet"] --> cf["CloudFront + WAF"]
    cf --> api["API Gateway HTTP API"]
    api --> fora["Funções fora da VPC: receptores"]
    api --> dentro["Funções na VPC: painel, formulário, rotas autenticadas"]
    fora --> sqs[["SQS"]]
    sqs --> dentro
    subgraph vpc["VPC privada em duas zonas de disponibilidade   "]
        dentro
        ecs["Fargate"]
        aur[("Aurora: writer na zona a, réplica na zona b")]
    end
    dentro --> aur
    ecs --> aur
    dentro -->|"NAT, quando a função chama API externa"| apiext["APIs externas"]

    class internet canal
    class cf seg
    class api,sqs infra
    class fora,dentro,ecs app
    class aur dados
    class apiext ext
    style vpc fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef infra fill:#E2E8F0,stroke:#475569,color:#0F172A,stroke-width:1.5px
    classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
    classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
```

- O banco não tem endpoint público. Leitura humana para medição passa por uma função que aceita só consultas de uma
  allowlist versionada, nunca SQL livre.
- Funções que precisam falar com API externa e com o banco (públicos de anúncio, conversões) saem por NAT.

## Infraestrutura como código

A infraestrutura é descrita por **scripts idempotentes** em Bash e Python (AWS CLI e boto3), versionados no
repositório: cerca de 100 arquivos em `infra/`, mais o `deploy.sh` de cada função. Não há Terraform. O que compensa
essa escolha:

- **todo script tem modo de simulação** (mostra o que faria) e só aplica com uma variável explícita;
- **a conta e a região de cada recurso moram num único arquivo de mapeamento**. Um teste reprova qualquer `deploy.sh`
  que escreva número de conta. Isso transformou a migração de conta de "editar 48 linhas em 36 scripts e 7 workflows"
  em uma linha revisada por recurso;
- **o `deploy.sh` é testado como texto**: timeout, memória, agenda, retentativa, alarmes e variáveis de ambiente
  críticas têm teste próprio, e o CI reprova mudança de carga sem a conta do pico;
- **tags padronizadas** (`Application`, `Workload`, `Component` e gravidade de alarme) são aplicadas a cada deploy, o
  que dá custo por aplicação no Cost Explorer.

## CI/CD

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
    pr["Pull request"] --> ci["CI: front, Python, migrations, SDD, actionlint"]
    ci --> fila["Fila de merge: reteste sobre a main, ensaio no clone, sonda de lock"]
    fila --> main["main"]
    main --> cd["CD"]
    cd --> mig["① Migrations"]
    mig --> lam["② Lambdas"]
    mig --> far["② Fargate"]
    cd --> front["Front"]
    cd --> forms["Script de formulário"]
    lam --> tag["Tag do commit publicado"]
    tag --> ponta["Garante que a ponta da main tem CD"]

    class pr canal
    class ci,fila seg
    class main destaque
    class cd,tag,ponta infra
    class mig dados
    class lam,far,front,forms app
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef infra fill:#E2E8F0,stroke:#475569,color:#0F172A,stroke-width:1.5px
    classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

- **GitHub Actions com OIDC**: nenhuma chave fixa da AWS no GitHub. A permissão de deploy é condicionada a tags dos
  recursos; nenhuma senha de banco sai da AWS (o runner de migration usa autenticação IAM dentro da VPC).
- **Migration primeiro.** Em setembro de 2026 o CD publicou um consumidor que citava uma coluna antes de ela existir e
  parou a ingestão. Desde então o job de Lambdas depende do de migrations.
- **Deploy por diferença**: o CD publica só o que mudou desde a última tag de deploy, e um job final dispara um novo
  CD se a ponta da `main` ficou sem publicação (o GitHub guarda um único run pendente por grupo de concorrência e
  cancela os demais sem aviso).
- **Fila de merge**: reteste das PRs abertas quando a `main` muda; ensaio da migration num clone de produção;
  pergunta, só lendo, quem segura as tabelas que a migration vai travar; um aviso na PR quando a fila a tira.
- **Checkpoint noturno do replay**: toda noite o CI reconstrói o banco a partir de toda a história de migrations, prova o
  resultado e guarda o checkpoint, para o replay da PR partir dele.
- **Rollback**: Lambda volta apontando o alias para a versão numerada anterior; Fargate volta para a revisão anterior
  da task definition; o front volta reconstruindo a partir da tag `deploy/<data>-<commit>` que o CD grava só depois
  de um deploy bem-sucedido (por isso não há GitHub Release: seria cerimônia sobre um rollback que já existe). Migration
  não volta (é imutável): corrige-se com outra migration, por expand/contract.

## Ambientes

| Ambiente | Para quê |
|---|---|
| Produção | tudo |
| Clone de ensaio | Aurora Serverless restaurado de produção toda madrugada; a fila de merge aplica a migration da PR nele antes de entrar na `main` |
| PostgreSQL efêmero no CI | reconstrói o banco inteiro a partir das migrations (o "replay da história") e roda os gates de schema |
| Desenvolvimento local | o front roda local contra as APIs de produção com JWT do Cognito |

## Migração de conta (outubro de 2026)

O Zé Spot foi movido para uma conta AWS dedicada à área de dados, junto com os outros projetos do time. O desenho:

- o banco foi por **snapshot**, numa janela de corte combinada;
- as funções foram recriadas por frentes, com as agendas religadas e as da conta antiga zeradas;
- um **pool novo do Cognito com gatilho de migração de usuário**: cada pessoa migrou no próprio primeiro login, sem
  reset de senha;
- a borda (CloudFront) passou de conta por alias, um subdomínio de cada vez, pela ponte de um certificado coringa;
- as filas e o writer da conta antiga foram drenados para a nova antes do desligamento.

## Otimização de custo

O custo de infraestrutura ficou **bem abaixo da média de mercado** para uma ferramenta desse tipo. O Aurora
(instâncias, armazenamento e I/O) concentra a maior parte; Lambda, API Gateway, SQS, WAF, logs e o painel estático em
S3 + CloudFront pesam pouco. As alavancas:

| Técnica | Efeito |
|---|---|
| Serverless por padrão (Lambda, SQS, API Gateway) | paga-se por chamada; consumidores em lote reduzem invocações |
| Armazenamento I/O-Optimized no Aurora | o I/O deixa de ser cobrado por operação |
| Réplica Serverless v2 de 0,5 a 16 ACU | leitura das telas fora do writer, escalando pela própria carga e descendo ao mínimo |
| Clone de ensaio com grupo de parâmetros próprio | o clone passou a pausar de fato |
| Menos log nas portas de maior tráfego | caminho feliz só loga sob uma variável ligada |
| Tags padronizadas a cada deploy | custo por aplicação no Cost Explorer |

As mudanças de novembro de 2026 saíram de uma revisão de custo e capacidade; o raciocínio está em
[09 · Decisões](09-decisoes-e-aprendizados.md).
