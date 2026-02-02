# 04. Plano de Migração e Roadmap

Este documento detalha a estratégia de transição (Arquitetura Intermediária) até a visão final (Arquitetura Alvo - TO-BE), utilizando o padrão **Strangler Fig**.

---

## 1. Estratégia de Migração: Strangler Fig Pattern

Dado que os sistemas legados de empréstimo são críticos e monolíticos, a estratégia **não é desligá-los imediatamente**, mas sim construir o novo ecossistema de Contas ao redor deles e migrar funcionalidades gradualmente.

* **Princípio:** O novo App Mobile nasce conectado à nova arquitetura. Quando precisa de algo antigo (Empréstimo), ele acessa o legado via ACL. Com o tempo, reescrevemos o domínio de empréstimo na nova arquitetura e "estrangulamos" o antigo.

---

## 2. Arquiteturas de Transição (Phased Rollout)

### Fase 1: MVP - Fundação & Conta (0 - 3 Meses)
* **Objetivo:** Lançar a Conta Digital para capturar a "Principalidade" do cliente.
* **Entregáveis (Building Blocks):**
    * `ms-account-core` (Novo).
    * `ms-payments-pix` (Novo).
    * `acl-lending-legacy` (Integração).
    * `Ledger SaaS` (Contratado).
* **Estado:** O cliente abre a conta e faz Pix no sistema novo. Se clicar em "Meus Empréstimos", o sistema busca no legado via ACL.

### Fase 2: Engajamento - Cashback & Fidelidade (3 - 6 Meses)
* **Objetivo:** Ativar a retenção (Responding to Case: Cashback vs Conta).
* **Entregáveis:**
    * `ms-loyalty-cashback` (Novo).
    * Integração Event-Driven: `TransactionCompleted` -> dispara evento -> `CalculaCashback`.
* **Estado:** Agora que temos dados transacionais (da Fase 1), o Cashback funciona automaticamente.

### Fase 3: Consolidação - Estrangulamento do Crédito (6 - 12+ Meses)
* **Objetivo:** Migrar os produtos de crédito para microsserviços nativos.
* **Ação:**
    1.  Criar `ms-loans-core`.
    2.  Migrar dados do mainframe para base nova.
    3.  Desligar a `acl-lending-legacy`.
* **Estado (TO-BE):** Banco 100% digital e desacoplado.

---

## 3. Roadmap de Execução

| Track | Short Term (MVP) | Mid Term (Engajamento) | Long Term (Sustentação) |
| :--- | :--- | :--- | :--- |
| **Negócio** | Lançamento da Conta Gratuita e Cartão de Débito. | Programa de Pontos e Cashback em parceiros. | Oferta de Crédito personalizada baseada no histórico da conta. |
| **Arquitetura** | Setup do Kafka, Kubernetes e contratação do Ledger SaaS. | Implementação do Motor de Regras de Cashback. | Decomposição do Monolito de Crédito. |
| **Dados** | Estruturação do Data Lake com dados da Conta. | Visão 360º (Conta + Crédito unificados). | Modelos de ML para Risco de Crédito em tempo real. |

---

## 4. Análise de Riscos e Mitigação

| Risco | Impacto | Plano de Mitigação |
| :--- | :--- | :--- |
| **Latência na ACL** | O legado responder lento e travar o App. | Implementar **Circuit Breaker** e Cache (Redis) na ACL para dados de leitura frequente. |
| **Inconsistência Ledger vs Core** | Saldo ficar diferente do contábil. | Processo de reconciliação diária (D+1) automatizado entre o `ms-account` e o `Ledger SaaS`. |
| **Adoção Cultural** | Times de legado resistirem à mudança. | Criação de Squads mistas (Devs novos + Especialistas de legado) para a construção das ACLs. |