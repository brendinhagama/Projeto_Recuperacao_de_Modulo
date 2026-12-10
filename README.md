# Projeto Recuperação de Módulo

## 1. Objetivo

Construir um pipeline de Machine Learning para prever o cancelamento de clientes de uma empresa de telecomunicações.

A variável alvo é `cancelou`:
- `0`: cliente permanece ativo;
- `1`: cliente cancelou.

## 2. Pipeline desenvolvido

1. Análise exploratória (EDA)
2. Limpeza e tratamento de dados
3. Feature Engineering
4. Divisão 80/20 com `stratify=y`
5. Balanceamento com SMOTE somente no treino
6. One-Hot Encoding das variáveis categóricas
7. StandardScaler somente nas variáveis contínuas do KNN
8. Treinamento e comparação de KNN
9. Treinamento e comparação de Árvore de Decisão
10. Análise de overfitting
11. Avaliação final no conjunto de teste
12. Seleção do modelo vencedor

## 3. Principais decisões técnicas

### Identificador
`id_cliente` foi removido porque é apenas um identificador cadastral e não possui valor preditivo estatístico.

### Valores ausentes
Foi utilizada imputação pela **mediana** nas variáveis numéricas. A mediana é mais robusta a valores extremos, especialmente porque `valor_mensal` apresenta forte assimetria.

Para evitar Data Leakage, as medianas são calculadas somente no conjunto de treino e depois aplicadas ao teste.

### Feature Engineering
Foi criada:

`gasto_medio_mensal = valor_total / meses_contrato`

A operação trata divisão por zero e valores infinitos.

### Balanceamento
O SMOTE é aplicado exclusivamente no conjunto de treino. O teste permanece com sua distribuição original.

### Escalonamento
O StandardScaler é aplicado somente ao KNN nas variáveis contínuas:
- `meses_contrato`
- `valor_mensal`
- `valor_total`
- `gasto_medio_mensal`

A Árvore de Decisão não é escalonada porque seu funcionamento não depende de distância ou magnitude relativa das variáveis.

## 4. Resultados desta execução

Base original: **7.068 linhas e 21 colunas**.

Duplicados removidos: **25**.

Base após limpeza: **7.043 registros**.

Variável alvo:
- Não churn: 5.196 registros (73,51%)
- Churn: 1.872 registros (26,49%)

Treino:
- 5.634 registros antes do SMOTE
- 8.278 registros após o SMOTE

Teste:
- 1.409 registros

### KNN

| K | Acurácia treino | Acurácia teste |
|---:|---:|---:|
| 3 | 89,51% | 68,49% |
| 5 | 85,66% | **68,77%** |
| 7 | 83,47% | 68,63% |
| 9 | 81,88% | 68,70% |
| 11 | 80,66% | 68,35% |

Melhor configuração: **K=5**, com aproximadamente **68,77%** de acurácia no teste. K=9 obteve 68,70%.

### Árvore de Decisão

| max_depth | Acurácia treino | Acurácia teste |
|---:|---:|---:|
| 3 | 79,34% | 72,96% |
| 5 | 81,77% | 77,08% |
| 7 | 84,77% | **78,28%** |
| None | 99,89% | 73,39% |

A árvore sem limite de profundidade apresenta overfitting evidente: aproximadamente 99,89% no treino contra 73,39% no teste.

A configuração recomendada é `max_depth=7`, pois apresentou a maior acurácia no conjunto de teste entre as configurações avaliadas.

## 5. Veredito

A **Árvore de Decisão com `max_depth=7`** foi escolhida como modelo final, com aproximadamente **78,28% de acurácia no conjunto de teste**, superior ao melhor KNN (68,77%).

## 6. Como executar

### Instalação

Na raiz do projeto, execute:

```bash
pip install -r requirements.txt
```

### Preparação da base

O arquivo CSV está armazenado em `Data/dataset_recuperacao_telecom.csv`. O Notebook utiliza o nome do arquivo sem indicar a pasta; portanto, para executá-lo a partir da raiz do projeto sem modificar o Notebook, copie a base para a raiz.

No PowerShell, execute:

```powershell
Copy-Item .\Data\dataset_recuperacao_telecom.csv .\dataset_recuperacao_telecom.csv
```

### Execução

Abra o arquivo:

```text
Notebook/projeto_recuperacao_de_modulo.ipynb
```

e execute as células em ordem.

## 7. Estrutura do projeto

```text
Projeto_Recuperacao_de_Modulo/
├── Data/
│   └── dataset_recuperacao_telecom.csv
├── Graficos/
├── Notebook/
│   └── projeto_recuperacao_de_modulo.ipynb
├── requirements.txt
├── README.md
├── GIT_PLAN.md
└── .gitignore
```

## 8. Melhorias futuras

- avaliar precisão, recall, F1-score e ROC-AUC;
- testar Random Forest, Gradient Boosting e outros algoritmos;
- otimizar hiperparâmetros com validação cruzada;
- utilizar técnicas específicas para dados categóricos no balanceamento;
- criar uma API para disponibilizar as previsões;
- monitorar drift dos dados após implantação.
