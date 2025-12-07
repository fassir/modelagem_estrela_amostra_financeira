**Projeto: Modelagem em Star Schema - Financial Sample**

Este repositório documenta o processo para transformar a tabela única `Financial Sample` em um modelo em estrela (star schema) no Power BI. Abaixo estão os passos, dicas DAX/Power Query e instruções para salvar e enviar o projeto ao GitHub.

**Objetivo:**

- A partir da tabela original `Financial Sample` gerar uma tabela de fatos `F_Vendas` e dimensões: `D_Produtos`, `D_Produtos_Detalhes`, `D_Descontos`, `D_Detalhes`, `D_Calendário`. Manter uma cópia oculta de backup chamada `Financials_origem`.

**Passos principais**

- **1. Backup (modo oculto)**: criar `Financials_origem` como uma cópia da tabela fonte e marcar como oculta no modelo para preservação dos dados brutos.
- **2. Criar `D_Produtos` (agregação por produto)**: agregue por `ID_produto` e `Produto` e calcule as medidas agregadas.
- **3. Criar `D_Produtos_Detalhes` (nível transacional por produto)**: mantenha campos como `Discount Band`, `Sale Price`, `Units Sold`, `Manufactoring Price`.
- **4. Criar `D_Descontos`**: tabelinha com `ID_produto`, `Discount`, `Discount Band` (normalizar faixas de desconto).
- **5. Criar `D_Detalhes`**: mover atributos complementares (por exemplo: `Segment`, `Country`, `Salers`) que não entram em `D_Produtos`.
- **6. Criar `D_Calendário` com DAX**: usar `CALENDAR()` para gerar a dimensão de tempo e adicionar colunas de hierarquia.
- **7. Criar `F_Vendas`**: tabela fato contendo chaves e medidas (SK_ID, ID_Produto, Units Sold, Sales Price, Discount Band, Segment, Country, Salers, Profit, Date).
- **8. Índice de Produtos**: criar coluna/medida condicional classificando produtos por desempenho.
- **9. Reorganizar colunas**: renomear, alterar tipos, ocultar colunas de suporte e garantir chaves corretas.
- **10. Salvar e exportar**: salvar `.pbix`, exportar imagem do esquema em estrela e preparar commit/push para GitHub.

**Exemplos práticos (DAX e sugestões)**

- Criar `D_Calendário` (tabela calculada):

```
D_Calendario =
CALENDAR(
    MIN('Financial Sample'[Date]),
    MAX('Financial Sample'[Date])
)
```

Depois adicione colunas de hierarquia:

```
Year = YEAR([Date])
Quarter = "Q" & FORMAT([Date],"Q")
Month = FORMAT([Date],"YYYY-MM")
Day = DAY([Date])
```

- Exemplo: criar `D_Produtos` com agregações (tabela calculada):

```
D_Produtos =
SUMMARIZECOLUMNS(
    'Financial Sample'[ProductID],
    'Financial Sample'[Product],
    "AvgUnits", AVERAGE('Financial Sample'[Units Sold]),
    "AvgSales", AVERAGE('Financial Sample'[Sales Price]),
    "MedianSales", MEDIAN('Financial Sample'[Sales Price]),
    "MaxSales", MAX('Financial Sample'[Sales Price]),
    "MinSales", MIN('Financial Sample'[Sales Price])
)
```

- Exemplo: tabela fato `F_Vendas` (agregação por transação ou por agrupamento desejado):

```
F_Vendas =
SUMMARIZE(
    'Financial Sample',
    'Financial Sample'[SaleID],
    'Financial Sample'[ProductID],
    'Financial Sample'[Product],
    "UnitsSold", SUM('Financial Sample'[Units Sold]),
    "SalesPrice", AVERAGE('Financial Sample'[Sales Price]),
    "DiscountBand", MIN('Financial Sample'[Discount Band]),
    "Profit", SUM('Financial Sample'[Profit]),
    "Date", MIN('Financial Sample'[Date])
)
```

Observação: se você precisar de uma chave surrogate `SK_ID`, gere-a no Power Query usando índice ou em DAX com `RANKX`/`GENERATE` conforme o modelo.

- Exemplo de coluna condicional (Índice de Produtos) — alternativa como medida ou coluna calculada:

```
Indice_Produto =
SWITCH(
    TRUE(),
    [AvgUnits] > 1000, "Top Seller",
    [AvgUnits] > 500, "Good Seller",
    "Low Seller"
)
```

Se `AvgUnits` for uma medida, para usar na criação de coluna calculada utilize `CALCULATE(AVERAGE(...), ALLEXCEPT(...))` para obter o valor por produto.

**Como inserir os DAX no Power BI — Passo a passo (rápido e organizado)**

1) Preparação

- Abra o Power BI Desktop e carregue (Get Data) a tabela `Financial Sample`.
- Verifique os tipos de dados em `Transform data` (Power Query) e corrija datas, números e textos.

2) Criar tabela de backup (`Financials_origem`) — Power Query

- Em Power BI: `Home` > `Transform data` > Power Query Editor.
- Clique com o botão direito sobre a consulta da tabela fonte > `Duplicate` (Duplicar).
- Renomeie a nova consulta para `Financials_origem` e em `Home` clique em `Close & Apply`.
- No modelo, clique com o direito na tabela `Financials_origem` e marque `Hide in report view` (Ocultar) para não poluir os visuais.

3) Criar tabelas calculadas (DAX) — D_Calendário, D_Produtos e F_Vendas

- Vá para a aba `Model` (ou `Modelagem`) ou para a `Data view`.
- Clique em `Modeling` (Modelagem) > `New table` (Nova tabela).
- Cole o DAX completo da tabela que deseja criar e pressione Enter.

Exemplos:

- D_Calendario (tabela calculada):

```
D_Calendario =
ADDCOLUMNS(
    CALENDAR(
        MIN('Financial Sample'[Date]),
        MAX('Financial Sample'[Date])
    ),
    "Year", YEAR([Date]),
    "Quarter", "Q" & FORMAT([Date], "Q"),
    "Month", FORMAT([Date], "YYYY-MM"),
    "Day", DAY([Date])
)
```

- Dim_Segment

```Dim_Segment = 
DISTINCT('Financials_origem'[Segment])
```

- Dim_DiscountBand
```
Dim_DiscountBand = 
DISTINCT(
    SELECTCOLUMNS(
        'Financials_origem',
        "DiscountBand", 'Financials_origem'[Discount Band]
    )
)
```

- Dim_Country
```
Dim_Country = 
DISTINCT('Financials_origem'[Country])
```

- D_Produtos (tabela calculada):


```
D_Produtos =
SUMMARIZECOLUMNS(
    'Financial Sample'[ProductID],
    'Financial Sample'[Product],
    "AvgUnits", AVERAGE('Financial Sample'[Units Sold]),
    "AvgSales", AVERAGE('Financial Sample'[Sales Price]),
    "MedianSales", MEDIAN('Financial Sample'[Sales Price]),
    "MaxSales", MAX('Financial Sample'[Sales Price]),
    "MinSales", MIN('Financial Sample'[Sales Price])
)
```

- F_Vendas (tabela calculada — exemplo):

```
F_Vendas = 
SUMMARIZECOLUMNS(
    'Financials_origem'[Product],
    'Financials_origem'[Date],
    'Financials_origem'[Segment],
    'Financials_origem'[Country],
    'Financials_origem'[Discount Band],
    "UnitsSold", SUM('Financials_origem'[Units Sold]),
    "SalesPrice", AVERAGE('Financials_origem'[Sale Price]),
    "Profit", SUM('Financials_origem'[Profit])
)
```



![1765075568155](image/README/1765075568155.png)

Observações importantes:

- Se o Power BI reclamar de `MIN('Financial Sample'[Date])` na criação do `CALENDAR`, crie primeiro uma medida ou use literais de data temporariamente. Outra opção é definir limites fixos: `CALENDAR(DATE(2018,1,1), DATE(2020,12,31))` e depois ajustar.
- Prefira `SUMMARIZECOLUMNS()` quando possível (melhor comportamento com filtros atuais).

1) Criar colunas calculadas (por produto — Ex.: `Indice_Produto`)

- Selecione a tabela alvo (por exemplo `D_Produtos`) na `Data view`.
- Clique em `Modeling` > `New column` (Nova coluna).
- Cole a expressão DAX da coluna e pressione Enter.

Exemplo (coluna na `D_Produtos` que usa a coluna agregada `AvgUnits` criada na própria tabela calculada):

```
Indice_Produto =
SWITCH(
    TRUE(),
    D_Produtos[AvgUnits] > 1000, "Top Seller",
    D_Produtos[AvgUnits] > 500, "Good Seller",
    "Low Seller"
)
```

Se `AvgUnits` for uma medida (não coluna na tabela), crie uma coluna usando `CALCULATE(AVERAGE(...), ALLEXCEPT(...))` ou compute a agregação prévia com `SUMMARIZECOLUMNS`.

5) Criar medidas (ex.: Totais dinâmicos)

- Selecione a tabela onde deseja armazenar a medida (por exemplo `F_Vendas` ou uma tabela `Measures`).
- Clique em `Modeling` > `New measure` e cole a expressão DAX da medida.

Exemplo simples de medida:

```
Total Units = SUM('F_Vendas'[UnitsSold])
```

6) Gerar `SK_ID` (surrogate key) — Power Query (recomendado)

- Em `Home` > `Transform data` abra o Power Query Editor.
- Selecione a consulta `F_Vendas` (ou a tabela fonte antes de criar a tabela fato).
- `Add Column` > `Index Column` > `From 1` (gera uma coluna sequencial que pode ser seu `SK_ID`).
- Renomeie a coluna para `SK_ID` e clique em `Close & Apply`.

7) Ocultar/Organizar colunas e tabelas no modelo

- No `Model` view, arraste as tabelas para organizar o esquema em estrela (dimensões em volta, fato no centro).
- Clique com o botão direito em colunas que não devem aparecer para o usuário e selecione `Hide in report view`.

8) Validar e testar

- Crie visuais simples (tabela/matriz) comparando somas e contagens entre a fonte e as novas tabelas para validar integridade.

9) Salvar e exportar

- Salve o arquivo `.pbix` com um nome claro (`modelagem_star_financials.pbix`).
- Exporte uma imagem do diagrama (snipping tool ou `File > Export`), salve como `schema-star.png` e inclua no repositório.

10) Dicas rápidas

- Prefira criar tabelas agregadas com DAX quando precisar que os valores se atualizem dinamicamente com filtros.
- Use Power Query para transformações pesadas e para gerar `SK_ID`/índices estáveis.
- Documente cada passo no `README.md` e mantenha o `.pbix` atualizado com comentários nos passos do Power Query.

---

Atualizei este README com instruções passo-a-passo para inserir os DAX indicados. Ajuste nomes de colunas/tabelas conforme seu `Financial Sample` real antes de executar os códigos.

**Power Query vs DAX**

- Use Power Query para limpeza massiva, tipos de dados e criação da tabela `Financials_origem` (backup). É também o local adequado para mesclar e normalizar colunas.
- Use DAX (tabelas calculadas e medidas) para agregações dinâmicas, `D_Calendário` com `CALENDAR()` e medidas de negócio que serão usadas nos relatórios.

**Boas práticas de modelagem**

- Marque a tabela `Financials_origem` como oculta (Hidden) para que não interfira em visuais diretos.
- Tenha chaves consistentes entre `F_Vendas` e dimensões (por exemplo, `ID_Produto`).
- Sempre validar agregações (somatórios e médias) comparando com a fonte.

**Exportar o diagrama em estrela (imagem)**

- No Power BI Desktop: abrir `Model` view (Visão de Modelo), ajustar layout do star schema, depois use a ferramenta de captura (Snipping Tool) ou `File > Export > Export to PDF` e recorte a imagem do diagrama. Salve a imagem como `schema-star.png`.

**Salvar o projeto**

- Salve o arquivo do Power BI como `nome_projeto.pbix` (ex.: `modelagem_star_financials.pbix`).

**Exemplo rápido de fluxo de Git (PowerShell)**

```
git add modelagem_star_financials.pbix README.md schema-star.png
git commit -m "Add Power BI project: star schema + documentation"
git push origin main
```

Adapte o branch conforme seu repositório (ex.: `main` ou `master`).

**O que incluir no repositório**

- `modelagem_star_financials.pbix` — arquivo do Power BI (pode ser grande; confirme política de armazenamento do repo).
- `schema-star.png` — imagem do diagrama em estrela.
- `README.md` — este arquivo com instruções.

**O que escrever no README para recrutadores**

- Contexto do problema e objetivo.
- Lista de tabelas criadas e sua função no modelo (curta descrição para cada dimensão e fato).
- Principais funções DAX usadas (ex.: `CALENDAR()`, `SUMMARIZECOLUMNS()`, `AVERAGE()`, `MEDIAN()`, `SWITCH()` e `CALCULATE()`).
- Passos para reproduzir: limpeza no Power Query, criação das dimensões e fatos, criação do calendário e medidas.
- Observações sobre decisões de modelagem (por que normalizamos x, por que mantivemos backup oculta, como foi gerado SK_ID).
