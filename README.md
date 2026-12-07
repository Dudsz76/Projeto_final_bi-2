# Mortalidade por Arma de Fogo nos EUA — Dashboard Power BI (5 KPIs & 2 OKRs)

Projeto de Business Intelligence desenvolvido no **Power BI Desktop** utilizando o formato **Power BI Project (`.pbip`)** com modelo semântico em **TMDL** e relatório em **PBIR**. O painel monitora a evolução nacional e estadual das mortes por arma de fogo nos Estados Unidos (`2019`–`2024` e acumulado `TTM Jul/2025–Jun/2026*`, além da série histórica nacional de `1999`–`2025`), estruturado em **5 KPIs estratégicos** e **2 OKRs**.

---

## Capturas de Tela do Dashboard

> Substitua os caminhos abaixo pelas imagens capturadas no Power BI Desktop (ou arraste as imagens diretamente para o editor do GitHub). Recomenda-se salvar os prints na pasta `docs/images/`.

### 1. Visão Executiva (5 KPIs & 2 OKRs)
![Visão Executiva](docs/images/01-visao-executiva.png)
<!-- Caso prefira colar a imagem direto no GitHub, substitua a linha acima pela URL gerada pelo upload -->

### 2. Disparidade & Tendência Estadual (OKR 1 — KPI 4 e KPI 5)
![Disparidade e YoY - OKR 1](docs/images/02-disparidade-yoy-okr1.png)

### 3. Suicídios vs Homicídios (OKR 2 — KPI 2 e KPI 3)
![Suicídios vs Homicídios - OKR 2](docs/images/03-suicidios-homicidios-okr2.png)

### 4. Drill-Down Estadual
![Drill-Down Estadual](docs/images/04-drill-down-estadual.png)

### 5. Diagrama do Modelo Semântico (Star Schema)
![Modelo Semântico](docs/images/05-modelo-semantico.png)

---

## Fontes de Dados

Os dados estão armazenados na pasta [`data/`](data/):

| Arquivo | Linhas | Cobertura | Uso no Modelo |
| :--- | :---: | :--- | :--- |
| `data/firearm_deaths_state_year.csv` | 357 | 51 estados/DC × 7 períodos (`2019`–`2024` + `TTM July, 2025 to June, 2026`) | Base principal para `fato_deaths_state_year`, `dim_estados` e `dim_periodo` (KPIs 1–5 e OKRs 1–2) |
| `data/firearm_deaths_by_intent.csv` | 9.100 | `1999`–`2016` e `2019`–`2025` por intenção, sexo, faixa etária e raça/etnia | Série histórica nacional de longo prazo (`firearm_deaths_by_intent`) |
| `data/firearm_death_rates_provisional_quarterly.csv` | 2.360 | Trimestres provisórios (`2023`–`2025`, janela móvel de 12 meses) | Taxas provisórias trimestrais (`firearm_death_rates_provisional_quarterly`) |

---

## Principais Alterações Realizadas

Abaixo estão todas as correções estruturais, de ETL (Power Query M), de modelagem semântica (TMDL) e de visualização (PBIR) implementadas no projeto:

### 1. Correções nas Consultas Power Query (M)
- **Parsing correto de CSV (`QuoteStyle.Csv` e `Encoding=65001`)**: alterado de `QuoteStyle.None` para `QuoteStyle.Csv`, corrigindo a leitura de campos com vírgulas entre aspas, como `"TTM July, 2025 to June, 2026"` e `"Unintentional, legal intervention & undetermined (remainder)"`.
- **Cultura numérica (`"en-US"`) e tipos decimais (`type number`)**: corrigida a tipagem de taxas e percentuais que anteriormente estavam como `Int64.Type` sem cultura especificada (o que causava erro/distorção em decimais com ponto sob a cultura `pt-BR` do modelo).
- **Correção da coluna `period`**: ajustada de `Int64.Type` para `type text`, evitando falhas no período `"TTM July, 2025 to June, 2026"`.
- **Cálculo de população estimada (`population_est`)**: adicionada coluna calculada em `fato_deaths_state_year` a partir de `firearm_deaths` e `firearm_death_rate` (`Number.Round(([firearm_deaths] / [firearm_death_rate]) * 100000, 0)`), viabilizando taxas ponderadas por população nos recortes nacional, regional e de estados acima da média.
- **Tradução e enriquecimento de rótulos**: adicionadas `regiao_pt` em `dim_estados` (`Sul`, `Oeste`, `Centro-Oeste`, `Nordeste`), `period_label`, `period_order` e `tipo_dado` (`Definitivo` / `Provisório (TTM)`) em `dim_periodo`, e `intent_pt` em `firearm_deaths_by_intent`.

### 2. Refatoração da Modelagem Semântica (Star Schema)
- **Remoção de tabelas 1:1 redundantes**: removidas `dim_homicidios` e `dim_suicidio`, que dividiam o mesmo CSV em relacionamentos `1:1` bidirecionais e possuíam um desalinhamento de índice (`0..356` vs `1..357`) em `dim_estados`.
- **Tabela `dim_estados` deduplicada**: reduzida de 357 linhas repetidas para os **51 estados/DC únicos** (`Table.Distinct` em `state_abbr`), com `isKey` e `dataCategory: StateOrProvince`.
- **Nova dimensão `dim_periodo`**: criada com ordenação cronológica (`period_label` ordenado por `period_order` de `1` a `7`) para garantir ordenação correta em gráficos e cálculos temporais (YoY, 24 meses e 36 meses), inclusive para `TTM 25-26*`.
- **Relacionamentos limpos (`*:1`, direção única)**:
  - `fato_deaths_state_year[state_abbr]` → `dim_estados[state_abbr]`
  - `fato_deaths_state_year[period]` → `dim_periodo[period]`
- **Tabela dedicada de medidas (`_Medidas`)**: centralização de todas as medidas DAX organizadas em pastas por KPI e OKR, tratando valores suprimidos (`BLANK()`) em estados menores.
- **Limpeza do cache local**: remoção do arquivo obsoleto `.pbi/cache.abf` para permitir recarga limpa das chaves únicas no Power BI Desktop.

### 3. Construção do Relatório (PBIR — 4 Páginas, 49 Visuais)
- Criado layout em 4 páginas (`1280×720`) com identidade visual consistente, cabeçalhos executivos, filtros (slicers) padronizados no topo e visuais validados no schema `visualContainer/2.4.0`.

---

## 5 KPIs Implementados

| KPI | Indicador | Fórmula | Unidade | Meta | Medidas Principais em `_Medidas` |
| :---: | :--- | :--- | :--- | :--- | :--- |
| **1** | **Taxa de mortes por arma de fogo (total)** | `(Total de mortes ÷ População) × 100.000` | Mortes / 100 mil hab. | Reduzir 10% a.a. até a faixa de `10` a `11` por 100 mil (nível próximo a 2019) | `KPI 1 - Taxa Mortes Arma (100 mil)`, `KPI 1 - Meta Faixa 2019 (100 mil)`, `KPI 1 - Meta Anual (-10% a.a.)`, `KPI 1 - Distancia da Meta`, `KPI 1 - Status` |
| **2** | **Proporção de suicídios no total de mortes por arma** | `(Suicídios por arma ÷ Total de mortes por arma) × 100` | Percentual (`%`) | Acompanhar queda da taxa de suicídio por arma com meta de `-10%` em 2 anos | `KPI 2 - % Suicidios nas Mortes`, `KPI 2 - Taxa Suicidios (100 mil)`, `KPI 2 - Taxa Suicidios 24m Atras`, `KPI 2 - Meta Taxa Suicidios (-10% em 24m)`, `KPI 2 - Variacao Suicidios 24m (%)` |
| **3** | **Taxa de homicídios por arma de fogo** | `(Homicídios por arma ÷ População) × 100.000` | Homicídios / 100 mil hab. | Reduzir `15%` em 3 anos nos estados com taxa acima da média nacional | `KPI 3 - Taxa Homicidios (100 mil)`, `KPI 3 - Media Nacional Homicidios (100 mil)`, `KPI 3 - Taxa Homicidios Estados Acima Media`, `KPI 3 - Qtd Estados Acima da Media`, `KPI 3 - Meta (-15% em 36m)` |
| **4** | **Índice de disparidade estadual (Top 10 / Bottom 10)** | `Média dos 10 estados com maior taxa ÷ Média dos 10 com menor taxa` | Razão (`x`) | Reduzir a razão em `20%` em 5 anos | `KPI 4 - Media Top 10 Estados`, `KPI 4 - Media Bottom 10 Estados`, `KPI 4 - Indice Disparidade Estadual`, `KPI 4 - Meta 5 Anos (-20% vs 2019)`, `KPI 4 - Meta OKR 1 (2,50x)` |
| **5** | **Variação anual da taxa (YoY) por estado** | `((Taxa atual − Taxa anterior) ÷ Taxa anterior) × 100` | Percentual (`%`) | Variação negativa em pelo menos `80%` dos estados a cada ano | `KPI 5 - Variacao Anual Taxa (YoY %)`, `KPI 5 - Qtd Estados em Queda (YoY)`, `KPI 5 - % Estados em Queda (YoY)`, `KPI 5 - Meta (% Estados em Queda)`, `KPI 5 - Tendencia Estado` |

---

## 2 OKRs Implementados

### OKR 1 — Equidade entre Estados
> **Objetivo:** *Fazer com que viver em qualquer estado americano deixe de ser um fator de risco para morrer por arma de fogo.*
- **KR1:** Reduzir de `3,2x` para `2,5x` a razão entre as taxas dos 10 estados mais afetados e dos 10 menos afetados (**KPI 4**) → medidas `OKR 1 KR1 - Atual`, `OKR 1 KR1 - Meta`, `OKR 1 KR1 - Gap para Meta`, `OKR 1 KR1 - Progresso (%)`, `OKR 1 KR1 - Status`.
- **KR2:** Fazer com que `80%` dos estados apresentem variação anual negativa da taxa de mortes (**KPI 5**) → medidas `OKR 1 KR2 - Atual`, `OKR 1 KR2 - Meta`, `OKR 1 KR2 - Progresso (%)`, `OKR 1 KR2 - Status`.

### OKR 2 — Foco na Causa Principal
> **Objetivo:** *Proteger vidas com ações dirigidas à causa que mais mata, e não à que mais aparece no noticiário.*
- **KR1:** Reduzir em `10%` a taxa de suicídios por arma de fogo em 24 meses (**KPI 2**) → medidas `OKR 2 KR1 - Variacao 24m (%)`, `OKR 2 KR1 - Meta (%)`, `OKR 2 KR1 - Progresso (%)`, `OKR 2 KR1 - Status`.
- **KR2:** Reduzir em `15%` a taxa de homicídios por arma de fogo nos estados acima da média nacional em 36 meses (**KPI 3**) → medidas `OKR 2 KR2 - Variacao 36m (%)`, `OKR 2 KR2 - Meta (%)`, `OKR 2 KR2 - Progresso (%)`, `OKR 2 KR2 - Status`.

---

## Páginas do Dashboard

1. **`1. Visão Executiva`**
   - **Filtros:** `Período`, `Região`, `Tipo de Dado`, `Estado` + cartão indicador do período base ativo.
   - **Visuais:** 5 cartões destacados dos **5 KPIs**, painel dos **2 OKRs** (medidores `gauge` para o OKR 1 e cartões de variação 24m/36m para o OKR 2), gráfico de linha com a evolução nacional vs meta `10,50` e gráfico de colunas comparando as regiões.
2. **`2. Disparidade & YoY (OKR 1)`**
   - **Filtros:** `Período`, `Região`.
   - **Visuais:** cartões de Média Top 10, Média Bottom 10, Razão de Disparidade e Estados em Queda; evolução do Índice de Disparidade vs metas (`2,50x` e `-20%`); combo chart de `% de estados em queda YoY` vs meta `80%`; rankings estaduais por taxa e por variação YoY.
3. **`3. Suicídios vs Homicídios (OKR 2)`**
   - **Filtros:** `Período`, `Região`.
   - **Visuais:** cartões de `% Suicídios`, `Taxa de Suicídios`, `Taxa de Homicídios (Acima da Média)` e `Qtd Estados Acima da Média`; série histórica nacional (`1999`–`2025`) comparando suicídios vs homicídios; curvas de acompanhamento do OKR 2 KR1 (meta `-10%` em 24m) e OKR 2 KR2 (meta `-15%` em 36m); comparativo estadual de suicídios vs homicídios.
4. **`4. Drill-Down Estadual`**
   - **Filtros:** `Período`, `Região`, `Divisão Censo`, `Estado`, `Tipo de Dado`.
   - **Visuais:** tabela analítica detalhada estado a estado contendo volume de mortes, todos os 5 KPIs, classificações (`Acima da Média Nacional`, `Top 10` / `Bottom 10`) e tendência YoY.

---

## Estrutura do Repositório

```text
Trabalho_Final-BI2/
├── data/
│   ├── firearm_deaths_state_year.csv
│   ├── firearm_deaths_by_intent.csv
│   └── firearm_death_rates_provisional_quarterly.csv
├── docs/
│   └── images/                              # Coloque aqui os prints do dashboard
├── Trabalho_Final.Report/
│   └── definition/
│       ├── pages/                           # Definição das 4 páginas e 49 visuais (PBIR)
│       ├── report.json
│       └── version.json
├── Trabalho_Final.SemanticModel/
│   └── definition/
│       ├── tables/                          # Tabelas TMDL (_Medidas, dim_estados, dim_periodo, etc.)
│       ├── model.tmdl
│       └── relationships.tmdl
├── Trabalho_Final.pbip
└── README.md
```

---

## Como Abrir o Projeto

1. Instale o **Power BI Desktop** (versão com suporte a projetos `.pbip`, PBIR e TMDL — testado na versão de Novembro de 2025).
2. Clone o repositório e verifique o caminho dos arquivos CSV nas partições M caso mova a pasta do projeto (atualmente apontam para `C:\Users\55619\Desktop\Trabalho_Final-BI2\data\`).
3. Abra o arquivo `Trabalho_Final.pbip` no Power BI Desktop.
4. Caso solicitado, clique em **Aplicar alterações** / **Atualizar** para carregar os CSVs no cache local.

