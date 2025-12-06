# Loops em Python

## Introdução aos loops
Em programação, loops são usados para executar um bloco de código repetidamente até que uma condição especificada seja satisfeita. O Python fornece dois tipos principais de loops: `for` e `while`.

## For Loops
Um `for` é usado para iterar sobre uma sequência (como lista, tupla, dicionário, conjunto ou string) ou outros objetos iteráveis.

### Sintaxe
```python
for variável in iterável:
    # código a executar
```

### Exemplo
```python
# Exemplo de for loop
frutas = ["maçã", "banana", "cereja"]
for fruta in frutas:
    print(fruta)
```
Saída:
```
maçã
banana
cereja
```

## While Loops
Um `while` executa repetidamente um bloco de código enquanto uma condição especificada for verdadeira.

### Sintaxe
```python
while condição:
    # código a executar
```

### Exemplo
```python
# Exemplo de while loop
contador = 0
while contador < 5:
    print(contador)
    contador += 1
```
Saída:
```
0
1
2
3
4
```

## Conclusão
Loops são um conceito fundamental em programação que permitem executar tarefas repetitivas de forma eficiente. Entender como usar `for` e `while` permite lidar com tarefas repetitivas de maneira eficaz em Python.