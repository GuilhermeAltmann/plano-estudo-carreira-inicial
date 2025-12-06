# Dia 2 — Condicionais (if)

## Objetivo
Aprender a usar condicionais (if) para controlar o fluxo do programa com base em condições booleanas.

## Conceitos principais
- Condicional: executa blocos de código dependendo se uma expressão é verdadeira (true) ou falsa (false).
- Estruturas comuns:
  - if
  - if / else
  - if / elif / else (ou else if)
  - aninhamento (nested if)
  - operador ternário (em algumas linguagens)

## Operadores de comparação
- Igualdade: == ou === (dependendo da linguagem)
- Diferença: != ou !==
- Maior / menor: >, <, >=, <=

## Operadores lógicos
- E: && (and)
- Ou: || (or)
- Negação: ! (not)

## Exemplos

Python:
```python
idade = 18
if idade >= 18:
    print("Maior de idade")
else:
    print("Menor de idade")
```

JavaScript:
```javascript
const idade = 18;
if (idade >= 18) {
    console.log("Maior de idade");
} else {
    console.log("Menor de idade");
}
```

Uso de elif / else if (Python / JavaScript):
```python
nota = 75
if nota >= 90:
    conceito = "A"
elif nota >= 70:
    conceito = "B"
else:
    conceito = "C"
```

```javascript
let nota = 75;
let conceito;
if (nota >= 90) {
  conceito = "A";
} else if (nota >= 70) {
  conceito = "B";
} else {
  conceito = "C";
}
```

Operador ternário (exemplo JavaScript/Python):
```javascript
const resultado = idade >= 18 ? "Adulto" : "Menor";
```

```python
resultado = "Adulto" if idade >= 18 else "Menor"
```

Exemplo com vários operadores lógicos:
```python
x = 10
if x > 0 and x % 2 == 0:
    print("Positivo e par")
```

## Boas práticas
- Preferir condições claras e simples.
- Evitar ifs muito aninhados: extrair funções ou usar guard clauses.
- Usar comparações estritas quando necessário (=== / !== em JS).
- Tratar casos limites e entrada inválida.

## Exercícios práticos
1. Escrever uma função que receba um número e retorne "positivo", "negativo" ou "zero".
2. Receber a idade de uma pessoa e verificar se ela pode votar (>= 16). Retornar mensagem apropriada.
3. Dado um ano, verificar se é bissexto (regra: divisível por 4; não por 100, exceto se também divisível por 400).
4. Receber três notas e calcular média; classificar como "A", "B", "C" usando if/elif/else.

Ex 3 (bissexto):
```python
def eh_bissexto(ano):
    if (ano % 400 == 0) or (ano % 4 == 0 and ano % 100 != 0):
        return True
    return False
```

## Erros comuns
- Confundir = (atribuição) com == (comparação).
- Usar indentação incorreta (ex.: Python).
- Esquecer de cobrir o caso else quando necessário.
- Fazer condições redundantes ou contraditórias.

## Dicas para estudo
- Praticar com pequenos problemas (exercícios de lógica).
- Ler e entender erros e mensagens do interpretador.
- Refatorar ifs longos em funções menores.

## Próximos passos
- Aprender expressões booleanas complexas e curto-circuito.
- Estudar padrões de design para evitar condicionais excessivas (polimorfismo, strategy).
- Praticar testes unitários para funções com várias ramificações.