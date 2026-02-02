# 02. Arquitetura de Negócio & DDD Estratégico

Este documento detalha a **Fase B (Business Architecture)**, utilizando a abordagem de **Domain-Driven Design (DDD)** para classificar os problemas e definir as fronteiras da solução.

---

## 1. Classificação dos Subdomínios (DDD Strategic)

Para responder ao desafio de "aumentar o portfólio e engajamento" sem criar novos silos, classificamos os domínios de negócio para orientar a estratégia de investimento (Build vs. Buy).

| Tipo de Subdomínio | Definição no Case | Estratégia | Domínios Identificados |
| :--- | :--- | :--- | :--- |
| **🌟 Core Domain**<br>(Diferencial Competitivo) | O coração da estratégia de engajamento. Onde devemos **Construir (Build)** com excelência e flexibilidade. | **Desenvolvimento Interno**<br>(Microsserviços) | **1. Gestão de Contas (Account):** Regras de saldo, limites e extrato.<br>**2. Transacional:** Pix, Pagamentos, Transferências.<br>**3. Fidelidade:** Motor de regras de Cashback (Futuro). |
| **🛡️ Supporting Domain**<br>(Apoio Necessário) | Necessário para o banco funcionar, mas não é o foco principal de inovação. | **Híbrido / ACL**<br>(Integrar ou Simplificar) | **1. Gestão de Clientes (KYC/Onboarding):** Unificação dos cadastros que hoje estão em silos.<br>**2. Catálogo de Produtos:** Vitrine de empréstimos (Legado). |
| **🧱 Generic Domain**<br>(Commodity) | Problemas complexos mas já resolvidos pelo mercado. Não gera diferencial. | **Comprar (Buy / SaaS)**<br>(Off-the-shelf) | **1. Ledger (Contábil):** Livro razão, lançamentos contábeis.<br>**2. Regulatório:** Reportes ao Bacen.<br>**3. Notificações:** Envio de SMS/Email. |

> **Nota de Decisão:** A escolha de *não comprar* um Core Bancário completo se baseia nesta análise. Compraríamos um "Monolito Genérico" que engessaria nosso "Core Domain" (a experiência de Conta e Fidelidade). A estratégia é comprar apenas o **Ledger (Genérico)** e construir a **Conta (Core)**.

---

## 2. Mapa de Capacidades de Negócio (Business Capabilities)

Mapeamento das capacidades necessárias (Level 1 e Level 2) para suportar a nova Conta de Pagamentos, indicando a cobertura atual.

### 🏛️ Capacidades de Suporte ao Negócio (Business Support)
* **Gestão de Clientes (Customer Mgt):**
    * *Onboarding Digital* (Novo - Critico para aquisição).
    * *KYC / AML* (Compliance).
    * *Visão Única 360º* (Inexistente hoje - Dados fragmentados nos silos de empréstimo).

### 💳 Capacidades Core Bancárias (Banking Core)
* **Gestão de Contas (Account Mgt):**
    * *Gestão de Saldos e Bloqueios* (Novo).
    * *Gestão de Chaves Pix* (Novo).
* **Processamento de Pagamentos:**
    * *Liquidação Financeira (Clearing)* (Terceirizado/SaaS).
    * *Orquestração de Transações* (Novo - Core da solução).

### 🤝 Capacidades de Engajamento
* **Gestão de Fidelidade:**
    * *Cálculo de Cashback* (Roadmap Fase 2).
    * *Parcerias e Benefícios* (Roadmap Fase 2).

---

## 3. Mapeamento de Contextos (Bounded Contexts)

![alt text](../assets/mapa-contextos.png)

Para evitar a "Big Ball of Mud", definimos as fronteiras explícitas dos contextos. Isso guiará a quebra dos Microsserviços na Fase C.

#### Contexto: Contas (Account Context)
* **Responsabilidade:** Manter o estado atual do saldo e histórico do cliente.
* **Entidades:** `Conta`, `Transação`, `Extrato`.
* **Relação:** Consome o *Ledger* para persistência imutável.

#### Contexto: Pagamentos (Payment Context)
* **Responsabilidade:** Orquestrar o envio e recebimento de dinheiro (Pix, TEF).
* **Entidades:** `ChavePix`, `OrdemDePagamento`, `Comprovante`.

#### Contexto: Empréstimos Legado (Loan Context - Legacy)
* **Responsabilidade:** Gerir o ciclo de vida dos empréstimos atuais.
* **Estratégia:** Isolado via **ACL (Anti-Corruption Layer)**. O sistema novo não acessa o banco de dados do legado diretamente.

---

## 4. Problemas de Negócio Mapeados vs. Solução

| Problema Identificado (Case) | Subdomínio Afetado | Solução Arquitetural |
| :--- | :--- | :--- |
| "Capacidades construídas em silos" | Gestão de Clientes / Produtos | Criação de um **Serviço de Cliente Unificado** que abstrai os legados. |
| "Produtos legado impactam a cadeia de valor" | Cadeia de Valor (Operação) | Uso de **Arquitetura Orientada a Eventos (EDA)**. Quando um empréstimo é aprovado no legado, um evento atualiza a visão única no sistema novo. |
| "Falta de engajamento / Principalidade" | Gestão de Contas (Core) | Lançamento da **Conta Digital** como agregador financeiro. |