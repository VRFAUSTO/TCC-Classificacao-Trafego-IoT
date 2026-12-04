# Classificação de Tráfego Malicioso em Redes IoT utilizando Aprendizado de Máquina

Repositório destinado ao armazenamento do código-fonte e dos resultados experimentais do Trabalho de Conclusão de Curso em Engenharia de Computação da Universidade Veiga de Almeida (UVA).

## 1. Objetivo

Investigar o desempenho de modelos de aprendizado de máquina na classificação de tráfego benigno e malicioso em redes de dispositivos IoT, avaliando sua capacidade de generalização para dispositivos não utilizados durante o treinamento.

## 2. Base de dados

Foi utilizado o dataset **N-BaIoT**, disponibilizado no repositório da UCI Machine Learning Repository.

Fonte: https://archive.ics.uci.edu/dataset/442/detection+of+iot+botnet+attacks+n+baiot

A base contém registros de tráfego benigno e de ataques associados às famílias Mirai e Gafgyt, provenientes de nove dispositivos IoT.

O conjunto utilizado na avaliação contém 7.062.606 registros e 115 atributos numéricos.

## 3. Metodologia experimental

Foi adotada a estratégia Leave-One-Device-Out (LODO).

Nesse procedimento, um dispositivo é completamente separado para teste, enquanto os outros oito são utilizados no treinamento. O processo é repetido até que os nove dispositivos tenham sido utilizados como conjunto de teste.

Foram avaliados três modelos:

- DummyClassifier: modelo de referência (*baseline*), utilizando a estratégia de classe mais frequente.
- Random Forest tradicional: classificador sem ponderação adicional das classes.
- Random Forest balanceado: classificador com ponderação de classes por meio do parâmetro `class_weight="balanced"`.

A avaliação considera métricas como acurácia, precisão, recall, F1-score, taxa de falsos positivos e matriz de confusão.

## 4. Resultados consolidados

Cada modelo foi avaliado sobre os mesmos 7.062.606 registros de teste, distribuídos entre os nove dispositivos.

| Modelo | Acurácia micro | Precisão micro | Recall micro | F1-score micro | FPR micro |
|---|---:|---:|---:|---:|---:|
| DummyClassifier | 92,1285% | 92,1285% | 100,0000% | 95,9030% | 100,0000% |
| Random Forest tradicional | 99,9726% | 99,9721% | 99,9982% | 99,9851% | 0,3270% |
| Random Forest balanceado | 99,9457% | 99,9442% | 99,9969% | 99,9705% | 0,6537% |

Os resultados indicam desempenho elevado dos modelos Random Forest no conjunto experimental. Entretanto, as diferenças entre dispositivos e as taxas de falsos positivos devem ser consideradas na interpretação dos resultados.

## 5. Estrutura do repositório

- `experimento_lodo.ipynb`: notebook com o código e as etapas dos experimentos.
- `resultados/README.md`: descrição dos arquivos de resultados.
- `resultados/resultados_lodo_completos.csv`: resultados detalhados por dispositivo e modelo.
- `resultados/resumo_estatistico_lodo.csv`: resumo estatístico consolidado.

## 6. Reprodutibilidade

O dataset original não está armazenado neste repositório devido ao seu tamanho.

Para consultar a base de dados, utilize o endereço oficial da UCI informado na seção 2.

O notebook disponibiliza o código utilizado na execução experimental e os resultados registrados. A reprodução integral depende da obtenção e organização dos arquivos originais do N-BaIoT e da configuração do ambiente de execução.

## 7. Tecnologias utilizadas

- Python
- Jupyter Notebook / Google Colab
- Pandas
- NumPy
- Scikit-learn

## 8. Finalidade acadêmica

Este repositório integra o desenvolvimento de um Trabalho de Conclusão de Curso em Engenharia de Computação e tem finalidade acadêmica e científica.
