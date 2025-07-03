# Guia para Ambiente e Execução Local

O projeto **Level 1** contém dois repositórios principais, portanto precisam ser executados em conjunto para o funcionamento local, sendo eles o Backend (API Flask) e Frontend (Streamlit) e podem ser encontrados no README deste repositório [Level-1](https://github.com/Marcos-gjr/Level-1.git).

##  Pré-requisitos

Antes da execução de fato, garanta que você tenha os seguintes softwares instalados:
* **Python**: Versão 3.11 ou superior.
* **pip**: Gerenciador de pacotes do Python.
* As pastas do projeto `backend-level-1` e `frontend-level-1` disponíveis localmente.

> **Observações:** O processo de execução será feito em conjunto do front e backend, utilizando dois servidores simultaneamente. Por isso, precisará utilizar **dois terminais** abertos ao mesmo tempo.

> **Recomendação:** Para maior facilidade na execução dos repositórios, pode baixar ambos para uma mesma pasta em comum, preferencialmente na **raiz** do disco **C:** para maior facilidade de acesso.

---

## Passo 0: Clonar os Repositórios

1.  **No Windows use o Prompt de Comando ou o PowerShell, caso for macOS ou Linux, pode usar o terminal padrão e execute os comandos:**
2.  **Para clonar o repositório do backend:**
    ```bash
    git clone https://github.com/Marcos-gjr/backend-level-1.git
    ```
3.  **Para clonar o repositório do frontend:**
    ```bash
    git clone https://github.com/Marcos-gjr/frontend-level-1.git
    ```

Ao final desses comandos, você terá as duas pastas (`backend-level-1` e `frontend-level-1`) prontas localmente para iniciar o **Passo 1**.

##  Passo 1: Configurar e Rodar o Backend (API)

Abra o **primeiro terminal** para configurar o servidor da API.

1.  **Navegue até a pasta do backend:**
    ```bash
    cd repositorio-clonado-backend-level-1
    ```

2.  **Crie e ative um ambiente virtual (`venv`):**
    * Isso cria um ambiente isolado para as dependências do projeto, evitando conflitos.

    *No macOS ou Linux:*
    ```bash
    python3 -m venv venv
    source venv/bin/activate
    ```
    *No Windows:*
    ```bash
    python -m venv venv
    .\venv\Scripts\activate
    ```

3.  **Instale as dependências:**
    * Este comando instalará todas as bibliotecas necessárias para o Backend, listadas no arquivo `requirements.txt`.
    ```bash
    pip install -r requirements.txt
    ```

4.  **Crie o arquivo de variáveis de ambiente (`.env`):**
    * Na pasta raiz do backend (`backend-level-1`), crie um arquivo chamado `.env`.
    * Adicione sua chave da API a este arquivo (no caso do projeto Level 1, a API utilizada é a da OpenAI).

    _Conteúdo do arquivo `.env`:_
    ```env
    OPENAI_API="sua-chave"
    ```

5.  **Inicie o servidor do backend:**
    * Este comando executará o script `app.py`, que iniciará a API Flask na porta padrão `8001`.
    ```bash
    python app.py
    ```
**Com o backend já no ar, mantenha o terminal aberto e rodando e siga ao Passo 2.**

> **Nota:** Caso queira utilizar outra API, altere também as informações contidas nas variáveis CHUNK_MODEL, EMBED_MODEL e CHAT_MODEL em `app.py`
para definir o modelo exato que deseja utilizar.

---

##  Passo 2: Configurar e Rodar o Frontend (Streamlit)

Abra um **segundo terminal** para a interface do usuário.

1.  **Navegue até a pasta do frontend:**
    ```bash
    cd repositorio-clonado-frontend-level-1
    ```

2.  **Crie e ative um ambiente virtual (`venv`):**

    *No macOS ou Linux:*
    ```bash
    python3 -m venv venv
    source venv/bin/activate
    ```
    *No Windows:*
    ```bash
    python -m venv venv
    .\venv\Scripts\activate
    ```

3.  **Instale as dependências:**
    * Este comando instalará todas as bibliotecas necessárias para o Frontend, listadas no arquivo `requirements.txt`.
    ```bash
    pip install -r requirements.txt
    ```

4.  **Crie o arquivo de variáveis de ambiente (`.env`):**
    * Na pasta raiz do frontend, crie um arquivo chamado `.env` e adicione a ele a URL do **Backend local**.

    _Conteúdo do arquivo `.env`:_
    ```env
    BASE_AWS_URL="http://127.0.0.1:8001"
    ```

5.  **Inicie a aplicação do frontend:**
    * O Streamlit iniciará um servidor web e abrirá ele no seu navegador padrão automaticamente (caso não, também fornecerá um link para acesso no próprio prompt).
    ```bash
    streamlit run app.py
    ```

---


**Com essas etapas, Level 1 já estará pronto para seu uso local.**