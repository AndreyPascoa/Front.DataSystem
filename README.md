# Gerenciador de Tarefas (front-end)

Interface web para criar, editar, excluir e filtrar tarefas por status, feita com Next.js, React e TypeScript. Nasceu como projeto de um processo seletivo.

Este repositório contém só o front-end. Ele consome uma API REST em .NET com SQL Server, que não está incluída aqui.

![Lista de tarefas com filtro por status](docs/tarefas.png)

## Funcionalidades

- Lista de tarefas com título, descrição e status
- Filtro por Pendente, Em Progresso e Concluída
- Criação e edição no mesmo formulário, dentro de um modal
- Exclusão de tarefas
- Tema claro ou escuro, conforme o sistema

## Tecnologias

- Next.js 16 (App Router) e React 19
- TypeScript
- Tailwind CSS 4
- Axios

## Como rodar

Você precisa do Node.js 20.9 ou mais recente e de uma API em `http://localhost:5121` que siga o contrato abaixo.

```bash
git clone https://github.com/AndreyPascoa/Front.DataSystem.git
cd Front.DataSystem
npm ci
npm run dev
```

Abra `http://localhost:3000`. Sem a API, a página abre, mas a lista fica vazia.

O endereço da API fica em `src/services/api.ts`. Como as chamadas saem do navegador, a API precisa liberar CORS para `http://localhost:3000`.

## Contrato da API

| Método | Rota | Uso |
|--------|------|-----|
| GET | `/api/tasks` | Lista as tarefas |
| POST | `/api/tasks` | Cria uma tarefa |
| PUT | `/api/tasks/{id}` | Atualiza uma tarefa |
| DELETE | `/api/tasks/{id}` | Exclui uma tarefa |

Corpo enviado ao criar e ao atualizar:

```json
{
  "titulo": "Revisar relatório",
  "descricao": "Conferir os totais do mês",
  "statusId": 1
}
```

| `statusId` | `status` na resposta |
|------------|----------------------|
| 1 | `Pendente` |
| 2 | `EmProgresso` |
| 3 | `Concluida` |

## Estrutura

```
src/
  app/          página principal e estilos globais
  components/   filtro, card, formulário e modal
  services/     cliente Axios e chamadas da API
  types/        tipos da tarefa
  utils/        conversão entre status e statusId
```
