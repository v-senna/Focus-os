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
| Hoje | Visão diária e tarefas |
| Planejar | Entrada e organização de atividades |
| Agenda | Visualização temporal |
| Foco | Cronômetro Pomodoro e tarefa atual |
| North Star | Acompanhamento de objetivo financeiro |
| Encerrar | Revisão e pendências do dia |
| Perfil | Preferências, horários e dados locais |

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
