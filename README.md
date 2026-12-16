# FOCUS OS

**Your life, organized. Your goals, executed.**

FOCUS OS é um protótipo de produtividade pessoal em formato PWA. A versão atual permite organizar tarefas, visualizar agenda, utilizar foco Pomodoro, acompanhar uma meta financeira e encerrar o dia.

## Estado atual

Esta publicação é um **protótipo frontend** feito com HTML, CSS e JavaScript nativos.

- Dashboard diário, planejamento, agenda, Focus Mode, North Star, Shutdown e Perfil.
- Rotinas recorrentes configuráveis por dia da semana, com data inicial e final opcional.
- Horários validados e exibidos no formato de 24 horas (`HH:mm`), distinguindo 06:00 de 18:00.
- PWA com `manifest.webmanifest`, service worker e ícones.
- Dados armazenados localmente no navegador (`localStorage`).
- Sem autenticação, banco de dados remoto, sincronização entre dispositivos ou IA conectada.
- Valores e tarefas cadastrados pelo usuário ficam no aparelho e não são enviados a um servidor.
- Rotinas recorrentes são calculadas para cada data selecionada; não é necessário duplicar manualmente o mesmo compromisso em cada dia.

## Estrutura

```text
/
├── index.html
├── manifest.webmanifest
├── sw.js
├── icon-192.png
├── icon-512.png
├── icon-maskable-512.png
└── docs/
    ├── PRODUCT-SCOPE.md
    └── LOVABLE-SETUP.md
```

## Executar localmente

Como o service worker e os recursos PWA dependem de contexto seguro, execute por um servidor local em vez de abrir `index.html` diretamente.

Com Python instalado:

```bash
python -m http.server 8000
```

Acesse `http://localhost:8000`.

## Publicar no Lovable

1. Importe este repositório no Lovable usando a opção de importar projeto do GitHub.
2. O protótipo original está em HTML/CSS/JS puro. Peça ao Lovable para primeiro inspecionar e preservar o comportamento e o design antes de migrar para React/TypeScript.
3. Leia `docs/LOVABLE-SETUP.md` para o prompt inicial e os critérios de validação.
4. Conecte Supabase somente depois de aprovar o protótipo visual e definir a migração do armazenamento local.
5. Faça a publicação pelo botão Publish do Lovable quando a versão estiver validada.

## Publicar no GitHub Pages (alternativa estática)

1. Abra **Settings → Pages**.
2. Em **Build and deployment**, selecione **Deploy from a branch**.
3. Selecione a branch `main` e a pasta `/ (root)`.
4. Salve. O endereço esperado será `https://v-senna.github.io/Focus-os/`.

GitHub Pages serve o protótipo estático. Ele não adiciona backend ou sincronização.

## Privacidade e segurança

Não inserir senhas, tokens, chaves de API ou informações sensíveis no frontend. Não assumir que dados de `localStorage` tenham backup: limpar os dados do navegador pode apagá-los. Para uso multi-dispositivo, implementar Supabase Auth, PostgreSQL e Row Level Security antes de guardar dados reais.
