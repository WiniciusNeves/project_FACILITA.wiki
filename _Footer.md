# Documentação Técnica do Projeto Facilita

## 📁 Índice

1. [Diagramas](#1-diagramas)  
2. [Backend](#2-backend)  
3. [Frontend](#3-frontend)  
4. [Glossário](#4-glossário)

---

## 1. Diagramas

### 1.1 Diagrama de Arquitetura Geral

O sistema Facilita foi projetado com foco em modularidade, escalabilidade e facilidade de manutenção, seguindo uma abordagem de **três camadas**:

- **Frontend Mobile (React Native - v18.3.1):** Interface para interação de clientes e prestadores.  
- **API Backend (NestJS - v11.1.2):** Camada de lógica de negócio, autenticação, e acesso ao banco.  
- **Banco de Dados (PostgreSQL):** Armazena informações estruturadas e persistentes da aplicação.

> A comunicação ocorre por meio de requisições HTTP RESTful, com TypeORM gerenciando o acesso ao banco.
![camadas_aplicacao](https://github.com/user-attachments/assets/26eb1488-2945-4feb-aad3-65acdad91792)


### 1.2 Diagrama de Entidade-Relacionamento (DER)
![der](https://github.com/user-attachments/assets/7f4cdb53-cd45-461d-9351-87dc877f78d4)

### 1.3 Diagramas de Fluxo de Funcionalidade
#### 1.3.1 Busca e Contratação de Serviços  
![fluxo_servicos](https://github.com/user-attachments/assets/fb31e2d5-b908-43fd-a958-38a506dee815)

#### 1.3.2 Cadastro de Usuário 
![fluxo_cadastro](https://github.com/user-attachments/assets/206d20c0-2f1c-433c-9931-0bbe3fa43e89)

#### 1.3.3 Publicação de Serviço 
![fluxo_profissional](https://github.com/user-attachments/assets/0f494466-120a-4e90-8197-f8a8ec112d3d)


---

## 2. Backend

### 2.1 Visão Geral da API Backend
- **Framework:** NestJS  
- **Funções:** Lógica de negócio, autenticação (JWT), integração com PostgreSQL  
- **ORM:** TypeORM

### 2.2 Arquitetura Modular

- **Controllers:** Rotas HTTP  
- **Services:** Lógica de negócio  
- **Repositories:** Acesso ao banco  
- **Entities:** Representação das tabelas  
- **DTOs:** Validação e transferência de dados

---
### 2.3 Funcionalidades-Chave

- Autenticação e autorização com JWT  
- Validação com decorators e pipes  
- Integração com PostgreSQL via TypeORM

---
### 2.4 Banco de Dados (PostgreSQL)

#### 2.4.1 Principais Entidades

- **usuarios** – nome, email, senha, etc.  
- **prestadores** – dados estendidos do usuário  
- **categorias** – tipos de serviços  
- **servicos** – detalhes dos serviços  
- **prestador_servicos** – mapeamento de serviços por prestador  
- **feedbacks** – notas e comentários dos usuários  
- **recomendacoes** – indicações feitas por usuários  
- **relatar_abuso** – canal de denúncia

#### 2.4.2 Características Técnicas

- `SERIAL` como tipo para PKs  
- `TIMESTAMP` para datas  
- Relacionamentos com FKs explícitas

#### 2.4.3 Ferramentas de Integração

- **TypeORM** para mapeamento  
- **Migrations** para versionamento  
- **Queries relacionais** com joins e filtros

---
## 3. Frontend

### 3.1 Visão Geral

- **Framework:** React Native (v0.79.2) + Expo  

---








