# 🏥 Fila de Atendimento — API REST

API REST para gerenciamento de fila de atendimento clínico, desenvolvida em Node.js e Express. Projeto acadêmico de DevOps (PBL — Caso 4 / Meta 1), com cadastro e priorização de pacientes, controle de status de atendimento e empacotamento em Docker.

## Sobre o projeto

O sistema simula a fila de atendimento de uma unidade de saúde: cada paciente é cadastrado com seus dados e nível de prioridade, entra na fila e tem seu status acompanhado até o atendimento ser finalizado. O tempo de espera de cada paciente é calculado automaticamente a partir do horário de cadastro.

Este repositório contém apenas o **backend** (API REST), desenvolvido por mim de forma independente (banco de dados, regras de validação e testes), com integração de Docker feita em parceria com [Guilherme França Fernandes](https://github.com/GuilFranca). O **front-end** do projeto foi desenvolvido por ele em um repositório separado: [SistemaTriagemFront-IESB](https://github.com/GuilFranca/SistemaTriagemFront-IESB) (React + TypeScript + Vite, consumindo esta API).

## Funcionalidades

- Cadastro de pacientes (nome, gênero, idade, CPF/RG, prioridade e queixa principal)
- Listagem da fila com cálculo automático do tempo de espera
- Atualização do status do atendimento (`aguardando` → `em_atendimento` → `finalizado`)
- Remoção de pacientes da fila
- Endpoint de health check para monitoramento

## Endpoints

| Método | Rota | Descrição |
|---|---|---|
| GET | `/health` | Verifica se a API está no ar |
| GET | `/pacientes` | Lista todos os pacientes da fila |
| POST | `/pacientes` | Cadastra um novo paciente |
| PUT | `/pacientes/:id/status` | Atualiza o status de um paciente |
| DELETE | `/pacientes/:id` | Remove um paciente da fila |

**Valores aceitos:**
- `prioridade`: `emergencia`, `urgente`, `pouco_urgente`, `nao_urgente`
- `status`: `aguardando`, `em_atendimento`, `finalizado`
- `genero`: `masculino`, `feminino`, `outro`

## Tecnologias

- Node.js + Express
- SQLite (`@libsql/client` / `sqlite3`)
- Docker (com healthcheck configurado no próprio Dockerfile)
- Testes automatizados com o test runner nativo do Node.js (`node --test`)

## Como rodar localmente

```bash
cd backend
npm install
cp .env.example .env
npm run dev
```

A API fica disponível em `http://localhost:3000`.

## Como rodar com Docker

```bash
cd backend
docker build -t fila-de-atendimento .
docker run -p 3000:3000 fila-de-atendimento
```

## Testes

```bash
cd backend
npm test
```

Cobrem os cinco endpoints da API: health check, criação, listagem, atualização de status e remoção de pacientes (incluindo validação de dados inválidos e casos de erro).

## Equipe

- **Ana Carolina Rosendo** — Backend / API REST (este repositório)
- **Guilherme França Fernandes** — [Front-end](https://github.com/GuilFranca/SistemaTriagemFront-IESB) / integração com Docker
