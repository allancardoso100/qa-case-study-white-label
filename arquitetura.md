# Arquitetura

[← Voltar ao início](README.md)

Microsserviços por capacidade de negócio, **um banco PostgreSQL por serviço** e comunicação só por contrato: HTTP com OpenAPI ou eventos versionados no RabbitMQ (`<entidade>.<acao>.v<N>`). Nenhum serviço importa código de outro, e o `dependency-cruiser` barra no CI qualquer dependência que fure essa regra.

## O que já está construído

```mermaid
flowchart TB
    usuario(["Visitante, construtora ou operador<br/>(navegador)"])
    traefik["Traefik<br/><i>gateway: roteia por domínio</i>"]

    subgraph frontends["Front-ends (Next.js)"]
        site["site-publico<br/><i>institucional + portfólio</i>"]
        backoffice["backoffice<br/><i>painel (BFF com sessões)</i>"]
    end

    subgraph servicos["Microsserviços (NestJS)"]
        tenant["tenant-service<br/><i>construtoras, domínios, marca, pacote<br/>e personalização do site</i>"]
        catalog["catalog-service<br/><i>empreendimentos e mídia</i>"]
        users["user-service<br/><i>equipe, convites, limite do pacote</i>"]
        audit["audit-service<br/><i>histórico imutável</i>"]
        partner["partner-service<br/><i>parceiros, canais de venda<br/>e cliques sem dado pessoal</i>"]
        leads["lead-service<br/><i>contatos com LGPD:<br/>consentimento e exclusão</i>"]
    end

    keycloak["Keycloak<br/><i>login OIDC e perfis</i>"]
    rabbit[["RabbitMQ<br/><i>eventos com outbox</i>"]]
    s3[("S3<br/><i>fotos, plantas e logos</i>")]
    dbs[("PostgreSQL<br/><i>um banco por serviço</i>")]
    tempo[("Tempo + Grafana<br/><i>rastreamentos (OpenTelemetry)</i>")]

    usuario --> traefik --> site & backoffice
    site -->|"HTTP / OpenAPI"| tenant & catalog & partner & leads
    backoffice -->|"login"| keycloak
    backoffice -->|"HTTP + JWT"| tenant & catalog & users & audit & partner & leads
    users & partner & leads -->|"conta de leitura"| tenant
    partner -->|"token de quem age"| catalog
    leads -->|"ficha pública"| catalog
    users -->|"administração"| keycloak
    catalog & partner --> s3
    tenant & catalog & users & audit & partner & leads --> dbs
    catalog & users & tenant & partner & leads -.->|"audit-entry.recorded.v1"| rabbit
    leads -.->|"lead.received.v1"| rabbit
    tenant -.->|"tenant.suspended.v1"| rabbit
    rabbit -.-> audit & users
    frontends & servicos -.->|"OTLP"| tempo
```

O `lead-service` (bloco 11A) recebe os contatos deixados no site com consentimento: só a construtora vê o dado pessoal, o operador da plataforma vê só quantidades, e a exclusão a pedido do titular apaga o dado de verdade. Depois vieram o aviso por e-mail e a remoção automática dos contatos (11B), o sistema inteiro em containers (12A) e o ataque simulado no pipeline (13A). Desde o bloco 13B, toda ação deixa um rastreamento no Tempo: uma busca no site aparece no Grafana como um caminho só, com o tempo do site, de cada serviço e de cada consulta ao banco, e cada linha de log leva o identificador desse caminho. Antes de sair do processo, todo rastreamento passa por um filtro que tira consulta, credenciais, cabeçalhos e o IP do visitante. O portal do parceiro saiu do roteiro no bloco 10B: o parceiro não tem login, e a plataforma não controla estoque. A situação de cada bloco está na [linha do tempo](linha-do-tempo.md).

## Decisões que moldam a qualidade

| Decisão | Por que importa para a qualidade |
|---|---|
| **Multi-tenant por domínio** | O domínio decide a construtora. Por isso o vazamento entre clientes é o risco nº 1 e tem suíte própria de testes |
| **Arquitetura hexagonal em cada serviço** | O domínio não conhece framework, banco nem HTTP, e é testado com testes unitários rápidos e mutação |
| **Um banco por serviço** | Cada serviço evolui sozinho. Os contratos (Pact) garantem que um não quebra o outro |
| **Eventos com tabela de saída (outbox)** | O evento só sai se a transação gravou. Os testes de integração provam isso com Postgres e RabbitMQ reais |
| **Identidade no Keycloak, tenant no token** | A autorização é testada numa matriz perfil × endpoint, com o Keycloak real nos testes de integração |
| **Custo zero com caminho de migração** | Tudo é open source ou gratuito, e cada decisão registra como migrar para um serviço pago |

## Estrutura de cada serviço

```
services/<servico>/
├── src/
│   ├── domain/          ← regras de negócio puras (objetos de valor, entidades)
│   ├── application/     ← casos de uso; dependem só de portas (interfaces)
│   ├── infrastructure/  ← Prisma, RabbitMQ, S3, clientes HTTP (implementam as portas)
│   └── presentation/    ← controllers HTTP e validação de entrada
└── test/
    ├── integration/     ← Testcontainers + Supertest
    └── contract/        ← Pact (lado provedor)
```

As dependências apontam sempre para dentro: `domain` não importa nada de fora, e isso também é verificado no CI.
