# 09 · Decisões e aprendizados

Retrato de novembro de 2026. O repositório registra cada decisão num arquivo próprio, com data, quem decidiu, o tema e
o número que a fechou (spec, medição ou tarefa). Abaixo, as que definem a arquitetura, resumidas.

## Decisões de arquitetura

### Aurora como fonte da verdade operacional, Snowflake como warehouse

- **Contexto:** régua e painel intradiário precisam de dado em minutos; o warehouse já existia e é a casa do BI.
- **Decisão:** o Aurora guarda o operacional e o comportamento; o Snowflake recebe o cru e enriquece.
- **Trade-off:** duas fontes para conciliar. Mitigado por uma regra simples ("o Aurora exporta o cru, o Snowflake
  enriquece"), por exportação por delta com watermark e por conciliação periódica.
- **Revisão de setembro e de novembro de 2026:** um mart D-1 e um cluster de analytics separado chegaram a ser criados
  e saíram do desenho em um dia, para não manter duas fontes alimentadas por marts. Em novembro, as telas de dia fechado
  passaram inteiras para a plataforma de KPIs; o Zé Spot ficou com o que precisa ser lido hora a hora.

### Toda porta de evento responde 202

- **Decisão:** receptor sem banco, fila, consumidor em lote; a resposta nunca diz se o evento foi gravado.
- **Por quê:** a porta não pode derrubar o checkout nem virar oráculo para quem a testa; o banco só vê lotes.
- **Custo:** "200 não é confirmação". Toda verificação é releitura no banco, e isso virou cultura (ver
  [07 · Observabilidade](07-observabilidade-e-operacao.md)).

### Do protótipo em Supabase para a AWS

- **Contexto:** o painel nasceu como protótipo gerado em Lovable, com backend em Supabase. O backend foi reescrito em
  Lambda e Aurora entre maio e julho de 2026, e o projeto Supabase foi apagado em agosto.
- **Regra de desenho da migração:** a autenticação do front passou a depender só do provedor de identidade (Cognito).
  Nada na autenticação ou no layout espera outro serviço; falha de um bloco é "em breve" ou "quebrado" naquele bloco.
- **Regra de conversão:** o que está morto não se converte, se apaga. Telas sem sucessor viraram redirecionamento
  guardado por teste; funções do Supabase sem chamador foram removidas (cerca de 8 mil linhas).

### Uma tabela por evento

- **Contexto:** três tabelas largas misturavam eventos de natureza diferente, sem índice nem partição por evento.
- **Decisão:** schema `events` com uma tabela por evento e uma linha do tempo comum (quem, quando, onde); o payload fica
  na tabela do evento. Um gate reprova tabela fora do padrão e uma lista de legado só encolhe.
- **Efeito:** mais de 40 tabelas de evento em dois meses, cada uma com catálogo, partição e índice próprios.

### Três trilhos de ingestão

- **Decisão:** pagamento, analytics web e produto com fila e consumidor próprios.
- **Por quê:** isolar vazão. Os consumidores novos nasceram como cópia byte a byte do original (caracterização), e a
  poda do original só veio depois do corte provado.

### Upgrade do PostgreSQL de 15 para 18, não para 16

- **Medição:** as três versões candidatas eram alvo direto de upgrade, sem salto intermediário, então custavam a mesma
  janela. A janela é o custo real de um upgrade, não a distância entre versões.
- **Decisão:** ir para a 18, que compra suporte até 2031 pelo mesmo trabalho que a 16 compraria até 2029. Feito por
  blue/green.

### Migration por carimbo de data e hora

- **Contexto:** duas branches paralelas escolhiam o mesmo "próximo número"; quem mergeava depois renumerava.
- **Decisão:** a série numerada fechou; migration nova é nomeada pelo carimbo UTC do segundo em que foi criada, com
  lint que recusa carimbo inventado (no máximo um dia no futuro). O runner aplica por conjunto, e migration mergeada é
  imutável byte a byte.

### Conta e região num único arquivo

- **Contexto:** conta e região estavam declaradas em dezenas de scripts de deploy e workflows, e a migração para a
  conta dedicada exigia trocá-las de forma revisável.
- **Decisão:** um arquivo de mapeamento diz conta e região de cada recurso; os scripts perguntam a ele; um teste
  reprova número de conta escrito em outro lugar.
- **Efeito:** a migração para a conta dedicada virou uma linha revisada por recurso.

### Conversões de venda pelo servidor

- **Contexto:** o sinal de "compra" do navegador nasce na geração do Pix e do boleto, antes do pagamento, e as
  plataformas de anúncio precisam da venda confirmada para otimizar lance.
- **Decisão:** a compra confirmada vai às plataformas pelo servidor, com os parâmetros de anúncio da jornada; o
  navegador para de mandar a geração como compra. Depois vieram lead, contato e entrada no checkout, por plataforma e
  por unidade de negócio, com braços medidos lado a lado (só servidor, só navegador, os dois).
- **Base legal:** legítimo interesse para a venda paga, alinhado com o jurídico; quem recusou o banner vai só com e-mail
  em hash.

### Segredo por porta, com timestamp

- **Decisão:** cada rota entre sistemas tem o próprio segredo de HMAC.
- **Por quê:** pendurar uma rota nova numa função existente obrigaria a compartilhar segredo entre sistemas ou a somar
  domínios num papel de banco. Lambda nova, papel novo, segredo novo.

### O log de consentimento é a própria fila

- **Decisão:** o status de sincronização com o fornecedor de consentimento é uma coluna do log append-only; não há SQS.
- **Por quê:** a linha nunca some, não há retenção máxima de mensagem e não existem duas fontes da verdade.

## Decisões de custo e capacidade (novembro de 2026)

Uma revisão de custo e capacidade da conta de dados gerou um conjunto de decisões sobre o Aurora do Zé Spot:

| Decisão | Por quê | Trade-off registrado |
|---|---|---|
| Armazenamento I/O-Optimized | o I/O cobrado por operação pesava no custo do banco; no I/O-Optimized ele deixa de ser cobrado à parte | instância e GB ficam mais caros; voltar só é permitido depois de 30 dias; reavaliar em 3 meses, porque o volume cresce cerca de 60 GB por mês |
| Réplica Serverless v2 de 0,5 a 16 ACU, prioridade de promoção 2 | tirar a leitura das telas do writer; na prioridade 2 a réplica escala pela própria carga e pode descer ao mínimo | num failover, a réplica é promovida com a capacidade em que estiver e escala a partir dela |
| Cache de analytics de volta ao writer | a média medida da réplica nas primeiras horas foi de 2,7 a 2,9 ACU, muito acima do estimado, e quem a segurava era o recálculo do cache | o writer volta a carregar o recálculo; a réplica fica para as telas e de reserva |
| Clone de ensaio com grupo de parâmetros próprio | o clone herdava da produção a replicação lógica (ligada por causa do blue/green), o que impede a pausa automática | nenhuma migration dependia de replicação lógica: conferido por busca em todo o histórico antes de desligar |
| Atribuição em três etapas por Step Functions | a invocação única já levava 732 s de 900 possíveis, e um semeio mais lento comia o tempo do modelo | uma máquina de estados a mais para operar, com custo desprezível |
| Menos log nas portas de maior tráfego | a porta de eventos escrevia quatro linhas por evento aceito, em dezenas de milhões de chamadas por mês; o caminho feliz passa a logar só sob uma variável ligada | linha de log contada por filtro de métrica é interface: a mudança foi tratada como L3, com contrato das linhas e mutantes |

## Desafios de engenharia resolvidos

### Job que cresce com o volume

O job que recalcula o cache do painel foi de 24 s para 150 s em oito semanas, acompanhando o volume. Depois do
timeout, o Scheduler retenta com o padrão da AWS (185 tentativas), três por ciclo, cada uma mais lenta que a anterior,
e o banco chegou a 71 horas de CPU média em 81%. Como `pg_stat_statements` só registra statement que termina, o
diagnóstico pediu outro instrumento. **O que ficou:** toda agenda declara a política de
retentativa; jobs têm alarme de duração perto do teto e de deriva; a investigação usa CPU média e soma de duração por
função, em resolução de 1 minuto.

### O domingo do ENEM

No pico do exame, o tráfego de um domingo foi 2,4 vezes o de um sábado. A costura diária de identidade relia o dia
inteiro a cada passada e precisava caber no teto de 15 minutos da Lambda, sem statement sobrevivendo à função nem
concorrendo com a retentativa. **Solução:** o dia passou a ser lido em janelas de uma hora; o timeout é recalculado
antes de cada statement com o tempo que resta; cada hora concluída é carimbada e a retentativa pula as horas prontas;
uma segunda rodada diária termina o que a primeira não alcançar.

### Painel de pico com cem vezes o volume comum

O painel da temporada do ENEM passou a atualizar a cada 5 minutos. No pico, com volume cem vezes maior que o de um dia
comum, cada rodada levava 280 s e usava quase 30% do writer. **Solução:** fila e cópia de função
próprias para o painel do pico, teto de 120 s por passo e uma regra nova, cobrada pelo CI: toda mudança de agenda,
concorrência, timeout, retentativa ou lote de job do banco traz a conta do pico.

### Concorrência de CD no GitHub Actions

O GitHub guarda um único run pendente por grupo de concorrência: dois merges seguidos e um "re-run" de um CD antigo
podem cancelar o CD da ponta da `main` sem nenhum job. **Solução:** no fim de cada CD, um passo
compara o commit publicado com a ponta da `main` e, se nenhum outro CD está ativo, dispara um novo por
`repository_dispatch`.

## Lições

1. Contador de aplicação não é prova de escrita.
2. 200 e 202 não são confirmação.
3. "Mergeado" no GitHub não quer dizer "está na `main`".
4. Migration aditiva atravessa a janela do deploy; `RENAME` e `DROP` não.
5. Migration mergeada é imutável; o replay reconstrói o esquema, não o dado.
6. Teste que o runner não alcança não existe.
7. Gate que dá verde sem resolver o diff é pior que gate nenhum.
8. Arquivo em que todo mundo escreve no mesmo lugar conflita por desenho.
9. A conta de carga se faz com o volume do pico, não do dia comum.

## Próximos passos registrados

- reavaliar a réplica depois da temporada do ENEM (dezembro de 2026) e o armazenamento I/O-Optimized até fevereiro de
  2027, com o consumo real medido;
- fusão de pessoas: dois e-mails da mesma pessoa ainda são dois contatos; até existir a fusão, "pessoa única" quer dizer
  contato único;
- concluir a virada de todo o envio de e-mail para a conta dedicada;
- seguir a saída das tabelas legadas de evento e dos nomes legados, que só encolhem.
