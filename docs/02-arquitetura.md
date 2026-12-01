# 02 · Arquitetura

Retrato de novembro de 2026. Os nomes de componente abaixo são funcionais; os nomes reais de função, fila e bucket
ficam fora deste documento.

## Visão de contexto

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
    subgraph emissores["Emissores   "]
        lp["Landing pages e blog"]
        ck["Checkout e área do aluno"]
        prod["Produto (LMS)"]
        bot["Bots de atendimento"]
    end
    subgraph zs["Zé Spot (AWS)   "]
        portas["Portas de evento e de formulário"]
        core["Aurora PostgreSQL: fonte da verdade operacional"]
        motor["Motor de workflows"]
        envio["Disparo de e-mail e WhatsApp"]
        painel["Painel web"]
    end
    dw[("Snowflake: data warehouse")]
    ads["Plataformas de anúncio"]
    ses["Amazon SES"]
    wa["Gateway de WhatsApp de mercado e DescoFlow"]
    equipe["Times internos"]

    lp --> portas
    ck --> portas
    prod --> portas
    bot --> portas
    portas --> core
    core --> motor
    motor --> envio
    envio --> ses
    envio --> wa
    core <--> dw
    core --> ads
    equipe --> painel
    painel --> core

    class lp,ck,prod,bot,equipe canal
    class portas,motor,envio,painel app
    class core destaque
    class dw dados
    class ads,ses,wa ext
    style emissores fill:#F0F9FF,stroke:#0284C7,stroke-width:1.5px,color:#0C4A6E
    style zs fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

Quatro fatos organizam tudo:

1. **O Aurora é a fonte da verdade operacional; o Snowflake é o warehouse.** Os dois trocam dado nas duas direções,
   por S3, em janelas de madrugada. Regra: "o Aurora exporta o cru, o Snowflake enriquece".
2. **Toda porta de evento é assíncrona e responde 202**: borda → receptor → fila → consumidor → banco. O status da
   resposta não confirma escrita, de propósito, para a resposta não virar oráculo para quem testa a porta.
3. **Agendamento não mora no banco.** Não há `pg_cron`: todo job é EventBridge (regra ou Scheduler) → Lambda, e a
   lógica pesada fica numa função do banco ("Lambda burra + função no Aurora").
4. **Nada nasce sem especificação e sem teste que falhou antes**, cobrado por gates no CI (ver
   [08 · Qualidade e engenharia](08-qualidade-e-engenharia.md)).

## Componentes

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart TB
    subgraph borda["Borda   "]
        cf["CloudFront + WAF"]
        apigw["API Gateway HTTP API"]
    end
    subgraph ingest["Ingestão de eventos   "]
        rec["Receptor: valida, aplica allowlist e honeypot, enfileira"]
        q1[["Fila de pagamento"]]
        q2[["Fila de analytics web"]]
        q3[["Fila de produto"]]
        c1["Consumidor de pagamento"]
        c2["Consumidor de analytics"]
        c3["Consumidor de produto"]
        dlq[["DLQs por destino"]]
        fh["Firehose: histórico em S3"]
    end
    subgraph banco["Aurora PostgreSQL   "]
        w[("Writer")]
        r[("Réplica Serverless v2")]
        bus["Barramento de eventos"]
    end
    subgraph proc["Processamento   "]
        eng["Motor de workflows"]
        jobs["Jobs agendados: sync, fechamento, costura, cache"]
        sfn["Step Functions: atribuição em etapas"]
    end
    subgraph saida["Saída   "]
        disp_mail["Envio de e-mail: Lambda e Fargate"]
        disp_wa["Dispatcher de WhatsApp"]
        conv["Envio de conversões às plataformas de anúncio"]
        exp["Exportações para o warehouse"]
    end
    admin["API administrativa do painel"]
    spa["Painel React (S3 + CloudFront)"]

    cf --> apigw --> rec
    rec --> q1 --> c1
    rec --> q2 --> c2
    rec --> q3 --> c3
    c1 --> w
    c2 --> w
    c3 --> w
    c2 --> fh
    q1 -.-> dlq
    q2 -.-> dlq
    w --> bus --> eng
    eng --> disp_mail
    eng --> disp_wa
    jobs --> w
    sfn --> w
    w --> conv
    w --> exp
    spa --> cf
    cf --> admin
    admin --> r
    admin --> w

    class cf seg
    class apigw,q1,q2,q3,dlq,fh infra
    class rec,c1,c2,c3,jobs,sfn,disp_mail,disp_wa,conv,exp,admin,spa app
    class w,r,bus dados
    class eng destaque
    style borda fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A
    style ingest fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A
    style banco fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    style proc fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
    style saida fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef infra fill:#E2E8F0,stroke:#475569,color:#0F172A,stroke-width:1.5px
    classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

| Camada | Componente | Papel |
|---|---|---|
| Borda | CloudFront + WAF na frente das APIs HTTP | domínio próprio, regra de taxa por IP, regras gerenciadas, cabeçalho secreto de origem que a função confere |
| Ingestão | Receptor de eventos | valida a forma, aplica allowlist de nomes de evento e honeypot, calcula o hash diário de quem recusou medição, enfileira; **não conecta no banco** |
| Ingestão | Três trilhos (pagamento, analytics web, produto) | fila e consumidor próprios por trilho, para que o volume de um não atrase o outro |
| Ingestão | Consumidores em lote | drenam até centenas de mensagens por janela, gravam no Aurora com autenticação IAM, concorrência máxima configurada por trilho |
| Banco | Writer + réplica | writer para escrita e jobs; réplica Serverless v2 para as telas |
| Banco | Barramento de eventos | tabela gravada na mesma transação do evento de negócio; é ela que acorda as réguas |
| Processamento | Motor de workflows | lê o barramento, avalia critérios de entrada e saída, executa o próximo nó de cada contato |
| Processamento | Jobs agendados | sync de contatos, alunos, bookings e lead score vindos da plataforma de dados; fechamentos diários; renovação do cache de analytics; costura de identidade |
| Saída | Envio de e-mail | Lambda para volume normal, tarefa Fargate para disparos acima de ~30 mil destinatários |
| Saída | Dispatcher de WhatsApp | monta o payload por contato e posta no gateway da plataforma do template |
| Saída | Conversões server-side | envia venda paga, lead e entrada no checkout às APIs de conversão das plataformas de anúncio |
| Painel | SPA React + API administrativa | o front consome uma API única, autenticada por JWT do Cognito |

## Fluxos principais

### Evento de site ou de checkout

```mermaid
sequenceDiagram
    autonumber
    box rgb(224,242,254) Cliente
        participant B as Navegador
    end
    box rgb(220,252,231) Borda e ingestão
        participant E as Borda (CloudFront e API)
        participant R as Receptor
        participant Q as Fila do trilho
        participant C as Consumidor
    end
    box rgb(254,243,199) Banco
        participant A as Aurora
    end
    B->>E: POST do evento
    E->>R: repassa
    R->>R: allowlist, honeypot e consentimento
    R->>Q: enfileira
    R-->>B: 202 em cerca de 50 ms
    Q->>C: lote
    C->>A: grava o evento e, se alguma régua escuta, o barramento
```

- O navegador pode afirmar **intenção** (vi a tela, cliquei, apliquei cupom). Só o backend afirma que **dinheiro mudou
  de mãos**: a porta de pagamento exige assinatura HMAC e as portas anônimas aceitam só a lista de eventos do catálogo.
- Evento de navegação **nunca** acorda régua. Uma chave de alto volume sem filtro já levou o p95 do motor de 1 s para
  243 s; desde então o barramento só recebe o que alguma régua escuta.

### Régua (workflow)

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
    ev["Evento de negócio gravado"] --> bus["Barramento"]
    bus --> idx["Índice de gatilhos ativos, com filtro por chave"]
    idx --> aval["Avalia critério de entrada do contato"]
    aval -->|"entra"| enr["Inscrição no workflow"]
    enr --> no["Nó: e-mail, WhatsApp, espera, condição, propriedade"]
    no --> saida["Critério de saída ou fim"]

    class ev,bus dados
    class idx,aval,no,saida app
    class enr destaque
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

O índice de gatilhos devolve, por workflow ativo, as chaves de evento e o filtro de cada uma. Condição negativa
("não ocorreu") filtra na avaliação e não entra no índice. O filtro é aplicado antes da avaliação; sem isso, todo
disparo de e-mail acordava toda régua que escutava "e-mail entregue".

```mermaid
sequenceDiagram
    autonumber
    box rgb(254,243,199) Banco
        participant A as Aurora (barramento)
    end
    box rgb(220,252,231) Zé Spot
        participant M as Motor de workflows
        participant D as Dispatcher (e-mail ou WhatsApp)
        participant Q as Fila de retorno
    end
    box rgb(245,245,244) Provedor
        participant P as Provedor (SES ou gateway)
    end
    M->>A: lê eventos novos e o índice de gatilhos ativos
    M->>A: avalia o critério de entrada do contato
    M->>A: grava a inscrição e o passo do contato
    M->>D: invoca ou enfileira o envio do nó
    D->>P: envia a mensagem
    D->>Q: evento de envio
    Q->>A: grava o envio e o progresso da campanha
    P-->>A: entrega, abertura, clique e status voltam como eventos
```

### Campanha em massa

A base sai do Snowflake (ou de um segmento materializado no Aurora), passa pela sanitização contra a deny list e vira
CSV no S3. Um agendamento do EventBridge Scheduler entrega os lotes a uma fila FIFO, e o dispatcher envia. O evento de
envio volta ao Aurora por uma fila; entrega, abertura e clique voltam pelos eventos do SES.

```mermaid
sequenceDiagram
    autonumber
    box rgb(224,242,254) Operação
        participant O as Operador de CRM
    end
    box rgb(254,243,199) Público
        participant W as Warehouse ou segmento
        participant S as Sanitização (deny list)
        participant B as S3 (listas)
    end
    box rgb(220,252,231) Disparo
        participant E as EventBridge Scheduler
        participant F as Fila FIFO
        participant X as Envio (Lambda ou Fargate)
    end
    O->>W: define o público
    W->>S: base candidata
    S->>B: base limpa em CSV
    O->>E: agenda o disparo em lotes
    E->>F: entrega cada lote na hora marcada
    F->>X: consome
    X->>X: envia e registra o progresso
```

### Formulário público

O script de formulário é servido pela CDN, com um bundle por formulário gerado a cada edição no painel. O envio passa
pelo WAF, pela função de submissão (rate limit, honeypot, whitelist de campos, sanitização, log forense) e grava a
submissão, o consentimento e a primeira aresta do grafo de identidade.

```mermaid
sequenceDiagram
    autonumber
    box rgb(224,242,254) Página
        participant L as Landing page
        participant C as CDN (script e bundle do formulário)
    end
    box rgb(254,226,226) Borda e função
        participant W as CloudFront e WAF
        participant S as Função de submissão
    end
    box rgb(254,243,199) Banco
        participant A as Aurora
    end
    L->>C: carrega o script e o bundle daquele formulário
    L->>W: envia o formulário
    W->>W: limite de taxa por IP e regras gerenciadas
    W->>S: repassa com o cabeçalho secreto de origem
    S->>S: honeypot, whitelist de campos, sanitização
    S->>A: submissão, consentimento, contato e identidade
    S-->>L: resposta com sinal de sucesso para a página
```

### Ida e volta com o warehouse

| Direção | O que passa | Quando |
|---|---|---|
| Snowflake → Aurora | contatos de marketing, alunos, bookings, metas, lead score | uma vez por dia, de madrugada, por arquivo no S3 |
| Aurora → Snowflake | submissões de formulário, opt-outs, supressões, eventos | delta por watermark, CSV compactado no S3, tarefa de ingestão do lado do Snowflake |
| Airflow → Aurora | investimento de mídia por hora e reconciliação diária | de hora em hora e uma vez por dia, por rota autenticada |

## Implantação

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart TB
    subgraph gh["GitHub   "]
        repo["Repositório privado"]
        actions["GitHub Actions: CI, fila de merge, CD"]
    end
    subgraph conta["Conta AWS dedicada à área de dados (us-west-2)   "]
        subgraph global["Serviços de borda   "]
            cfp["CloudFront do painel"]
            cfa["CloudFront das APIs e formulários + WAF"]
            r53["Route 53 e ACM"]
        end
        subgraph publico["Fora da VPC   "]
            recp["Receptores de evento"]
            dispwa["Dispatcher de WhatsApp"]
            s3["Buckets S3: painel, assets, listas, exportações, histórico"]
            cog["Cognito"]
        end
        subgraph vpc["VPC privada, subnets em duas zonas   "]
            lam["Lambdas com acesso ao banco"]
            ecs["ECS Fargate: envio em massa e runner de migration"]
            aur[("Aurora PostgreSQL 18: writer + réplica")]
        end
        filas[["SQS, SNS, Firehose"]]
        agenda["EventBridge e Step Functions"]
        obsv["CloudWatch, Inspector"]
        segr["Secrets Manager e SSM"]
    end
    dw[("Snowflake")]

    repo --> actions
    actions -->|"OIDC, sem chave fixa"| lam
    actions -->|"OIDC"| s3
    actions -->|"OIDC"| ecs
    cfp --> s3
    cfa --> recp
    cfa --> lam
    recp --> filas --> lam
    lam --> aur
    ecs --> aur
    agenda --> lam
    lam --> segr
    lam --> obsv
    s3 <--> dw

    class repo,actions,cfp,r53,filas,agenda infra
    class cfa,cog,segr seg
    class recp,dispwa,lam,ecs app
    class s3,aur,dw dados
    class obsv obs
    style gh fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A
    style conta fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A
    style global fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A
    style publico fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
    style vpc fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef infra fill:#E2E8F0,stroke:#475569,color:#0F172A,stroke-width:1.5px
    classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
    classDef obs fill:#CCFBF1,stroke:#0D9488,color:#134E4A,stroke-width:1.5px
```

| Aspecto | Configuração |
|---|---|
| Região | tudo em us-west-2 desde a migração de conta; antes, o envio de e-mail morava em outra região por causa dos IPs dedicados do SES |
| Rede | banco sem acesso público, em subnets privadas; Lambdas que tocam o banco dentro da VPC; receptores e dispatcher de WhatsApp fora dela |
| Deploy de Lambda | pacote `.zip` publicado pelo CD, com o `deploy.sh` de cada função versionado |
| Deploy de front | build do Vite enviado ao S3 e invalidação da CloudFront |
| Deploy de migration | runner de migration dentro da VPC, como tarefa ECS (ou Lambda), invocado pelo CD por OIDC |
| Ambientes | produção; um clone Aurora Serverless de ensaio renovado toda madrugada; um PostgreSQL local no CI que reconstrói o banco a partir das migrations |

## Decisões estruturais

| Decisão | Por quê |
|---|---|
| Aurora como fonte da verdade near-real-time, Snowflake como warehouse | régua e painel intradiário precisam de dado em minutos; consulta interativa direto no warehouse sai cara |
| Resposta 202 sempre | a porta nunca vira gargalo nem oráculo; a prova de escrita é a releitura no banco |
| Receptor fora da VPC e sem banco | cold start mínimo e nenhuma conexão por request; o banco só vê lotes |
| Três trilhos de ingestão | isolar vazão: um pico de page view não atrasa evento de pagamento |
| Uma tabela por evento, no schema `events` | índice, partição e catálogo por evento; um gate reprova tabela fora do padrão |
| "Lambda burra + função no Aurora" | a regra fica testável no banco (replay das migrations) e a Lambda só agenda e loga |
| Dispatcher de WhatsApp fora da VPC | cold start zero e saída direta para o gateway; o evento de envio volta ao banco por fila |
| Agendamento por EventBridge, não `pg_cron` | jobs visíveis, alarmáveis e com retentativa controlada fora do banco |
| Leitura do painel na réplica | carga de tela sai do writer; o writer fica para escrita e jobs |
| Conta AWS dedicada à área de dados | isolamento de custo, de permissão e de observabilidade; a migração foi feita em outubro de 2026 |

O raciocínio de cada uma, com os trade-offs, está em [09 · Decisões e aprendizados](09-decisoes-e-aprendizados.md).
