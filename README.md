# Project Manager API

API REST desenvolvida com Nest.js e Express para gerenciamento de projetos, tarefas e usuários, aplicando princípios de Clean Architecture e Domain-Driven Design (DDD). Foco em arquitetura, integração com banco de dados e práticas modernas do ecossistema Node.js. Este repositório foi desenvolvido como projeto do modúlo "Arquitetura de Aplicações com Node.js", do curso de Pós-graduação "Arquitetura de Software Distribuído" fornecido pela Puc Minas.

## Arquitetura

- Domain: entidades, interfaces, repositórios e casos de uso.
- Infrastructure: autenticação, banco de dados (entidades de persistência e repositórios concretos), módulos técnicos.
- Gateways: controllers HTTP, DTOs e guards.
- App (root): módulo principal e bootstrap.

## Stack técnica

- Node.js, TypeScript
- Nest.js (framework), Express (HTTP)
- SQLite (arquivo `db/sql.sqlite`)
- Jest (unit e e2e)
- ESLint

## Estrutura

- `src/domain`: entidades (`project`, `task`, `user`), interfaces e casos de uso (create/get/update).
- `src/infrastructure`: autenticação, banco de dados, entidades e repositórios.
- `src/gateways`: controllers de `auth`, `projects`, `tasks`, `users`, DTOs e `auth-guard`.
- `src/app.module.ts` e `src/main.ts`: composição e inicialização.

## Instalação

```powershell
npm install
```

## Execução

```powershell
# desenvolvimento
npm run start

# watch (hot reload)
npm run start:dev

# produção
npm run start:prod
```

A aplicação inicia na porta `PORT` ou `3000` (veja `src/main.ts`).

## Testes

```powershell
# unit
npm run test

# e2e
npm run test:e2e

# cobertura
npm run test:cov
```

## Endpoints (visão geral)

- Auth: login e proteção por `auth-guard`.
- Projects: criar, listar, buscar por id.
- Tasks: criar, listar, atualizar, buscar por id.
- Users: criar, listar, buscar por id e por email.

Veja `src/gateways/controllers/**` e `src/domain/use-cases/**` para detalhes.

## Convenções

- Casos de uso no domínio, orquestrando interfaces de repositório.
- Repositórios concretos na infraestrutura.
- Controllers e DTOs no gateway, sem regras de negócio.
- Injeção de dependências via módulos Nest.
