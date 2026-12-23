# INF-09 — Time de agentes autônomo

## Contexto
Backlog INF-09. O plugin `dev-team` precisa de um contrato no repositório para trabalhar.

## Problema
As regras exigiam ordem explícita para commit, push e PR, o que interrompia a sprint. O `typos` não estava instalado e apontava textos em português como erro.

## Objetivo
Permitir que o time entregue tarefas até `developer` sem intervenção, com gates locais.

## Escopo
- Dentro: `.claude/dev-team.md`, documentos usados pela sprint, regras 1 e 2 do `AGENTS.md`, `.typos.toml`.
- Fora: `main`, upstream, deploy, habilitar GitHub Actions no fork.

## Critérios de aceitação
- [x] Contrato do time preenchido
- [x] Commit, push, PR e merge em `developer` autorizados nas regras
- [x] `typos` 1.50.0 instalado localmente e sem apontamentos

## Dependências
Nenhuma.

## Riscos & mitigações
- Sem workflows ativos no fork, nada valida o PR no GitHub: gates locais obrigatórios antes do merge.

## Referências
- [Contrato do time](../../.claude/dev-team.md)
