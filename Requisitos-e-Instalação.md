<html>
<body>
<!--StartFragment--><html><head></head><body><h1>3 - Requisitos e Instalação</h1>
<h2>Introdução</h2>
<p>Esta seção apresenta os requisitos e as etapas necessárias para instalar e preparar o ambiente de desenvolvimento do SQLReport Framework.</p>
<p>O framework foi desenvolvido em PHP e utiliza o banco de dados MySQL para executar consultas SQL e gerar relatórios automaticamente.</p>
<p>Siga os passos abaixo para configurar o ambiente e começar a utilizar o projeto.</p>
<h2>3.1 - Requisitos necessários</h2>
<p>Antes de iniciar a instalação, é necessário possuir os seguintes programas:</p>
<ul>
<li><strong>PHP:</strong> linguagem utilizada no desenvolvimento do framework. É necessário <strong>PHP 7.4 ou superior</strong> (recomendado 8.x), com a extensão <code>pdo_mysql</code> habilitada.</li>
<li><strong>MySQL:</strong> sistema de gerenciamento de banco de dados utilizado para armazenar as informações.</li>
<li><strong>Servidor local:</strong> Apache, para executar o projeto localmente.</li>
<li><strong>Git:</strong> ferramenta utilizada para baixar o projeto do GitHub.</li>
<li><strong>Editor de código:</strong> recomendamos o Visual Studio Code para visualizar e editar os arquivos.</li>
</ul>
<blockquote>
<p><strong>Recomendação:</strong> para facilitar a configuração, você pode utilizar o <strong>XAMPP</strong>, que disponibiliza PHP, Apache e MySQL em um único pacote. As versões atuais do XAMPP já atendem ao requisito de versão do PHP.</p>
</blockquote>
<h2>3.2 - Instalação das ferramentas</h2>
<h3>Passo 1 — Instalar o XAMPP</h3>
<p>Acesse o site oficial do XAMPP e faça o download da versão compatível com o seu sistema operacional. Após o download, execute o instalador e siga as instruções apresentadas.</p>
<p>Site: https://www.apachefriends.org/</p>
<h3>Passo 2 — Instalar o Git</h3>
<p>Acesse o site oficial do Git, baixe o instalador e conclua a instalação.</p>
<p>Site: https://git-scm.com/</p>
<h3>Passo 3 — Instalar o Visual Studio Code</h3>
<p>Baixe e instale o Visual Studio Code, que será utilizado para acessar e editar os arquivos do projeto.</p>
<p>Site: https://code.visualstudio.com/</p>
<h2>3.3 - Baixando o projeto</h2>
<p>Com as ferramentas instaladas, podemos baixar o projeto diretamente do GitHub.</p>
<p>Para que o Apache consiga executar o projeto, ele precisa ficar dentro da pasta <strong>htdocs</strong> do XAMPP. Por isso, o download deve ser feito diretamente nela:</p>

Sistema operacional | Pasta htdocs padrão
-- | --
Windows | C:\xampp\htdocs
Linux | /opt/lampp/htdocs
macOS | /Applications/XAMPP/xamppfiles/htdocs


<blockquote>
<p><strong>Importante:</strong> os dados de conexão devem corresponder às configurações do seu MySQL. Se você definiu uma senha para o usuário <code>root</code>, escreva-a no campo <code>password</code>. Se o MySQL usa outra porta (por exemplo, 3307), altere o campo <code>port</code>.</p>
</blockquote>
<h2>3.6 - Executando o projeto</h2>
<p>Depois de concluir as configurações, podemos executar o projeto.</p>
<p><strong>Passo 1:</strong> Certifique-se de que o Apache e o MySQL estejam iniciados.</p>
<p><strong>Passo 2:</strong> Confirme que a pasta do projeto está dentro do diretório <code>htdocs</code> do XAMPP.</p>
<p><strong>Passo 3:</strong> Abra o navegador e acesse:</p>
<pre><code class="language-text">http://localhost/Manual-Framework/SQLReport/
</code></pre>
<p>Esse endereço redireciona automaticamente para o arquivo de entrada do framework, o <code>public/index.php</code>. Se preferir, acesse-o diretamente:</p>
<pre><code class="language-text">http://localhost/Manual-Framework/SQLReport/public/
</code></pre>
<p>Você verá a página inicial com a lista de relatórios disponíveis (Vendas, Clientes e Produtos).</p>
<h2>3.7 - Verificando a instalação</h2>
<p>Para confirmar que o ambiente está funcionando corretamente, verifique os seguintes pontos:</p>
<ul>
<li>O Apache e o MySQL estão iniciados no painel do XAMPP;</li>
<li>O projeto foi baixado corretamente e está dentro de <code>htdocs</code>;</li>
<li>O banco <code>sqlreport</code> foi importado e aparece no phpMyAdmin;</li>
<li>O navegador abre a página inicial do framework, com a lista de relatórios;</li>
<li>Ao abrir o <strong>Relatório de Vendas</strong>, a tabela aparece com dados (25 registros, em 3 páginas). Esse teste confirma que a conexão PDO com o MySQL está correta, pois a página inicial apenas lista os relatórios e não acessa o banco de dados.</li>
</ul>
<p>Se todos os itens estiverem funcionando, o ambiente estará preparado para utilizar o SQLReport Framework.</p>
<h2>3.8 - Considerações finais</h2>
<p>Após concluir a instalação e a configuração do ambiente, o desenvolvedor estará pronto para conhecer e utilizar as funcionalidades do SQLReport Framework.</p>
<p>Recomendamos consultar a próxima seção do manual, <a href="https://github.com/Guilherme-Ol/Manual-Framework/wiki/Tutorial-Pratico">4 - Tutorial prático</a>, que apresenta um passo a passo sobre a configuração da conexão com o banco de dados e a criação de relatórios. Em caso de problemas durante a instalação, consulte também a tabela de erros comuns do tutorial (seção 4.6).</p>
<p>[[voltar | home]]</p></body></html><!--EndFragment-->
</body>
</html># 3 - Requisitos e Instalação

## Introdução

Esta seção apresenta os requisitos e as etapas necessárias para instalar e preparar o ambiente de desenvolvimento do SQLReport Framework.

O framework foi desenvolvido em PHP e utiliza o banco de dados MySQL para executar consultas SQL e gerar relatórios automaticamente.

Siga os passos abaixo para configurar o ambiente e começar a utilizar o projeto.

## 3.1 - Requisitos necessários

Antes de iniciar a instalação, é necessário possuir os seguintes programas:

- **PHP:** linguagem utilizada no desenvolvimento do framework. É necessário **PHP 7.4 ou superior** (recomendado 8.x), com a extensão `pdo_mysql` habilitada.
- **MySQL:** sistema de gerenciamento de banco de dados utilizado para armazenar as informações.
- **Servidor local:** Apache, para executar o projeto localmente.
- **Git:** ferramenta utilizada para baixar o projeto do GitHub.
- **Editor de código:** recomendamos o Visual Studio Code para visualizar e editar os arquivos.

> **Recomendação:** para facilitar a configuração, você pode utilizar o **XAMPP**, que disponibiliza PHP, Apache e MySQL em um único pacote. As versões atuais do XAMPP já atendem ao requisito de versão do PHP.

## 3.2 - Instalação das ferramentas

### Passo 1 — Instalar o XAMPP

Acesse o site oficial do XAMPP e faça o download da versão compatível com o seu sistema operacional. Após o download, execute o instalador e siga as instruções apresentadas.

Site: https://www.apachefriends.org/

### Passo 2 — Instalar o Git

Acesse o site oficial do Git, baixe o instalador e conclua a instalação.

Site: https://git-scm.com/

### Passo 3 — Instalar o Visual Studio Code

Baixe e instale o Visual Studio Code, que será utilizado para acessar e editar os arquivos do projeto.

Site: https://code.visualstudio.com/

## 3.3 - Baixando o projeto

Com as ferramentas instaladas, podemos baixar o projeto diretamente do GitHub.

Para que o Apache consiga executar o projeto, ele precisa ficar dentro da pasta **htdocs** do XAMPP. Por isso, o download deve ser feito diretamente nela:

| Sistema operacional | Pasta htdocs padrão |
|---|---|
| Windows | `C:\xampp\htdocs` |
| Linux | `/opt/lampp/htdocs` |
| macOS | `/Applications/XAMPP/xamppfiles/htdocs` |

**Passo 1:** Abra o terminal do computador.

**Passo 2:** Acesse a pasta `htdocs` do XAMPP. Exemplo no Windows:

```bash
cd C:\xampp\htdocs
```

**Passo 3:** Execute o comando abaixo:

```bash
git clone https://github.com/Guilherme-Ol/Manual-Framework.git
```

**Passo 4:** Entre na pasta do projeto:

```bash
cd Manual-Framework
```

Pronto! Os arquivos do repositório estarão disponíveis no computador. O código do framework fica na pasta `SQLReport`.

> **Dica:** se você baixou o projeto em outro local, basta mover a pasta `Manual-Framework` para dentro de `htdocs`.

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

**Passo 2:** Importe o banco de exemplo. No phpMyAdmin, clique na aba **Importar**, escolha o arquivo `SQLReport/database/database.sql` do projeto e clique em **Importar** (no fim da página). Isso cria o banco `sqlreport` com as tabelas `clientes`, `produtos` e `pedidos` e alguns dados de exemplo.

**Passo 3:** Confira os dados de conexão. Abra o arquivo `SQLReport/config/database.php` no Visual Studio Code e utilize as informações correspondentes ao seu ambiente:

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

**Passo 2:** Confirme que a pasta do projeto está dentro do diretório `htdocs` do XAMPP.

**Passo 3:** Abra o navegador e acesse:

```text
http://localhost/Manual-Framework/SQLReport/
```

Esse endereço redireciona automaticamente para o arquivo de entrada do framework, o `public/index.php`. Se preferir, acesse-o diretamente:

```text
http://localhost/Manual-Framework/SQLReport/public/
```

Você verá a página inicial com a lista de relatórios disponíveis (Vendas, Clientes e Produtos).

## 3.7 - Verificando a instalação

Para confirmar que o ambiente está funcionando corretamente, verifique os seguintes pontos:

- O Apache e o MySQL estão iniciados no painel do XAMPP;
- O projeto foi baixado corretamente e está dentro de `htdocs`;
- O banco `sqlreport` foi importado e aparece no phpMyAdmin;
- O navegador abre a página inicial do framework, com a lista de relatórios;
- Ao abrir o **Relatório de Vendas**, a tabela aparece com dados (25 registros, em 3 páginas). Esse teste confirma que a conexão PDO com o MySQL está correta, pois a página inicial apenas lista os relatórios e não acessa o banco de dados.

Se todos os itens estiverem funcionando, o ambiente estará preparado para utilizar o SQLReport Framework.

## 3.8 - Considerações finais

Após concluir a instalação e a configuração do ambiente, o desenvolvedor estará pronto para conhecer e utilizar as funcionalidades do SQLReport Framework.

Recomendamos consultar a próxima seção do manual, [[4 - Tutorial prático](https://github.com/Guilherme-Ol/Manual-Framework/wiki/Tutorial-Pratico)](https://github.com/Guilherme-Ol/Manual-Framework/wiki/Tutorial-Pratico), que apresenta um passo a passo sobre a configuração da conexão com o banco de dados e a criação de relatórios. Em caso de problemas durante a instalação, consulte também a tabela de erros comuns do tutorial (seção 4.6).

[[voltar | home]]