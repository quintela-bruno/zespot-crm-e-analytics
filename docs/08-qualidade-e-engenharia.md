# 08 · Qualidade e engenharia

Retrato de novembro de 2026.

## O método: especificação e teste antes do código

Desde setembro de 2026 o Zé Spot segue **desenvolvimento orientado a especificação (SDD) com TDD**, cobrado por
máquina. Nada que toque funções, migrations ou telas de analytics entra sem uma especificação apontada e sem um teste
que falhou antes da mudança.

```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontFamily": "Segoe UI, Helvetica, Arial, sans-serif", "fontSize": "14px", "primaryColor": "#EEF2FF", "primaryTextColor": "#0F172A", "primaryBorderColor": "#6366F1", "lineColor": "#64748B", "clusterBkg": "#F8FAFC", "clusterBorder": "#CBD5E1", "edgeLabelBackground": "#FFFFFF", "tertiaryColor": "#F1F5F9"}, "flowchart": {"curve": "basis", "wrappingWidth": 150, "nodeSpacing": 28, "rankSpacing": 36, "padding": 10}}}%%
flowchart LR
    spec["specify: spec.md"] --> clar["clarify, quando há decisão do dono"]
    clar --> plan["plan: plan.md"]
    plan --> tasks["tasks: tasks.md"]
    tasks --> red["teste escrito e vermelho colado na spec"]
    red --> impl["implement"]
    impl --> delta["delta da spec viva, se a capacidade tem uma"]
    delta --> an["analyze"]
    an --> pr["PR com o nível de risco declarado"]

    class spec,plan,tasks,delta dados
    class clar canal
    class red,an seg
    class impl app
    class pr destaque
    classDef canal fill:#E0F2FE,stroke:#0284C7,color:#0C4A6E,stroke-width:1.5px
    classDef app fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:1.5px
    classDef dados fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:1.5px
    classDef seg fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:1.5px
    classDef destaque fill:#4F46E5,stroke:#312E81,color:#FFFFFF,stroke-width:2px
```

| Peça | Como funciona |
|---|---|
| **spec-kit** | versão fixada de propósito; dois templates sobrescritos invertem o padrão do kit, que trata teste como opcional, para "testes obrigatórios e primeiro" |
| **Seções obrigatórias da spec** | ficha de métrica (o que conta, o que entra, o que fica de fora, que data ancora, grão, denominador) sempre que a feature produz número; evidência com a saída real do vermelho, do verde e dos mutantes |
| **Constituição** | oito artigos, cada um nascido de um caso real documentado: test-first; teste com dono; contrato dos dois lados; inglês em todo nome; nome vivo muda por expand/contract; medir antes de afirmar; degradar por parte; a verdade atual mora na spec viva |
| **Régua de risco** | L1 (só conteúdo: copy, cor, ligar/desligar), L2 (código em superfície existente sem tráfego externo: teste que reprova na `main`, duas execuções), L3 (superfície nova, Lambda nova, migration em objeto vivo ou rota com tráfego: contrato obrigatório, análise antes da PR, mutantes capados em 12 em duas rodadas e revisor cético) |
| **Spec viva** | a pasta de cada feature é histórico; o que uma capacidade faz hoje mora numa spec viva, que só muda por delta (ADDED, MODIFIED, REMOVED) arquivado na mesma PR. Medido antes da regra: metade das pastas de spec citava código que já tinha mudado |
| **Numeração por carimbo** | feature e migration são nomeadas pelo carimbo de data e hora, nunca pelo "próximo número": duas branches paralelas escolhiam o mesmo número |

Em novembro de 2026 havia cerca de 1.280 pastas de especificação no repositório.

## Testes

| Tipo | Ferramenta | Escala |
|---|---|---|
| Unitário e de contrato do backend | pytest | cerca de 1.450 arquivos de teste em Python |
| Front | Vitest, em 3 shards | cerca de 230 arquivos de teste |
| Banco | replay da história inteira de migrations num PostgreSQL limpo, mais gates em SQL | toda PR |
| Migration | teste de forma sobre o texto da migration (chave, `GRANT`, ausência de identificador pessoal) | toda migration que depende de estado ou privilégio de produção |
| `deploy.sh` | o script lido como texto: timeout, memória, agenda, retentativa, alarmes | toda função com agenda |
| Mutação | baterias de mutantes por feature L3 | mais de 100 scripts de mutantes |
| Caracterização | spec retroativa e teste que fixa o comportamento atual de código legado antes de mexer | as funções herdadas sem teste |

Duas medições motivaram regras:

- **262 testes versionados nunca tinham rodado**, entre eles os 156 da porta de entrada de todo o pipeline de eventos.
  Daí o artigo "teste tem de ter dono": arquivo que o `testpaths` não alcança não existe.
- **O replay roda como superusuário num banco montado só pelas migrations**, então asserção que depende de estado ou
  de privilégio de produção é invisível a ele. Daí o teste de forma sobre o texto da migration e o ensaio no clone de
  produção.

## Gates de CI

O job `SDD` e os vizinhos reprovam, entre outros, quando:

| Gate | Reprova quando |
|---|---|
| Spec do diff | a PR toca função, migration ou tela de analytics sem apontar uma spec |
| Vermelho antes | os testes da PR **passam** com o código de antes dela, ou dão resultados diferentes em duas execuções; vale para pytest e Vitest |
| Teste obrigatório | a PR toca superfície vigiada sem teste e sem declarar por quê |
| Teste com dono | arquivo de teste novo fica fora do `testpaths` |
| Catraca de spec | a PR toca superfície legada sem escrever a spec dela, ou a lista de dívida cresce |
| Spec viva | superfície de spec viva tocada sem delta arquivado; spec viva editada à mão |
| Régua L3 | spec que se declara L3 sem pasta de contratos ou sem registro de mutantes; a dívida antiga fica numa lista que só encolhe |
| Lambda nova declarada | função nova sem `deploy.sh`, sem entrada no workflow de deploy ou sem declaração no corpo da PR |
| Carga no pico | mudança de agenda, concorrência, timeout, retentativa ou lote de job do banco sem a conta do pico |
| Migration imutável | migration já mergeada é editada, removida ou renomeada (comparação em bytes) |
| Lint de migration nova | meta-comando de cliente, `CONCURRENTLY` misturado com outros statements, transação sem fechamento, nome fora do padrão |
| Schema de eventos | tabela de evento sem índice, partição ou linha no catálogo, ou legado crescendo |
| Catálogo × allowlist | evento aceito pelo receptor e ausente do catálogo, ou vice-versa |
| Nomes em inglês | nome novo fora da taxonomia; a lista de nomes legados só encolhe |
| Catracas de front | erro novo de `tsc` ou de ESLint em qualquer arquivo; reprova também quando o número melhora e a linha de base não foi regravada |
| Fila de tarefas | tarefa fora de forma, ou tarefa concluída que não saiu |
| Workflows | erro de sintaxe ou de expressão nos workflows do GitHub (actionlint) |

**Todo gate reprova alto em vez de passar vazio.** Gate que não consegue resolver o diff sai com erro, porque "audit
que dá verde sem resolver a base do diff é pior que audit nenhum: ele dá confiança". Um script de preflight roda todos
os gates do job `SDD` localmente, em segundos, antes do push.

## Convenções

- **Inglês em todo nome** (tabela, coluna, função, evento, chave de payload, Lambda, papel), na taxonomia da plataforma
  de dados; **português em toda a interface** e nos commits (conventional commits em português).
- **Expand/contract** para nome vivo: cria o novo, escreve nos dois, faz backfill, lê o novo, apaga o velho.
- **Contrato dos dois lados**: o tipo do payload no front e a validação no backend nascem na mesma PR.
- **Design system único**: cabeçalho padrão com a ação primária, componentes próprios em Tailwind, ícones de uma
  biblioteca só, nenhuma cor cravada fora da paleta (um teste cobra).
- **Mobile a 390 px** fica pendente da validação no aparelho em toda PR de front, e isso se escreve na PR.

## Desenvolvimento com IA

O projeto começou como protótipo gerado em Lovable e foi reescrito sobre AWS. Desde então a maior parte do
desenvolvimento é feita em sessões com agentes de IA (Claude Code), dirigidas pelas pessoas do time. O repositório é
organizado para isso:

- um arquivo de instruções na raiz guarda os contratos do front (tabelas, funções do banco, campos de cada nó do canvas);
- a documentação perene tem sete documentos com um dono cada e um índice que diz qual abrir para cada pergunta;
- a constituição e os gates transformam regra em verificação de máquina, para que a sessão do agente e a revisão
  humana sejam cobradas pelo mesmo critério;
- toda decisão vira um arquivo próprio, com data, quem decidiu e o número que a fechou (mais de 100 em novembro de
  2026).
