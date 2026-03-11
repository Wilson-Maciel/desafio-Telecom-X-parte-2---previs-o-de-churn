# Telecom X – Parte 2: Prevendo Churn

Projeto desenvolvido para o desafio de Data Science da **Telecom X**, com foco em construir um pipeline inicial de Machine Learning para previsão de evasão de clientes (**churn**).

## Objetivos do projeto
- Preparar os dados para modelagem
- Realizar encoding das variáveis categóricas
- Verificar desbalanceamento da variável alvo
- Fazer análise de correlação
- Treinar pelo menos dois modelos de classificação
- Avaliar os modelos com métricas
- Interpretar a importância das variáveis
- Gerar insights estratégicos para retenção de clientes

## Estrutura sugerida
```bash
telecom-x-churn-parte-2/
│
├── data/
│   └── dados_tratados_telecom_x.csv
│
├── notebooks/
│   └── Telecom_X_Parte_2_Prevendo_Churn.ipynb
│
├── images/
├── requirements.txt
└── README.md
```

## Como usar
1. Coloque o arquivo tratado da Parte 1 dentro da pasta `data/`
2. Abra o notebook em `notebooks/`
3. Ajuste o nome do arquivo CSV, se necessário
4. Execute as células em ordem

## Modelos utilizados
- Regressão Logística
- Random Forest

## Bibliotecas
- pandas
- numpy
- matplotlib
- seaborn
- scikit-learn
- jupyter

## Sugestões de evolução
- Testar balanceamento de classes
- Adicionar novos modelos
- Ajustar hiperparâmetros
- Aplicar validação cruzada
- Melhorar o relatório final com gráficos e recomendações de negócio