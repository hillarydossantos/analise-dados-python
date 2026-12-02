# 🛒 Análise de Vendas e Comportamento de Clientes — E-commerce

Projeto de portfólio de **análise exploratória de dados com Python**: da base bruta "suja" até insights e recomendações
de negócio, passando por limpeza documentada, análise de vendas, estatística básica (bootstrap) e segmentação de clientes (RFM).

> ⚠️ **Os dados são 100% sintéticos.** Foram gerados por simulação (semente fixa) e **não representam uma empresa real**.
> Não há dados pessoais. Os *insights* demonstram o método de análise, não conclusões sobre um mercado real.
> Detalhes em [`data/DATA_DICTIONARY.md`](data/DATA_DICTIONARY.md).

**Stack:** Python · Pandas · NumPy · Matplotlib · Seaborn · Jupyter Notebook

---

## 🎯 Problema de negócio
Uma empresa fictícia de e-commerce quer entender seu desempenho comercial e o comportamento dos clientes para decidir
onde investir (estoque, marketing, logística, meios de pagamento e retenção).

**Perguntas respondidas:** faturamento, pedidos e ticket médio · produtos e categorias líderes · desempenho por região ·
sazonalidade mensal · formas de pagamento · recompra, concentração de receita (Pareto) e segmentação RFM.

## 📊 Principais resultados (base sintética, 2024–2025)

| Indicador | Resultado |
|---|---|
| Faturamento total | **R$ 3.349.881** |
| Pedidos | **8.113** |
| Ticket médio | **R$ 412,90** (IC 95% bootstrap: R$ 403 – R$ 423); mediana R$ 263,50 |
| Crescimento 2025 vs 2024 | **+11,9%** |
| Categoria líder | Eletrônicos (29,1% da receita), seguida de Moda (23,9%) |
| Região líder | Sudeste (44,7%) — mas ticket e gasto por cliente são quase iguais entre regiões (~4% de variação) |
| Sazonalidade | Novembro + Dezembro = **26,1%** da receita (2 meses = 16,7% se fosse uniforme) |
| Pagamento | Cartão de crédito 44,9% dos pedidos, Pix 30,7%, boleto 12,7%, débito 10,7%; diferenças de ticket **não** são claramente distintas (ICs se sobrepõem) |
| Recompra | **31,1%** dos clientes compraram ≥ 2 vezes; mediana de 161 dias entre compras |
| Concentração | 20% dos clientes geram **54,3%** da receita |

### Gráficos

| | |
|---|---|
| ![Faturamento mensal](reports/figures/07_faturamento_mensal.png) | ![Top produtos](reports/figures/03_top_produtos.png) |
| ![Receita por categoria](reports/figures/04_receita_categoria.png) | ![Desempenho por região](reports/figures/05_desempenho_regiao.png) |
| ![Formas de pagamento](reports/figures/08_formas_pagamento.png) | ![Pareto](reports/figures/10_pareto_clientes.png) |
| ![Segmentos RFM](reports/figures/11_segmentos_rfm.png) | ![Mix categoria x região](reports/figures/06_mix_categoria_regiao.png) |

## 🧹 Limpeza de dados (resumo das decisões)

A base bruta tem **13.517 linhas** e terminou com **13.016** (3,7% descartadas). Princípio adotado:
*corrigir quando for possível inferir com segurança; descartar quando não for; nunca inventar dados que alterem o faturamento.*

| Problema | Tratamento |
|---|---|
| 265 linhas duplicadas exatas | Removidas (e validado que não restam pares pedido × produto repetidos) |
| Datas em 2 formatos (`aaaa-mm-dd`, `dd/mm/aaaa`) | Conversão com formatos **explícitos** (evita ambiguidade dia/mês) |
| Categoria/região/pagamento com caixa, espaços e grafias diferentes | Padronização para a grafia mais frequente |
| Região, pagamento e cliente ausentes | Recuperados a partir de **outras linhas do mesmo pedido**; região também via UF (validado 1 UF → 1 região); pagamento restante = "Não informado" |
| Preço ausente / outlier (≈100× o normal) | Substituído pela **mediana do produto** (promoções reais de 5–20% preservadas) |
| Quantidade ausente, zero ou negativa (236 linhas) | **Descartadas** — imputar criaria faturamento artificial |

Todas as etapas têm justificativa no notebook e terminam com `assert`s de validação.

## 🗂️ Estrutura do repositório

```
ecommerce-sales-analysis/
├── data/
│   ├── raw/ecommerce_vendas_raw.csv          # base bruta (sintética, com problemas propositais)
│   ├── processed/ecommerce_vendas_clean.csv  # base tratada
│   └── DATA_DICTIONARY.md                    # origem dos dados e significado das colunas
├── notebooks/
│   └── analise_vendas_ecommerce.ipynb        # análise completa (etapas 1 a 5)
├── reports/figures/                          # gráficos exportados (PNG)
├── src/
│   └── generate_synthetic_data.py            # gerador reprodutível da base
├── requirements.txt
└── README.md
```

## ▶️ Como executar

```bash
git clone <url-do-seu-repositorio>
cd ecommerce-sales-analysis

python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt

# (opcional) regenerar a base bruta — é determinística (SEED = 42)
python src/generate_synthetic_data.py

jupyter notebook notebooks/analise_vendas_ecommerce.ipynb
```
Execute com **Kernel → Restart & Run All**. Os caminhos são relativos à pasta `notebooks/`.

## 🔁 Usando dados reais
O notebook foi pensado para aceitar uma base real de e-commerce com colunas equivalentes (pedido, cliente, data, produto,
categoria, quantidade, preço, região, pagamento). Uma opção pública conhecida é o *Brazilian E-Commerce Public Dataset by
Olist* (Kaggle) — exige juntar as tabelas de pedidos, itens, produtos, clientes e pagamentos e ajustar os nomes de colunas
na seção 2.2. Respeite a licença e os termos da fonte escolhida e cite-a no README.

## ⚠️ Limitações
- **Dados sintéticos:** padrões foram simulados (sazonalidade, crescimento, heterogeneidade de clientes).
- **Sem custo/margem:** faturamento ≠ lucro. **Sem devoluções, cancelamentos ou frete.**
- **Janela de 2 anos:** recência e recorrência dependem do período observado.
- **RFM por regras:** o limite de recência (180 dias) é ancorado no intervalo mediano entre compras, mas segue sendo uma escolha de negócio.
- **Correlação ≠ causalidade** (ex.: pagamento × ticket).

## 🔭 Próximos passos
Análise de cohort e CLV · análise de cesta de compras · previsão de demanda (séries temporais) · dashboard (Power BI/Streamlit).
