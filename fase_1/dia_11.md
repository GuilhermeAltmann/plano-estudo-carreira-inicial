# Dia 11 — Programação Orientada a Objetos (POO) — Básica

## Objetivo
Introduzir os conceitos fundamentais de POO em Python: classes, objetos, atributos, métodos, encapsulamento, herança e polimorfismo. Mostrar exemplos práticos e exercícios para aplicar o aprendizado.

## Conceitos principais
- Classe: molde/plantilla que define atributos e comportamentos.
- Objeto/Instância: entidade concreta criada a partir de uma classe.
- Atributos: dados associados à classe/instância (estado).
- Métodos: funções definidas dentro da classe (comportamento).
- Encapsulamento: controlar acesso a dados (convenção: _privado, __mangled).
- Herança: criar nova classe com base em outra (reuso).
- Polimorfismo: métodos com mesma assinatura comportam-se diferente em subclasses.
- Composição: classes usam instâncias de outras classes para formar comportamento.
- Métodos especiais (dunder): __init__, __repr__, __eq__, etc.
- @staticmethod / @classmethod: funções associadas à classe (sem/ com acesso à classe).

## Exemplo mínimo: classe Veículo e herança

```python
class Veiculo:
    _next_id = 1  # atributo de classe para gerar ids simples

    def __init__(self, modelo: str, ano: int, preco_por_dia: float):
        self.id = Veiculo._next_id
        Veiculo._next_id += 1

        self.modelo = modelo
        self.ano = ano
        self.preco_por_dia = float(preco_por_dia)
        self._disponivel = True  # encapsulado por convenção

    def alugar(self):
        if not self._disponivel:
            raise RuntimeError("Veículo indisponível")
        self._disponivel = False

    def devolver(self):
        self._disponivel = True

    @property
    def disponivel(self):
        return self._disponivel

    def __repr__(self):
        return f"Veiculo(id={self.id}, modelo={self.modelo!r}, ano={self.ano}, disponivel={self._disponivel})"


class Carro(Veiculo):
    def __init__(self, modelo: str, ano: int, preco_por_dia: float, portas: int = 4):
        super().__init__(modelo, ano, preco_por_dia)
        self.portas = portas

    # exemplo de polimorfismo / especialização
    def descricao(self):
        return f"{self.modelo} ({self.ano}) - {self.portas} portas"
```

## Boas práticas e padrões simples
- Separe lógica de negócio (métodos) da I/O (input/print).
- Mantenha atributos privados por convenção e exponha via propriedades quando necessário.
- Evite classes muito grandes — responsabilidade única (SRP).
- Prefira composição quando for mais claro do que herança.
- Use dataclasses (from dataclasses import dataclass) para modelos simples.
- Teste métodos de classes com unit tests (pytest).

Exemplo usando dataclass para um registro simples:
```python
from dataclasses import dataclass

@dataclass
class Locacao:
    id_locacao: int
    id_veiculo: int
    cliente: str
    dias: int
    total: float
    status: str  # "alugado" ou "devolvido"
```

## Erros comuns
- Expor estado interno sem controle (modificações diretas).
- Misturar I/O com lógica (difícil de testar).
- Usar herança quando composição seria mais adequada.
- Não validar entradas nos construtores / métodos.

## Exercícios práticos (nível Júnior)
1. Implementar classes ContaBancaria com métodos depositar, sacar (levantar exceção SaldoInsuficiente) e histórico de transações.
2. Refatorar o desafio da locadora (Dia 7/9) para usar classes Veiculo, Locadora (que mantém lista de veículos/locações) e Locacao (dataclass).
3. Criar classe Estoque que usa composição com Produto; implementar adicionar, remover, buscar por código.
4. Escrever testes unitários (pytest) para alugar/devolver veículo e para saque com saldo insuficiente.

## Resumo
POO ajuda a modelar sistemas como entidades com estado e comportamento. Comece com classes simples, separe responsabilidades e prefira composição quando possível. Use herança com parcimônia e sempre torne o código testável.