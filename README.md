# accounting-agent
AccountingAgent - projeto do curso Engenharia de Agentes de IA em Produção (I2A2)
Projeto inicial do curso Engenharia de Agentes de IA em Produção (I2A2).

O objetivo é construir, de forma incremental, um assistente contábil inteligente capaz de receber documentos fiscais, interpretar operações, propor classificações contábeis, validar decisões e registrar evidências para auditoria.

Nesta primeira etapa, o projeto realiza a primeira chamada a um LLM por meio do Groq e documenta experimentos sobre os limites de um modelo de linguagem.

Objetivo do projeto
O AccountingAgent será desenvolvido ao longo do curso para apoiar tarefas contábeis, como:

Receber documentos fiscais.
Extrair informações relevantes.
Interpretar a natureza da operação.
Consultar conhecimento contábil e fiscal.
Propor classificações contábeis e lançamentos estruturados.
Apresentar justificativas e evidências.
Validar as próprias decisões.
Solicitar aprovação humana quando necessário.
Registrar o processo para auditoria.
Nesta fase inicial, o projeto ainda não executa todas essas etapas. O foco é estabelecer a base técnica do projeto: ambiente Python, estrutura de pastas, configuração segura, integração com LLM e experimentos controlados.


Estrutura do projeto
accounting-agent/
├── .env                    # Variáveis locais e segredos (não versionado)
├── .env.example            # Modelo de variáveis de ambiente
├── .gitignore              # Arquivos que não devem ir para o Git
├── pyproject.toml          # Configuração e dependências do projeto
├── README.md               # Documentação do projeto
├── src/
│   └── accounting_agent/
│       ├── __init__.py
│       ├── config.py       # Carrega configurações do .env
│       ├── llm/
│       │   ├── __init__.py
│       │   └── client.py   # Criação e configuração do cliente LLM
│       ├── agents/
│       ├── tools/
│       └── skills/
├── notebooks/
│   └── 01_primeira_chamada_llm.ipynb
├── tests/
└── docs/
    └── experimentos.md     
    # Registro dos experimentos da Aula 1

    
    Tecnologias utilizadas
Python 3.10 ou superior
Ambiente virtual venv
Jupyter Notebook / JupyterLab
LangChain
LangChain-Groq
Groq API
Git e GitHub

Modelo utilizado
O projeto utiliza o modelo:
qwen/qwen3.8-27b
O modelo é acessado por meio da API do Groq. O identificador do modelo é configurado no arquivo .env, sem estar exposto no código-fonte.
Pré-requisitos
Python 3.10 ou superior
Git
Conta no GitHub
Conta no Groq
Chave de API do Groq

Configuração do ambiente
1. Clonar o repositório
git clone [https://github.com/luizdata6/accounting-agent.git](https://github.com/luizdata6/accounting-agent.git)
cd accounting-agent
Criar o ambiente virtual
python -m venv .venv
Ativar o ambiente virtual
No PowerShell:

.venv\Scripts\Activate.ps1
Se o PowerShell bloquear a execução de scripts, permita scripts apenas para o usuário atual:

Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy RemoteSigned
Depois, feche e reabra o terminal e execute novamente:

.venv\Scripts\Activate.ps1
No CMD, a ativação é feita com:

.venv\Scripts\activate.bat
4. Instalar as dependências
python -m pip install --upgrade pip
pip install -e ".[dev]"
O comando instala o projeto em modo editável e também instala as dependências de desenvolvimento, como pytest, jupyter e ipykernel.
Configuração das variáveis de ambiente
Crie o arquivo .env a partir do modelo:

Copy-Item .env.example .env
Abra o .env e preencha com sua chave real do Groq:

LLM_PROVIDER=groq
GROQ_API_KEY=sua_chave_real_aqui
LLM_MODEL=qwen/qwen3.8-27b
Importante: o arquivo .env contém segredos e não deve ser enviado ao GitHub. Ele já está incluído no .gitignore.
Configurar o kernel do Jupyter
Com o ambiente virtual ativado, execute:

python -m ipykernel install --user --name accounting-agent --display-name "Python (accounting-agent)"
Esse comando registra o ambiente virtual como um kernel disponível no Jupyter.

Para verificar os kernels disponíveis:

jupyter kernelspec list
Executar o Jupyter
Para abrir o JupyterLab:

jupyter lab
No Jupyter, abra o notebook:

notebooks/01_primeira_chamada_llm.ipynb
Selecione o kernel:

Python (accounting-agent)
Primeira chamada ao LLM
O notebook realiza uma chamada ao LLM com o seguinte prompt:

from langchain_core.prompts import ChatPromptTemplate
from accounting_agent.llm.client import get_llm

llm = get_llm()

prompt = ChatPromptTemplate.from_messages([
    ("system", "Você é um contador."),
    ("human", "Classifique: {descricao}"),
])

chain = prompt | llm
resposta = chain.invoke({"descricao": "papel e toner, R$ 480"})
print(resposta.content)
O objetivo é observar como o modelo interpreta uma descrição de despesa e propõe uma classificação contábil.
Experimentos
Os experimentos da Aula 1 foram registrados em docs/experimentos.md.

Eles avaliaram:

A variação de respostas ao repetir a mesma pergunta.
O comportamento do LLM ao ser questionado sobre dados externos.
O impacto do fornecimento de contexto, como um plano de contas.
A necessidade de gerenciar memória e histórico no aplicativo.
O notebook utilizado foi notebooks/01_primeira_chamada_llm.ipynb.
Princípios adotados
Usar funções determinísticas sempre que possível.
Não usar um agente quando um fluxo previsível resolve o problema.
Manter segredos fora do código-fonte.
Registrar experimentos e evidências.
Validar saídas do LLM antes de utilizá-las em decisões contábeis.
Não enviar dados sensíveis para serviços externos.
Evitar decisões automáticas irreversíveis sem aprovação humana.
Segurança
Nunca compartilhe a chave de API.
Nunca faça commit do arquivo .env.
Não insira chaves diretamente em notebooks.
Não envie dados institucionais, documentos internos ou informações pessoais para APIs externas.
Use apenas dados fictícios ou públicos durante os experimentos.
Revise as respostas do LLM antes de utilizá-las em processos contábeis.
Próximos passos
Nas próximas etapas do curso, o projeto deverá evoluir para:

Implementar o agent loop.
Criar ferramentas para consulta ao plano de contas.
Estruturar saídas do LLM em JSON.
Adicionar validações determinísticas.
Registrar logs e evidências de execução.
Implementar memória e contexto.
Adicionar testes automatizados.
Evoluir para um sistema agêntico com aprovação humana.

Licença
Este projeto é distribuído sob a licença MIT.
