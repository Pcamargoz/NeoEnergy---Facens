# NEO-ENERGY

> 🇧🇷 Português · [🇺🇸 English version](README.en.md)

Aplicação back-end (API REST) para gestão de uma residência inteligente voltada ao monitoramento de energia e à automação de irrigação. O sistema modela uma unidade residencial e seus equipamentos, permitindo que cada usuário administre exclusivamente os dados da própria casa e registre, de forma automatizada, o consumo hídrico associado a cada ciclo de irrigação.

Este projeto foi desenvolvido no âmbito da **UPX (Usina de Projetos Experimentais)** da **Facens**, metodologia de aprendizagem baseada em projetos da graduação.

> **Stack:** Spring Boot 4 · Spring Security + JWT (HS256) · JPA/Hibernate · PostgreSQL · Java 21

---

## Sumário

- [1. Contextualização e objetivos](#1-contextualização-e-objetivos)
- [2. Fundamentação tecnológica](#2-fundamentação-tecnológica)
- [3. Arquitetura da aplicação](#3-arquitetura-da-aplicação)
- [4. Modelo de domínio](#4-modelo-de-domínio)
- [5. Execução em ambiente local](#5-execução-em-ambiente-local)
- [6. Parametrização por variáveis de ambiente](#6-parametrização-por-variáveis-de-ambiente)
- [7. Mecanismo de autenticação](#7-mecanismo-de-autenticação)
- [8. Interface de endpoints](#8-interface-de-endpoints)
- [9. Implantação (Docker + Render)](#9-implantação-docker--render)
- [10. Documentação complementar](#10-documentação-complementar)
- [11. Autoria e créditos](#11-autoria-e-créditos)

---

## 1. Contextualização e objetivos

O **NEO-ENERGY** propõe uma solução de software para a gestão integrada de uma residência conectada a três classes de equipamento:

- **Painel Solar** (`Psolar`) — dispositivo responsável pela geração de energia.
- **Solo** — área monitorada cujo estado pode variar entre seco e molhado.
- **Irrigador** — equipamento que realiza a rega de um solo e que, ao ser acionado e posteriormente desativado, contabiliza o consumo hídrico acumulado.

A cada ciclo de acionamento e desativação de um irrigador, o sistema registra uma **Sessão**, que documenta o intervalo temporal, a duração e o volume de água consumido (parametrizado em `1.5 L/min`). Dessa forma, o sistema constitui uma base histórica que viabiliza a análise de consumo ao longo do tempo.

Cada **usuário** realiza cadastro, autentica-se por meio de JSON Web Tokens (JWT) e administra unicamente os dados vinculados à sua própria residência, garantindo o **isolamento de dados por usuário**.

## 2. Fundamentação tecnológica

O desenvolvimento apoia-se no ecossistema Java/Spring, com as seguintes tecnologias:

| Camada | Ferramenta | Função |
|---|---|---|
| Linguagem | Java 21 | Plataforma de desenvolvimento |
| Framework | Spring Boot 4.0.6 | Web MVC, Data JPA, Validation e Security |
| Autenticação | [jjwt](https://github.com/jwtk/jjwt) 0.12.6 | Emissão e validação de tokens JWT (HS256) |
| Persistência | PostgreSQL + Hibernate | Banco relacional e ORM |
| Mapeamento | MapStruct 1.6.3 | Conversão entre DTOs e entidades |
| Redução de boilerplate | Lombok | Geração de código em tempo de compilação |
| Automação de build | Maven (wrapper incluso) | Compilação e empacotamento |
| Containerização | Docker (multi-stage) | Empacotamento para implantação |

## 3. Arquitetura da aplicação

A aplicação adota uma organização em camadas, promovendo separação de responsabilidades e coesão entre os módulos. A estrutura de pacotes, sob `src/main/java/com/example/NEO_ENERGY`, é a seguinte:

```
controller/   → camada de exposição dos endpoints REST
service/      → camada de regras de negócio (+ validator/)
objects/
  ├── model/       → entidades JPA e enumerações de domínio
  ├── dto/         → objetos de transferência de dados (entrada/saída)
  ├── mappers/     → conversores gerados via MapStruct
  └── repository/  → repositórios JPA (+ spec/ para filtros dinâmicos)
security/     → filtro JWT, UserDetails e configuração do Spring Security
config/       → configuração do DataSource (Hikari) e do PasswordEncoder
handler/      → tratamento centralizado de exceções
exception/    → exceções específicas de domínio
```

## 4. Modelo de domínio

O modelo relacional expressa as associações entre as entidades por meio de cardinalidades bem definidas:

```
Usuario  ──(OneToOne)──▶  Casa
                            │
                            ├─(OneToMany)─▶ PsolarEntity    (n painéis por casa)
                            └─(OneToMany)─▶ SoloEntity       (n solos por casa)
                                              │
                                              └─(OneToMany)─▶ IrrigadorEntity
                                                                │
                                                                └─(OneToMany)─▶ SessaoIrrigador
```

As enumerações que compõem o domínio são:

| Enumeração | Valores |
|---|---|
| `STATUS_OBJETOS` | `LIGADO`, `DESLIGADO`, `EM_MANUNTENCAO` |
| `RoleEnum` | `ADMIN`, `NORMAL`, `PRO` |
| `TiposDoSolo` | `SECO`, `MOLHADO` |

## 5. Execução em ambiente local

### 5.1 Pré-requisitos

- Java 21 (JDK)
- PostgreSQL em execução
- Docker (opcional, para execução em container)

### 5.2 Configuração do banco de dados

Crie uma instância PostgreSQL (configuração local esperada: `localhost:5432/neoenergy`, credenciais `postgres/postgres`). O esquema é gerado automaticamente pelo Hibernate mediante a diretiva `ddl-auto: update`.

### 5.3 Definição das credenciais

A conexão é construída programaticamente em `DataSourceConfig.java` a partir de variáveis de ambiente:

```bash
export SPRING_DATASOURCE_URL="jdbc:postgresql://localhost:5432/neoenergy"
export SPRING_DATASOURCE_USERNAME="postgres"
export SPRING_DATASOURCE_PASSWORD="postgres"
```

### 5.4 Inicialização

```bash
# Linux/macOS
./mvnw spring-boot:run

# Windows (PowerShell)
.\mvnw.cmd spring-boot:run
```

A aplicação torna-se disponível em `http://localhost:8080`.

### 5.5 Empacotamento

```bash
./mvnw clean package
java -jar target/NEO-ENERGY-0.0.1-SNAPSHOT.jar
```

## 6. Parametrização por variáveis de ambiente

**Obrigatórias em ambiente de produção:**

| Variável | Descrição |
|---|---|
| `SPRING_DATASOURCE_URL` | URL JDBC do PostgreSQL (`jdbc:postgresql://host:5432/db`) |
| `SPRING_DATASOURCE_USERNAME` | Usuário do banco de dados |
| `SPRING_DATASOURCE_PASSWORD` | Senha do banco de dados |
| `APP_JWT_SECRET` | Segredo do JWT codificado em Base64 (`openssl rand -base64 32`) |
| `APP_CORS_ALLOWED_ORIGINS` | Origens autorizadas no CORS (separadas por vírgula) |

**Opcionais (com valor padrão):**

| Variável | Padrão |
|---|---|
| `PORT` | `8080` (injetado automaticamente pelo Render) |
| `SPRING_JPA_DDL_AUTO` | `update` |
| `SPRING_JPA_SHOW_SQL` | `true` (recomenda-se `false` em produção) |
| `APP_JWT_EXPIRATION_MS` | `86400000` (24h) |
| `APP_JWT_REFRESH_EXPIRATION_MS` | `604800000` (7 dias) |
| `APP_JWT_ISSUER` | `neo-energy` |

## 7. Mecanismo de autenticação

A API opera de forma **stateless**. Após a autenticação, o cliente armazena o token e o transmite no cabeçalho de todas as requisições protegidas:

```
Authorization: Bearer <token>
```

Fluxo de autenticação:

```bash
# 1. Cadastro (público)
curl -X POST http://localhost:8080/usuarios \
  -H "Content-Type: application/json" \
  -d '{"nome":"Pedro","login":"pedro01","senha":"senhaForte123","email":"pedro@example.com"}'

# 2. Autenticação (público) → retorna { token, refreshToken, tipo, username, role }
curl -X POST http://localhost:8080/auth/login \
  -H "Content-Type: application/json" \
  -d '{"username":"pedro01","senha":"senhaForte123"}'

# 3. Requisição autenticada
curl http://localhost:8080/irrigador -H "Authorization: Bearer <token>"
```

Considerações de segurança:

- O *access token* (JWT) tem validade de **24 horas**; o *refresh token*, de **7 dias**, com rotação a cada chamada a `/auth/refresh`.
- São públicas apenas as rotas `POST /auth/**` e `POST /usuarios` (cadastro); as demais exigem token válido.
- As senhas são armazenadas com hash **BCrypt**.

## 8. Interface de endpoints

| Recurso | Caminho base |
|---|---|
| Autenticação | `POST /auth/login`, `/auth/refresh`, `/auth/logout` |
| Usuários | `/usuarios` |
| Casa | `/casa` |
| Painel Solar | `/painel_solar` |
| Solo | `/solo` |
| Irrigador | `/irrigador` (inclui `/{id}/ligar` e `/{id}/desligar`) |
| Sessões de irrigação | `/sessoes-irrigador` |

**Ciclo de irrigação** (funcionalidade central do sistema):

```bash
# Acionamento — o cliente informa se as condições climáticas são adequadas
POST /irrigador/{id}/ligar     { "climaApto": true }
# Desativação — encerra a sessão e acumula volume de água e duração
POST /irrigador/{id}/desligar
# Consulta ao histórico e à sessão em aberto
GET  /sessoes-irrigador/irrigador/{id}
GET  /sessoes-irrigador/irrigador/{id}/aberta
```

## 9. Implantação (Docker + Render)

O repositório contém um `Dockerfile` *multi-stage* — o estágio de build utiliza JDK e o Maven Wrapper, ao passo que o runtime emprega apenas o JRE, executado sob usuário não privilegiado. A plataforma Render reconhece automaticamente o runtime Docker, dispensando comandos manuais de build e inicialização.

```bash
# Build e execução local via Docker
docker build -t neo-energy .
docker run -p 8080:8080 \
  -e SPRING_DATASOURCE_URL="jdbc:postgresql://host:5432/db" \
  -e SPRING_DATASOURCE_USERNAME="user" \
  -e SPRING_DATASOURCE_PASSWORD="pass" \
  -e APP_JWT_SECRET="$(openssl rand -base64 32)" \
  neo-energy
```

> A plataforma Render disponibiliza a URL do PostgreSQL no formato `postgres://user:pass@host:5432/db`. É necessário convertê-la para `jdbc:postgresql://host:5432/db` e informar usuário e senha nas respectivas variáveis de ambiente.

## 10. Documentação complementar

A referência detalhada da API — abrangendo a totalidade dos endpoints, os *payloads*, as regras de negócio, os formatos de erro e as jornadas de uso destinadas à camada de front-end — encontra-se em **[`docs/MVP-API.md`](docs/MVP-API.md)**.

## 11. Autoria e créditos

Projeto desenvolvido na **UPX (Usina de Projetos Experimentais)** da **Facens**.

| Autor | Papel |
|---|---|
| **Pedro Cesar Camargo dos Santos** | Líder do grupo de UPX |
