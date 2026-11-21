# 1 - Visão Geral

## 1.1 - O que é o SQLReport Framework?

O SQLReport Framework é um framework desenvolvido em **PHP** que tem como objetivo automatizar a geração de relatórios a partir de consultas SQL executadas em bancos de dados **MySQL**.

Sua principal finalidade é facilitar o trabalho dos desenvolvedores, oferecendo uma estrutura reutilizável para consultar dados, organizar informações e gerar relatórios sem precisar implementar toda a lógica manualmente para cada novo relatório.

O framework utiliza PHP para executar a lógica de programação, MySQL para armazenar os dados, PDO para estabelecer a conexão com o banco de dados e SQL para realizar as consultas. Os resultados são apresentados em tabelas HTML e podem ser exportados para arquivos CSV.

## 1.2 - Qual problema o framework resolve?

Em muitos sistemas, criar relatórios exige escrever códigos específicos para conectar ao banco de dados, executar consultas SQL, organizar os resultados, apresentar tabelas e permitir a exportação das informações.

Quando cada relatório é desenvolvido separadamente, ocorre a repetição de código, o que aumenta o tempo de desenvolvimento e dificulta a manutenção do sistema.

O SQLReport Framework resolve esse problema centralizando a lógica de geração dos relatórios em uma estrutura reutilizável. Assim, o desenvolvedor pode criar diferentes relatórios configurando as consultas SQL, os campos e os filtros necessários, sem precisar reescrever toda a lógica de funcionamento.

**Exemplo:** imagine que um sistema precise gerar relatórios de vendas, clientes e produtos. Em vez de criar toda a estrutura de cada relatório do zero, o desenvolvedor reutiliza os componentes do SQLReport Framework e modifica apenas as configurações necessárias para cada consulta.

Com o SQLReport, criar um novo relatório exige apenas adicionar um item de configuração (nome, descrição, consulta SQL e colunas), sem escrever nenhuma lógica nova.

## 1.3 - Quais são as principais tecnologias utilizadas?

O framework utiliza as seguintes tecnologias:

- **PHP:** linguagem responsável pela lógica de geração dos relatórios.
- **MySQL:** banco de dados utilizado para armazenar e consultar as informações.
- **PDO:** recurso do PHP utilizado para estabelecer conexões e executar consultas parametrizadas.
- **SQL:** linguagem utilizada para consultar os dados armazenados no banco.
- **HTML:** utilizado para apresentar os resultados em tabelas.
- **CSV:** formato utilizado para exportar os resultados dos relatórios.

## 1.4 - Quais são as principais funcionalidades?

O SQLReport Framework oferece as seguintes funcionalidades:

- configuração de relatórios (nome, descrição, consulta SQL e campos apresentados);
- execução de consultas SQL por meio de PDO;
- aplicação de filtros (texto, intervalo de valores e período);
- ordenação de resultados por colunas selecionadas;
- paginação para grandes conjuntos de registros;
- apresentação dos resultados em tabelas HTML, com formatação de números, datas e valores monetários;
- operações de resumo (contagem, soma, média, maior e menor valor);
- exportação dos dados para CSV, preservando os filtros utilizados.

Esses recursos tornam a criação de relatórios mais simples, organizada e padronizada.

## 1.5 - O que é necessário saber antes de utilizar o framework?

Para utilizar o SQLReport Framework, recomenda-se possuir conhecimentos básicos de:

- **PHP:** variáveis, funções e arrays (a configuração dos relatórios é feita com arrays).
- **SQL:** consultas `SELECT`, apelidos de colunas (`AS`), junções (`JOIN`) e agrupamentos (`GROUP BY`). Filtros, ordenação e paginação são aplicados automaticamente pelo framework, não sendo necessário escrevê-los na consulta.
- **MySQL:** tabelas, colunas e tipos de dados.
- **PDO:** noções de conexão com bancos de dados e consultas parametrizadas.
- **HTML:** noções de como os resultados são apresentados em páginas web.

Também é necessário possuir um ambiente de desenvolvimento com **PHP 7.4 ou superior** (recomendado 8.x) com a extensão `pdo_mysql`, servidor Apache e acesso a um banco de dados MySQL configurado. Consulte a seção [[Requisitos e Instalação](https://github.com/Guilherme-Ol/Manual-Framework/wiki/Requisitos-e-Instala%C3%A7%C3%A3o)](https://github.com/Guilherme-Ol/Manual-Framework/wiki/Requisitos-e-Instala%C3%A7%C3%A3o) para preparar o ambiente.

## 1.6 - Quais são os benefícios esperados?

Com o SQLReport Framework, espera-se reduzir a duplicação de código, agilizar a criação de novos relatórios, padronizar a apresentação das informações e facilitar a manutenção do sistema.

Além disso, a reutilização dos componentes permite desenvolver relatórios com diferentes finalidades sem precisar reprogramar toda a lógica central de geração.

Dessa forma, o SQLReport Framework busca oferecer uma solução prática e reutilizável para desenvolvedores que precisam gerar relatórios em aplicações PHP conectadas a bancos de dados MySQL.

[[voltar | home]]