# 03 · Funcionalidades

Catálogo do que o Zé Spot faz, por módulo do painel e por grupo de função do backend. Retrato de novembro de 2026.
Os nomes de função são funcionais; os nomes reais ficam fora deste documento.

## Painel web

O painel é uma SPA em React com cerca de 80 rotas (algumas são redirecionamentos de telas aposentadas, guardados por teste para não quebrar link salvo). Todo texto da interface é em português e toda tela segue o mesmo
design system (cabeçalho padrão com a ação primária, cards e tokens de cor da marca).

### Automação de marketing

| Módulo | O que faz |
|---|---|
| **Workflows (réguas)** | lista, criação e canvas visual com arrastar e soltar. O gatilho tem critério de entrada (grupos E/OU de condições por evento, propriedade do contato ou pertença a lista), critério de saída, modo contínuo ou estático e regra de reentrada (nunca, sempre, 7, 30 ou 90 dias). Botão "contar contatos aptos" antes de ativar |
| Nós do canvas | gatilho, espera (minutos, horas ou dias), envio de e-mail, envio de WhatsApp, condição (ramo por evento), definir propriedade do contato. O nó de e-mail escolhe modelo, unidade de negócio, tipo (marketing ou transacional) e o slot de cupom; o de WhatsApp escolhe modelo, plataforma de envio e o mapeamento de variáveis |
| Contagem por nó | quantos contatos estão em cada nó e quantos estão em espera, direto no canvas |
| Anti-coexistência | trilha e prioridade evitam que um contato receba duas réguas concorrentes ao mesmo tempo |
| **Campanhas** | lista de campanhas por canal, agendamento de envio em massa, painel de cada campanha com entregas, aberturas e cliques |
| **Segmentos** | público por critério ou por consulta, materializado no banco e reaproveitado por campanhas e por públicos de anúncio |
| **Modelos de e-mail** | galeria e editor por blocos. O HTML é fatiado em blocos pelas linhas da moldura de 600 px e remontado ao salvar, para que cada bloco mantenha identidade enquanto se digita. Assunto e texto de prévia ficam no próprio modelo. Confirmação antes de sair com alteração pendente ou remover bloco |
| **Transacionais** | rota de envio transacional (sem régua), usada por outros sistemas e pelo próprio painel |
| **Caixa de entrada** | o time manda e-mail com o próprio endereço de dentro do painel e a resposta volta para uma conversa compartilhada, com encaminhar, anexos, exportar conversa e marcação de não lidas |

### Captação e contato

| Módulo | O que faz |
|---|---|
| **Formulários** | construtor, lista, respostas e página pública. Cada formulário gera um bundle próprio servido pela CDN e é embutido em landing pages com uma linha. Campos de consentimento por finalidade, sinal de sucesso para a página, prévia em miniatura |
| **Contatos** | lista e perfil do contato, com linha do tempo de atividades paginada por cursor (formulários, e-mails, WhatsApp, eventos) |
| **Materiais** | biblioteca de materiais e publicação de material de aula ao vivo em modo self-service, com o formulário de captação já ligado |
| **Escolas** | lista e detalhe de escolas, com os consentimentos ligados a elas |

### Atendimento e B2B

| Módulo | O que faz |
|---|---|
| **Atendimento** | o que o aluno recebe por e-mail: abertura (humana separada de automática), clique, engajamento, funil da régua de onboarding por toque, histórico de comunicações com prévia do modelo, busca de aluno e a pesquisa de censo com comentários e exportação |
| **B2B** | parceiros, oportunidades (quadro e tabela, importação em lote), pipeline, projetos, réguas e comunicações de parceiro, formulários de parceiro, NPS e a integração de matrículas de um parceiro de ensino |

### Analytics

Desde novembro de 2026 o Zé Spot fica com o que precisa ser lido hora a hora; as análises de dia fechado passaram para a
plataforma de KPIs (ver `desco-business-plataforma-kpis` neste portfólio).

| Tela | O que mostra |
|---|---|
| **Visão geral** | funil intradiário (tráfego → contatos → leads → vendas) retratado de 5 em 5 minutos com todas as etapas no mesmo instante, metas e ritmo do dia, separação entre novos e recorrentes |
| **Operacional** | hora a hora e consolidado do dia, por unidade de negócio |
| **CRM: campanhas** | entregas, aberturas e cliques por campanha, com período personalizado lido de contadores fechados toda noite |
| **CRM: fluxos** | desempenho de cada régua e de cada nó |
| **Temporada do ENEM** | painel dedicado ao pico do exame: tráfego, lista de espera, dados da prova, comparação por canal com o ano anterior até o mesmo instante |

Regras de interface que valem para todas as telas de analytics:

- **degradar por parte**: um bloco sem dado mostra "em breve"; um bloco com erro mostra "quebrado" com o motivo; o
  resto da tela segue de pé;
- **a cor de um gráfico sai do que ele mede** (tráfego, contato, lead, venda, perda), sempre por token de tema com
  contraste mínimo de 3:1 nos temas claro e escuro;
- **contrato dos dois lados**: o tipo do payload no front e a validação no backend nascem na mesma mudança.

Antes de novembro, o painel chegou a ter telas de investimento (CPL, CAC e ROAS por canal), alcance (impressões,
engajamento e cliques nas redes, com CPM e CPC), tráfego, contatos, checkout, vendas e receita, alunos, renovação e
atendimento. Essas leituras migraram para a plataforma de KPIs.

## Backend

O backend tem cerca de 65 funções Lambda em Python e duas tarefas Fargate. Agrupadas por papel:

### Portas de entrada

| Função | O que faz |
|---|---|
| API administrativa do painel | a porta única do front: CRUD de workflows, formulários, campanhas, segmentos, modelos; leituras de analytics; perfil e linha do tempo do contato; caixa de entrada. Autenticada por JWT do Cognito |
| Receptor de eventos | portas de pagamento (assinada), checkout, conta, site, page view e produto; allowlist, honeypot, consentimento, enfileiramento |
| Submissão de formulário | recebe o formulário público, cria ou atualiza o contato, grava consentimento e semeia o grafo de identidade |
| Gerador de bundle de formulário | gera o bundle de cada formulário a cada edição, de forma assíncrona |
| Ingestão de investimento de mídia | rota autenticada por onde o orquestrador de dados entrega custo por campanha e hora de cinco plataformas |
| Receptor de tickets de WhatsApp | recebe status de mensagem, abertura e fechamento de ticket e propriedades do bot de atendimento |
| Status de aluno do contato | responde a um bot de vendas se o lead é ou foi aluno de pós-graduação |
| Registro de pedido de exclusão LGPD | rota autenticada pela qual o fluxo de LGPD registra o pedido, só pelo hash do e-mail |
| Recebimento de e-mail | resposta de e-mail chega pelo SES, é guardada em S3 e entra na conversa da caixa de entrada |

### Processamento

| Função | O que faz |
|---|---|
| Consumidores de evento (três trilhos) | pagamento, analytics web e produto, em lote, com isolamento de vazão |
| Motor de workflows | lê o barramento, avalia critérios, executa nós, injeta cupom e identificador do plano no disparo |
| Gatilhos temporais | varredura diária que transforma "faltam N dias para a data-limite" (renovação de contrato, por exemplo) em evento para as réguas |
| Costura de identidade diária | materializa o contato nos eventos de navegação do dia anterior, fatiada por hora |
| Atribuição orientada a dados | modelo de Markov sobre os caminhos de toque, em três etapas encadeadas por Step Functions |
| Materializador de segmentos | atualiza por delta quem pertence a cada segmento |
| Renovação do cache de analytics | recalcula os blocos do painel de 15 em 15 minutos; cópias da função atendem as agendas de 5 minutos |
| Fechamentos diários | fechamento de negócio, de tráfego e de público de campanha, logo depois da meia-noite |
| Engajamento de e-mail | mantém, de hora em hora, a última entrega, abertura e clique por endereço |
| Emissão de certificado | formulário → PDF → e-mail transacional, a cada minuto, com concorrência reservada |

### Saída

| Função | O que faz |
|---|---|
| Envio de e-mail | Lambda para volume normal; tarefa Fargate assíncrona para disparos grandes |
| Envio transacional | rota dentro da VPC que chama o sender de e-mail transacional |
| Dispatcher de WhatsApp | monta o payload por contato e envia pelo gateway da plataforma do modelo (dual-plataforma) |
| Gravador de eventos de envio | grava o "enviado" e o progresso da campanha vindos da fila de retorno |
| Consumidor de eventos do SES | entrega, abertura, clique, bounce e reclamação |
| Conversões server-side | venda paga, lead e entrada no checkout para Google Ads, Meta, Microsoft Ads, TikTok e OpenAI, com idempotência e modo seco |
| Públicos de anúncio | sobe segmentos para os públicos personalizados da Meta e o Customer Match do Google, por delta |
| Ingestão de leads de anúncio | puxa leads de formulários de anúncio e resolve a unidade de negócio pela campanha |

### Sincronização com a plataforma de dados

| Função | O que faz |
|---|---|
| Sync de contatos | lê o arquivo diário de contatos de marketing e faz upsert pelo identificador legado e depois por e-mail |
| Sync de alunos, bookings, metas e lead score | o padrão "Lambda burra + função no Aurora": a plataforma de dados grava um arquivo no S3, a Lambda o entrega a uma função do banco |
| Exportações | submissões de formulário, opt-outs, supressões e quem está em atendimento no WhatsApp, por delta, para o warehouse |
| Ingestão de atendimentos do DescoFlow | lê o export diário do sistema de atendimento para creditar a venda ao consultor |

### Operação, segurança e manutenção

| Função | O que faz |
|---|---|
| Runner de migration | aplica migrations dentro da VPC, guarda o hash de cada arquivo aplicado |
| Sonda de lock | antes do merge, pergunta à produção, só lendo, quem segura as tabelas que a migration vai travar |
| Vigia diário | perguntas de saúde que ninguém fazia, publicadas só quando acha algo |
| Leitura por allowlist | leitura do banco para medição: o evento nomeia uma consulta pré-aprovada, nunca SQL livre |
| Gestão de partições | cria as partições mensais à frente e aplica a retenção, em ensaio por padrão |
| Arquivamento do barramento | arquiva o barramento de eventos uma vez por mês |
| Rotação de sal diário | troca o sal do hash de visitante de quem recusou medição |
| Sanitização de base | remove da base quem está na deny list, com três guardas de segurança |
| DLQ watcher | consome as filas de mensagens mortas, classifica o motivo, arquiva em S3 e avisa no Slack |
| Alarmes no Slack e relatórios D-1 | formatação dos alarmes e relatórios diários de envio |
| Guarda de cadastro e migração de usuário | o painel só aceita conta do domínio corporativo; o usuário migra de pool no primeiro login |
| Limpeza de rate limit | limpa a tabela de controle de taxa dos formulários |

## Web SDK de atribuição

Um módulo JavaScript sem dependência (sem gerenciador de tags, sem framework), servido do mesmo domínio da página.
Grava um cookie first-party com o primeiro clique (gravado uma vez) e o último clique não direto, pela regra do GA4:
clique é chegada com UTM, com identificador de clique de mídia paga ou com referrer externo. O núcleo não lê `window`:
recebe a página e o estado como dado e devolve dado, para a regra inteira ser testada no CI sem navegador. Qualquer
propriedade (landing pages, blog, checkout, área do aluno) o carrega com uma linha.
