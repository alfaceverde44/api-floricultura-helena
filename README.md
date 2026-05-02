# API Floricultura Lar doce Lar

## Descrição d

Este projeto é uma aplicação Full-Stack desenvolvida com Node.js e Express no back-end e HTML/CSS/JavaScript no front-end.
O sistema é para uma floricultura, permitindo o gerenciamento de flores e clientes. 

---

## Tecnologias Utilizadas

Node.js, Express, HTML, CSS e JavaScript (Fetch API).

---

## Como instalar e rodar o projeto

### 1. Clonar o repositório

git clone https://github.com/alfaceverde44/api-floricultura-helena.git

### 2. Entrar na pasta do projeto

cd api-floricultura-seunome

### 3. Instalar dependências

npm install

### 4. Rodar o servidor

node index.js

ou

npm start

### 5. Acessar no navegador

http://localhost:3000

---

## Endpoints da API

### Flores

GET /flores - lista todas as flores
GET /flores/:id - busca uma flor por ID
POST /flores - cria uma nova flor
PUT /flores/:id - atualiza uma flor
DELETE /flores/:id - remove uma flor

---

### Clientes

GET /clientes - lista todos os clientes
POST /clientes - cria um novo cliente
