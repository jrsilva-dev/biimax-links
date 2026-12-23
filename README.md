# Biimax - Links (Link-in-Bio)

Página oficial de links e lançamentos do artista musical **Biimax**, desenvolvida com identidade visual editorial terrosa, cenário SVG animado, suporte a tema claro/escuro e microinterações.

🌐 **Deploy / Produção:** [biimax-links.vercel.app](https://biimax-links.vercel.app)  
🛠️ **Desenvolvido por:** [JR. Silva Dev](https://jrsilvadev.com.br)

---

## Preview

| Tema Claro | Tema Escuro |
| :---: | :---: |
| ![Preview Light — Biimax Links](./image/readme-preview-light.png) | ![Preview Dark — Biimax Links](./image/readme-preview-dark.png) |


---

## Funcionalidades & Seções

- **Navbar fixa:** título da marca, alternância de tema claro/escuro (`#theme-toggle`) com *backdrop-blur* e animação de entrada via GSAP.
- **Cenário SVG & Folhas (`#scenery` e `#leaves-layer`):** sol com raios, árvores secas, cactos, chão e folhas animadas em *loop* com GSAP (com adaptação para telas pequenas e `prefers-reduced-motion`).
- **Perfil & Compartilhamento:** avatar com *glow* pulsante, flutuação contínua, botão de compartilhamento nativo via Web Share API (`navigator.share`) e identificação `BIIMAX — CONTATO OFICIAL`.
- **Central de Links:** botões com efeito *ripple* e microinterações via Anime.js para Instagram, TikTok, YouTube e Spotify.
- **Últimos Lançamentos:** grade responsiva em *cards* com capas em `loading="lazy"`, gradiente e links externos (*Effect X*, *Vai de reto satanás* e *Eu já ando 3 dias virado*).
- **Footer & Páginas Legais:** direitos autorais, crédito do desenvolvedor e rotas para `./privacidade.html` e `./termos.html`.

---

## Tecnologias Utilizadas

- **HTML5** (estrutura semântica, SVGs *inline* e ícones/favicon)
- **Tailwind CSS (CDN + `tailwind.config`)** — paleta customizada em tons terrosos, *dark mode* por classe e tipografia (`Manrope` e `Inter`)
- **CSS3** (`css/style.css` — variáveis CSS, *grain* em SVG, transições e responsividade)
- **JavaScript (`js/script.js`)** — controle de tema (com detecção de `prefers-color-scheme`), Web Share API e orquestração de animações
- **GSAP 3.12.5 + ScrollTrigger** — entrada escalonada, *scroll reveal* dos lançamentos, animação do sol e folhas
- **Anime.js 3.2.2** — efeito *ripple* ao toque/clique e microinterações nos ícones/botões
- **Google Fonts & Material Symbols** — `Manrope`, `Inter` e `Material Symbols Outlined`

---

## Estrutura de Arquivos

```text
.
├── index.html
├── privacidade.html
├── termos.html
├── css/
│   └── style.css
├── js/
│   └── script.js
└── image/
    ├── Biimax_icon_perfil.png
    ├── effect_x.png
    ├── vai_de_reto_satanás.png
    ├── eu_ja_ando_3_dias_virado.png
    ├── readme-preview.png
    └── icons/
````
