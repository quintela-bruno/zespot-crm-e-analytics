<!-- portfolio:topo:inicio -->
<div align="center">

<a href="https://github.com/quintela-bruno"><img src="https://img.shields.io/badge/Portfolio-Bruno%20Quintela-4F46E5?style=flat-square&logo=github&logoColor=white" alt="Portfolio of Bruno Quintela"></a>
<img src="https://img.shields.io/badge/Track%201-Product%20platforms-0284C7?style=flat-square" alt="Track 1: Product platforms">
<img src="https://img.shields.io/badge/project-3%20of%2018-64748B?style=flat-square" alt="Project 3 of 18">
<a href="https://www.linkedin.com/in/bruno-quintela-ai-automation/"><img src="https://img.shields.io/badge/LinkedIn-Bruno%20Quintela-0A66C2?style=flat-square" alt="LinkedIn of Bruno Quintela"></a>

# 🎯 Zé Spot

### First-party CRM, events and analytics platform for an edtech

🇧🇷 CRM e plataforma de eventos e analytics próprios de uma edtech

<p>
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/react/react-original.svg" height="40" alt="React" title="React">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/typescript/typescript-original.svg" height="40" alt="TypeScript" title="TypeScript">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/python/python-original.svg" height="40" alt="Python" title="Python">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/awslabs/aws-icons-for-plantuml@v18.0/dist/Compute/Lambda.png" height="40" alt="AWS Lambda" title="AWS Lambda">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/awslabs/aws-icons-for-plantuml@v18.0/dist/Database/Aurora.png" height="40" alt="Amazon Aurora" title="Amazon Aurora">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/awslabs/aws-icons-for-plantuml@v18.0/dist/ApplicationIntegration/SimpleQueueService.png" height="40" alt="Amazon SQS" title="Amazon SQS">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/awslabs/aws-icons-for-plantuml@v18.0/dist/ApplicationIntegration/EventBridge.png" height="40" alt="Amazon EventBridge" title="Amazon EventBridge">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/awslabs/aws-icons-for-plantuml@v18.0/dist/NetworkingContentDelivery/CloudFront.png" height="40" alt="Amazon CloudFront" title="Amazon CloudFront">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/awslabs/aws-icons-for-plantuml@v18.0/dist/BusinessApplications/SimpleEmailService.png" height="40" alt="Amazon SES" title="Amazon SES">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/awslabs/aws-icons-for-plantuml@v18.0/dist/SecurityIdentityCompliance/Cognito.png" height="40" alt="Amazon Cognito" title="Amazon Cognito">&nbsp;&nbsp;
  <img src="https://cdn.simpleicons.org/snowflake" height="40" alt="Snowflake" title="Snowflake">&nbsp;&nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/githubactions/githubactions-original.svg" height="40" alt="GitHub Actions" title="GitHub Actions">
</p>

<img src="https://img.shields.io/badge/status-in%20production-16A34A?style=for-the-badge" alt="status: in production">
<img src="https://img.shields.io/badge/my%20role-contributor-4F46E5?style=for-the-badge" alt="my role: contributor">
<img src="https://img.shields.io/badge/snapshot-Nov%202026-475569?style=for-the-badge" alt="snapshot: Nov 2026">

**[👀 Quick view](#quick-view--visão-rápida)** &nbsp;·&nbsp; **[🛠️ Technical view](#technical-view--visão-técnica)** &nbsp;·&nbsp; **[📚 Docs](#full-documentation--documentação-completa)** &nbsp;·&nbsp; **[🧭 Other projects](#keep-exploring--continue-navegando)**

</div>

> [!NOTE]
> This repository documents the project: what it does, how it was built and what my role was. The source code is
> proprietary and not published; identifiers, secrets and personal data were removed.
>
> 🇧🇷 Este repositório documenta o projeto: o que ele faz, como foi construído e qual foi o meu papel. O código-fonte
> é proprietário e não é publicado; identificadores, segredos e dados pessoais foram removidos.

<!-- portfolio:topo:fim -->
## Quick view · Visão rápida

### What it is · O que é

Zé Spot is the in-house marketing automation (CRM) and first-party analytics platform that Descomplica, the edtech
where I work as Lead AI Engineer, uses to run automated email and WhatsApp journeys and to measure the
full funnel, from first website visit to enrollment.

🇧🇷 O Zé Spot é a plataforma própria de automação de marketing (CRM) e de analytics first-party que a Descomplica,
edtech onde atuo como Lead AI Engineer, usa para operar jornadas automáticas de e-mail e WhatsApp e
para medir o funil inteiro, da primeira visita ao site até a matrícula.

### The problem · Que problema resolve

The company depended on two paid market tools, one for marketing automation and one for web analytics. Data lived
outside the company, arrived late and did not connect: a promotional message could reach someone who had just bought,
and part of the traffic went unmeasured. Zé Spot brought both capabilities in-house on AWS serverless, with a single
source of truth in Aurora PostgreSQL, an identity graph across visits and explicit consent and privacy rules.

🇧🇷 A empresa dependia de duas ferramentas pagas de mercado, uma de automação de marketing e outra de medição de
navegação. Os dados ficavam fora de casa, chegavam tarde e não conversavam: uma mensagem de promoção podia chegar a quem
tinha acabado de comprar, e parte das visitas sumia da medição. O Zé Spot trouxe as duas funções para dentro, sobre AWS
serverless, com uma fonte única da verdade no Aurora PostgreSQL, um grafo de identidade entre visitas e regras
explícitas de consentimento e privacidade.

### How it works · Como funciona

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
    pessoas["🌐 Site, form and checkout events"] --> registro["📝 Event ingestion"]
    registro --> perfil["🧩 Unified profile and identity graph"]
    perfil --> mensagens["✉️ Email and WhatsApp journeys"]
    perfil --> paineis["📊 Funnel dashboards for marketing, sales and service"]

    class pessoas canal
    class registro,mensagens app
    class perfil destaque
    class paineis dados
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

Every website event or action is accepted at the edge, queued and persisted within minutes. The identity graph
recognizes the same person across visits while honoring opt-outs. Event-driven journeys (automated multi-step message
sequences) fire from the database event bus, and the dashboards show the day's funnel: visits, contacts, leads and sales.

🇧🇷 Cada evento ou ação no site é aceito na borda, enfileirado e gravado em poucos minutos. O grafo de identidade
reconhece a mesma pessoa em visitas diferentes, respeitando quem não quer ser medido. Jornadas orientadas a eventos
(sequências automáticas de mensagens, as "réguas") disparam a partir do barramento de eventos do banco, e os painéis
mostram o funil do dia: visitas, contatos, interessados e vendas.

### Results · Resultados

- Replaced two paid market tools: marketing automation and web analytics.<br>🇧🇷 Substituiu duas ferramentas pagas de mercado: automação de marketing e medição de navegação.
- Tens of millions of web events per month, persisted within 5 minutes.<br>🇧🇷 Dezenas de milhões de eventos de navegação por mês, gravados em até 5 minutos.
- Hundreds of thousands of emails per week, plus WhatsApp, with automatic suppression of opt-outs.<br>🇧🇷 Centenas de milhares de e-mails por semana, além de WhatsApp, com bloqueio automático de quem pediu para sair.
- About 190 event types tracked, retained for up to 5 years as defined by the legal team.<br>🇧🇷 Cerca de 190 tipos de evento medidos, guardados por até 5 anos, como definiu o jurídico.
- Daily funnel dashboard refreshed every 5 minutes, including at the ENEM peak.<br>🇧🇷 Painel do dia atualizado de 5 em 5 minutos, inclusive no pico do ENEM.

### My role · Meu papel

Zé Spot is a data-team project led by Thiago and José Gomes. I contributed across six fronts:

🇧🇷 O Zé Spot é um projeto do time de dados liderado por Thiago e José Gomes. Contribuí em seis frentes:

- **DescoFlow integration:** I built the contact bot-properties route and dual-platform WhatsApp dispatch (market gateway + DescoFlow), and moved the DescoFlow export ingestion to the dedicated AWS account.<br>🇧🇷 **Integração com o DescoFlow:** construí a rota de propriedades do bot no contato e o disparo de WhatsApp em duas plataformas (gateway de mercado + DescoFlow), e levei a ingestão do export do DescoFlow para a conta AWS dedicada.
- **Lifecycle journeys:** I designed the post-purchase onboarding journey for short courses and reworked the abandoned-cart journey (discount in the copy, checkout deep link, plan ID delivered by the WhatsApp step).<br>🇧🇷 **Jornadas de relacionamento:** desenhei a jornada de boas-vindas pós-compra dos cursos livres e refiz a jornada de carrinho abandonado (desconto no texto, deep link do checkout, plano entregue pelo passo de WhatsApp).
- **Observability of the dedicated AWS account:** cost tags, alarms by severity, near-timeout alarms on every Lambda and drift alarms on scheduled jobs, Slack routing so the alert channel only rings when someone must act, self-healing re-injection of the form edge buffer and a one-shot automatic retry of sales that land in the DLQ.<br>🇧🇷 **Observabilidade da conta AWS dedicada:** tags de custo, alarmes por gravidade, alarmes de perto do teto em toda Lambda e de deriva nos jobs agendados, roteamento no Slack para o canal de alertas só tocar quando alguém precisa agir, reinjeção automática do buffer de borda do formulário e retentativa única e automática da venda que cai na DLQ.
- **Aurora capacity and cost:** I decided and applied I/O-Optimized storage and the Serverless v2 reader (0.5–16 ACU), fixed the rehearsal clone to pause at 0 ACU with its own parameter group, tuned `work_mem` for the heaviest closing job and set 90-day log retention for new functions.<br>🇧🇷 **Capacidade e custo do Aurora:** decidi e apliquei o armazenamento I/O-Optimized e a réplica Serverless v2 (0,5 a 16 ACU), corrigi o clone de ensaio para pausar em 0 ACU com grupo de parâmetros próprio, ajustei o `work_mem` do fechamento mais pesado e defini retenção de log de 90 dias para as funções novas.
- **Peak-load engineering:** identity stitching in one-hour windows with resume plus a second daily run, one step per invocation in traffic closing, daily attribution split into three steps chained by Step Functions, and a CI gate that requires peak-load math for any Aurora job change.<br>🇧🇷 **Engenharia para o pico:** costura de identidade em janelas de uma hora com retomada e uma segunda rodada diária, um passo por invocação no fechamento de tráfego, atribuição diária dividida em três etapas encadeadas por Step Functions e um gate de CI que exige a conta do pico em toda mudança de job do Aurora.
- **LGPD:** the HMAC-signed route that lets the n8n automation register erasure requests without ever creating personal data.<br>🇧🇷 **LGPD:** a rota assinada por HMAC que permite à automação n8n registrar pedidos de exclusão sem nunca criar dado pessoal.

### Skills · Habilidades demonstradas

- Data engineering (event ingestion, ELT to Snowflake).<br>🇧🇷 Engenharia de dados (ingestão de eventos, ELT para o Snowflake).
- AWS serverless architecture (Lambda, SQS, Step Functions, EventBridge).<br>🇧🇷 Arquitetura serverless na AWS (Lambda, SQS, Step Functions, EventBridge).
- PostgreSQL / Aurora performance and capacity planning.<br>🇧🇷 Desempenho e planejamento de capacidade em PostgreSQL / Aurora.
- Cloud cost optimization (FinOps).<br>🇧🇷 Otimização de custo de nuvem (FinOps).
- Monitoring, alerting and incident response (SRE).<br>🇧🇷 Monitoramento, alertas e resposta a incidentes (SRE).
- Data protection (LGPD).<br>🇧🇷 Proteção de dados pessoais (LGPD).
- Systems and API integration.<br>🇧🇷 Integração de sistemas e APIs.
- Marketing automation (CRM journeys).<br>🇧🇷 Automação de marketing (jornadas de CRM).
- Software quality and CI/CD with spec-driven development.<br>🇧🇷 Qualidade de software e CI/CD com desenvolvimento orientado a especificação.
- AI-assisted development.<br>🇧🇷 Desenvolvimento assistido por IA.

### Status · Status

In production. Snapshot as of November 2026.

🇧🇷 Em produção. Retrato de novembro de 2026.

---

## Technical view · Visão técnica

### Technical summary · Resumo técnico

Marketing automation and first-party event platform on AWS serverless. A React/Vite SPA consumes an admin API on Lambda
(Python) authenticated by Cognito. Website, checkout, account and product events enter through API Gateway HTTP API
behind CloudFront + WAF, are accepted by a database-free receiver that returns 202, and are queued in SQS per lane
(payments, analytics, product); batch consumers write to Aurora PostgreSQL 18, the near-real-time source of truth, with
one table per event, monthly partitions and 60-month retention. An in-database event bus wakes the workflow engine,
which dispatches email (SES, Lambda and Fargate) and WhatsApp (two gateways). EventBridge Scheduler and Step Functions
jobs handle sync with the data platform, daily closings, identity stitching, Markov attribution and the analytics cache.
Aurora exchanges data with Snowflake through S3, and conversions reach the ad platforms' APIs server-side. All
development is spec-driven, with TDD and mutation testing enforced by CI gates on GitHub Actions; deploys use OIDC.

🇧🇷 Plataforma de automação de marketing e de eventos first-party sobre AWS serverless. Um SPA em React/Vite consome uma
API administrativa em Lambda (Python) autenticada por Cognito. Eventos de site, checkout, conta e produto entram por API
Gateway HTTP API atrás de CloudFront + WAF, são aceitos por um receptor sem banco que responde 202 e enfileiram em SQS
por trilho (pagamento, analytics, produto); consumidores em lote gravam num Aurora PostgreSQL 18, a fonte da verdade
near-real-time, com uma tabela por evento, partição mensal e retenção de 60 meses. Um barramento de eventos no banco
acorda o motor de workflows, que dispara e-mail (SES, Lambda e Fargate) e WhatsApp (dois gateways). Jobs em
EventBridge Scheduler e Step Functions fazem sync com a plataforma de dados, fechamentos, costura de identidade,
atribuição por Markov e cache de analytics. O Aurora troca dado com o Snowflake por S3, e conversões vão às APIs das
plataformas de anúncio pelo servidor. Todo o desenvolvimento é orientado a especificação, com TDD e mutantes cobrados
por gates de CI no GitHub Actions; deploy por OIDC.

### Architecture · Arquitetura completa

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart TB
    subgraph CH["Channels and users   "]
        web["Landing pages, blog, checkout, student area"]
        bots["Service bots"]
        equipe["Internal teams in the console"]
    end
    subgraph EDGE["Edge security   "]
        waf["CloudFront + AWS WAF"]
        cog["Cognito: JWT, MFA, Google SSO"]
        hmac["Per-port HMAC (Secrets Manager, SSM)"]
    end
    subgraph ING["Ingestion   "]
        rec["Event and form receivers (Lambda)"]
        cons["Batch consumers, 3 lanes (Lambda)"]
    end
    subgraph CON["Console   "]
        spa["React/Vite SPA (S3 + CloudFront)"]
        admin["Admin API (Lambda)"]
    end
    subgraph DATA["Data   "]
        aur[("Aurora PostgreSQL 18: writer + Serverless v2 reader")]
        bus["In-database event bus"]
        s3["S3: lists, exports, Parquet history"]
    end
    subgraph JRN["Journeys and jobs   "]
        motor["Workflow engine (Lambda)"]
        envio["Email (Lambda, Fargate) and WhatsApp dispatch"]
        jobs["Jobs and Step Functions: sync, closing, stitching, Markov"]
    end
    subgraph INFRA["Cloud infrastructure   "]
        sqs[["SQS + DLQ per destination"]]
        eb["EventBridge Scheduler, Firehose"]
        gha["GitHub Actions with OIDC"]
    end
    subgraph OBS["Observability   "]
        cw["CloudWatch alarms by severity"]
        slack["Slack thread per issue; Inspector, Dependabot"]
    end
    subgraph EXT["External integrations   "]
        dw[("Snowflake")]
        ses["Amazon SES"]
        wa["WhatsApp gateway and DescoFlow"]
        ads["Google Ads, Meta, Microsoft, TikTok, OpenAI"]
    end

    CH -->|"events and forms"| EDGE
    EDGE -->|"202, queue"| ING
    EDGE --> CON
    ING -->|"batch write"| DATA
    CON <--> DATA
    DATA -->|"event bus, schedules"| JRN
    JRN -->|"email, WhatsApp, conversions"| EXT
    DATA <-->|"S3 exchange"| EXT
    INFRA -.->|"queues, schedules, CD"| ING
    INFRA -.-> JRN
    JRN -.->|"alarms"| OBS

    class web,bots,equipe canal
    class waf,cog,hmac seg
    class spa,admin,rec,cons,envio,jobs app
    class motor,aur destaque
    class bus,s3,dw dados
    class sqs,eb,gha infra
    class cw,slack obs
    class ses,wa,ads ext
    style CH fill:#F0F9FF,stroke:#0284C7,stroke-width:1.5px,color:#0C4A6E
    style EDGE fill:#FEF2F2,stroke:#DC2626,stroke-width:1.5px,color:#7F1D1D
    style ING fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
    style CON fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
    style DATA fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    style JRN fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
    style INFRA fill:#F1F5F9,stroke:#475569,stroke-width:1.5px,color:#0F172A
    style OBS fill:#F0FDFA,stroke:#0D9488,stroke-width:1.5px,color:#134E4A
    style EXT fill:#FAFAF9,stroke:#78716C,stroke-width:1.5px,color:#1C1917
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef infra fill:#E2E8F0,stroke:#475569,color:#0F172A,stroke-width:1.5px
    classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
    classDef obs fill:#CCFBF1,stroke:#0D9488,color:#134E4A,stroke-width:1.5px
    classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

> [!TIP]
> Detailed diagram: on GitHub, hover over it to use the zoom and pan controls.
> 🇧🇷 Diagrama detalhado: no GitHub, passe o mouse sobre ele para usar os controles de zoom e de movimento.

### Main pipeline · Pipeline principal

The path of a website or checkout event to the message and the warehouse: the edge and the receiver return 202 without
touching the database, the lane queue absorbs the peak, the consumer writes to Aurora and, only when a journey listens
to that event, the bus wakes the workflow engine. Provider feedback comes back as events, and a delta export takes raw
data to Snowflake.

🇧🇷 O caminho de um evento de site ou de checkout até a mensagem e o warehouse: a borda e o receptor respondem 202 sem
tocar o banco, a fila do trilho absorve o pico, o consumidor grava no Aurora e, só quando alguma régua escuta aquele
evento, o barramento acorda o motor de workflows. O retorno do provedor volta como evento, e a exportação por delta
leva o cru ao Snowflake.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart TB
    nav(["Website, checkout or product"])
    subgraph p_borda["Edge   "]
        cf["CloudFront + WAF"]
        rec["Receiver: allowlist, honeypot, consent; returns 202"]
    end
    subgraph p_ingest["Async ingestion   "]
        fila[["Lane SQS queue + DLQ"]]
        cons["Batch consumer, IAM auth"]
    end
    subgraph p_banco["Aurora PostgreSQL 18   "]
        ev[("Event table, monthly partition")]
        bus[("Event bus")]
    end
    subgraph p_regua["Journey   "]
        motor["Workflow engine: trigger index and entry criteria"]
        disp["Email or WhatsApp dispatcher"]
    end
    prov["SES or WhatsApp gateway"]
    subgraph p_dw["Warehouse   "]
        expd["Delta export (watermark)"]
        s3[("Staging S3")]
        sf[("Snowflake")]
    end

    nav --> cf --> rec --> fila --> cons --> ev
    cons -->|"same transaction, if a journey listens"| bus
    bus --> motor --> disp --> prov
    prov -.->|"delivery, open and click"| ev
    ev --> expd --> s3 --> sf

    class nav canal
    class cf seg
    class rec,cons,disp,expd app
    class fila infra
    class ev,bus,s3,sf dados
    class motor destaque
    class prov ext
    style p_borda fill:#FEF2F2,stroke:#DC2626,stroke-width:1.5px,color:#7F1D1D
    style p_ingest fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
    style p_banco fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    style p_regua fill:#F0FDF4,stroke:#16A34A,stroke-width:1.5px,color:#14532D
    style p_dw fill:#FFFBEB,stroke:#D97706,stroke-width:1.5px,color:#78350F
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef infra fill:#E2E8F0,stroke:#475569,color:#0F172A,stroke-width:1.5px
    classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
    classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

### Stack · Stack

| Layer · Camada | Technologies · Tecnologias | Purpose · Para quê |
|---|---|---|
| Frontend | React 18, TypeScript, Vite, Tailwind, React Flow, Vitest | internal console with workflow canvas, template editor and analytics screens<br>🇧🇷 painel interno com canvas de workflows, editor de modelos e telas de analytics |
| Backend | Python 3.12 on AWS Lambda (~65 functions), ECS Fargate | APIs, ingestion, workflow engine, dispatch, jobs<br>🇧🇷 APIs, ingestão, motor de workflows, disparos, jobs |
| Database<br>🇧🇷 Banco | Aurora PostgreSQL 18 (writer `db.r7g.large`, Serverless v2 reader, I/O-Optimized) | operational and event source of truth<br>🇧🇷 fonte da verdade operacional e de eventos |
| Messaging<br>🇧🇷 Mensageria | SQS (FIFO and standard), SNS, Kinesis Data Firehose, EventBridge Scheduler, Step Functions | decouple ingestion, schedule jobs and sends, orchestrate steps<br>🇧🇷 desacoplar ingestão, agendar jobs e disparos, orquestrar etapas |
| Edge and identity<br>🇧🇷 Borda e identidade | CloudFront, AWS WAF, API Gateway HTTP API, Cognito, Route 53, ACM | own domain, protection, authentication<br>🇧🇷 domínio próprio, proteção, autenticação |
| Channels<br>🇧🇷 Canais | Amazon SES (dedicated IPs), market WhatsApp gateway, DescoFlow | email and WhatsApp<br>🇧🇷 e-mail e WhatsApp |
| Data<br>🇧🇷 Dados | Snowflake, S3, Airflow (company orchestrator) | warehouse, file exchange, media spend<br>🇧🇷 warehouse, troca de arquivos, investimento de mídia |
| Quality<br>🇧🇷 Qualidade | GitHub Actions, pytest, Vitest, spec-kit, mutation testing, migration replay | SDD/TDD enforced by machine<br>🇧🇷 SDD/TDD cobrado por máquina |
| Observability and security<br>🇧🇷 Observabilidade e segurança | CloudWatch, Amazon Inspector, Dependabot, Secrets Manager, SSM | alarms, vulnerabilities, secrets<br>🇧🇷 alarmes, vulnerabilidades, segredos |

### Engineering highlights · Destaques de engenharia

- **202 on every event port** → the port must never take down checkout or become an oracle → event accepted in ~50 ms and persisted within 5 minutes; proof of write is always a re-read.<br>🇧🇷 **Resposta 202 em toda porta de evento** → a porta não pode derrubar o checkout nem virar oráculo → evento aceito em ~50 ms e gravado em até 5 minutos; prova de escrita é sempre a releitura.
- **Three ingestion lanes (payments, analytics, product)** → isolate throughput → a page-view spike never delays a sale.<br>🇧🇷 **Três trilhos de ingestão (pagamento, analytics, produto)** → isolar vazão → pico de page view não atrasa venda.
- **One table per event, with a YAML catalog and a CI gate** → index, partition and owner per event → 40+ event tables, with legacy on a list that only shrinks.<br>🇧🇷 **Uma tabela por evento, com catálogo em YAML e gate de CI** → índice, partição e dono por evento → mais de 40 tabelas de evento, legado numa lista que só encolhe.
- **Identity graph resolved at read time** → recognize anonymous visitors without rewriting history → today's link resolves a page view from 90 days ago; revocation undoes it automatically.<br>🇧🇷 **Grafo de identidade com resolução na leitura** → reconhecer o anônimo sem reescrever histórico → o vínculo de hoje resolve o page view de 90 dias atrás; revogar desfaz sozinho.
- **First-party attribution web SDK, no tag manager** → ad blockers cannot erase the source → first- and last-click rules tested in CI without a browser.<br>🇧🇷 **Web SDK first-party de atribuição, sem gerenciador de tags** → bloqueador de anúncio não apaga a origem → regra de primeiro e último clique testada no CI sem navegador.
- **Channel rules as data, generated for the database and for dbt** → one rule across two systems → daily parity check on real data.<br>🇧🇷 **Regra de canal em dado, gerada para o banco e para o dbt** → uma regra só em dois sistemas → paridade diária em dado real.
- **Server-side sales conversions** → the browser signal fires when a Pix or boleto is generated, before payment → ad platforms optimize bids on confirmed sales.<br>🇧🇷 **Conversões de venda pelo servidor** → o sinal do navegador nasce na geração do Pix e do boleto, antes do pagamento → as plataformas otimizam lance com venda confirmada.
- **"Thin Lambda + function in Aurora"** → business rules testable in the migration replay → jobs that are simple to schedule and observe.<br>🇧🇷 **"Lambda burra + função no Aurora"** → a regra fica testável no replay das migrations → jobs simples de agendar e de observar.
- **SDD + TDD with gates** (red first, spec of the diff, mutants at L3, peak-load math) → rules become machine checks → sessions with AI agents and human review held to the same bar.<br>🇧🇷 **SDD + TDD com gates** (vermelho antes, spec do diff, mutantes em L3, carga no pico) → regra vira verificação de máquina → sessões com agentes de IA e revisão humana cobradas pelo mesmo critério.
- **Account and region in a single tested file** → account and region were declared across dozens of deploy scripts and workflows → the move to a dedicated AWS account became one line per resource.<br>🇧🇷 **Conta e região num único arquivo, com teste** → conta e região estavam declaradas em dezenas de scripts de deploy e workflows → migração para uma conta AWS dedicada virou uma linha por recurso.

### Technical figures · Números técnicos

| Metric · Métrica | Value · Valor (November 2026 · novembro de 2026) |
|---|---|
| Calls on the event port<br>🇧🇷 Chamadas na porta de eventos | tens of millions per month<br>🇧🇷 dezenas de milhões por mês |
| Traffic peak<br>🇧🇷 Pico de tráfego | ENEM Sunday at 2.4× a regular Saturday<br>🇧🇷 domingo do ENEM com 2,4 vezes o tráfego de um sábado |
| Port latency<br>🇧🇷 Latência das portas | normal p95 around 50 ms (events) and 130 ms (forms)<br>🇧🇷 p95 normal na casa de 50 ms (eventos) e 130 ms (formulário) |
| Database<br>🇧🇷 Banco | ~140 GB, growing around 60 GB per month<br>🇧🇷 cerca de 140 GB, crescendo na casa de 60 GB por mês |
| Migrations | 1,000+, immutable, replayed from zero in CI<br>🇧🇷 mais de 1.000, imutáveis, reaplicadas do zero no CI |
| Tests<br>🇧🇷 Testes | ~1,450 Python files and 230 frontend files<br>🇧🇷 cerca de 1.450 arquivos em Python e 230 no front |
| Specs<br>🇧🇷 Especificações | ~1,280 spec folders and 100+ recorded decisions<br>🇧🇷 cerca de 1.280 pastas de spec e mais de 100 decisões registradas |
| Compute<br>🇧🇷 Funções | ~65 Lambdas, 2 Fargate tasks, ~60 schedules<br>🇧🇷 cerca de 65 Lambdas, 2 tarefas Fargate, cerca de 60 agendas |
| Infrastructure cost<br>🇧🇷 Custo de infraestrutura | well below the market average for a tool of this kind; most of it in Aurora, with I/O-Optimized, a 0.5–16 ACU Serverless reader and a rehearsal clone that pauses<br>🇧🇷 bem abaixo da média de mercado para uma ferramenta desse tipo; a maior parte no Aurora, com I/O-Optimized, réplica Serverless de 0,5 a 16 ACU e clone de ensaio que pausa |

### Challenges solved · Desafios resolvidos

- **Jobs that grow with volume.** A cache job grew from 24 s to 150 s in eight weeks as data volume rose; past the timeout, the Scheduler's default retry multiplied the load and kept the database at 81% average CPU for 71 hours. Fix: explicit retry policy on every schedule and duration alarms; I later extended near-timeout alarms to every Lambda in the project and drift alarms to the scheduled jobs.<br>🇧🇷 **Jobs que crescem com o volume.** Um job de cache foi de 24 s para 150 s em oito semanas, acompanhando o volume; depois do timeout, a retentativa padrão do Scheduler multiplicava a carga e manteve o banco 71 horas com CPU média em 81%. Solução: política de retentativa explícita em toda agenda e alarmes de duração; depois estendi o alarme de perto do teto a toda Lambda do projeto e o de deriva aos jobs agendados.
- **ENEM peak (my front).** Identity stitching re-read the whole day on every pass and had to fit the 15-minute ceiling on a day with 2.4× the usual traffic. Fix: one-hour windows with a per-statement timeout and per-hour resume, plus a CI gate that requires peak-load math for every change to an Aurora job's load.<br>🇧🇷 **Pico do ENEM (frente minha).** A costura de identidade relia o dia inteiro a cada passada e precisava caber no teto de 15 minutos num dia com 2,4 vezes o tráfego comum. Solução: janelas de uma hora com timeout por statement e retomada por hora; e um gate que exige a conta do pico em toda mudança de carga de job do banco.
- **Aurora cost (my front).** Measuring the reader, I/O and the rehearsal clone led to I/O-Optimized storage, a 0.5–16 ACU Serverless reader and a clone that actually pauses, with the trade-off of each decision recorded.<br>🇧🇷 **Custo do Aurora (frente minha).** Medição da réplica, do I/O e do clone de ensaio levou a I/O-Optimized, a uma réplica Serverless de 0,5 a 16 ACU e a um clone que pausa de fato, com o trade-off de cada decisão registrado.
- **Erasure requests without creating personal data (my front).** The public port would create a contact for an unknown email. Fix: signed route with timestamp, a `SECURITY DEFINER` function as the role's only privilege, 24-hour idempotency and a lock by hash.<br>🇧🇷 **Pedido de exclusão sem criar dado pessoal (frente minha).** A porta pública criaria contato para um e-mail desconhecido. Solução: rota assinada com timestamp, função `SECURITY DEFINER` como único privilégio do papel, idempotência de 24 h e lock por hash.

## Full documentation · Documentação completa

| Document · Documento | What the specialist finds · O que o especialista encontra |
|---|---|
| [01 · Visão geral e escopo](docs/01-visao-geral-e-escopo.md) | Context, goals, audience, scope in and out, requirements, timeline<br>🇧🇷 contexto, objetivos, público, escopo dentro e fora, requisitos, linha do tempo |
| [02 · Arquitetura](docs/02-arquitetura.md) | Context, component, flow sequence and deployment diagrams; structural decisions<br>🇧🇷 diagramas de contexto, componentes, sequência dos fluxos e implantação; decisões estruturais |
| [03 · Funcionalidades](docs/03-funcionalidades.md) | Console modules, analytics screens and the catalog of backend functions<br>🇧🇷 módulos do painel, telas de analytics e o catálogo das funções do backend |
| [04 · Dados e integrações](docs/04-dados-e-integracoes.md) | Schema families, event catalog, partitioning and retention, pipelines and integrations<br>🇧🇷 famílias de schema, catálogo de eventos, partição e retenção, pipelines e integrações |
| [05 · Infraestrutura e deploy](docs/05-infraestrutura-e-deploy.md) | AWS services and configuration, network, IaC by scripts, CI/CD, environments, account migration, cost optimization<br>🇧🇷 serviços AWS e configuração, rede, IaC por scripts, CI/CD, ambientes, migração de conta, otimização de custo |
| [06 · Segurança e privacidade](docs/06-seguranca-e-privacidade.md) | Authentication, least privilege in the database, secrets, edge, LGPD, erasure requests, threats<br>🇧🇷 autenticação, menor privilégio no banco, segredos, borda, LGPD, pedido de exclusão, ameaças |
| [07 · Observabilidade e operação](docs/07-observabilidade-e-operacao.md) | Alarms and severities, routines, runbooks, session routine, cases that shaped operations<br>🇧🇷 alarmes e gravidades, rotinas, runbooks, rotina de sessão, casos que moldaram a operação |
| [08 · Qualidade e engenharia](docs/08-qualidade-e-engenharia.md) | SDD/TDD, constitution, risk scale, tests, CI gates, conventions, AI-assisted development<br>🇧🇷 SDD/TDD, constituição, régua de risco, testes, gates de CI, convenções, desenvolvimento com IA |
| [09 · Decisões e aprendizados](docs/09-decisoes-e-aprendizados.md) | Summarized ADRs, cost decisions, engineering challenges solved, lessons, next steps<br>🇧🇷 ADRs resumidos, decisões de custo, desafios de engenharia resolvidos, lições, próximos passos |
| [10 · Identidade e atribuição](docs/10-identidade-e-atribuicao.md) | Identity graph, stitching, web SDK, channel rule, models and the Markov job<br>🇧🇷 grafo de identidade, costura, web SDK, regra de canal, modelos e o job de Markov |

<!-- portfolio:rodape:inicio -->

---

<div align="center">

## Keep exploring · Continue navegando

<a href="https://github.com/quintela-bruno/desco-business-plataforma-kpis">⬅️ 📈 <b>Desco Business</b></a> &nbsp;&nbsp;|&nbsp;&nbsp; <a href="https://github.com/quintela-bruno">🏠 <b>Full portfolio · Portfólio completo</b></a> &nbsp;&nbsp;|&nbsp;&nbsp; <a href="https://www.linkedin.com/in/bruno-quintela-ai-automation/">💼 <b>LinkedIn</b></a> &nbsp;&nbsp;|&nbsp;&nbsp; <a href="https://github.com/quintela-bruno/meucurri-curriculo-com-ia"><b>MeuCurri</b> 📝 ➡️</a>

</div>

| 🚀 **Product platforms**<br>🇧🇷 Plataformas de produto | 📊 **Data, BI and governance**<br>🇧🇷 Dados, BI e governança | ⚙️ **Automation and infrastructure**<br>🇧🇷 Automação e infraestrutura | 🤖 **Applied AI and agents**<br>🇧🇷 IA aplicada e agentes |
|:--|:--|:--|:--|
| [💬 DescoFlow](https://github.com/quintela-bruno/descoflow-atendimento-omnichannel-ia) | [🗄️ Dataverse](https://github.com/quintela-bruno/dataverse-plataforma-de-dados) | [☸️ n8n no Amazon EKS](https://github.com/quintela-bruno/n8n-queue-mode-eks) | [📣 HQ Agents](https://github.com/quintela-bruno/agentes-marketing-social) |
| [📈 Desco Business](https://github.com/quintela-bruno/desco-business-plataforma-kpis) | [📊 CLI do Power BI](https://github.com/quintela-bruno/power-bi-cli-e-migracao) | [⚡ Catálogo de automações n8n](https://github.com/quintela-bruno/n8n-automacoes-catalogo) | [🔎 Auditoria SEO, GEO e AEO](https://github.com/quintela-bruno/agentes-auditoria-seo-geo-aeo) |
| 📍 **🎯 Zé Spot** | [💸 Lens](https://github.com/quintela-bruno/lens-finops-ia) | [✍️ Blog automático](https://github.com/quintela-bruno/n8n-blog-postagem-automatica) | [🧪 Matrix](https://github.com/quintela-bruno/matrix-simulacao-de-publico) |
| [📝 MeuCurri](https://github.com/quintela-bruno/meucurri-curriculo-com-ia) | [🔐 Automação LGPD](https://github.com/quintela-bruno/n8n-lgpd-anonimizacao) | [📱 Agente da Meta](https://github.com/quintela-bruno/meta-business-agente-operacional) | [🧠 AndreIA Analyst](https://github.com/quintela-bruno/andreia-analyst-extensao-chrome) |
| [🏆 Arena](https://github.com/quintela-bruno/arena-jogo-educacional) |   |   | [🎨 Brand kit para IA](https://github.com/quintela-bruno/brand-kit-design-system-para-ia) |

<p align="center"><sub>Portfolio documentation by Bruno Quintela · proprietary source code, publication authorized by the company · snapshot of Nov 2026<br>🇧🇷 Documentação de portfólio de Bruno Quintela · código-fonte proprietário, publicação autorizada pela empresa · retrato de nov/2026</sub></p>

<!-- portfolio:rodape:fim -->
