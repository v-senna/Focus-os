# FOCUS OS (PWA)

Arquivos: index.html, manifest.webmanifest, sw.js, icon-192.png, icon-512.png, icon-maskable-512.png

## Publicar de graça com GitHub Pages
1. No repositório https://github.com/v-senna/Focus-os clique em Add file > Upload files.
2. Arraste TODOS os arquivos desta pasta (não a pasta em si) e clique em Commit changes.
3. Vá em Settings > Pages. Em Source escolha "Deploy from a branch", branch main, pasta /(root), e salve.
4. Aguarde 1 a 2 minutos. O endereço será https://v-senna.github.io/Focus-os/

## Horários e rotinas recorrentes

- Os horários da agenda são exibidos em formato de 24 horas (`HH:mm`). Exemplo: `06:10` é manhã e `18:10` é fim de tarde.
- Para cadastrar uma rotina, use **Planejar → + Nova rotina recorrente** ou **Perfil → Rotinas recorrentes**.
- Escolha atividade, categoria, prioridade, horário de início e término, repetição e dias da semana.
- A repetição pode ser diária, dias úteis, fins de semana ou personalizada.
- A data inicial começa no dia selecionado; a data final é opcional.
- Você pode editar ou remover uma rotina já cadastrada.
- A agenda aplica a rotina ao navegar para qualquer data correspondente.

## Subtarefas, pausas e prioridade

- Dentro de uma rotina (ex.: Trabalho), cadastre **subtarefas** com duração e prioridade: elas são distribuídas em sequência dentro do bloco, com pausas visíveis entre elas. Concluir uma subtarefa vale só para aquele dia.
- Tarefas de Planejar também têm subtarefas (botão "Subtarefas" em cada tarefa).
- Pausas: padrão 10min entre itens e 20min após 90min de foco acumulado; ajuste em **Perfil → Pausas entre tarefas**.
- Prioridade tem cor própria: Alta (vermelho-alaranjado), Média (âmbar), Baixa (cinza) — no selo e na faixa esquerda do bloco. O fundo continua sendo a cor da categoria.
- Se as subtarefas estourarem o fim do bloco, a agenda sinaliza o estouro em vez de esconder.
- A tela **Hoje** mostra o que está acontecendo agora e o que vem depois.

## Instalar
- Android (Chrome): menu ⋮ > Instalar app (ou use o botão "Instalar app" no Perfil).
- iPhone (Safari): Compartilhar > Adicionar à Tela de Início.
- PC (Chrome ou Edge): ícone de instalar na barra de endereço.

## Observações
- Os dados ficam só no navegador de cada aparelho (sem login nem sincronização).
- Para atualizar o app, envie os arquivos novos ao GitHub; se algo não mudar, aumente o número de V em sw.js. A versão atual do cache é `focusos-v3`.
- O North Star tem um simulador de aportes (taxa e valor editáveis). É simulação educativa com taxas de referência datadas, não recomendação de investimento; o saldo real é só o que você registra.

## Quadrantes

- Q1 Crítico: vencido ou vencendo hoje. Q2 Atenção: vai vencer / precisa de você. Q3 Acompanhar: depende de terceiros (cobrar orçamento etc.). Q4 Delegar/melhorar: sem urgência.
- O quadrante é calculado pelo prazo e pelo título; você pode mover qualquer item na mão na tela Quadrantes ou em Planejar.
- Para migrar da planilha: em Planejar → "Colar da planilha", cole as linhas copiadas do Excel, confira a prévia e confirme.
- Cache atual do PWA: `focusos-v4`.
