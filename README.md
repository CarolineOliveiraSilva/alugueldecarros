# 🚗 Sistema de Aluguel de Carros - Banco de Dados SQL

Este repositório contém o script SQL para a criação e população inicial do banco de dados `sistemaaluguelcarros`, desenvolvido como parte de um projeto de estudo e aprimoramento em SQL e MySQL.

## 🎯 Objetivo do Projeto

O objetivo principal deste projeto é simular um sistema básico de gestão para uma locadora de veículos, permitindo praticar e demonstrar habilidades em:
- **Design de Banco de Dados:** Modelagem de tabelas para clientes, inventário de veículos e marcas.
- **Consultas SQL (DQL):** Recuperação e análise de dados complexos.
- **Manipulação de Dados (DML):** Inserção, atualização e exclusão de registros.
- **Gerenciamento de Schemas:** Criação e manutenção de tabelas e relacionamentos.

## 🛠️ Tecnologias Utilizadas

- **Sistema Gerenciador de Banco de Dados (SGBD):** MySQL
- **Ferramenta de Desenvolvimento:** MySQL Workbench
- **Linguagem:** SQL (Structured Query Language)

## 📊 Estrutura do Banco de Dados

O banco de dados `sistemaaluguelcarros` é composto pelas seguintes tabelas:

1.  **`clientes`**: Armazena informações dos clientes da locadora.
    - `id` (PK): Identificador único do cliente.
    - `nome`: Nome do cliente.
    - `sobrenome`: Sobrenome do cliente.
    - `endereco`: Endereço completo do cliente.
    - `data_cadastro` (Exemplo): Data de cadastro do cliente.
    
2.  **`marcas`**: Contém o registro das marcas de veículos disponíveis.
    - `id` (PK): Identificador único da marca.
    - `nome`: Nome da marca (ex: 'BMW', 'Fiat').

3.  **`inventario`**: Detalhes dos veículos disponíveis para aluguel.
    - `id` (PK): Identificador único do veículo.
    - `modelo`: Modelo do carro (ex: 'Série 3', 'Cronos').
    - `transmissao`: Tipo de transmissão (ex: 'Automática', 'Manual').
    - `motor`: Especificação do motor (ex: '2.0 Turbo', '1.0').
    - `combustivel`: Tipo de combustível (ex: 'Gasolina', 'Flex').
    - `marcas_id` (FK): Chave estrangeira para `marcas.id`.

## 🚀 Como Usar este Banco de Dados

Para recriar este banco de dados em seu ambiente local (MySQL):

1.  **Baixe o Arquivo:** Faça o download do arquivo `alugueldecarros.sql` deste repositório.
2.  **Abra no MySQL Workbench:** Abra o MySQL Workbench e crie uma nova conexão ou abra uma existente.
3.  **Execute o Script:** No MySQL Workbench, vá em `File > Open SQL Script...` e selecione o arquivo `alugueldecarros.sql`.
4.  **Execute:** Clique no ícone de raio (Execute) para rodar todas as instruções do script. Isso irá criar o schema `sistemaaluguelcarros` (se não existir), as tabelas e populará os dados iniciais.

## ✨ Exemplos de Consultas SQL

Aqui estão alguns exemplos de consultas que podem ser executadas neste banco de dados:

* **Contar quantos carros cada marca possui:**
    ```sql
    SELECT m.nome, COUNT(i.id) AS Total_Carros
    FROM inventario AS i
    JOIN marcas AS m ON i.marcas_id = m.id
    GROUP BY m.nome
    ORDER BY Total_Carros DESC;
    ```
* **Listar carros esportivos ou econômicos:**
    ```sql
    SELECT modelo, motor, transmissao, combustivel
    FROM inventario
    WHERE (motor = '2.0 Turbo' AND transmissao = 'Automática')
    OR (motor = '1.0' AND combustivel = 'Flex');
    ```

## 🤝 Contribuições

Sinta-se à vontade para explorar, sugerir melhorias ou adicionar novas funcionalidades.

---
**Desenvolvido por:** [Seu Nome - Caroline Oliveira Silva]
**LinkedIn:** [Link para o seu perfil do LinkedIn]
