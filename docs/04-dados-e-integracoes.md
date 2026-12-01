# 04 · Dados e integrações

Retrato de novembro de 2026. O modelo é descrito por entidade e propósito; colunas, DDL e SQL ficam fora.

## O banco

Um cluster Aurora PostgreSQL 18 é a fonte da verdade operacional do Zé Spot. Em novembro de 2026 tinha cerca de
140 GB e crescia na casa de 60 GB por mês, puxado pelos eventos de navegação. A história do banco é feita só de
migrations versionadas no repositório: mais de 1.000 arquivos, imutáveis depois do merge.

### Famílias de schema

Em setembro de 2026 o banco saiu do `public` único para uma família de schema por domínio. Objeto novo não nasce em
`public`, e todo nome nasce em inglês, na mesma taxonomia da plataforma de dados da empresa.

| Família | Entidades | Para quê |
|---|---|---|
| `crm` | contatos, colunas filtráveis, listas e membros, opt-outs, deny list, pedidos de exclusão LGPD, grafo de identidade, engajamento de e-mail | quem é a pessoa, o que ela permite e como chegar até ela |
| `messaging` | campanhas, workflows, grafo do canvas, inscrições no workflow, trilha de auditoria do motor, tokens e layouts de modelo, conversas da caixa de entrada | o que foi mandado, para quem e por qual régua |
| `forms` | formulários, campos, submissões | captação pública |
| `events` | uma tabela por evento, mais uma linha do tempo comum (quem, quando, onde) | o histórico de comportamento |
| `ads` | investimento por hora e por plataforma, reconciliação diária com o warehouse, envios de conversão | custo de mídia e retorno às plataformas |
| `attribution` | toques, chegadas, créditos por modelo | de onde veio cada venda e cada lead |
| `web` | regras de classificação de evento de site, funções de sessão, bounce e páginas | leitura de tráfego |
| `b2b` | parceiros, cupons, vínculos, oportunidades, pipeline | o comercial corporativo |
| `descoflow` | relatórios e atendimentos vindos do sistema de atendimento | crédito de venda ao consultor |
| `ops` | catálogo de eventos, registro de chaves que acordam régua, carimbos de rodada de job, quarentena de migration | o que faz o sistema funcionar |
| `analytics` | views de leitura | o contrato de leitura da plataforma de dados sobre o banco do Zé Spot |

Contatos guardam o identificador do CRM de mercado anterior como chave de conciliação durante a transição; o telefone
segue um formato único validado por constraint.

### O catálogo de eventos

- **Um arquivo YAML no repositório é a fonte**, com espelho numa tabela do banco. Cerca de 190 eventos ativos em
  novembro de 2026, cada um com unidade de negócio, tabela de destino, o que mede, critério de disparo e status
  (`proposed`, `active`, `deprecated`, `removed`). Linha nunca sai do arquivo; `deprecated` exige data de remoção.
- **Quebras de série** ficam registradas no próprio catálogo (troca de tabela de destino, mudança de patamar
  proposital), com o primeiro dia inteiro do regime novo. A conciliação lê essas quebras para não comparar dias de
  regimes diferentes.
- **Um gate de CI compara o catálogo com a allowlist do receptor nos dois sentidos**: evento aceito sem estar no
  catálogo reprova, e vice-versa. Evento sem chave cadastrada é recusado na porta.

### Uma tabela por evento

Até setembro de 2026 três tabelas "largas" guardavam tudo (pagamento, analytics, tráfego). A regra nova: **uma tabela
por evento** no schema `events`, cada uma com índice, partição e linha no catálogo. Uma função de verificação reprova
tabela de evento sem índice, sem partição, fora do catálogo ou com eventos misturados, e uma lista de legado que só pode
diminuir guarda a saída das tabelas antigas. Em novembro de 2026 havia mais de 40 tabelas de evento.

### Partições e retenção

| Tema | Regra |
|---|---|
| Partição | mensal nas tabelas de navegação, criada à frente por job; sem partição DEFAULT, porque numa tabela com retenção por `DROP` a DEFAULT impediria criar o mês depois |
| Retenção | 60 meses para navegação e analytics, por parecer do jurídico; a varredura para trás cria partição na mesma janela |
| Aplicar retenção | o job roda em ensaio por padrão; apagar exige parâmetro explícito |
| Deduplicação | eventos de pagamento, produto, ticket e e-mail têm chave de conflito; navegação não deduplica, por desenho |
| Barramento | arquivado uma vez por mês; o histórico de evento nunca é apagado do banco operacional fora da retenção |
| Histórico em S3 | os eventos de analytics também vão, por Firehose, a S3 em Parquet com partição hive, com nomes de coluna iguais aos do banco |

## Pipelines

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
    subgraph fontes["Fontes   "]
        web["Site, checkout, produto"]
        form["Formulários"]
        bots["Bots de atendimento"]
        orq["Orquestrador de dados (Airflow)"]
        dp["Plataforma de dados (Snowflake)"]
    end
    subgraph zs["Zé Spot   "]
        ing["Portas e consumidores"]
        aur[("Aurora")]
        jobs["Jobs de sync e fechamento"]
        exp["Exportações por delta"]
    end
    subgraph destinos["Destinos   "]
        s3["S3 de passagem"]
        ads["APIs de conversão e de público"]
        dw[("Snowflake")]
    end
    web --> ing
    form --> ing
    bots --> ing
    orq -->|"investimento por hora"| ing
    ing --> aur
    dp -->|"contatos, alunos, bookings, metas, lead score"| s3
    s3 --> jobs --> aur
    aur --> exp --> s3 --> dw
    aur --> ads

    class web,form,bots canal
    class orq,ads ext
    class dp,s3,dw dados
    class ing,jobs,exp app
    class aur destaque
    style fontes fill:#F0F9FF,stroke:#0284C7,stroke-width:1.5px,color:#0C4A6E
    style zs fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
    style destinos fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

| Pipeline | Origem → destino | Frequência | Como |
|---|---|---|---|
| Contatos de marketing | Snowflake → Aurora | diária, madrugada | arquivo compactado em S3, upsert pelo identificador legado e depois por e-mail |
| Alunos, bookings, metas, lead score | plataforma de dados → Aurora | diária | arquivo em S3 entregue a uma função do banco ("Lambda burra + função no Aurora") |
| Submissões de formulário | Aurora → Snowflake | diária, 01:30 | delta por watermark, CSV compactado em S3, tarefa de ingestão do warehouse às 02:00 |
| Opt-outs e supressões | Aurora → Snowflake | diária | mesmo padrão |
| Investimento de mídia | APIs das plataformas → Aurora | de hora em hora | o orquestrador lê Google Ads, Meta, Microsoft Ads, OpenAI e TikTok e posta numa rota autenticada |
| Reconciliação de investimento | Snowflake → Aurora | diária | reenvia os sete dias fechados; uma view compara as duas fontes e o vigia diário aponta a diferença |
| Atendimentos | sistema de atendimento → Aurora | diária, com janela de 2 dias | lê o export em S3 e resolve a identidade do lead para creditar o consultor |
| Conversões | Aurora → plataformas de anúncio | a cada 15 minutos | venda paga, lead e entrada no checkout, com idempotência por evento e estado gravado |
| Públicos | Aurora → Meta e Google | diária | segmento materializado enviado por delta contra um espelho próprio |

Princípio que vale para todos: **o Aurora exporta o cru, o Snowflake enriquece** (parse de URL, channel grouping,
atribuição de primeiro e último clique para o BI, mapeamento de curso). O que é intradiário e o que é dia fechado
foi separado em outubro de 2026: o que nasce no Zé Spot fecha no Aurora; o que tem a verdade na plataforma de dados
vem dos marts à noite.

## Integrações externas

| Integração | Direção | O que passa | Observação |
|---|---|---|---|
| Snowflake | ida e volta | contatos, alunos, bookings, metas, lead score; submissões, opt-outs, eventos | via S3; nunca consulta interativa do painel no warehouse |
| Plataforma de dados da empresa | ida e volta | lead score, bookings; pedidos de exclusão LGPD lidos pelo hash | ver `dataverse-plataforma-de-dados` neste portfólio |
| Amazon SES | saída e volta | e-mail de marketing e transacional; entrega, abertura, clique, bounce e reclamação | IPs dedicados; eventos por SNS → SQS; histórico por Firehose |
| Gateway de WhatsApp de mercado | ida e volta | disparo de modelos, status, tickets | não devolve o identificador de mensagem do Zé Spot: a correlação é por contato, modelo e ordem no tempo |
| DescoFlow (atendimento omnichannel da empresa) | ida e volta | disparo dual-plataforma, propriedades do bot no contato, opt-out pedido na conversa, export de atendimentos | ver `descoflow-atendimento-omnichannel-ia` neste portfólio |
| Google Ads, Meta, Microsoft Ads, TikTok, OpenAI | saída | conversões server-side de venda, lead, contato e entrada no checkout | regra de consentimento por tipo de conversão, alinhada com o jurídico |
| Meta Lead Ads | entrada | leads de formulário de anúncio | unidade de negócio resolvida pela campanha e pelas UTMs |
| Públicos personalizados (Meta e Google) | saída | membros de segmento | delta diário |
| Plataforma de gestão de consentimento | saída | espelho do log de consentimento | o banco do Zé Spot é a fonte da verdade; nada nasce lá |
| GA4 | referência | canal e conversões | mostrado lado a lado com o dado próprio, com a diferença nomeada, nunca um no lugar do outro |
| n8n (fluxo de LGPD) | entrada | pedido de exclusão | rota assinada; ver `n8n-lgpd-anonimizacao` neste portfólio |
| Slack | saída | alarmes, relatórios D-1, DLQ, vendas | um canal de alarmes do CRM e o canal comum de alertas da conta |
| Cognito | identidade | login do painel | pool próprio, com gatilho de migração de usuário e guarda de domínio |

## Transição das ferramentas de mercado

A saída do CRM e da ferramenta de product analytics de mercado foi feita por coexistência, não por corte:

1. **formulário próprio vira a origem** no gold do warehouse, no lugar das submissões do CRM anterior;
2. **evento a evento**, a ferramenta de analytics anterior serviu de baseline. Cinco eventos com zero disparo em 30 dias
   contra volume real no Zé Spot só apareceram por essa comparação;
3. um inventário de nomes decidiu, evento por evento, o que entrava no catálogo e o que morria;
4. a tag do gerenciador de tags que espelhava a ferramenta anterior ganhou data de saída (fim de outubro de 2026) para
   os eventos que já tinham porta própria, depois de o web SDK first-party assumir a atribuição.
