# FOCUS OS — guia de importação e implementação no Lovable

## Objetivo

Importar o protótipo existente e evoluí-lo sem perder a identidade visual nem os comportamentos já demonstrados. Nesta primeira passagem, o trabalho é de inspeção e reprodução visual; não conectar backend ou IA ainda.

## Passo a passo

1. Entre no Lovable e autentique-se.
2. Escolha a opção de importar/conectar um projeto existente do GitHub.
3. Autorize o acesso à conta GitHub e selecione `v-senna/Focus-os`.
4. Aguarde a importação e abra a prévia.
5. Antes de solicitar mudanças, mantenha o repositório sincronizado e confirme que a branch principal está selecionada.
6. Envie o prompt de inspeção abaixo.
7. Compare a prévia com o protótipo original, em desktop e mobile.
8. Só depois de validar, peça a migração gradual para React/TypeScript.
9. Publique pelo botão **Publish** do Lovable; configure domínio e visibilidade na tela de publicação.
10. Para atualizações, continue trabalhando pelo projeto Lovable e mantenha a sincronização GitHub habilitada.

Os nomes exatos dos botões podem mudar conforme a interface e o plano do Lovable. Se a opção de importação do GitHub não aparecer, verifique a documentação atual de GitHub integration/import e a conexão da conta.

## Prompt 1 — inspeção e preservação

```text
Você está trabalhando no repositório FOCUS OS.

Antes de editar qualquer arquivo, inspecione toda a estrutura e leia:
- README.md
- docs/PRODUCT-SCOPE.md
- docs/LOVABLE-SETUP.md
- index.html
- manifest.webmanifest
- sw.js

O protótipo atual é HTML, CSS e JavaScript nativos, com PWA e armazenamento local.
Ele não possui Supabase, autenticação, sincronização ou IA conectada.

Sua tarefa inicial é APENAS:
1. Mapear as páginas e os comportamentos já existentes.
2. Identificar componentes visuais, cores, tipografia, navegação e responsividade.
3. Identificar riscos, bugs ou inconsistências sem alterar o código.
4. Apresentar um plano de migração gradual para React + TypeScript.
5. Informar quais funcionalidades serão preservadas e como serão testadas.

Não remova nem substitua o protótipo.
Não conecte Supabase.
Não invente integrações.
Não transforme o visual em Kanban.
Não use dados fictícios como se fossem dados reais.

Entregue primeiro um relatório de inspeção e aguarde aprovação.
```

## Prompt 2 — migração visual (usar após aprovar o relatório)

```text
Migre o protótipo FOCUS OS para React + TypeScript mantendo a identidade visual e o comportamento existente.

Requisitos:
- Preservar as telas Hoje, Planejar, Agenda, Foco, North Star, Encerrar e Perfil.
- Preservar tema escuro, cores, hierarquia, categorias e calendário temporal.
- Manter layout responsivo para desktop e celular.
- Criar componentes reutilizáveis e rotas organizadas.
- Manter inicialmente persistência local, identificando-a como armazenamento apenas neste aparelho.
- Não afirmar que há sincronização ou IA real.
- Manter manifest PWA e service worker corretamente configurados para a nova estrutura.
- Criar estados de carregamento, vazio e erro.
- Corrigir problemas de acessibilidade e navegação por teclado.

Não adicionar funcionalidades não solicitadas.
Não conectar backend nesta etapa.

Ao concluir, apresente arquivos alterados, decisões tomadas e testes executados.
```

## Critérios de aceite

- Todas as telas existentes continuam acessíveis.
- Fluxos e dados de demonstração funcionam.
- Visual permanece fiel ao protótipo.
- Layout funciona em largura mobile e desktop.
- PWA continua instalável após publicação HTTPS.
- Nenhum segredo é incluído no frontend.
- Nenhuma funcionalidade é apresentada como real se for apenas simulada.

## Próxima fase (não executar ainda)

Depois da aprovação visual:
- Criar projeto Supabase separado para desenvolvimento.
- Definir schema, migrations, RLS e políticas.
- Implementar autenticação e sincronização.
- Migrar dados locais com consentimento e opção de exportação.
- Criar Edge Functions para IA.
- Manter planejamento gerado como rascunho até aprovação explícita.
