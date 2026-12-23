# Contrato do time de agentes neste projeto

> Lido por todos os agentes do plugin `dev-team` antes de agir. Mantenha curto e factual. Regra que não está aqui, o agente não conhece.
> Contexto completo: `AGENTS.md`. NewChainSafe = fork do Vaultwarden (Rust/Rocket/Diesel), cofre de senhas interno da Nova Corrente.

## Repositório e fluxo
- Repositório (`gh --repo`): `beliciobcardoso/vaultwarden` (sempre passar `--repo`; nunca abrir PR no upstream `dani-garcia/vaultwarden`)
- Branch base dos PRs: `developer`
- Branch de produção (nunca tocar): `main` (espelho do upstream)
- Nome de branch: `<tipo>/<ID>-<slug>` a partir de `developer` (ex.: `feat/POC-08-permission-granularity`, `fix/BUG-01-sso-redirect-loop`)
- Commits/PRs: idioma `pt`, formato `tipo(ID): descrição`; linha de atribuição exigida: `nenhuma` (não adicionar `Co-Authored-By` nem "Generated with")
- **Autonomia:** commit, push da branch de tarefa, PR para `developer`, merge e limpeza da branch não precisam de ordem, desde que `qa`/`judge` e os gates locais tenham aprovado. Exigem ordem explícita: `main`, `--force`, upstream, deploy, env/DNS, apagar dados ou volumes.
- **CI:** em 2026-12-23 o fork não listava nenhum workflow no GitHub Actions; não esperar checks que não existem. Os gates locais são obrigatórios antes do merge.

## Documentos
- Backlog: `docs/backlog.md` (tabelas `| ID | Tarefa | Prioridade | Status |`; status `todo` · `doing` · `blocked` · `done`; prioridade `P0`–`P3`)
- PRDs: `docs/prds/<ID>-<slug>.md` (estrutura em `docs/prds/README.md`). Sem PRD, criar antes de codar
- Pendências/impedimentos: `docs/PENDENCIAS.md` (seção `## Impedimentos da sprint`)
- Sprints: `docs/sprints/`
- ADRs: `docs/adr/`
- Glossário: `docs/GLOSSARIO.md`

## Comandos (rodar a partir da raiz)
Cargo exige ao menos uma feature de banco.
- Lint: `cargo fmt --all -- --check` e `cargo clippy --features postgresql,enable_mimalloc -- -D warnings`
- Typecheck: `cargo check --features postgresql`
- Testes: `cargo test --features sqlite` (e `--features postgresql`)
- Mudança de schema: compilar separadamente com `sqlite`, `mysql` e `postgresql`
- Outros gates: build `docker compose build vaultwarden`; e2e `cd playwright && npx playwright test` (antes: `npm ci`, `.env` a partir de `.env.template`); spellcheck `typos` (typos-cli 1.50.0; docs em português excluídos em `.typos.toml`)
- Migration: arquivos em `migrations/{sqlite,mysql,postgresql}/`, aplicados no startup | Setup de fila/infra extra: nenhum

## Ambiente local
- Como saber que está no ar: `docker compose ps`; `curl -sf http://localhost:8080/alive` (porta: `VAULTWARDEN_PORT`); MailDev em `http://localhost:1080`
- Infra (só o usuário sobe/derruba): `postgres`, `maildev`, túnel ngrok, registro da aplicação no Azure AD
- Apps que o orquestrador **pode** reiniciar na sprint: apenas o serviço `vaultwarden` (`docker compose up -d --build --no-deps vaultwarden`). Nunca `down -v` nem apagar volumes
- Quando reiniciar: mudou `src/`, `migrations/`, `Cargo.*`, `docker/`, `compose.yaml` ou `.env`
- Contas de teste: definidas pelo usuário (tenant de teste do Azure AD); segredos só no `.env` local, nunca no chat nem em commit

## Áreas de código (donos)
- `fe-dev`: `src/static/templates/` (e-mails e admin), `src/static/scripts/` (só os scripts do projeto, não as libs de terceiros), `src/static/images/`
- `be-dev`: `src/**/*.rs`, `migrations/`, `macros/`, `Cargo.toml`, `build.rs`
- Testes (`qa`): `playwright/tests/` e testes Rust
- Fora do alcance dos devs: `.github/`, `.env`, `docs/overview.md`, `docs/market-analysis.md`, `LICENSE.txt`
- `docker/`: editar só `docker/Dockerfile.j2` e renderizar (`cd docker && make`); nunca editar à mão os Dockerfiles gerados
- O web vault é um bundle pré-compilado do upstream: não há código-fonte dele neste repositório

## Deploy
- Plataforma e ambiente de homologação: **não existem**. A validação é só local (Docker Compose). O `devops` não faz deploy
- Como verificar: stack local (ver "Ambiente local")
- Proibido sem o usuário: produção, mudança de env, DNS, `--force`. Restrição-mestra: nenhum deploy em produção até a PoC ser concluída e validada localmente

## Regras do projeto (judge e enforcer cobram)
1. **Cripto E2E:** o conteúdo do cofre é cifrado no cliente. Nunca criar caminho de decifragem ou acesso a texto plano no servidor.
2. **Autorização:** escopo por usuário/organização/coleção/grupo é verificado em `src/db/models/` e nos guards de `src/auth.rs`; toda rota nova precisa de guard. Segredos nunca versionados. Fetch de saída usa `src/http_client.rs` (proteção SSRF). Nunca ativar `SSO_ONLY` (BUG-01).
3. **Banco:** toda mudança de schema nas três árvores de migration em sincronia. Novo toggle vai em `src/config.rs` e `.env.template`.
4. **AGPL v3 e marca:** não relicenciar, preservar copyright upstream, não usar o nome ou logotipo "Bitwarden" em UI, e-mails ou docs do produto (usar "NewChainSafe" ou "Vaultwarden").
5. **Fork e documentação:** mudanças pequenas e isoladas para facilitar merge do upstream; nada específico da Nova Corrente em contribuição upstream. Ao concluir: marcar critérios `[x]` no PRD e atualizar status no `docs/backlog.md`. Escopo fora do PRD exige atualizar o PRD antes.

## Perfis e permissões
Modelo do Vaultwarden: usuário → organização (Owner, Admin, Manager, User) → coleções, acessadas direto ou via grupos, com flags de somente leitura, ocultar senhas e gerenciar. `/admin` é protegido por `ADMIN_TOKEN`. Login por Azure AD OIDC (SSO padrão), restrito ao domínio corporativo. Organizações isolam os dados entre si; conferir os tipos exatos em `src/db/models/` antes de alterar.
