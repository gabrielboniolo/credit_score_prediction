# Credit Score Prediction
 
Projeto de machine learning para classificação automática do score de crédito de clientes com base em dados financeiros e comportamentais.
 
## Sobre o projeto
 
O modelo analisa um conjunto de variáveis de cada cliente — como salário, histórico de pagamentos, dívidas e tipo de empréstimos — e classifica o score de crédito em categorias (`Good`, `Standard`, `Poor`). O objetivo é automatizar e escalar decisões de crédito com base em dados históricos.
 
Dois algoritmos foram avaliados e comparados:
 
| Modelo | Acurácia |
|---|---|
| Random Forest | **82,69%** |
| KNN | 73,59% |
 
O **Random Forest** foi escolhido como modelo final por apresentar melhor desempenho.
 
## Estrutura do projeto
 
```
credit-score-prediction/
├── clients.csv          # Dataset de treinamento (~100.000 registros)
├── new_clients.csv      # Novos clientes para predição
├── main.ipynb           # Notebook principal com todo o pipeline
├── pyproject.toml       # Dependências e configurações do projeto
└── README.md
```
 
## Features utilizadas
 
| Feature | Descrição |
|---|---|
| `idade` | Idade do cliente |
| `profissao` | Profissão (codificada) |
| `salario_anual` | Renda anual em reais |
| `num_contas` | Quantidade de contas bancárias |
| `num_cartoes` | Número de cartões de crédito |
| `juros_emprestimo` | Taxa de juros média dos empréstimos |
| `num_emprestimos` | Quantidade de empréstimos ativos |
| `dias_atraso` | Dias de atraso em pagamentos |
| `num_pagamentos_atrasados` | Histórico de pagamentos em atraso |
| `mix_credito` | Qualidade do mix de crédito (Bom/Normal/Ruim) |
| `divida_total` | Dívida total atual |
| `taxa_uso_credito` | Percentual de uso do limite de crédito |
| `idade_historico_credito` | Tempo de histórico de crédito (meses) |
| `investimento_mensal` | Valor investido mensalmente |
| `comportamento_pagamento` | Padrão de gasto e pagamento |
| `saldo_final_mes` | Saldo ao final do mês |
| `emprestimo_carro` | Possui empréstimo de carro (0/1) |
| `emprestimo_casa` | Possui empréstimo imobiliário (0/1) |
| `emprestimo_pessoal` | Possui empréstimo pessoal (0/1) |
| `emprestimo_credito` | Possui crédito rotativo (0/1) |
| `emprestimo_estudantil` | Possui empréstimo estudantil (0/1) |
 
## Pipeline
 
```
1. Carregamento dos dados (clients.csv)
2. Encoding de variáveis categóricas (LabelEncoder)
3. Separação em treino/teste (70% / 30%)
4. Treinamento dos modelos (Random Forest e KNN)
5. Avaliação por acurácia
6. Predição em novos clientes (new_clients.csv)
```
 
## Como executar
 
### Pré-requisitos
 
- Python >= 3.12
- [uv](https://github.com/astral-sh/uv) (gerenciador de pacotes)
### Instalação
 
```bash
# Clone o repositório
git clone <url-do-repositorio>
cd credit-score-prediction
 
# Instale as dependências
uv sync
```
 
### Execução
 
Abra o notebook `main.ipynb` no Jupyter e execute as células em ordem:
 
```bash
uv run jupyter notebook main.ipynb
```
 
## Dependências
 
```toml
pandas >= 3.0.1
scikit-learn >= 1.8.0
```
