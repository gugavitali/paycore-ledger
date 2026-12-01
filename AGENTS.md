# AGENTS.md - Padrões de Engenharia (PayCore Ledger)

## 1. Visão Geral e Arquitetura
Sistema Full Stack de Ledger Financeiro e Gateway de Pagamentos Idempotente.
- **Backend (`/backend`):** Java 21, Spring Boot 3.x, Spring Data JPA, Flyway (migrations), PostgreSQL 16, JUnit 5, Mockito, Testcontainers.
- **Frontend (`/frontend`):** Angular (Standalone Components, Signals), TypeScript strict mode, Vitest.
- **Arquitetura Backend:** Clean / Layered Architecture estrita (`domain`, `application`, `infrastructure`, `web`). Entidades de domínio não devem vazar diretamente nos controllers (use DTOs/Records imutáveis).

## 2. Regras Inegociáveis de Domínio (Financeiro)
- **Valores monetários:** NUNCA use `double` ou `float`. Use sempre `BigDecimal` com escala explícita e `RoundingMode.HALF_EVEN` (ou centavos em `Long` onde especificado).
- **Idempotência:** Toda operação de escrita financeira (transferência, depósito, estorno, webhook) exige o header `Idempotency-Key`. Requisições repetidas com a mesma chave e mesmo payload devem retornar a resposta original salva sem reprocessar saldo; mesma chave com payload divergente deve retornar HTTP `422 Unprocessable Entity` ou `409 Conflict`.
- **Imutabilidade do Ledger:** Lançamentos contábeis (`LedgerEntry`) nunca são atualizados (`UPDATE`) ou apagados (`DELETE`). Correções ocorrem apenas via lançamento de estorno compensatório.
- **Concorrência:** Operações de atualização de saldo devem prevenir *race conditions* usando bloqueio pessimista (`@Lock(LockModeType.PESSIMISTIC_WRITE)`) ou otimista (`@Version`) com testes de concorrência comprovando integridade.

## 3. Padrões de Código e Testes
- **Backend:** Prefira Java `record` para DTOs, comandos e eventos. Tratamento global de erros via `@RestControllerAdvice` seguindo RFC 7807 (`ProblemDetail`).
- **Frontend:** Componentes 100% Standalone, gerenciamento de estado reativo com `signal` e `computed`, zero `any` no TypeScript.
- **Cobertura de Testes:** Nenhuma feature ou correção é considerada concluída sem testes unitários (regras de domínio) e testes de integração (endpoints e banco de dados).

## 4. Fluxo de Trabalho para Agentes
- Antes de escrever código para uma Issue complexa, apresente um breve plano dos arquivos que serão criados/alterados.
- Mantenha Pull Requests pequenos, focados em uma única responsabilidade e com mensagens de commit semânticas (`feat:`, `fix:`, `test:`, `chore:`).