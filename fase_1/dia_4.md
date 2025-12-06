# Dia 4 — Operações matemáticas em Python

## Objetivo
Aprender operadores aritméticos básicos, ordem de operações, conversões de tipo e funções matemáticas comuns em Python.

## Operadores básicos
- Adição: +
- Subtração: -
- Multiplicação: *
- Divisão (float): /
- Divisão inteira (floor): //
- Resto (módulo): %
- Exponenciação: **

Exemplo:
```python
a = 7
b = 3

print(a + b)   # 10
print(a - b)   # 4
print(a * b)   # 21
print(a / b)   # 2.3333333333333335
print(a // b)  # 2
print(a % b)   # 1
print(a ** b)  # 343
```

## Atribuições compostas
```python
x = 5
x += 3   # x = x + 3 -> 8
x *= 2   # x = x * 2 -> 16
```

## Ordem de operações
1. Parênteses: ()
2. Exponenciação: **
3. Multiplicação, Divisão, Divisão inteira, Módulo: *, /, //, %
4. Adição e Subtração: +, -

Use parênteses para tornar a intenção explícita.

## Tipos numéricos e conversões
- Operações com inteiros resultam em int (exceto / que retorna float).
- Converta com int() ou float() quando necessário.

Exemplo:
```python
n = 5 / 2      # 2.5 (float)
m = 5 // 2     # 2   (int)
int(2.9)       # 2
float(3)       # 3.0
```

## Funções úteis (módulo math)
```python
import math

math.sqrt(16)    # 4.0
math.ceil(2.3)   # 3
math.floor(2.7)  # 2
math.pow(2, 3)   # 8.0
math.pi          # 3.141592653589793
```

Outras funções: abs(x), round(x, n), pow(x, y).

## Boas práticas
- Evitar comparar floats com igualdade direta; use tolerância (abs(a-b) < eps).
- Especificar parênteses em expressões complexas para legibilidade.
- Tratar divisão por zero quando entrada for externa.
- Prefira operações inteiras (//) quando precisar de um resultado inteiro.

## Exercícios práticos
1. Calcular a média de três números (entrada do usuário).
2. Dado um número, imprimir se é par ou ímpar usando %.
3. Converter uma distância em metros para quilômetros com duas casas decimais.
4. Calcular a hipotenusa dado catetos a e b (use math.sqrt).
5. Criar função que recebe preço e porcentagem de desconto e retorna preço com desconto (usar round).

Exemplo solução exercício 2:
```python
def par_ou_impar(n):
    return "par" if n % 2 == 0 else "ímpar"
```

## Próximos passos
- Estudar precisão de ponto flutuante e decimal.Decimal quando precisar de alta precisão.
- Praticar problemas que misturam operadores e conversões.
- Explorar bibliotecas adicionais como NumPy para operações matemáticas avançadas.