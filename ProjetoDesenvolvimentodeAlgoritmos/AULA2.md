# Projeto e Desenvolvimento de Algoritmos
# Aula 2 – Algoritmos
---
# Objetivos da Aula


- Compreender o conceito de algoritmo.
- Conhecer as principais formas de representação de algoritmos.
- Identificar a estrutura básica de um algoritmo.
- Entender os conceitos de entrada, processamento e saída de dados.
- Interpretar algoritmos escritos em pseudocódigo e fluxogramas.

---

# O que é um Algoritmo?

Segundo o material da disciplina, um algoritmo pode ser definido como uma **coleção de instruções que descrevem, em uma linguagem de alto nível, uma tarefa a ser realizada por um computador**.

Também são consideradas definições corretas:

- Um conjunto de regras que define precisamente uma sequência de operações.
- Uma sequência lógica, finita e definida de instruções para resolver um problema ou executar uma tarefa.
- Uma sequência finita de instruções bem definidas e não ambíguas, executadas em tempo finito.

## Características de um Algoritmo

Um algoritmo deve ser:

- Finito (possui início e fim).
- Bem definido.
- Sem ambiguidades.
- Lógico.
- Executável.

---

# Estrutura Básica de um Algoritmo

Todo algoritmo segue uma estrutura semelhante:

```text
Início

Entrada de dados

Processamento

Saída de dados

Fim
```

---

# Entrada de Dados

A entrada corresponde às informações fornecidas ao algoritmo.

Exemplos:

```text
Ler nome

Ler idade

Ler nota
```

---

# Processamento

É a etapa onde os dados são manipulados ou calculados.

Exemplo:

```text
media ← (nota1 + nota2 + nota3) / 3
```

É nesta etapa que ocorrem:

- Cálculos;
- Comparações;
- Decisões.

---

# Saída de Dados

É a etapa responsável por apresentar os resultados.

Exemplos:

```text
Imprimir média

Mostrar resultado
```

---

# Exemplo Completo

```text
Início

Ler nota1

Ler nota2

Ler nota3

media ← (nota1 + nota2 + nota3) / 3

Imprimir media

Fim
```

### Identificando cada etapa

| Etapa | Exemplo |
|------|---------|
| Entrada | Ler nota1, nota2 e nota3 |
| Processamento | Calcular a média |
| Saída | Mostrar a média |

---

# Operador de Atribuição

Nos algoritmos utiliza-se normalmente o operador:

```text
←
```

Ele significa:

> **Recebe um valor.**

Exemplo:

```text
media ← (nota1 + nota2 + nota3) / 3
```

Leitura:

> A variável **media recebe** o resultado da expressão.

---

# Cálculo da Média

O algoritmo utilizado no exercício foi:

```text
media ← (nota1 + nota2 + nota3) / 3
```

### Exemplo

```text
nota1 = 10

nota2 = 8

nota3 = 6
```

Cálculo:

```text
(10 + 8 + 6) / 3

24 / 3

8
```

Resultado:

```text
8
```

---

# Estruturas de Decisão

O exercício também apresentou uma condição para verificar se um aluno foi aprovado.

Exemplo:

```text
Se media >= 5

    Imprimir "Aprovado"

Senão

    Imprimir "Reprovado"
```

### Operadores de comparação

| Operador | Significado |
|----------|-------------|
| > | Maior que |
| < | Menor que |
| >= | Maior ou igual |
| <= | Menor ou igual |
| = | Igual |
| <> | Diferente |

---

# Fluxograma

Fluxograma é a representação gráfica de um algoritmo.

Seu objetivo é facilitar a visualização da sequência de execução.

## Principais símbolos

### Início / Fim

Indica onde o algoritmo começa e termina.

---

### Entrada / Saída

Representa leitura ou impressão de dados.

Exemplos:

```text
Ler nota

Mostrar média
```

---

### Processamento

Representa operações ou cálculos.

Exemplo:

```text
media ← (nota1 + nota2 + nota3) / 3
```

---

### Decisão

Representa uma condição.

Exemplo:

```text
media >= 5 ?
```

Possui dois caminhos:

- Sim
- Não

---

# Pseudocódigo

O pseudocódigo é uma forma textual de representar algoritmos.

Exemplo:

```text
Início

Ler idade

Se idade >= 18

    Imprimir "Maior de idade"

Fim
```

---

# Questões que Caíram no Exercício

## Questão 1

Modificar um algoritmo para imprimir:

```text
Se media >= 5

    Imprimir "Aprovado"

Senão

    Imprimir "Reprovado"
```

### Conceito cobrado

Estrutura de decisão (SE/SENÃO).

---

## Questão 2

Transformar um algoritmo em um fluxograma.

### Conceitos cobrados

- Entrada;
- Processamento;
- Saída.

---

## Questão 3

Calcular a média das notas:

```text
10

8

6
```

Resultado:

```text
8
```

---

## Questão 4

Pergunta:

> Qual descrição de algoritmo está errada?

### Gabarito apresentado pela disciplina

A definição considerada correta foi:

> **"Uma coleção de instruções que descrevem em uma linguagem de alto nível uma tarefa a ser realizada por um computador."**

Essa definição deve ser considerada para fins de prova, conforme o material da disciplina.

---

# Ponto para Revisão

O único erro cometido no exercício foi relacionado à definição de algoritmo.

### Definição para decorar

> Uma coleção de instruções que descrevem, em uma linguagem de alto nível, uma tarefa a ser realizada por um computador.

---

# Resumo para Decorar

## Algoritmo

Coleção de instruções que descrevem, em uma linguagem de alto nível, uma tarefa a ser realizada por um computador.

---

## Entrada

Recebe informações.

---

## Processamento

Realiza cálculos e operações.

---

## Saída

Apresenta o resultado.

---

## Fluxograma

Representação gráfica de um algoritmo.

---

## Pseudocódigo

Representação textual de um algoritmo.

---

## Operador de Atribuição

```text
←
```

Significa:

**Recebe um valor.**

---

