# Aula 04 — Sistemas Numéricos

## 1. Sistemas de numeração

Um sistema de numeração usa uma **base** para representar números.

- **Base 2 (binário):** 0 e 1
- **Base 8 (octal):** 0 a 7
- **Base 10 (decimal):** 0 a 9
- **Base 16 (hexadecimal):** 0 a 9 e A a F

O maior dígito permitido é sempre **base − 1**.

## 2. Notação posicional

O valor de cada dígito depende da sua posição.

Em uma base `b`:

```text
ABC_b = A × b² + B × b¹ + C × b⁰
```

As potências começam em `0` pela direita.

### Exemplo

```text
426₇
```

Expansão:

```text
4 × 7² + 2 × 7¹ + 6 × 7⁰
= 4 × 49 + 2 × 7 + 6
= 216
```

Portanto:

```text
426₇ = 216₁₀
```

## 3. Base hexadecimal

Na base 16, usamos:

```text
0 1 2 3 4 5 6 7 8 9 A B C D E F
```

As letras representam:

```text
A = 10    B = 11    C = 12
D = 13    E = 14    F = 15
```

Exemplo:

```text
ABC₁₆
= 10 × 16² + 11 × 16¹ + 12 × 16⁰
= 2748₁₀
```

## 4. Números com parte fracionária

Depois da vírgula, as posições passam a usar **potências negativas** da base.

Exemplo em decimal:

```text
426,45₁₀

= 4 × 10² + 2 × 10¹ + 6 × 10⁰
  + 4 × 10⁻¹ + 5 × 10⁻²
```

Assim, a parte inteira usa potências `0, 1, 2...` e a parte fracionária usa `-1, -2, -3...`.

## 5. Regra principal para estudar

Para converter um número de uma base qualquer para decimal:

1. Identifique a base.
2. Comece a contar as posições pela direita, começando em `0`.
3. Multiplique cada dígito pela base elevada à sua posição.
4. Some os resultados.

### Resumo mental

```text
Direita → posição 0
Depois  → posição 1
Depois  → posição 2
...
Após a vírgula → posições negativas
```

> **Ideia central da aula:** o valor de um número depende dos dígitos e da posição que cada dígito ocupa dentro da base.
