# 📰 Portal de Notícias

Projeto de estudo desenvolvido em **HTML5** e **CSS3 puro**, focado na prática de **CSS Grid Layout**, **Flexbox** e organização modular de estilos. Baseado no desafio da [Rocketseat](https://www.rocketseat.com.br/), o projeto simula um portal de notícias de tecnologia.

---

## 🖥️ Preview do Layout

```
┌─────────────────────────────────────────────────────────┐
│  HEADER  ·  Logo  ·  Navegação por categorias           │
├───────────────────────────┬─────────────────────────────┤
│                           │  Card 2   │  Card 3          │
│   Card Principal          ├───────────┴─────────────────┤
│   (Destaque)              │  Card 4   │  Card 5          │
├─────────────────────────────────────────────────────────┤
│  MAIS LIDAS  │  Card  │  Card  │  Card  │  Card          │
├───────────────────────────┬─────────────────────────────┤
│  Destaques de IA          │  Anúncio / Sidebar          │
│  (artigos com imagem)     │  "Viu isso aqui?"            │
└───────────────────────────┴─────────────────────────────┘
```

---

## 📁 Estrutura de Arquivos

```
portal-de-noticias/
│
├── index.html
│
├── css/
│   ├── index.css        # Ponto de entrada — importa todos os módulos
│   ├── global.css       # Reset, variáveis CSS e estilos base
│   ├── utils.css        # Classes utilitárias de grid e espaçamento
│   ├── header.css       # Estilos das duas barras de navegação
│   ├── main.css         # Seção de destaques e componente .card
│   ├── most-read.css    # Seção "Mais lidas da semana"
│   └── noticies.css     # Seção de IA e sidebar
│
└── assets/
    ├── Logo.svg
    ├── images/           # Imagens das notícias (Image 01–18, Ads)
    └── icons/            # Ícones SVG (List, MagnifyingGlass, ArrowRight)
```

---

## 🎨 Arquitetura CSS

### Organização Modular com `@import`

O arquivo `css/index.css` funciona como ponto de entrada único, importando todos os módulos na ordem correta de cascata:

```css
@import url(./global.css);
@import url(./utils.css);
@import url(./header.css);
@import url(./main.css);
@import url(./most-read.css);
@import url(./noticies.css);
```

Essa abordagem separa responsabilidades em arquivos isolados, facilitando manutenção e leitura do código.

---

### Design Tokens — Variáveis CSS (`global.css`)

Todas as cores e tipografias são centralizadas em variáveis no `:root`, criando um sistema de design consistente em todo o projeto:

```css
:root {
    /* Paleta de cores */
    --brand-color-light:    #60A5FA;  /* azul claro — hover e destaques */
    --brand-color-dark:     #1D4ED8;  /* azul escuro — fundo das tags */
    --bg-color:             #0F172A;  /* fundo da página (dark mode) */
    --stroke-color:         #1E293B;  /* bordas e divisores */
    --text-color-primary:   #F1F5F9;  /* texto principal */
    --text-color-secondary: #CBD5E1;  /* texto secundário */

    /* Tipografia como shorthand completo */
    --h1-typography:   800 24px/135% "Archivo", sans-serif;
    --h2-typography:   800 16px/140% "Archivo", sans-serif;
    --h3-typography:   800 14px/140% "Archivo", sans-serif;
    --span-typography: 600 14px/145% "Archivo", sans-serif;
    --text-typography: 400 14px/160% "Archivo", sans-serif;
}
```

> **Destaque de aprendizado:** As variáveis de tipografia usam a propriedade `font` como shorthand (`peso tamanho/line-height família`), permitindo aplicar toda a tipografia de um elemento com uma única linha: `font: var(--h2-typography)`.

---

### Classes Utilitárias (`utils.css`)

O projeto implementa um mini sistema de utilitários, similar à filosofia do Tailwind CSS, para reutilizar propriedades de grid e espaçamento via composição de classes:

```css
/* Ativa o contexto de grid */
.grid { display: grid; }

/* Fluxo automático em colunas — itens ficam lado a lado sem definir colunas */
.grid-auto-col { grid-auto-flow: column; }

/* Grids com número fixo de colunas */
.grid-col-2 { grid-template-columns: 1fr 1fr; }
.grid-col-4 { grid-template-columns: repeat(4, 292px); }

/* Espaçamentos reutilizáveis */
.gap-16 { gap: 16px; }
.gap-32 { gap: 32px; }
.gap-80 { gap: 80px; }
```

---

## 🧩 CSS Grid — Onde e Como foi Aplicado

### 1. `<main>` — seções empilhadas com espaçamento

```html
<main class="container-main grid gap-80">
```

A `<main>` é um grid de **uma coluna implícita** com `gap: 80px` entre as três seções. O grid age aqui como um organizador vertical de grandes blocos de conteúdo.

---

### 2. `#highlights` — layout assimétrico de destaque

```html
<section id="highlights" class="grid grid-auto-col gap-16">
    <article class="grid">                    <!-- Card grande, coluna 1 -->
    <article class="grid grid-col-2 gap-16">  <!-- 4 cards em 2×2, coluna 2 -->
```

`grid-auto-flow: column` faz os dois `<article>` ficarem lado a lado automaticamente, sem precisar declarar `grid-template-columns`. O segundo `<article>` usa `.grid-col-2` para organizar seus 4 cards em um subgrid 2×2:

```
[ Card grande ] [ Card 2  │  Card 3 ]
                [ Card 4  │  Card 5 ]
```

---

### 3. `#most-read` — 4 colunas de largura fixa

```html
<div class="grid grid-col-4 gap-16">
```

```css
.grid-col-4 { grid-template-columns: repeat(4, 292px); }
```

Os 4 cards de "Mais lidas" têm largura fixa de `292px` cada, garantindo uniformidade visual independente do conteúdo.

---

### 4. `#noticies-ai` — conteúdo editorial + sidebar

```html
<section id="noticies-ai" class="grid grid-col-2 gap-32">
    <article>...</article>   <!-- Destaques de IA -->
    <aside>...</aside>       <!-- Anúncio + "Viu isso aqui?" -->
```

Divide a página em duas colunas de `1fr` cada, equilibrando o conteúdo principal com o sidebar.

---

### 5. Heading "título + Ver tudo" — padrão `1fr auto`

Padrão reutilizado em múltiplas seções para empurrar o link "Ver tudo" para a direita:

```css
.heading {
    grid-template-columns: 1fr auto; /* título cresce, link ocupa só o necessário */
    align-items: center;
}
```

```html
<div class="grid grid-auto-col heading">
    <p>Mais lidas da semana</p>
    <a class="view-all" href="#">Ver tudo</a>
</div>
```

---

### 6. `#nav-primary` — 3 itens com `justify-self`

```css
/* grid-auto-flow: column cria 3 colunas automáticas */
header #nav-primary div:nth-child(1) { justify-self: start;  } /* Menu — esquerda */
header #nav-primary div:nth-child(2) { justify-self: center; } /* Logo — centro  */
header #nav-primary div:nth-child(3) { justify-self: end;    } /* Buscar — direita */
```

`justify-self` posiciona cada item individualmente dentro de sua célula do grid, sem precisar de `position: absolute` ou margens manuais.

---

## 📐 Flexbox — Onde e Como foi Aplicado

Flexbox foi usado nos **componentes internos** — elementos que precisam de alinhamento em uma única dimensão com controle de `gap` e `align-items`.

### 1. Ícone + texto no `#nav-primary`

```css
header #nav-primary div:nth-child(1) {
    display: flex;
    gap: 8px;
    align-items: center; /* alinha ícone SVG e texto verticalmente */
}
```

Aplicado nos grupos "Menu" (ícone + texto) e "Buscar" (texto + ícone).

---

### 2. Cards de notícias de IA — imagem à direita com `row-reverse`

```css
#noticies-ai article #content figure {
    display: flex;
    gap: 16px;
    flex-direction: row-reverse; /* imagem aparece à direita, texto à esquerda */
    align-items: center;
}
```

`flex-direction: row-reverse` inverte a ordem visual sem alterar a estrutura do HTML — a `<img>` que vem primeiro no DOM aparece à direita visualmente.

---

### 3. Cards do sidebar `#content-2` — miniaturas ao lado do texto

```css
#noticies-ai aside #content-2 figure {
    display: flex;
    gap: 16px;
    align-items: center;

    img {
        height: 72px;       /* miniatura compacta */
        object-fit: cover;
        border-radius: 4px;
    }
}
```

---

### 4. Link "Ver tudo" com ícone — `inline-flex` + `::after`

```css
.view-all {
    display: inline-flex;
    align-items: center;
    gap: 8px;
}

/* Ícone injetado via pseudo-elemento, sem HTML extra */
.view-all::after {
    content: "";
    width: 16px;
    height: 16px;
    background: url(../assets/icons/ArrowRight-white.svg) no-repeat center/contain;
}

.view-all:hover::after {
    background-image: url(../assets/icons/ArrowRight.svg); /* troca para azul no hover */
}
```

`inline-flex` alinha texto e ícone na mesma linha. O ícone SVG é inserido via `::after` como background de um elemento vazio, evitando poluição no HTML.

---

## ✨ Técnicas CSS Notáveis

### Overlay de gradiente com `::before`

O efeito escuro na metade inferior dos cards usa um pseudo-elemento posicionado sobre a imagem:

```css
.card { position: relative; overflow: hidden; border-radius: 4px; }

.card::before {
    content: "";
    inset: 0;               /* shorthand para top/right/bottom/left: 0 */
    background: linear-gradient(180deg, rgba(2, 6, 23, 0) 0%, #020617 100%);
    position: absolute;
    top: 50%;               /* gradiente começa na metade do card */
}
```

Isso garante que o texto sobre a imagem seja legível independente das cores de cada foto.

---

### `figcaption` posicionada sobre a imagem

```css
#highlights article figcaption {
    position: absolute;
    left: 12px;
    right: 12px;
    bottom: 12px; /* ancorada no canto inferior do .card */
}
```

Padrão clássico de portais de notícias: a legenda flutua sobre a imagem graças ao `position: relative` no `.card` pai.

---

### CSS Nesting nativo

O projeto usa **CSS Nesting nativo** (sem SASS ou pré-processador) nos arquivos `most-read.css` e `noticies.css`:

```css
/* most-read.css */
#most-read .heading {
    border-top: solid 1px var(--stroke-color);

    p {
        font: var(--span-typography);
        color: var(--text-color-secondary);
    }
}
```

CSS Nesting é suportado nativamente nos navegadores modernos (Chrome 112+, Firefox 117+, Safari 16.5+), sem necessidade de build step.

---

### `object-fit: cover` para controle de proporção

Imagens com alturas fixas mantêm suas proporções sem distorção:

```css
#most-read img        { height: 160px; object-fit: cover; }
#noticies-ai img      { height: 176px; object-fit: cover; }
#content-2 figure img { height: 72px;  object-fit: cover; }
```

---

## 🗂️ Quando Usar Grid vs. Flexbox — Lições do Projeto

| Onde no código | Técnica usada | Por quê |
|---|---|---|
| `<main>` — empilhar seções | **Grid** | Controle de espaçamento vertical com `gap-80` |
| `#highlights` — 2 artigos lado a lado | **Grid** `grid-auto-flow` | Layout automático sem definir colunas explícitas |
| Cards 2×2 no destaque secundário | **Grid** `grid-col-2` | Precisa de linhas **e** colunas simultaneamente |
| `#most-read` — 4 cards uniformes | **Grid** `grid-col-4` | Colunas de largura fixa (`292px`) |
| `#noticies-ai` — conteúdo + aside | **Grid** `grid-col-2` | Duas colunas `1fr` iguais |
| Heading "título + Ver tudo" | **Grid** `1fr auto` | Empurrar link para a extremidade direita |
| Nav primária — 3 itens posicionados | **Grid** + `justify-self` | Controle individual de posição por célula |
| Ícone + texto no nav | **Flex** | Alinhamento em linha (1D) com `gap` |
| Figura IA — imagem à direita | **Flex** `row-reverse` | Inverter ordem visual sem alterar o HTML |
| Link "Ver tudo" com ícone | **Inline-flex** | Alinhar texto com pseudo-elemento `::after` |

---

## 🚀 Como Visualizar

```bash
# Clone o repositório
git clone https://github.com/CaioBrazLago/portal-de-noticias.git
cd portal-de-noticias

# Abra diretamente no navegador
xdg-open index.html   # Linux
open index.html        # macOS
```

> **Recomendado:** Use a extensão [Live Server](https://marketplace.visualstudio.com/items?itemName=ritwickdey.LiveServer) no VS Code para hot reload durante o desenvolvimento.

---

## 📚 Referências

- [CSS Grid — MDN](https://developer.mozilla.org/pt-BR/docs/Web/CSS/CSS_grid_layout)
- [CSS Flexbox — MDN](https://developer.mozilla.org/pt-BR/docs/Web/CSS/CSS_flexible_box_layout)
- [CSS Nesting nativo — MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_nesting)
- [CSS Custom Properties — MDN](https://developer.mozilla.org/pt-BR/docs/Web/CSS/Using_CSS_custom_properties)
- [Grid Garden](https://cssgridgarden.com/) — jogo interativo para praticar Grid
- [Flexbox Froggy](https://flexboxfroggy.com/) — jogo interativo para praticar Flexbox

---

## 👤 Autor

**Caio Braz do Lago** · [@CaioBrazLago](https://github.com/CaioBrazLago)
