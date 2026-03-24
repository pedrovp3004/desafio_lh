# 🚢 LH Nautical: Inteligência de Dados e Diagnóstico Operacional

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white" alt="Pandas">
  <img src="https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" alt="Power BI">
  <img src="https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white" alt="Jupyter">
</p>

## 📝 Descrição do Projeto
Este projeto foi desenvolvido para a **LH Nautical** com o objetivo de centralizar e sanear dados operacionais fragmentados. O trabalho percorre todo o pipeline de dados: desde a extração de bases brutas (CRM, Vendas, Custos e Produtos), passando por um rigoroso processo de **ETL com Python**, até a entrega de dashboards estratégicos e um relatório executivo de diagnóstico.

## 🚀 Funcionalidades e Etapas
- [x] **Normalização de CRM:** Saneamento de 49 clientes ativos, validação de e-mails e mapeamento geográfico.
- [x] **Consolidação de Vendas:** Processamento de 9.895 pedidos (2023-2024).
- [x] **Tratamento de Custos:** Conversão e ajuste de registros históricos de importação em USD.
- [x] **Business Intelligence:** Dashboard interativo com KPIs de Receita (R$ 2,61 Bi) e Ticket Médio.

## 📂 Estrutura do Repositório
Conforme a organização visual do projeto, os arquivos estão divididos por função:

| Categoria | Arquivo | Descrição |
| :--- | :--- | :--- |
| **ETL (Notebooks)** | `normalizando_clientes_crm.ipynb` | Limpeza de contatos e endereços. |
| | `normalizacao_dados_produtos.ipynb` | Padronização de 150 SKUs por categoria. |
| | `normalizando_vendas_2023_2024.ipynb` | Tratamento temporal e volumetria. |
| | `normalizando_custos_importacao.ipynb` | Cálculo de custos e margens. |
| **Datasets** | `*.csv` | Bases normalizadas geradas via Python. |
| **BI** | `LH_NAUTICAL.pbix` | Dashboard interativo para tomada de decisão. |
| **Documentação** | `LH_Nautical_Relatorio_Final.pdf` | Relatório técnico com insights e recomendações. |

## 🛠️ Tecnologias Utilizadas
- **Python 3**: Core da etapa de engenharia e saneamento de dados.
- **Pandas & NumPy**: Manipulação eficiente de DataFrames e cálculos estatísticos.
- **Power BI**: Modelagem dimensional (Star Schema) e visualização de dados.
- **Markdown**: Documentação técnica do repositório.

## 📊 Demonstração (Insights)
* **Concentração de Mercado:** A categoria de "Motores e Peças" representa o maior volume financeiro.
* **Geolocalização:** Identificação de polos de faturamento por estado para otimização logística.
* **Performance Comercial:** Destaque para a eficiência de vendas por consultor.

## ⚙️ Como Rodar o Projeto
1. Clone o repositório: `git clone https://github.com/pedrovp3004/desafio_lh.git`
2. Instale as dependências: `pip install pandas numpy`
3. Execute os notebooks na pasta raiz para gerar os arquivos `.csv` normalizados.
4. Abra o arquivo `.pbix` no **Power BI Desktop** para visualizar os dashboards.

---
**Desenvolvido por [Pedro Vasconcelos](https://github.com/pedrovp3004)** *Analista de Dados focado em transformar registros brutos em decisões estratégicas.*
