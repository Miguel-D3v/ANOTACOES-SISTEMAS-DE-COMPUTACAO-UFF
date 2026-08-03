# Aula 3 — Periféricos, Vídeo e Armazenamento

## Periféricos

São dispositivos que permitem a comunicação entre o computador e o mundo externo.

### Periféricos de Entrada (Input)

Capturam informações do ambiente e as convertem em dados digitais para a CPU processar.

**Exemplos:**

* Teclado
* Mouse
* Scanner
* Câmera
* Microfone

---

### Periféricos de Saída (Output)

Recebem os dados processados pela CPU e os apresentam ao usuário.

**Exemplos:**

* Monitor
* Impressora
* Caixa de som
* Projetor

---

# Interface de Vídeo

É responsável pela comunicação entre a placa de vídeo, o monitor e a placa-mãe.

Características importantes:

* Padrão da interface
* Número de cores
* Resolução
* Entrelaçamento
* Taxa de atualização (Refresh Rate)
* Memória de vídeo
* Capacidade de processamento
* Barramento (PCI ou AGP)

---

# Padrões de Vídeo

## CGA

* Muito antigo
* Até **16 cores**
* Resolução até **640 × 200**
* Fora do mercado

---

## EGA

* Sucessor do CGA
* Até **256 cores**
* Resolução até **640 × 480**
* Fora do mercado

---

## VGA

* Padrão utilizado por muitos computadores
* Até **800 × 600**
* Até **256 cores**
* Base das placas de vídeo atuais

---

## SVGA

* Padrão atual
* Grande variedade de resoluções
* Grande quantidade de cores
* **Necessita de driver específico**, pois não existe um padrão único de software.

---

# Resolução

A resolução representa a quantidade de pixels da tela.

Fórmula:

```text
Resolução = Pontos Horizontais × Pontos Verticais
```

Exemplos:

| Resolução   | Total de Pixels |
| ----------- | --------------: |
| 800 × 600   |         480.000 |
| 1024 × 768  |         786.432 |
| 1280 × 1024 |       1.310.720 |

---

# Profundidade de Cor

Representa quantas cores cada pixel pode exibir.

| Bits |     Quantidade de cores |
| ---: | ----------------------: |
|    1 |                       2 |
|    2 |                       4 |
|    4 |                      16 |
|    8 |                     256 |
|   16 |            65.536 (64K) |
|   24 | 16 milhões (True Color) |
|   32 |     4 bilhões (teórico) |

---

# RGB

Cada pixel é formado pela combinação de três cores primárias:

* Vermelho (Red)
* Verde (Green)
* Azul (Blue)

Modelo RGB.

---

# Entrelaçamento

No modo entrelaçado:

* Primeiro são desenhadas as linhas ímpares.
* Depois as linhas pares.

Consequências:

* Tela cintilante.
* Maior fadiga visual.

---

# Taxa de Atualização (Refresh Rate)

É a quantidade de vezes que a imagem é atualizada por segundo.

Pode ser configurada no sistema operacional.

---

# Barramentos de Vídeo

Principais barramentos apresentados:

* ISA
* VLB
* PCI
* AGP

O **AGP** foi desenvolvido especificamente para placas de vídeo, oferecendo maior desempenho que o PCI na época.

---

# Interfaces de Disco

## MFM

* Muito antiga.
* Fora do mercado.

## RLL

* Muito antiga.
* Fora do mercado.

## IDE

* Interface tradicional.

## EIDE

* Evolução da IDE.

## SCSI

* Alto desempenho.
* Alto custo.
* Utilizada em servidores e sistemas profissionais.

---

# Organização Física do Disco

## Trilha

Anel concêntrico onde os dados são gravados.

## Setor

Divisão de uma trilha.

## Cilindro

Conjunto de trilhas localizadas na mesma posição em diferentes pratos do disco.

---

# Teclado

Padrões apresentados:

* XT (86 teclas)
* AT (101 e 102 teclas)

---

# Resumo para Prova

### Decorar

* Entrada → envia dados para a CPU.
* Saída → apresenta os resultados ao usuário.
* RGB = Vermelho + Verde + Azul.
* 8 bits = 256 cores.
* 16 bits = 65.536 cores.
* 24 bits = 16 milhões de cores (True Color).
* Resolução = largura × altura.
* Entrelaçamento = linhas alternadas.
* SVGA necessita de driver.
* SCSI = alto desempenho e alto custo.
* IDE = interface tradicional de discos.
* AGP = barramento dedicado para vídeo.
* PCI = barramento de uso geral.
* Trilha = anel onde os dados são gravados.
* Setor = divisão da trilha.
