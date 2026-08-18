# Resumo Prático: Sistemas Numéricos e Conversão entre Bases

---

## 1. MÉTODOS PRINCIPAIS (CONVERSÕES COM BASE 10)

###  Método da Notação Posicional (Polinomial)
> **Uso:** Converter **Qualquer Base → Base 10 (Decimal)**[cite: 1]

**Como fazer:**
1. Mapeie as posições dos dígitos da **direita para a esquerda**, começando em $0$[cite: 1].
2. Multiplique cada dígito pela **base de origem** elevada à sua posição[cite: 1].
3. Somar todos os resultados[cite: 1].

**Fórmula / Exemplo ($11011_2 \to$ Base 10):**
* Posições: $1^{(4)} 1^{(3)} 0^{(2)} 1^{(1)} 1^{(0)}$
* Conta: $(1 \times 2^4) + (1 \times 2^3) + (0 \times 2^2) + (1 \times 2^1) + (1 \times 2^0)$
* Valores: $16 + 8 + 0 + 2 + 1 = \mathbf{27_{10}}$

---

###  Método das Divisões Sucessivas
> **Uso:** Converter **Base 10 (Decimal) → Qualquer Base**[cite: 1]

**Como fazer:**
1. Divida o número decimal pela **base de destino** ($2, 8, 16$, etc.)[cite: 1].
2. Anote o **resto** da divisão[cite: 1].
3. Continue dividindo o quociente pela base até obter quociente $0$[cite: 1].
4. Monte o resultado lendo os restos **de baixo para cima** (do último para o primeiro)[cite: 1].

**Exemplo ($19_{10} \to$ Base 2):**
* $19 \div 2 = 9$ (resto **1**)
* $9 \div 2 = 4$ (resto **1**)
* $4 \div 2 = 2$ (resto **0**)
* $2 \div 2 = 1$ (resto **0**)
* $1 \div 2 = 0$ (resto **1**)
* **Resultado (de baixo para cima):** $\mathbf{10011_2}$[cite: 1]

---

## 2. ATALHO RÁPIDO (ENTRE BASES 2, 8 E 16)
*Sem passar pela Base 10.*[cite: 1]

| Conversão | Regra de Agrupamento |
| :--- | :--- |
| **Binário → Octal (Base $2 \to 8$)** | Agrupar bits de **3 em 3** (da direita para esquerda)[cite: 1] |
| **Binário → Hexadecimal (Base $2 \to 16$)** | Agrupar bits de **4 em 4** (da direita para esquerda)[cite: 1] |
| **Octal → Binário** | Converter cada dígito para **3 bits**[cite: 1] |
| **Hexadecimal → Binário** | Converter cada dígito para **4 bits**[cite: 1] |

> **Tabela de Equivalência Hexadecimal:**  
> $10 = \text{A} \quad | \quad 11 = \text{B} \quad | \quad 12 = \text{C} \quad | \quad 13 = \text{D} \quad | \quad 14 = \text{E} \quad | \quad 15 = \text{F}$

---

## 3. CONVERSÃO ENTRE BASES GENÉRICAS (Ex: Base 7 → Base 2)
Faça a conversão em **2 passos**:[cite: 1]
1. **Passo 1:** Base Origem $\to$ Base 10 (usando *Notação Posicional*)[cite: 1].
2. **Passo 2:** Base 10 $\to$ Base Destino (usando *Divisões Sucessivas*)[cite: 1].

---

## 4. PARTE FRACIONÁRIA (NÚMEROS COM VÍRGULA)
* **Base 10 → Outra Base:** Multiplica-se a parte fracionária pela base de destino sucessivamente e pega-se as partes inteiras geradas[cite: 1].
* **Outra Base → Base 10:** Aplica-se a notação posicional usando expoentes negativos ($2^{-1} = 0,5$, $2^{-2} = 0,25$, etc.)[cite: 1].

---
*Status dos seus estudos:  Notação Posicional |  Divisões Sucessivas |  Próximo: Atalhos entre Bases 2, 8 e 16 / Divisões por 8 e 16.*