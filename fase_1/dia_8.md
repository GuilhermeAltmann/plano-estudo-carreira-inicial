# Dia 8 — Arquivos e persistência em Python

## Objetivo
Aprender a ler e escrever arquivos no disco, formatos comuns (texto, CSV, JSON), boas práticas (uso de with, encoding) e técnicas básicas de persistência.

## Conceitos principais
- Arquivo: sequência de bytes armazenada no disco.
- Modos de abertura: 'r' (leitura), 'w' (escrita, sobrescreve), 'a' (append), 'x' (criar/exclusivo), acrescentar 'b' para binário.
- Encoding: UTF-8 é padrão recomendado para texto.
- Uso de with: garante fechamento automático do arquivo.
- Separação I/O / lógica: isolar leitura/escrita em funções facilita testes.

## Abrindo e lendo arquivos de texto
```python
# leitura completa
with open("dados.txt", "r", encoding="utf-8") as f:
    conteudo = f.read()

# leitura por linhas
with open("dados.txt", "r", encoding="utf-8") as f:
    for linha in f:
        print(linha.strip())
```

## Escrevendo em arquivos de texto
```python
# sobrescrever
with open("saida.txt", "w", encoding="utf-8") as f:
    f.write("Linha 1\n")

# anexar
with open("saida.txt", "a", encoding="utf-8") as f:
    f.write("Mais uma linha\n")
```

## Arquivos binários
```python
data = b"\x00\x01\x02"
with open("arquivo.bin", "wb") as f:
    f.write(data)

with open("arquivo.bin", "rb") as f:
    conteúdo = f.read()
```

## JSON — armazenar estruturas Python
```python
import json

dados = {"veiculos": [{"id": 1, "modelo": "Fiat Uno", "preco": 80.0}]}

# salvar
with open("dados.json", "w", encoding="utf-8") as f:
    json.dump(dados, f, ensure_ascii=False, indent=2)

# ler
with open("dados.json", "r", encoding="utf-8") as f:
    carregado = json.load(f)
```

Dica: usar ensure_ascii=False para manter acentuação legível.

## CSV — tabelas simples
```python
import csv

rows = [["id", "modelo", "preco"], [1, "Fiat Uno", 80.0]]

with open("veiculos.csv", "w", encoding="utf-8", newline="") as f:
    writer = csv.writer(f)
    writer.writerows(rows)

with open("veiculos.csv", "r", encoding="utf-8", newline="") as f:
    reader = csv.DictReader(f)
    for row in reader:
        print(row["modelo"], row["preco"])
```

Obs.: use newline="" ao trabalhar com csv para evitar linhas em branco no Windows.

## Pathlib — manipulação de caminhos
```python
from pathlib import Path

p = Path("dados.json")
if p.exists():
    print("Arquivo existe:", p.stat().st_size, "bytes")
p.write_text("texto", encoding="utf-8")
texto = p.read_text(encoding="utf-8")
```

## Tratamento de erros
- Tratar FileNotFoundError ao ler arquivos.
- Tratar JSONDecodeError ao ler JSON inválido.
- Validar conteúdo antes de processar.

Exemplo:
```python
import json

try:
    with open("dados.json", "r", encoding="utf-8") as f:
        dados = json.load(f)
except FileNotFoundError:
    dados = {}
except json.JSONDecodeError:
    print("Arquivo JSON inválido")
    dados = {}
```

## Escrita atômica (segura)
Para evitar corromper arquivos, escrever em arquivo temporário e renomear:
```python
from tempfile import NamedTemporaryFile
import os
import json

def salvar_atomico(path, obj):
    dirpath = os.path.dirname(path) or "."
    with NamedTemporaryFile("w", dir=dirpath, delete=False, encoding="utf-8") as tmp:
        json.dump(obj, tmp, ensure_ascii=False, indent=2)
        tmp_path = tmp.name
    os.replace(tmp_path, path)  # renomeia de forma atômica
```

## Boas práticas
- Sempre usar with para abrir arquivos.
- Especificar encoding="utf-8".
- Separar leitura/escrita da lógica de negócio.
- Validar e tratar erros de I/O.
- Para dados estruturados, prefira JSON/CSV em vez de formatos "ad hoc".
- Para grandes volumes, leia/escreva em streaming (linhas/chunks) em vez de carregar tudo na memória.

## Exercícios práticos
1. Implementar funções: ler_veiculos(path_json) e salvar_veiculos(path_json, veiculos).
2. Modificar desafio da locadora para persistir veículos e locações em arquivos JSON.
3. Ler um CSV de preços e aplicar desconto, salvando resultado em novo CSV.
4. Implementar backup simples: copiar arquivo para pasta backups com timestamp.

## Conclusão
Trabalhar com arquivos é essencial para persistência simples. Comece usando texto e JSON; aprenda práticas seguras (with, encoding, atomical write) e mantenha I/O separada do processamento.