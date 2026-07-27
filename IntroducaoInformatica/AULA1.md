# Aula 1 — Introdução ao Computador

## Computador

Computador é uma máquina capaz de:

- Receber dados
- Armazenar dados
- Processar informações
- Recuperar dados
- Exibir resultados

### Fluxo de funcionamento

```text
Usuário
   │
   ▼
┌──────────┐
│ ENTRADA  │
└────┬─────┘
     │
     ▼
┌──────────────┐
│     CPU      │
│Processamento │
└───┬──────▲───┘
    │      │
    │      │
    ▼      │
┌──────────────┐
│   MEMÓRIA    │
│Dados/Program.│
└──────────────┘
    │
    ▼
┌──────────┐
│  SAÍDA   │
└──────────┘
```

---

# Hardware

É a parte **física** do computador.

**Exemplos**

- Gabinete
- Processador (CPU)
- Memória RAM
- SSD / HD
- Monitor
- Teclado
- Mouse

## Componentes

### Unidade de Entrada

Responsável por enviar dados ao computador.

**Exemplos**

- Teclado
- Mouse
- Scanner
- Microfone

### Unidade de Saída

Responsável por apresentar os resultados do processamento.

**Exemplos**

- Monitor
- Impressora
- Alto-falantes

### Dispositivos de Entrada e Saída

Realizam as duas funções.

**Exemplos**

- SSD
- HD
- Pendrive
- Tela touchscreen

---

## Memória Principal (RAM)

É a memória utilizada pela CPU durante a execução dos programas.

Características:

- Armazenamento temporário
- Alta velocidade
- Acesso direto pela CPU
- Perde os dados quando o computador é desligado (volátil)

**Exemplo**

Ao abrir o Google Chrome, ele é carregado do SSD para a RAM para ser executado.

---

## Memória Secundária

Armazena programas e arquivos permanentemente.

Características:

- Armazenamento permanente
- Maior capacidade
- Mais lenta que a RAM
- Mantém os dados sem energia (não volátil)

**Exemplos**

- SSD
- HD
- Pendrive
- Cartão de memória

---

# Software

É a parte **lógica** do computador.

É o conjunto de programas, instruções e dados responsáveis pelo funcionamento do hardware.

**Exemplos**

- Windows
- Linux
- Android
- Google Chrome
- Microsoft Word

---

# Algoritmo

É uma sequência lógica de passos para resolver um problema.

> Pense em uma receita de bolo.

Características:

- Descreve o passo a passo
- Não depende de linguagem de programação
- Deve prever todas as situações possíveis

### Exemplo

Calcular o salário médio:

1. Somar todos os salários.
2. Contar os funcionários.
3. Dividir o total pelo número de funcionários.

---

# Linguagem de Programação

É uma linguagem formal utilizada para escrever algoritmos que o computador poderá executar.

Características:

- Possui regras de sintaxe
- Não permite ambiguidades

**Exemplos**

- C
- Java
- Python
- JavaScript
- Pascal
- COBOL
- FORTRAN

---

# Programa

É um algoritmo escrito em uma linguagem de programação.

Exemplo:

```c
int a = 10;
int b = 20;

int c = a + b;

printf("%d", c); // 30
```

Após ser compilado ou interpretado, o programa poderá ser executado pela CPU.

---

# Compilador

Programa responsável por transformar o código-fonte em um programa executável.

Funções:

- Traduz o código
- Verifica erros de sintaxe
- Adiciona bibliotecas necessárias

**Importante**

O compilador **não identifica erros de lógica**.

Exemplo:

```c
int idade = -10;
```

O código possui sintaxe correta, mas a lógica está errada.

---

# Sistema Operacional

É o software responsável por gerenciar o computador e permitir a comunicação entre o usuário e o hardware.

Quando o computador é ligado, o primeiro programa carregado é o sistema operacional.

Funções:

- Gerenciar memória
- Gerenciar arquivos
- Gerenciar dispositivos
- Executar programas
- Controlar a CPU

**Exemplos**

- Windows
- Linux
- macOS
- Android
- iOS

---

# Resumo 

| Conceito | Definição |
|----------|-----------|
| Hardware | Parte física do computador. |
| Software | Parte lógica composta por programas. |
| Entrada | Dispositivos que enviam dados ao computador. |
| Saída | Dispositivos que exibem os resultados. |
| RAM | Memória rápida e temporária utilizada pela CPU. |
| SSD/HD | Memória permanente para armazenamento. |
| Algoritmo | Sequência lógica de passos para resolver um problema. |
| Linguagem de Programação | Forma de escrever algoritmos para o computador. |
| Programa | Algoritmo implementado em uma linguagem de programação. |
| Compilador | Traduz o código-fonte para executável e verifica erros de sintaxe. |
| Sistema Operacional | Gerencia o hardware e permite a execução dos programas. |