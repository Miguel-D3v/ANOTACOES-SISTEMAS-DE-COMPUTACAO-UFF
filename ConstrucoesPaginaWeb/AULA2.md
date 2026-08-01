# Construção de Páginas Web – Aula 2
## Listas e Links

## Objetivos da Aula

- Aprender a criar listas numeradas e não numeradas.
- Compreender listas de definição.
- Criar links entre páginas.
- Entender a diferença entre caminhos relativos e absolutos.
- Utilizar âncoras para navegação dentro da página.
- Criar links para envio de e-mails.
- Referenciar documentos de outros tipos (imagens, vídeos, áudios, arquivos etc.).

---

# 1. Listas em HTML

As listas são utilizadas para organizar informações em uma página.

O HTML possui três tipos de listas:

- Lista não numerada (`<ul>`)
- Lista numerada (`<ol>`)
- Lista de definição (`<dl>`)

---

# 2. Listas Não Numeradas

São listas onde cada item é representado por um símbolo (marcador).

## Tags utilizadas

```html
<ul>
    <li>Item 1</li>
    <li>Item 2</li>
    <li>Item 3</li>
</ul>
```

Resultado:

- Item 1
- Item 2
- Item 3

---

## Tag `<ul>`

Define uma lista não ordenada.

## Tag `<li>`

Representa cada item da lista.

---

## Atributo `type`

Permite alterar o marcador.

Valores:

| Valor | Resultado |
|--------|-----------|
| disc | ● (padrão) |
| circle | ○ |
| square | ■ |

Exemplo:

```html
<ul type="square">
    <li>HTML</li>
    <li>CSS</li>
    <li>JavaScript</li>
</ul>
```

---

# 3. Listas Numeradas

Utilizadas quando a ordem dos itens é importante.

## Estrutura

```html
<ol>
    <li>Primeiro</li>
    <li>Segundo</li>
    <li>Terceiro</li>
</ol>
```

Resultado:

1. Primeiro
2. Segundo
3. Terceiro

---

## Tag `<ol>`

Cria uma lista ordenada.

## Tag `<li>`

Representa um item da lista.

---

## Atributo `type`

Define o formato da numeração.

| Valor | Exemplo |
|--------|----------|
| 1 | 1,2,3 |
| A | A,B,C |
| a | a,b,c |
| I | I,II,III |
| i | i,ii,iii |

Exemplo:

```html
<ol type="A">
    <li>HTML</li>
    <li>CSS</li>
    <li>JavaScript</li>
</ol>
```

---

## Atributo `start`

Define o número inicial da lista.

```html
<ol start="5">
```

Resultado:

5.
6.
7.

---

## Atributo `value`

Permite alterar a numeração de um item específico.

```html
<ol>
    <li>HTML</li>
    <li value="10">CSS</li>
    <li>JavaScript</li>
</ol>
```

Resultado:

1.
10.
11.

---

# 4. Listas de Definição

São semelhantes aos verbetes de um dicionário.

Utilizadas para apresentar:

- termo;
- descrição do termo.

---

## Tags

### `<dl>`

Lista de definições.

### `<dt>`

Termo.

### `<dd>`

Descrição do termo.

Exemplo:

```html
<dl>

    <dt>HTML</dt>
    <dd>Linguagem de marcação.</dd>

    <dt>CSS</dt>
    <dd>Folhas de estilo.</dd>

</dl>
```

Resultado:

**HTML**

Linguagem de marcação.

**CSS**

Folhas de estilo.

---

# Resumo das Tags de Listas

| Tag | Função |
|------|---------|
| `<ul>` | Lista não ordenada |
| `<ol>` | Lista ordenada |
| `<li>` | Item da lista |
| `<dl>` | Lista de definição |
| `<dt>` | Termo |
| `<dd>` | Definição |

---

# 5. Links (Hiperlinks)

Uma das características mais importantes da Web é permitir navegar entre documentos.

Os links podem apontar para:

- outra página;
- outro site;
- um arquivo;
- um ponto da mesma página.

---

# 6. Tag `<a>`

É utilizada para criar links.

Exemplo:

```html
<a href="https://www.google.com">
Google
</a>
```

Ao clicar, o navegador abrirá a página indicada.

---

# 7. Atributo `href`

O atributo **href** informa o destino do link.

```html
<a href="pagina.html">
Abrir Página
</a>
```

---

# 8. Caminhos Absolutos e Relativos

## Caminho Absoluto

Possui o endereço completo.

```text
https://www.site.com/pasta/pagina.html
```

É utilizado quando o arquivo está em outro servidor.

---

## Caminho Relativo

Utiliza apenas a localização do arquivo dentro do projeto.

Exemplo:

```text
pagina.html
```

ou

```text
../imagens/logo.png
```

O símbolo:

```text
..
```

significa:

> voltar uma pasta.

Exemplo:

```
Projeto
│
├── index.html
│
└── imagens
      logo.png
```

Para acessar o logo:

```html
<img src="imagens/logo.png">
```

---

# 9. Âncoras

Permitem navegar para outra parte da mesma página.

Muito utilizadas em:

- índices;
- sumários;
- botão "Voltar ao topo".

---

## Criando uma âncora

```html
<a name="inicio"></a>
```

---

## Acessando a âncora

```html
<a href="#inicio">
Voltar ao início
</a>
```

O símbolo `#` indica uma referência interna.

---

## Também é possível acessar uma âncora de outra página

```html
<a href="pagina.html#contato">
Contato
</a>
```

---

# 10. Link para E-mail

É possível abrir automaticamente o programa de e-mail do usuário.

Utiliza-se:

```html
mailto:
```

Exemplo:

```html
<a href="mailto:contato@empresa.com">
Enviar e-mail
</a>
```

Ao clicar, será aberta a aplicação de e-mail padrão.

---

# 11. Links para Outros Arquivos

O HTML permite criar links para diversos tipos de documentos:

- imagens;
- PDF;
- áudio;
- vídeo;
- arquivos compactados;
- qualquer outro arquivo.

Exemplo:

```html
<a href="manual.pdf">
Baixar Manual
</a>
```

---

# Boas Práticas

- Prefira caminhos relativos quando os arquivos estiverem no mesmo projeto.
- Utilize nomes de arquivos sem espaços.
- Organize o projeto em pastas.
- Teste sempre os links.
- Respeite letras maiúsculas e minúsculas nas URLs.

---

# Resumo para Prova

- `<ul>` cria listas não ordenadas.
- `<ol>` cria listas ordenadas.
- `<li>` representa um item da lista.
- `<dl>`, `<dt>` e `<dd>` criam listas de definição.
- O atributo `type` altera o tipo de marcador ou numeração.
- O atributo `start` define onde a numeração começa.
- O atributo `value` altera a numeração de um item específico.
- `<a>` cria links.
- `href` define o destino do link.
- Caminhos podem ser absolutos ou relativos.
- `../` significa voltar uma pasta.
- Âncoras utilizam `name` e `#`.
- `mailto:` cria um link para envio de e-mails.
- Links podem apontar para páginas, imagens, PDFs, vídeos, músicas e outros arquivos.

---

# Principais Tags da Aula

```html
<ul>
<ol>
<li>
<dl>
<dt>
<dd>

<a>

href

name

mailto:
```

---
