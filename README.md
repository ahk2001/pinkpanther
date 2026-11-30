# Pink Panther Tattoo Shop — Valencia

Sitio web oficial de **Pink Panther Tattoo Shop** (Avinguda de Giorgeta, 60 · 46007 València).

## Estrutura do Projeto

```text
pinkphanter/
├── index.html          # Página principal (Hero, Portfólio, Equipe, Detalhes, Avaliações, FAQ, Contato)
├── styles.css          # Estilos editoriais dark + acentos Pink Panther (#FF007F)
├── main.js             # Preloader, scroll morph, lightbox, showcase interativo e triagem WhatsApp
├── studio.json         # Configuração estruturada do estúdio
├── vercel.json         # Headers de segurança e cache estático na Vercel
├── .gitignore          # Exclusão de mídias brutas e arquivos locais
├── .vercelignore       # Exclusão de arquivos não públicos no deploy
└── assets/
    └── images/         # Imagens otimizadas de produção (hero, artistas, estúdio e portfólio)
```

## Segurança e Deploy

- Headers HTTP de segurança configurados em `vercel.json` (`X-Content-Type-Options`, `X-Frame-Options`, `Referrer-Policy`, `Permissions-Policy`).
- Cache imutável de 1 ano para `assets/images/`.
- Arquivos brutos locais (`assets/videos/`, `assets/ref/`, `info.txt`) e `studio.json` são excluídos do deploy público via `.vercelignore`.
