# AuthKnex — API de Gerenciamento de Usuários

![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)
![Knex.js](https://img.shields.io/badge/Knex.js-D26B38?style=for-the-badge&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)

> API simples para **gerenciamento de usuários** com Node.js, Express e Knex.js: CRUD completo e senhas criptografadas com bcrypt, persistidas em MySQL. **Projeto de estudo/protótipo** — ideal para aprender autenticação básica e uso do Knex com MySQL.

## Sobre o projeto

O **AuthKnex** expõe uma API REST para criar, buscar, atualizar e excluir usuários. As senhas são criptografadas com **bcrypt** antes de serem salvas, e o acesso ao banco é feito com o query builder **Knex.js**.

> **O que este projeto não tem:** não há autenticação por token JWT, nem TypeScript, nem Clean Architecture — o código é JavaScript puro, organizado em camadas simples (`controllers`, `models`, `routes` e `database`). Não confunda com outros projetos de autenticação do autor.

## Rotas da API

Base: `http://localhost:3000`

| Método | Rota | Descrição |
| --- | --- | --- |
| `GET` | `/` | Página inicial (mensagem simples) |
| `POST` | `/user` | Cria um novo usuário |
| `GET` | `/user/:email` | Retorna um usuário pelo e-mail |
| `GET` | `/user/id/:id` | Retorna um usuário pelo ID |
| `GET` | `/users` | Retorna todos os usuários |
| `PUT` | `/user/:id` | Atualiza um usuário pelo ID |
| `PUT` | `/user/edit` | Edita um usuário (ID no corpo da requisição) |
| `DELETE` | `/user/delete/:id` | Exclui um usuário pelo ID |

### Criar um usuário

```bash
curl -X POST http://localhost:3000/user \
  -H "Content-Type: application/json" \
  -d '{
    "email": "usuario@example.com",
    "password": "senha123",
    "name": "Nome do Usuário",
    "role": "user"
  }'
```

Resposta:

```json
{
  "message": "User created"
}
```

### Buscar um usuário por e-mail

```bash
curl -X GET http://localhost:3000/user/usuario@example.com
```

Resposta:

```json
{
  "id": 1,
  "name": "Nome do Usuário",
  "email": "usuario@example.com",
  "role": "user"
}
```

### Atualizar um usuário

```bash
curl -X PUT http://localhost:3000/user/1 \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Novo Nome",
    "email": "novoemail@example.com",
    "role": "admin"
  }'
```

## Modelo de dados

Tabela `users`:

| Coluna | Tipo | Descrição |
| --- | --- | --- |
| `id` | INT | ID único do usuário |
| `name` | VARCHAR(255) | Nome do usuário |
| `email` | VARCHAR(255) | E-mail do usuário |
| `password` | VARCHAR(255) | Senha criptografada com bcrypt |
| `role` | VARCHAR(50) | Papel do usuário (`user`, `admin`, ...) |

## Tecnologias

| Tecnologia | Versão | Uso |
| --- | --- | --- |
| Node.js + Express | Express 4.21.2 | Servidor HTTP e rotas |
| Knex.js | 3.1.0 | Query builder para o MySQL |
| mysql2 | 3.13.0 | Driver de conexão com o MySQL |
| bcrypt | 5.1.1 | Criptografia de senhas |
| dotenv | 16.4.7 | Variáveis de ambiente (`.env`) |
| body-parser | 1.20.3 | Parse do corpo das requisições |
| nodemon | 3.1.9 (dev) | Reinício automático em desenvolvimento |

## Como rodar

### Pré-requisitos

- Node.js (versão LTS) e npm
- MySQL rodando localmente (ou acessível pela rede)

### 1. Instalação

```bash
git clone https://github.com/Benevanio/AuthKnex.git
cd AuthKnex
npm install
```

### 2. Configuração do banco de dados

Crie um arquivo `.env` na raiz do projeto:

```env
DB_HOST=localhost
DB_PORT=3306
DB_USER=seu_usuario
DB_PASSWORD=<redacted>
DB_NAME=nome_do_banco
PORT=3000
```

> Substitua os valores pelas credenciais do seu MySQL. O banco e a tabela `users` precisam existir antes de rodar a API — as colunas seguem o modelo de dados acima.

### 3. Migrações e seeds (opcional)

Para criar tabelas e dados iniciais com o Knex:

```bash
npx knex migrate:make create_users_table
npx knex seed:make 01_users
```

### 4. Execução

```bash
npm run dev   # desenvolvimento, com nodemon (index.js)
```

O servidor estará em `http://localhost:3000`. Para rodar sem o nodemon: `node index.js`.

> O `package.json` não define script de testes (`npm test` retorna erro) — não há testes automatizados neste projeto.

## Estrutura do projeto

```
AuthKnex/
├── controllers/
│   ├── UserController.js    # CRUD de usuários
│   └── homeController.js    # Rota inicial
├── database/
│   └── connection.js        # Conexão Knex com o MySQL
├── models/
│   └── UserModel.js         # Consultas à tabela users
├── routes/
│   └── routes.js            # Definição das rotas
├── index.js                 # Entrada da aplicação (Express, porta 3000)
├── package.json
└── readme.md
```

## Como contribuir

1. Faça um fork do projeto.
2. Crie uma branch para sua feature (`git checkout -b feature/nova-feature`).
3. Faça commit das mudanças (`git commit -m 'Adiciona nova feature'`).
4. Envie para a branch (`git push origin feature/nova-feature`).
5. Abra um Pull Request.

## Licença

Licença **ISC**, conforme o `package.json`. O `readme.md` original menciona um arquivo `LICENSE`, mas ele **não existe** na raiz do repositório — a licença formal não pôde ser confirmada por arquivo.

---

Autor: [Benevanio](https://github.com/Benevanio) — Repositório: [github.com/Benevanio/AuthKnex](https://github.com/Benevanio/AuthKnex)
