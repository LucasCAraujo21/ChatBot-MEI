# 🤖 Chatbot MEI – Assistente Inteligente

Chatbot desenvolvido em Python com Inteligência Artificial Generativa e arquitetura RAG (Retrieval-Augmented Generation), capaz de responder perguntas relacionadas ao MEI (Microempreendedor Individual) e à Receita Federal com base em documentos PDF fornecidos como fonte de conhecimento.

O projeto utiliza modelos de linguagem para interpretar perguntas e recuperar informações relevantes dos documentos, proporcionando respostas contextualizadas e referências às fontes consultadas.

## 🚀 Tecnologias utilizadas

- **Python:** linguagem principal do projeto.
- **Streamlit:** desenvolvimento da interface web interativa.
- **LangChain:** integração e gerenciamento dos componentes de IA.
- **Groq API:** processamento de linguagem natural por meio de modelos de linguagem.
- **Hugging Face:** geração de embeddings para representação vetorial dos textos.
- **ChromaDB:** armazenamento e recuperação de informações vetoriais.
- **PyPDF:** extração de conteúdo de documentos PDF.

## 🧠 Como funciona?

O chatbot utiliza a arquitetura RAG (Retrieval-Augmented Generation), que combina recuperação de informações com geração de respostas por IA.

O funcionamento ocorre nas seguintes etapas:

1. **Carregamento dos documentos:** os arquivos PDF são lidos e convertidos em documentos.
2. **Divisão do conteúdo:** os textos são separados em pequenos trechos (*chunks*) para facilitar a recuperação das informações.
3. **Geração de embeddings:** os trechos são transformados em representações vetoriais utilizando Hugging Face.
4. **Armazenamento vetorial:** os embeddings são armazenados no ChromaDB.
5. **Recuperação de informações:** quando o usuário faz uma pergunta, o sistema busca os trechos mais relevantes.
6. **Geração da resposta:** o contexto recuperado é enviado ao modelo de linguagem da Groq, que elabora uma resposta baseada nos documentos.
7. **Referências:** o chatbot apresenta informações sobre os documentos e páginas utilizados como fonte.

## 📂 Estrutura do projeto

```text
chatbot-mei/
│
├── app.py
├── requirements.txt
├── .gitignore
├── .env.example
│
└── pdfs/
    ├── documento1.pdf
    └── documento2.pdf
```

## ⚙️ Como executar o projeto localmente

### 1. Clone o repositório

```bash
git clone https://github.com/SEU-USUARIO/SEU-REPOSITORIO.git
```

### 2. Entre na pasta do projeto

```bash
cd chatbot-mei
```

### 3. Crie um ambiente virtual

```bash
python -m venv venv
```

### 4. Ative o ambiente virtual

Windows (PowerShell):

```powershell
.\venv\Scripts\Activate.ps1
```

### 5. Instale as dependências

```bash
pip install -r requirements.txt
```

### 6. Configure a chave da API Groq

Crie um arquivo `.env` na raiz do projeto:

```env
GROQ_API_KEY=sua_chave_da_groq
```

A chave pode ser obtida em:

https://console.groq.com/

### 7. Adicione os documentos PDF

Coloque os documentos que servirão como base de conhecimento dentro da pasta `pdfs/`.

### 8. Execute a aplicação

```bash
streamlit run app.py
```

A aplicação será disponibilizada localmente pelo Streamlit.

## ☁️ Hospedagem

O projeto pode ser publicado gratuitamente utilizando o **Streamlit Community Cloud**.

Acesse:

https://share.streamlit.io/

Após conectar o repositório do GitHub, configure:

- Repository: repositório do projeto.
- Branch: `main`.
- Main file path: `app.py`.

Configure a variável `GROQ_API_KEY` na seção **Secrets**, utilizando o formato TOML:

```toml
GROQ_API_KEY = "sua_chave_da_groq"
```

Depois, basta realizar o deploy da aplicação.

## 🔐 Segurança

- A chave da API Groq não deve ser compartilhada publicamente.
- O arquivo `.env` deve permanecer fora do controle de versão.
- Utilize o `.gitignore` para evitar o envio de arquivos sensíveis.

## 🎯 Objetivo do projeto

Desenvolver uma solução baseada em Inteligência Artificial Generativa capaz de facilitar o acesso a informações sobre o MEI e a Receita Federal, utilizando documentos oficiais como fonte de consulta.

O projeto também tem como objetivo aplicar conhecimentos de Python, integração de APIs, processamento de documentos, bancos de dados vetoriais e desenvolvimento de aplicações com IA.

## 👨‍💻 Autor

**Lucas Carvalho de Araújo**

GitHub: https://github.com/LucasCAraujo21
