# 07 · Observabilidade e operação

Retrato de novembro de 2026.

## Princípios

Três frases que o projeto pagou para aprender, e que mudam como se opera:

1. **Status 200 ou 202 não confirma escrita; só a releitura confirma.** As portas respondem 202 por desenho, e o
   motivo da recusa fica no log.
2. **Contador de aplicação não é prova de escrita.** Um disparo registrou mil envios sem erro e gravou três linhas: um
   statement com erro aborta o lote inteiro. Depois de todo disparo e todo backfill, `count(*)` no banco.
3. **Alarme que existe e não avisa não é alarme.** Um alarme de CPU existia havia meses quando o banco passou três
   dias acima de 80%, e não tocou.

## Dois canais de alerta

| Canal | Origem | Formato |
|---|---|---|
| Alarmes do CRM | os alarmes históricos do projeto, formatados por uma função própria com um catálogo de verbetes | uma mensagem por alarme no canal do time de CRM |
| Canal comum de alertas da conta | padrão compartilhado por todos os projetos do time na conta de dados (n8n, DescoFlow, plataforma de KPIs, Zé Spot, Airflow) | thread por problema, com gravidade e pista do erro |

O padrão comum, aplicado ao Zé Spot em outubro de 2026:

- **duas gravidades**: crítico (o sistema para ou perde dado: Slack e e-mail) e atenção (vai parar se ninguém agir:
  só Slack). A gravidade mora numa tag do alarme, e o texto (problema, fato, impacto, ação, unidade) mora na descrição;
- **uma thread por problema**. O "resolvido" chega na mesma thread; se o alarme volta em até 1 hora, a thread reabre;
  um crítico aberto há 30 minutos recebe um único lembrete;
- **todo alarme de Lambda traz a pista**: as linhas de erro do log da função na janela do alerta, agrupadas, o request
  ID e o link do log naquele horário;
- **toda mensagem termina com uma frase pronta** para pedir a investigação a um agente de IA, que segue um roteiro de
  investigação documentado;
- **revisão quinzenal** no canal, em três blocos: alarmes que tocaram 3 vezes ou mais e os quebrados; segurança
  (Inspector e Dependabot); custo.

## Catálogo de alarmes

| Grupo | Alarmes | Limite |
|---|---|---|
| Banco, writer | disco local baixo (crítico), memória baixa, deadlocks | disco abaixo de 5 GB; memória com janela curta para ver o vale de 2 minutos |
| Banco, réplica Serverless | atraso de réplica, réplica no teto de capacidade | atraso acima de 5 s; acima de 90% do máximo de ACU por 15 minutos |
| APIs | latência e erros do formulário, latência das portas de evento | p95 acima de 1 s no formulário (normal ~130 ms); mais de 15 erros 5xx em 15 min; p95 acima de 500 ms nas portas (normal ~50 ms) |
| Firehose | falha de entrega do histórico de analytics | qualquer falha |
| Agendas | regra do EventBridge que falhou; entrega do grupo do Scheduler | qualquer falha de alvo, invocação descartada ou throttle em 5 min |
| Lambdas, erro | um alarme por função (cerca de 46) | mais de 2 erros em 15 min; **1 erro** para job agendado com retentativa 0 ou 1, lido da configuração a cada execução do script |
| Lambdas, duração | perto do teto e deriva | máxima numa hora acima de 80% do timeout da função; p90 do dia acima de 50% do timeout, para jobs agendados na VPC |
| Jobs específicos | costura de identidade sem rodar; duração do cache de analytics | nenhuma invocação em 48 h com a agenda ligada; máxima acima de 120 s |
| Login do painel | falha real na migração de usuário | 1 ou mais em 15 min, filtrando senha errada, usuário inexistente e desafio pendente, que não são falha |
| Atribuição | falha da máquina de estados | qualquer falha depois da nova tentativa |

Os limites de duração e de erro **acompanham a configuração**: o script de alarmes lê o timeout e a retentativa de cada
função quando roda, e uma função nova ganha alarme de erro na execução seguinte, pela tag da aplicação.

## Rotinas automáticas

| Rotina | Quando | O que faz |
|---|---|---|
| DLQ watcher | contínuo | consome as filas de mensagens mortas, classifica o motivo, arquiva em S3 e avisa no Slack. **Redrive manual é proibido**: a reinjeção passa por script e por decisão registrada |
| Vigia diário | 05:00 | perguntas de saúde que ninguém fazia (ex.: diferença entre o investimento por hora e o fechado no warehouse); publica só quando acha algo |
| Relatórios D-1 e D-15 | manhã | resumo de envios no Slack |
| Conciliação com a ferramenta de analytics anterior | diária, durante a transição | evento a evento, lendo as quebras de série do catálogo |
| Validação Aurora × Snowflake | periódica | amostra de contatos comparada entre as duas fontes |
| Revisão quinzenal | segunda-feira, a cada 14 dias | alarmes ruidosos ou quebrados, segurança e custo |

## Runbooks e diagnóstico

- **Runbooks versionados**: mais de 200 em `aurora/runbooks/`, um por operação (reinjeção de fila, costura manual,
  troca de versão de régua com caminho de volta, backfill). Runbook que muda dado tem teste, e o diretório está no
  `testpaths` do pytest.
- **Documento de diagnóstico**: uma tabela "sintoma → primeira suspeita → como confirmar em um comando", e as
  armadilhas por família (migration, identidade, telemetria, CI, deploy, front, dado jurídico, warehouse, processo).
- **Padrões do Aurora**: um documento com mais de 35 regras obrigatórias antes de qualquer função, migration ou SQL que
  escreve no banco, cada uma ligada ao caso real que a motivou (ex.: `UPDATE` em massa só com `IS DISTINCT FROM`, para
  não gerar bloat; `jsonb_set` com nulo apaga o valor inteiro; `<>` contra nulo some da guarda).
- **Carga no pico**: antes de mudar frequência, janela, concorrência, timeout, retentativa ou lote de um job que toca o
  writer, projeta-se o custo da rodada para o volume do pico, contra o writer de 2 vCPU. Desde novembro de 2026 o CI
  cobra essa conta.

## Rotina de sessão

O desenvolvimento é feito em sessões com agente de IA, e a operação também. Cada sessão segue um ritual documentado:

1. clona a `main` (nunca trabalha numa árvore montada), lê o índice da documentação e a fila de tarefas;
2. abre o documento do tema antes do primeiro comando, não depois do primeiro erro;
3. respeita um orçamento de sessão;
4. fecha atualizando o documento dono do que aprendeu e removendo da fila a tarefa resolvida, na mesma PR.

A **fila** é uma pasta com um arquivo por tarefa (data, dono, uma linha de descrição, documento relacionado); tarefa
concluída sai por `git rm`. O formato nasceu de um changelog compartilhado que conflitava por desenho: todo mundo
escrevia no mesmo lugar.

## Casos que moldaram a operação

| Quando | Desafio | O que ficou |
|---|---|---|
| ago/2026 | o job de cache de analytics cresceu de 24 s para 150 s em oito semanas, acompanhando o volume; depois do timeout, a retentativa padrão do Scheduler (185) multiplicava a carga e manteve 71 horas de CPU média em 81% | toda agenda declara `RetryPolicy`; alarme de duração e de deriva; `pg_stat_statements` não vê statement cancelado, então a investigação usa CPU média e soma de duração por função |
| set/2026 | ordem entre schema, permissões e código num deploy contínuo com mais de 1.000 migrations | migration sempre antes do código; nome vivo muda por expand/contract; `CREATE OR REPLACE` preserva ACL |
| nov/2026 | o painel da temporada do ENEM passou a atualizar a cada 5 minutos, no volume de pico (100 vezes o comum), usando quase 30% do writer | fila e cópia de função próprias para o painel do pico; gate de "carga no pico" no CI |
| nov/2026 | o domingo do ENEM teve 2,4 vezes o tráfego de um sábado, e a costura diária de identidade precisava caber no teto de 15 minutos | a costura passou a ler o dia em janelas de uma hora, com timeout por statement e retomada por hora |
