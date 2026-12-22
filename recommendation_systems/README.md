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

| Artefato | Descrição | Arquivo |
|---|---|---|
| Apresentação | Documento-guia da entrega: contexto, solução, arquitetura, protótipo, avaliação e índice | [`QuantumFinance_SR_Apresentacao.pdf`](QuantumFinance_SR_Apresentacao.pdf) |
| Arquitetura | Desenho técnico da solução | [`QuantumFinance_SR_Arquitetura.drawio.pdf`](QuantumFinance_SR_Arquitetura.drawio.pdf) |
| Protótipo | Simulação interativa dos 3 cenários de recomendação. [Abrir online](https://danielvito.github.io/mba_fiap/recommendation_systems/QuantumFinance_SR_Prototipo.html) | [`QuantumFinance_SR_Prototipo.html`](QuantumFinance_SR_Prototipo.html) |
| Notebook | PoC: regras e filtro colaborativo, simulação de impacto e avaliação offline. [Abrir no Colab](https://colab.research.google.com/github/danielvito/mba_fiap/blob/main/recommendation_systems/QuantumFinance_SR_Notebook.ipynb) | [`QuantumFinance_SR_Notebook.ipynb`](QuantumFinance_SR_Notebook.ipynb) |
| Base de dados | 150 mil clientes simulados (Open Finance) | [`base_150k_clientes_open_finance.csv`](base_150k_clientes_open_finance.csv) |
| Pacote .zip | Todos os arquivos acima, em um único download (o mesmo enviado no portal da FIAP) | [`RecommendationSystems_QuantumFinance_entrega_final.zip`](https://github.com/danielvito/mba_fiap/raw/main/recommendation_systems/RecommendationSystems_QuantumFinance_entrega_final.zip) |

## Como executar

Abra o notebook no Google Colab (link acima) ou no Jupyter e execute todas as células. A base é baixada deste repositório; sem internet, o notebook a lê da mesma pasta. Dependências: `pandas`, `numpy`, `scipy`, `matplotlib` e `seaborn`.
