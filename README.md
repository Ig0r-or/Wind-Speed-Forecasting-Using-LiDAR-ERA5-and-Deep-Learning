# LiDAR + ERA5: análise e alinhamento da velocidade do vento a 100 m

[![UNIVAS](https://img.shields.io/badge/UNIVAS-Institucional-green)](https://www.univas.edu.br/)
![Status](https://img.shields.io/badge/Etapa-Engenharia_e_Validação_de_Dados-blue)

Este repositório reúne a trilha de pesquisa baseada em notebooks para investigar a consistência entre medições observacionais de vento obtidas por LiDAR e dados de reanálise ERA5, com foco na velocidade do vento a 100 metros de altura (`ws100`) em uma região costeira do Maranhão.

O objetivo desta etapa é construir uma base de dados temporalmente harmonizada e rastreável, comparar estratégias de alinhamento entre as fontes e realizar uma avaliação estatística preliminar da relação ERA5–LiDAR. Essa preparação constitui uma etapa anterior à investigação de modelos preditivos.

## Objetivos

- Caracterizar as fontes LiDAR e ERA5 e inspecionar sua qualidade temporal.
- Derivar `ws100` do ERA5 a partir das componentes `u100` e `v100`.
- Harmonizar os timestamps LiDAR com a referência UTC adotada no projeto.
- Comparar duas estratégias de alinhamento temporal entre as fontes.
- Investigar a consistência do ERA5 em relação às observações locais por meio de calibração estatística preliminar.
- Organizar um fluxo de preparação de dados que possa ser reproduzido e evoluído em etapas posteriores.

## Fontes de dados

| Fonte | Características utilizadas |
|---|---|
| **LiDAR — WindCube V2** | Medições observacionais locais, com resolução nominal de 10 minutos. A variável utilizada nesta etapa é a velocidade do vento a 100 m (`ws100`). |
| **ERA5 — Copernicus/ECMWF** | Dados de reanálise em resolução horária. A velocidade do vento a 100 m é derivada de `u100` e `v100`. |

A análise do ERA5 considera o período de setembro a novembro de 2021. Para a comparação, é selecionada a célula de grade mais próxima das coordenadas de referência do sítio de medição (latitude -2,69; longitude -42,56).

## Metodologia

### 1. Inspeção e preparação

A análise exploratória verifica a estrutura dos arquivos, as variáveis disponíveis, a continuidade temporal e a presença de valores ausentes ou timestamps duplicados.

No ERA5, a variável `ws100` é calculada pela magnitude das componentes do vento:

```python
ws100 = (u100**2 + v100**2)**0.5
```

Os timestamps LiDAR são reconstruídos a partir dos campos temporais e ajustados à referência UTC utilizada no projeto.

### 2. Estratégias de alinhamento

- **Abordagem A — agregação horária do LiDAR:** calcula a média de `ws100` em uma janela horária centrada, associando o resultado ao timestamp de referência horário do ERA5.
- **Abordagem B — interpolação do ERA5:** interpola linearmente a série horária do ERA5 para intervalos de dez minutos e realiza o pareamento com a série LiDAR em sua frequência nominal.

As duas abordagens são mantidas como produtos distintos. A interpolação da Abordagem B cria valores intermediários entre registros horários, mas não acrescenta novas observações meteorológicas ao ERA5.

### 3. Calibração estatística preliminar (MOS-01)

O experimento MOS-01 utiliza a base horária da Abordagem A para investigar se uma correção estatística simples reduz as discrepâncias entre ERA5 e LiDAR. A avaliação utiliza partições cronológicas, sem embaralhamento, separando treino, validação e teste.

Nesta etapa, o MOS é tratado como um experimento retrospectivo de consistência e calibração. Ele não representa uma previsão de vento futuro.

## Resultados registrados

Os valores abaixo correspondem às saídas documentadas nos notebooks auditados para o recorte analisado.

| Estratégia | Pares | Correlação de Pearson | MAE (m/s) | RMSE (m/s) | BIAS (m/s) |
|---|---:|---:|---:|---:|---:|
| A — janela horária tradicional | 1.266 | 0,6636 | 1,5388 | 1,8062 | -1,3117 |
| A — janela horária centrada | 1.266 | 0,6588 | 1,5451 | 1,8118 | -1,3091 |
| B — ERA5 interpolado para 10 min | 7.540 | 0,6263 | 1,5918 | 1,8869 | -1,3094 |

Na Abordagem B, foram obtidos **7.540 pares em 7.609 slots teóricos (99,09% de cobertura)**, sem timestamps duplicados ou valores ausentes após as verificações registradas.

As métricas das Abordagens A e B não devem ser interpretadas como uma comparação direta de desempenho: elas utilizam frequências e quantidades de amostras diferentes. Uma comparação conclusiva exige colocar as duas séries em uma mesma escala temporal e período de avaliação.

No MOS-01, a correção média do viés apresentou os menores erros no conjunto de teste, com **RMSE de 0,9532 m/s** e **MAE de 0,7205 m/s**. Esse resultado é preliminar e restrito ao recorte temporal avaliado; sua estabilidade ainda precisa ser verificada em outras janelas.

## Organização dos notebooks

1. `1_Inspecao_dos_Metadados_EDA_auditado.ipynb` — inspeção das fontes e análise exploratória.
2. `1_2_Interpolacao_Temporal_Analise_de_Erro_auditado.ipynb` — implementação e auditoria das Abordagens A e B.
3. `MOS_01_calibracao_linear_horaria_ERA5_auditado.ipynb` — calibração estatística preliminar com a base horária da Abordagem A.

Os arquivos de dados utilizados na pesquisa estão na pasta `data/`:

- `dataset.csv` — dados observacionais LiDAR.
- `era5_dataset.nc` — dados ERA5 em formato NetCDF.

## Escopo e limitações atuais

O estágio documentado neste repositório concentra-se em **engenharia, harmonização, alinhamento e validação estatística dos dados**. A etapa de modelagem preditiva ainda não está implementada nesta trilha de pesquisa.

Também é importante distinguir os experimentos registrados nos notebooks da implementação modular mantida no repositório complementar [MLOps-Wind-Speed-Forecasting-Using-LiDAR-ERA5](https://github.com/Ig0r-or/MLOps-Wind-Speed-Forecasting-Using-LiDAR-ERA5). Os dois repositórios possuem responsabilidades relacionadas, mas ainda não formam uma execução ponta a ponta única: parte das verificações mais recentes e o MOS-01 permanecem nos notebooks.

A arquitetura medalhão (Bronze, Silver e Gold) é uma referência proposta para organizar o ciclo de vida dos dados; as três camadas ainda não estão materializadas como estrutura física neste repositório.

## Próximas etapas

- Consolidar a comparação A/B em um mesmo período e escala temporal.
- Incorporar ao pipeline modular as verificações de qualidade e cardinalidade já presentes no notebook.
- Auditar lacunas, valores extremos e critérios físicos de qualidade do LiDAR.
- Repetir o MOS-01 em diferentes janelas temporais e avaliar a estabilidade da calibração.
- Melhorar a rastreabilidade das execuções, parâmetros e artefatos gerados.
- Após estabilizar a base de dados, avançar para a investigação de modelos preditivos.

## Stack

`Python` · `Pandas` · `NumPy` · `xarray` · `Matplotlib` · `Jupyter Notebook` · `NetCDF` · `Parquet`

## Licença

Distribuído sob a licença MIT. Consulte o arquivo [LICENSE](LICENSE).

---

## 📁 Stack Técnica (Fase 1)

`Python` `Pandas` `NumPy` `Matplotlib` `Análise de Séries Temporais`
