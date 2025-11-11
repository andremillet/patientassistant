# PatientAssistant

Um assistente de linha de comando (CLI) com interface textual interativa (TUI) para cadastro e consulta de pacientes, utilizando uma Large Language Model (LLM) executada localmente e offline. Desenvolvido em Rust para máxima performance, com suporte a API REST e modo serviço.

## Funcionalidades

- **Cadastro de Pacientes:** Interface guiada por LLM para coletar dados (CPF, nome, nascimento, contato, endereço) e salvar em JSON.
- **Consultas Avançadas:** Processa perguntas naturais em português, como "qual o endereço de fulano?" ou "quantos pacientes abaixo de 60 anos?".
- **Indexação:** Índice persistente para consultas rápidas em milhares de pacientes.
- **TUI Interativa:** Interface moderna com painéis, histórico e navegação por teclado.
- **API REST:** Endpoints para integração programática (/register, /query, /patients/{cpf}).
- **Modo Serviço:** Executa como daemon para acesso contínuo.

## Requisitos

- **Sistema Operacional:** Linux (compatível com Arch).
- **Hardware:** Recomendado Ryzen 7+ com 16GB RAM e GPU NVIDIA.
- **Dependências:** Ollama (para LLM), Rust 1.70+.

## Instalação

1. **Instalar Ollama:**
   ```bash
   curl -fsSL https://ollama.ai/install.sh | sh
   ollama pull llama3.2:3b
   ```

2. **Clonar e Construir:**
   ```bash
   git clone https://github.com/seuusuario/patientassistant.git
   cd patientassistant
   cargo build --release
   ```

3. **Executar:**
   - TUI: `./target/release/patientassistant`
   - Serviço: `./target/release/patientassistant --service`

## Uso

### TUI
- Inicie o programa para acessar o menu.
- Use `/register` para cadastrar paciente.
- Use `/query <pergunta>` para consultas.

### API
- Inicie em modo serviço.
- Exemplos:
  ```bash
  curl -X POST http://localhost:8080/register -H "Content-Type: application/json" -d '{"identificacao":{"cpf":"11432651730","nome":"Andre","data_nascimento":"1985-04-26","sexo":"masculino"},"contato":{"telefone_celular":"21968431805","email":"andre@gmail.com"},"endereco":{"logradouro":"Rua Mario","numero":"150","bairro":"Barra","cidade":"Rio","estado":"RJ","cep":"22775046"}}'
  curl -X POST http://localhost:8080/query -d "qual o endereco de andre"
  ```

## Estrutura do Projeto

- `src/`: Código Rust.
- `patients/`: Diretório para arquivos JSON.
- `PLANO.md`: Plano detalhado de desenvolvimento.

## Contribuição

1. Fork o repositório.
2. Crie uma branch: `git checkout -b feature/nova-funcionalidade`.
3. Commit: `git commit -m 'Adiciona nova funcionalidade'`.
4. Push: `git push origin feature/nova-funcionalidade`.
5. Abra um Pull Request.

## Licença

MIT License. Veja LICENSE para detalhes.

## Contato

Para dúvidas, abra uma issue no GitHub.</content>
<parameter name="filePath">/home/woulschneider/petridish/alfred/README.md