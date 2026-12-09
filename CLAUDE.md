# Orquestrador de pagamentos (projeto de portfólio)

## Contexto
- Sou dev júnior quase pleno; stack principal Java com Spring.
- Objetivo: projeto de portfólio que chame a atenção de recrutadores e me ensine.
- Responder em português.
- Primeiro o back-end funcionando; tela só depois (um painel simples de transações).

## Como trabalhamos
- **Eu implemento na mão para praticar.** Claude não escreve o código por mim: revisa cada passo,
  aponta problemas explicando o porquê e dá dicas quando eu travar.
- Ordem: de dentro para fora (banco → domínio → service → controller), uma funcionalidade
  de ponta a ponta por vez, em vez de uma camada inteira de cada vez.
- Um commit por passo, com mensagem clara.

## O que é
Mini gateway: intermediário entre uma loja e o provedor (Stripe ou Mercado Pago em modo teste).
Não é banco, não guarda dinheiro nem dados de cartão.

## Stack proposta
Java 21, Spring Boot, Maven, Spring Data JPA, PostgreSQL, Flyway, JUnit + Testcontainers,
Swagger/OpenAPI, Docker, CI no GitHub Actions. Depois: RabbitMQ, Resilience4j.

## Versão 1: cobrança via Pix
Dentro: criar cobrança, consultar status, receber webhook. Loja identificada por API key.
Fora por enquanto: cartão, estorno, fila, notificação à loja, login completo.

### Endpoints
- `POST /pagamentos` (header `Idempotency-Key`)
- `GET /pagamentos/{id}` (status e histórico)
- `POST /webhooks/provedor` (validar assinatura)

### Status
CRIADO -> PENDENTE -> PAGO | EXPIRADO; CRIADO -> FALHOU.
PAGO nunca volta para PENDENTE, mesmo com aviso atrasado.

### Banco
- `loja`: id, nome, api_key_hash
- `pagamento`: id, loja_id, pedido_ref, valor_centavos, status, idempotency_key, provedor_id, criado_em
  (único: loja_id + idempotency_key)
- `historico_status`: id, pagamento_id, de, para, criado_em
- `evento_webhook`: id, evento_id_provedor (único), payload, recebido_em

### Provedor
Interface `ProvedorPagamento`, primeiro com implementação falsa (permite simular falhas),
depois o provedor real em modo teste.

## Roteiro de implementação
Cada passo tem um critério de "pronto". Entre parênteses, a etapa original do plano que ele fecha.

- [ ] **0. Setup** (etapa 1): remover Kafka, adicionar Flyway, `ddl-auto: validate`.
  Pronto quando: a aplicação sobe e o log mostra `Successfully applied 1 migration`.
- [ ] **1. Migration `V1__schema_inicial.sql` escrita à mão.** Decidir: UUID no id do pagamento
  (não deixa adivinhar ids), `valor_centavos BIGINT` (nunca double), `TIMESTAMPTZ`, `CHECK` nos status,
  `UNIQUE (loja_id, idempotency_key)`, `UNIQUE (evento_id_provedor)`.
  Pronto quando: as tabelas aparecem no DBeaver.
- [ ] **2. Entidades JPA, enum `StatusPagamento` e repositories.** `@Enumerated(EnumType.STRING)`;
  evitar `@Data` do Lombok em entidades (usar `@Getter` e construtores).
  Pronto quando: a aplicação sobe com `validate`.
- [ ] **3. Regra de status no domínio** (`podeTransicionarPara`, `alterarStatus` registrando o histórico).
  Testes JUnit puros, sem Spring: bom lugar para praticar TDD.
- [ ] **4. Interface `ProvedorPagamento` + implementação falsa** que permite simular falha.
- [ ] **5. Service de criar e consultar** (`@Transactional`; pensar no que acontece se o provedor
  falhar depois de salvar).
- [ ] **6. Controller, DTOs (`record`), Bean Validation, `@RestControllerAdvice`, Swagger** (etapa 2).
  Pronto quando: criar e consultar pagamento pelo Swagger/curl.
- [ ] **6b. Dockerfile + serviço `app` no compose** (`depends_on` + healthcheck no postgres,
  `SPRING_DATASOURCE_URL` apontando para `postgres:5432`). Objetivo: só Docker para rodar o projeto.
- [ ] **7. Autenticação por API key:** filtro, hash SHA-256 da chave, loja de teste via migration/seed.
- [ ] **8. Idempotência** (etapa 3): a garantia vem da constraint `UNIQUE`, não de um `if`. Tratar
  `DataIntegrityViolationException` devolvendo o pagamento existente; mesma key com corpo
  diferente → 422.
- [ ] **9. Webhook** (etapa 4): validar assinatura HMAC; gravar `evento_webhook` primeiro (duplicado →
  200 sem reprocessar); aplicar transição pela regra do passo 3.
- [ ] **10. Testes de integração com Testcontainers** (etapa 5): montar a base logo após o passo 6
  e acrescentar a cada funcionalidade. Destaques: idempotência e webhook duplicado.
- [ ] **11. Provedor real em modo teste** (etapa 6): segunda implementação de `ProvedorPagamento`.

## Decisões tomadas
- **Kafka removido** (veio do Spring Initializr). Fila fica para depois da v1 (RabbitMQ, conforme o plano).
- **As migrations rodam na própria aplicação** (`spring-boot-starter-flyway` +
  `flyway-database-postgresql`, arquivos em `src/main/resources/db/migration`), não num container
  Flyway no compose. Com uma instância, isso mantém código e schema sempre em sincronia. Um Flyway
  separado faria sentido com várias instâncias, separação de permissões no banco ou migrations
  aplicadas por um DBA. Vale registrar no README, na seção de decisões.
- **Migration aplicada nunca se edita**: o Flyway guarda o checksum, e editar causa
  `Migration checksum mismatch`. Mudança de schema = nova migration (V2, V3...). Em desenvolvimento,
  dá para zerar com `docker compose down -v`, mas isso apaga os dados.

## Ambiente local
- Banco: `docker compose up -d` (só o serviço `postgres`).
- DBeaver/conexão: host `localhost`, porta `5432`, banco `finance_gb_db`,
  usuário `finance_gb_user`, senha `finance_gb_password`.
- Se houver um Postgres instalado no Windows na 5432, mapear o compose para `"5433:5432"`.
- Usuário e senha do compose só valem na primeira criação do volume.
- Lembrete: o Spring ignora em silêncio propriedade com nome errado no yaml; conferir pelo
  autocomplete da IDE.

## Depois da versão 1
Estorno, cartão, notificação à loja com novas tentativas, job de reconciliação,
timeout/circuit breaker, deploy, CI no GitHub Actions, README com diagrama e decisões.

## Situação atual (09/12/2026)
Passo 0 quase concluído:
- [x] Kafka removido do pom, do compose e do yaml
- [x] `spring-boot-starter-flyway` e `flyway-database-postgresql` no pom, sem versão fixa
- [x] CLAUDE.md movido para a raiz
- [x] Arquivo `V1__schema_inicial.sql` criado (ainda vazio)
- [ ] Remover o serviço `flyway` do `docker-compose.yaml`
- [ ] Trocar `ddl-auto: update` por `validate` no `application.yaml`
- [ ] Preencher o V1: de preferência já com o schema do passo 1 e testar 0+1 juntos (por causa do checksum)
- [ ] Subir o banco e a aplicação, conferir o log e o DBeaver, fazer o commit

Pendência menor: a `<description>` do `pom.xml` ainda diz "personal finance management".
