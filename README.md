# proposta-secretaria-ipdms

Página pública de apresentação da **proposta da Secretaria do IPDMS para 2027** — “Crescer com base, sustentabilidade e comunicação”.

O site é um documento de trabalho para apreciação: **nada está decidido**. Reúne as três prioridades (presença e base associativa, sustentabilidade e secretaria/comunicação), o método de trabalho, o plano de comunicação, a Diretoria Ampliada, a linha do tempo de 2027, outros canais além dos PPGs, a política de custo mínimo, a pauta da InSURgência e o convite para participar.

## Como visualizar

Abra `index.html` diretamente no navegador (duplo clique ou arraste o arquivo para a janela). O site funciona **offline**, sem servidor, sem build e sem nenhuma requisição externa: fontes, logos, estilos e ícones estão todos na pasta.

## Estrutura

```
proposta-secretaria-ipdms/
├── index.html                  # página única, semântica, com CSS e JS mínimos
├── styles.css                  # estilos responsivos (mobile-first: 390 / 768 / 1440 px)
├── README.md
└── assets/
    ├── fonts/                  # Oswald (SemiBold, Bold) e Roboto (Regular, Bold) — .ttf locais
    ├── logos/                  # logo-nome-grafite, logo-nome-branco, simbolo-branco, simbolo-terracota
    └── icons/
        └── LICENSE-lucide.txt  # licença ISC dos ícones Lucide
```

## Identidade visual

- Terracota `#9e3f00`, grafite `#333333`, papel `#fbf7f0`.
- Títulos em **Oswald** (600/700) e texto corrido em **Roboto** (400/700), carregadas via `@font-face` a partir de `assets/fonts/`.
- Ícones **Lucide** (licença ISC) embutidos como `<svg>` inline, com `aria-hidden="true"` (são decorativos e acompanham texto ou rótulos visíveis).

## Comportamento e acessibilidade

- HTML semântico em `pt-BR`: `header`, `nav`, `main`, `section`, `article`, `aside`, `footer`; um único `h1` e hierarquia de títulos sem saltos.
- Link “Pular para o conteúdo”, foco visível (`:focus-visible`), alvos de toque com pelo menos 44 px e contraste AA.
- Layout mobile-first com Grid/Flex e `clamp()`. A linha do tempo é vertical no celular e horizontal no desktop a partir de 1040 px.
- **Funciona sem JavaScript.** Com JS, o botão “Menu” abre um painel com as 9 âncoras (fecha com Escape, clique fora ou ao escolher um item). Sem JS, a navegação continua visível como uma faixa rolável na horizontal e o botão não aparece.
- `prefers-reduced-motion` é respeitado: sem rolagem suave, transições ou inclinação do selo.
- Sem formulário, sem backend, sem cookies, sem analytics e sem chamadas externas. O único contato é `secretaria@ipdms.org.br`, por links `mailto:`.

## Conteúdo e privacidade

- Sem nomes pessoais, telefones, e-mails pessoais, senhas ou dados financeiros sensíveis.
- A seção “Outros canais além dos PPGs” traz apenas contagens agregadas (sem dados pessoais ou contatos), com a fonte indicada na própria página; o filtro temático inicial precisa ser validado pelos GTs.
- Datas, metas e prazos seguem a proposta em discussão na Secretaria até 28/01/2027; após aprovação, ela é apresentada à Diretoria Ampliada em 17/02/2027.

## Fontes dos ícones

Ícones [Lucide](https://lucide.dev) — ISC License, Copyright (c) 2026 Lucide Icons and Contributors. O conteúdo interno de cada SVG foi copiado do mapa `lucide.json` do projeto `ipdms-plano-crescimento/02-apresentacao/assets/icons/` e injetado estaticamente no HTML. A licença completa está em `assets/icons/LICENSE-lucide.txt`.

## Validação realizada

Conferido em Chrome headless (Playwright, canal Chrome) em 390×844, 768×1024, 1024×768 e 1440×900, além de larguras de 320 a 1920 px para o cabeçalho: sem rolagem horizontal, sem erros de console, sem requisições externas, fontes locais carregadas e navegação testada com e sem JavaScript, por teclado e em `prefers-reduced-motion`.
