# Estimativa do LCOE de parques eólicos offshore com redes neurais MLP

Projeto de Deep Learning desenvolvido por Sophia Cunha, do curso de Ciências e Tecnologia da UFRN. Uma rede MLP estima o custo nivelado de energia (LCOE, em USD/MWh) de sítios eólicos offshore. A análise multicritério verifica como a substituição do LCOE de referência pelo LCOE previsto afeta a seleção de alternativas pela fronteira de Pareto.

## Arquivos

- [Notebook executado](surrogate_lcoe_offshore_colab.ipynb) com código, tabelas e nove gráficos.
- [Relatório técnico](Relatorio_tecnico_LCOE_final.pdf) com metodologia, resultados e limitações.
- [Dependências para execução local](requirements.txt).

## Dados e execução

O notebook usa o cenário **Reference** da base [United States Offshore Wind Supply Curves 2024 (NREL)](https://doi.org/10.25984/2460456), com LCOE de referência para 2035. Na ausência de uma cópia local, a primeira célula baixa o CSV oficial e confere seu SHA-256. A base usada no experimento tem 4.223 sítios, com 3.390 para desenvolvimento e 833 para teste, separados por blocos de 2° × 2°.

1. Para consultar os resultados, abra o notebook diretamente neste repositório. As saídas já estão incluídas.
2. Para reproduzir, carregue o `.ipynb` no Google Colab e execute as células em ordem. O modo completo está configurado com `QUICK = False`, cinco folds e dez sementes. A validação cruzada levou cerca de 64 minutos na CPU da execução registrada.
3. Para executar localmente, instale as dependências com `python -m pip install -r requirements.txt` e abra o notebook no JupyterLab.

## Resultados no teste

| Indicador | Resultado |
|---|---:|
| Configuração selecionada por menor MAE na validação | MLP 3 |
| MAE | 10,14 USD/MWh |
| RMSE | 29,78 USD/MWh |
| R² | 0,9277 |
| Jaccard da fronteira de Pareto exata | 0,864 |
| Cobertura da fronteira de Pareto exata | 0,905 |

A avaliação se refere aos 833 sítios de teste do cenário Reference. Os valores de referência para o LCOE vêm das estimativas do NREL. A análise multicritério usa LCOE, distância de exportação e capacidade para triar alternativas nesse conjunto.
