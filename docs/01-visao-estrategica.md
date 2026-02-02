# 01. Visão Estratégica & Cadeia de Valor

Este documento detalha a **Fase A (Architecture Vision)** e o início da **Fase B (Business Architecture)** do TOGAF ADM, estabelecendo o cenário de negócio atual e a proposta de valor.

---

## 1. Contexto e Problema de Negócio (AS-IS)

O banco possui uma carteira de produtos de crédito consolidada (CDC, Cartão, Consignado, Garantias), porém enfrenta um desafio estrutural crítico:

* **Arquitetura em Silos:** As capacidades de negócio foram construídas verticalmente para cada produto, sem reaproveitamento.
* **Baixo Engajamento (Share of Wallet):** Por atuar apenas com crédito, o banco não participa do dia a dia financeiro do cliente. O relacionamento é esporádico.
* **Impacto na Cadeia de Valor:** A ausência de um produto de "dia a dia" (Conta) quebra o fluxo de valor contínuo, impedindo estratégias eficazes de retenção (como Cashback).

---

## 2. Cadeia de Valor (Value Chain)

Abaixo, apresentamos a **Cadeia de Valor Bancária** adaptada para o cenário. O destaque em **Negrito** indica onde a nova **Conta de Pagamentos** irá atuar para preencher o *gap* de engajamento atual.

### Atividades Primárias

| Etapa | Descrição | Status Atual vs. Futuro |
| :--- | :--- | :--- |
| **1. Marketing & Aquisição** | Captação de leads e branding. | *Atual:* Focado em oferta de crédito.<br>*Futuro:* Oferta de "banco completo" (Conta Grátis). |
| **2. Onboarding (Vendas)** | Cadastro (KYC), Análise de Crédito e Abertura. | *Atual:* Fragmentado por produto.<br>*Futuro:* **Unificado.** O cliente abre a Conta e o Crédito vira uma *feature*. |
| **3. Operações Diárias** | **Transacional (Pix, Boleto, TED, Pagar Contas).** | *Atual:* **INEXISTENTE.** (Gap crítico de engajamento).<br>*Futuro:* **Core da nova solução.** Gera a principalidade. |
| **4. Serviços & Retenção** | Atendimento e Benefícios. | *Atual:* Reativo.<br>*Futuro:* **Programa de Cashback** atrelado ao uso da Conta (Fase 2). |

### Atividades de Apoio (Cross-Cutting)
* **Gestão de Riscos & Compliance:** PLD (Prevenção à Lavagem de Dinheiro) unificado.
* **Tecnologia:** Migração de Monolitos Legados para Plataforma Digital.

---

## 3. Matriz de Stakeholders e Decisões (Trade-offs)

Para garantir o sucesso do projeto, alinhamos as expectativas dos principais C-Levels envolvidos no case:

| Stakeholder | Preocupação Principal (Concerns) | Estratégia de Arquitetura (Mitigação) |
| :--- | :--- | :--- |
| **C-Level / Negócio** | Aumentar engajamento e lançar novos produtos rápido. | Priorizar **Conta de Pagamentos** para criar base de usuários ativos. |
| **CTO** | *Build vs Buy:* Quer acelerar comprando um Core Bancário. | **Estratégia Híbrida:** Comprar apenas o *Commodity* (Ledger SaaS) e construir a Diferenciação (Experiência) para não engessar a arquitetura. |
| **CIO** | Manter coerência arquitetural e evitar dívida técnica. | Uso de **DDD** para isolar o legado via ACLs e garantir que o novo Core nasça desacoplado. |

---

## 4. Objetivos da Arquitetura (Business Goals)

1.  **Quebra de Silos:** Estabelecer um domínio único de "Cliente" e "Conta" que sirva a todos os produtos (inclusive os legados de empréstimo futuramente).
2.  **Time-to-Market:** Utilizar Building Blocks de mercado (SaaS) para funcionalidades regulatórias complexas, focando o time interno na experiência do usuário.
3.  **Engajamento:** Habilitar a captura de dados transacionais do cliente para oferecer Cashback personalizado e Crédito mais assertivo (Open Finance readiness).