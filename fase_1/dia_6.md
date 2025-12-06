# Dia 6 — Interação com o usuário (funções básicas)

## Objetivo
Ensinar como ler entrada do usuário, validar e converter dados, e organizar essa lógica em funções reutilizáveis.

## Funções principais
- print(...) — exibe texto no console.
- input(prompt) — lê uma linha de entrada como string.
- getpass.getpass(...) — lê senha sem eco (opcional, import getpass).

## Conversão de tipos
- int(s), float(s), str(x) — converter strings para outros tipos.
- Tratar ValueError ao converter.

Exemplo simples:
```python
nome = input("Digite seu nome: ")
idade_str = input("Digite sua idade: ")
try:
    idade = int(idade_str)
except ValueError:
    print("Idade inválida")
else:
    print(f"Olá, {nome}. Você tem {idade} anos.")
```

## Validação e re-prompt (padrão robusto)
- Usar loop para pedir até receber entrada válida.
- Isolar em funções para reutilização.

Exemplo: função para pedir um inteiro com validação
```python
def pedir_inteiro(prompt="Digite um número inteiro: "):
    while True:
        s = input(prompt).strip()
        try:
            return int(s)
        except ValueError:
            print("Entrada inválida. Tente novamente.")
```

Exemplo: pedir float com faixa
```python
def pedir_float_intervalo(prompt, minimo=None, maximo=None):
    while True:
        s = input(prompt).strip()
        try:
            v = float(s)
        except ValueError:
            print("Número inválido.")
            continue
        if minimo is not None and v < minimo:
            print(f"Valor deve ser >= {minimo}.")
            continue
        if maximo is not None and v > maximo:
            print(f"Valor deve ser <= {maximo}.")
            continue
        return v
```

## Entrada composta
- split() para quebrar em partes.
- map(...) e list(...) para converter múltiplos valores.

Exemplo: ler três notas em uma linha
```python
entrada = input("Digite 3 notas separadas por espaço: ")
try:
    n1, n2, n3 = map(float, entrada.split())
    media = (n1 + n2 + n3) / 3
    print(f"Média: {media:.2f}")
except ValueError:
    print("Forneça exatamente 3 números válidos.")
```

## Tratamento de strings
- strip(), lower(), upper(), split(), join() — limpar e normalizar entrada.
- Usar .isdigit() ou regex para checagens simples.

## Boas práticas
- Validar sempre entradas externas (usuário, arquivos, rede).
- Não supor formato; fornecer mensagens claras de erro.
- Separar lógica de I/O da lógica de negócio (funções puras recebem parâmetros já validados).
- Usar funções auxiliares para evitar duplicação (ex.: pedir_inteiro).
- Para senhas ou dados sensíveis, usar getpass e não imprimir no log.

## Exemplos práticos
Menu simples:
```python
def menu():
    while True:
        print("1) Soma  2) Média  0) Sair")
        escolha = input("Escolha: ").strip()
        if escolha == "0":
            break
        if escolha == "1":
            a = pedir_inteiro("a: ")
            b = pedir_inteiro("b: ")
            print(f"Soma = {a + b}")
        elif escolha == "2":
            n = pedir_float_intervalo("Nota (0-10): ", 0, 10)
            print(f"Nota registrada: {n}")
        else:
            print("Opção inválida.")
```

Função utilitária pronta (colocar no seu projeto):
```python
def pedir_sim_nao(prompt="(s/n): "):
    while True:
        r = input(prompt).strip().lower()
        if r in ("s", "sim"):
            return True
        if r in ("n", "nao", "não"):
            return False
        print("Responda 's' ou 'n'.")
```

## Exercícios
1. Implementar pedir_inteiro(prompt) com valor mínimo opcional.
2. Ler uma lista de inteiros em uma linha e retornar a soma.
3. Criar um cadastro simples que pede nome, idade e pergunta se deseja continuar; armazenar em lista de dicionários.
4. Pedir uma senha usando getpass e validar comprimento mínimo.

## Conclusão
Interação com o usuário envolve ler strings, converter e validar. Organize em funções, trate erros e mantenha a lógica de negócios separada da I/O para facilitar testes e manutenção.