# 2 - Arquitetura do Framework

## 2.1 - Como o SQLReport Framework funciona?

O SQLReport Framework funciona por meio da integração entre PHP, MySQL, PDO e SQL. Cada tecnologia possui uma função dentro do processo de geração dos relatórios.

O PHP é responsável por controlar o funcionamento do framework, receber as configurações dos relatórios e os filtros, a ordenação e a página solicitados pelo usuário. Com base neles, o framework monta a consulta SQL e utiliza o PDO para estabelecer a conexão e executá-la, com parâmetros, no MySQL, que armazena as informações. Os filtros, a ordenação, a paginação e os cálculos de resumo são aplicados na própria consulta. Por fim, os dados são apresentados em tabelas HTML ou exportados para arquivos CSV.

### Analogia do funcionamento

O SQLReport Framework funciona como uma empresa especializada na produção de relatórios. Primeiro, o cliente informa qual relatório deseja. Em seguida, o setor responsável busca as informações no banco de dados, outro organiza e processa os dados e, por fim, o setor de apresentação entrega o resultado em uma tabela ou em um arquivo CSV. Cada setor possui uma função específica, mas todos trabalham juntos para produzir o relatório.

## 2.2 - Qual padrão de arquitetura é utilizado?

O SQLReport Framework utiliza uma arquitetura modular, baseada na separação de responsabilidades. Essa abordagem divide o sistema em módulos independentes, cada um responsável por uma funcionalidade específica.

Essa organização permite separar a conexão com o banco de dados, a configuração dos relatórios, o processamento das consultas, a aplicação dos filtros e a apresentação dos resultados.

Com essa divisão, as funcionalidades podem ser desenvolvidas, modificadas e atualizadas separadamente, sem a necessidade de alterar toda a estrutura do framework.

## 2.3 - Quais são os principais conceitos da arquitetura?

A arquitetura do SQLReport Framework é baseada em três conceitos principais:

**1. Modularização**

O framework é dividido em módulos responsáveis por diferentes funcionalidades. Cada módulo tem uma função específica, facilitando a organização do código, a manutenção e a identificação de possíveis erros.

**2. Reutilização de componentes**

A mesma estrutura interna é utilizada para gerar diferentes relatórios. Cada relatório possui suas próprias configurações, como nome, descrição, consulta SQL e campos apresentados, sem precisar criar uma nova implementação para cada caso.

**3. Separação de responsabilidades**

As operações são divididas conforme suas funções. A conexão com o banco de dados, a execução das consultas, a aplicação dos filtros, a organização dos resultados e a exportação dos arquivos ficam em partes distintas do projeto.

## 2.4 - Como o projeto é organizado?

Para facilitar o desenvolvimento e a manutenção, o SQLReport Framework é organizado em pastas e arquivos, separando as configurações, as funcionalidades principais, a apresentação e os recursos necessários para o funcionamento do sistema.

A estrutura do projeto é a seguinte:

```text
SQLReport/
├── config/
│   ├── database.php
│   └── reports.php
│
├── src/
│   ├── autoload.php
│   ├── Database/
│   │   └── Connection.php
│   ├── Report/
│   │   ├── ReportManager.php
│   │   ├── ReportConfig.php
│   │   └── ReportGenerator.php
│   ├── Query/
│   │   ├── QueryBuilder.php
│   │   └── QueryExecutor.php
│   ├── Filter/
│   │   └── FilterManager.php
│   ├── Sorting/
│   │   └── SortingManager.php
│   ├── Pagination/
│   │   └── PaginationManager.php
│   ├── Summary/
│   │   └── SummaryManager.php
│   ├── Export/
│   │   └── CsvExporter.php
│   ├── Table/
│   │   └── HtmlTable.php
│   ├── Formatting/
│   │   └── DataFormatter.php
│   └── Exception/
│       └── ReportException.php
│
├── public/
│   ├── index.php
│   └── assets/
│       └── style.css
│
├── database/
│   └── database.sql
│
├── index.php
├── composer.json
├── README.md
└── vendor/   (opcional)
```

### Responsabilidade de cada pasta

- **config:** armazena as configurações gerais do framework, incluindo os dados de conexão com o MySQL e as configurações dos relatórios.

- **src:** contém a lógica principal do framework, dividida em módulos. O arquivo `autoload.php` carrega as classes automaticamente, sem exigir o Composer.

- **src/Database:** responsável por estabelecer e gerenciar a conexão com o banco de dados utilizando PDO.

- **src/Report:** responsável pelo gerenciamento, configuração e geração dos relatórios.

- **src/Query:** responsável pela construção e execução das consultas SQL.

- **src/Filter:** reúne as funcionalidades de aplicação dos filtros nos dados consultados.

- **src/Sorting:** responsável pela ordenação dos resultados por colunas permitidas.

- **src/Pagination:** controla a divisão dos resultados em páginas.

- **src/Summary:** responsável pelas operações de resumo, como contagem, soma, média, maior e menor valor.

- **src/Export:** realiza a exportação dos resultados para arquivos CSV.

- **src/Table:** responsável pela apresentação dos resultados em tabelas HTML.

- **src/Formatting:** realiza a formatação de números, datas e valores monetários.

- **src/Exception:** reúne a classe utilizada para tratar erros e falhas durante a execução do framework.

- **public:** contém o arquivo principal de acesso ao sistema (`index.php`) e os arquivos utilizados na apresentação da interface.

- **database:** armazena os arquivos SQL necessários para preparar o banco de dados.

- **vendor:** armazena dependências externas, normalmente gerenciadas pelo Composer. É opcional, pois o framework funciona sem ele.

## 2.5 - Como os componentes se conectam?

O funcionamento do SQLReport Framework segue uma sequência de etapas, desde a configuração do relatório até a apresentação dos resultados.

```mermaid
flowchart TD
    A["Configuração do relatório"] --> B["ReportManager localiza o relatório"]
    B --> C["Leitura de filtros, ordenação e página"]
    C --> D["QueryBuilder monta a consulta SQL"]
    D --> E["Connection: conexão com MySQL via PDO"]
    E --> F["QueryExecutor executa a consulta"]
    F --> G{Dados prontos para saída}
    G --> H["HtmlTable: tabela HTML com paginação e resumo"]
    G --> I["CsvExporter: arquivo CSV com os filtros aplicados"]
```

Cada etapa tem uma responsabilidade dentro do processo. Primeiro, o relatório é localizado na configuração. Em seguida, o framework lê os filtros, a ordenação e a página solicitados e monta a consulta SQL correspondente, que é executada no banco por meio do PDO.

Os resultados são formatados (números, datas e valores monetários) e apresentados em uma tabela HTML, com paginação e resumo, ou exportados para um arquivo CSV com todos os registros filtrados.

Essa organização permite que diferentes relatórios utilizem o mesmo fluxo de funcionamento, modificando apenas suas configurações.

[[voltar | home]] 

[[Próximo passo | Requisitos e Instalação]]