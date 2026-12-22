# MBA FIAP — Data Science & AI

## Recommendation Systems — QuantumFinance

Trabalho final da disciplina **Recommendation Systems**. Ele está na pasta [`recommendation_systems/`](recommendation_systems/).

O SR recomenda produtos de investimento aos clientes da fintech QuantumFinance a partir de dados de Open Finance (base simulada com 150 mil clientes). O modelo é híbrido: regras de negócio mais filtro colaborativo.

| Situação do cliente | Recomendação | Origem |
|---|---|---|
| Possui Crédito Pessoal | Nenhuma oferta de investimento | Regra de negócio (bloqueio) |
| Sem nenhum investimento | Poupança | Cold start |
| Possui só RF ou só RV | O produto complementar | Regra de negócio |
| Possui RF e RV | Manter portfólio | Regra de negócio |
| Possui apenas Poupança | RF ou RV | Filtro colaborativo (k=5, `sim = 1/(1+d)`) |

### Entregáveis

| Item do escopo | Arquivo |
|---|---|
| 1. Contexto e objetivo do SR | [`01_apresentacao/QuantumFinance_SR_Apresentacao.pdf`](recommendation_systems/01_apresentacao/QuantumFinance_SR_Apresentacao.pdf) (documento-guia da entrega) |
| 2. Arquitetura da solução | [`02_arquitetura/QuantumFinance_SR_Arquitetura.drawio.pdf`](recommendation_systems/02_arquitetura/QuantumFinance_SR_Arquitetura.drawio.pdf) |
| 3. Protótipo operacional | [`03_prototipo/QuantumFinance_SR_Prototipo.html`](recommendation_systems/03_prototipo/QuantumFinance_SR_Prototipo.html). Versão online: https://danielvito.github.io/mba_fiap/ |
| 4. Código (PoC) | [`04_codigo/QuantumFinance_SR_Notebook.ipynb`](recommendation_systems/04_codigo/QuantumFinance_SR_Notebook.ipynb): análise exploratória, motor de recomendação, simulação de impacto e avaliação offline |
| Dados | [`dados/base_150k_clientes_open_finance.csv`](recommendation_systems/dados/base_150k_clientes_open_finance.csv): base simulada com 150 mil clientes |

### Como executar

Abra o notebook no Google Colab ou no Jupyter e execute todas as células. A base é baixada deste repositório (branch `trabalho_final_sr`); sem internet, o notebook a lê da pasta `dados/`. Dependências: `pandas`, `numpy`, `scipy`, `matplotlib` e `seaborn`.
