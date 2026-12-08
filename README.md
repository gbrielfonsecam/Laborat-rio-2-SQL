<div align="center">

# 🗄️ Laboratório 2 de SQL — Análise de Vendas com JOIN

**Criação do banco `vendas_lab2_db` e cinco consultas relacionando clientes, produtos e pedidos**

![SQL](https://img.shields.io/badge/SQL-4479A1?style=for-the-badge)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Análise de Dados](https://img.shields.io/badge/An%C3%A1lise_de_Dados-2F81F7?style=for-the-badge)

</div>

---

## 📌 Contexto

Atividade de laboratório desenvolvida durante o **bootcamp de Análise de Dados da Generation Brasil**, com prática de SQL no **MySQL Workbench**: criação de banco e tabelas com chaves estrangeiras, inserção de dados e consultas de análise de vendas com `JOIN`.

## 🎯 Objetivo

Montar um pequeno banco de vendas e responder perguntas sobre ele: valor total de vendas por cliente, produto com maior quantidade vendida, receita por produto, pedidos por data e os três principais clientes em valor de vendas.

## 📁 O que tem no repositório

- [`SQL-08_Lab_SQL_2_Arquivo_Unico_PT.sql`](SQL-08_Lab_SQL_2_Arquivo_Unico_PT.sql) — arquivo único do laboratório, dividido em duas partes:
  - **Parte 0 — Preparação:** cria o banco `vendas_lab2_db` e as tabelas `produtos` (4 produtos), `clientes` (5 clientes) e `pedidos` (9 pedidos, de 2023-12-01 a 2023-12-09), com chaves estrangeiras de `pedidos` para `clientes` e `produtos`, e insere os dados
  - **Parte 1 — Tarefas:** as 5 consultas do laboratório, já respondidas

## 🧠 Conteúdos praticados

- Criação de banco e tabelas com `CREATE DATABASE`, `CREATE TABLE`, `PRIMARY KEY` e `FOREIGN KEY`
- Remoção de tabelas anteriores com `DROP TABLE IF EXISTS` e inserção de dados com `INSERT INTO`
- `INNER JOIN` com `ON` entre `pedidos` e `clientes` e entre `pedidos` e `produtos`
- Agregações com `SUM` (total de vendas, quantidade e receita) e `COUNT` (pedidos por data)
- Agrupamento com `GROUP BY` por cliente, por produto e por data do pedido
- Ordenação com `ORDER BY ... DESC` e limite com `LIMIT` (produto mais vendido e top 3 clientes)
- Apelidos de coluna com `AS`

## ▶️ Como abrir/executar

1. Abra o arquivo `SQL-08_Lab_SQL_2_Arquivo_Unico_PT.sql` no **MySQL Workbench** ou no MySQL Command Line Client.
2. Execute primeiro a **Parte 0** para criar o banco `vendas_lab2_db`, as tabelas e os dados.
3. Depois execute as consultas da **Parte 1**, uma de cada vez, para conferir cada resultado.

> ⚠️ A Parte 0 apaga e recria as tabelas `pedidos`, `clientes` e `produtos` desse banco, então rode-a apenas no ambiente de estudos.

## 🛠️ Ferramentas

- **SQL** — criação do banco e escrita das consultas
- **MySQL / MySQL Workbench** — execução do laboratório

---

<div align="center">

⭐ Projeto de **Gabriel Fonseca Mangueira** — analista de dados júnior em formação

Conecte-se comigo no [LinkedIn](https://www.linkedin.com/in/gabrielfonsecam/) 🤝

</div>
