# Dia 10 — Manipulação de Erros em Python

## Objetivo
Entender exceções em Python, aprender a capturá‑las, tratar corretamente, criar exceções personalizadas e aplicar boas práticas para tornar código mais robusto e testável.

## Conceitos principais
- Exceção: evento que interrompe o fluxo normal quando ocorre um erro (ex.: ZeroDivisionError, FileNotFoundError).
- Lançar (raise): sinalizar um erro manualmente.
- Propagação: se não tratado, a exceção sobe a pilha e pode encerrar o programa.
- Tratamento: usar try/except/else/finally para controlar comportamento em presença de erros.

## Sintaxe básica
```python
try:
    # bloco que pode causar exceção
    resultado = 10 / x
except ZeroDivisionError:
    # tratamento específico
    print("Divisão por zero!")
except Exception as e:
    # tratamento genérico (usar com cuidado)
    print("Erro:", e)
else:
    # executa se não houve exceção
    print("Sucesso:", resultado)
finally:
    # executa sempre (limpeza)
    print("Fim do bloco try")
```

## Capturar exceções específicas
- Prefira capturar exceções específicas, não Exception genérica.
- Isso evita mascarar bugs inesperados.

## Re‑lançar e encadear exceções
- Re‑lançar mantém rastreio original:
```python
try:
    abrir_recurso()
except ResourceError as e:
    # adicionar contexto e re-lançar
    raise RuntimeError("Não foi possível abrir recurso") from e
```
- Usar `from` preserva traceback original (exception chaining).

## Levantar exceções (raise)
- Validar parâmetros e levantar ValueError, TypeError, etc.
```python
def dividir(a, b):
    if not isinstance(b, (int, float)):
        raise TypeError("b deve ser número")
    if b == 0:
        raise ValueError("b não pode ser zero")
    return a / b
```

## Exceções personalizadas
- Criar classes para domínio do aplicativo facilita tratamento.
```python
class LocadoraError(Exception):
    pass

class VeiculoIndisponivel(LocadoraError):
    pass
```
- Levantar e capturar essas classes para lógica de negócio clara.

## Uso de with e context managers
- Context managers (with) ajudam a garantir limpeza (fechar arquivos, conexões).
```python
with open("dados.json", "r", encoding="utf-8") as f:
    dados = json.load(f)
# arquivo sempre fechado mesmo em erro
```
- Implementar __enter__/__exit__ para recursos customizados.

## Logging e debugging
- Não use print() para erros em produção; use logging.
```python
import logging
logger = logging.getLogger(__name__)
try:
    fazer_algo()
except Exception:
    logger.exception("Falha em fazer_algo")  # inclui traceback
```
- logger.exception deve ser usado dentro de um except.

## Tratamento de I/O e JSON (exemplo prático)
```python
import json

def carregar_json(path):
    try:
        with open(path, "r", encoding="utf-8") as f:
            return json.load(f)
    except FileNotFoundError:
        return {}  # fallback
    except json.JSONDecodeError as e:
        # log, renomear arquivo corrompido, ou recriar
        raise ValueError("JSON inválido em " + path) from e
```

## Boas práticas resumidas
- Capture exceções específicas.
- Separe lógica de negócio de I/O; trate erros no limite (boundary) do sistema.
- Use mensagens de erro claras e não expor detalhes sensíveis.
- Prefira re‑lançar com contexto ao transformar erro.
- Usar logging com níveis apropriados (DEBUG/INFO/WARNING/ERROR/CRITICAL).
- Escreva testes que verifiquem comportamento em situações de erro.
- Evite usar exceções para controle de fluxo normal (não é substituto de if).

## Exercícios práticos
1. Implementar função safe_int(prompt) que pede entrada até receber int (usar try/except).
2. Modificar função carregar_json para renomear arquivo corrompido adicionando sufixo .corrompido.TIMESTAMP.
3. Criar exceção personalizada SaldoInsuficiente e testes que garantam retirada segura de conta bancária.
4. Refatorar leitura de arquivo no projeto locadora para usar logging e tratamento adequado de erros.

## Referências rápidas
- try / except / else / finally — documentação oficial Python.
- módulo logging — configuração e boas práticas.
- Exceções built‑in: ValueError, TypeError, KeyError, IndexError, FileNotFoundError, JSONDecodeError, etc.