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
