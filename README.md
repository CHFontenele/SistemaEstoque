🛒 Sistema de Vendas – Banco de Dados Completo (MySQL/MariaDB)
<p align="center"> <img src="https://img.shields.io/badge/Status-Operacional-brightgreen" /> <img src="https://img.shields.io/badge/Database-MySQL%2FMariaDB-blue" /> <img src="https://img.shields.io/badge/Export-phpMyAdmin-orange" /> <img src="https://img.shields.io/badge/Version-1.0-lightgrey" /> </p>

Este repositório contém o dump completo do banco de dados utilizado em um Sistema de Vendas, incluindo estrutura, chaves estrangeiras, índices e dados de teste.
O objetivo é oferecer uma base sólida para projetos comerciais, acadêmicos ou de estudo envolvendo controle de clientes, produtos, vendas e parcelas.

📦 Estrutura Geral do Banco (sistemavendasdb)

O banco foi projetado seguindo boas práticas de modelagem, garantindo integridade relacional, normalização, AUTO_INCREMENT e charset UTF-8.

🔹 Tabelas Incluídas
🧍 Clientes – tb_clientes

Armazena todos os dados cadastrais dos clientes:

CPF, RG

Endereço completo

Contatos

Informações complementares

🏢 Fornecedores – tb_fornecedores

Cadastro de fornecedores:

CNPJ

Contatos

Endereços

Informações adicionais

👨‍💼 Funcionários – tb_funcionarios

Controla os usuários do sistema:

Nome, CPF, RG

Cargo

Nível de acesso (Administrador/Usuário)

Credenciais de acesso

📦 Produtos – tb_produtos

Catálogo de produtos:

Preço

Estoque

Fornecedor associado

🧾 Vendas – tb_vendas

Registro das vendas realizadas:

Cliente

Data

Total

Observações

🧮 Itens da Venda – tb_itensvendas

Itens vinculados a cada venda:

Produto

Quantidade

Subtotal

💳 Parcelas – tb_parcelas

Controle financeiro de pagamentos parcelados:

Valor total

Valor por parcela

Número de parcelas

Observações

🔗 Relacionamentos (Foreign Keys)

O banco foi estruturado com relacionalidade completa:

Tabela filha	Relacionamento	Tabela pai
tb_produtos.for_id	➜	tb_fornecedores.id
tb_vendas.cliente_id	➜	tb_clientes.id
tb_parcelas.cliente_id	➜	tb_clientes.id
tb_itensvendas.venda_id	➜	tb_vendas.id
tb_itensvendas.produto_id	➜	tb_produtos.id

Isso garante:
✔ Integridade dos dados
✔ Exclusão/edição consistente
✔ Relacionamentos claros para consultas SQL

🧰 Funcionalidades Suportadas pelo Banco

Cadastro de clientes, produtos, funcionários e fornecedores

Registro completo de vendas

Controle de estoque

Relacionamento de itens das vendas

Controle de parcelamento

Base pronta para integração com sistemas PHP/Java/Python

📥 Como importar o banco

Abra o phpMyAdmin

Crie um banco chamado sistemavendasdb

Acesse Importar

Selecione o arquivo .sql

Confirme a importação

Pronto! O banco estará funcional com estrutura, relacionamento e dados de teste.

📂 Conteúdo deste repositório
📁 /dump
 └── sistemavendasdb.sql  # Arquivo completo do banco
📄 README.md              # Documentação do projeto

✨ Observações

Dump gerado no phpMyAdmin 4.9.1

Servidor utilizado: MariaDB 10.4.8

Compatível com sistemas PHP, Java e frameworks ORM

🧑‍💻 Autor

Carlos Henrique Fontenele
🌐 LinkedIn: https://www.linkedin.com/in/carlos-henrique-aa1560217/
💻 Estudante de Engenharia da Computação
🚀 Focado em desenvolvimento Back-end, Banco de Dados e Java
