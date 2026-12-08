# Finance 2.0 — Backend API

**User management REST API | NestJS · TypeScript · MongoDB**

Backend experimental para o projeto Finance 2.0, com módulo de gerenciamento de usuários e persistência em MongoDB. O repositório demonstra a organização de uma API REST em controllers, services, DTOs e modelos Mongoose.

## Tecnologias

- Node.js e NestJS 11
- TypeScript
- MongoDB e Mongoose
- NestJS Config
- class-validator e class-transformer
- Jest e Supertest (estrutura e scripts de teste)

## Arquitetura

```text
HTTP client → Users Controller → User Service → Mongoose model → MongoDB
                   ↕ DTOs
              ConfigService → MONGODB_URI
```

## Endpoints disponíveis

| Método | Rota | Responsabilidade |
| --- | --- | --- |
| POST | `/users` | Criação |
| GET | `/users` | Listagem |
| GET | `/users/:id` | Consulta por ID |
| PUT | `/users/:id` | Atualização |
| DELETE | `/users/:id` | Exclusão |

## Execução local

```bash
git clone https://github.com/ivanbs14/Finance-api2.0.git
cd Finance-api2.0
npm ci
```

Crie um arquivo `.env` local com uma conexão MongoDB **de desenvolvimento**:

```env
MONGODB_URI=mongodb://localhost:27017/finance_dev
```

```bash
npm run start:dev
```

API disponível em http://localhost:3000.

Não versione credenciais reais. Use apenas dados de teste.

## Scripts de qualidade

```bash
npm run build
npm test
npm run test:e2e
npm run test:cov
```

Os comandos estão definidos no projeto; a execução dos testes necessita de um ambiente configurado.

## Escopo e limitações

Este é um protótipo de backend, não uma aplicação financeira completa ou pronta para produção. O módulo atual oferece CRUD de usuários; autenticação, autorização, proteção de senhas e validação global de entradas precisam ser revisadas antes de qualquer uso com dados reais.

## Author

[Ivan Barbosa — Full Stack Software Engineer](https://github.com/ivanbs14) · [LinkedIn](https://www.linkedin.com/in/ivanbarbosa2/)
