# Design System do Notion — Guia de Replicação

> **Para que serve este arquivo:** é um briefing visual completo do estilo do
> `notion.com/pt`, escrito para ser lido por uma IA (Claude Code, Cursor, Copilot,
> v0, Lovable) antes de gerar ou refatorar interface. Cole este arquivo na raiz do
> projeto e diga: *"siga o NOTION-DESIGN-SYSTEM.md"*.
>
> **Leia antes a seção [Procedência dos dados](#17-procedência-dos-dados)** — nem todo
> valor aqui foi medido no site ao vivo, e o arquivo marca o que é medido e o que é
> reconstruído.

---

## 1. A ideia central em uma frase

**Notion parece um documento de papel bem impresso, não um app.**

Tudo decorre disso. O fundo é branco-papel. O texto é preto quase puro e ocupa o
centro da atenção. Não há gradientes chamativos, não há vidro fosco, não há sombras
dramáticas. A cor aparece em doses pequenas e específicas — um botão, uma etiqueta,
uma ilustração — sobre um mar de neutro. O espaço em branco é generoso e é o
principal recurso de hierarquia: o que separa as seções é ar, não linha.

Três regras que resumem o comportamento:

1. **Neutro por padrão, cor por exceção.** Se um elemento não é clicável nem é
   ilustração, ele é preto, cinza ou branco.
2. **Contraste vem do peso e do tamanho da fonte, não de caixas coloridas.**
3. **Profundidade é sugerida, nunca declarada.** Sombras quase invisíveis, bordas
   de 1px em cinza claríssimo.

### O erro mais comum ao imitar o Notion

Aplicar cor demais. O visual do Notion funciona porque ~90% da tela é neutra. Se
você pintar cards de azul, botões secundários de roxo e fundos de bege, o resultado
não parece Notion — parece um SaaS genérico. **Cor é orçamento limitado: gaste em
CTAs e ilustrações.**

---

## 2. Tipografia

### 2.1 A fonte

O Notion usa uma fonte proprietária derivada do **Inter** (aparece nos extratores
como `NotionInter` / `Notion-Sans`). Ela não é distribuída publicamente.

**Substituta correta: `Inter`.** É visualmente quase idêntica, é gratuita e está no
Google Fonts.

```css
/* Opção A — Google Fonts (mais simples) */
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap');

:root {
  --font-sans: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI',
               Helvetica, 'Apple Color Emoji', Arial, sans-serif;
}
```

```css
/* Opção B — usar a stack nativa do sistema, como o app do Notion faz.
   Mais rápido (zero download), levemente diferente em cada OS. */
:root {
  --font-sans: -apple-system, BlinkMacSystemFont, 'Segoe UI', Helvetica,
               'Apple Color Emoji', Arial, sans-serif;
}
```

> **Dica de fidelidade:** se usar Inter, ative as *optical sizes* variáveis
> (`Inter Variable`) e a feature `cv11` para o "a" de bico único — deixa mais perto
> do desenho do NotionInter.

**Fonte mono** (blocos de código, dados): `'SFMono-Regular', Menlo, Consolas,
'Liberation Mono', monospace`.

**Nunca use** serifada, display, condensada ou arredondada. O Notion é
monotipográfico por princípio — uma família só, hierarquia por peso e tamanho.

### 2.2 Pesos usados

| Peso | Valor | Onde |
|---|---|---|
| Regular | 400 | Todo corpo de texto, parágrafos, descrições |
| Medium | 500 | Rótulos, itens de navegação, botões, headings pequenos |
| Semibold | 600 | Títulos de seção, headings grandes |
| Bold | 700 | Reservado — display hero, números de destaque |

**Regra prática:** o Notion quase nunca usa 700. Se está em dúvida entre 600 e 700
para um título, use **600**. O peso 300/200 (light) **não existe** neste sistema.

### 2.3 Escala tipográfica

Valores em `px` para clareza; converta para `rem` se seu projeto usar.

| Token | Tamanho | Peso | Line-height | Letter-spacing | Uso |
|---|---|---|---|---|---|
| `display-xl` | 72px | 600 | 1.05 | -0.03em | Hero da home |
| `display-lg` | 56px | 600 | 1.08 | -0.028em | Título de página |
| `display-md` | 44px | 600 | 1.12 | -0.025em | Abertura de seção |
| `heading-lg` | 32px | 600 | 1.20 | -0.02em | Título de seção |
| `heading-md` | 24px | 600 | 1.30 | -0.015em | Subtítulo |
| `heading-sm` | 20px | 500 | 1.40 | -0.01em | Título de card |
| `body-lg` | 18px | 400 | 1.55 | 0 | Lead / subtítulo do hero |
| `body-md` | 16px | 400 | 1.50 | 0 | **Corpo padrão** |
| `body-sm` | 14px | 400 | 1.45 | 0 | Texto secundário, legendas |
| `caption` | 12px | 500 | 1.40 | 0.01em | Etiquetas, badges, overline |
| `button-md` | 15px | 500 | 1.20 | -0.005em | Texto de botão |

**A lei do letter-spacing** — esta é a assinatura visual mais fácil de errar:

> Quanto **maior** a fonte, **mais negativo** o tracking. Quanto menor, mais perto
> de zero. Texto pequeno **nunca** recebe tracking negativo.

Um `<h1>` de 72px com `letter-spacing: 0` parece frouxo e amador. Com `-0.03em`
parece Notion. Já um `<p>` de 14px com tracking negativo fica ilegível.

### 2.4 Medida de linha (largura do texto)

Parágrafos longos: **`max-width: 65ch`** (~640–720px). O Notion nunca deixa uma
linha de texto atravessar um container de 1200px. Em colunas de card, `45–55ch`.

---

## 3. Cores

### 3.1 Neutros — a espinha dorsal

Estes são ~90% da interface.

| Token | Hex | Uso |
|---|---|---|
| `--bg` | `#ffffff` | Fundo principal da página |
| `--bg-subtle` | `#f7f6f3` | Fundo bege-papel de seções alternadas |
| `--surface` | `#f6f5f4` | Cards secundários, blocos destacados, inputs |
| `--surface-hover` | `#efedea` | Hover de item de lista / menu |
| `--border` | `#e9e8e5` | Bordas de card, divisórias |
| `--border-strong` | `#dfdedb` | Bordas de input, estados de foco neutro |
| `--text` | `#191918` | **Texto principal** (preto quase puro, levemente quente) |
| `--text-secondary` | `#615d59` | Texto de apoio, descrições, legendas |
| `--text-tertiary` | `#8f8b87` | Placeholders, metadados, texto desabilitado |
| `--text-inverse` | `#f6f5f4` | Texto sobre fundos escuros |

**Detalhe que faz diferença:** os neutros do Notion são **quentes**, não cinzas
puros. `#191918` em vez de `#000000`; `#f6f5f4` em vez de `#f5f5f5`. Compare os
matizes — há um leve amarelo/marrom em todos. Usar cinzas frios (`#f8fafc`,
`#64748b`, o padrão do Tailwind) muda a sensação de "papel" para "dashboard" e é o
segundo erro mais comum ao imitar o Notion.

> Preto puro `#000000` sobre branco puro `#ffffff` aparece nas fontes de tokens como
> combinação de contraste máximo (AAA). Na prática o site usa `#191918`. Use
> `#191918` — é mais confortável para leitura longa e continua AAA.

### 3.2 Cores funcionais (interação)

| Token | Hex | Uso |
|---|---|---|
| `--primary` | `#097fe8` | CTA primário, elementos interativos, badge "Novo" |
| `--primary-hover` | `#0075de` | Hover do botão primário |
| `--primary-pressed` | `#005bab` | Estado pressionado/ativo |
| `--link` | `#0075de` | Links inline no texto corrido |
| `--focus-ring` | `#097fe8` | Anel de foco (com 40% de opacidade) |

Links inline recebem **sublinhado** (ou `text-decoration: underline` com
`text-underline-offset: 2px`). O Notion não depende só de cor para sinalizar link —
isso é acessibilidade, mantenha.

### 3.3 Cores de marca / campanha

O `notion.com` usa, além do azul funcional, uma paleta expressiva em áreas de
marketing: uma faixa **navy escura** no hero, pontinhos coloridos estilo *post-it*,
cards de feature em tons pastel, e em campanhas recentes um **CTA roxo**.

| Token | Hex aprox. | Uso |
|---|---|---|
| `--navy` | `#0f1b2d` | Faixa de hero escura, rodapé |
| `--accent-purple` | `#6f56d9` | CTA de campanha (variante do azul) |
| `--tint-yellow` | `#fdecc8` | Fundo de card pastel / highlight |
| `--tint-blue` | `#d3e5ef` | Fundo de card pastel |
| `--tint-pink` | `#f5d9e6` | Fundo de card pastel |
| `--tint-green` | `#dbeddb` | Fundo de card pastel |
| `--tint-orange` | `#fadec9` | Fundo de card pastel |

> Os tons pastel são exatamente os *backgrounds de propriedade* do produto Notion
> (as cores de tag dentro do app). Reusá-los no site é uma escolha deliberada: o
> marketing parece feito com o produto.

**Como usar os pastéis sem errar:** eles são **fundos**, nunca texto. Texto sobre
pastel é sempre `--text` (`#191918`). Um card pastel não leva borda nem sombra — a
cor já o separa do fundo.

⚠️ **Divergência de fontes:** os extratores de token registram o azul `#097fe8`
como CTA primário; análises da home mais recente descrevem um CTA roxo/pill sobre
hero navy. São superfícies e épocas diferentes do site. **Escolha um e seja
consistente** — recomendo o azul `#097fe8`, que é o valor documentado com mais
firmeza e funciona em qualquer contexto.

### 3.4 Semânticas

| Token | Hex | Uso |
|---|---|---|
| `--success` | `#0f7b6c` | Confirmação |
| `--warning` | `#cb912f` | Alerta |
| `--danger` | `#e03e3e` | Erro, ação destrutiva |

---

## 4. Espaçamento

**Base de 4px. Sem exceções.** Todo padding, margin e gap é múltiplo de 4.

```
4 · 8 · 12 · 16 · 24 · 32 · 48 · 64 · 96 · 128
```

Escala de referência por contexto:

| Contexto | Valor |
|---|---|
| Gap entre ícone e rótulo | 8px |
| Padding interno de botão | 10px 18px |
| Padding interno de card | 24px (mobile) / 32px (desktop) |
| Gap entre cards de uma grade | 24px |
| Espaço entre título e parágrafo | 16px |
| Espaço entre blocos dentro de uma seção | 48px |
| **Padding vertical de seção** | **96px (mobile: 64px)** |
| Espaço entre seções distintas | 128px em páginas espaçosas |

> O item mais importante desta tabela é o **padding vertical de seção**. Landing
> pages amadoras usam 40–48px e ficam apertadas. O Notion respira: **96px ou mais**
> entre seções em desktop. Se sua página parece "quase Notion mas não exatamente",
> aumente esse valor antes de mexer em qualquer outra coisa.

### Container e grid

```css
--container-max: 1200px;   /* largura máxima do conteúdo */
--container-pad: 24px;     /* respiro lateral no mobile */
--container-pad-lg: 48px;  /* respiro lateral no desktop */
--prose-max: 720px;        /* largura máxima de texto corrido */
```

Grade de 12 colunas, gutter de 24px. Grades de feature são tipicamente 3 colunas em
desktop, 2 em tablet, 1 em mobile.

### Breakpoints

```
sm: 640px · md: 768px · lg: 1024px · xl: 1280px · 2xl: 1536px
```

---

## 5. Cantos arredondados

| Token | Valor | Uso |
|---|---|---|
| `--radius-sm` | 4px | Badges, tags, checkbox |
| `--radius-md` | **8px** | **Botões, inputs — o valor padrão** |
| `--radius-lg` | **12px** | **Cards, containers de conteúdo** |
| `--radius-xl` | 16px | Painéis grandes, modais |
| `--radius-2xl` | 24px | Mockups de produto, imagens grandes |
| `--radius-full` | 9999px | Avatares, pontos, chips de filtro |

**Assinatura importante:** o Notion usa **botões retangulares de 8px**, não pills.
Isso o distingue de marcas que arredondam tudo (Stripe, Linear, Vercel). O `pill`
aparece só em elementos pequenos e não-primários: chips, avatares, badges.

> Se você arredondar os botões principais com `border-radius: 999px`, o visual sai
> imediatamente do idioma do Notion — vira "startup 2023". Mantenha 8px.

---

## 6. Sombras e elevação

A filosofia: **a sombra deve ser sentida, não vista.** Nada de `box-shadow: 0 4px
6px rgba(0,0,0,0.1)` — isso é pesado demais. O Notion empilha várias camadas de
opacidade baixíssima para imitar luz real.

```css
:root {
  /* Repouso — card sobre a página */
  --shadow-sm:
    0 1px 2px rgba(25, 25, 25, 0.027),
    0 2px 4px rgba(25, 25, 25, 0.019);

  /* Hover — o card "sobe" levemente */
  --shadow-md:
    0 1px 2px rgba(25, 25, 25, 0.03),
    0 4px 8px rgba(25, 25, 25, 0.027),
    0 8px 16px rgba(25, 25, 25, 0.021);

  /* Dropdown, popover */
  --shadow-lg:
    0 2px 4px rgba(25, 25, 25, 0.03),
    0 8px 16px rgba(25, 25, 25, 0.04),
    0 16px 32px rgba(25, 25, 25, 0.03);

  /* Modal */
  --shadow-xl:
    0 4px 8px rgba(25, 25, 25, 0.04),
    0 16px 32px rgba(25, 25, 25, 0.06),
    0 32px 64px rgba(25, 25, 25, 0.05);
}
```

Repare: a cor da sombra é `rgba(25, 25, 25, …)` — o mesmo neutro quente do texto,
não preto puro. E as opacidades são de **2% a 6%**, não 10–20%.

**Quando usar sombra:** raramente. A maioria dos cards do Notion usa
`border: 1px solid var(--border)` **sem sombra alguma**. A sombra entra no hover, ou
em elementos que flutuam de verdade (dropdown, modal, tooltip). Elevação é usada com
parcimônia, para chamar atenção a conteúdo interativo ou primário.

---

## 7. Componentes

### 7.1 Botão primário

```css
.btn-primary {
  background: var(--primary);          /* #097fe8 */
  color: #ffffff;
  font: 500 15px/1.2 var(--font-sans);
  letter-spacing: -0.005em;
  padding: 10px 18px;
  border-radius: 8px;
  border: none;
  cursor: pointer;
  transition: background-color 120ms ease-out, transform 120ms ease-out;
}
.btn-primary:hover  { background: var(--primary-hover); }   /* #0075de */
.btn-primary:active { background: var(--primary-pressed);   /* #005bab */
                      transform: translateY(1px); }
.btn-primary:focus-visible {
  outline: 2px solid rgba(9, 127, 232, 0.4);
  outline-offset: 2px;
}
```

### 7.2 Botão secundário

Fundo branco, borda 1px, texto escuro. **Não** é um botão colorido mais claro.

```css
.btn-secondary {
  background: #ffffff;
  color: var(--text);
  border: 1px solid var(--border-strong);
  padding: 10px 18px;
  border-radius: 8px;
  font: 500 15px/1.2 var(--font-sans);
  transition: background-color 120ms ease-out;
}
.btn-secondary:hover { background: var(--surface); }
```

### 7.3 Botão terciário / ghost

Sem fundo, sem borda. Só texto `--text` que ganha `--surface` de fundo no hover.
É o botão da barra de navegação.

### 7.4 Card

Duas variantes, ambas legítimas:

```css
/* A — card de contorno (o mais comum) */
.card {
  background: #ffffff;
  border: 1px solid var(--border);
  border-radius: 12px;
  padding: 32px;
  transition: box-shadow 160ms ease-out, transform 160ms ease-out;
}
.card:hover {
  box-shadow: var(--shadow-md);
  transform: translateY(-2px);
}

/* B — card de superfície (sem borda, fundo tonal) */
.card-surface {
  background: var(--surface);       /* ou um --tint-* pastel */
  border: none;
  border-radius: 12px;
  padding: 32px;
}
```

**Nunca combine** borda + sombra forte + fundo colorido no mesmo card. Escolha um
recurso de separação.

### 7.5 Navegação (header)

- Altura ~64px, fundo branco, `position: sticky; top: 0`.
- Logo à esquerda, links no centro ou à esquerda-adjacente, CTAs à direita.
- Links: `body-sm`/`body-md`, peso 500, cor `--text`, hover com fundo `--surface` e
  radius 6px.
- **A borda inferior só aparece depois do scroll.** No topo da página o header é
  invisível, fundido com o hero. Isso é uma assinatura do Notion:

```js
// adiciona .is-scrolled ao passar de 8px
const nav = document.querySelector('header');
addEventListener('scroll', () => {
  nav.classList.toggle('is-scrolled', scrollY > 8);
}, { passive: true });
```

```css
header {
  border-bottom: 1px solid transparent;
  transition: border-color 200ms ease-out, background-color 200ms ease-out;
}
header.is-scrolled {
  border-bottom-color: var(--border);
  background: rgba(255, 255, 255, 0.85);
  backdrop-filter: blur(8px);
}
```

- Menus dropdown: fundo branco, `--radius-lg`, `--shadow-lg`, padding 8px, itens com
  radius 6px e hover `--surface`.

### 7.6 Input

```css
.input {
  background: #ffffff;
  border: 1px solid var(--border-strong);
  border-radius: 8px;
  padding: 10px 12px;
  font: 400 16px/1.5 var(--font-sans);   /* 16px evita zoom no iOS */
  color: var(--text);
  transition: border-color 120ms ease-out, box-shadow 120ms ease-out;
}
.input::placeholder { color: var(--text-tertiary); }
.input:focus {
  outline: none;
  border-color: var(--primary);
  box-shadow: 0 0 0 3px rgba(9, 127, 232, 0.16);
}
```

### 7.7 Badge / etiqueta

`caption` (12px/500), padding `2px 8px`, `--radius-sm` ou `--radius-full`, fundo
pastel `--tint-*`, texto `--text`. O badge "Novo" usa `--primary` com texto branco.

---

## 8. Movimento e animação

O Notion é **discreto em movimento**. Nada de parallax pesado, nada de elementos
voando da lateral, nada de scroll hijacking.

### 8.1 Tokens de motion

```css
:root {
  --dur-instant: 100ms;  /* hover, foco, feedback imediato */
  --dur-fast:    150ms;  /* tooltip, dropdown pequeno */
  --dur-normal:  200ms;  /* painel, menu, maioria das transições */
  --dur-slow:    350ms;  /* entrada de modal, transição de página */

  --ease-standard: cubic-bezier(0.4, 0, 0.2, 1);  /* uso geral */
  --ease-out:      cubic-bezier(0, 0, 0.2, 1);    /* algo que chega/entra */
  --ease-in:       cubic-bezier(0.4, 0, 1, 1);    /* algo que sai */
}
```

### 8.2 Onde o movimento aparece

| Interação | Efeito | Duração |
|---|---|---|
| Hover em botão | mudança de cor de fundo | 100–120ms |
| Hover em card | `translateY(-2px)` + sombra | 160ms |
| Hover em link de nav | fundo `--surface` aparece | 100ms |
| Abertura de dropdown | `opacity 0→1` + `translateY(-4px→0)` | 150ms `ease-out` |
| Abertura de modal | `opacity` + `scale(0.98→1)` | 200ms `ease-out` |
| Entrada de seção no scroll | `opacity 0→1` + `translateY(12px→0)` | 400–500ms `ease-out` |
| Accordion / FAQ | `grid-template-rows: 0fr → 1fr` | 200ms |

**Regra de ouro do hover:** o deslocamento é de **2px**, não 8px. O `scale` no hover,
quando existe, é `1.01`, não `1.05`. O movimento deve ser quase subliminar.

### 8.3 Reveal no scroll

O padrão do Notion é sutil: elementos surgem com fade + 12px de subida, **uma vez
só**, disparados quando ~15% do elemento entra na viewport. Escalone com
`transition-delay` de 60–80ms entre irmãos.

```css
.reveal {
  opacity: 0;
  transform: translateY(12px);
  transition: opacity 500ms var(--ease-out), transform 500ms var(--ease-out);
}
.reveal.is-visible { opacity: 1; transform: none; }
```

```js
const io = new IntersectionObserver((entries) => {
  entries.forEach((e) => {
    if (e.isIntersecting) {
      e.target.classList.add('is-visible');
      io.unobserve(e.target);          // anima uma vez só
    }
  });
}, { threshold: 0.15 });

document.querySelectorAll('.reveal').forEach((el, i) => {
  el.style.transitionDelay = `${Math.min(i, 5) * 70}ms`;
  io.observe(el);
});
```

### 8.4 Acessibilidade — obrigatório

Qualquer animação acima de ~200ms precisa de rota alternativa:

```css
@media (prefers-reduced-motion: reduce) {
  *, *::before, *::after {
    animation-duration: 0.01ms !important;
    animation-iteration-count: 1 !important;
    transition-duration: 0.01ms !important;
    scroll-behavior: auto !important;
  }
  .reveal { opacity: 1; transform: none; }
}
```

---

## 9. Imagens, ilustrações e ícones

Esta é a camada que dá **personalidade** ao Notion — e a mais difícil de replicar,
porque é conteúdo artesanal, não CSS.

### 9.1 Estilo de ilustração

- Traço a mão, linha fina e irregular, aparência de desenho a caneta.
- Personagens simples, sem rosto detalhado, em poses cotidianas.
- Paleta reduzida por ilustração: preto + 1 a 3 cores chapadas dos tons pastel.
- **Sem gradiente, sem sombreado, sem 3D, sem volumetria.** Cor chapada e contorno.
- Elementos decorativos: pontinhos coloridos estilo post-it, malhas de arame
  ("mesh wire"), setas desenhadas à mão, rabiscos de destaque.

Como conseguir algo parecido: `undraw` não serve (estilo diferente demais). Procure
por *"hand-drawn line illustration"*, *"doodle line art"*. Ou desenhe formas simples
em SVG com `stroke-linecap: round` e um leve `filter` de irregularidade.

### 9.2 Screenshots de produto

- Sempre em **container arredondado** (`--radius-2xl`, 16–24px) com `overflow: hidden`.
- Borda de 1px `--border` **ou** sombra sutil — não os dois.
- Frequentemente exibidos **dentro** da faixa de hero, parcialmente cortados pela
  borda inferior, sugerindo continuidade.
- Sem moldura de navegador falso, sem perspectiva 3D, sem mockup de MacBook.

### 9.3 Ícones

- Estilo **linear (outline)**, traço de 1.5–2px, cantos levemente arredondados.
- Tamanho padrão 20px ou 24px; alinhados ao texto com `flex; align-items: center; gap: 8px`.
- Cor herda do texto (`currentColor`), não colorida por conta própria.
- Biblioteca compatível: **Lucide** (a mais próxima), Phosphor (peso *regular*).
- Emoji é usado com naturalidade como ícone — é parte da linguagem da marca.

---

## 10. Anatomia de uma landing page Notion

A ordem e o ritmo das seções, de cima para baixo:

1. **Nav** — sticky, transparente no topo, ganha borda ao rolar.
2. **Hero** — título `display-xl` centralizado, subtítulo `body-lg` em
   `--text-secondary` com `max-width: 640px`, dois botões (primário + secundário),
   e logo abaixo o screenshot do produto. Pode ter faixa de fundo escura (navy) ou
   bege (`--bg-subtle`).
3. **Faixa de prova social** — logos de clientes em cinza/monocromático, opacidade
   ~60%, altura uniforme, em linha.
4. **Grade de features** — 3 colunas, cada uma com ícone ou ilustração pequena,
   `heading-sm` e `body-sm` em `--text-secondary`.
5. **Seções alternadas texto/imagem** — 50/50, invertendo o lado a cada bloco,
   fundo alternando entre `--bg` e `--bg-subtle` para criar ritmo.
6. **Depoimentos** — cards com aspas, foto redonda, nome e cargo em `body-sm`.
7. **Tabela de preços** — 4 colunas (Free / Plus / Business / Enterprise), a coluna
   recomendada com borda `--primary` e badge.
8. **FAQ** — accordion, divisórias de 1px, sem caixas.
9. **CTA final** — faixa `--bg-subtle` ou navy, título centralizado, um botão.
10. **Rodapé** — multi-coluna, links em `body-sm` `--text-secondary`, muito espaço,
    fundo branco ou navy.

**O ritmo importa mais que os componentes.** Alternar fundo branco / bege a cada
seção é o que dá a cadência visual característica.

---

## 11. Modo escuro

O Notion tem dark mode no produto. Se você for implementar:

```css
:root[data-theme='dark'] {
  --bg:              #191919;
  --bg-subtle:       #202020;
  --surface:         #252525;
  --surface-hover:   #2f2f2f;
  --border:          #2f2f2f;
  --border-strong:   #3d3d3d;
  --text:            #ededec;
  --text-secondary:  #9b9b9b;
  --text-tertiary:   #6f6f6f;
  --primary:         #2f8ef0;
  --link:            #529cca;
}
```

Regras: no escuro, **elevação vira cor, não sombra** — um card mais alto é um cinza
mais claro. Sombras praticamente desaparecem. Reduza os pesos de fonte em um passo se
o texto parecer pesado demais (renderização em fundo escuro engorda).

---

## 12. Bloco de tokens pronto para colar

```css
:root {
  /* ---- Tipografia ---- */
  --font-sans: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI',
               Helvetica, 'Apple Color Emoji', Arial, sans-serif;
  --font-mono: 'SFMono-Regular', Menlo, Consolas, 'Liberation Mono', monospace;

  /* ---- Neutros (quentes!) ---- */
  --bg:             #ffffff;
  --bg-subtle:      #f7f6f3;
  --surface:        #f6f5f4;
  --surface-hover:  #efedea;
  --border:         #e9e8e5;
  --border-strong:  #dfdedb;
  --text:           #191918;
  --text-secondary: #615d59;
  --text-tertiary:  #8f8b87;
  --text-inverse:   #f6f5f4;

  /* ---- Funcionais ---- */
  --primary:         #097fe8;
  --primary-hover:   #0075de;
  --primary-pressed: #005bab;
  --link:            #0075de;
  --success:         #0f7b6c;
  --warning:         #cb912f;
  --danger:          #e03e3e;

  /* ---- Marca / campanha ---- */
  --navy:          #0f1b2d;
  --accent-purple: #6f56d9;

  /* ---- Tons pastel (fundos de card) ---- */
  --tint-yellow: #fdecc8;
  --tint-blue:   #d3e5ef;
  --tint-pink:   #f5d9e6;
  --tint-green:  #dbeddb;
  --tint-orange: #fadec9;

  /* ---- Espaçamento (base 4px) ---- */
  --sp-1: 4px;   --sp-2: 8px;   --sp-3: 12px;  --sp-4: 16px;
  --sp-6: 24px;  --sp-8: 32px;  --sp-12: 48px; --sp-16: 64px;
  --sp-24: 96px; --sp-32: 128px;

  /* ---- Layout ---- */
  --container-max: 1200px;
  --container-pad: 24px;
  --prose-max: 720px;

  /* ---- Raios ---- */
  --radius-sm: 4px;   --radius-md: 8px;   --radius-lg: 12px;
  --radius-xl: 16px;  --radius-2xl: 24px; --radius-full: 9999px;

  /* ---- Sombras ---- */
  --shadow-sm: 0 1px 2px rgba(25,25,25,.027), 0 2px 4px rgba(25,25,25,.019);
  --shadow-md: 0 1px 2px rgba(25,25,25,.03), 0 4px 8px rgba(25,25,25,.027),
               0 8px 16px rgba(25,25,25,.021);
  --shadow-lg: 0 2px 4px rgba(25,25,25,.03), 0 8px 16px rgba(25,25,25,.04),
               0 16px 32px rgba(25,25,25,.03);
  --shadow-xl: 0 4px 8px rgba(25,25,25,.04), 0 16px 32px rgba(25,25,25,.06),
               0 32px 64px rgba(25,25,25,.05);

  /* ---- Motion ---- */
  --dur-instant: 100ms; --dur-fast: 150ms;
  --dur-normal:  200ms; --dur-slow: 350ms;
  --ease-standard: cubic-bezier(.4,0,.2,1);
  --ease-out:      cubic-bezier(0,0,.2,1);
  --ease-in:       cubic-bezier(.4,0,1,1);
}

/* Base recomendada */
body {
  font: 400 16px/1.5 var(--font-sans);
  color: var(--text);
  background: var(--bg);
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}
h1, h2, h3, h4 { font-weight: 600; letter-spacing: -0.02em; }
h1 { font-size: 72px; line-height: 1.05; letter-spacing: -0.03em; }
h2 { font-size: 44px; line-height: 1.12; letter-spacing: -0.025em; }
h3 { font-size: 32px; line-height: 1.20; }
p  { max-width: 65ch; }
a  { color: var(--link); text-underline-offset: 2px; }

@media (max-width: 768px) {
  h1 { font-size: 40px; letter-spacing: -0.02em; }
  h2 { font-size: 30px; }
  h3 { font-size: 24px; }
}
```

---

## 13. Equivalente em Tailwind

```js
// tailwind.config.js
export default {
  theme: {
    extend: {
      fontFamily: {
        sans: ['Inter', 'system-ui', 'sans-serif'],
      },
      colors: {
        bg:      { DEFAULT: '#ffffff', subtle: '#f7f6f3' },
        surface: { DEFAULT: '#f6f5f4', hover: '#efedea' },
        line:    { DEFAULT: '#e9e8e5', strong: '#dfdedb' },
        ink:     { DEFAULT: '#191918', secondary: '#615d59', tertiary: '#8f8b87' },
        brand:   { DEFAULT: '#097fe8', hover: '#0075de', pressed: '#005bab' },
        navy:    '#0f1b2d',
        tint: {
          yellow: '#fdecc8', blue: '#d3e5ef', pink: '#f5d9e6',
          green:  '#dbeddb', orange: '#fadec9',
        },
      },
      borderRadius: { md: '8px', lg: '12px', xl: '16px', '2xl': '24px' },
      maxWidth: { container: '1200px', prose: '720px' },
      boxShadow: {
        sm: '0 1px 2px rgba(25,25,25,.027), 0 2px 4px rgba(25,25,25,.019)',
        md: '0 1px 2px rgba(25,25,25,.03), 0 4px 8px rgba(25,25,25,.027), 0 8px 16px rgba(25,25,25,.021)',
        lg: '0 2px 4px rgba(25,25,25,.03), 0 8px 16px rgba(25,25,25,.04), 0 16px 32px rgba(25,25,25,.03)',
      },
      letterSpacing: { display: '-0.03em', tight: '-0.02em' },
      transitionTimingFunction: {
        standard: 'cubic-bezier(.4,0,.2,1)',
        out: 'cubic-bezier(0,0,.2,1)',
      },
    },
  },
};
```

---

## 14. Checklist de verificação

Antes de dizer que a interface está pronta, confirme:

- [ ] Uma única família de fonte (Inter) em toda a página
- [ ] Nenhum peso abaixo de 400; títulos em 600, não 700
- [ ] Títulos grandes com `letter-spacing` negativo; texto pequeno com 0
- [ ] Neutros **quentes** (`#191918`, `#f6f5f4`) — nenhum cinza azulado
- [ ] Cor saturada aparece só em CTAs, links, badges e ilustrações
- [ ] Botões primários com `border-radius: 8px` (não pill)
- [ ] Cards com 12px de raio
- [ ] Todo espaçamento é múltiplo de 4
- [ ] Seções com 96px+ de padding vertical em desktop
- [ ] Parágrafos com no máximo ~65ch de largura
- [ ] Sombras com opacidade ≤ 6%, em camadas
- [ ] Cards usam borda **ou** sombra, nunca ambos com força
- [ ] Hover desloca 2px, não mais
- [ ] Transições entre 100ms e 200ms
- [ ] `prefers-reduced-motion` implementado
- [ ] Header ganha borda apenas após o scroll
- [ ] Ícones outline, `currentColor`, 20/24px

---

## 15. Anti-padrões — o que NÃO fazer

| ❌ Não faça | ✅ Faça |
|---|---|
| Gradientes de fundo coloridos | Branco ou bege chapado |
| Glassmorphism / blur pesado | Superfícies opacas; blur só no header ao rolar |
| Sombras de 10–20% de opacidade | Camadas de 2–6% |
| Botões pill (`radius: 999px`) | 8px |
| Cinzas frios do Tailwind (`slate`, `zinc`) | Neutros quentes customizados |
| Duas ou três famílias de fonte | Uma só |
| Fonte peso 300 para "elegância" | 400 como mínimo |
| Cards coloridos por toda parte | Cards brancos com borda 1px |
| Animação de entrada em tudo, repetindo | Fade+12px, uma vez, só nas seções |
| Parallax, scroll hijacking, contador animado | Scroll normal |
| Seções com 40px de padding | 96px+ |
| Ícones preenchidos e multicoloridos | Outline monocromático |
| Texto em largura total do container | `max-width: 65ch` |
| Emoji proibido | Emoji é bem-vindo, faz parte da marca |

---

## 16. Como usar este arquivo com uma IA

Prompts que funcionam bem:

> "Leia `NOTION-DESIGN-SYSTEM.md` e crie a landing page seguindo exatamente os
> tokens da seção 12 e a estrutura de seções da seção 10."

> "Refatore `Hero.tsx` para seguir o `NOTION-DESIGN-SYSTEM.md`. Depois rode o
> checklist da seção 14 e me diga o que ainda não está conforme."

> "Audite este componente contra a seção 15 (anti-padrões) do
> `NOTION-DESIGN-SYSTEM.md` e liste as violações."

Dica: peça sempre a verificação contra o **checklist da seção 14** ao final. É o que
transforma "parecido" em "igual".

---

## 17. Procedência dos dados

Transparência sobre como este documento foi montado, porque isso afeta o quanto você
deve confiar em cada valor:

**O acesso direto ao `notion.com` foi bloqueado** pela política de rede deste
ambiente (o gateway respondeu 403 ao CONNECT para `www.notion.com`). Não foi possível
abrir o site, baixar o CSS nem inspecionar o DOM. O mesmo bloqueio atingiu os sites
de extração de tokens (`designmd.cc`, `designmd.co`) e o repositório
`VoltAgent/awesome-design-md`, fora do escopo de repositórios desta sessão.

Em consequência, os valores vieram de duas origens:

| Categoria | Confiança | Origem |
|---|---|---|
| Cores funcionais (`#097fe8`, `#0075de`, `#005bab`) | **Alta** | Extrações publicadas, citadas literalmente |
| Neutros (`#f6f5f4`, `#191918`, `#615d59`) | **Alta** | Idem, com contagem de uso e valores HSL |
| Raios (8px / 12px), base de 4px, escala de espaçamento | **Alta** | Idem |
| Sombra `rgba(25,25,25,0.027)` em camadas | **Alta** | Idem |
| Padding de botão `10px 18px`, corpo 16px/400, títulos 20px+/500–600 | **Alta** | Idem |
| Fonte (NotionInter, derivada de Inter) | **Alta** | Idem |
| Restante da escala tipográfica e letter-spacing exatos | **Média** | Reconstruído a partir da regra descrita nas fontes ("tracking negativo escala com o tamanho") + convenções do Inter |
| Tokens de motion (durações, easings) | **Média** | As fontes descrevem a escala em geral, não os valores específicos do Notion |
| Tons pastel `--tint-*` | **Média** | São as cores de propriedade do produto Notion, amplamente documentadas; o site as reusa |
| Navy `#0f1b2d`, roxo `#6f56d9` | **Baixa — aproximados** | Descritos qualitativamente ("hero navy", "CTA roxo"), sem hex publicado |
| Modo escuro | **Baixa — aproximado** | Baseado no app, não no site de marketing |
| Estrutura de seções, ilustrações, comportamento do header | **Média** | Descrições qualitativas consistentes entre fontes |

**Conflito conhecido e não resolvido:** as fontes divergem sobre o CTA primário —
azul retangular `#097fe8` (extrações de token) versus roxo em formato pill sobre hero
navy (análises da home recente). Provavelmente são superfícies ou versões diferentes
do site. O documento adota o azul e sinaliza a alternativa na seção 3.3.

**Para elevar tudo à confiança alta:** abra `notion.com/pt` no seu navegador, use o
DevTools (aba Computed / Fonts) e me passe os valores — ou rode o site num ambiente
com acesso liberado. Eu atualizo os tokens marcados como médios e baixos.

---

*Documento gerado para servir de referência de design a agentes de IA.*
