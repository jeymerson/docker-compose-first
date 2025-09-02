# 🚀 Projeto Docker Compose - Servidor Apache

Este projeto é uma demonstração simples de como utilizar **Docker Compose** para subir um servidor **Apache (httpd)** com uma página HTML personalizada.

## 📂 Estrutura do Projeto

compose-apache/

│── docker-compose.yml # Definição do serviço Apache

│── html/ # Pasta com arquivos da aplicação

│ └── index.html # Página inicial de apresentação

└── README.md # Documentação do projeto

less
Copiar código

## ⚙️ Pré-requisitos

Antes de começar, certifique-se de ter instalado em sua máquina:

- [Docker](https://docs.docker.com/get-docker/)  
- [Docker Compose](https://docs.docker.com/compose/install/)  

Verifique as versões instaladas:

```bash
docker --version
docker compose version

▶️ Como executar o projeto

Clone este repositório ou copie os arquivos para sua máquina:

bash
Copiar código
git clone https://github.com/seu-usuario/compose-apache.git
cd compose-apache
Suba os containers com:

bash
Copiar código
docker compose up -d
Acesse no 

👉 http://localhost:8080

Você verá a página de apresentação criada no arquivo html/index.html.

Para parar os containers:

bash
Copiar código
docker compose down
📝 Arquivo docker-compose.yml
yaml
Copiar código
version: "3.8"

services:
  web:
    image: httpd:latest
    container_name: apache-server
    ports:
      - "8080:80"
    volumes:
      - ./html:/usr/local/apache2/htdocs
🎨 Página HTML de exemplo
O arquivo html/index.html contém uma página de apresentação estilizada com CSS, servida pelo Apache dentro do container.


(adicione um print da sua página aqui depois)

📚 Referências
Documentação oficial do Docker

Documentação oficial do Docker Compose

Imagem oficial do Apache (httpd)

✍️ Autor: JeySilver
📅 Projeto criado para fins de estudo com Docker Compose
