# FOCUS OS — escopo do protótipo

## Propósito

Transformar ideias e objetivos em uma rotina organizada, com apoio de planejamento, agenda, execução focada e revisão diária.

## Princípios

- IA propõe; a pessoa aprova.
- A agenda deve respeitar compromissos fixos, capacidade e descanso.
- A próxima ação deve estar clara.
- Planejar, executar, medir e revisar formam um ciclo.
- O produto não deve incentivar ocupação integral da agenda.

## Funcionalidades já presentes no protótipo HTML

| Área | Comportamento |
|---|---|
| Hoje | Guia do dia: card Agora (bloco/subtarefa atual, restante, progresso, próximo), tempo livre, lista do dia com rotinas e tarefas |
| Planejar | Entrada e organização de atividades, subtarefas por tarefa, atalho para nova rotina, mover tarefa que não cabe |
| Agenda | Visualização temporal escura: rotinas como contêiner com subtarefas indentadas, pausas visíveis, prioridade por cor, estouro sinalizado |
| Foco | Cronômetro Pomodoro e tarefa atual |
| North Star | Acompanhamento de objetivo financeiro + simulador de aportes (taxa/aporte editáveis, cenários, data estimada), separado do saldo real |
| Encerrar | Revisão e pendências do dia |
| Perfil | Preferências, horários, rotinas recorrentes e dados locais |

## Agenda e rotinas recorrentes

- Horários são armazenados como texto `HH:mm` e convertidos para minutos sem aplicar deslocamentos de fuso ao relógio.
- O perfil permite criar, editar e remover rotinas recorrentes.
- Recorrência disponível: todos os dias, dias úteis, fins de semana ou dias personalizados.
- Cada rotina pode ter data inicial e data final opcional.
- As ocorrências são projetadas na agenda conforme o dia da semana e o intervalo de datas; não são criadas cópias duplicadas no armazenamento.
- A edição atual altera a série recorrente inteira; edição isolada de uma única ocorrência e exceções por data ainda não estão implementadas.
- A agenda amplia sua escala visual para mostrar rotinas antes do horário habitual de acordar ou depois do horário habitual de dormir.
- Tarefas pontuais cadastradas em Planejar continuam associadas a uma data específica; a recorrência aplica-se às rotinas cadastradas no Perfil.
- Rotinas têm subtarefas-template (`subs`) distribuídas em sequência dentro do bloco, com pausas configuráveis entre elas (padrão 10min; 20min após 90min de foco). A conclusão de subtarefa de rotina é por ocorrência (`subDone[routineId|data|subId]`); editar o template altera a série.
- Tarefas flexíveis também têm subtarefas; a duração efetiva é o maior valor entre a duração da tarefa e a soma das subtarefas com pausas.
- Pausas entre tarefas flexíveis são blocos próprios na agenda e não contam como tempo livre; não há mais buffer invisível.
- Prioridade (Alta/Média/Baixa) tem cor própria em selos e na faixa dos blocos, separada da cor da categoria.
- Subtarefas que estouram o fim do bloco da rotina são sinalizadas (contorno e aviso), nunca truncadas em silêncio.

## Limitações atuais

- Persistência em `localStorage`, limitada ao navegador/aparelho.
- Sem usuário, login ou sincronização.
- Sem integração de IA.
- Sem banco de dados central.
- Não há garantia de backup.
- Exportação existente deve ser verificada no próprio protótipo antes de ser anunciada como funcionalidade final.

## Evolução prevista

1. Validar identidade visual e experiência do protótipo.
2. Migrar para React + TypeScript preservando os fluxos.
3. Implementar Supabase Auth e PostgreSQL com RLS.
4. Implementar interpretação de linguagem natural e rascunhos de planejamento.
5. Implementar aprovação transacional do planejamento.
6. Implementar métricas e relatórios com fórmulas documentadas.
7. Implementar exportações e sincronização multi-dispositivo.

## Quadrantes (planilha de chamados)

Semântica definida pelo usuário, substituindo a planilha em quadrantes:

| Quadrante | Critério |
|---|---|
| Q1 · Crítico | Vencido ou vencendo hoje — chamado que passou do dia anterior ou é do dia |
| Q2 · Atenção | Precisa da atenção dele, um pouco menos — vai vencer; se não é Q1, cai aqui |
| Q3 · Acompanhar | Não demanda dele — cobrar orçamento, ver como está, depende de terceiros |
| Q4 · Delegar/melhorar | Não precisa ser feito na hora — delegar, automatizar, melhoria |

- Cada tarefa tem prazo (`due`, padrão = data) e quadrante manual opcional
  (`quad` 1–4; 0 = automático). Manual vence todas as regras.
- Automático, nesta ordem: vencido/hoje → Q1 (prazo manda, mesmo para itens
  de terceiros); título de terceiros (cobrar, orçamento, aguardando, retorno,
  acompanhar, fornecedor) → Q3; delegar/automatizar/melhorar/processo → Q4;
  vence em até 3 dias ou prioridade alta/média → Q2; prioridade baixa sem
  prazo próximo → Q4.
- Rotinas recorrentes não entram nos quadrantes (rotina não é chamado);
  tarefas concluídas também saem.
- Tela Quadrantes (grade 2×2), alerta de Q1 na tela Hoje, prazo e seletor de
  quadrante em Planejar, interpretador reconhecendo "vence hoje/amanhã" e
  "vence dd/mm".
- "Colar da planilha" em Planejar: linhas coladas do Excel (tab ou `;`),
  título/prazo/quadrante flexíveis, com prévia e confirmação antes de importar.
