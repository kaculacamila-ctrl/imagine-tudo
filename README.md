# Imagine Tudo — Landing Page

> **Possibilidades infinitas em um click.**

Landing page da **Imagine Tudo**, loja online que nasceu do sonho de três irmãs de empreender e mudar a própria realidade. A página apresenta a história da loja, as categorias de produtos, uma galeria de imagens e os canais de contato.

Projeto feito para o **Desafio 01**: criar uma landing page responsiva, com HTML semântico e CSS externo, publicada no GitHub Pages.

## 🔗 Links

- **Site publicado:** https://kaculacamila-ctrl.github.io/imagine-tudo/
- **Repositório:** https://github.com/kaculacamila-ctrl/imagine-tudo

## 🧱 Estrutura da página

| Seção | O que tem |
|---|---|
| **Header** (`<header>` + `<nav>`) | Logo do gênio, nome da loja e menu com links para cada seção |
| **Hero** (`<section id="inicio">`) | Título principal (`<h1>`), descrição curta e dois botões de chamada para ação (CTA) |
| **Sobre** (`<section id="sobre">`) | Quem somos e três valores da loja |
| **História** (`<section id="historia">`) | A história das três irmãs em 4 capítulos (lista numerada `<ol>`) e uma caricatura delas |
| **Produtos** (`<section id="produtos">`) | 4 cards (`<article>`): Presentes, Casa e decoração, Beleza e Acessórios |
| **Destaques** (`<section id="destaques">`) | 4 produtos demonstrativos com foto real: porta escova multifuncional, luz de LED dupla, copo térmico de inox e ralador/fatiador |
| **Galeria** (`<section id="galeria">`) | 6 imagens com `<figure>` e `<figcaption>` |
| **Contato** (`<section id="contato">`) | WhatsApp, Instagram e e-mail dentro de `<address>` |
| **Footer** (`<footer>`) | Nome, slogan e direitos autorais |

## 🛠️ Tecnologias

- **HTML5** semântico: `header`, `nav`, `main`, `section`, `article`, `figure`, `address`, `footer`
- **CSS3** em arquivo externo (`css/style.css`): variáveis CSS, Flexbox, Grid, `clamp()` e media queries
- **Google Fonts**: Bree Serif (títulos) e Poppins (textos)
- **Git e GitHub** para versionamento, e **GitHub Pages** para publicação
- **Inteligência Artificial** (Claude, da Anthropic) como apoio, documentado abaixo

Regras do desafio respeitadas: **sem JavaScript, sem CSS inline e sem tag `<style>` no HTML.**

## 📱 Responsividade

O CSS foi escrito pensando primeiro no celular (*mobile first*) e depois ampliado com media queries:

| Tela | Largura | Layout |
|---|---|---|
| Celular | até 599px | Tudo em 1 coluna; menu centralizado embaixo do logo; botões do hero ocupam a largura toda |
| Tablet | a partir de 600px | Cards e galeria em 2 colunas; valores e contatos em 3 colunas |
| Desktop | a partir de 992px | Hero em 2 colunas (texto + logo); 4 cards de produtos; galeria em 3 colunas |

A página foi testada em 375px, 768px e 1440px de largura, sem rolagem horizontal.

## ♿ Acessibilidade

- Todas as imagens têm `alt` descritivo
- Hierarquia de títulos correta: um `<h1>` no hero, `<h2>` em cada seção e `<h3>` nos cards e valores
- `lang="pt-BR"` no HTML e `aria-label` no menu de navegação
- Contorno visível (`:focus-visible`) para quem navega pelo teclado
- Cores com bom contraste: texto escuro no fundo claro, dourado e branco nos fundos roxos

## 🎨 Paleta de cores

Tirada do próprio logo da loja:

| Cor | Hex | Onde aparece |
|---|---|---|
| Roxo | `#6A1FE0` | Início do degradê do hero, links e botão Contato |
| Roxo escuro | `#2B1858` | Títulos, seção de contato e rodapé |
| Rosa | `#C2409A` | Meio do degradê e títulos dos valores |
| Coral | `#E0605A` | Final do degradê do hero |
| Dourado | `#F7C948` | Título do hero, botão principal e detalhes |
| Azul | `#36B5D8` | Ilustrações (a cor do gênio) |

## 📂 Arquivos

```
imagine-tudo/
├── index.html          # Estrutura da página
├── css/
│   └── style.css       # Todos os estilos
├── img/
│   ├── genio.webp              # Mascote (gênio) recortado do logo
│   ├── irmas-caricatura.svg    # Caricatura das três irmãs
│   ├── porta-escova.webp, luz-led.webp, copo-termico.webp, ralador.webp  # Fotos dos produtos demonstrativos
│   └── *.svg                   # Ilustrações dos produtos e da galeria
└── README.md
```

## 🤖 Uso da Inteligência Artificial

Usei o **Claude** (assistente de IA da Anthropic) como parceiro no projeto. Eu passei a ideia, o nome, a história e o logo da loja, e a IA ajudou a montar a estrutura, os textos, a paleta e as ilustrações. Revisei cada parte e sei explicar as escolhas do código.

### Prompts usados

1. *"Pode me ajudar? Crie essa página sobre uma empresa"* (junto com o enunciado completo do Desafio 01)
   → A IA leu as regras do desafio e fez perguntas sobre o tema, as imagens e a publicação.
2. *"Chamada de Imagine Tudo. O sonho de 3 irmãs de mudar a vida realizando o sonho de empreender e mudar a sua realidade"*
   → Com isso a IA escreveu a seção **Sobre** e o tom dos textos.
3. *"Esse seria o logo da loja"* (enviei a imagem do logo do gênio)
   → A IA tirou a **paleta de cores** do logo (roxo, rosa, coral, dourado e azul), recortou o gênio do logo para o header e o hero (em WebP, mais leve) e usou o slogan como título do hero.
4. *"Incluir uma historinha contando a ideia do sonho de 3 irmãs, que desejavam ter independência financeira e buscavam uma vida melhor... uma ideia que saiu da caixinha. Essa foto, fazer como caricatura"* (enviei uma foto nossa na praia)
   → A IA escreveu a seção **História** em 4 capítulos e desenhou uma **caricatura em SVG** inspirada na foto (as três irmãs abraçadas no pôr do sol da praia).
5. *"Acrescente esses produtos como demonstrativos"* (enviei 4 fotos de produtos)
   → A IA criou a seção **Produtos em destaque**, com as fotos otimizadas em WebP (mais leves), descrições tiradas das embalagens e o selo "Demonstrativo".
6. Pedido de imagens para a galeria
   → A IA criou **ilustrações próprias em SVG** (presentes, casa, beleza, acessórios, festa e compra pelo celular), sem problema de direitos autorais.

### Como a IA ajudou

- **Ideias e paleta:** cores tiradas do logo e categorias de produtos para uma loja de variedades
- **Textos:** título, descrição do hero, história, valores e chamadas dos cards
- **Código:** estrutura semântica do HTML e CSS *mobile first* com Grid e Flexbox
- **Revisão:** checagem de que não havia JavaScript, CSS inline nem `<style>`, e teste de rolagem horizontal em celular, tablet e desktop

### O que eu sei explicar no código

- **Por que `<article>` nos cards:** cada produto é um conteúdo independente, que faria sentido sozinho.
- **Variáveis CSS (`:root`):** as cores ficam num lugar só; para trocar a paleta, basta mudar ali.
- **Mobile first:** o CSS base é o do celular, e os `@media (min-width: ...)` vão acrescentando colunas conforme a tela cresce.
- **`display: grid` com `repeat(n, 1fr)`:** divide o espaço em colunas iguais (2 no tablet, 3 ou 4 no desktop).
- **`clamp()` nos títulos:** o tamanho da fonte cresce com a tela, mas fica entre um mínimo e um máximo.
- **`position: sticky` no header:** o menu fica sempre visível no topo ao rolar a página.
- **Contador CSS (`counter-reset` / `counter-increment`) na História:** os números 1, 2, 3 e 4 dos capítulos são gerados pelo CSS, sem escrever os números no HTML.
- **`overflow-wrap: anywhere` no e-mail:** um texto longo quebra a linha e não cria rolagem horizontal no celular.

## ⚠️ Observações

- Os contatos (WhatsApp, Instagram e e-mail) são **exemplos** e podem ser trocados pelos reais no `index.html`.
- Os produtos em destaque são **demonstrativos**: as descrições foram tiradas das fotos e embalagens, e preço e disponibilidade são informados pelo contato.
- As imagens da galeria são ilustrações. Quando a loja tiver fotos dos produtos, basta trocar os arquivos na pasta `img/` e atualizar o `alt`.

---

Feito com sonho por três irmãs. 💜
