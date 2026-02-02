# Enterprise Architecture Assessment - Digital Transformation Case

Este repositório contém a proposta de **Arquitetura Corporativa (Enterprise Architecture)** para o cenário de expansão de portfólio e engajamento do banco, utilizando o framework **TOGAF ADM** e práticas de **Domain-Driven Design (DDD)**.

---

## 🎯 Decisões Estratégicas (Executive Summary)

Para atender ao objetivo de negócio de aumentar o engajamento e a venda cruzada (cross-sell), a análise arquitetural recomenda as seguintes diretrizes:

### 1. Priorização de Produto: Conta de Pagamentos
Recomendamos a priorização da **Conta de Pagamentos** em detrimento do Cashback neste primeiro momento.
* **Justificativa (Lastro):** O banco atualmente opera em silos de produtos de crédito (baixa frequência de uso). O Cashback é uma ferramenta de retenção que necessita de um meio transacional recorrente para gerar valor. A Conta de Pagamentos cria a **Principalidade** e o relacionamento diário com o cliente, servindo como a fundação necessária para um futuro programa de Fidelidade/Cashback robusto.

### 2. Decisão sobre Core Bancário (Build vs. Buy)
Em resposta à provocação do CTO sobre a aquisição de uma plataforma de Core Bancário, a recomendação é **NÃO adquirir um Core Monolítico tradicional**.
* **Justificativa (Lastro):** A aquisição de uma suíte monolítica feriria a premissa de não afetar o estilo arquitetural vigente de **Microsserviços**. Além disso, perpetuaria o problema de "silos" de dados.
* **Abordagem Recomendada:** Adotar uma estratégia de **Composable Banking**.
    * **Buy (SaaS/Headless):** Adquirir apenas o motor de *Ledger* (Livro Razão) e Regulatório como commodity (Pismo, Dock, Mambu, etc), para acelerar o Time-to-Market.
    * **Build (In-House):** Construir a camada de **Orquestração e Experiência** em Microsserviços (aderente à arquitetura atual), mantendo o domínio da regra de negócio e a flexibilidade para novos produtos.

---

## 📚 Estrutura da Documentação

A solução foi desenvolvida seguindo o fluxo do **TOGAF ADM**, documentada nas seções abaixo:

### [01. Visão Estratégica & Cadeia de Valor](./docs/01-visao-estrategica.md)
* *Fase A (Architecture Vision) & Fase B (Business Architecture)*
* Análise da Cadeia de Valor (Porter).
* Mapeamento das Dores atuais (Silos de Crédito) e Oportunidades.

### [02. Arquitetura de Negócio & DDD](./docs/02-arquitetura-negocio.md)
* *Fase B (Business Architecture)*
* Mapeamento de **Capacidades de Negócio**.
* Definição dos Subdomínios (DDD Estratégico): Core, Supporting e Generic.

### [03. Arquitetura de Solução & C4 Model](./docs/03-arquitetura-solucao.md)
* *Fase C (Information Systems Architectures)*
* Diagramas C4 (Contexto e Container).
* Definição dos **Building Blocks** e Microsserviços.
* Padrões Táticos e Integração via ACL (Anti-Corruption Layer).

### [04. Plano de Migração (Roadmap)](./docs/04-plano-migracao.md)
* *Fase E (Opportunities and Solutions) & Fase F (Migration Planning)*
* Arquitetura de Transição vs. Arquitetura Alvo (TO-BE).
* Roadmap de implementação.

---

## 🛠 Frameworks e Abordagens Utilizadas

* **TOGAF ADM:** Para estruturar o ciclo de vida da análise e garantir o alinhamento entre Negócio e TI.
* **DDD (Domain-Driven Design):** Para identificar os *Bounded Contexts* e quebrar os silos dos sistemas legados de empréstimo.
* **C4 Model:** Para documentação visual da arquitetura de software.
* **Event-Driven Architecture (EDA):** Para desacoplamento entre os novos microsserviços de Conta e os legados de Crédito.

---

> **Nota sobre o Legado:** A estratégia contempla o uso de **ACLs (Anti-Corruption Layers)** para isolar os sistemas legados de empréstimo, permitindo que a nova arquitetura evolua sem ficar acoplada à dívida técnica existente.