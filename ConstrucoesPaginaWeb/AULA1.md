# Construção de Páginas Web – Aula 1
## Introdução à Linguagem HTML

## Objetivos da Aula

- Conhecer os conceitos básicos da Web.
- Entender o que é HTML e sua função.
- Aprender a estrutura básica de um documento HTML.
- Conhecer as principais tags utilizadas para criar páginas.

---

# 1. Conceitos Básicos

## O que é a Web?

A **World Wide Web (WWW)** é um sistema que permite disponibilizar e acessar documentos pela Internet, independentemente da localização do usuário.

Esses documentos são chamados de **páginas web** e são acessados por meio de um navegador (browser).

---

# 2. URL (Uniform Resource Locator)

A **URL** é o endereço utilizado para localizar um recurso na Internet.

Exemplo:

```text
https://www.exemplo.com/index.html
```

Uma URL normalmente é composta por:

- Protocolo (`http` ou `https`)
- Nome do servidor (domínio)
- Caminho do arquivo
- Nome da página

---

# 3. Editores HTML

Os editores HTML facilitam a criação de páginas.

Exemplos:

- Visual Studio Code
- Notepad++
- Sublime Text
- Bloco de Notas

---

# 4. Características do HTML

HTML (**HyperText Markup Language**) é uma linguagem de marcação utilizada para estruturar páginas web.

Características:

- Arquivo de texto simples (ASCII/UTF-8).
- Pode ser criado em qualquer editor de texto.
- É interpretado pelo navegador.
- Utiliza **tags** para definir a estrutura do documento.

---

# 5. Tags (Marcações)

As **tags** informam ao navegador como o conteúdo deve ser exibido.

Exemplo:

```html
<p>Olá Mundo!</p>
```

Normalmente as tags possuem:

- Tag de abertura
- Conteúdo
- Tag de fechamento

Exemplo:

```html
<b>Texto em negrito</b>
```

Algumas tags não possuem fechamento (empty tags), como:

```html
<br>
<hr>
```

---

# 6. Estrutura Básica de um Documento HTML

Todo documento HTML possui uma estrutura padrão.

```html
<html>

<head>
    <title>Título da Página</title>
</head>

<body>

    Conteúdo da página.

</body>

</html>
```

## Função de cada elemento

### `<html>`

Representa todo o documento HTML.

### `<head>`

Contém informações da página que não aparecem diretamente ao usuário.

Exemplos:

- título
- estilos
- scripts
- metadados

### `<title>`

Define o título exibido na aba do navegador.

### `<body>`

Contém todo o conteúdo visível da página.

---

# 7. Separadores

## `<div>`

Utilizada para agrupar elementos.

Exemplo:

```html
<div>
    Conteúdo
</div>
```

---

## `<p>`

Representa um parágrafo.

```html
<p>Primeiro parágrafo.</p>
```

Cada `<p>` inicia um novo parágrafo.

---

# 8. Formatação Básica

## Negrito

```html
<b>Texto</b>
```

---

## Itálico

```html
<i>Texto</i>
```

---

## Sublinhado

```html
<u>Texto</u>
```

---

## Tachado

```html
<s>Texto</s>
```

---

## Sobrescrito

```html
<sup>Texto</sup>
```

---

## Subscrito

```html
<sub>Texto</sub>
```

---

# 9. Cabeçalhos

Os títulos são definidos pelas tags:

```html
<h1></h1>
<h2></h2>
<h3></h3>
<h4></h4>
<h5></h5>
<h6></h6>
```

Características:

- `<h1>` → maior título.
- `<h6>` → menor título.
- São usados para organizar o conteúdo da página.

---

# 10. Caracteres Especiais

Alguns caracteres possuem códigos próprios em HTML.

Exemplos comuns:

```html
&lt;    <
&gt;    >
&amp;   &
&nbsp;  espaço
```

Também podem ser usados para representar caracteres acentuados.

---

# 11. Texto Pré-formatado

A tag:

```html
<pre>
```

preserva exatamente a formatação do texto.

Exemplo:

```html
<pre>
Linha 1
    Linha 2
        Linha 3
</pre>
```

Ela mantém:

- espaços;
- tabulações;
- quebras de linha.

---

# Resumo 

- HTML é uma linguagem de marcação.
- As páginas são compostas por **tags**.
- Todo documento possui a estrutura:

```html
<html>
<head>
<title></title>
</head>
<body>
</body>
</html>
```

- `<head>` contém informações da página.
- `<body>` contém o conteúdo exibido.
- `<div>` agrupa elementos.
- `<p>` cria parágrafos.
- `<b>`, `<i>`, `<u>` fazem formatação de texto.
- `<h1>` até `<h6>` definem títulos.
- `<pre>` preserva espaços e quebras de linha.
- A URL é o endereço de um recurso na Web.
- HTML pode ser escrito em qualquer editor de texto.

---