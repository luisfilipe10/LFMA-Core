# LFMA Core

Assistente virtual para dúvidas de programação, engenharia de software, engenharia de dados, inteligência artificial, machine learning, MLOps, cloud e DevOps. A aplicação utiliza **Streamlit** para a interface web e a API da **Groq** para gerar respostas por meio do modelo `openai/gpt-oss-20b`.

> O assistente foi configurado para responder em português do Brasil, adaptar a profundidade das explicações ao nível do usuário e priorizar soluções simples, seguras, testáveis e fáceis de manter.

## Funcionalidades

A aplicação oferece uma interface de chat com histórico mantido durante a sessão atual. Cada pergunta é enviada à API junto com um prompt de sistema especializado, que orienta o comportamento do assistente em temas técnicos.

| Funcionalidade | Descrição |
|---|---|
| Interface web | Chat interativo construído com Streamlit. |
| Histórico de conversa | Mensagens do usuário e respostas são armazenadas em `st.session_state`. |
| Prompt especializado | Orientações para programação, arquitetura, dados, IA, DevOps, segurança e documentação. |
| Integração com Groq | Geração de respostas usando o cliente oficial `groq`. |
| Chave protegida na interface | A chave da API é digitada em um campo do tipo senha na barra lateral. |
| Links de autoria | Atalhos para os perfis do desenvolvedor no LinkedIn e GitHub. |

## Tecnologias utilizadas

| Tecnologia | Finalidade |
|---|---|
| Python | Linguagem principal do projeto. |
| Streamlit | Construção da interface web e gerenciamento da sessão do chat. |
| Groq SDK | Comunicação com a API de modelos de linguagem da Groq. |
| `openai/gpt-oss-20b` | Modelo configurado para gerar as respostas do assistente. |

## Pré-requisitos

Antes de executar o projeto, instale uma versão recente do **Python** e tenha uma chave de API da Groq. A chave pode ser criada no [console de chaves da Groq][1].

O projeto utiliza as seguintes dependências principais:

```text
streamlit
groq
```

Recomenda-se executar a aplicação em um ambiente virtual para manter as dependências isoladas do restante do sistema.

## Instalação

Clone ou copie o projeto para sua máquina e acesse o diretório correspondente:

```bash
git clone https://github.com/luisfilipe10/LFMA-Core.git
cd LFMA-Core
```

Crie e ative um ambiente virtual:

```bash
python -m venv .venv
```

No Linux ou macOS:

```bash
source .venv/bin/activate
```

No Windows PowerShell:

```powershell
.\.venv\Scripts\Activate.ps1
```

Instale as dependências:

```bash
pip install -r requirements.txt
```

Opcionalmente, salve as dependências instaladas para facilitar a reprodução do ambiente:

```bash
pip freeze > requirements.txt
```

## Execução

Inicie a aplicação com o comando abaixo:

```bash
streamlit run core_assistent.py
```

Depois que o servidor for iniciado, o Streamlit exibirá no terminal o endereço local da aplicação, normalmente `http://localhost:8501`.

Na interface, informe sua chave no campo **Groq API Key**, localizado na barra lateral. Em seguida, digite uma pergunta no campo de chat, por exemplo:

```text
Como estruturar um pipeline ETL confiável em Python?
```

A aplicação enviará a pergunta, o histórico da sessão e o prompt especializado para a API da Groq. A resposta será exibida na interface e adicionada ao histórico da conversa.

## Configuração da API

Atualmente, a chave é informada diretamente na barra lateral por meio de um campo oculto. Ela não é persistida pelo código em arquivo local nem em banco de dados.

Para uso local, esse comportamento é adequado para testes rápidos. Em ambientes compartilhados ou de produção, prefira uma variável de ambiente ou um mecanismo de secrets do Streamlit, evitando inserir credenciais diretamente na interface ou no código.

Uma configuração baseada em variável de ambiente pode ser adotada futuramente com o seguinte padrão:

```bash
export GROQ_API_KEY="sua-chave-aqui"
```

Para configurar localmente, copie `.env.example` para `.env` e defina `GROQ_API_KEY`. O arquivo `.env` está ignorado pelo Git; a aplicação lê a variável do ambiente. No Streamlit Community Cloud, adicione `GROQ_API_KEY = "sua-chave"` em **App settings → Secrets**. A chave também pode ser informada pelo campo protegido da barra lateral.

A chave nunca deve ser versionada no Git, publicada em repositórios ou incluída em mensagens de erro e logs.

## Estrutura do código

O arquivo `core_assistent.py` concentra toda a aplicação em um único módulo:

```text
.
├── core_assistent.py   # Interface, prompt, integração com a Groq e fluxo do chat
├── .env.example        # Exemplo seguro de configuração local
├── .gitignore          # Ignora secrets e arquivos locais
├── README.md           # Documentação do projeto
└── requirements.txt    # Faixas de dependências
```

O fluxo principal é composto pelas seguintes etapas:

1. Configuração da página do Streamlit e da barra lateral.
2. Definição do `CUSTOM_PROMPT`, que estabelece a identidade e as regras de resposta do assistente.
3. Inicialização do histórico em `st.session_state.messages`.
4. Leitura da chave da Groq informada pelo usuário.
5. Captura da pergunta por meio de `st.chat_input`.
6. Montagem das mensagens com o prompt de sistema e o histórico da sessão.
7. Chamada de `client.chat.completions.create`.
8. Exibição e armazenamento da resposta gerada.

## Parâmetros atuais do modelo

A chamada à API está configurada com os seguintes parâmetros:

| Parâmetro | Valor | Finalidade |
|---|---:|---|
| `model` | `openai/gpt-oss-20b` | Modelo utilizado na geração. |
| `temperature` | `0.4` | Favorece respostas mais consistentes e menos aleatórias. |
| `max_tokens` | `3600` | Limite máximo configurado para a resposta. |

A disponibilidade do modelo, seus limites e os parâmetros aceitos podem mudar. Consulte a documentação atual da Groq antes de publicar ou distribuir a aplicação.[2]

## Segurança e boas práticas

A chave da API deve ser tratada como um segredo. Não a coloque no código-fonte, em arquivos versionados, screenshots, notebooks ou variáveis públicas de pipelines de CI/CD. Também é recomendável configurar limites de uso e monitorar o consumo na conta da Groq.

O prompt orienta o assistente a não inventar APIs, versões ou resultados e a considerar riscos de segurança. Essas orientações não substituem revisão humana, testes, validação das respostas nem controles de segurança na aplicação que utilizar o código gerado.

Como o histórico completo da conversa é reenviado a cada nova pergunta, conversas longas podem aumentar o consumo de tokens e ultrapassar limites da API. Para uma versão mais robusta, considere implementar truncamento do histórico, tratamento específico de erros, logging sem informações sensíveis e uma camada separada de configuração, domínio e apresentação.

## Limitações conhecidas

O histórico é mantido apenas enquanto a sessão atual do Streamlit estiver ativa. Ao recarregar ou reiniciar a aplicação, as mensagens podem ser perdidas.

O projeto não inclui autenticação de usuários, banco de dados, persistência de conversas, testes automatizados, controle de custos ou observabilidade. As dependências têm faixas de versão no `requirements.txt`, mas não estão fixadas em versões exatas.

Os links de autoria ficam dentro dos respectivos context managers das colunas do Streamlit para evitar erros de indentação.

## Melhorias futuras

Como próximos passos, o projeto pode evoluir para utilizar a chave por variável de ambiente ou `st.secrets`, separar o prompt e as configurações em módulos próprios, adicionar `requirements.txt` com versões fixadas, criar testes, implementar limpeza e exportação do histórico, validar respostas e entradas, tratar erros da API por categoria e incluir autenticação e persistência para uso por múltiplos usuários.

## Autoria

Desenvolvido por **Martins**.

- [LinkedIn](https://www.linkedin.com/in/luismartins0202/)
- [GitHub](https://github.com/luisfilipe10)

## Licença

LICENSE MIT
## Referências

[1]: https://console.groq.com/keys "Groq Console — API Keys"

[2]: https://console.groq.com/docs "Groq Documentation"

[3]: https://docs.streamlit.io/ "Streamlit Documentation"
