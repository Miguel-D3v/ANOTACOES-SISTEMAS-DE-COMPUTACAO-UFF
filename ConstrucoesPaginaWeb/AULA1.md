📚 AULA 1 - Introducao ao HTML

1. 🌐 Conceitos básicos da Web

Web (World Wide Web)

- Permite disponibilizar documentos independentemente da localização.
- Utiliza referências por meio de hipertextos.

Home Page

- Página inicial ou principal de um site.

Tecnologia Cliente-Servidor

- Cliente: normalmente o navegador.
- Servidor: servidor Web que disponibiliza os recursos solicitados.

HTML - HyperText Markup Language

- Linguagem de marcação utilizada para estruturar documentos.
- É interpretada pelo navegador.
- É independente da plataforma de visualização.

---

2. 🔗 URL - Uniform Resource Locator

A URL é utilizada para localizar um recurso na Internet.

Estrutura básica

protocolo://servidor/diretório/arquivo

Exemplo:

http://equipe.nce.ufrj.br/joao/programacao/index.htm

Protocolos

O protocolo mais comum na Web é o HTTP:

HTTP = HyperText Transfer Protocol

Outros protocolos podem ser utilizados, como "ftp" e "telnet".

---

3. 🛠️ Editores HTML

Os editores HTML facilitam o processo de criação de páginas Web.

Existem diferentes tipos:

- Filtros conversores: transformam documentos para HTML.
- Editores de tags: permitem trabalhar diretamente com as marcações HTML.
- Editores WYSIWYG: permitem visualizar o resultado enquanto a página é criada.
- Gerenciadores de site: auxiliam na criação e administração de páginas e sites.

---

4. 📄 Características gerais do HTML

Um documento HTML:

- É baseado em texto puro.
- O interpretador HTML não depende da formatação feita por TAB, CR e LF.
- Os navegadores tradicionalmente não diferenciam letras maiúsculas de minúsculas.
- Possui uma estrutura baseada em tags (marcações).
- A linguagem é padronizada pelo W3C.

«Atenção: o material apresenta a versão HTML 4.01, portanto essa informação pertence ao contexto histórico da aula.»

---

5. 🏷️ Tags (marcações)

As tags informam ao navegador como determinado conteúdo deve ser interpretado ou formatado.

Empty Tag

Não possui conteúdo entre abertura e fechamento.

<nome>

Tem efeito no ponto do documento onde é inserida.

Container Tag

Delimita um trecho do documento.

<nome> ... </nome>

Possui:

- tag de abertura;
- conteúdo;
- tag de fechamento.

Comentários

É possível inserir comentários no código:

<!-- comentário -->

Os comentários não são exibidos como conteúdo normal da página.

---

6. 🧱 Estrutura básica de um documento HTML

A estrutura padrão apresentada na aula é:

<html>
    <head>
        <title>...</title>
    </head>

    <body>
        ...
    </body>
</html>

Principais partes

"<html>"
→ Elemento que envolve todo o documento.

"<head>"
→ Contém informações sobre o documento.

"<title>"
→ Define o título do documento.

"<body>"
→ Contém o conteúdo exibido na página.

Regra importante

A estrutura padrão deve ser respeitada, mesmo que alguns navegadores consigam interpretar documentos fora dessa estrutura.

---

7. ↔️ Separadores

São elementos utilizados para dividir o conteúdo em parágrafos, seções e linhas.

Tag| Função
"<div>...</div>"| Conjunto de parágrafos/seções
"<p>...</p>"| Início de um parágrafo
"<br>"| Quebra de linha
"<hr>"| Linha horizontal

Exemplo:

<p>Primeiro parágrafo.</p>
<p>Segundo parágrafo.</p>

<hr>

Texto 1<br>
Texto 2

---

8. ✍️ Formatação básica

Estilos físicos

Tag| Função
"<b>...</b>"| Negrito
"<i>...</i>"| Itálico
"<u>...</u>"| Sublinhado
"<tt>...</tt>"| Texto mono-espaçado
"<sub>...</sub>"| Subscrito
"<sup>...</sup>"| Sobrescrito
"<big>...</big>"| Aumenta o tamanho do texto

Estilos lógicos

Tag| Função
"<em>...</em>"| Ênfase
"<cite>...</cite>"| Citação

---

9. 📰 Cabeçalhos

HTML possui cabeçalhos de:

<h1>...</h1>

até

<h6>...</h6>

Hierarquia

<h1> → maior tamanho
<h2>
<h3>
<h4>
<h5>
<h6> → menor tamanho

Exemplo:

<h1>Título principal</h1>
<h2>Subtítulo</h2>

---

10. 🔤 Caracteres especiais

Alguns caracteres precisam ser representados por códigos HTML, especialmente quando possuem significado especial na linguagem.

Exemplos

Caractere| Código HTML
á| "&aacute;"
ã| "&atilde;"
â| "&acirc;"
ç| "&ccedil;"
<| "&lt;"
>| "&gt;"
&| "&amp;"
"| "&quot;"
©| "&copy;"
®| "&reg;"

Importante

O uso dessas entidades evita que determinados caracteres sejam confundidos com elementos da linguagem HTML.

---

11. 📝 Texto pré-formatado

A tag:

<pre>...</pre>

é utilizada quando queremos preservar a formatação existente no texto.

Ela pode ser útil quando:

- espaços e quebras de linha precisam ser mantidos;
- deseja-se aproveitar a formatação original do texto;
- existem caracteres de controle como TAB, CR e LF.

Também pode conter tags embutidas.

Exemplo:

<pre>
Nome: Miguel
Curso: Computação
</pre>

---

🧠 Resumo para memorizar

WEB
├── Documentos na Internet
├── Hipertextos
├── Cliente-Servidor
└── Navegador + Servidor Web

HTML
├── Linguagem de marcação
├── Estrutura documentos Web
├── Interpretada pelo navegador
└── Utiliza TAGS

URL
└── protocolo://servidor/diretório/arquivo

ESTRUTURA HTML
<html>
├── <head>
│   └── <title>
└── <body>

SEPARADORES
├── <div> → conjunto de parágrafos/seções
├── <p>   → parágrafo
├── <br>  → quebra de linha
└── <hr>  → linha horizontal

FORMATAÇÃO
├── <b>   → negrito
├── <i>   → itálico
├── <u>   → sublinhado
├── <tt>  → mono-espaçado
├── <sub> → subscrito
├── <sup> → sobrescrito
└── <big> → aumenta texto

CABEÇALHOS
<h1> → maior
...
<h6> → menor

CARACTERES ESPECIAIS
<  → &lt;
>  → &gt;
&  → &amp;
"  → &quot;

PRÉ-FORMATADO
<pre>...</pre>
→ preserva a formatação do texto

🎯 Para a prova, lembre principalmente

- HTML = linguagem de marcação para estruturar páginas Web.
- URL = endereço utilizado para localizar recursos.
- HTTP = protocolo utilizado na Web.
- Tags = marcações que definem a estrutura ou comportamento do conteúdo.
- Empty Tag = não possui conteúdo entre abertura e fechamento.
- Container Tag = possui abertura e fechamento e envolve conteúdo.
- "<html>" = estrutura geral do documento.
- "<head>" = informações do documento.
- "<title>" = título da página.
- "<body>" = conteúdo exibido.
- "<p>" = parágrafo.
- "<br>" = quebra de linha.
- "<hr>" = linha horizontal.
- "<h1>" até "<h6>" = níveis de cabeçalho.
- "<pre>" = preserva a formatação do texto.
