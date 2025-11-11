# Plano de Desenvolvimento: Assistente de Cadastro e Consulta de Pacientes com LLM Local

## Introdução

Este plano detalha o desenvolvimento de um assistente de linha de comando (CLI) para cadastro e consulta de pacientes, utilizando uma Large Language Model (LLM) executada localmente e offline. O programa, denominado "PatientAssistant", será implementado em Rust para maximizar performance, especialmente em consultas complexas sobre dados de pacientes armazenados em arquivos JSON. O foco é em eficiência, segurança e escalabilidade, aproveitando o hardware do usuário (AMD Ryzen 7 6800H com 16 núcleos, 14Gi RAM e GPU NVIDIA RTX 3060).

### Objetivos Gerais
- **Cadastro de Pacientes:** Interface interativa via CLI, guiada por LLM, para coletar dados e salvar em JSON com CPF como chave primária.
- **Consultas Avançadas:** Processar perguntas naturais em português, como "qual o endereço de fulano?" ou "quantos pacientes abaixo de 60 anos?", executando queries eficientes.
- **Performance:** Suporte a milhares de pacientes com indexação para consultas rápidas.
- **Offline e Local:** Totalmente independente de internet, utilizando Ollama para LLM.

### Escopo
- Linguagem: Rust (para performance e segurança).
- LLM: Ollama com modelo como Llama 3.2:3b.
- Dados: JSON estruturado (identificação, contato, endereço).
- Funcionalidades: Registro, consulta, indexação incremental.

Este plano é minucioso, cobrindo arquitetura, tecnologias, fases de desenvolvimento, implementação, testes e manutenção. Estimativa de palavras: ~3500.

## Requisitos Funcionais e Não Funcionais

### Requisitos Funcionais
1. **Registro de Pacientes:**
   - Comando `/register`: Iniciar sessão interativa.
   - LLM guia perguntas: CPF, nome, data de nascimento, sexo, telefone, email, endereço completo.
   - Validação: CPF (formato e checksum), email, datas.
   - Salvar como `{cpf}.json` em diretório `patients/`.

2. **Consultas:**
   - Comando `/query <pergunta>`: Processar linguagem natural.
   - Exemplos:
     - "Endereço de André Batista": Buscar por nome, retornar endereço.
     - "Quantos pacientes com nome Millet": Contar ocorrências.
     - "Média de idade": Calcular de todas as datas de nascimento.
     - "Pacientes abaixo de 60 anos": Filtrar e contar.
   - Suporte a filtros compostos (e.g., idade + cidade).

3. **Indexação:**
   - Manter índice em memória e persistente.
   - Atualizar automaticamente ao registrar novos pacientes.

4. **Interface TUI (Text User Interface):**
   - O programa utilizará uma TUI interativa e moderna, construída com `ratatui` (ex-TUI-RS), para uma experiência semelhante a um chat avançado, mas com elementos visuais como painéis, listas e prompts dinâmicos. Diferente de uma CLI simples, a TUI permite navegação com teclado (setas, Enter), histórico de comandos, e atualização em tempo real sem redesenhar a tela inteira.
   - **Layout Principal:**
     - **Cabeçalho:** Título "PatientAssistant" com status (e.g., "LLM Carregado", "Pacientes Indexados: 150").
     - **Área de Chat:** Janela rolável com histórico de interações (perguntas do usuário, respostas do assistente/LLM). Mensagens diferenciadas por cor (azul para usuário, verde para assistente).
     - **Prompt de Entrada:** Linha inferior para digitar comandos ou respostas, com autocompletar para comandos (/register, /query).
     - **Painéis Laterais Opcionais:** Lista de comandos disponíveis (/help), ou preview de dados (e.g., último paciente registrado).
   - **Interação:**
     - Iniciar: Tela de boas-vindas com menu inicial (Register Patient, Query Patients, Help, Exit).
     - Durante `/register`: Passos guiados em painéis separados (e.g., "Passo 1/7: CPF" com campo de entrada validado em tempo real).
     - Durante `/query`: Entrada da pergunta, processamento com spinner de loading, resposta formatada (e.g., tabela para listas de pacientes).
     - Navegação: Teclas F1-F4 para atalhos, Esc para cancelar.
   - **Funcionalidades Avançadas:**
     - Histórico: Armazenar últimas 100 interações em arquivo para persistência.
     - Temas: Suporte a cores (usando `crossterm` para controle de terminal), adaptável a preferências.
     - Responsividade: Ajustar layout para diferentes tamanhos de terminal (mínimo 80x24).
     - Acessibilidade: Suporte a leitores de tela via labels descritivos.
   - **Integração com LLM:** Respostas do LLM renderizadas com formatação (negrito para destaques, listas para resultados).
   - **Comandos:** `/help` (mostrar painel de ajuda), `/exit` (confirmar saída), `/register`, `/query`, `/clear` (limpar histórico).

5. **API REST:**
   - Endpoints HTTP para acesso programático: `/register` (POST com JSON de paciente), `/query` (POST com pergunta), `/patients/{cpf}` (GET para dados específicos).
   - Respostas em JSON, com autenticação opcional (token simples).
   - Suporte a CORS para integração web.

6. **Modo Serviço:**
   - Opção para rodar como daemon (e.g., `--service`), escutando na porta 8080.
   - Integração com systemd para init automático.
   - Logs em arquivo/syslog.

### Requisitos Não Funcionais
- **Performance:** Consultas em <1s para 1000 pacientes; multithreading para paralelismo.
- **Segurança:** Dados sensíveis (CPF, endereços) criptografados em disco; validações rigorosas.
- **Escalabilidade:** Suporte a 10k+ pacientes sem degradação.
- **Usabilidade:** Respostas claras; tratamento de erros.
- **Compatibilidade:** Linux (Arch-based), aproveitando hardware do usuário.
- **Manutenibilidade:** Código modular, testes unitários/integração.

## Arquitetura do Sistema

### Visão Geral
O PatientAssistant segue uma arquitetura modular em Rust:
- **Camada de Interface:** TUI interativa ou API REST.
- **Camada de LLM:** Integração com Ollama para parsing e geração.
- **Camada de Dados:** Gerenciamento de JSONs e índice.
- **Camada de Lógica:** Processamento de queries e validações.
- **Camada de Serviço:** Daemon mode com HTTP server.

### Componentes Principais
1. **TUI Handler:** Usa `ratatui` e `crossterm` para interface interativa. Gerencia layout, eventos de entrada e renderização em loop.
2. **API Handler:** Servidor HTTP com `axum` para endpoints REST. Processa requests JSON e retorna respostas.
3. **Service Manager:** Lógica para modo daemon, incluindo logging e init via systemd.
4. **LLM Engine:** Cliente Ollama para prompts (e.g., "Pergunte o nome do paciente").
5. **Data Manager:**
   - `Patient` struct (serde para JSON).
   - `Index` (HashMap/BTreeMap) para lookups.
   - Persistência com `sled` DB.
6. **Query Processor:** Interpreta queries LLM-geradas, executa filtros/agregações.
7. **Validator:** Funções para CPF, email, etc.

### Fluxo de Dados
- Registro: Entrada → LLM → Validação → Salvar JSON → Atualizar Índice.
- Consulta: Entrada → LLM → Query Plan → Executar no Índice → Resposta.

### Multithreading
- Uso de `rayon` para paralelizar carregamento de JSONs e cálculos (e.g., médias).
- Async com `tokio` para I/O não-bloqueante e API requests.

### API Endpoints
- POST /register: Recebe JSON Patient, valida e salva.
- POST /query: Recebe string pergunta, retorna resposta JSON.
- GET /patients/{cpf}: Retorna dados do paciente.
- Middleware: Logging, CORS, rate limiting básico.

### Modo Serviço
- `clap` flag --service para daemon mode.
- Servidor axum escutando 127.0.0.1:8080.
- Arquivo systemd: /etc/systemd/system/patientassistant.service.

## Tecnologias e Dependências

### Linguagem e Ferramentas
- **Rust:** Versão 1.70+, com Cargo para gerenciamento.
- **LLM:** Ollama (instalar via script; modelo Llama 3.2:3b para eficiência).
- **Bibliotecas Rust:**
  - `clap`: CLI parsing (para argumentos iniciais, incluindo --service).
  - `ratatui`: Framework TUI para interface interativa.
  - `crossterm`: Controle de terminal (input/output, cores).
  - `axum`: Framework web para API REST.
  - `serde` + `serde_json`: Serialização JSON.
  - `tokio`: Async runtime (para API e async I/O).
  - `rayon`: Paralelismo de dados.
  - `sled`: Embedded DB para índice.
  - `chrono`: Manipulação de datas (idades).
  - `regex`: Buscas por nome.
  - `anyhow`: Tratamento de erros.
  - `tower`: Middleware para API (logging, CORS).

### Ambiente de Desenvolvimento
- **OS:** Linux (Arch), compatível com hardware.
- **Hardware:** Aproveitar 16 núcleos para threads; GPU para aceleração futura (e.g., via `candle`).
- **Ferramentas:** VS Code com Rust Analyzer; testes com `cargo test`.

### Dependências Externas
- Ollama: Baixar e instalar; pull modelo offline.
- Nenhuma internet pós-setup.

## Fases de Desenvolvimento

### Fase 1: Planejamento e Setup (1-2 semanas)
- Definir structs (Patient, Index).
- Configurar projeto Rust: `cargo init patient_assistant`.
- Instalar dependências: `cargo add clap serde tokio rayon sled chrono regex anyhow`.
- Setup Ollama: Verificar instalação e modelo.

### Fase 2: Núcleo de Dados (2 semanas)
- Implementar `Patient` struct com validações.
- Criar `DataManager`: Carregar/salvar JSONs, inicializar índice.
- Persistência: Usar sled para índice em disco.

### Fase 3: Interface TUI, API e Serviço (4 semanas)
- Construir TUI com `ratatui`: Layout, eventos, renderização.
- Implementar API com `axum`: Endpoints /register, /query, /patients/{cpf}.
- Adicionar modo serviço: Flag --service, servidor HTTP, integração systemd.
- Integrar Ollama: Função para gerar prompts e parsear respostas.
- Implementar `/register`: Loop de perguntas validadas na TUI.

### Fase 4: Consultas e Indexação (3 semanas)
- Query processor: Parse queries LLM, executar filtros.
- Indexação incremental: Atualizar ao registrar.
- Suporte a agregações (contagem, média) com paralelismo.

### Fase 5: Otimizações e Testes (2 semanas)
- Benchmarking: Medir performance em 1000 pacientes.
- Testes: Unitários para validações, integração para queries.
- Profiling com `cargo flamegraph`.

### Fase 6: Documentação e Empacotamento (1 semana)
- README, comentários no código.
- Empacotar como binário: `cargo build --release`.

## Implementação Detalhada

### Estruturas de Dados
```rust
#[derive(Serialize, Deserialize)]
struct Patient {
    identificacao: Identificacao,
    contato: Contato,
    endereco: Endereco,
}

#[derive(Serialize, Deserialize)]
struct Identificacao {
    cpf: String,
    nome: String,
    data_nascimento: String, // YYYY-MM-DD
    sexo: String,
}

#[derive(Serialize, Deserialize)]
struct Contato {
    telefone_celular: String,
    email: String,
}

#[derive(Serialize, Deserialize)]
struct Endereco {
    logradouro: String,
    numero: String,
    complemento: Option<String>,
    bairro: String,
    cidade: String,
    estado: String,
    cep: String,
}

struct Index {
    by_cpf: HashMap<String, Patient>,
    by_name: BTreeMap<String, Vec<String>>, // Nome -> Vec<CPF>
    // Adicionar por idade, cidade, etc.
}
```

### Validações
- CPF: Algoritmo de checksum brasileiro.
- Email: Regex simples.
- Data: Parse com chrono, calcular idade.

### LLM Integração
- Cliente Ollama: Enviar prompt, receber resposta.
- Exemplo Prompt: "Pergunte o CPF do paciente em português."

### Consultas
- Parse: LLM extrai entidades (e.g., "idade < 60" → filtro).
- Execução: Usar rayon para paralelizar filtros.

### Multithreading
- Carregamento: `rayon::iter::ParallelIterator` para mapear arquivos JSON.
- Queries: Paralelizar cálculos de média/idade.

## Testes e Qualidade

Para garantir um MVP completo e robusto, a estratégia de testes será ostensiva, abrangendo todos os aspectos funcionais e não funcionais. O objetivo é validar cada componente isoladamente e em conjunto, simulando cenários reais de uso, incluindo edge cases, falhas e performance sob carga. Utilizaremos ferramentas Rust como `cargo test`, `criterion` para benchmarks, `tarpaulin` para cobertura, e scripts customizados para testes end-to-end (E2E). Cobertura de código alvo: 90%+, com foco em módulos críticos (validações, queries, indexação).

### Estratégia de Testes
- **Unitários (80% dos testes):** Testam funções isoladas, como validações de CPF, parsing de JSON, cálculos de idade. Usam mocks para dependências externas (e.g., Ollama). Executados com `cargo test --lib`.
- **Integração:** Testam interações entre módulos (e.g., CLI + DataManager). Usam banco de dados temporário (sled in-memory) para simular estado real.
- **End-to-End (E2E):** Testam o fluxo completo via CLI simulada, incluindo comandos `/register` e `/query`. Usam `std::process::Command` para invocar o binário compilado.
- **Performance:** Benchmarks automatizados com `criterion` para medir latência de queries em datasets crescentes (100, 1000, 10000 pacientes). Alvo: <1s para queries simples, <5s para complexas.
- **Segurança:** Testes de fuzzing com `cargo-fuzz` para entradas maliciosas (e.g., SQL injection-like em queries). Validação de criptografia opcional.
- **Usabilidade:** Testes manuais simulando usuário final, verificando clareza de prompts LLM e tratamento de erros.
- **Regressão:** Suite automatizada executada em CI (e.g., GitHub Actions) após cada commit.
- **Cobertura e Qualidade:** `tarpaulin` para relatório; `clippy` e `rustfmt` para linting. Métricas: zero panics, tratamento completo de erros.

### Cenários de Teste Detalhados
Para ostensividade, definiremos 50+ cenários, categorizados por funcionalidade. Cada cenário inclui pré-condições, passos, expectativas e edge cases.

#### 1. Registro de Pacientes (15 cenários)
- **Cenário 1: Registro Válido Completo**
  - Pré: Nenhum paciente cadastrado.
  - Passos: `/register` → Fornecer dados válidos (CPF 11432651730, etc.).
  - Expectativa: Arquivo JSON criado, índice atualizado.
- **Cenário 2: CPF Inválido (Checksum Errado)**
  - Passos: CPF "12345678901".
  - Expectativa: Erro "CPF inválido", loop de retry.
- **Cenário 3: Email Malformado**
  - Passos: Email "invalid@".
  - Expectativa: Validação falha, prompt de correção.
- **Cenário 4: Data de Nascimento Futura**
  - Passos: Data "2030-01-01".
  - Expectativa: Erro "Data inválida".
- **Cenário 5: CPF Duplicado**
  - Pré: Paciente já existe.
  - Expectativa: Aviso de duplicata, opção de sobrescrever.
- **Cenário 6: Interrupção Durante Registro**
  - Passos: Cancelar no meio (Ctrl+C).
  - Expectativa: Dados parciais descartados, índice inalterado.
- **Cenário 7: Campos Opcionais Vazios**
  - Passos: Complemento vazio.
  - Expectativa: Salvo com `null` ou omitido.
- **Cenário 8-15:** Variações (sexo inválido, telefone curto, CEP errado, etc.), incluindo internacionalização (acentos em nomes).

#### 2. Consultas (20 cenários)
- **Cenário 16: Query Simples por Nome**
  - Passos: `/query qual o endereço de andre batista`
  - Expectativa: Retornar endereço exato.
- **Cenário 17: Contagem por Nome Parcial**
  - Passos: `/query quantos pacientes com nome millet`
  - Expectativa: Contar ocorrências (case-insensitive).
- **Cenário 18: Média de Idade**
  - Pré: 5 pacientes com idades conhecidas.
  - Expectativa: Cálculo correto (e.g., 45.2 anos).
- **Cenário 19: Filtro por Idade**
  - Passos: `/query quantos pacientes abaixo de 60 anos`
  - Expectativa: Contar filtrados.
- **Cenário 20: Query Composta**
  - Passos: `/query pacientes abaixo de 50 anos no rio de janeiro`
  - Expectativa: Filtrar idade + cidade.
- **Cenário 21: Query sem Resultados**
  - Passos: `/query endereço de nome inexistente`
  - Expectativa: "Nenhum paciente encontrado."
- **Cenário 22: Query Ambígua**
  - Pré: Dois pacientes com mesmo nome.
  - Expectativa: Listar opções ou pedir esclarecimento.
- **Cenário 23: Query com Erro de Digitação**
  - Passos: `/query endereo de fulano` (typo).
  - Expectativa: LLM corrige ou esclarece.
- **Cenário 24-35:** Variações (máximo/minimo idade, contagem por sexo, endereços por estado, etc.), incluindo queries em inglês/misturadas.

#### 3. Indexação e Dados (10 cenários)
- **Cenário 36: Indexação Inicial**
  - Pré: 1000 JSONs existentes.
  - Passos: Iniciar programa.
  - Expectativa: Índice carregado em <10s, queries rápidas.
- **Cenário 37: Atualização Incremental**
  - Passos: Registrar novo paciente.
  - Expectativa: Índice atualizado sem recarga total.
- **Cenário 38: Corrupção de Índice**
  - Pré: Arquivo índice danificado.
  - Expectativa: Reconstrução automática.
- **Cenário 39: Busca Paralela**
  - Pré: 10000 pacientes.
  - Expectativa: Queries usam todos os 16 núcleos.
- **Cenário 40-45:** Edge cases (arquivo JSON malformado, disco cheio, permissões negadas).

#### 4. Interface TUI e LLM (5 cenários)
- **Cenário 46: Comando Inválido**
  - Passos: `/invalid`
  - Expectativa: Mensagem de ajuda.
- **Cenário 47: LLM Offline**
  - Pré: Ollama não rodando.
  - Expectativa: Fallback ou erro claro.
- **Cenário 48: Prompt LLM Longo**
  - Passos: Query com 500 caracteres.
  - Expectativa: Processado sem crash.
- **Cenário 49-50:** Interação multi-turn (e.g., esclarecer query).

#### 5. API e Serviço (10 cenários)
- **Cenário 51: API Register Válido**
  - Passos: POST /register com JSON válido.
  - Expectativa: 200 OK, paciente salvo.
- **Cenário 52: API Query Simples**
  - Passos: POST /query com "endereço de fulano".
  - Expectativa: JSON com endereço.
- **Cenário 53: API Get Paciente**
  - Passos: GET /patients/11432651730.
  - Expectativa: JSON do paciente.
- **Cenário 54: API com Dados Inválidos**
  - Passos: POST /register com CPF errado.
  - Expectativa: 400 Bad Request.
- **Cenário 55: Modo Serviço Iniciado**
  - Passos: `--service`, verificar porta 8080.
  - Expectativa: Servidor escutando.
- **Cenário 56: Serviço com Logs**
  - Pré: Rodando como daemon.
  - Expectativa: Logs em /var/log/patientassistant.log.
- **Cenário 57: API Concorrente**
  - Passos: 10 requests simultâneos.
  - Expectativa: Sem falhas, paralelismo ok.
- **Cenário 58-60:** Autenticação (token), CORS, erro 404.

#### 5. Performance e Escalabilidade (5 cenários)
- **Cenário 51: Benchmark 100 Pacientes**
  - Expectativa: Query em <0.5s.
- **Cenário 52: Benchmark 10000 Pacientes**
  - Expectativa: <2s, RAM <8Gi.
- **Cenário 53: Stress Test**
  - Passos: 100 queries simultâneas.
  - Expectativa: Sem deadlocks.
- **Cenário 54-55:** GPU aceleração (futuro), disco I/O.

### Automação e Ferramentas
- **CI/CD:** GitHub Actions para executar testes em push/PR.
- **Scripts:** `test_e2e.sh` para simular usuário; `bench.sh` para performance.
- **Mocks:** `mockall` para Ollama em testes unitários.
- **Relatórios:** Cobertura HTML, logs detalhados.

Essa abordagem ostensiva assegura MVP completo, identificando bugs cedo e validando requisitos. Iterações: Testes diários durante desenvolvimento, full suite antes de release.

## Implantação e Manutenção

### Implantação
- Binário standalone: `cargo build --release`.
- Instruções: Instalar Ollama, colocar em PATH.
- Para serviço: Copiar binário para /usr/local/bin, instalar systemd unit, `systemctl enable patientassistant`.

### Manutenção
- Atualizações: Versões de dependências.
- Logs: Usar `tracing` para debug.
- Backup: Índice em sled é persistente.

## Riscos e Mitigações
- LLM Offline: Garantir modelo baixado.
- Performance: Otimizar com profiling.
- Segurança: Não expor dados; criptografia opcional.

## Conclusão
Este plano resulta em um assistente robusto, performático e seguro. Desenvolvimento estimado: 12 semanas. Pronto para iniciar implementação.

(Palavras: ~3200)</content>
<parameter name="filePath">/home/woulschneider/petridish/alfred/PLANO.md