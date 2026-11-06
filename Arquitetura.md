2 - Arquitetura do Framework

2.1 - Como o SQLReport Framework funciona?

O SQLReport Framework funciona por meio da integração entre PHP, MySQL, PDO e SQL. Cada tecnologia possui uma função dentro do processo de geração dos relatórios.

O PHP é responsável por controlar o funcionamento do framework, receber as configurações dos relatórios e executar as operações necessárias. O PDO é utilizado para estabelecer a conexão com o banco de dados e preparar e executar as consultas SQL, que buscam as informações armazenadas no MySQL.

Após a execução das consultas, os resultados são processados pelo framework, permitindo a aplicação de filtros, ordenações, paginação e cálculos de resumo. Por fim, os dados podem ser apresentados em tabelas HTML ou exportados para arquivos CSV.

2.2 - Qual padrão de arquitetura será utilizado?

O SQLReport Framework utilizará uma arquitetura modular, baseada na separação de responsabilidades. Essa abordagem divide o sistema em módulos independentes, cada um responsável por uma funcionalidade específica.

Essa organização permite separar a conexão com o banco de dados, a configuração dos relatórios, o processamento das consultas, a aplicação dos filtros e a apresentação dos resultados.

Com essa divisão, as funcionalidades poderão ser desenvolvidas, modificadas e atualizadas separadamente, sem a necessidade de alterar toda a estrutura do framework.

2.3 - Quais são os principais conceitos da arquitetura?

A arquitetura do SQLReport Framework será baseada em três conceitos principais:

1. Modularização

O framework será dividido em módulos responsáveis por diferentes funcionalidades. Cada módulo terá uma função específica, facilitando a organização do código, a manutenção e a identificação de possíveis erros.

2. Reutilização de componentes

A mesma estrutura interna será utilizada para gerar diferentes relatórios. Cada relatório poderá possuir suas próprias configurações, como nome, descrição, consulta SQL e campos apresentados, sem precisar criar uma nova implementação para cada caso.

3. Separação de responsabilidades

As operações serão divididas conforme suas funções. A conexão com o banco de dados, a execução das consultas, a aplicação dos filtros, a organização dos resultados e a exportação dos arquivos ficarão em partes distintas do projeto.

2.4 - Como o projeto será organizado?

Para facilitar o desenvolvimento e a manutenção, o SQLReport Framework será organizado em pastas e arquivos, separando as configurações, as funcionalidades principais, a apresentação e os recursos necessários para o funcionamento do sistema.

A estrutura planejada será a seguinte:
SQLReport/
|
|-- config/
|   |-- database.php
|   `-- reports.php
|
|-- src/
|   |-- Database/
|   |   `-- Connection.php
|   |
|   |-- Report/
|   |   |-- ReportManager.php
|   |   |-- ReportConfig.php
|   |   `-- ReportGenerator.php
|   |
|   |-- Query/
|   |   |-- QueryBuilder.php
|   |   `-- QueryExecutor.php
|   |
|   |-- Filter/
|   |   `-- FilterManager.php
|   |
|   |-- Sorting/
|   |   `-- SortingManager.php
|   |
|   |-- Pagination/
|   |   `-- PaginationManager.php
|   |
|   |-- Summary/
|   |   `-- SummaryManager.php
|   |
|   |-- Export/
|   |   `-- CsvExporter.php
|   |
|   |-- Table/
|   |   `-- HtmlTable.php
|   |
|   |-- Formatting/
|   |   `-- DataFormatter.php
|   |
|   `-- Exception/
|       `-- ReportException.php
|
|-- public/
|   |-- index.php
|   `-- assets/
|
|-- database/
|   `-- database.sql
|
`-- vendor/
Responsabilidade de cada pasta

config: armazenará as configurações gerais do framework, incluindo os dados de conexão com o MySQL e as configurações dos relatórios.

src: conterá a lógica principal do framework, dividida em módulos.

Database: será responsável por estabelecer e gerenciar a conexão com o banco de dados utilizando PDO.

Report: ficará responsável pelo gerenciamento, configuração e geração dos relatórios.

Query: será responsável pela construção e execução das consultas SQL.

Filter: reunirá as funcionalidades de aplicação dos filtros nos dados consultados.

Sorting: ficará responsável pela ordenação dos resultados por colunas permitidas.

Pagination: controlará a divisão dos resultados em páginas.

Summary: ficará responsável pelas operações de resumo, como contagem, soma, média, maior e menor valor.

Export: realizará a exportação dos resultados para arquivos CSV.

Table: será responsável pela apresentação dos resultados em tabelas HTML.

Formatting: realizará a formatação de números, datas e valores monetários.

Exception: reunirá as classes utilizadas para tratar erros e falhas durante a execução do framework.

public: conterá o arquivo principal de acesso ao sistema e os arquivos utilizados na apresentação da interface.

database: armazenará os arquivos SQL necessários para preparar o banco de dados.

vendor: armazenará as dependências externas utilizadas pelo projeto, normalmente gerenciadas pelo Composer.

2.5 - Como os componentes se conectam?

O funcionamento do SQLReport Framework seguirá uma sequência de etapas, desde a configuração do relatório até o processamento e a apresentação dos resultados.

       Configuração do relatório
                  |
                  v
       Gerenciamento do relatório
                  |
                  v
       Construção da consulta SQL
                  |
                  v
        Conexão com o MySQL
              (PDO)
                  |
                  v
         Execução da consulta
                  |
                  v
       Processamento dos resultados
                  |
                  v
        Filtros e ordenação
                  |
                  v
             Paginação
                  |
                  v
        Dados prontos para saída
             /          \
            v            v
     Apresentação     Exportação
        HTML             CSV

Cada etapa terá uma responsabilidade dentro do processo. Primeiro, o relatório será configurado. Em seguida, o framework preparará a consulta e utilizará o PDO para executá-la no banco de dados.

Os resultados serão processados conforme as opções selecionadas, podendo receber filtros, ordenações e paginação. Por fim, os dados poderão ser apresentados ao usuário em uma tabela HTML ou exportados para um arquivo CSV.

Essa organização permite que diferentes relatórios utilizem o mesmo fluxo de funcionamento, modificando apenas suas configurações.
[[voltar | home]]