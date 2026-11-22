<html>
<body>
<!--StartFragment--><html><head></head><body><h1>4 - Tutorial prático</h1>
<p><em>Configurando a conexão com o banco de dados e os relatórios</em></p>
<p>Neste tutorial você vai ver o SQLReport Framework funcionando com os <strong>dados de exemplo do próprio projeto</strong>. Ao final, você terá:</p>
<ol>
<li>Preparado o banco de dados;</li>
<li>Configurado a conexão com o MySQL;</li>
<li>Entendido como um relatório é configurado (usando o relatório de <strong>Vendas</strong>);</li>
<li>Testado filtros, ordenação, resumo e exportação para CSV;</li>
<li>Criado o seu próprio relatório, sem escrever lógica nova.</li>
</ol>
<blockquote>
<p><strong>Antes de começar:</strong> o ambiente precisa estar pronto conforme a seção <a href="https://github.com/Guilherme-Ol/Manual-Framework/wiki/Requisitos-e-Instala%C3%A7%C3%A3o">Requisitos e Instalação</a>: XAMPP instalado, <strong>Apache</strong> e <strong>MySQL</strong> iniciados e o projeto dentro da pasta <code>htdocs</code>.</p>
</blockquote>
<blockquote>
<p><strong>Observação:</strong> os caminhos de arquivos citados neste tutorial (<code>config/...</code>, <code>database/...</code>, <code>public/...</code>) são relativos à pasta <code>SQLReport</code> do projeto.</p>
</blockquote>
<hr>
<h2>4.1 - Passo 1: preparar o banco de dados</h2>
<p>O projeto traz um banco de exemplo no arquivo <code>database/database.sql</code>. Para importá-lo:</p>
<ol>
<li>Abra o phpMyAdmin: <code>http://localhost/phpmyadmin</code>;</li>
<li>Clique na aba <strong>Importar</strong>;</li>
<li>Em <strong>Escolher arquivo</strong>, selecione <code>database/database.sql</code>;</li>
<li>Clique em <strong>Importar</strong> (no fim da página).</li>
</ol>
<p>Isso cria o banco <code>sqlreport</code> com três tabelas:</p>

Tabela | Conteúdo | Registros
-- | -- | --
clientes | Nome, e-mail, cidade, estado e data de cadastro | 10
produtos | Nome, categoria e preço | 8
pedidos | Cliente, produto, quantidade, data e situação (Pago, Pendente, Enviado, Cancelado) | 25


<blockquote>
<p><strong>Dica de ouro:</strong> para ver o detalhe técnico de um erro durante os testes, abra <code>public/index.php</code> e mude <code>const SQLREPORT_DEBUG = false;</code> para <code>true</code>. Depois dos testes, <strong>volte para <code>false</code></strong>, para não expor detalhes do sistema.</p>
</blockquote>
<hr>
<p>[[voltar | home]]</p></body></html><!--EndFragment-->
</body>
</html># 4 - Tutorial prático

*Configurando a conexão com o banco de dados e os relatórios*

Neste tutorial você vai ver o SQLReport Framework funcionando com os **dados de exemplo do próprio projeto**. Ao final, você terá:

1. Preparado o banco de dados;
2. Configurado a conexão com o MySQL;
3. Entendido como um relatório é configurado (usando o relatório de **Vendas**);
4. Testado filtros, ordenação, resumo e exportação para CSV;
5. Criado o seu próprio relatório, sem escrever lógica nova.

> **Antes de começar:** o ambiente precisa estar pronto conforme a seção [[Requisitos e Instalação](https://github.com/Guilherme-Ol/Manual-Framework/wiki/Requisitos-e-Instala%C3%A7%C3%A3o)](https://github.com/Guilherme-Ol/Manual-Framework/wiki/Requisitos-e-Instala%C3%A7%C3%A3o): XAMPP instalado, **Apache** e **MySQL** iniciados e o projeto dentro da pasta `htdocs`.

> **Observação:** os caminhos de arquivos citados neste tutorial (`config/...`, `database/...`, `public/...`) são relativos à pasta `SQLReport` do projeto.

---

## 4.1 - Passo 1: preparar o banco de dados

O projeto traz um banco de exemplo no arquivo `database/database.sql`. Para importá-lo:

1. Abra o phpMyAdmin: `http://localhost/phpmyadmin`;
2. Clique na aba **Importar**;
3. Em **Escolher arquivo**, selecione `database/database.sql`;
4. Clique em **Importar** (no fim da página).

Isso cria o banco `sqlreport` com três tabelas:

| Tabela | Conteúdo | Registros |
|---|---|---|
| `clientes` | Nome, e-mail, cidade, estado e data de cadastro | 10 |
| `produtos` | Nome, categoria e preço | 8 |
| `pedidos` | Cliente, produto, quantidade, data e situação (Pago, Pendente, Enviado, Cancelado) | 25 |

> **Atenção:** o arquivo apaga e recria as tabelas `clientes`, `produtos` e `pedidos`, caso já existam. Não o importe em um banco com dados que você queira manter.

> **Dica:** se preferir usar o terminal, execute `mysql -u root -p < database/database.sql`.

---

## 4.2 - Passo 2: configurar a conexão com o banco

Abra o arquivo `config/database.php`. Com o XAMPP padrão ele já funciona sem alterações, mas é importante entender cada linha:

```php
return [
    'host'     => getenv('DB_HOST') ?: '127.0.0.1',
    'port'     => (int) (getenv('DB_PORT') ?: 3306),
    'database' => getenv('DB_NAME') ?: 'sqlreport',
    'username' => getenv('DB_USER') ?: 'root',
    'password' => getenv('DB_PASS') !== false ? getenv('DB_PASS') : '',
    'charset'  => 'utf8mb4',
];
```

| Linha | O que significa |
|---|---|
| `'host' => ... '127.0.0.1'` | Endereço do servidor MySQL. `127.0.0.1` é o seu próprio computador. |
| `'port' => ... 3306` | Porta do MySQL. A padrão é 3306. |
| `'database' => ... 'sqlreport'` | Nome do banco criado no Passo 1. **Precisa ser exatamente igual.** |
| `'username' => ... 'root'` | Usuário do MySQL. No XAMPP padrão é `root`. |
| `'password' => ... ''` | Senha do MySQL. No XAMPP padrão é **vazia**. |
| `'charset' => 'utf8mb4'` | Codificação de caracteres (para os acentos funcionarem). |

O trecho `getenv('DB_HOST') ?: '127.0.0.1'` quer dizer: "use a variável de ambiente `DB_HOST` se ela existir; caso contrário, use `127.0.0.1`". Assim, é possível mudar a conexão sem editar o código.

> **Se o seu MySQL tem senha**, escreva-a na linha `password`. Por exemplo: `'password' => 'minhasenha'`.

**Como testar a conexão:** a página inicial apenas lista os relatórios e não acessa o banco. A conexão é testada quando você abre um relatório (Passo 4). Se a tabela aparecer com dados, a conexão está funcionando.

---

## 4.3 - Passo 3: entender a configuração de um relatório

Todos os relatórios ficam no arquivo `config/reports.php`. Cada relatório é um item do array, e o framework cuida do resto. Veja o relatório de **Vendas** que já vem configurado:

```php
'vendas' => [
    'title' => 'Relatório de Vendas',
    'description' => 'Pedidos com cliente, produto e valor total.',
    'query' => <<<'SQL'
SELECT
    p.id                       AS pedido,
    c.nome                     AS cliente,
    c.cidade                   AS cidade,
    pr.nome                    AS produto,
    pr.categoria               AS categoria,
    p.quantidade               AS quantidade,
    pr.preco                   AS preco_unitario,
    (p.quantidade * pr.preco)  AS total,
    p.data_pedido              AS data_pedido,
    p.status                   AS status
FROM pedidos p
INNER JOIN clientes c  ON c.id  = p.cliente_id
INNER JOIN produtos pr ON pr.id = p.produto_id
SQL,
    'columns' => [
        'pedido'         => ['label' => 'Pedido', 'type' => 'int', 'summary' => ['count']],
        'cliente'        => ['label' => 'Cliente', 'filterable' => true],
        'cidade'         => ['label' => 'Cidade', 'filterable' => true, 'filter_mode' => 'exact'],
        'produto'        => ['label' => 'Produto', 'filterable' => true],
        'categoria'      => ['label' => 'Categoria', 'filterable' => true, 'filter_mode' => 'exact'],
        'quantidade'     => ['label' => 'Qtd.', 'type' => 'int', 'summary' => ['sum']],
        'preco_unitario' => ['label' => 'Preço unitário', 'type' => 'money'],
        'total'          => ['label' => 'Total', 'type' => 'money', 'filterable' => true, 'summary' => ['sum', 'avg', 'min', 'max']],
        'data_pedido'    => ['label' => 'Data', 'type' => 'date', 'filterable' => true],
        'status'         => ['label' => 'Status', 'filterable' => true, 'filter_mode' => 'exact'],
    ],
    'default_sort' => ['column' => 'data_pedido', 'direction' => 'desc'],
    'per_page' => 10,
],
```

**Explicando as linhas principais**

| Linha | O que faz |
|---|---|
| `'vendas' => [` | Cria o relatório. A palavra `vendas` é o **identificador** dele e aparece na URL (`?report=vendas`). |
| `'title'` | Nome mostrado na página. |
| `'description'` | Descrição curta mostrada na lista de relatórios. |
| `'query'` | A consulta SQL: um único `SELECT`, **sem ponto e vírgula no final**. Todo campo calculado precisa de um apelido (`AS total`). |
| `'columns'` | Campos que aparecerão na tabela. A chave (`pedido`, `cliente`...) deve ser **igual ao apelido** usado no `SELECT`. |
| `'label'` | Título da coluna na tabela. |
| `'type'` | Tipo do dado, usado na formatação: `text` (padrão), `int`, `float`, `money`, `date` ou `datetime`. |
| `'filterable' => true` | Cria um campo de filtro para a coluna. Texto filtra por trecho; número e data filtram por intervalo ("de" e "até"). |
| `'filter_mode' => 'exact'` | Faz o filtro de texto buscar o valor exato (bom para cidade, categoria e status). |
| `'summary'` | Resumos calculados sobre todos os registros filtrados: `count`, `sum`, `avg`, `min`, `max`. `sum` e `avg` só funcionam em colunas numéricas. |
| `'default_sort'` | Ordenação inicial: por data, da mais recente para a mais antiga. |
| `'per_page' => 10` | Quantidade de linhas por página. |

> **Importante:** você **não** precisa colocar `WHERE`, `ORDER BY` ou `LIMIT` no final do SQL para filtrar, ordenar ou paginar. O framework faz isso sozinho, de forma segura.

---

## 4.4 - Passo 4: abrir o relatório e testar os recursos

Com Apache e MySQL ligados, acesse (ajuste o caminho se a sua pasta for diferente):

```
http://localhost/Manual-Framework/SQLReport/public/
```

Você verá a lista de relatórios. Clique em **Relatório de Vendas** ou vá direto para:

```
http://localhost/Manual-Framework/SQLReport/public/?report=vendas
```

**Resultado esperado:** uma tabela com os pedidos, mais recentes primeiro, 10 por página (3 páginas no total, 25 registros), datas no formato `20/11/2025` e valores como `R$ 3.499,90`. No fim da página, o **Resumo** mostra, entre outros, a contagem de 25 pedidos e a soma do Total de **R$ 28.157,90**.

Agora experimente:

1. **Ordenar:** clique no título **Total**. Clique de novo para inverter a ordem.
2. **Filtro exato:** em **Status**, digite `Pago` e clique em **Filtrar**. O relatório passa a mostrar **15 registros**.
3. **Combinar filtros:** além do status `Pago`, digite `Cascavel` em **Cidade**. Sobram **6 registros**, e o resumo é recalculado só para eles (soma do Total: **R$ 9.078,00**; média: **R$ 1.513,00**).
4. **Intervalo de valores:** clique em **Limpar** e preencha **Total** de `1000` até `4000`. O resultado é de **8 registros**.
5. **Período:** clique em **Limpar** e preencha **Data** de `01/11/2025` até `15/11/2025`. O resultado é de **9 registros**.
6. **Exportar CSV:** com algum filtro ativo, clique em **Exportar CSV**. O arquivo baixado contém apenas os registros filtrados (não só a página atual) e abre no Excel com a acentuação correta.

> A segurança está embutida: os filtros usam parâmetros do PDO e a ordenação só aceita colunas declaradas em `columns`. Digitar comandos SQL nos campos não altera a consulta.

---

## 4.5 - Passo 5: criar o seu próprio relatório

Agora vem a melhor parte: criar um relatório novo **sem programar nenhuma lógica**. Vamos criar o **Pedidos por situação**, que agrupa os pedidos por status e soma os valores.

Abra `config/reports.php` e adicione o bloco abaixo dentro do `return [ ... ];`, **depois do último relatório e antes do `];` final**:

```php
    'pedidos_por_status' => [
        'title' => 'Pedidos por situação',
        'description' => 'Quantidade de pedidos e valor total para cada situação.',
        'query' => <<<'SQL'
SELECT
    p.status                       AS status,
    COUNT(*)                       AS qtd_pedidos,
    SUM(p.quantidade * pr.preco)   AS valor_total
FROM pedidos p
INNER JOIN produtos pr ON pr.id = p.produto_id
GROUP BY p.status
SQL,
        'columns' => [
            'status'      => ['label' => 'Situação', 'filterable' => true, 'filter_mode' => 'exact'],
            'qtd_pedidos' => ['label' => 'Pedidos', 'type' => 'int', 'summary' => ['sum']],
            'valor_total' => ['label' => 'Valor total', 'type' => 'money', 'summary' => ['sum']],
        ],
        'default_sort' => ['column' => 'valor_total', 'direction' => 'desc'],
    ],
```

**Explicando as linhas principais**

| Linha | O que faz |
|---|---|
| `COUNT(*) AS qtd_pedidos` | Conta quantos pedidos existem em cada grupo. |
| `SUM(p.quantidade * pr.preco) AS valor_total` | Soma o valor (quantidade × preço) de cada grupo. |
| `GROUP BY p.status` | Agrupa os pedidos por situação, gerando uma linha para cada status. |
| `'status' => [... 'filter_mode' => 'exact']` | A chave é igual ao apelido do `SELECT`. O filtro busca o valor exato da situação. |
| `'summary' => ['sum']` | Mostra, no resumo, a soma dos pedidos e a soma do valor total. |
| `'default_sort' => [... 'valor_total', 'desc']` | Começa pelas situações de maior valor. |

Salve o arquivo e atualize a página inicial: o novo relatório já aparece na lista. Abra-o e confira o resultado esperado:

| Situação | Pedidos | Valor total |
|---|---|---|
| Pago | 15 | R$ 13.505,10 |
| Enviado | 4 | R$ 8.258,40 |
| Pendente | 4 | R$ 4.745,90 |
| Cancelado | 2 | R$ 1.648,50 |

E no resumo: soma de Pedidos igual a 25 e soma do Valor total de R$ 28.157,90.

Ordenação, filtro, resumo, paginação e exportação para CSV já funcionam neste relatório, **sem nenhuma linha de código novo**. É essa a ideia do framework: o programador configura, e o framework gera.

---

## 4.6 - Erros comuns e como resolver

| O que aparece | Causa provável | Como resolver |
|---|---|---|
| **"Não foi possível conectar ao banco de dados"** | MySQL desligado, usuário ou senha incorretos, ou banco inexistente. | Confira se o MySQL está iniciado no XAMPP e revise `config/database.php`. Verifique se o banco `sqlreport` existe no phpMyAdmin. |
| **A extensão PHP "pdo_mysql" não está habilitada** | A extensão do PDO para MySQL está desativada. | No `php.ini`, remova o `;` da linha `extension=pdo_mysql` e reinicie o Apache. |
| **Erro de porta ao iniciar o MySQL ou o Apache** | Outro programa está usando a porta (3306 ou 80). | Feche o programa que usa a porta ou mude a porta no XAMPP. Se mudar a do MySQL (por exemplo, para 3307), altere `'port'` em `config/database.php`. |
| **"Relatório não encontrado"** | O identificador na URL não existe em `config/reports.php`. | Confira se o nome em `?report=vendas` é idêntico à chave do relatório (maiúsculas e minúsculas contam). |
| **"Erro ao executar a consulta do relatório"** | Tabela inexistente (o `database.sql` não foi importado), `;` no final do SQL ou coluna em `columns` que não existe no `SELECT`. | Refaça o Passo 1 (importação). Se já importou, rode o `SELECT` no phpMyAdmin, remova o ponto e vírgula e confira se cada chave de `columns` é igual ao apelido do `SELECT`. |
| **Mensagem começando com "Relatório 'nome': ..."** | A configuração do relatório tem um valor inválido (por exemplo, um `type` que não existe). | Leia a mensagem: ela diz qual campo corrigir. |
| **"Erro inesperado"** (ou página em branco) | Erro de sintaxe em `config/reports.php`, geralmente vírgula ou colchete faltando. | Verifique se há vírgula entre um relatório e outro e se o arquivo termina em `];`. Mude `SQLREPORT_DEBUG` para `true` em `public/index.php` para ver a mensagem. Veja também o log em `xampp/apache/logs/error.log`. |
| **Acentos estranhos (Ã©, Ã§)** | O banco foi criado sem `utf8mb4`. | Reimporte o `database.sql`, que já cria o banco com a codificação correta. |
| **"Nenhum registro encontrado"** | Os filtros estão restringindo demais. | Clique em **Limpar**. |

> **Dica de ouro:** para ver o detalhe técnico de um erro durante os testes, abra `public/index.php` e mude `const SQLREPORT_DEBUG = false;` para `true`. Depois dos testes, **volte para `false`**, para não expor detalhes do sistema.

---

[[voltar | home]]