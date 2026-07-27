# AULA 2 - Bit, bytes, unidades e seus multiplicadores

## Bit

O **Bit (Binary Digit)** é a menor unidade de informação de um computador.

Um bit pode assumir apenas dois valores:

* 0
* 1

Também pode representar:

* Ligado / Desligado
* Verdadeiro / Falso
* Sim / Não

---

## Conjunto de Bits

Quanto maior a quantidade de bits, maior a quantidade de informações que pode ser representada.

| Bits | Combinações |
| ---: | ----------: |
|    1 |           2 |
|    2 |           4 |
|    3 |           8 |
|    4 |          16 |
|    8 |         256 |

### Fórmula

```text
Quantidade de combinações = 2ⁿ
```

Onde **n** é o número de bits.

### Exemplo

```text
2 bits

00
01
10
11
```

Resultado: **4 combinações**.

---

# Byte

Um **Byte** é formado por **8 bits**.

```text
1 Byte = 8 bits
```

Como um byte possui 8 bits:

```text
2⁸ = 256 combinações
```

Um byte pode representar valores de:

* **0 até 255** (sem sinal)
* **-128 até 127** (com sinal)

---

# Unidades de Armazenamento

| Unidade | Equivale   |
| ------- | ---------- |
| 1 Byte  | 8 bits     |
| 1 KB    | 1024 Bytes |
| 1 MB    | 1024 KB    |
| 1 GB    | 1024 MB    |
| 1 TB    | 1024 GB    |
| 1 PB    | 1024 TB    |

### Exemplos

| Arquivo | Tamanho aproximado |
| ------- | ------------------ |
| Foto    | 3 MB               |
| Música  | 5 MB               |
| Filme   | 2 GB               |
| Jogo    | 80 GB              |

---

# Representação de Números

Quanto mais bytes um número utiliza, maior é o intervalo de valores que ele consegue armazenar.

| Tamanho | Intervalo         |
| ------- | ----------------- |
| 1 Byte  | 0 a 255           |
| 2 Bytes | 0 a 65.535        |
| 4 Bytes | 0 a 4.294.967.295 |

---

# ASCII

Como o computador entende apenas números, existe uma tabela chamada **ASCII** para representar caracteres.

Exemplos:

```text
A → 65
B → 66
a → 97
0 → 48
```

---

# Unicode

O **Unicode** foi criado para representar caracteres de praticamente todos os idiomas.

Exemplos:

* ç
* á
* €
* 😊
* 漢

---

# Frequência (Hz)

A velocidade do processador é medida em **Hertz (Hz)**.

```text
1 Hz = 1 ciclo por segundo
```

Multiplicadores:

```text
1000 Hz = 1 KHz

1000 KHz = 1 MHz

1000 MHz = 1 GHz
```

Quanto maior a frequência, mais operações a CPU consegue executar por segundo.

---

# Unidades de Tempo

Utilizadas para medir o tempo de acesso da memória e dos dispositivos.

| Unidade       | Símbolo |
| ------------- | ------- |
| Segundo       | s       |
| Milissegundo  | ms      |
| Microssegundo | µs      |
| Nanosegundo   | ns      |
| Picosegundo   | ps      |

---

# Memória Cache

A memória cache é uma memória muito rápida localizada próxima ao processador.

Sua função é armazenar dados acessados com frequência, reduzindo o tempo de acesso da CPU.

Fluxo de acesso:

```text
SSD / HD
     │
     ▼
RAM
     │
     ▼
CACHE
     │
     ▼
CPU
```

Quanto mais próxima da CPU:

* Maior velocidade
* Menor capacidade
* Maior custo

---

# Resumo para Prova

| Conceito   | Definição                                             |
| ---------- | ----------------------------------------------------- |
| Bit        | Menor unidade de informação (0 ou 1).                 |
| Byte       | Conjunto de 8 bits.                                   |
| KB         | 1024 Bytes.                                           |
| MB         | 1024 KB.                                              |
| GB         | 1024 MB.                                              |
| TB         | 1024 GB.                                              |
| ASCII      | Tabela que converte caracteres em números.            |
| Unicode    | Padrão que representa caracteres de todos os idiomas. |
| Hertz (Hz) | Medida da frequência do processador.                  |
| Cache      | Memória rápida que auxilia a CPU.                     |

---
