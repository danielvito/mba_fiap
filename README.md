# QuantumFinance — Sistema de Recomendação (MBA FIAP)

Trabalho final da disciplina **Recommendation Systems** (MBA Data Science & AI — FIAP).

O SR recomenda produtos de investimento aos clientes da fintech QuantumFinance a partir de dados de Open Finance (base simulada com 150 mil clientes). O modelo é híbrido: regras de negócio mais filtro colaborativo.

| Situação do cliente | Recomendação | Origem |
|---|---|---|
| Possui Crédito Pessoal | Nenhuma oferta de investimento | Regra de negócio (bloqueio) |
| Sem nenhum investimento | Poupança | Cold start |
| Possui só RF ou só RV | O produto complementar | Regra de negócio |
| Possui RF e RV | Manter portfólio | Regra de negócio |
| Possui apenas Poupança | RF ou RV | Filtro colaborativo (k=5, `sim = 1/(1+d)`) |

## Arquivos

| Arquivo | Conteúdo |
|---|---|
| `Trabalho Final - Sistemas de Recomendação_vfinal.pdf` | Apresentação (documento-guia da entrega) |
| `Trabalho Final - Sistemas de Recomendação2.pptx` | Rascunho inicial da apresentação |
| `arquiteturaSR_QuantumFinance.drawio.pdf` | Desenho da arquitetura |
| `quantumfinance_prot_tipo_operacional_sr_fase_1.html` | Protótipo operacional (abrir no navegador). Versão online: https://danielvito.github.io/mba_fiap/ |
| `QuantumFinance_SystemRecommendation.ipynb` | Código da PoC: análise exploratória, motor de recomendação, simulação de impacto e avaliação offline |
| `base_consolidada_150k_clientes_com_likes_simulados.csv` | Base simulada (150 mil clientes) |

## Como executar

Abra o notebook no Google Colab ou no Jupyter e execute todas as células. A base é carregada diretamente deste repositório (`danielvito/mba_fiap`, branch `trabalho_final_sr`). Dependências: `pandas`, `numpy`, `scipy`, `matplotlib` e `seaborn`.
