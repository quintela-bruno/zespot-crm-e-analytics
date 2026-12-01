# 10 · Identidade e atribuição

Aprofundamento técnico de duas perguntas que a plataforma de eventos responde: **quem era este visitante anônimo** e
**de onde veio esta venda**. Retrato de novembro de 2026.

## Identidade: quatro peças, nesta ordem

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
    porta["Porta de identificação: formulário, checkout, login"] --> grafo["① Grafo: token pertence a contato"]
    grafo --> leitura["② Resolução na leitura: sempre, retroativa"]
    leitura --> costura["③ Costura: grava o contato no evento cru"]
    costura --> merge["④ Fusão de pessoas (próximo passo)"]

    class porta canal
    class grafo dados
    class leitura,costura app
    class merge ext
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef ext fill:#F5F5F4,stroke:#78716C,color:#1C1917,stroke-dasharray:4 3
```

| # | Peça | Quando age | O que grava |
|---|---|---|---|
| 1 | **Grafo de identidade** | na ingestão, quando um token chega junto de uma pessoa | "o token T é do contato C", com a porta e a confiança; nunca toca evento; revogável |
| 2 | **Resolução na leitura** | em toda consulta que passa pelas funções de leitura | nada; vínculo revogado deixa de resolver na consulta seguinte |
| 3 | **Costura** | diariamente, sobre o dia anterior, e à mão por runbook | o contato no evento cru de navegação do dia anterior |
| 4 | **Fusão de pessoas** | próximo passo | — |

### O grafo

- **Tokens fortes**: o identificador first-party do visitante e o identificador da ferramenta de analytics anterior.
  Outros (identificador de cliente do GA, sessão, e-mail) estão previstos e não são escritos como vínculo forte.
- **Portas que semeiam** e a confiança de cada uma: checkout (alta), login (alta), formulário (média), e-mail visto em
  telemetria (baixa). A confiança só sobe.
- **Um token nunca funde duas pessoas.** Num aparelho compartilhado, a leitura escolhe o vínculo de maior confiança.
- **Quem se opõe à medição não semeia**, e a oposição revoga os tokens de navegador já gravados.

### A leitura é o reconhecimento de verdade

Um evento resolve para uma pessoa pela primeira regra que casar:

1. o contato gravado no evento;
2. o identificador first-party, pelo grafo;
3. o identificador anônimo, pelo grafo;
4. outro evento da mesma sessão que já resolveu;
5. a fusão por e-mail, se o contato foi fundido.

É retroativo por construção: o vínculo criado hoje resolve o page view de 90 dias atrás na próxima consulta, sem
`UPDATE`. Painel e contagem de pessoa única leem daqui.

### A costura

A costura só materializa o que a leitura já vê, para quem lê a tabela crua (réguas, consultas avulsas). Roda uma vez por
dia, sobre o dia anterior:

- o dia é lido em **janelas de uma hora**; dentro de cada hora, passadas com teto de gravações até esgotar;
- antes de cada statement o timeout é recalculado com o tempo que resta à função, com margem; nenhum statement fica vivo
  depois que a função termina;
- cada hora concluída é carimbada; a retentativa pula as horas prontas, e um parâmetro permite refazer;
- uma segunda rodada diária termina o que a primeira não alcançou;
- um runbook de diagnóstico, rodado antes de qualquer costura manual, aponta token degenerado (um token ligado a milhares
  de contatos), caso em que não se aplica.

### O que "pessoa única" quer dizer

Enquanto a fusão não existir, dois e-mails da mesma pessoa são dois contatos, e "pessoa única" quer dizer **contato
único**. Quem se opôs é contado por um hash diário (IP, user agent e host com um sal que troca à meia-noite), por dia,
e nunca entra nas quatro peças.

## Atribuição

### Captura: o web SDK first-party

- **Um cookie first-party**, servido do mesmo domínio da página, sem gerenciador de tags. Quem usa bloqueador de
  anúncio continua atribuído, porque o script não vem de domínio de terceiro.
- **Primeiro clique** é gravado uma vez e nunca mais, inclusive quando a primeira chegada foi direta; deixar vazio no
  direto faria o primeiro clique pago meses depois virar "o primeiro".
- **Último clique não direto** é sobrescrito a cada clique novo; chegada direta não sobrescreve nada.
- **Clique** é uma chegada que se identifica: qualquer UTM, um identificador de clique de mídia paga ou, na falta dos
  dois, um referrer de fora do domínio. Validade de um ano nos dois.
- **A grafia é a que o banco entende**, não a do GA4: o direto é gravado num valor que a regra de canal reconhece. A
  primeira versão gravava a busca orgânica com um valor que a regra classificava como mídia paga antes de chegar no
  orgânico: todo o SEO ia para mídia paga, sem erro e com número plausível. O revisor pegou, e a regra virou teste.

### Regra de canal: uma só, em dado

- A regra de canal e o detalhamento de mídia paga moram num **arquivo de dados versionado** no Zé Spot.
- As funções do banco do Zé Spot e as macros do dbt da plataforma de dados são **geradas** desse arquivo por script.
  Testes dos dois lados prendem o código gerado ao arquivo, e uma paridade diária em dado real compara os dois
  resultados.
- Um arquivo de casos de teste acompanha a regra.
- A área logada do produto sem campanha própria é classificada como "Produto", e não como tráfego direto.

### Modelos

| Modelo | Regra |
|---|---|
| Primeiro clique | o primeiro canal do caminho |
| Último clique não direto | o último canal do caminho que não é direto |
| Orientado a dados (DDA) | cadeia de Markov sobre os caminhos de toque até a venda; o crédito de cada canal é o efeito de removê-lo do grafo |

Nos três modelos, o caminho é lido **sem o Direto** (salvo se não houver outro canal) e, em seguida, **sem o Orgânico**
(salvo se só houver ele): um último clique direto ou orgânico não vence outro canal do caminho.

### O job de atribuição orientada a dados

```mermaid
stateDiagram-v2
    [*] --> Toques
    Toques --> Chegadas: ok
    Toques --> Pausa1: falhou
    Pausa1 --> Toques: nova tentativa
    Chegadas --> Modelo: ok
    Chegadas --> Pausa2: falhou
    Pausa2 --> Chegadas: nova tentativa
    Modelo --> [*]: créditos gravados
    Modelo --> Pausa3: falhou
    Pausa3 --> Modelo: nova tentativa
```

- **Toques**: semeia os toques de cada caminho, em lotes;
- **Chegadas**: semeia as visitas, em janelas;
- **Modelo**: lê os caminhos, roda o Markov e grava os créditos por canal.

Até novembro de 2026 as três etapas rodavam numa só invocação, que já levava 732 s dos 900 s possíveis; o modelo herdava
o tempo que sobrava dos semeios. Com uma máquina de estados, cada etapa tem a sua invocação, a sua nova tentativa e o
seu alarme, e o modelo volta a ter o tempo inteiro.

Em novembro de 2026 ficou decidido que o modelo orientado a dados passa a morar só na plataforma de dados da empresa, e
o job do Zé Spot é desligado depois que ela deixar de ler os créditos daqui.

## Investimento e retorno

- **Investimento por hora**: o orquestrador de dados lê as APIs de Google Ads, Meta, Microsoft Ads, TikTok e OpenAI de
  hora em hora e entrega o custo por campanha e hora por uma rota autenticada. A rota responde o que o banco gravou.
- **Reconciliação diária**: os sete dias fechados do warehouse são reenviados; uma view compara as duas fontes e o vigia
  diário aponta a diferença.
- **Métricas**: CPL, CAC e ROAS por canal sobre o lead novo; ROAS é receita sobre investimento; awareness e performance
  separadas pelo objetivo da campanha.
- **Distinct por hora não soma**: a soma das pessoas únicas de cada hora não bate com as pessoas únicas do período; o
  payload leva um aviso explícito e a tela o mostra.
