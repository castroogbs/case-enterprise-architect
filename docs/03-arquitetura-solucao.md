# 03. Arquitetura de Solução & C4 Model

Este documento detalha a **Fase C (Information Systems Architectures)**, apresentando a visão técnica dos microsserviços, building blocks e padrões de integração.

---

## 1. Building Blocks e Componentes

Para atender aos requisitos de desacoplamento e escalabilidade, a solução é composta pelos seguintes blocos fundamentais:

| Building Block | Tipo | Responsabilidade |
| :--- | :--- | :--- |
| **BFF (Backend for Frontend)** | *API Gateway* | Agrega chamadas de múltiplos microsserviços para entregar uma experiência otimizada ao Mobile. |
| **ms-account-core** | *Microsserviço* | Gerencia o ciclo de vida da conta, saldos e bloqueios. É a "fonte da verdade" do domínio. |
| **ms-payments-pix** | *Microsserviço* | Orquestra transações instantâneas e comunica com o Bacen (DICT). |
| **ms-customer-profile** | *Microsserviço* | Centraliza os dados cadastrais (PF/PJ) e expõe a visão única do cliente. |
| **acl-lending-legacy** | *ACL / Adapter* | Camada de Anti-Corrupção que traduz eventos dos sistemas legados de empréstimo para o padrão novo. |
| **Ledger (SaaS)** | *External System* | Motor contábil adquirido (Commodity) para registro imutável das transações. |

---

## 2. Diagramas C4 Model

### Nível 1: Contexto (System Context)
Visão macro das interações do Banco Digital com o mundo externo.
* **Usuário:** Cliente PF/PJ.
* **Sistemas Externos:** Bacen (SPI), Parceiros de Cashback, Ledger SaaS.

![alt text](../assets/diagrama-contexto.png)

### Nível 2: Container (Visão de Microsserviços)
Abaixo detalhamos a comunicação interna baseada em **Event-Driven Architecture (EDA)**.

* **Padrão de Comunicação:**
    * **Síncrono (REST/gRPC):** Para leituras de saldo e iniciação de transações (BFF -> Core).
    * **Assíncrono (Kafka/RabbitMQ):** Para propagar efeitos colaterais (Transação Realizada -> Calcular Cashback -> Atualizar Legado).

![alt text](../assets/diagrama-container.png)

---

## 3. Padrões Táticos de DDD (Inside the Service)

Cada microsserviço de negócio (`ms-account-core`) é implementado seguindo a Arquitetura Hexagonal (Ports & Adapters) e padrões táticos:

* **Agregados (Aggregates):**
    * `AccountAggregate`: Garante a consistência transacional. Nenhuma transação ocorre sem validar saldo e status da conta.
* **Value Objects:**
    * `Money`: Objeto imutável para representar valores monetários e evitar erros de arredondamento.
    * `CPF`: Objeto com validação de formato embutida.
* **Domain Events:**
    * `TransactionCompleted`: Evento disparado quando o dinheiro sai da conta.
    * `AccountCreated`: Evento que notifica o CRM e o Legado.

---

## 4. Estratégia de Integração com Legado (Interoperabilidade)

Para resolver o problema dos "silos de empréstimo", utilizamos o padrão **Strangler Fig** com **ACLs**:

1.  O `ms-customer-profile` atua como a nova porta de entrada para dados de clientes.
2.  Quando o App precisa de dados de empréstimo, ele chama a `acl-lending-legacy`.
3.  A ACL consulta o mainframe/banco legado, formata o JSON para o padrão novo e devolve.
4.  **Benefício:** O App Mobile não conhece o legado. Se trocarmos o sistema de empréstimo no futuro, o App não quebra.