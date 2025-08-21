# 🚀 Desafio Técnico - Arquitetura de Microserviços  

## 📌 Sobre o Projeto  
Este repositório contém a implementação de um **sistema de e-commerce** baseado em **arquitetura de microserviços**.  

A aplicação é composta por dois serviços principais — **Gestão de Estoque** e **Gestão de Vendas** — integrados via **API Gateway** e comunicação assíncrona com **RabbitMQ**.  

O objetivo é simular um ambiente escalável, seguro e robusto, aplicando boas práticas de **design de APIs REST** e **arquitetura distribuída**.  

---

## 🛠️ Tecnologias Utilizadas  
- **.NET Core (C#)**  
- **Entity Framework**  
- **RESTful API**  
- **RabbitMQ** (mensageria)  
- **JWT** (autenticação)  
- **SQL Server** (banco relacional)  
- **API Gateway**  

---

## 🏗️ Arquitetura do Sistema  

- **📦 Microserviço de Estoque**  
  - Cadastro e consulta de produtos.  
  - Atualização automática de quantidades após vendas.  

- **🛒 Microserviço de Vendas**  
  - Criação e consulta de pedidos.  
  - Integração com o serviço de estoque para validação.  

- **🌐 API Gateway**  
  - Ponto de entrada único, responsável por rotear requisições.  

- **📩 RabbitMQ**  
  - Comunicação assíncrona entre microserviços.  

- **🔑 JWT**  
  - Autenticação e autorização dos usuários.  

![Arquitetura](https://hermes.dio.me/files/assets/45346875-7aad-45d4-8845-feadf18488e5.png)  

---

## 🔑 Funcionalidades  

✔️ Cadastro e consulta de produtos.  
✔️ Criação e consulta de pedidos.  
✔️ Validação de estoque antes de confirmar vendas.  
✔️ Atualização do estoque via mensagens no RabbitMQ.  
✔️ Autenticação e autorização com JWT.  
✔️ Acesso centralizado por API Gateway.  

---


