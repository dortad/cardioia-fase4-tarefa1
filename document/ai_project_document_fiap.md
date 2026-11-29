<p align="center">
  <a href="https://www.fiap.com.br/">
    <img src="../assets/logo-fiap.png" alt="FIAP - Faculdade de Informática e Administração Paulista" width="30%">
  </a>
</p>

# AI Project Document — CardioIA — Fase 4

## Grupo AI4Success — Turma 2TIAOR

### Integrantes

- Durval de Oliveira Dorta Junior — RM 567007
- Guilherme da Nobrega Gontijo — RM 562211

## Sumário

1. [Introdução](#c1)
2. [Visão geral do projeto](#c2)
3. [Desenvolvimento do projeto](#c3)
4. [Resultados e avaliações](#c4)
5. [Conclusões e trabalhos futuros](#c5)
6. [Referências](#c6)
7. [Anexos](#c7)

# <a name="c1"></a>1. Introdução

## 1.1 Escopo do projeto

### 1.1.1 Contexto da Inteligência Artificial

O CardioIA vem crescendo a cada fase. Na Fase 1, reunimos bases numéricas, textuais e visuais de cardiologia. Na Fase 2, usamos processamento de linguagem natural e classificação de risco em relatos sintéticos. Na Fase 3, simulamos o monitoramento contínuo de sinais vitais com IoT. Agora, na Fase 4, o foco é a Visão Computacional aplicada a imagens médicas.

### 1.1.2 Descrição da solução desenvolvida

Construímos um protótipo de **Assistente Cardiológico Virtual** que classifica imagens de eletrocardiograma (ECG) em quatro classes: normal, batimento anormal, histórico de infarto e infarto. A solução tem três partes, cada uma num notebook:

1. **Pré-processamento** ([`01_preprocessamento.ipynb`](../src/01_preprocessamento.ipynb)): baixa um dataset público de 928 relatórios de ECG, remove o texto impresso (recorte da grade), elimina imagens duplicadas, divide os dados em treino, validação e teste, converte para tons de cinza, redimensiona e normaliza.
2. **Classificação** ([`02_classificacao.ipynb`](../src/02_classificacao.ipynb)): treina uma CNN do zero e uma ResNet50 com Transfer Learning e compara as duas no mesmo conjunto de teste.
3. **Protótipo** ([`03_prototipo.ipynb`](../src/03_prototipo.ipynb)): uma interface interativa em que o usuário escolhe ou envia um exame e vê a classe prevista e as probabilidades, com aviso de uso não clínico.

# <a name="c2"></a>2. Visão geral do projeto

## 2.1 Objetivos do projeto

- Pré-processar imagens médicas de um dataset público.
- Treinar e avaliar uma CNN do zero e um modelo com Transfer Learning.
- Apresentar os resultados da classificação em um protótipo simples.

## 2.2 Público-alvo

Este trabalho foi feito para a avaliação da FIAP. Os dados são públicos e anonimizados, e o protótipo não foi validado para uso clínico.

## 2.3 Metodologia

- **Dataset:** *ECG Images dataset of Cardiac Patients* (Khan e Hussain, Mendeley Data, 2021, CC BY 4.0). Ele foi escolhido por continuidade com o CardioIA e porque o ECG é um dos exemplos do enunciado.
- **Decisões baseadas em medição:** antes de cada etapa, medimos os dados (formatos, tamanhos, duplicatas) e o custo na GPU (tempo por época e memória por tamanho de imagem).
- **Separação rigorosa dos conjuntos:** duplicatas removidas antes da divisão; divisão estratificada 70/15/15 sorteada uma única vez, com semente fixa; ajustes (arquitetura, taxa de aprendizado, parada antecipada) feitos só com o conjunto de **validação**; o **teste** foi usado uma única vez por modelo, no fim, sem ajustes depois.
- **Reprodutibilidade:** os notebooks baixam o dataset e conferem o SHA-256, e salvam a divisão em CSV versionado. Rodam localmente (WSL2 com GPU) e no Google Colab.
- **Desenvolvimento passo a passo**, relacionando cada escolha à apostila (Cap. 11 da Fase 4) e ao enunciado.

# <a name="c3"></a>3. Desenvolvimento do projeto

## 3.1 Tecnologias utilizadas

| Tecnologia | Uso |
|---|---|
| Python 3.12 e Jupyter Notebook | linguagem e ambiente dos três notebooks |
| TensorFlow 2.21 e Keras 3.15 | CNN do zero, ResNet50 (pesos do ImageNet), treino na GPU |
| scikit-learn 1.9 | divisão estratificada, pesos por classe, métricas e matriz de confusão |
| Pillow 13, NumPy 2.5 e pandas 3.1 | leitura, recorte e conversão de imagens; tabelas |
| matplotlib 3.11 | gráficos de treino, matrizes de confusão e protótipo |
| ipywidgets | interface interativa do protótipo |
| WSL2 (Ubuntu 24.04) com NVIDIA RTX 3060 e Google Colab | execução local com GPU e execução na nuvem |
| GitHub (repositório e Release) | código, documentação e publicação do modelo treinado |

A execução registrada foi local, em WSL2 com Python 3.12.3, TensorFlow 2.21.0 e Keras 3.15.1. Os três notebooks também foram testados do zero no Google Colab (GPU L4): o pré-processamento e o protótipo reproduziram exatamente os resultados, e a classificação, retreinada, manteve a conclusão (CNN do zero melhor que a ResNet50). Detalhes em [`config/ambiente_fase4.md`](../config/ambiente_fase4.md) e na seção 7 do [relatório da Parte 2](relatorio_parte2.md).

## 3.2 Pipeline de pré-processamento

Resumo do [relatório da Parte 1](relatorio_parte1.md):

1. **Download e integridade:** zip baixado da fonte primária e conferido por SHA-256.
2. **Inventário:** as 928 imagens são JPEG, 2213×1572, RGB. Cada uma é um relatório impresso com cabeçalho e rodapé (ID, data, frequência cardíaca).
3. **Recorte da grade:** remove o texto impresso para evitar que a CNN aprenda **atalhos** (*shortcut learning*) e retira dados de identificação.
4. **Remoção de duplicatas:** só **491 das 928 imagens são únicas**; o infarto tem 30 imagens únicas em 239 arquivos. As cópias são removidas antes da divisão para evitar **vazamento** entre treino e teste.
5. **Divisão** estratificada: 343 de treino, 74 de validação e 74 de teste.
6. **Conversão e redimensionamento:** tons de cinza, 448×256 px (preserva a proporção do eixo do tempo) e PNG sem perdas.
7. **Normalização** para 0–1, aplicada dentro dos modelos.

## 3.3 Modelos e treinamento

Resumo do [relatório da Parte 2](relatorio_parte2.md). Os dois modelos usam **pesos por classe** para compensar o desbalanceamento:

- **CNN do zero:** 4 blocos de convolução e pooling, dropout e aumento de dados leve, **sem espelhamento** (inverteria o tempo do ECG). A imagem entra invertida (traço = 1, fundo = 0): com o fundo branco, a rede não aprendia. São 6,2 M de parâmetros, treinados em 41 s.
- **ResNet50 com Transfer Learning:** pré-treinada no ImageNet, com normalização própria do pré-treino. Fase 1 com a base congelada (Adam 1e-3) e fase 2 com *fine-tuning* das últimas 50 camadas (Adam 1e-5). São 24,1 M de parâmetros, treinados em 138 s.

# <a name="c4"></a>4. Resultados e avaliações

## 4.1 Análise dos resultados

Resultados no conjunto de teste (74 imagens):

| Métrica | CNN do zero | ResNet50 |
|---|---|---|
| Acurácia | **0,878** | 0,838 |
| F1 macro | **0,761** | 0,645 |
| Recall do infarto | **1/4** | 0/4 |

- A **CNN do zero foi melhor**, inclusive na validação, e por isso é o modelo do protótipo. O Transfer Learning não ganhou porque a ResNet50 aprendeu com fotografias, um domínio muito diferente de traços de ECG, e teve overfitting (99,7% no treino contra ~85% na validação).
- O **infarto** é o ponto fraco dos dois modelos: com só 21 imagens de treino e 4 de teste, cada erro muda o recall em 25 pontos. A acurácia alta esconde isso; o F1 macro mostra melhor.
- Matrizes de confusão, tabela de comparação e prints do protótipo estão em [`prints_parte2/`](prints_parte2/).

## 4.2 Feedback dos usuários

O protótipo não foi testado com usuários reais: o projeto é acadêmico e não tem uso clínico. A avaliação foi técnica, feita pelo grupo: o protótipo classificou corretamente exames de teste, e o caso de erro registrado (histórico de infarto previsto como batimento anormal, com 100%) levou a incluir na documentação o alerta de que **a probabilidade mostrada não é certeza diagnóstica**.

# <a name="c5"></a>5. Conclusões e trabalhos futuros

**Conclusões:**

- O cuidado com os dados pesou tanto quanto o modelo. Sem a remoção das duplicatas, as métricas sairiam infladas por vazamento; sem o recorte, a rede poderia aprender pelo texto impresso.
- Um modelo maior e pré-treinado não é automaticamente melhor: neste domínio, a CNN simples superou a ResNet50.
- Com classes raras, é preciso relatar várias métricas e as contagens, não só a acurácia.

**Limitações:** poucos exemplos de infarto; exames de uma única instituição e de um único aparelho; validação com um único sorteio; detecção apenas de duplicatas exatas.

**Trabalhos futuros:** mais dados e de fontes diversas; validação cruzada; arquiteturas leves (MobileNet, EfficientNet); calibração das probabilidades; análise de vieses e *fairness* (Ir Além 1); integração com o app mobile do CardioIA (Ir Além 2).

# <a name="c6"></a>6. Referências

- FIAP. [Enunciado da atividade da Fase 4](Enunciado.md).
- FIAP. Fase 4, Cap. 01: Visão Computacional na Clínica.
- FIAP. Fase 4, Cap. 11: Decifrando imagens: arquiteturas, fine-tuning e o futuro da visão.
- KHAN, A. H.; HUSSAIN, M. *ECG Images dataset of Cardiac Patients*. Mendeley Data, v2, 2021. DOI 10.17632/gwbz3fsgp8.2. Licença CC BY 4.0.
- KHAN, A. H.; HUSSAIN, M.; MALIK, M. K. ECG Images dataset of Cardiac and COVID-19 Patients. *Data in Brief*, v. 34, 106762, 2021.
- HE, K. et al. Deep residual learning for image recognition. *CVPR*, 2016.
- ZECH, J. R. et al. Variable generalization performance of a deep learning model to detect pneumonia in chest radiographs. *PLoS Medicine*, v. 15, n. 11, e1002683, 2018.

# <a name="c7"></a>7. Anexos

- [Relatório da Parte 1: pré-processamento](relatorio_parte1.md)
- [Relatório da Parte 2: classificação e protótipo](relatorio_parte2.md)
- [Prints das métricas e do protótipo](prints_parte2/)
- [Modelo treinado (Release `modelos-v1`)](https://github.com/dortad/cardioia-fase4-tarefa1/releases/tag/modelos-v1)
- [Acervo da Fase 3](other/fase3/README.md)
- [Acervo da Fase 2](other/fase2/README.md)
- [Acervo da Fase 1](other/fase1/README.md)
