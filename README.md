# Barbearia — Backend

API REST em Go para o app de agendamento de barbearia.

## Stack

- Go
- PostgreSQL
- golang-migrate para migrations
- JWT para autenticação

## Desenvolvimento orientado a spec (SDD)

Este repositório é o **dono canônico** dos contratos de API (`plan.md` de
cada feature). O repositório mobile referencia esses planos, não o inverso.

```
.specify/
├── constitution.md              # princípios do projeto, não mudam por feature
└── features/
    └── <nome-da-feature>/
        ├── spec.md               # o que a feature faz (comportamento)
        ├── plan.md                # como: endpoints, schema, decisões técnicas
        └── tasks.md               # tarefas atômicas para implementar
```

Fluxo para uma nova feature:

1. Escrever `spec.md` — comportamento, critérios de aceitação em EARS.
2. Escrever `plan.md` — endpoints, modelo de dados, decisões técnicas.
3. Escrever `tasks.md` — lista ordenada de tarefas pequenas.
4. Implementar tarefa por tarefa.
5. Copiar `spec.md` e `plan.md` (quando envolver contrato de API) para o
   repositório mobile antes de implementar o lado mobile da feature.

## Estrutura do código

```
cmd/api/          # ponto de entrada (main.go)
internal/
  handler/        # HTTP handlers (recebem request, chamam service)
  service/        # regras de negócio
  repository/     # acesso a dados (Postgres)
  domain/         # entidades e tipos de domínio
migrations/       # migrations SQL (golang-migrate)
```

## Rodando localmente

```bash
go mod tidy
go run ./cmd/api
```

(Configuração de banco/env a definir na spec de fundação do projeto.)
