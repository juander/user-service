# user-service

Microsserviço de alunos e funcionários do FitCore, um sistema acadêmico de gestão de academias feito em equipe.

[English](README.en.md)

## Problema

Outras partes do sistema, como finanças e análise, precisam saber de cadastros e mudanças de alunos e funcionários. O serviço mantém esses dados e publica eventos no RabbitMQ, sem chamar os outros serviços diretamente.

## Como rodar

Com Docker Compose, a partir do repositório [infra](https://github.com/juander/infra), clonado ao lado deste em uma pasta `user-service`. O Compose lê um arquivo `.env`, que não é versionado.

```bash
docker compose --profile core up --build user-service
```

Sem Docker: JDK 17 e PostgreSQL (banco `auth`), RabbitMQ e MinIO ativos. Os padrões de desenvolvimento e as variáveis (`DB_*`, `RABBITMQ_*`, `MINIO_*`) estão em [application.yml](src/main/resources/application.yml).

```bash
sh gradlew bootRun
sh gradlew test   # sobe o contexto da aplicação; exige os mesmos serviços
```

- API em `http://localhost:8081`, rotas `/api/students` e `/api/employees`
- Swagger UI em `/swagger-ui.html`; saúde e métricas em `/actuator/health` e `/actuator/prometheus`
- Dados fictícios na inicialização: `USER_SEEDING_ENABLED=true`

## Decisões técnicas

- Domínio e casos de uso separados de web, persistência e mensageria por portas e adaptadores. As classes de domínio não dependem de Spring nem de JPA.
- Cadastros, exclusões e mudanças de plano, cargo e situação geram eventos.
- Funcionário é criado inativo. A ativação chega do serviço de finanças pela fila `user-employee-status-changed-queue`.
- Fotos de perfil ficam no MinIO; o banco guarda a chave do objeto.

## Limites conhecidos

- O serviço não tem autenticação própria.
- Não há retentativa nem fila de mensagens mortas. Se a publicação de um cadastro falha, o erro vai para o log e o registro permanece salvo.
- O único teste automatizado verifica se a aplicação inicia.

## Stack

Kotlin 1.9, Java 17, Spring Boot 3.5 (Web, Data JPA, AMQP, Actuator), PostgreSQL, RabbitMQ, MinIO, Gradle, Docker.

## Autoria

Projeto acadêmico em equipe (FitCore, 2025). O código deste serviço foi escrito por Juan Henrique Aguiar Paes, autor de todos os commits do repositório.
