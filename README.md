# Evolução arquitetural — FIAP Tech Challenge

> Como um sistema de gestão de oficina mecânica evoluiu, ao longo da pós-graduação em Software Architecture da FIAP, de um MVP monolítico para uma arquitetura distribuída baseada em microsserviços.

Este repositório é o ponto de entrada do case. Ele centraliza o contexto, as decisões arquiteturais e os links para os repositórios que compõem a solução — sem duplicar código.

## O sistema

O produto atende o fluxo operacional de uma oficina mecânica: clientes, veículos, ordens de serviço, peças, orçamentos, aprovação, pagamento e execução dos serviços.

Os Tech Challenges não foram projetos isolados. A cada fase, o mesmo sistema recebeu novas restrições e precisou evoluir. O objetivo não era antecipar a arquitetura final, mas tomar decisões compatíveis com o problema de cada momento.

## A evolução

```mermaid
flowchart LR
    F1["Fase 1<br/><b>Domínio</b><br/>MVP monolítico"]
    F2["Fase 2<br/><b>Arquitetura</b><br/>Qualidade e escala"]
    F3["Fase 3<br/><b>Operação</b><br/>Cloud e observabilidade"]
    F4["Fase 4<br/><b>Distribuição</b><br/>Microsserviços e Saga"]

    F1 --> F2 --> F3 --> F4
```

| Fase | Problema | Decisão arquitetural | Trade-off principal |
|---|---|---|---|
| **01 — Domínio** | Entregar o primeiro MVP | Monólito modular, DDD, API REST e banco relacional | Menor complexidade operacional, com acoplamento de deploy |
| **02 — Arquitetura** | Crescer com qualidade e automação | Clean/Hexagonal, containers, Kubernetes, HPA e CI/CD | Mais isolamento e testabilidade, com maior custo de infraestrutura |
| **03 — Operação** | Operar com segurança e visibilidade | API Gateway, Lambda Auth, RDS, Terraform e observabilidade | Mais controle operacional, com dependência dos serviços cloud |
| **04 — Distribuição** | Escalar processos independentes | Microsserviços, banco por serviço, SNS/SQS e Saga coreografada | Autonomia de serviços, com consistência eventual e falhas distribuídas |

## Arquitetura final

Na quarta fase, as responsabilidades foram separadas em três serviços principais:

```mermaid
flowchart LR
    Client[Cliente] --> Gateway[API Gateway]
    Gateway --> Auth[Lambda Auth por CPF]
    Gateway --> OS[OS Service]

    OS -->|publica eventos| SNS[Amazon SNS]
    SNS -->|fan-out| SQS[Amazon SQS]
    SQS --> Billing[Billing Service]
    SQS --> Execution[Execution Service]

    Billing -->|eventos de pagamento| SNS
    Execution -->|eventos de execução| SNS

    OS --- OSDB[(MySQL)]
    Billing --- BillingDB[(MongoDB)]
    Execution --- ExecutionDB[(MySQL)]
```

### Saga e compensação

O fluxo distribuído utiliza Saga por coreografia. Cada serviço reage a eventos e publica o resultado de sua operação. Quando pagamento ou execução falham, novos eventos iniciam ações compensatórias e atualizam o estado da ordem de serviço.

```mermaid
sequenceDiagram
    participant OS as OS Service
    participant MQ as SNS/SQS
    participant Billing as Billing Service
    participant Execution as Execution Service

    OS->>MQ: orçamento aprovado
    MQ->>Billing: processar pagamento
    Billing->>MQ: pagamento confirmado
    MQ->>Execution: iniciar execução
    Execution->>MQ: execução concluída
    MQ->>OS: finalizar ordem de serviço

    alt falha no pagamento ou na execução
        Billing-->>MQ: pagamento recusado / estornado
        Execution-->>MQ: execução cancelada
        MQ-->>OS: compensar e atualizar a OS
    end
```

## Repositórios

| Repositório | Responsabilidade | Tecnologias principais |
|---|---|---|
| [FIAP-TechChallenge-rm365742](https://github.com/DanielRoberto72/FIAP-TechChallenge-rm365742) | Serviço principal de ordens de serviço e histórico da evolução do monólito | NestJS, TypeScript, Prisma, MySQL, SNS/SQS |
| [fiap-billing-service](https://github.com/DanielRoberto72/fiap-billing-service) | Orçamentos, pagamentos e integração com Mercado Pago | NestJS, MongoDB, Mercado Pago, SNS/SQS |
| [fiap-execution-service](https://github.com/DanielRoberto72/fiap-execution-service) | Estoque, serviços e execução das ordens de serviço | NestJS, Prisma, MySQL, SNS/SQS |
| [fiap-lambda-auth-cpf](https://github.com/DanielRoberto72/fiap-lambda-auth-cpf) | Autenticação por CPF e emissão de JWT | AWS Lambda, TypeScript, JWT |
| [fiap-infra-kubernetes](https://github.com/DanielRoberto72/fiap-infra-kubernetes) | VPC, EKS, API Gateway, mensageria e componentes de execução | Terraform, AWS, Kubernetes, Helm |
| [fiap-infra-database](https://github.com/DanielRoberto72/fiap-infra-database) | Banco relacional gerenciado e integração com Secrets Manager | Terraform, Amazon RDS, MySQL, Secrets Manager |

## Decisões que marcaram o case

- **Começar pelo domínio:** o MVP priorizou entendimento das regras antes da distribuição.
- **Evoluir os limites internos:** portas e adapters reduziram o acoplamento antes da separação em serviços.
- **Automatizar antes de escalar:** CI/CD, containers, Kubernetes e HPA prepararam a operação.
- **Tornar o sistema observável:** logs estruturados, métricas e traces passaram a orientar diagnóstico e evolução.
- **Distribuir apenas quando o problema exigiu:** microsserviços foram consequência da necessidade de autonomia operacional.
- **Assumir consistência eventual:** SNS/SQS e Saga coordenam processos sem transação distribuída.

## Principais aprendizados

1. Arquitetura não nasce pronta.
2. O problema vem antes da tecnologia.
3. Todo desacoplamento gera novos trade-offs.
4. Microsserviços resolvem alguns problemas — e criam outros.
5. Observabilidade deve ser considerada desde o design.
6. Arquitetura é evolução contínua.

---

Projeto acadêmico desenvolvido durante a pós-graduação em **Software Architecture na FIAP**.

