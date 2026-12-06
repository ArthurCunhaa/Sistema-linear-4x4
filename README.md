# Sistema Linear 4x4

![Capa do projeto](docs/capa.png)

Programa em Python que resolve sistemas lineares 4x4 digitados pelo usuário. Trabalho da disciplina de Álgebra Linear, no semestre 2026.1 (2º semestre de Ciência da Computação – UFMA).

## Recursos

- Leitura das equações no formato algébrico, como `2x + y - z + 3w = 8`
- Eliminação de Gauss com pivoteamento parcial (escalonamento)
- Cálculo da matriz inversa pelo método de Gauss-Jordan
- Cálculo do determinante
- Solução por escalonamento e por A^-1 · b, com verificação do resultado
- Aritmética exata com `fractions.Fraction`, aceitando frações como `1/3`

## Exemplo

Entrada:

```
2x + y - z + 3w = 14
x - y + 2z + w = 0
1/2x + 2y + z - w = 1/2
x + 3y - 2z + 2w = 15
```

Saída (resumida):

```
Determinante de A: -29/2

Sistema escalonado [A | b]:
         2           1          -1           3          14
         0        -3/2         5/2        -1/2          -7
         0           0        25/6        -7/3       -67/6
         0           0           0       29/25       87/25

Matriz inversa A^-1:
     42/29      -28/29       22/29      -38/29
    -12/29        8/29        2/29       15/29
    -17/29       21/29       -2/29       14/29
    -20/29       23/29      -16/29       25/29

Solução (escalonamento):
  x1 = 1
  x2 = 2
  x3 = -1
  x4 = 3

Verificação A * x - b (deve ser tudo zero): ['0', '0', '0', '0']
```

Os resultados ficam em frações exatas, sem erros de arredondamento.

## Requisitos

- Python 3.8 ou superior (não usa bibliotecas externas)

## Como usar

```bash
python main.py
```

Digite cada equação em uma linha, do jeito que escreve no papel. As variáveis são x, y, z e w, nessa ordem.

```
2x + y - z + 3w = 8
0 + y + z + w = 0
1/2x - 3z = 4
```

Termos que faltam são tratados como zero, e coeficientes 1 ou -1 podem ser escritos sem número (`x`, `-y`). Também é aceito o formato só com números: quatro coeficientes e o termo independente, separados por espaço. Para a primeira equação, `2 1 -1 3 8`.

Se o determinante for zero, o programa informa que o sistema não tem solução única.
