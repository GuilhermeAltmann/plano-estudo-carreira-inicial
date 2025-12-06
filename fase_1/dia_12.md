# Dia 12 — Desafio: Agenda de Clínica (POO + Persistência em Arquivos)

Objetivo
- Praticar Programação Orientada a Objetos e persistência simples em disco (JSON).
- Implementar uma agenda para uma clínica que pode ter vários médicos e agendar consultas.

Descrição do desafio
- Construa um pequeno sistema (biblioteca + CLI simples) que gerencie médicos, pacientes e consultas.
- Dados devem ser persistidos em arquivos JSON para que não se percam entre execuções.
- Separe lógica de negócio (classes/métodos) da I/O (leitura de input / prints / salvamento).

Modelos sugeridos (POO)
- Classe Medico: id, nome, especialidade, telefone, email.
- Classe Paciente: id, nome, data_nascimento, telefone, email.
- Classe Consulta: id_consulta, id_medico, id_paciente, data_hora (ISO), duracao_minutos, status ("agendada"|"cancelada"|"realizada"), observacoes.
- Classe AgendaClinica: mantém listas de médicos, pacientes e consultas e fornece métodos para CRUD e validações.

Regras / validações importantes
- IDs únicos (incremento automático baseado no maior id atual).
- Não permitir sobreposição de consultas para o mesmo médico (verificar interseção por data_hora + duracao).
- Validar formatos de data/hora (usar datetime.fromisoformat ou dateutil).
- Duracao mínima 15 minutos; data_hora no futuro para novas consultas.
- Tratar entradas inválidas sem travar (exceções controladas + mensagens claras).

Persistência
- Arquivos sugeridos: medicos.json, pacientes.json, consultas.json na pasta do projeto.
- Ler dados ao iniciar e salvar sempre que houver mutação (ou sob comando).
- Usar escrita atômica (tempfile + os.replace) para evitar corrupção de arquivos.
- Tratar FileNotFoundError (criar lista vazia) e JSONDecodeError (renomear arquivo corrompido e recriar).

Funcionalidades mínimas a implementar
- Cadastrar/listar/editar/remover médicos e pacientes.
- Agendar consulta (escolher médico, paciente, data_hora, duração, observações).
- Cancelar consulta.
- Marcar consulta como realizada.
- Listar consultas por médico, por dia, por paciente.
- Salvar e carregar dados em JSON.

Assinatura de métodos sugeridos (AgendaClinica)
- carregar_dados(path_medicos, path_pacientes, path_consultas) -> AgendaClinica
- salvar_dados(path_medicos, path_pacientes, path_consultas) -> None
- cadastrar_medico(medico: Medico) -> Medico
- cadastrar_paciente(paciente: Paciente) -> Paciente
- agendar_consulta(id_medico:int, id_paciente:int, data_hora: str, duracao:int, obs: str) -> Consulta
- cancelar_consulta(id_consulta:int) -> bool
- listar_consultas(filtro: dict) -> list[Consulta]

Exemplo de execução (CLI)
> 1) Listar médicos
> 2) Listar pacientes
> 3) Agendar consulta
> 4) Cancelar consulta
> 5) Marcar consulta como realizada
> 6) Listar consultas
> 0) Sair

Critérios de aceitação
- Dados persistem entre execuções (abrir o programa após salvar mostra o mesmo estado).
- Não é possível agendar duas consultas que se sobreponham para o mesmo médico.
- Entradas inválidas são tratadas com mensagens úteis; o programa não trava.
- Código organizado em classes e funções, com I/O isolada da lógica.

Bônus (opcional)
- Adicionar pesquisa por especialidade ou horário livre.
- Interface simples baseada em curses/PromptToolkit (opcional).
- Testes unitários (pytest) para métodos de negócio (verificação de conflito de horários, persistência, criação de entidades).
- Exportar agenda de um médico para CSV.

Dicas rápidas de implementação
- Use dataclasses para modelos simples (from dataclasses import dataclass).
- Trabalhe com datetime e timezone conforme necessário; para o curso, UTC ou local são aceitáveis se documentados.
- Salve sempre após mutações ou ofereça comando "Salvar e Sair".
- Separe camadas: modelos → regras de negócio (AgendaClinica) → CLI (input/print).

Boa implementação!