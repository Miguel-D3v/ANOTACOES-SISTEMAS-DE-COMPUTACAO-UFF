# Projeto e Desenvolvimento de Algoritmos
# Aula 3 – Tipos de Dados


---

# 1. Objetivos da Aula

Nesta aula são apresentados:

- Os tipos de dados manipulados pelos computadores.
- As formas de representação dos dados.
- As limitações existentes no armazenamento de dados pelos computadores.
- Os dados numéricos.
- Os dados literais.
- Os dados lógicos.

---

# 2. Tipos de Dados

Os algoritmos manipulam dados fornecidos pelos usuários e também devolvem dados aos usuários.

Os principais tipos de dados apresentados na aula são:

1. **Dados numéricos**
2. **Dados literais**
3. **Dados lógicos**

```text
Dados
├── Numéricos
├── Literais
└── Lógicos
```

---

# 3. Representação dos Dados

A representação dos dados nos algoritmos deve seguir padrões rígidos.

As linguagens de programação estabelecem regras para:

- Quais símbolos podem ser utilizados.
- Como esses símbolos devem ser combinados.

Portanto, não podemos escrever os dados de qualquer maneira.

É necessário seguir a forma de representação definida pela linguagem.

---

# 4. Convenções de Representação

Para descrever as regras de representação dos dados, a aula utiliza algumas convenções.

## Colchetes `[ ]`

Tudo que estiver entre colchetes é **opcional**.

Exemplo:

```text
[+ | -]
```

Significa que o sinal pode ou não aparecer.

---

## Chaves `{ }`

Tudo que estiver entre chaves deve ser repetido **zero ou mais vezes**.

Exemplo:

```text
algarismo {algarismo}
```

Significa que deve existir pelo menos um algarismo e podem existir outros depois dele.

---

## Barra vertical `|`

É utilizada para indicar **opções**.

Exemplo:

```text
'+' | '-'
```

Significa:

```text
+
ou
-
```

---

# 5. Símbolos Utilizados

A representação dos dados utiliza principalmente:

## Letras maiúsculas

```text
A B C D E F ... Z
```

## Letras minúsculas

```text
a b c d e f ... z
```

## Algarismos

```text
0 1 2 3 4 5 6 7 8 9
```

## Outros símbolos

Também podem existir outros caracteres, como:

```text
+
-
.
,
$
%
@
#
```

A utilização desses símbolos depende das regras de representação de cada tipo de dado.

---

# 6. Dados Numéricos

Antes de estudar os números utilizados pelos computadores, a aula apresenta os principais conjuntos numéricos estudados na Matemática.

Os tipos de dados numéricos manipulados pelos computadores são **subconjuntos dos conjuntos numéricos estudados na Matemática**.

Os conjuntos apresentados são:

- Naturais
- Inteiros
- Racionais
- Irracionais
- Reais
- Complexos

---

# 7. Números Naturais

Os números naturais são utilizados para representar quantidades.

### Exemplos

- Número de amigos.
- Quantidade de CDs.
- Número de ovelhas.

O conjunto apresentado na aula é:

```text
N = {0, 1, 2, 3, ...}
```

---

# 8. Números Inteiros

Os números inteiros podem assumir valores positivos, negativos e também o zero.

O conjunto é:

```text
Z = {..., -3, -2, -1, 0, +1, +2, +3, ...}
```

São utilizados para representar quantidades que podem assumir valores positivos e negativos.

### Exemplo

Se tenho 7 ovelhas e vendo 5:

```text
7 - 5 = 2
```

Se tenho 5 ovelhas e vendo 7:

```text
5 - 7 = -2
```

---

# 9. Números Racionais

São os números que podem ser representados por uma fração:

```text
p / q
```

onde `p` e `q` pertencem ao conjunto dos números inteiros e `q` é diferente de zero.

O conjunto pode ser representado por:

```text
Q = {p/q | p,q ∈ Z}
```

### Exemplos de utilização

- Temperaturas:
  ```text
  -10,0 °C
  ```

- Preços:
  ```text
  R$ 312,50
  ```

- Alturas:
  ```text
  1,75 m
  ```

---

# 10. Números Irracionais

São os números que **não podem ser representados por uma fração da forma `p/q`**, onde `p` e `q` pertencem aos números inteiros e `q` é diferente de zero.

Exemplos apresentados:

```text
π = 3,1415...
```

```text
e = 2,71828...
```

O conjunto dos irracionais pode ser representado por:

```text
Q'
```

---

# 11. Números Reais

Os números reais são formados pela união dos números:

- Racionais.
- Irracionais.

Portanto:

```text
R = Q ∪ Q'
```

O conjunto dos números reais é representado pela letra:

```text
R
```

---

# 12. Números Complexos

Os números complexos são representados na forma:

```text
a + ib
```

onde:

- `a` pertence aos números reais.
- `b` pertence aos números reais.
- `i` é a raiz quadrada de `-1`.

```text
i = √-1
```

O número `i` é chamado de **número imaginário**.

### Observação

Quando:

```text
b = 0
```

o número complexo se torna um número real.

Exemplo:

```text
5 + 0i = 5
```

---

# 13. Relação entre os Conjuntos Numéricos

Os conjuntos apresentados podem ser organizados da seguinte maneira:

```text
Naturais
   ↓
Inteiros
   ↓
Racionais
   ↓
Reais
```

Os irracionais também fazem parte dos reais:

```text
Reais
├── Racionais
└── Irracionais
```

Os números complexos incluem os números reais:

```text
Complexos
├── Reais
└── Imaginários
```

---

# 14. Números e Computadores

Computadores típicos manipulam principalmente:

- Números inteiros.
- Números reais.

Uma diferença importante é que os computadores trabalham internamente com números na **base 2**, enquanto normalmente utilizamos a **base 10**.

---

# 15. Limitação do Armazenamento

A quantidade de dígitos que um computador consegue armazenar é limitada.

Essa quantidade depende da:

> **largura da palavra de memória do computador.**

Portanto, um computador possui uma capacidade limitada para representar números.

---

# 16. Números Inteiros e Bits

Um bit pode representar dois valores:

```text
0
1
```

Com dois bits podemos representar quatro combinações:

```text
00
01
10
11
```

Portanto:

```text
2 bits → 2² = 4 possibilidades
```

De maneira geral:

```text
n bits → 2ⁿ possibilidades
```

---

# 17. Bit de Sinal

Normalmente, quando representamos números inteiros, **1 bit é reservado para representar o sinal**.

Esse bit permite diferenciar números positivos e negativos.

---

# 18. Inteiros em um Computador de 32 Bits

A aula apresenta o exemplo de um computador que utiliza:

```text
32 bits
```

para armazenar números inteiros.

Um dos bits é reservado para o sinal.

A faixa apresentada na aula é:

```text
-2³¹ ≤ N ≤ 2³¹ - 1
```

Existe um número negativo a mais porque não é necessário representar o número:

```text
-0
```

---

# 19. Representação de Números Inteiros

A definição apresentada na aula é:

```text
Inteiro = ['+' | '-'] algarismo {algarismo}
```

Vamos interpretar:

```text
['+' | '-']
```

O sinal é opcional.

Pode ser:

```text
+
```

ou:

```text
-
```

ou pode não existir.

Depois é obrigatório existir pelo menos um algarismo:

```text
algarismo
```

E podem existir outros algarismos:

```text
{algarismo}
```

---

# 20. Exemplos de Inteiros Válidos

```text
+3
3
-3
-121
+12345
```

Todos seguem a regra:

```text
['+' | '-'] algarismo {algarismo}
```

---

# 21. Exemplos de Inteiros Inválidos

## Espaço entre sinal e número

```text
- 3
```

Não é permitido.

O sinal deve estar diretamente junto do número.

---

## Número com ponto

```text
-1.0
```

Não é permitido como inteiro.

---

## Número com vírgula

```text
-2,0
```

Não é permitido como inteiro.

---

## Expoentes

A representação apresentada na aula não permite números inteiros utilizando expoentes.

---

# 22. Números Reais

A representação apresentada na aula é:

```text
Real = ['+' | '-'] algarismo {algarismo}.algarismo {algarismo}
```

Um número real:

1. Pode ou não possuir sinal.
2. Deve possuir pelo menos um algarismo antes do ponto.
3. Deve possuir um ponto decimal.
4. Deve possuir pelo menos um algarismo depois do ponto.

---

# 23. Exemplos de Reais Válidos

```text
+3.0
3.0
-3.0
-121.15
3.1415
```

---

# 24. Exemplos de Reais Inválidos

## Espaço entre sinal e número

```text
+ 3.0
```

Não é permitido.

---

## Sem algarismo depois do ponto

```text
-1.
```

Não é permitido.

É necessário possuir um algarismo depois do ponto.

---

## Uso de vírgula

```text
-2,0
```

Não é permitido.

A representação utiliza:

```text
.
```

e não:

```text
,
```

---

## Sem algarismo antes do ponto

```text
.325
```

Não é permitido.

É necessário possuir pelo menos um algarismo antes do ponto.

---

## Dízimas periódicas

```text
0.7...
```

Não podem ser representadas dessa maneira.

---

# 25. Diferença entre Inteiro e Real

## Inteiro

Não possui ponto decimal.

Exemplos:

```text
3
-10
+25
```

## Real

Possui obrigatoriamente um ponto decimal.

Exemplos:

```text
3.0
-10.5
+25.75
```

### Regra importante

```text
Inteiro → não possui ponto

Real → possui ponto obrigatório
```

---

# 26. Dados Literais

Os dados literais são utilizados, por exemplo, para:

- Tratamento de textos.
- Impressão de avisos aos usuários.
- Nomes.
- Endereços.
- Outras informações textuais.

Exemplo:

```text
'Jorge da Silva'
```

---

# 27. Caracteres

Dados literais são compostos por **caracteres**.

Um caractere pode ser:

- Letra maiúscula.
- Letra minúscula.
- Algarismo.
- Sinal de pontuação.
- Outros símbolos.

Exemplos:

```text
'A'
'a'
'1'
'+'
':'
```

---

# 28. Representação de Caracteres

Os computadores representam caracteres utilizando **códigos binários**.

Um dos códigos mais disseminados apresentados na aula é:

> **ASCII — American Standard Code for Information Interchange**

Segundo o material, o ASCII utiliza **8 bits** para representar os caracteres.

Assim:

```text
2⁸ = 256
```

Portanto, podem ser representados até:

```text
256 caracteres
```

---

# 29. Exemplos de Códigos ASCII

Alguns exemplos apresentados na aula:

```text
'a' = 97
'z' = 122

'A' = 65
'Z' = 60

'0' = 48
'9' = 57

'$' = 36
'+' = 43
```

---

# 30. Representação de um Caractere

Um caractere isolado é representado entre aspas simples:

```text
'a'
```

Exemplos:

```text
'a'
```

Representa o caractere `a` minúsculo.

```text
'1'
```

Representa o caractere `1`.

```text
'A'
```

Representa o caractere `A` maiúsculo.

---

# 31. Caractere x Número

É importante diferenciar um número de um caractere que representa um algarismo.

```text
1
```

é um valor numérico.

Já:

```text
'1'
```

é um caractere.

Ou seja:

```text
1    → número

'1'  → caractere
```

---

# 32. Cadeias de Caracteres

Uma cadeia de caracteres é um conjunto de caracteres.

É utilizada para representar informações como:

- Nomes.
- Textos.
- Sequências de números.
- Conjuntos de símbolos.

Exemplos:

```text
'12345'
```

```text
'Jorge da Silva'
```

```text
'!@#$%&*'
```

---

# 33. Caractere x Cadeia de Caracteres

## Caractere

Representa um único símbolo.

```text
'A'
```

## Cadeia de caracteres

Representa vários caracteres.

```text
'ABC'
```

Outro exemplo:

```text
'12345'
```

Apesar de possuir apenas algarismos, `'12345'` é uma **cadeia de caracteres**, e não um número.

---

# 34. Dados Lógicos

Os dados lógicos são utilizados principalmente no processo de **tomada de decisões** realizado pelo computador.

Este tipo de dado também é chamado de:

> **Dado booleano**

O nome está relacionado a **George Boole**, matemático inglês que deu nome à álgebra booleana.

A álgebra booleana é aplicada no projeto de computadores digitais.

---

# 35. Valores dos Dados Lógicos

Um dado lógico pode assumir somente dois valores:

```text
verdadeiro
falso
```

Os computadores utilizam esses valores para tomar decisões durante a execução de algoritmos.

---

# 36. Exemplo de Decisão Lógica

Considere:

```text
Se saldo > valor do cheque
    aceitar cheque
senão
    devolver cheque
```

A condição:

```text
saldo > valor do cheque
```

produzirá um valor lógico:

```text
verdadeiro
```

ou:

```text
falso
```

Dependendo do resultado, o algoritmo seguirá um caminho diferente.

---

# 37. Representação dos Dados Lógicos

Segundo a aula:

```text
Verdadeiro = verdadeiro

Falso = falso
```

Portanto, os valores lógicos utilizados são:

```text
verdadeiro
falso
```

---

# 38. Resumo dos Tipos de Dados

| Tipo | Utilização | Exemplos |
|---|---|---|
| Numérico | Representar números | `10`, `-5`, `3.14` |
| Literal | Representar textos e caracteres | `'A'`, `'Miguel'` |
| Lógico | Tomada de decisões | `verdadeiro`, `falso` |

---

# 39. Resumo dos Dados Numéricos

```text
Naturais
N = {0, 1, 2, 3, ...}

Inteiros
Z = {..., -2, -1, 0, 1, 2, ...}

Racionais
Q = números que podem ser escritos como p/q

Irracionais
Q' = números que não podem ser escritos como p/q

Reais
R = Racionais ∪ Irracionais

Complexos
C = a + ib
```

---

# 40. Resumo das Representações

## Inteiro

```text
['+' | '-'] algarismo {algarismo}
```

Exemplos:

```text
+3
3
-3
-121
```

---

## Real

```text
['+' | '-'] algarismo {algarismo}.algarismo {algarismo}
```

Exemplos:

```text
+3.0
3.0
-3.0
-121.15
3.1415
```

---

## Caractere

Representado entre aspas simples:

```text
'A'
'1'
'+'
```

---

## Cadeia de caracteres

Conjunto de caracteres:

```text
'12345'
'Jorge da Silva'
'!@#$%&*'
```

---

## Lógico

Pode assumir:

```text
verdadeiro
falso
```

---

# 41. Pontos Importantes para a Prova

## Tipos de dados

```text
Numérico
Literal
Lógico
```

## Inteiros

```text
Não possuem ponto decimal.
```

## Reais

```text
Possuem obrigatoriamente ponto decimal.
```

## Caracteres

```text
São representados entre aspas simples.
```

## Cadeias

```text
São conjuntos de caracteres.
```

## Booleanos

```text
verdadeiro
falso
```

## Computadores

```text
Trabalham internamente em base 2.
```

## Bits

```text
n bits → 2ⁿ possibilidades
```

## ASCII

```text
8 bits → até 256 caracteres
```

---

# 42. Checklist de Revisão

- [ ] Sei quais são os três principais tipos de dados.
- [ ] Sei diferenciar números naturais, inteiros, racionais, irracionais, reais e complexos.
- [ ] Sei o que significam N, Z, Q, Q', R e C.
- [ ] Sei que computadores trabalham internamente com base 2.
- [ ] Sei calcular quantas possibilidades existem com `n` bits.
- [ ] Sei o que é a largura da palavra de memória.
- [ ] Sei que um bit pode representar dois valores.
- [ ] Sei que normalmente um bit é reservado para o sinal dos números inteiros.
- [ ] Sei interpretar a representação de números inteiros.
- [ ] Sei interpretar a representação de números reais.
- [ ] Sei identificar representações inválidas de inteiros.
- [ ] Sei identificar representações inválidas de reais.
- [ ] Sei diferenciar caractere de número.
- [ ] Sei diferenciar caractere de cadeia de caracteres.
- [ ] Sei o que é ASCII.
- [ ] Sei que ASCII utiliza 8 bits, conforme apresentado na aula.
- [ ] Sei que dados lógicos possuem apenas dois valores.
- [ ] Sei utilizar `verdadeiro` e `falso` em uma decisão.

---

# 43. Macetes para Memorizar

```text
N → Naturais
Z → Inteiros
Q → Racionais
Q' → Irracionais
R → Reais
C → Complexos
```

```text
Inteiro
↓
Sem ponto

Real
↓
Com ponto obrigatório
```

```text
'1'
↓
Caractere

1
↓
Número
```

```text
'12345'
↓
Cadeia de caracteres
```

```text
Lógico
↓
verdadeiro / falso
```

```text
n bits
↓
2ⁿ possibilidades
```

```text
ASCII
↓
8 bits
↓
até 256 caracteres
```

---

# 44. Revisão Final

A Aula 3 apresenta como os algoritmos trabalham com diferentes tipos de dados.

Os três principais tipos são:

```text
Dados
├── Numéricos
│   ├── Naturais
│   ├── Inteiros
│   ├── Racionais
│   ├── Irracionais
│   ├── Reais
│   └── Complexos
│
├── Literais
│   ├── Caracteres
│   └── Cadeias de caracteres
│
└── Lógicos
    ├── verdadeiro
    └── falso
```

O ponto central da aula é entender **como cada tipo de dado é representado e quais regras devem ser obedecidas para que o computador consiga interpretá-lo corretamente**.