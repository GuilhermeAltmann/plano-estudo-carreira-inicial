# Dia 7 — Desafio: Locadora de Veículos (nível Júnior)

Objetivo: aplicar condicionais, loops, estruturas de dados e interação com o usuário criando uma locadora simples em Python.

Descrição do desafio
- Implementar um programa/mini-biblioteca que gerencie veículos disponíveis para aluguel e registros de locações.
- Manter tudo em memória (listas/dicionários). CLI simples via input/print é suficiente.

Requisitos funcionais mínimos
1. Cadastro inicial de veículos (pelo menos: id, modelo, ano, preço_por_dia, disponível).
2. Listar veículos disponíveis.
3. Alugar veículo:
   - Solicitar id do veículo, nome do cliente e número de dias.
   - Validar que o veículo existe e está disponível.
   - Criar registro de locação (cliente, id_veiculo, dias, total, status="alugado") e marcar veículo como indisponível.
4. Devolver veículo:
   - Solicitar id_veiculo e confirmar devolução.
   - Calcular total (dias * preço_por_dia) — assumir sem multas; atualizar status e tornar veículo disponível.
5. Exibir histórico de locações (todas ou por veículo).
6. Sair do programa.

Regras / validações
- Dias devem ser inteiro >= 1.
- Preço por dia positivo.
- IDs únicos para veículos.
- Mensagens claras em caso de erro (veículo não encontrado, indisponível, entrada inválida).

API / funções sugeridas (Python)
- carregar_dados_iniciais() -> list[dict]
- listar_veiculos(veiculos, somente_disponiveis=True) -> None
- cadastrar_veiculo(veiculos, modelo, ano, preco) -> None
- alugar_veiculo(veiculos, locacoes, id_veiculo, cliente, dias) -> bool
- devolver_veiculo(veiculos, locacoes, id_veiculo) -> bool
- mostrar_locacoes(locacoes) -> None

Exemplo de execução (CLI)
> 1) Listar veículos
> 2) Alugar veículo
> 3) Devolver veículo
> 4) Histórico
> 0) Sair

Fluxo de exemplo:
- Usuário escolhe "1" → vê lista
- Escolhe "2" → informa id=3, nome="João", dias=4 → sistema confirma e mostra total R$ X, marca veículo indisponível
- Escolhe "3" → informa id=3 → sistema registra devolução e libera veículo

Dados de exemplo iniciais
- { "id": 1, "modelo": "Fiat Uno", "ano": 2015, "preco_por_dia": 80.0, "disponivel": True }
- { "id": 2, "modelo": "Gol", "ano": 2018, "preco_por_dia": 100.0, "disponivel": True }

Critérios de aceitação
- Funcionalidades mínimas implementadas e testáveis manualmente via CLI.
- Tratamento de entradas inválidas sem travar o programa.
- Código organizado em funções.

Bônus (opcional)
- Aplicar descontos (ex.: 10% para >=7 dias).
- Persistir dados em JSON (ler/gravar arquivo).
- Fazer testes unitários para as funções (pytest).
- Permitir busca/filtragem por modelo/ano/faixa de preço.

Sugestão de teste manual rápido
- Tentar alugar veículo inexistente → ver mensagem de erro.
- Alugar veículo disponível → não pode ser alugado novamente até devolução.
- Devolver e validar que veículo volta a aparecer como disponível.
- Calcular corretamente o total.

Dica de implementação
- Separar lógica de I/O (input/print) das funções de negócio para facilitar testes.
- Usar listas de dicionários para veículos e locações; cada locação pode ter id_locacao incremental.

Boa sorte!