# Olá, eu sou o João Paulo 👋

**Estudante de Ciência da Computação (UFU) • Desenvolvimento Backend, Cloud e Engenharia de Dados**

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square)](https://www.linkedin.com/in/joaopdramos/)
[![Gmail](https://img.shields.io/badge/Gmail-C14438?style=flat-square&logo=gmail&logoColor=white)](mailto:jotapaulo321@gmail.com)

---

## 👨‍💻 Sobre mim

- 🎓 Graduando em **Ciência da Computação** na **Universidade Federal de Uberlândia (UFU)**.
- ⚙️ Foco em **desenvolvimento backend** com **Java (Spring Boot)** e **Python (FastAPI)**, projetando APIs containerizadas, seguras e agnósticas de nuvem.
- 🗄️ Experiência prática com **PostgreSQL**, migrações versionadas (**Flyway**), processamento analítico com **DuckDB/Parquet** e object storage (**S3 / Cloudflare R2**).
- 🧪 Valorizo código testável e reprodutível — trabalhando com **Docker**, **Docker Compose** e testes automatizados (unitários, integração com **Testcontainers** e E2E).

---

## 🚀 Projetos em Destaque

### 🔹 [spring-product-api](https://github.com/joa1paulo/spring-product-api)
API REST e dashboard web para gerenciamento de catálogo de produtos, projetada para operar de forma 100% *cloud-agnostic*.

- **Arquitetura & Segurança:** Autenticação **JWT stateless** com controle de acesso por papel (**RBAC** — `USER`/`ADMIN`), respostas de erro padronizadas e precisão monetária (`BigDecimal` / `NUMERIC`).
- **Infra & Qualidade:** Migrações versionadas com **Flyway**, imagem **Docker multi-stage** (usuário non-root e `HEALTHCHECK`) e testes em 3 camadas (**JUnit 5**, **Mockito**, **Testcontainers** com PostgreSQL 16 e smoke test E2E).
- **Stack:** `Java 25` · `Spring Boot 4` · `PostgreSQL 16` · `Flyway` · `Docker` · `Testcontainers`

---

### 🔹 [contact-formatter-api](https://github.com/joa1paulo/contact-formatter-api)
Serviço web em FastAPI para normalização de telefones brasileiros (WhatsApp / E.164), padronização monetária (BRL) e gestão de listas em nuvem.

- **Engenharia & Performance:** Streaming I/O projetado para rodar com folga em containers de **512 MB de RAM**, persistência em **Parquet (ZSTD)** no **Cloudflare R2 / S3** e consultas analíticas/cruzamento de listas via **DuckDB**.
- **Infra & Qualidade:** Autenticação stateless por cookie assinado (**HMAC-SHA256**), ambiente local com **Docker Compose** (incluindo S3 compatível) e suíte com **126 testes automatizados** + verificação E2E.
- **Stack:** `Python 3.13` · `FastAPI` · `DuckDB` · `Cloudflare R2 / S3` · `Docker` · `Pytest`

---

### 🔹 [TurtleEye](https://github.com/joa1paulo/TurtleEye)
Ferramenta de análise de segurança desenvolvida em TypeScript e Node.js, utilizando detecção baseada em Regex e Fuzzer.

- **Stack:** `TypeScript` · `Node.js`

---

## 📚 Base Acadêmica e Fundamentos

| Repositório | Foco | Linguagem |
|---|---|---|
| [PadroesDeProjetoJava](https://github.com/joa1paulo/PadroesDeProjetoJava) | Implementação prática de Design Patterns | Java |
| [EstruturaDeDados](https://github.com/joa1paulo/EstruturaDeDados) | Estruturas de dados clássicas e algoritmos | C |
| [OS-Mutex-SpinLock](https://github.com/joa1paulo/OS-Mutex-SpinLock) | Concorrência e sincronização em Sistemas Operacionais | C |
| [InventarioMidiasFuncionalHaskell](https://github.com/joa1paulo/InventarioMidiasFuncionalHaskell) | Sistema de inventário sob o paradigma funcional | Haskell |
| [CLONE_UNO_JAVA](https://github.com/joa1paulo/CLONE_UNO_JAVA) | Programação Orientada a Objetos aplicada a um clone de UNO | Java |

---

## 🛠️ Tecnologias e Ferramentas

**Linguagens**  
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)
![C](https://img.shields.io/badge/C-00599C?style=for-the-badge&logo=c&logoColor=white)

**Backend & Dados**  
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=for-the-badge&logo=springboot&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=for-the-badge&logo=postgresql&logoColor=white)
![DuckDB](https://img.shields.io/badge/DuckDB-FFF000?style=for-the-badge&logo=duckdb&logoColor=black)
![Flyway](https://img.shields.io/badge/Flyway-CC0200?style=for-the-badge&logo=flyway&logoColor=white)

**Cloud, Infraestrutura & Qualidade**  
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge)
![Cloudflare R2](https://img.shields.io/badge/Cloudflare_R2-F38020?style=for-the-badge&logo=cloudflare&logoColor=white)
![Pytest](https://img.shields.io/badge/Pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)
![Git](https://img.shields.io/badge/Git-E44C30?style=for-the-badge&logo=git&logoColor=white)

---

## 🎓 Formação e Cursos

- **Bacharelado em Ciência da Computação** — *Universidade Federal de Uberlândia (UFU)* (Em andamento)
- ☁️ **[AWS Cloud Practitioner Essentials](./CERTIFICADOS/CLOUD%20PRACTICIONER%20ESSENTIALS.pdf)** — *AWS Training & Certification*
