# 3 - Requisitos e Instalação

## Introdução

Esta seção apresenta os requisitos e as etapas necessárias para instalar e preparar o ambiente de desenvolvimento do **SQLReport Framework**.

O framework foi desenvolvido em PHP e utiliza o banco de dados MySQL para executar consultas SQL e gerar relatórios automaticamente.

Siga os passos abaixo para configurar o ambiente e começar a utilizar o projeto.

## 3.1 - Requisitos necessários

Antes de iniciar a instalação, é necessário possuir os seguintes programas:

- **PHP:** Linguagem utilizada no desenvolvimento do framework.
- **MySQL:** Sistema de gerenciamento de banco de dados utilizado para armazenar as informações.
- **Servidor local:** Apache, para executar o projeto localmente.
- **Git:** Ferramenta utilizada para baixar o projeto do GitHub.
- **Editor de código:** Recomendamos o Visual Studio Code para visualizar e editar os arquivos.

**Recomendação:** Para facilitar a configuração, você pode utilizar o XAMPP, que disponibiliza PHP, Apache e MySQL em um único pacote.

## 3.2 - Instalação das ferramentas

### Passo 1 — Instalar o XAMPP

Acesse o site oficial do XAMPP e faça o download da versão compatível com seu sistema operacional.

Após o download, execute o instalador e siga as instruções apresentadas.

Site: https://www.apachefriends.org/

### Passo 2 — Instalar o Git

Acesse o site oficial do Git, baixe o instalador e conclua a instalação.

Site: https://git-scm.com/

### Passo 3 — Instalar o Visual Studio Code

Baixe e instale o Visual Studio Code, que será utilizado para acessar e editar os arquivos do projeto.

Site: https://code.visualstudio.com/

## 3.3 - Baixando o projeto

Com as ferramentas instaladas, podemos baixar o projeto diretamente do GitHub.

**Passo 1:** Abra o terminal do computador.

**Passo 2:** Acesse a pasta onde deseja armazenar o projeto.

**Passo 3:** Execute o comando abaixo:

```bash
git clone https://github.com/Guilherme-Ol/Manual-Framework.git
```

**Passo 4:** Entre na pasta do projeto:

```bash
cd Manual-Framework
```

Pronto! Os arquivos do repositório estarão disponíveis no computador.

## 3.4 - Preparando o ambiente

Após baixar o projeto, é necessário preparar os serviços que serão utilizados.

**Passo 1:** Abra o painel de controle do XAMPP.

**Passo 2:** Inicie os serviços:

- Apache;
- MySQL.

**Passo 3:** Verifique se os serviços foram iniciados corretamente.

**Passo 4:** Certifique-se de que a extensão PDO do PHP e o driver PDO MySQL estejam habilitados, pois são necessários para a comunicação com o banco de dados.

## 3.5 - Configuração do banco de dados

Como o SQLReport Framework utiliza o MySQL, é necessário possuir um banco de dados configurado.

**Passo 1:** Abra o navegador e acesse:

```text
http://localhost/phpmyadmin
```

**Passo 2:** Crie ou selecione o banco de dados que será utilizado pelo projeto.

**Passo 3:** Configure os dados de conexão com o banco, utilizando as informações correspondentes ao seu ambiente:

- Servidor: localhost
- Usuário: root (padrão em algumas instalações locais)
- Senha: conforme configurada no MySQL
- Banco de dados: nome do banco criado.

**Importante:** Os dados de conexão devem corresponder às configurações utilizadas pelo arquivo responsável pela conexão PDO do framework.

## 3.6 - Executando o projeto

Depois de concluir as configurações, podemos executar o projeto.

**Passo 1:** Certifique-se de que o Apache e o MySQL estejam iniciados.

**Passo 2:** Caso esteja utilizando o XAMPP, coloque a pasta do projeto dentro do diretório `htdocs`.

**Passo 3:** Abra o navegador e acesse:

```text
http://localhost/Manual-Framework/
```

Caso o projeto possua um arquivo de entrada específico, como `index.php`, acesse-o diretamente pelo navegador.

## 3.7 - Verificando a instalação

Para confirmar que o ambiente está funcionando corretamente, verifique os seguintes pontos:

- O PHP está instalado e funcionando.
- O Apache está iniciado.
- O MySQL está funcionando.
- A conexão PDO com o banco de dados foi configurada.
- O projeto foi baixado corretamente.
- O navegador consegue acessar a aplicação.

Se todos os itens estiverem funcionando, o ambiente estará preparado para utilizar o SQLReport Framework.

## 3.8 - Considerações finais

Após concluir a instalação e a configuração do ambiente, o desenvolvedor estará pronto para conhecer e utilizar as funcionalidades do SQLReport Framework.

Recomendamos consultar a próxima seção do manual, que apresenta um tutorial prático sobre a configuração da conexão com o banco de dados e a criação de relatórios.

[[voltar | home]]