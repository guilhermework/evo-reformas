# EVO — Obras & Reformas (site)

Site estático (HTML + CSS + JS). Basta abrir `index.html` no navegador ou publicar a pasta em qualquer hospedagem estática.

## Estrutura
- `index.html` — conteúdo e SEO (meta tags, JSON-LD)
- `css/style.css` — tokens de cor/tipografia, layout e responsivo
- `js/main.js` — interações (preloader, menu, cursor, scroll, projetos, processo)
- `assets/img/` — fotos do álbum da EVO (WebP, cores harmonizadas, sem metadados). Os arquivos com `simulacao` no nome são simulações de projeto e aparecem identificados na página
- `assets/favicon.svg` e `assets/previa-evo.jpg` — ícone e imagem de prévia do link (1200×630). As tags de prévia no `index.html` usam o endereço completo `https://evo-reformas.vercel.app`: troque se o domínio mudar. A logo do site é um SVG desenhado a partir da arte da marca (laranja `#f4560f`, fundo `#1b1c18`, fonte Montserrat)
- `assets/evo-logo-original.png` — logo anterior (sem uso)

Bibliotecas via CDN: GSAP 3.12.5 + ScrollTrigger (cdnjs) e Lenis 1.1.13 (jsDelivr).
Sem essas bibliotecas, ou com "reduzir movimento" ativo no sistema, o site cai num modo estático totalmente utilizável.

## Substituir antes de publicar
| O quê | Onde |
|---|---|
| Número do WhatsApp (`5500000000000`) | `index.html` (vários links `wa.me`) e `js/main.js` (`waNumber`) |
| Telefone exibido `+55 (00) 00000-0000` | `index.html` (contato e rodapé) |
| E-mail `contato@evoreformas.com.br` | `index.html` |
| Links do Instagram / LinkedIn | `index.html` (menu e rodapé) |
| Horário de atendimento | `index.html` |
| Fotos de “Condomínios” e “Manutenção” (ilustrativas, de outras obras) e textos dos serviços | `index.html`, seção `#servicos` — conferir e trocar |
| Títulos e descrições dos projetos (escritos a partir das fotos) | `index.html`, seção `#projetos` — conferir e ajustar |
