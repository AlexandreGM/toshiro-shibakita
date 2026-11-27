# 🐳 Docker: Utilização Prática no Cenário de Microsserviços

<p align="center">
  <strong>Comunicação entre serviços, balanceamento de carga e persistência de dados com Docker.</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker">
  <img src="https://img.shields.io/badge/Docker_Compose-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker Compose">
  <img src="https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white" alt="PHP">
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white" alt="MySQL">
  <img src="https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white" alt="Nginx">
</p>

---

## 📌 Sobre o Projeto

Projeto desenvolvido a partir do desafio proposto por **Denilson Bonatti**, na plataforma [DIO](https://www.dio.me/).

O objetivo é demonstrar, na prática, a utilização do Docker em um cenário de microsserviços, explorando conceitos importantes como:

- Comunicação entre serviços.
- Balanceamento de carga.
- Persistência de dados.
- Orquestração de containers.
- Integração entre aplicação e banco de dados.

## 🏗️ Arquitetura

A aplicação utiliza o Nginx como ponto de entrada, distribuindo as requisições entre três instâncias PHP. O MySQL é responsável pelo armazenamento dos dados.

```text
                  NGINX
                    |
          ---------------------
          |         |         |
        APP1      APP2      APP3
          |         |         |
          ---------------------
                    |
                  MYSQL
```

## 🛠️ Tecnologias Utilizadas

| Tecnologia | Finalidade |
|---|---|
| Docker | Containerização dos serviços |
| Docker Compose | Orquestração dos containers |
| PHP 8.2 | Desenvolvimento da aplicação |
| MySQL 8 | Gerenciamento do banco de dados |
| Nginx | Proxy reverso e balanceamento de carga |
| Linux (WSL Ubuntu) | Ambiente de desenvolvimento |

## 📂 Estrutura do Projeto

```text
📁 projeto-docker/
│
├── 📄 Dockerfile.php
├── 📄 docker-compose.yml
├── 📄 index.php
├── 📄 nginx.conf
└── 📄 banco.sql
```

| Arquivo | Descrição |
|---|---|
| `Dockerfile.php` | Define a imagem personalizada PHP com mysqli. |
| `docker-compose.yml` | Realiza a orquestração dos containers. |
| `index.php` | Contém a aplicação PHP. |
| `nginx.conf` | Configura o balanceamento de carga. |
| `banco.sql` | Define a estrutura inicial do banco de dados. |

## 🚀 Melhorias Implementadas

- [x] Remoção da dependência de IPs fixos da AWS.
- [x] Configuração de ambiente totalmente local.
- [x] Criação do Docker Compose.
- [x] Criação de volume persistente para o MySQL.
- [x] Balanceamento de carga entre múltiplas instâncias PHP.
- [x] Integração dos serviços através de rede Docker.
- [x] Automatização da criação da base de dados.

## ▶️ Como Executar

**1. Clone o repositório:**

```bash
git clone URL_DO_SEU_REPOSITORIO
```

**2. Entre na pasta do projeto:**

```bash
cd nome-do-projeto
```

**3. Construa e inicie os containers:**

```bash
docker compose up --build -d
```

**4. Acesse a aplicação:**

http://localhost:4500

**5. Para verificar os containers em execução:**

```bash
docker ps
```

**6. Para interromper os serviços:**

```bash
docker compose down
```

## 📚 Projeto Original

Este projeto foi desenvolvido com base no desafio proposto por Denilson Bonatti.

🔗 [Repositório original — toshiro-shibakita](https://github.com/denilsonbonatti/toshiro-shibakita)

---

## 👩‍💻 Autora

**Geice Mara**

Estudante de Tecnologia da Informação | Desenvolvimento de Software

<p align="left">
  <a href="https://github.com/AlexandreGM">
    <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub">
  </a>
</p>

---

<p align="center">
  ⭐ Projeto desenvolvido para consolidar conhecimentos em Docker, containers e arquitetura de microsserviços.
</p>