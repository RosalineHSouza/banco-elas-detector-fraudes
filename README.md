
# 🛡️ Banco Elas — Detector de Fraudes

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![Google Colab](https://img.shields.io/badge/Google_Colab-F9AB00?style=for-the-badge&logo=googlecolab&logoColor=white)

**Projeto 3 | Equipe 4 | #ElasTech | SoulCode Academy | PagBank**

## 📖 Sobre o projeto

Este projeto foi desenvolvido no contexto da formação ElasTech — Java + Inteligência Artificial, promovida pela SoulCode Academy em parceria com o PagBank.

O desafio consiste em desenvolver um modelo de Machine Learning capaz de identificar transações bancárias potencialmente fraudulentas, contribuindo para a segurança das operações e a proteção financeira das clientes do Banco Elas.

A solução desenvolvida será utilizada como base para a futura integração do detector de fraudes ao sistema bancário do projeto final da formação.

## 🎯 Objetivos

- Investigar e tratar problemas de qualidade dos dados.
- Identificar padrões de comportamento associados a fraudes bancárias.
- Aplicar técnicas de engenharia de atributos (Feature Engineering).
- Treinar, avaliar e comparar modelos de classificação.
- Compreender os impactos dos falsos positivos e falsos negativos.
- Selecionar um modelo considerando indicadores técnicos e riscos de negócio.
- Disponibilizar o modelo treinado para a classificação de novas transações.

## 🛠️ Tecnologias utilizadas

| Tecnologia | Finalidade |
|---|---|
| Python | Linguagem de programação |
| Pandas | Manipulação, limpeza e análise de dados |
| Scikit-learn | Treinamento e avaliação dos modelos |
| Joblib | Persistência do modelo e dos atributos |
| Google Colab | Desenvolvimento colaborativo do notebook |
| GitHub | Versionamento e disponibilização dos entregáveis |

## 📊 Conhecendo o dataset

O dataset disponibilizado à Equipe 4 contém transações bancárias simuladas realizadas entre maio e outubro de 2026.

A variável-alvo é `suspeita`, representada por:

- `0`: transação normal.
- `1`: fraude confirmada.

### Características da base de dados

| Indicador | Resultado |
|---|---:|
| Registros originais | 1.300 |
| Colunas originais | 15 |
| Registros após a limpeza | 1.278 |
| Registros removidos | 22 |
| Percentual de registros preservados | 98,31% |
| Transações fraudulentas após a limpeza | 52 |
| Transações normais após a limpeza | 1.226 |
| Taxa geral de fraude após a limpeza | 4,07% |
| Atributos utilizados no treinamento | 27 |

A base apresenta um importante desafio de classificação: o desbalanceamento entre transações legítimas e fraudulentas.

## 🔍 Metodologia

O desenvolvimento foi organizado em cinco etapas.

### 1. Limpeza e qualidade dos dados

Foram realizadas análises para identificar inconsistências, valores ausentes, duplicidades e valores incompatíveis com as regras de negócio.

| Problema identificado | Tratamento adotado |
|---|---|
| Valores ausentes na coluna `valor` | Remoção dos registros |
| Valores ausentes na coluna `categoria` | Preenchimento com categoria representativa de informação não identificada |
| Inconsistências na grafia de `modalidade` | Padronização dos textos |
| Registros duplicados | Remoção das duplicidades |
| Valores negativos incompatíveis com o negócio | Remoção dos registros inválidos |

Também foram identificados valores ausentes legítimos, associados a operações de saque e depósito, nas quais não existe uma conta de destino.

Esses registros foram preservados, utilizando-se `-1` na coluna `idade_conta_destino_dias` para representar situações em que o atributo não se aplica.

Os procedimentos de limpeza foram consolidados na função `limpar(df)`, favorecendo a reutilização e a reprodutibilidade.

### 2. Investigação do padrão de fraude

Foram realizadas análises exploratórias e agrupamentos para identificar características associadas à ocorrência de fraudes.

A equipe identificou um padrão especialmente relevante:

> Transferências realizadas via Pix, durante a madrugada, destinadas a contas para as quais a cliente ainda não havia realizado transferências.

#### Engenharia de atributos — Feature Engineering

A partir da coluna `data_hora`, foi criado o atributo correspondente à hora do dia da transação.

A inclusão desse atributo permitiu representar uma característica temporal relevante para o comportamento fraudulento.

Sua contribuição foi posteriormente avaliada por meio da comparação do desempenho da Árvore de Decisão com e sem o atributo criado.

### 3. Treinamento e avaliação dos modelos

Os dados foram preparados para o treinamento por meio de:

- Separação dos atributos de entrada (`X`) e da variável-alvo (`y`).
- Exclusão de atributos identificadores e da data original.
- Transformação de variáveis categóricas com One-Hot Encoding.
- Divisão estratificada dos dados em treinamento (70%) e teste (30%).
- Utilização de `random_state=42` para favorecer a reprodutibilidade.

Foram utilizados três algoritmos:

| Modelo | Finalidade |
|---|---|
| DummyClassifier | Modelo de referência (baseline) |
| DecisionTreeClassifier | Classificação por regras de decisão |
| RandomForestClassifier | Classificação por conjunto de árvores |

### 4. Comparação e validação dos modelos

A avaliação considerou os seguintes indicadores:

- Acurácia (Accuracy).
- Precisão (Precision).
- Sensibilidade (Recall).
- F1-score.
- Matriz de confusão.

#### Resultados no conjunto de teste

| Modelo | Acurácia | Precisão | Recall | F1-score |
|---|---:|---:|---:|---:|
| DummyClassifier | 95,83% | 0,00% | 0,00% | 0,00% |
| Árvore de Decisão | 98,70% | 86,67% | 81,25% | 83,87% |
| Random Forest | 99,22% | 93,33% | 87,50% | 90,32% |

As métricas de precisão, recall e F1-score apresentadas referem-se à classe positiva (fraude).

Os resultados do DummyClassifier demonstram que uma elevada acurácia, isoladamente, não é suficiente para avaliar um modelo em um cenário de classes desbalanceadas.

#### Matriz de confusão — Árvore de Decisão

| Classe real / Classe prevista | Normal | Fraude |
|---|---:|---:|
| Normal | 366 | 2 |
| Fraude | 3 | 13 |

- Verdadeiros negativos (VN): 366.
- Falsos positivos (FP): 2.
- Falsos negativos (FN): 3.
- Verdadeiros positivos (VP): 13.

#### Validação cruzada

Para reduzir a dependência de uma única divisão entre treinamento e teste, foi aplicada a técnica de validação cruzada estratificada em cinco divisões (Stratified K-Fold), utilizando todos os dados limpos.

| Modelo | Precisão média | Recall médio |
|---|---:|---:|
| Árvore de Decisão | 92,02% | 90,18% |
| Random Forest | 93,10% | 80,73% |

A Árvore de Decisão apresentou um recall médio aproximadamente 9,45 pontos percentuais superior ao da Random Forest, com uma pequena diferença de precisão.

#### Impacto da engenharia de atributos

A contribuição da variável `hora_do_dia` foi avaliada mediante a comparação da Árvore de Decisão com e sem esse atributo, mantendo as mesmas condições experimentais.

| Configuração | Recall médio |
|---|---:|
| Árvore sem hora_do_dia | 26,73% |
| Árvore com hora_do_dia | 90,18% |

A inclusão do atributo proporcionou um aumento de 63,45 pontos percentuais no recall médio, multiplicando por aproximadamente 3,37 a capacidade de identificação de fraudes medida por esse indicador.

Os resultados evidenciam a importância da análise exploratória e da engenharia de atributos para o desempenho do modelo.

### 🏆 Escolha do modelo oficial

Após a análise dos indicadores e a discussão dos impactos para o Banco Elas, a equipe escolheu, por unanimidade, a Árvore de Decisão como modelo oficial.

Configuração:

- Algoritmo: `DecisionTreeClassifier`.
- Profundidade máxima: `max_depth=4`.
- Semente de aleatoriedade: `random_state=42`.

A decisão considerou:

- Os resultados obtidos na validação cruzada.
- A importância do recall na identificação de fraudes.
- Os impactos financeiros associados aos falsos negativos.
- A interpretabilidade das regras aprendidas pelo modelo.
- A facilidade de compreensão e explicação das decisões.

Embora a Random Forest tenha apresentado melhores indicadores no conjunto de teste, a escolha não se limitou ao desempenho de uma única divisão dos dados.

Foram considerados também os riscos de negócio e os resultados da validação cruzada.

### 5. Persistência e previsão de novas transações

O modelo oficial foi treinado utilizando 100% dos dados limpos e persistido com a biblioteca Joblib.

Foram gerados dois arquivos:

- `modelo_fraude.joblib`: modelo treinado.
- `colunas.joblib`: estrutura e ordem dos atributos utilizados no treinamento.

Foi implementada a função `prever(transacao: dict)`, responsável por:

1. Receber os dados de uma nova transação.
2. Aplicar as transformações necessárias.
3. Alinhar os atributos à estrutura utilizada no treinamento.
4. Estimar a probabilidade de fraude.
5. Classificar a transação utilizando um limiar de 0,5.

#### Resultados dos testes funcionais

| Cenário | Probabilidade estimada | Classificação |
|---|---:|---|
| Transação com características suspeitas | 94% | Suspeita |
| Transação com características normais | 0% | Não suspeita |

Os dois testes apresentaram as classificações esperadas.

## 🔄 Fluxo da solução

```mermaid
flowchart TD
    A[Dataset original] --> B[Limpeza e qualidade dos dados]
    B --> C[Análise exploratória]
    C --> D[Engenharia de atributos]
    D --> E[Preparação dos dados]
    E --> F[Treinamento dos modelos]
    F --> G[Avaliação e validação cruzada]
    G --> H[Escolha da Árvore de Decisão]
    H --> I[Treinamento com todos os dados limpos]
    I --> J[Persistência com Joblib]
    J --> K[Função de previsão]
    K --> L[Classificação de novas transações]
```

## 📁 Estrutura do repositório

```text
banco-elas-detector-fraudes/
├── ml/
│   ├── projeto-03-sistema-deteccao-fraude.ipynb
│   ├── transacoes_equipe_09.csv
│   ├── modelo_fraude.joblib
│   └── colunas.joblib
├── .gitignore
└── README.md
```

## 🚀 Como executar o projeto

1. Acesse o notebook disponível na pasta [ml](./ml/).
2. Abra o notebook no Google Colab.
3. Disponibilize o arquivo `transacoes_equipe_09.csv` no ambiente de execução.
4. Execute todas as células na ordem apresentada.
5. Acompanhe os resultados das análises e avaliações.
6. Execute os testes da função `prever()`.

O notebook também permite gerar novamente os arquivos do modelo e da estrutura de atributos.

## 🔐 Governança e uso responsável de IA

O desenvolvimento do projeto considerou aspectos relevantes para a construção de soluções de Inteligência Artificial responsáveis:

- Qualidade e integridade dos dados.
- Documentação das decisões de tratamento.
- Reprodutibilidade dos experimentos.
- Avaliação de desempenho em dados desbalanceados.
- Interpretabilidade das decisões do modelo.
- Análise dos impactos dos erros de classificação.
- Tomada de decisão coletiva e fundamentada em evidências.

O modelo constitui uma solução acadêmica, desenvolvida a partir de dados simulados.

As probabilidades retornadas não representam garantias de fraude ou legitimidade. Uma eventual utilização em ambiente de produção exigiria validações adicionais, monitoramento contínuo, controles de segurança e mecanismos adequados de supervisão humana.

## 🤝 Desenvolvimento colaborativo

O projeto foi desenvolvido coletivamente pelas integrantes da Equipe 4, por meio de reuniões de trabalho, compartilhamento de conhecimento, discussões técnicas e revisão conjunta dos resultados.

A abordagem colaborativa possibilitou o desenvolvimento de competências técnicas e comportamentais, incluindo:

- Pensamento analítico.
- Resolução de problemas.
- Comunicação.
- Escuta ativa.
- Trabalho em equipe.
- Tomada de decisão baseada em evidências.

## 👩‍💻 Equipe 4

- Beatriz Vasconcelos
- Janaína Ramos de Oliveira
- Juliana Ribeiro
- Mellyssa Mendes
- Natasha Von Markendorf Mendonça
- Rosaline Helenna de Souza

## 🎓 Formação

**#ElasTech — Java + Inteligência Artificial**

- SoulCode Academy
- PagBank

Projeto acadêmico desenvolvido em novembro e dezembro de 2026.

## 💜 Agradecimentos

Agradecemos à SoulCode Academy, ao PagBank e à equipe docente pela oportunidade de aprendizado, pelo incentivo ao desenvolvimento de competências tecnológicas e pela promoção da participação feminina na tecnologia.

---

**Equipe 4 | #ElasTech | SoulCode Academy | PagBank**

*Transformando dados em conhecimento, conhecimento em decisões e decisões em soluções.*
