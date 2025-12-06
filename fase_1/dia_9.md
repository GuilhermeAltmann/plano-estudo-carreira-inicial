# Dia 9 — Desafio: Locadora de Veículos (persistência em arquivos)

Objetivo: evoluir o desafio da locadora para persistir dados em disco, garantindo que veículos e locações não se percam ao encerrar o programa.

Descrição do desafio
- Implementar um pequeno sistema CLI que gerencie veículos e locações, armazenando e carregando os dados de/para arquivos JSON.
- Separar a lógica de negócio (funções puros) da I/O (leitura/escrita e interação com o usuário).

Requisitos funcionais mínimos
1. Persistência:
   - Carregar veículos e locações de arquivos JSON ao iniciar.
   - Salvar automaticamente (ou sob comando) em arquivos ao criar/atualizar registros.
   - Usar escrita atômica para evitar corrupção (escrever em arquivo temporário e renomear).
2. Modelos de dados (exemplo):
   - Veículo: { "id": int, "modelo": str, "ano": int, "preco_por_dia": float, "disponivel": bool }
   - Locação: { "id_locacao": int, "id_veiculo": int, "cliente": str, "dias": int, "total": float, "status": "alugado"|"devolvido", "data_inicio": "YYYY-MM-DD", "data_devolucao": "YYYY-MM-DD" | null }
3. Funcionalidades:
   - Listar veículos (todos / somente disponíveis).
   - Cadastrar veículo (validar campos, ids únicos).
   - Alugar veículo (validar disponibilidade, dias >=1, gerar locação, marcar veículo indisponível, salvar).
   - Devolver veículo (marcar locação como devolvida, registrar data_devolucao, atualizar veículo disponível, salvar).
   - Mostrar histórico de locações (todas / filtradas por veículo / por cliente).
   - Comando para forçar salvamento e saída segura.
4. Robustez:
   - Tratar arquivos ausentes (criar arquivos vazios).
   - Tratar JSON inválido (log, backup e recriação segura).
   - Validar entradas do usuário sem travar o programa.

Funções sugeridas (Python)
- carregar_dados(path_veiculos: str, path_locacoes: str) -> tuple[list[dict], list[dict]]
- salvar_veiculos(path: str, veiculos: list[dict]) -> None
- salvar_locacoes(path: str, locacoes: list[dict]) -> None
- salvar_atomico(path: str, obj: Any) -> None  # usa tempfile + os.replace
- listar_veiculos(veiculos, somente_disponiveis=True) -> None
- cadastrar_veiculo(veiculos, modelo, ano, preco) -> dict
- alugar_veiculo(veiculos, locacoes, id_veiculo, cliente, dias) -> dict|None
- devolver_veiculo(veiculos, locacoes, id_veiculo) -> bool
- buscar_locacoes(locacoes, **filtros) -> list[dict]

Dicas de implementação
- Manter duas constantes para caminhos padrão: "veiculos.json" e "locacoes.json" na pasta do projeto.
- Carregar dados no inicio: se arquivo não existe, usar listas vazias e criar o arquivo ao salvar.
- Ao salvar, usar função salvar_atomico para evitar arquivos corrompidos.
- Ao detectar JSONDecodeError, renomear o arquivo corrompido (ex.: veiculos.json.corrompido.TIMESTAMP) e criar um novo arquivo vazio, alertando o usuário.
- Separar I/O das funções: por exemplo, alugar_veiculo recebe listas em memória e retorna resultado; outra função cuida do input/print e chama salvar_*.
- Para ids, usar incremento simples baseado no maior id presente + 1.

Critérios de aceitação
- Os dados de veículos e locações persistem entre execuções (fechar e abrir o programa mantém informações).
- Entradas inválidas são tratadas e não causam crash.
- Escrita é feita de forma atômica.
- Código organizado em funções e fácil de testar manualmente.

Exemplo rápido de fluxo CLI
1) Listar veículos
2) Cadastrar veículo
3) Alugar veículo
4) Devolver veículo
5) Histórico
9) Salvar agora
0) Sair

Sugestões de exercícios bônus
- Aplicar desconto automático (ex.: 10% para >=7 dias) e registrar na locação.
- Implementar persistência em CSV além de JSON (opcional).
- Adicionar busca por modelo/ano/faixa de preço.
- Implementar comando de backup (copiar arquivos JSON para backups/ com timestamp).
- Escrever testes unitários (pytest) para funções de negócio (carregar/salvar usando tmpdir).

Observação final
- Priorize simplicidade e segurança: salvar sempre que o estado muta reduz risco de perda; escrita atômica reduz risco de corrupção.
- Mantenha interação clara ao usuário e mensagens de erro informativas.

Boa implementação!

