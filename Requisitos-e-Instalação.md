# 3 - Requisitos e Instalação

## Introdução

Esta seção apresenta os requisitos e as etapas necessárias para instalar e preparar o ambiente de desenvolvimento do SQLReport Framework.

O framework foi desenvolvido em PHP e utiliza o banco de dados MySQL para executar consultas SQL e gerar relatórios automaticamente.

Siga os passos abaixo para configurar o ambiente e começar a utilizar o projeto.

## 3.1 - Requisitos necessários

Antes de iniciar a instalação, é necessário possuir os seguintes programas:

- **PHP:** linguagem utilizada no desenvolvimento do framework. É necessário **PHP 7.4 ou superior** (recomendado 8.x), com a extensão `pdo_mysql` habilitada.
- **MySQL:** sistema de gerenciamento de banco de dados utilizado para armazenar as informações.
- **Servidor local:** Apache, para executar o projeto localmente.
- **Git (opcional):** ferramenta para clonar o repositório. Também é possível baixar o projeto direto pelo navegador, sem o Git.
- **Editor de código:** recomendamos o Visual Studio Code para visualizar e editar os arquivos.

> **Recomendação:** para facilitar a configuração, você pode utilizar o **XAMPP**, que disponibiliza PHP, Apache e MySQL em um único pacote. As versões atuais do XAMPP já atendem ao requisito de versão do PHP.

## 3.2 - Instalação das ferramentas

### Passo 1 — Instalar o XAMPP

Acesse o site oficial do XAMPP e faça o download da versão compatível com o seu sistema operacional. Após o download, execute o instalador e siga as instruções apresentadas.

Site: https://www.apachefriends.org/

### Passo 2 — Instalar o Git (opcional)

O Git só é necessário se você preferir clonar o repositório. Para isso, acesse o site oficial do Git, baixe o instalador e conclua a instalação.

Site: https://git-scm.com/

### Passo 3 — Instalar o Visual Studio Code

Baixe e instale o Visual Studio Code, que será utilizado para acessar e editar os arquivos do projeto.

Site: https://code.visualstudio.com/

## 3.3 - Baixando o projeto

O projeto está disponível no repositório do GitHub como um arquivo compactado, o `SQLReport.zip`. Para que o Apache consiga executá-lo, ele precisa ficar dentro da pasta **htdocs** do XAMPP:

| Sistema operacional | Pasta htdocs padrão |
|---|---|
| Windows | `C:\xampp\htdocs` |
| Linux | `/opt/lampp/htdocs` |
| macOS | `/Applications/XAMPP/xamppfiles/htdocs` |

**Passo 1:** Acesse a página do arquivo no GitHub:

```text
https://github.com/Guilherme-Ol/Manual-Framework/blob/main/SQLReport.zip
```

**Passo 2:** Clique em **Download raw file** (ícone de download) para baixar o arquivo. Se preferir, use o link direto de download:

```text
https://github.com/Guilherme-Ol/Manual-Framework/raw/refs/heads/main/SQLReport.zip
```

**Passo 3:** Extraia o arquivo **dentro da pasta `htdocs`**. No Windows, clique com o botão direito no arquivo, escolha **Extrair tudo...** e, no campo de destino, **apague o final `\SQLReport` e deixe apenas `C:\xampp\htdocs`**. O zip já contém a pasta `SQLReport`, então, se o destino terminar em `\SQLReport`, ela ficará repetida.

**Passo 4:** Confira se a estrutura ficou assim:

```text
C:\xampp\htdocs\SQLReport\
├── config\
├── database\
├── public\
└── src\
```

O arquivo `C:\xampp\htdocs\SQLReport\public\index.php` deve existir. Se aparecer `SQLReport\SQLReport`, mova a pasta de dentro para `htdocs`.

> **Dica:** se preferir usar o Git, execute `git clone https://github.com/Guilherme-Ol/Manual-Framework.git` dentro de `htdocs`. O repositório traz o `SQLReport.zip`, que ainda precisa ser extraído. Nesse caso, o endereço de acesso passa a incluir a pasta `Manual-Framework` (por exemplo, `http://localhost/Manual-Framework/SQLReport/public/`).

## 3.4 - Preparando o ambiente

Após baixar o projeto, é necessário preparar os serviços que serão utilizados.

**Passo 1:** Abra o painel de controle do XAMPP.

**Passo 2:** Inicie os serviços:

- Apache;
- MySQL.

**Passo 3:** Verifique se os serviços foram iniciados corretamente. Os nomes ficam destacados em verde e aparecem os números das portas.

**Passo 4:** Certifique-se de que a extensão PDO do PHP e o driver PDO MySQL estejam habilitados, pois são necessários para a comunicação com o banco de dados. Para conferir:

1. No painel do XAMPP, ao lado de **Apache**, clique em **Config** e depois em **PHP (php.ini)**;
2. Procure a linha `extension=pdo_mysql`;
3. Se houver um `;` no início da linha, remova-o e salve o arquivo;
4. Reinicie o Apache.

No XAMPP padrão, essa extensão já vem habilitada.

## 3.5 - Configuração do banco de dados

Como o SQLReport Framework utiliza o MySQL, é necessário possuir um banco de dados configurado. O projeto já traz um banco de exemplo pronto para importação.

**Passo 1:** Abra o navegador e acesse:

```text
http://localhost/phpmyadmin
```

**Passo 2:** Importe o banco de exemplo. No phpMyAdmin, clique na aba **Importar**, escolha o arquivo `database/database.sql` dentro da pasta `SQLReport` (por exemplo, `C:\xampp\htdocs\SQLReport\database\database.sql`) e clique em **Importar** (no fim da página). Isso cria o banco `sqlreport` com as tabelas `clientes`, `produtos` e `pedidos` e alguns dados de exemplo.

**Passo 3:** Confira os dados de conexão. Abra o arquivo `config/database.php`, dentro da pasta `SQLReport`, no Visual Studio Code e utilize as informações correspondentes ao seu ambiente:

| Campo | Valor no XAMPP padrão |
|---|---|
| `host` (servidor) | `127.0.0.1` |
| `port` (porta) | `3306` |
| `database` (banco de dados) | `sqlreport` |
| `username` (usuário) | `root` |
| `password` (senha) | vazia |

> **Importante:** os dados de conexão devem corresponder às configurações do seu MySQL. Se você definiu uma senha para o usuário `root`, escreva-a no campo `password`. Se o MySQL usa outra porta (por exemplo, 3307), altere o campo `port`.

## 3.6 - Executando o projeto

Depois de concluir as configurações, podemos executar o projeto.

**Passo 1:** Certifique-se de que o Apache e o MySQL estejam iniciados.

**Passo 2:** Confirme que a pasta `SQLReport` está dentro do diretório `htdocs` do XAMPP.

**Passo 3:** Abra o navegador e acesse:

```text
http://localhost/SQLReport/
```

Esse endereço redireciona automaticamente para o arquivo de entrada do framework, o `public/index.php`. Se preferir, acesse-o diretamente:

```text
http://localhost/SQLReport/public/
```

Você verá a página inicial com a lista de relatórios disponíveis (Vendas, Clientes e Produtos).

## 3.7 - Verificando a instalação

Para confirmar que o ambiente está funcionando corretamente, verifique os seguintes pontos:

- O Apache e o MySQL estão iniciados no painel do XAMPP;
- A pasta `SQLReport` foi extraída dentro de `htdocs` (o arquivo `SQLReport\public\index.php` existe);
- O banco `sqlreport` foi importado e aparece no phpMyAdmin;
- O navegador abre a página inicial do framework, com a lista de relatórios;
- Ao abrir o **Relatório de Vendas**, a tabela aparece com dados (25 registros, em 3 páginas). Esse teste confirma que a conexão PDO com o MySQL está correta, pois a página inicial apenas lista os relatórios e não acessa o banco de dados.

Se todos os itens estiverem funcionando, o ambiente estará preparado para utilizar o SQLReport Framework.

## 3.8 - Considerações finais

Após concluir a instalação e a configuração do ambiente, o desenvolvedor estará pronto para conhecer e utilizar as funcionalidades do SQLReport Framework.

Recomendamos consultar a próxima seção do manual, [4 - Tutorial prático](https://github.com/Guilherme-Ol/Manual-Framework/wiki/Tutorial-pr%C3%A1tico), que apresenta um passo a passo sobre a configuração da conexão com o banco de dados e a criação de relatórios. Em caso de problemas durante a instalação, consulte também a tabela de erros comuns do tutorial (seção 4.6).

[[voltar | home]] 

[[Próximo passo | Tutorial prático]]
