# 01 · Visão geral e escopo

Retrato de novembro de 2026.

## Contexto

A empresa é uma edtech com várias unidades de negócio: pré-vestibular, cursos livres, pós-graduação, graduação e
soluções corporativas (B2B). Até 2026, a automação de marketing rodava num **CRM de mercado** e o evento de produto e
de site era guardado numa **ferramenta de product analytics de mercado**. Os dois funcionavam, mas com quatro custos:

- **o dado morava fora de casa.** Para cruzar um clique com uma venda era preciso exportar, esperar e conciliar;
- **a reação era lenta.** Uma régua não conseguia barrar uma promoção para quem tinha acabado de comprar, porque o
  pagamento não chegava ao CRM em tempo útil;
- **o rastreamento dependia de tag de terceiro.** Quem usava bloqueador de anúncio sumia da atribuição, sem erro;
- **o consentimento LGPD não tinha uma fonte da verdade própria**, com texto versionado e trilha forense.

O Zé Spot nasceu para trazer as duas coisas para dentro: a **automação de marketing** e a **plataforma de eventos e
analytics**, sobre infraestrutura própria na AWS.

É um projeto do time de dados liderado por Thiago e José Gomes. O Bruno contribuiu com a integração com o DescoFlow,
as jornadas de relacionamento, a observabilidade da conta AWS dedicada, a capacidade e o custo do Aurora, a engenharia
para o pico e a rota de pedidos de exclusão da LGPD.

## O que o Zé Spot é

Uma plataforma interna com dois papéis:

1. **CRM e automação de marketing.** Workflows visuais (réguas) num canvas, campanhas de e-mail e WhatsApp, segmentação
   por critério e por lista, editor de modelos de e-mail, envio transacional, formulários públicos embutíveis em
   landing pages, consentimento, opt-out e lead scoring vindo da plataforma de dados.
2. **Plataforma de eventos e analytics.** Recebe page view e eventos nomeados de frontend (checkout, conta, produto),
   resolve a identidade do visitante, atribui a origem (primeiro clique, último clique não direto e um modelo
   orientado a dados), cruza com investimento de mídia e mostra funil, CPL, CAC e ROAS em telas próprias, com
   atualização intradiária.

## Objetivos

| Objetivo | Como se mede no projeto |
|---|---|
| Sair do CRM de mercado como origem de formulário e de régua | formulário do Zé Spot vira a origem no data warehouse; réguas rodam no motor próprio |
| Sair da ferramenta de product analytics sem perder a série histórica | conciliação diária evento a evento enquanto as duas coexistiram, com quebras de série registradas no catálogo |
| Reagir em tempo quase real a pagamento e navegação | evento aceito em ~50 ms (resposta 202) e gravado no banco em até 5 minutos |
| Registrar consentimento com forense e texto versionado | o banco do Zé Spot é a fonte da verdade; o fornecedor de consentimento é espelho |
| Medir o ciclo inteiro | tráfego → contato → lead → venda numa tela própria, depois custo e ROAS por canal |

## Público

| Quem | O que usa |
|---|---|
| Time de CRM e growth | réguas, campanhas, segmentos, modelos de e-mail, painéis de campanha e de fluxo |
| Mídia paga | investimento por hora, conversões enviadas pelo servidor às plataformas de anúncio, atribuição |
| Atendimento (CS) | perfil e linha do tempo do contato, bloqueio LGPD, caixa de entrada de e-mail |
| Comercial B2B | parceiros, oportunidades, pipeline, comunicações, formulários de parceiro |
| Liderança | visão geral intradiária e painel operacional hora a hora |
| Time de dados | eventos crus, exportações para o warehouse, conciliação |

O painel é interno: só funcionários entram, por login corporativo.

## Escopo

**Dentro:**

- pré-vestibular e cursos livres desde o início; pós-graduação a partir de setembro de 2026, por um plano próprio;
- B2B, inclusive as matrículas de graduação de parceiros (a única exceção à regra "graduação fica fora");
- e-mail (SES) e WhatsApp (gateway de mercado e o DescoFlow, em paralelo);
- page view, eventos de checkout, conta e produto, investimento de mídia por hora e conversões server-side;
- formulários públicos, consentimento, opt-out, deny list e pedido de exclusão LGPD.

**Fora:**

- graduação (fora do B2B);
- SMS: o canal foi removido em setembro de 2026, depois de meses sem uso;
- BI de dia fechado e self-service: desde novembro de 2026 ficam na plataforma de KPIs (ver
  `desco-business-plataforma-kpis` neste portfólio), sobre o Snowflake. O Zé Spot fica com o que precisa ser lido
  hora a hora;
- anonimização de dado pessoal: o Zé Spot registra o pedido; quem pseudonimiza é a plataforma de dados (ver
  `dataverse-plataforma-de-dados` neste portfólio).

## Requisitos que moldaram o desenho

| Requisito | Consequência na arquitetura |
|---|---|
| Nenhuma porta de evento pode derrubar o checkout ou a landing | ingestão assíncrona: receptor sem banco, fila, consumidor em lote; resposta sempre 202 |
| Régua precisa reagir a evento em minutos | barramento de eventos no banco, gravado na mesma transação do evento, lido pelo motor de workflows |
| Painel não pode travar por uma dependência | "degradar por parte": um bloco que falha mostra "em breve" ou "quebrado" com o motivo; o resto da tela segue |
| Histórico de navegação longo, dentro da lei | retenção de 60 meses (parecer do jurídico), por partição mensal |
| Banco único de operação e de leitura intradiária | réplica de leitura, cache de analytics renovado de 5 em 5 ou de 15 em 15 minutos |
| Dado pessoal mínimo fora do banco | exportações para o warehouse com o cru; enriquecimento e pseudonimização na plataforma de dados |

## Linha do tempo

```mermaid
timeline
    title Zé Spot em 2026
    fev a mar : protótipo do painel gerado em Lovable, backend em Supabase
    mai a jul : backend migra para Lambda e Aurora na AWS : painel em produção no fim de junho
    ago : Supabase desligado, tudo passa a rodar na AWS : integração com o DescoFlow
    set : desenvolvimento orientado a especificação com gates de CI : upgrade do PostgreSQL 15 para 18
    out : migração para uma conta AWS dedicada : conversões server-side para as plataformas de anúncio
    nov : revisão de custo e capacidade do Aurora : analytics de dia fechado passa à plataforma de KPIs
```

## Estado

Em produção. O painel, os formulários, as portas de evento, o motor de workflows e os disparos rodam todos os dias.
Retrato de novembro de 2026.
