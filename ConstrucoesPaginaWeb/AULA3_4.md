

# 📖 Aula 3 — Imagens e Mapas Clicáveis

## Objetivos

- Inserir imagens em documentos HTML.
- Configurar tamanho, alinhamento e espaçamento das imagens.
- Utilizar imagens como links.
- Definir imagens de fundo.
- Conhecer os formatos GIF e JPG.
- Criar mapas clicáveis.

---

# 1. Tag `<img>`

A tag `<img>` é utilizada para inserir imagens em uma página HTML.

## Sintaxe

```html
<img src="imagem.jpg">
```

### Principais atributos

| Atributo | Função |
|----------|--------|
| `src` | Caminho (URL) da imagem. |
| `alt` | Texto alternativo exibido quando a imagem não pode ser carregada. |
| `align` | Define o alinhamento da imagem em relação ao texto. |

### Valores do `align`

| Valor | Função |
|--------|--------|
| `top` | Alinha ao topo. |
| `middle` | Alinha ao meio. |
| `bottom` | Alinha na parte inferior. |
| `left` | Posiciona à esquerda. |
| `right` | Posiciona à direita. |

---

# 2. Dimensões da imagem

## `width`

Define a largura da imagem.

```html
<img src="foto.jpg" width="300">
```

## `height`

Define a altura da imagem.

```html
<img src="foto.jpg" height="200">
```

---

# 3. Espaçamento

## `hspace`

Define o espaço horizontal ao redor da imagem.

```html
<img src="foto.jpg" hspace="20">
```

## `vspace`

Define o espaço vertical ao redor da imagem.

```html
<img src="foto.jpg" vspace="20">
```

---

# 4. Imagens como Links

Uma imagem pode funcionar como um link quando colocada dentro da tag `<a>`.

```html
<a href="pagina.html">
    <img src="logo.png">
</a>
```

### Atributo `border`

Define a largura da borda da imagem quando utilizada como link.

```html
<img src="logo.png" border="2">
```

Se não informado, o navegador (HTML 4) utilizava borda padrão de **2 pixels**.

---

# 5. Imagem de Fundo

A imagem de fundo é definida pelo atributo `background` da tag `<body>`.

```html
<body background="fundo.jpg">
```

### Características

- A imagem é repetida automaticamente (ladrilho).
- Deve existir contraste entre o fundo e o texto.

✔ Fundo claro → Texto escuro

✔ Fundo escuro → Texto claro

---

# 6. GIF x JPG

## GIF

**Graphics Interchange Format**

Características:

- Codificação LZW.
- Até 256 cores.
- Ideal para:
    - Logos
    - Ícones
    - Desenhos
    - Botões

---

## JPG (JPEG)

**Joint Photographers Expert Group**

Características:

- Criado para fotografias.
- Utiliza transformações matemáticas.
- Ideal para imagens com muitas cores e tonalidades.

---

# 7. Mapas Clicáveis

Permitem que diferentes regiões de uma única imagem funcionem como links diferentes.

## Tipos de regiões

- Rectangle
- Circle
- Polygon

## Implementações

### Server Side Maps

O servidor identifica a região clicada.

### Client Side Maps

O navegador identifica a região clicada.

---

# 8. Ligando o mapa à imagem

```html
<img src="mapa.jpg" usemap="#MapaBrasil">

<map name="MapaBrasil">

</map>
```

### usemap

Liga a imagem ao mapa.

### map

Define o mapa clicável.

---

# 9. Tag `<area>`

Cada região clicável é criada com:

```html
<area
    shape=""
    coords=""
    href=""
    alt="">
```

## Atributos

| Atributo | Função |
|----------|--------|
| `shape` | Tipo da região. |
| `coords` | Coordenadas da região. |
| `href` | Link associado. |
| `alt` | Texto alternativo. |

---

# 10. Tipos de Região

## Circle

Centro + Raio

```html
coords="70,80,30"
```

Formato:

```text
X,Y,Raio
```

---

## Rectangle

Canto superior esquerdo + canto inferior direito.

```html
coords="20,70,100,110"
```

Formato:

```text
X1,Y1,X2,Y2
```

---

## Polygon

Lista das coordenadas de todos os vértices.

```html
coords="20,80,60,10,100,80"
```

Formato:

```text
X1,Y1,X2,Y2,X3,Y3...
```

---

# 📝 Resumo Aula 3

- `<img>` → insere imagem.
- `src` → caminho da imagem.
- `alt` → texto alternativo.
- `align` → alinhamento.
- `width` → largura.
- `height` → altura.
- `hspace` → espaço horizontal.
- `vspace` → espaço vertical.
- `border` → largura da borda.
- `background` → imagem de fundo.
- GIF → poucas cores (logos e desenhos).
- JPG → fotografias.
- `usemap` → associa imagem ao mapa.
- `<map>` → cria o mapa.
- `<area>` → cria uma região clicável.
- `shape` → formato da região.
- `coords` → coordenadas.
- `href` → destino do link.

---

# 🎯 O que decorar (Aula 3)

✔ GIF → até 256 cores.

✔ JPG → fotografias.

✔ `circle` → Centro + Raio.

✔ `rectangle` → Dois cantos.

✔ `polygon` → Lista dos vértices.

✔ `usemap` liga a imagem ao mapa.

✔ `<area>` cria regiões clicáveis.

---

---

# 📖 Aula 4 — Cores, Fontes e Multimídia

> **Observação:** O PDF enviado não pôde ser extraído automaticamente. O resumo abaixo foi elaborado apenas com os tópicos identificados durante a análise do material, sem acrescentar conteúdo que não pôde ser lido.

---

# Objetivos

- Especificar cores em HTML.
- Configurar fontes.
- Realizar troca automática de páginas.
- Inserir áudio, vídeo e animações.

---

# 1. Especificação de Cores

As cores podem ser definidas de duas formas.

## Pelo nome

```html
bgcolor="red"
```

## Pelo código RGB hexadecimal

```html
bgcolor="#FF0000"
```

Formato:

```text
#RRGGBB
```

---

# 2. Principais Cores

A aula apresenta exemplos de cores como:

- White
- Red
- Green
- Blue
- Yellow
- Gray
- Coral

Cada uma possui um código RGB correspondente.

---

# 3. Cores da Página

Atributos da tag `<body>`:

| Atributo | Função |
|----------|--------|
| `bgcolor` | Cor de fundo. |
| `text` | Cor do texto. |
| `link` | Cor dos links. |
| `alink` | Cor do link ativo. |
| `vlink` | Cor do link visitado. |

---

# 4. Fontes

Tag utilizada:

```html
<font>
```

Principais atributos:

| Atributo | Função |
|----------|--------|
| `size` | Tamanho da fonte. |
| `face` | Tipo da fonte. |
| `color` | Cor da fonte. |

---

# 5. Troca Automática de Página

Tag utilizada:

```html
<meta http-equiv="refresh">
```

Utilizada para:

- Atualizar automaticamente uma página.
- Redirecionar o usuário após determinado tempo.

---

# 6. Multimídia

A aula aborda a inserção de:

- Áudio
- Vídeo

Formatos citados:

- WAV
- MP3
- MIDI
- AVI
- MOV
- MPEG

---

# 7. Áudio e Vídeo Embutidos

Tag apresentada:

```html
<embed>
```

Atributos mencionados:

- hidden
- autostart
- loop
- width
- height
- align
- hspace
- vspace
- alt

---

# 8. Tags Dependentes do Navegador

Exemplos apresentados:

```html
<bgsound>
```

```html
<marquee>
```

```html
<blink>
```

---

# 9. Animações

A aula cita:

- GIF Animado
- HTML Dinâmico
- Applets Java

---

# 📝 Resumo Aula 4

- As cores podem ser definidas pelo nome ou por código RGB.
- O padrão RGB utiliza o formato `#RRGGBB`.
- `<body>` permite configurar cores da página.
- `<font>` configura tamanho, tipo e cor da fonte.
- `<meta http-equiv="refresh">` realiza atualização ou redirecionamento automático.
- `<embed>` permite inserir conteúdo multimídia.
- A aula apresenta formatos de áudio e vídeo.
- Também apresenta tags específicas de alguns navegadores e recursos de animação.

---

# 🎯 O que decorar (Aula 4)

✔ `bgcolor` → cor de fundo.

✔ `text` → cor do texto.

✔ `link` → cor dos links.

✔ `alink` → cor do link ativo.

✔ `vlink` → cor do link visitado.

✔ `<font>` → configuração da fonte.

✔ `size` → tamanho.

✔ `face` → tipo da fonte.

✔ `color` → cor.

✔ `<meta http-equiv="refresh">` → atualização/redirecionamento automático.

✔ `<embed>` → áudio e vídeo.

✔ Formatos citados:

- WAV
- MP3
- MIDI
- AVI
- MOV
- MPEG

✔ Recursos de animação:

- GIF Animado
- HTML Dinâmico
- Applets Java

---

# 📌 Revisão Geral

## Aula 3

- Imagens
- Links com imagens
- Fundo da página
- GIF x JPG
- Mapas clicáveis

## Aula 4

- Cores
- Fontes
- Atualização automática
- Multimídia
- Áudio
- Vídeo
- Animações

---

# 🧠 Macetes

- **GIF** → Gráficos (logos, ícones e desenhos).
- **JPG** → Fotografias.
- **`width`** → Largura.
- **`height`** → Altura.
- **`hspace`** → Espaço Horizontal.
- **`vspace`** → Espaço Vertical.
- **RGB** → `#RRGGBB`.
- **`<font>`** → Fonte.
- **`<embed>`** → Multimídia.
- **`<meta refresh>`** → Atualiza ou redireciona a página.