# Torque

Sistema web de ordens de serviço para oficinas mecânicas de pequeno porte (até 5 mecânicos): cadastro de clientes e veículos, abertura de OS, orçamento com aprovação do cliente, quadro de acompanhamento por status e histórico de manutenção por placa.

Projeto da disciplina **Projeto Integrador - EAD** (Análise e Desenvolvimento de Sistemas).
Autor: Gabriel Medeiros de Mendonça.

**Aplicação implantada:** https://torque-l0mt.onrender.com (Swagger da API em `/api/docs`).
O plano gratuito do Render coloca o serviço para dormir após cerca de 15 minutos sem acesso; o primeiro acesso depois disso leva de 30 a 60 segundos.

| Documento | Conteúdo |
| --- | --- |
| [Manual_do_Usuário.pdf](Manual_do_Usuário.pdf) | Perfis, telas e fluxos de uso, do balcão à entrega |
| [Relatório_de_Utilização_de_IA.pdf](Relatório_de_Utilização_de_IA.pdf) | Ferramentas de IA usadas, contribuições, defeitos, limitações e intervenções humanas |
| [TestCasePlan.md](TestCasePlan.md) | Plano de testes, 68 casos, execuções e defeitos D01–D13 |

## Sumário

1. [Telas](#telas)
2. [Tecnologias e arquitetura](#tecnologias-e-arquitetura)
3. [Instalação (desenvolvimento)](#instalação-desenvolvimento)
4. [Configuração](#configuração)
5. [Execução](#execução)
6. [Testes](#testes)
7. [Implantação (Render + Neon)](#implantação-render--neon)
8. [Manutenção](#manutenção)
9. [Limitações conhecidas](#limitações-conhecidas)

## Telas

Visual "Grafite e Lima" (protótipos em `docs/prototipos/grafite-e-lima/`). Prints tirados do sistema rodando com os dados fictícios do perfil `demo`.

**Quadro de OS:** resumo do dia e colunas por status. Os cartões podem ser arrastados entre colunas, e o sistema só aceita os movimentos permitidos pelas regras de negócio.

![Quadro de OS](docs/prints/quadro.png)

**Ordem de serviço:** orçamento com serviços e peças do catálogo, resumo com desconto, ações conforme o status e o perfil, mecânico responsável e histórico.

![Ordem de serviço](docs/prints/ordem-de-servico.png)

| Login | Clientes |
| --- | --- |
| ![Login](docs/prints/login.png) | ![Clientes](docs/prints/clientes.png) |
| **Novo cliente (diálogo)** | **Painel do mês** |
| ![Novo cliente](docs/prints/novo-cliente.png) | ![Painel do mês](docs/prints/painel.png) |

**No celular:** o menu lateral vira gaveta, e o quadro rola de lado dentro da área das colunas.

| Quadro | Menu | Ordem de serviço |
| --- | --- | --- |
| ![Quadro no celular](docs/prints/celular-quadro.png) | ![Menu no celular](docs/prints/celular-menu.png) | ![OS no celular](docs/prints/celular-os.png) |

## Tecnologias e arquitetura

| Camada | Tecnologia |
| --- | --- |
| Backend | Java 21, Spring Boot 3.5 (Web, Data JPA, Validation, Security), JWT (jjwt), OpenPDF, springdoc-openapi |
| Banco de dados | PostgreSQL 16, migrações com Flyway |
| Frontend | Angular 18 (componentes standalone), Angular Material, RxJS |
| Testes | JUnit 5, Mockito, Testcontainers; Jasmine/Karma |
| Implantação | Docker (imagem única), Render (aplicação), Neon (PostgreSQL) |

**Monólito modular.** A API é organizada por funcionalidade em `br.com.torque`:

| Módulo | Conteúdo |
| --- | --- |
| `auth` | login, JWT, usuários e perfis (ADMINISTRADOR, ATENDENTE, MECANICO) |
| `clientes` | clientes e veículos |
| `catalogo` | serviços e peças |
| `ordens` | ordem de serviço, orçamento versionado, itens, histórico de status |
| `relatorios` | painel do mês (somente leitura) |
| `shared` | configuração, tratamento de erros, validadores de CPF/CNPJ e placa, carga demo, frontend |

Em cada módulo: `Controller` (HTTP e validação dos DTOs) → `Service` (caso de uso e transação) → entidades (regras de negócio, testáveis sem banco) → `Repository`. As regras RN01–RN10 (status, desconto, versões de orçamento) ficam nas entidades, e a tabela de transições de status existe em um único lugar (`StatusOS`).

**Imagem única.** Em produção, o `Dockerfile` compila o Angular e copia o resultado para `static/` da API. O Spring Boot serve o frontend e a API na mesma origem (`/api`), sem CORS. Rotas do Angular (`/quadro`, `/ordens/17`) recebem o `index.html` (`shared.web.FrontendConfig`).

```
torque/
├── Dockerfile                 # imagem única: Angular + API
├── render.yaml                # blueprint do Render
├── docker-compose.yml         # banco de dados e, opcionalmente, a aplicação
├── .github/workflows/ci.yml   # build e testes a cada pull request
├── docs/                      # protótipos, prints, evidências e roteiro de testes manuais
├── scripts/                   # testes manuais e medição de desempenho (CT53–CT57)
├── torque-api/                # API REST (Spring Boot)
│   └── src/main/resources/db/migration   # migrações Flyway
└── torque-web/                # frontend (Angular)
```

## Instalação (desenvolvimento)

Pré-requisitos:

| Ferramenta | Versão | Observação |
| --- | --- | --- |
| Java (JDK) | 21 ou superior | o Maven não precisa estar instalado: use o wrapper `mvnw` |
| Node.js | 20 ou superior | com npm |
| PostgreSQL | 16 ou superior | via Docker (`docker compose up -d db`) ou instalado na máquina |
| Git | qualquer | |

```bash
git clone https://github.com/gabriel-afd/torque.git
cd torque

# Dependências do frontend
cd torque-web && npm install && cd ..
```

**Banco de dados.** Com Docker:

```bash
docker compose up -d db     # PostgreSQL 16 em localhost:5432, banco/usuário/senha "torque"
```

Sem Docker, crie no PostgreSQL local um banco `torque` com um usuário `torque` (ou informe outro em `DB_USER`/`DB_PASSWORD`). As tabelas são criadas pelo Flyway na primeira subida da API.

## Configuração

Toda configuração sensível vem de variáveis de ambiente; nada de segredo fica no código.

| Variável | Uso | Padrão em desenvolvimento |
| --- | --- | --- |
| `DB_URL` | URL JDBC do PostgreSQL | `jdbc:postgresql://localhost:5432/torque` |
| `DB_USER` | usuário do banco | `torque` |
| `DB_PASSWORD` | senha do banco | `torque` |
| `JWT_SECRET` | chave de assinatura do JWT. **Obrigatória**, mínimo 32 bytes; a API não sobe sem ela | — |
| `JWT_EXPIRACAO_HORAS` | validade do token | `8` |
| `ADMIN_EMAIL` | e-mail do primeiro administrador (criado só se não houver nenhum usuário) | — |
| `ADMIN_SENHA` | senha do primeiro administrador (mínimo 8 caracteres) | — |
| `OFICINA_NOME` | nome impresso no PDF e na mensagem do WhatsApp | `Oficina Torque` |
| `SPRING_PROFILES_ACTIVE` | `demo` carrega dados fictícios num banco sem clientes | — |
| `TORQUE_DEMO_SENHA` | senha dos usuários do perfil `demo` | `demo12345` |
| `PORT` | porta HTTP (informada pela plataforma de deploy) | `8080` |

Depois que o administrador existir, `ADMIN_EMAIL` e `ADMIN_SENHA` podem ser removidas: nada é recriado se já houver usuários.

## Execução

```bash
# 1. Variáveis (bash; no Windows use Git Bash ou defina no IntelliJ em Run > Edit Configurations)
export JWT_SECRET="uma-chave-local-com-pelo-menos-32-bytes"
export ADMIN_EMAIL="admin@oficina.local"
export ADMIN_SENHA="troque-esta-senha"

# 2. API em http://localhost:8080 (Swagger em http://localhost:8080/api/docs)
cd torque-api
./mvnw spring-boot:run          # Windows: mvnw.cmd spring-boot:run

# 3. Frontend em http://localhost:4200 (/api é redirecionado para :8080 via proxy.conf.json)
cd torque-web
npm start
```

No log aparece `Administrador inicial criado: admin@...`. Abra http://localhost:4200, entre com esse e-mail e senha e cadastre os demais usuários em **Usuários**.

### Dados de demonstração (perfil `demo`)

Para teste manual e apresentação, o perfil `demo` carrega dados fictícios **num banco sem clientes**: 1 atendente, 2 mecânicos, catálogo, 10 clientes, 15 veículos e 17 OS em todos os status (com histórico e uma OS com orçamento na versão 2). Se não houver administrador, cria `admin.demo@oficina.teste`.

```bash
export SPRING_PROFILES_ACTIVE=demo   # além de JWT_SECRET e das variáveis do banco
cd torque-api && ./mvnw spring-boot:run
```

| Usuário | Perfil | Senha |
| --- | --- | --- |
| ana.demo@oficina.teste | Atendente | `demo12345` (ou `TORQUE_DEMO_SENHA`) |
| raimundo.demo@oficina.teste, tiago.demo@oficina.teste | Mecânico | idem |
| admin.demo@oficina.teste (só se não houver admin) | Administrador | idem |

Nunca ative o perfil `demo` numa oficina real.

### Imagem de produção localmente (com Docker)

```bash
JWT_SECRET="uma-chave-local-com-pelo-menos-32-bytes" ADMIN_EMAIL="admin@oficina.local" ADMIN_SENHA="troque-esta-senha" \
  docker compose up -d --build      # http://localhost:8080 (frontend e API)
```

## Testes

```bash
# API: unitários e de integração (Testcontainers sobe um PostgreSQL 16; o Docker precisa estar rodando)
cd torque-api && ./mvnw -B verify
# cobertura: torque-api/target/site/jacoco/index.html

# Sem Docker: aponte os testes de integração para um PostgreSQL DESCARTÁVEL (os dados são apagados a cada teste)
TORQUE_TEST_DB_URL=jdbc:postgresql://localhost:55432/torque_teste TORQUE_TEST_DB_USER=torque ./mvnw -B verify

# Frontend
cd torque-web && npm run build && npm test -- --watch=false --browsers=ChromeHeadless
```

Situação na entrega final: **388 testes na API e 196 no frontend, 0 falhas**; 68 casos no `TestCasePlan.md`; cobertura da API 96,4% das linhas (pacote `ordens` 97,6%) e do frontend 89,5%. Os testes manuais (fluxo completo, celular em 360 px, desempenho com 10 mil OS) têm roteiro em `docs/roteiro-testes-manuais.md` e scripts em `scripts/`.

## Implantação (Render + Neon)

Ambiente atual: aplicação no **Render** (Web Service Free, região Virginia) e banco no **Neon** (PostgreSQL Free, AWS us-east-1). Custo zero.

**1. Banco no [Neon](https://neon.tech)**

1. Crie o projeto na região **AWS US East (N. Virginia)**.
2. Em *Connect*, copie a connection string **direta** (sem pooling), por exemplo
   `postgresql://usuario:senha@ep-xxxx.us-east-1.aws.neon.tech/neondb?sslmode=require`.
3. Separe as partes para a API:
   - `DB_URL` = `jdbc:postgresql://ep-xxxx.us-east-1.aws.neon.tech/neondb?sslmode=require`
   - `DB_USER` = `usuario`
   - `DB_PASSWORD` = `senha`

**2. Aplicação no [Render](https://render.com)**

1. *New → Blueprint* e escolha este repositório. O Render lê o `render.yaml`.
2. Preencha `DB_URL`, `DB_USER`, `DB_PASSWORD`, `ADMIN_EMAIL`, `ADMIN_SENHA` e `TORQUE_DEMO_SENHA`. O `JWT_SECRET` é gerado pelo Render.
3. *Apply*. O build leva alguns minutos e o Flyway cria as tabelas na primeira subida.
4. Confira: a URL do serviço abre a tela de login; `/api/docs` abre o Swagger; o login do administrador leva ao quadro.

**Carga inicial:** o blueprint ativa o perfil `demo`, então a primeira subida preenche o banco com dados fictícios. A carga só roda com o banco sem clientes; reinícios e novos deploys não duplicam nada. Como a URL é pública, `TORQUE_DEMO_SENHA` deve ser uma senha própria, nunca a padrão. Para começar com o banco vazio, remova `SPRING_PROFILES_ACTIVE` antes do primeiro deploy.

## Manutenção

**Publicar uma nova versão.** Todo merge na `main` dispara um novo deploy no Render (`autoDeploy: true`). Fluxo: branch `feature/NN-descricao` → commits pequenos (Conventional Commits) → testes verdes → pull request → revisão → merge. Para voltar a uma versão anterior, use *Rollback* no painel do Render (Events) ou reverta o commit na `main`.

**Alterar o banco.** Crie uma nova migração em `torque-api/src/main/resources/db/migration` (`V2__descricao.sql`, `V3__…`). Nunca edite uma migração já aplicada: o Flyway recusa a subida se o checksum mudar. Como a API usa `ddl-auto: validate`, as entidades JPA precisam bater com o schema, e um descompasso derruba a subida (o deploy antigo continua no ar).

**Usuários e senhas.** O administrador cadastra, edita e desativa usuários na tela **Usuários**. Se o único administrador perder a senha, gere o hash BCrypt de uma senha nova e atualize a linha na tabela `usuario` pelo SQL Editor do Neon.

**Segredos.** Para trocar o `JWT_SECRET`, altere a variável no Render (Environment) e salve; o serviço reinicia e todos os usuários precisam entrar de novo. Senhas do banco são trocadas no Neon e depois em `DB_PASSWORD`.

**Backup.** O plano gratuito do Neon guarda histórico para restauração por um período curto (*Restore* / branches do banco). Para uma cópia própria: `pg_dump "postgresql://usuario:senha@host/neondb?sslmode=require" > torque-AAAA-MM-DD.sql`.

**Logs e saúde.** Logs da aplicação em *Logs* no painel do Render. O health check usa `/index.html`. Erros 500 não expõem stack trace ao usuário; a causa fica só no log.

**Dependências.** Atualize Spring Boot, Angular e bibliotecas pelo menos a cada semestre (`./mvnw versions:display-dependency-updates`, `npm outdated`), rodando a suíte completa antes do merge. A auditoria de segurança da fase de desenvolvimento está em `docs/auditoria-backend.md`.

**Problemas comuns**

| Sintoma | Causa provável | O que fazer |
| --- | --- | --- |
| API não sobe: "JWT_SECRET" | variável ausente ou com menos de 32 bytes | definir a variável |
| Erro 3D000 (database does not exist) | banco `torque` não criado | criar o banco no PostgreSQL |
| Flyway: checksum mismatch | migração já aplicada foi editada | desfazer a edição e criar uma nova migração |
| Primeiro acesso demora ~1 min | serviço gratuito "dormindo" | aguardar; é limite do plano Free |
| Testes de integração falham sem Docker | Testcontainers precisa do Docker | usar `TORQUE_TEST_DB_URL` com banco descartável |

## Limitações conhecidas

- Plano gratuito: o serviço dorme após inatividade e tem 512 MB de RAM (heap limitado no `Dockerfile`; uso medido de ~330 MB).
- O WhatsApp é integrado por link (`wa.me`) com o resumo do orçamento, não pela API oficial.
- Fora do escopo do MVP: nota fiscal, controle de estoque e agendamento.
- A CI do GitHub Actions está configurada, mas não executou durante o projeto por bloqueio de cobrança da conta; todos os testes foram rodados localmente com PostgreSQL real e registrados no `TestCasePlan.md`.

## Padrões

- Branch `main` protegida; uma branch por item do backlog (`feature/07-abertura-os`), merge por pull request.
- Commits no padrão Conventional Commits (`feat:`, `fix:`, `test:`, `docs:`, `refactor:`), em português.
- Erros da API no formato `{ "status", "erro", "mensagem", "campos" }` (400, 401, 403, 404, 409, 422).
