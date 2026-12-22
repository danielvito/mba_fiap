# Recommendation Systems — QuantumFinance

Trabalho final da disciplina **Recommendation Systems** (MBA Data Science & AI — FIAP).

O SR recomenda produtos de investimento aos clientes da fintech QuantumFinance a partir de dados de Open Finance (base simulada com 150 mil clientes). O modelo é híbrido: regras de negócio mais filtro colaborativo.

| Situação do cliente | Recomendação | Origem |
|---|---|---|
| Possui Crédito Pessoal | Nenhuma oferta de investimento | Regra de negócio (bloqueio) |
| Sem nenhum investimento | Poupança | Cold start |
| Possui só RF ou só RV | O produto complementar | Regra de negócio |
| Possui RF e RV | Manter portfólio | Regra de negócio |
| Possui apenas Poupança | RF ou RV | Filtro colaborativo (k=5, `sim = 1/(1+d)`) |

## Entregáveis

| Item do escopo | Arquivo |
|---|---|
| 1. Contexto e objetivo do SR | [`QuantumFinance_SR_Apresentacao.pdf`](QuantumFinance_SR_Apresentacao.pdf) (documento-guia da entrega) |
| 2. Arquitetura da solução | [`QuantumFinance_SR_Arquitetura.drawio.pdf`](QuantumFinance_SR_Arquitetura.drawio.pdf) |
| 3. Protótipo operacional | [`QuantumFinance_SR_Prototipo.html`](QuantumFinance_SR_Prototipo.html). Versão online: https://danielvito.github.io/mba_fiap/recommendation_systems/QuantumFinance_SR_Prototipo.html |
| 4. Código (PoC) | [`QuantumFinance_SR_Notebook.ipynb`](QuantumFinance_SR_Notebook.ipynb): análise exploratória, motor de recomendação, simulação de impacto e avaliação offline |
| Dados | [`base_150k_clientes_open_finance.csv`](base_150k_clientes_open_finance.csv): base simulada com 150 mil clientes |

## Como executar

Abra o notebook no Google Colab ou no Jupyter e execute todas as células. A base é baixada deste repositório (branch `trabalho_final_sr`); sem internet, o notebook a lê da mesma pasta. Dependências: `pandas`, `numpy`, `scipy`, `matplotlib` e `seaborn`.
