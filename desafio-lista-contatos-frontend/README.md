# Lista de Contatos (Vue.js + Flask)

![Status](https://img.shields.io/badge/status-em%20desenvolvimento-yellow)

Um projeto Full Stack simples para gerenciar uma lista de contatos. O frontend é construído com Vue.js e o backend é uma API RESTful desenvolvida em Python com Flask, utilizando MongoDB como banco de dados.

## Estrutura do Projeto

Este repositório está organizado em duas pastas principais, representando uma arquitetura de monorepo:

-   `desafio-lista-contatos-frontend/`: Contém todo o código-fonte da aplicação cliente (Vue.js).
-   `desafio-lista-contatos-backend/`: Contém todo o código-fonte da API do servidor (Python/Flask).

## Tecnologias Utilizadas

#### **Backend**

-   **Python 3**: Linguagem de programação.
-   **Flask**: Micro-framework web para a criação da API.
-   **Pymongo**: Driver oficial para conectar a aplicação Python ao MongoDB.
-   **Flask-Cors**: Extensão para lidar com o compartilhamento de recursos entre origens diferentes (CORS).

#### **Frontend**

-   **Vue.js 3**: Framework progressivo para a construção da interface de usuário.
-   **Vite**: Ferramenta de build e desenvolvimento rápido para projetos frontend.
-   **Axios**: Cliente HTTP baseado em Promises para fazer requisições à API.

#### **Banco de Dados**

-   **MongoDB**: Banco de dados NoSQL orientado a documentos.

---

## Pré-requisitos

Antes de começar, você precisa ter as seguintes ferramentas instaladas em sua máquina:
* [Node.js (e npm)](https://nodejs.org/en/)
* [Python 3](https://www.python.org/downloads/)
* [MongoDB Community Server](https://www.mongodb.com/try/download/community)

---

## Instalação e Execução

Siga os passos abaixo para configurar e rodar o projeto localmente.

### 1. Backend (Servidor Flask)

Primeiro, vamos configurar e iniciar o servidor da API.

```bash
# 1. Navegue até a pasta do backend
cd desafio-lista-contatos-backend

# 2. Crie um ambiente virtual (virtualenv)
# No Windows:
python -m venv venv
# No macOS/Linux:
python3 -m venv venv

# 3. Ative o ambiente virtual
# No Windows:
.\venv\Scripts\activate
# No macOS/Linux:
source venv/bin/activate

# 4. Instale as dependências do Python a partir do arquivo requirements.txt
pip install -r requirements.txt

# 5. Execute a aplicação Flask
# (Certifique-se que o serviço do MongoDB está rodando na sua máquina)
flask run
