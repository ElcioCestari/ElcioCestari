# Olá, sou o Elcio 👋

**Desenvolvedor Java Sênior | Tech Lead** · Campo Grande - MS, Brasil

Cerca de 7 anos construindo sistemas distribuídos para setores financeiro, seguros e público.
Já atuei em projetos para **Bradesco** (via Deloitte), **Porto Seguro** e **DETRAN-MS**,
como desenvolvedor, tech lead e arquiteto de soluções.

Gosto dos problemas difíceis de sistemas distribuídos: mensageria, consistência
entre serviços, resiliência e integração com sistemas legados.

🔎 Aberto a novas oportunidades como **Desenvolvedor Backend Sênior / Tech Lead**.

## 🚀 Projetos em destaque

### Order Registration · [API](https://github.com/ElcioCestari/order-registration-api) · [Frontend](https://github.com/ElcioCestari/order-registration-frontend)
Loja com pedidos, estoque e pagamento simulado: Java 21, Spring Boot, MongoDB, Redis e Angular.
- **Monólito modular** com fronteiras verificadas por teste (Spring Modulith)
- **Sem pedido duplicado:** `Idempotency-Key` em `POST /orders`
- **Sem estoque preso:** compensação e rotinas de reconciliação no lugar de transação,
  [decisão medida e documentada](https://github.com/ElcioCestari/order-registration-api/blob/main/docs/adr/0002-compensacao-em-vez-de-transacao.md)
- Testes com Testcontainers, CI, health checks e métricas Prometheus

### [Checkout Platform](https://github.com/ElcioCestari/checkout-plataform)
Checkout de assinaturas com BFF + 3 microsserviços Spring Boot, PostgreSQL e RabbitMQ.
- **Sem cobrança dupla:** chave de idempotência por tentativa de pagamento
- **Sem pagamento perdido:** transactional outbox + reconciliação por eventos quando a resposta cai por timeout
- **Resiliência:** circuit breaker, timeouts e rate limit no BFF
- **Dados de cartão protegidos:** número completo e CVV nunca são gravados nem trafegam entre serviços

## 🧰 Stack com que trabalho
- **Backend:** Java 21, Spring Boot, Quarkus, JPA, Resilience4j
- **Mensageria e dados:** Kafka, RabbitMQ, PostgreSQL, SQL Server, MongoDB, Redis
- **Arquitetura:** Microsserviços, Event-Driven, DDD, CQRS, Hexagonal
- **Cloud e DevOps:** OCI, Azure, Docker, Kubernetes, GitHub Actions, Azure DevOps
- **Observabilidade:** Dynatrace, Datadog, Grafana
- **Também trabalho com:** TypeScript, Angular, Nest.js, Go

## 🎓 Formação
- **Pós-graduação em Arquitetura de Software**, Anhanguera (2025)
- **Tecnologia em Análise e Desenvolvimento de Sistemas**, UFMS (2019)

## 🏅 Certificações
- Oracle Cloud Infrastructure **Architect Associate** (2025)
- Oracle Cloud Infrastructure **Foundations Associate** (2025)

## ✍️ Escrevo sobre
Arquitetura de software e padrões de sistemas distribuídos no
[LinkedIn](https://www.linkedin.com/in/elcio-cestari-taira).

## 📫 Contato
[LinkedIn](https://www.linkedin.com/in/elcio-cestari-taira) · elciotaira@gmail.com
