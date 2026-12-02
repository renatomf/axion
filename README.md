# Axion

🇧🇷 Português · [🇺🇸 English](README.en.md)

[![Core](https://github.com/renatomf/axion/actions/workflows/core.yml/badge.svg)](https://github.com/renatomf/axion/actions/workflows/core.yml)
[![Rails simulator](https://github.com/renatomf/axion/actions/workflows/rails-simulator.yml/badge.svg)](https://github.com/renatomf/axion/actions/workflows/rails-simulator.yml)
[![API contracts](https://github.com/renatomf/axion/actions/workflows/api.yml/badge.svg)](https://github.com/renatomf/axion/actions/workflows/api.yml)
[![CodeQL](https://github.com/renatomf/axion/actions/workflows/codeql.yml/badge.svg)](https://github.com/renatomf/axion/actions/workflows/codeql.yml)

### Cobrança e recebíveis API-first, sobre os trilhos de pagamento brasileiros.

O **Axion** é uma plataforma open-source de **cobrança e recebíveis** para empresas (tenants) que vendem pelo Pix: uma **API pública no estilo Stripe** (`/v1`), um **livro-razão de partidas dobradas** que é a autoridade sobre o dinheiro, **webhooks assinados** com reentrega e replay, e um **simulador dos trilhos do Bacen** (SPI/DICT) que roda em outro processo e falha de propósito. Construído como se fosse para produção: Java 25, Spring Boot 4 e Spring Modulith, com cada decisão registrada em design doc e ADR.

> [!IMPORTANT]
> **Projeto em andamento.** A fundação (fase 0) e quase toda a fase 1 (integridade financeira) estão prontas no backend; o console web, o app mobile e a demo pública ainda não existem. Este README descreve **apenas o que já está no código**. O plano completo está no [roadmap](docs/roadmap.md).

> [!NOTE]
> Projeto de demonstração. Todo dinheiro, trilho de pagamento e dado é simulado. Não é um serviço financeiro e não guarda dados reais de clientes.

## Em números

| | |
|---|---|
| **Fase atual** | Fase 1 — Integridade financeira: blocos A a G concluídos (domínio, ledger, tenancy e acesso, idempotência, simulador, cobrança e liquidação, eventos, webhooks, auditoria e notificações). Próximo: bloco H, o console |
| **Serviços** | `services/core` (monólito modular, 14 módulos) e `services/rails-simulator` (SPI/DICT simulados com API de caos) |
| **Testes** | Cerca de 1.800 métodos de teste (JUnit 5, `@ParameterizedTest` e propriedades jqwik), contra PostgreSQL e Keycloak reais via Testcontainers; suíte de injeção de falhas contra a imagem do simulador; mutation testing com PIT no ledger (limite de 90%) |
| **Banco** | PostgreSQL 17, 71 migrations Flyway, um schema e um papel de banco por módulo, Row-Level Security por tenant |
| **Decisões documentadas** | 7 design docs (visão geral, ledger, tenancy, idempotência, simulador, cobrança, eventos e webhooks), 5 ADRs, runbooks e glossário de domínio |
| **Processo** | Mais de 900 commits assinados, um item (ou fatia) do roadmap por PR, com issue, design doc antes do código e Conventional Commits |

---

## Arquitetura

### Visão geral (o que já roda)

```mermaid
flowchart LR
    subgraph TENANT["Sistemas do tenant"]
        SYS["🏢 Backend do tenant"]
    end

    subgraph STAFF["Equipe do tenant"]
        MEMBER["🧑‍💼 Membro<br/>(token OIDC)"]
    end

    subgraph AXION["Axion"]
        CORE["⚙️ <b>services/core</b><br/>Java 25 · Spring Boot 4<br/>Spring Modulith<br/>/v1 (API key) · /internal (membros)"]
        KC["🔐 Keycloak<br/>OIDC · MFA · step-up"]
        DB[("🗄️ PostgreSQL 17<br/>schema e papel por módulo<br/>RLS por tenant<br/>ledger só por inclusão")]
    end

    subgraph RAILS["Trilhos (simulados, outro processo)"]
        SIM["🏛️ <b>services/rails-simulator</b><br/>SPI · DICT · pagador<br/>API de caos"]
    end

    SYS -- "HTTPS · API key<br/>Idempotency-Key" --> CORE
    CORE -- "webhooks assinados<br/>(HMAC-SHA256)" --> SYS
    MEMBER -- "token Keycloak" --> CORE
    MEMBER -. "SSE: eventos ao vivo" .- CORE
    CORE --> DB
    KC --- MEMBER
    SIM -- "callbacks assinados<br/>(RFC 9421 · Ed25519)" --> CORE
```

O simulador roda **em outro processo de propósito**: ele representa sistemas externos (Bacen e outros bancos), e uma fronteira de rede real torna as falhas reais — timeout, resposta duplicada, fora de ordem ou perdida, indisponibilidade ([design do simulador](docs/design-docs/2026-11-21-rails-simulator.md)).

### Monólito modular com Spring Modulith

O core é um **monólito modular** ([ADR 0002](docs/adr/0002-modular-monolith.md)): cada módulo expõe uma API pública (`LedgerApi`, `BillingApi`, `WebhooksApi`…) e esconde o resto. As fronteiras são verificadas em teste pelo **Spring Modulith** e pelo **ArchUnit** (domínio puro, injeção por construtor, `Clock` injetado); uma importação proibida quebra o build.

| Módulo | Responsabilidade |
|---|---|
| **ledger** | Livro-razão de partidas dobradas: lançamentos imutáveis, saldos derivados, verificador noturno |
| **tenancy** | Organizações, tenants (ambientes `test` e `live`), membros e papéis |
| **access** | Tokens de membros (Keycloak), permissões, step-up, emissão e autenticação de API keys, rate limiting |
| **idempotency** | Cada escrita da `/v1` executada uma vez por `Idempotency-Key`; repetições respondidas com a resposta guardada |
| **billing** | Cobranças Pix (BR Code dinâmico), liquidação, pagamentos atrasados, estornos totais e parciais |
| **risk** | Decisão antes da cobrança existir: limite por valor, valor diário e quantidade por hora |
| **rails** | Camada anticorrupção com os trilhos: endpoint de callback com assinatura verificada e inbox |
| **events** | Eventos de domínio com o registro de publicações do Spring Modulith (outbox transacional) |
| **webhooks** | Endpoints dos tenants, entrega assinada, retentativas, desativação, log e replay |
| **audit** | Trilha de auditoria em cadeia de hash por tenant, verificada toda noite |
| **notifications** | Stream SSE por tenant para os membros, retomável com `Last-Event-ID` |
| **shared** | Kernel compartilhado: `Money`, identificadores, CPF/CNPJ/chave Pix, calendário bancário |
| **web · observability** | Erros RFC 9457 e logs JSON com correlation ID |

Cada módulo segue as mesmas camadas:

```
services/core/src/main/java/dev/axion/core/<módulo>/
├── domain/          # Java puro: agregados, invariantes, máquinas de estado
├── application/     # casos de uso e jobs
├── persistence/     # JdbcClient com SQL explícito (sem ORM no caminho do dinheiro)
├── web/             # controllers contract-first, schemas OpenAPI
└── <Módulo>Api.java # a única porta de entrada para os outros módulos
```

### O caminho de um Pix, da cobrança ao webhook

```mermaid
sequenceDiagram
    autonumber
    participant T as Sistema do tenant
    participant C as Core (/v1)
    participant DB as Postgres
    participant S as Simulador (SPI)
    participant W as Entrega de webhooks

    T->>C: POST /v1/charges (API key + Idempotency-Key)
    C->>C: risk: limites por valor e velocidade
    C->>DB: cobrança + BR Code (QR dinâmico com CRC16)
    C-->>T: 201 · ch_… com o QR Code
    Note over S: o pagador paga pelo app do banco
    S->>C: callback assinado (RFC 9421 · Ed25519)
    C->>DB: inbox: deduplica pelo EndToEndId
    C->>DB: uma transação: cobrança PAID + pagamento + lançamento no ledger + evento no outbox
    W->>DB: fila com SKIP LOCKED
    W->>T: charge.paid (HMAC-SHA256 + timestamp, CloudEvents)
    Note over W,T: falhou? backoff exponencial, endpoint desativado<br/>se continuar falhando, log de 30 dias e replay manual
```

## Engenharia

**💰 Integridade financeira**
- `Money` em unidades mínimas inteiras, arredondamento HALF_EVEN, com testes de propriedade (jqwik): associatividade, sem perda de precisão, rateio que sempre soma o total.
- **Ledger de partidas dobradas com 7 invariantes** ([design](docs/design-docs/2026-11-18-ledger.md)): todo lançamento fecha por moeda, garantido no construtor e num **trigger diferido** que roda no commit; lançamentos imutáveis (o papel do ledger não tem `UPDATE` nem `DELETE`); um fato gera no máximo um lançamento (`UNIQUE`); saldo nunca fica negativo por **update condicional atômico**.
- **Prova de concorrência:** 100 débitos simultâneos contra um saldo, ordem fixa de locks e teste de deadlock; um **verificador agendado** recalcula os saldos e confere débitos = créditos.
- **Mutation testing** com PIT no ledger, rodando todo dia no CI com limite mínimo de 90%.
- **Idempotência** ([design](docs/design-docs/2026-11-21-idempotency.md)): chave reivindicada sob lock transacional e gravada com a resposta na mesma transação da operação; `409` para requisição em andamento e `422` para chave reutilizada com outro corpo. Provado com **50 repetições em paralelo gerando um único efeito**.

**🏛️ Trilhos assíncronos, como num banco real**
- **Simulador do SPI/DICT** com pagador simulado, `EndToEndId` e callbacks entregues pelo menos uma vez, com backoff, assinados com **Ed25519 (RFC 9421)**.
- **API de caos:** latência, falhas, respostas perdidas, duplicatas, reordenação, atrasos e um interruptor de indisponibilidade.
- **Inbox + camada anticorrupção:** o formato dos trilhos para no módulo `rails`; créditos deduplicados pelo `EndToEndId`.
- **Pagamento atrasado** é creditado e sinalizado, nunca perdido; pagamento que não fecha a cobrança vira `payment.flagged`.
- **Suíte de injeção de falhas** no CI: timeouts, duplicatas, callbacks fora de ordem e atrasados, falha no meio da liquidação e o **core morto depois do commit** — o webhook é entregue depois do restart.

**📡 Eventos e webhooks** ([design](docs/design-docs/2026-11-23-events-and-webhooks.md) · [guia para quem recebe](docs/api/webhooks.md))
- **Outbox transacional** com o registro de publicações do Spring Modulith; consumidores idempotentes e reenvio com backoff de publicações que falharam.
- Fila no PostgreSQL drenada com **`SELECT … FOR UPDATE SKIP LOCKED`**; envelope **CloudEvents**; assinatura **HMAC-SHA256 com timestamp** (Standard Webhooks).
- Backoff exponencial, `410` encerra a entrega, endpoint desativado após falhas seguidas, **log de entregas** por 30 dias e **replay manual** (até 10 por dia).
- **Defesas contra SSRF:** endereços privados, loopback e de metadados recusados no cadastro **e de novo a cada conexão**, sem seguir redirects.
- Segredos de assinatura criptografados com **Tink**, exibidos uma vez, com rotação e período de carência.

**🔒 Segurança desde o projeto**
- Spring Security **negando por padrão**; `/v1` autenticado por **API key** (prefixo, parte aleatória e checksum CRC32; hash no banco; escopos, rotação e revogação) e `/internal` por **tokens OIDC do Keycloak**, com **step-up** (RFC 9470) para ações sensíveis.
- **Row-Level Security** no PostgreSQL: o tenant é amarrado a cada transação; cada módulo troca para seu próprio papel de banco com `SET LOCAL ROLE`; o login do app é `NOINHERIT`.
- **Teste de isolamento entre tenants** que percorre **todas as operações do contrato OpenAPI**: a credencial do tenant A nos recursos do B recebe `404`, e chave de teste nunca alcança dado `live`.
- **Rate limiting** por tenant, por chave e por membro (Bucket4j), com `429`, `Retry-After` e cabeçalhos `RateLimit`.
- **Trilha de auditoria em cadeia de hash** por tenant, verificada toda noite, com [runbook](docs/operations/runbooks/broken-audit-chain.md) para cadeia quebrada.
- Escopo PCI fora por decisão: o sistema nunca toca dado de cartão ([ADR 0003](docs/adr/0003-no-card-data.md)).
- Gates no CI: **Gitleaks**, **CodeQL**, **Dependabot**, **Trivy** nas imagens (multi-stage, usuário não-root).

**✅ Qualidade**
- **Contract-first:** OpenAPI para `/v1`, `/internal` e os contratos do simulador, com **Spectral** e regras próprias no CI (ex.: toda escrita da `/v1` exige idempotência).
- Testes contra **PostgreSQL e Keycloak reais** via Testcontainers, nunca banco em memória.
- `./gradlew build` falha em qualquer gate: **Spotless**, **Error Prone**, **NullAway** com **JSpecify** e zero warnings.
- Erros no formato **RFC 9457 (Problem Details)**; logs JSON com correlation ID; métricas de autenticação, publicações e streams.

**🔭 Notificações ao vivo**
- Stream **SSE** por tenant para os membros, retomável com `Last-Event-ID`, com heartbeat, limite por membro e por tenant, encerrado quando o token expira e antes do servidor desligar.

## Stack

| Camada | Tecnologias |
|---|---|
| **Core** | Java 25, Spring Boot 4.2, Spring Modulith 2.2, Spring Security (OAuth2 resource server), `JdbcClient`, Flyway, Bucket4j, Tink, Bouncy Castle |
| **Simulador** | Spring Boot, PostgreSQL próprio, assinatura Ed25519 (RFC 9421) |
| **Dados e identidade** | PostgreSQL 17 com Row-Level Security, Keycloak 26 (realm como código) |
| **Testes** | JUnit 5, AssertJ, jqwik, Testcontainers, ArchUnit, Spring Modulith test, PIT |
| **Qualidade** | Spotless (Palantir Java Format), Error Prone, NullAway, JSpecify, Spectral |
| **Infra e CI** | Gradle (Kotlin DSL), Docker Compose com perfis, `just`, GitHub Actions, Gitleaks, CodeQL, Trivy, Dependabot, Lefthook, commitlint |

## Status e roadmap

| Fase | Foco | Status |
|---|---|---|
| **0 — Fundação** | Repositório, CI com gates de segurança, Spring Boot, PostgreSQL, testes de fronteira | ✅ Concluída (`v0.0.1`) |
| **1 — Integridade financeira** | Ledger, tenancy, API keys, idempotência, cobranças Pix, simulador, liquidação, webhooks, auditoria | 🚧 Backend concluído (blocos A–G); falta o console (bloco H) e a demo |
| **1b — Mobile** | App Expo com "Cobrar agora" (Pix no balcão) | Planejada |
| **2 — Movimentação de dinheiro** | Split, subcontas, saga de repasse, aprovação biométrica | Planejada |
| **3–5 — Extensões** | Assinaturas, conciliação, operações assistidas por IA, prontidão para nuvem | Planejadas |

A qualidade nunca é trocada por prazo: se uma fase atrasa, o cronograma muda, não os critérios de saída. O plano PR a PR está no [roadmap](docs/roadmap.md).

## Rodando localmente

Desenvolvimento em Linux (ou WSL2). Pré-requisitos: JDK 25, Docker, Node.js com pnpm e `just`.

```bash
./scripts/check-toolchain.sh   # confere o toolchain
pnpm install                   # ferramentas do repositório e git hooks

just up          # PostgreSQL 17
just up auth     # + Keycloak 26
just up rails    # + simulador dos trilhos

cd services/core
./gradlew build          # compila, todos os gates de qualidade e os testes
./gradlew bootRun        # sobe o core com o perfil local
./gradlew pitest         # mutation testing do ledger
just fault-injection     # suíte de injeção de falhas contra a imagem do simulador
```

Detalhes no [CONTRIBUTING.md](CONTRIBUTING.md).

## Documentação

- [Visão geral da plataforma](docs/design-docs/2026-11-17-platform-overview.md) e [roadmap](docs/roadmap.md)
- Design docs: [ledger](docs/design-docs/2026-11-18-ledger.md) · [tenancy e acesso](docs/design-docs/2026-11-19-tenancy-and-access.md) · [idempotência](docs/design-docs/2026-11-21-idempotency.md) · [simulador](docs/design-docs/2026-11-21-rails-simulator.md) · [cobrança](docs/design-docs/2026-11-22-billing.md) · [eventos e webhooks](docs/design-docs/2026-11-23-events-and-webhooks.md)
- [Decisões de arquitetura (ADRs)](docs/adr/README.md)
- [Diagrama C4 de contexto](docs/architecture/c4-context.md) e [padrões de engenharia](docs/architecture/engineering-standards.md)
- API: [idempotência](docs/api/idempotency.md) e [webhooks](docs/api/webhooks.md)
- [Glossário de domínio](docs/domain/glossary.md) e [runbooks](docs/operations/runbooks)
- [Toda a documentação](docs/README.md) · [Contribuindo](CONTRIBUTING.md) · [Segurança](SECURITY.md)

---

Feito por **Renato Marques** · [github.com/renatomf](https://github.com/renatomf)

<sub>Projeto de portfólio com fins de estudo e demonstração. Não é uma instituição financeira, não movimenta dinheiro real e utiliza apenas dados fictícios. Licença [Apache 2.0](LICENSE).</sub>

<sub>Pix é marca do Banco Central do Brasil. O Axion é um projeto fictício, sem vínculo com o Banco Central.</sub>
