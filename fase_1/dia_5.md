# Dia 5 — Estruturas de Dados em Python

## Objetivo
Apresentar os tipos de estruturas de dados básicos em Python (listas, tuplas, dicionários e conjuntos), suas características, operações comuns e quando usar cada uma.

## Visão geral
- Listas: coleção ordenada e mutável.
- Tuplas: coleção ordenada e imutável.
- Dicionários: coleção não ordenada (desde Python 3.7 mantém ordem de inserção) de pares chave→valor, mutável.
- Conjuntos (sets): coleção não ordenada de elementos únicos, mutável.

## Listas
- Criação: [] ou list()
- Mutáveis: adicionar, remover, modificar elementos.
- Métodos comuns: append, extend, insert, pop, remove, sort, reverse, index, count.

Exemplo:
```python
frutas = ["maçã", "banana", "cereja"]
frutas.append("laranja")
frutas[1] = "pera"   # modifica
print(frutas)        # ['maçã', 'pera', 'cereja', 'laranja']
```

## Tuplas
- Criação: () ou tuple()
- Imutáveis: boas para dados que não devem mudar e podem ser usadas como chaves em dicionários.
- Desempacotamento (unpacking) útil.

Exemplo:
```python
ponto = (10, 20)
x, y = ponto
# ponto[0] = 5  -> erro
```

## Dicionários
- Criação: {} ou dict()
- Acesso por chave: eficiente (hash).
- Métodos: keys, values, items, get, pop, update, clear.

Exemplo:
```python
aluno = {"nome": "Ana", "idade": 20}
print(aluno["nome"])         # Ana
print(aluno.get("nota", 0))  # 0 se não existir
aluno["idade"] = 21
```

## Conjuntos (set)
- Criação: set() ou {1, 2, 3}
- Elementos únicos; operações matemáticas: união, interseção, diferença, diferença simétrica.
- Não indexado (sem ordem).

Exemplo:
```python
a = {1, 2, 3}
b = {3, 4}
print(a | b)   # união {1,2,3,4}
print(a & b)   # interseção {3}
```

## Iteração e compreensão (comprehensions)
- List comprehensions:
```python
pares = [x for x in range(10) if x % 2 == 0]
```
- Também existem dict e set comprehensions.

## Conversões entre tipos
- list(tuple), tuple(list), set(list), dict(...) (quando aplicável).
- Cuidado com perda de ordem ao converter para set e voltar.

## Complexidade (básico)
- Acesso por índice em lista: O(1)
- Busca por valor em lista: O(n)
- Acesso por chave em dicionário: aproximadamente O(1)
- Operações em set/dict baseadas em hash: aproximam O(1)

## Boas práticas
- Use listas para sequências ordenadas e mutáveis.
- Use tuplas para registros imutáveis ou como chaves.
- Use dicionários para mapeamentos chave→valor.
- Use sets para coleções sem repetição e operações de conjunto.
- Prefira métodos embutidos e comprehensions para código mais claro e eficiente.
- Não exponha estruturas internas; copie (list(...)) se precisar proteger dados.

## Exercícios práticos
1. Dada uma lista de números, retornar outra lista apenas com números únicos (ordem não importa).
2. Receber uma lista de nomes e retornar um dicionário com a contagem de ocorrências por nome.
3. Receber duas listas e retornar a interseção usando sets.
4. Receber uma lista de tuplas (nome, idade) e ordenar por idade.
5. Criar um catálogo (dicionário) de produtos onde a chave é o código e o valor é outro dicionário com nome e preço; implementar função para atualizar preço.

## Resumo
Listas, tuplas, dicionários e sets cobrem a maior parte das necessidades de armazenamento de dados em Python. Saber escolher a estrutura correta melhora legibilidade e desempenho do código.