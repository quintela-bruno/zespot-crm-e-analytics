# 06 · Segurança e privacidade

Retrato de novembro de 2026.

## Autenticação e autorização

| Superfície | Como se autentica | Observação |
|---|---|---|
| Painel | Cognito (JWT) com MFA, e login com Google do Workspace corporativo | uma guarda de pré-cadastro recusa qualquer conta fora do domínio da empresa; contas Google entram como leitoras |
| API administrativa | JWT do Cognito em toda rota | uma porta única para o front; nenhuma rota do painel fala direto com o banco |
| Porta de pagamento | HMAC-SHA256 do corpo, segredo próprio | só o backend afirma que dinheiro mudou de mãos |
| Rotas entre sistemas (investimento de mídia, pedido de exclusão LGPD, transacional) | HMAC com **um segredo por porta** | o segredo de uma porta nunca vale em outra |
| Portas anônimas (site, checkout, conta, page view, formulário) | sem credencial; allowlist de nomes de evento, allowlist de origem, honeypot e WAF | a resposta é sempre 202, para a porta não virar oráculo de quem testa |
| Banco | autenticação IAM (`rds-db:connect`), um papel de banco por função | nenhuma senha de banco no GitHub nem em variável de ambiente |
| Deploy | GitHub Actions por OIDC, permissão condicionada a tag do recurso | nenhuma chave fixa da AWS no repositório |

## Menor privilégio no banco

- **Um papel por função**, com só o que ela precisa. A rota de pedido de exclusão, por exemplo, conecta com um papel
  que tem apenas `EXECUTE` numa função: não lê nem escreve tabela nenhuma.
- **A regra mora no banco**: funções `SECURITY DEFINER` com `search_path` fixo fazem a escrita numa transação; a
  Lambda autentica, confere a forma e traduz a resposta.
- **Função nova nasce fechada.** No PostgreSQL, função nova é executável por `PUBLIC`; isso já foi achado em produção.
  A convenção é revogar na mesma migration, e um teste lê a migration como texto para conferir o `GRANT`.
- **Tabela nova sem `GRANT` ao escritor fica latente** até o primeiro evento falhar. O padrão de migration exige o
  `GRANT` junto da criação.
- **Leitura humana para medição** passa por uma função que aceita só consultas nomeadas de uma allowlist versionada,
  com parâmetros. SQL livre no evento não é aceito, e isso não é configurável.

## Segredos

- Segredos de HMAC e credenciais de terceiros ficam no **SSM Parameter Store** ou no **Secrets Manager**, um por porta.
- A função lê o segredo com cache de 5 minutos: a rotação não exige novo deploy.
- Segredo vazio ou ilegível responde 503: a função nunca autentica "por falta".
- O `deploy.sh` cria o segredo só quando falta, por arquivo com permissão restrita, sem imprimir o valor; a policy da
  função lê **um** segredo, pelo nome completo.
- Antes de cada deploy do front há uma verificação de que nenhum segredo foi parar no bundle público.

## Rede e borda

- O banco não tem endpoint público e vive em subnets privadas.
- Tudo que é público passa por **CloudFront + WAF**: limite de taxa por IP, regras gerenciadas
  (XSS, SQL injection, LFI, RFI, entradas sabidamente maliciosas, reputação de IP).
- A CloudFront injeta um **cabeçalho secreto de origem** que a função confere; quem chama a URL crua do API Gateway,
  sem passar pelo WAF, recebe 403.
- O painel é servido com CSP e HSTS.

## Pipeline obrigatório para endpoint público

Toda feature que expõe endpoint público segue um roteiro fixo:

| Etapa | O que se exige |
|---|---|
| Controles | rate limit (por IP e por e-mail quando cabe), honeypot invisível com sucesso falso, whitelist de campos, sanitização (truncar texto, remover bytes nulos, limitar listas), log forense de IP, user agent e hora, cabeçalho `Retry-After` no 429 |
| Pentest antes do deploy | bateria por `curl`: excesso de requisições, honeypot preenchido, XSS como texto literal, SQL injection, corpo vazio, payload grande, e-mail inválido, origem maliciosa |
| Depois do deploy | monitoramento dos alertas de segurança por 30 minutos e comparação com a linha de base de saúde dos formulários |

## Vulnerabilidades e dependências

- **Amazon Inspector** varre as 8 funções expostas à internet. Falha crítica nova, com correção ou exploit público, vira
  uma mensagem por dia no canal de alertas; o resto entra na revisão quinzenal.
- **Dependabot** com alertas ligados. A PR automática de correção fica desligada de propósito: a correção sai por PR
  normal, que passa pelos gates de especificação e teste.

## LGPD

### Base legal e estados de consentimento

Todo evento carrega um estado de consentimento: `granted`, `legitimate_interest` ou `objected`. Leitura ilegível ou
ausente vira `legitimate_interest`, nunca `granted` nem `objected`. A regra é uma só, com testes que comparam as cópias
em cada emissor (tag, script de formulário, landing pages e blog).

| Uso | Base | Regra |
|---|---|---|
| Medição própria (page view, eventos, lead, pagamento) | legítimo interesse | sempre; o número nunca some do painel |
| Conversão de venda paga enviada às plataformas de anúncio | legítimo interesse, alinhado com o jurídico | para quem recusou, vai só o e-mail com hash: sem token de navegador, IP ou user agent |
| Marketing e remarketing | caso a caso | o sinal de consentimento às plataformas vai como concedido só com aceite |
| Quem se opõe | contagem anônima | um hash com sal diário (sal trocado à meia-noite e o anterior apagado); sem cookie persistente, sem grafo de identidade, sem ligar um dia ao outro; IP e user agent não são gravados |

### Registro de consentimento

O consentimento **nasce no banco do Zé Spot** e é espelhado num fornecedor de gestão de consentimento. Nada nasce lá.

| Entidade | Papel |
|---|---|
| Finalidades | catálogo canônico de finalidades de tratamento |
| Textos | versionamento **imutável** do texto por finalidade e versão |
| Vínculo formulário-finalidade | qual texto vigente cada formulário apresentou |
| Eventos de consentimento | log **append-only** com forense (IP, user agent, URL), sem retenção máxima, porque é a prova |

O status de sincronização com o fornecedor é uma coluna do próprio log, que funciona como fila. Não há SQS de
propósito: a linha nunca some, não há retenção máxima de mensagem e não existem duas fontes da verdade para divergir.
Um job a cada 5 minutos espelha o que está pendente.

### Opt-out e deny list

- Opt-out vale para **todos os canais**; uma recusa de marketing feita dentro da conversa do bot de atendimento vira
  opt-out em todos os canais, enviada na hora.
- Reconsentimento solta o opt-out só quando há aceite de marketing; nunca ressuscita um bounce.
- **Sanitização de base**: antes de todo disparo em massa, a base é filtrada contra a deny list com três guardas: o
  arquivo da deny list tem de ter menos de 26 horas, ter um piso mínimo de linhas e o corte não pode passar de 5% da
  base. Qualquer guarda que falhe aborta o disparo em vez de mandar para quem não devia.

### Retenção

| Dado | Retenção |
|---|---|
| Navegação e eventos de site | 60 meses, por parecer do jurídico; saída por `DROP PARTITION` mensal |
| Log de consentimento | sem retenção máxima, por ser a prova |
| Vínculo token → pessoa | revogável; a oposição revoga os tokens de navegador |
| Logs de função | 90 dias |

A janela de retenção foi alinhada nos quatro lugares que a aplicavam (duas funções, o padrão da função do banco e a
documentação) na mesma mudança, e o movimento foi para cima: `DROP PARTITION` não volta atrás, e aumentar a janela só
deixa de apagar.

### Pedido de exclusão

O pedido de exclusão chega por duas portas: o formulário interno do atendimento e, desde novembro de 2026, uma **rota
autenticada para o fluxo de LGPD** automatizado (ver `n8n-lgpd-anonimizacao` neste portfólio).

```mermaid
sequenceDiagram
    autonumber
    box rgb(245,245,244) Automação LGPD
        participant N as Fluxo de LGPD
    end
    box rgb(220,252,231) Zé Spot
        participant R as Rota de pedido de exclusão
        participant F as Função do banco
        participant A as Aurora
    end
    box rgb(254,243,199) Warehouse
        participant D as Plataforma de dados
    end
    N->>R: e-mail e canal, assinados com HMAC e timestamp
    R->>R: confere assinatura, janela de 300 s e forma
    R->>F: chama a única função que o papel pode executar
    F->>A: trava por hash da pessoa e procura o contato sem criar
    F->>A: grava o pedido só com o hash do e-mail
    F->>A: se o contato existe, aplica o bloqueio de todos os canais
    F-->>R: contato achado, bloqueado, duplicado
    R-->>N: resposta relida do banco
    D->>A: lê os pedidos pelo hash e pseudonimiza no warehouse
```

As propriedades que a rota garante:

- **nunca cria contato.** A porta pública de formulário criaria um contato novo para um e-mail desconhecido; um fluxo de
  exclusão acabaria criando dado pessoal;
- **idempotente em 24 horas**, por esta rota ou pelo formulário do atendimento; um lock de transação por hash serializa
  duas chamadas simultâneas da mesma pessoa;
- **o bloqueio é relido**, não presumido: contato com bounce ou reclamação volta como "não bloqueado" e o fluxo manda o
  caso a uma pessoa;
- **o hash é o mesmo do gatilho do formulário**, calculado no banco, para as duas portas convergirem.

## Ameaças tratadas

| Ameaça | Controle |
|---|---|
| Abuso de formulário e de porta pública | WAF, rate limit, honeypot, whitelist de campos, sanitização |
| Evento de dinheiro forjado | HMAC por porta, segredo rotacionável sem deploy |
| Replay de chamada assinada | timestamp no texto assinado, janela de 300 s, idempotência |
| Bypass do WAF pela URL crua | cabeçalho secreto de origem conferido pela função |
| Sondagem das portas | resposta 202 sempre; o motivo da recusa só no log |
| Escalada de privilégio no banco | papel por função, `SECURITY DEFINER` com `search_path` fixo, `EXECUTE` revogado de `PUBLIC` |
| Exposição de credencial pelo repositório ou pelo CI | OIDC, IAM auth no banco, segredos fora do repositório |
| Cadastro indevido no painel | guarda de domínio no pré-cadastro, MFA |
| Disparo para quem pediu para sair | deny list com três guardas, opt-out em todos os canais |
| Dependência vulnerável | Dependabot e Inspector, correção por PR com gates |
