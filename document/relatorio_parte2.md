# Relatório da Parte 2: classificação das imagens de ECG com CNN

**CardioIA, Fase 4.** Grupo AI4Success (FIAP, turma 2TIAOR).
Notebooks: [`src/02_classificacao.ipynb`](../src/02_classificacao.ipynb) (modelos e métricas) e [`src/03_prototipo.ipynb`](../src/03_prototipo.ipynb) (protótipo).

> Projeto acadêmico com dados públicos e anonimizados. Não se destina a uso clínico.

## 1. Ponto de partida

Os dois modelos usam as imagens preparadas na Parte 1 ([relatório](relatorio_parte1.md)): 491 ECGs únicos em tons de cinza, com 448×256 px, divididos em treino (343), validação (74) e teste (74) por [`src/divisao_ecg_khan.csv`](../src/divisao_ecg_khan.csv). As quatro classes são batimento anormal, histórico de infarto, infarto e normal. O desbalanceamento é forte: o infarto tem só 21 imagens no treino e 4 no teste. Por isso os dois modelos treinam com **pesos por classe** (`class_weight="balanced"`; o infarto recebe peso 4,08 e o batimento anormal, 0,53), e a seleção usa a **validação**. O teste foi usado uma única vez por modelo, no fim.

## 2. CNN treinada do zero

A arquitetura parte do laboratório do Cap. 11 (§5.4), com adaptações ao ECG:

| Escolha | Justificativa |
|---|---|
| Normalização **dentro do modelo**, com a imagem invertida (traço = 1, fundo = 0) | Mais de 90% da imagem é fundo branco. Com a entrada 0–1 da apostila e Adam 1e-3, a rede não aprendeu (a perda ficou em ln 4 ≈ 1,386, o valor de um chute). Invertida, aprendeu: acurácia de 0,90 na validação. A escolha foi feita comparando variantes **só na validação** |
| Aumento de dados leve: deslocamento de 2% e zoom de 5%, **sem espelhamento nem rotação** | Espelhar um ECG inverte o eixo do tempo e gera exames que não existem |
| 4 blocos Conv + MaxPooling (32, 64, 128 e 128 filtros), Flatten, Dropout 0,5, Dense 128, Dropout 0,5, softmax | Com 3 blocos, como na apostila, o Flatten levaria a 26,6 M parâmetros; com 4, são 6,2 M, menos propensos a decorar 343 imagens |
| Adam 1e-3, lote 16, até 60 épocas, `EarlyStopping` (val_loss, paciência 10, restaura os melhores pesos) | Parada guiada pela validação |

O treino durou 39 épocas (41 s numa RTX 3060), e a melhor época foi a 29. As curvas de treino e validação desceram juntas, sem overfitting forte.

## 3. Transfer Learning com ResNet50

Seguimos o Cap. 11 (§5.5): ResNet50 pré-treinada no ImageNet (`include_top=False`), com uma cabeça nova (GlobalAveragePooling, Dropout 0,5, Dense 256, Dropout 0,5 e softmax), treinada em duas fases:

1. **Base congelada**, Adam 1e-3 (40 épocas). Como a cabeça nova começa aleatória, o erro inicial é grande e, com a base liberada, destruiria os pesos aprendidos no ImageNet.
2. **Fine-tuning** das últimas 50 camadas, Adam **1e-5** (25 épocas), para ajustar a base ao ECG em passos pequenos, sem "esquecer" o pré-treino. Uma taxa de 1e-4 foi testada na validação e ficou pior.

Duas adaptações: o canal cinza é repetido 3 vezes, porque a ResNet espera RGB, e a normalização é a **própria do pré-treino** (média do ImageNet por canal, escala 0–255, equivalente ao `preprocess_input`), e não o `rescale=1./255` do código da apostila, que entregaria à rede imagens diferentes das que ela conhece. Na fase 2, o treino chegou a 99,7% de acurácia e a validação parou em cerca de 85%, um sinal claro de **overfitting**. Também houve um salto da perda de treino no início da fase 2, de causa não confirmada, sem efeito na validação.

## 4. Resultados no conjunto de teste (74 imagens)

| Métrica | CNN do zero | ResNet50 (Transfer Learning) |
|---|---|---|
| Acurácia | **0,878** | 0,838 |
| F1 macro | **0,761** | 0,645 |
| Recall: batimento anormal | 33/35 (94%) | 32/35 (91%) |
| Recall: histórico de infarto | 11/13 (85%) | 10/13 (77%) |
| Recall: **infarto** | **1/4 (25%)** | 0/4 (0%) |
| Recall: normal | 20/22 (91%) | 20/22 (91%) |
| Parâmetros (treinados no fim) | 6,2 M (6,2 M) | 24,1 M (17,5 M) |
| Tempo de treino | 41 s | 138 s |

As matrizes de confusão e a tabela estão em [`prints_parte2/`](prints_parte2/): [CNN do zero](prints_parte2/matriz_confusao_cnn_do_zero.png), [ResNet50](prints_parte2/matriz_confusao_resnet50.png) e [comparação](prints_parte2/comparacao_modelos.csv).

![Matriz de confusão — CNN do zero](prints_parte2/matriz_confusao_cnn_do_zero.png)

## 5. Discussão

- **A CNN do zero foi melhor em todas as métricas**, com um modelo 4 vezes menor e 3 vezes mais rápido. Ela também foi melhor na validação, antes de vermos o teste. O resultado contraria a expectativa da apostila (o Transfer Learning costuma ganhar com poucos dados, Cap. 11, p. 46), mas a própria apostila ressalva que o ganho depende da "similaridade do domínio original com o domínio de destino" (§4.2). A ResNet50 aprendeu com fotografias, e um ECG é um traço fino sobre grade. Some-se a isso o overfitting de 17,5 M pesos ajustados com 343 imagens.
- **O infarto é o ponto fraco dos dois modelos.** Restaram só 30 imagens únicas (ver Parte 1), 21 no treino. A CNN acertou 1 de 4 e confundiu 2 com "normal", o erro clinicamente mais grave. Com 4 exemplos, cada erro muda o recall em 25 pontos: esses números são indicativos e não comparam os modelos com segurança.
- **A acurácia sozinha engana:** 87,8% parece alto, mas esconde a classe rara. O F1 macro, que pesa igualmente as quatro classes, mostra melhor o problema.
- Nenhum ajuste foi feito depois de olhar o teste.

## 6. Protótipo

O notebook [`03_prototipo.ipynb`](../src/03_prototipo.ipynb) é uma interface interativa (ipywidgets) que usa a CNN do zero, o modelo de melhor desempenho na validação. É possível (1) escolher um exame do conjunto de teste, e a tela mostra a classe prevista, as probabilidades em barras e a classe real; ou (2) enviar um relatório de ECG original (JPEG 2213×1572), ao qual o protótipo aplica **o mesmo pipeline da Parte 1** (recorte, tons de cinza, 448×256) antes de classificar. Aplicar o mesmo preparo evita o descompasso entre treino e uso. O aviso de uso não clínico aparece na tela e em cada resultado.

| Acerto | Erro |
|---|---|
| ![Protótipo: acerto](prints_parte2/prototipo_acerto.png) | ![Protótipo: erro](prints_parte2/prototipo_erro.png) |

O print do erro mostra uma limitação importante: um exame de histórico de infarto classificado como batimento anormal com **100%**. A probabilidade indica a preferência do modelo, não uma certeza diagnóstica; redes neurais costumam ser confiantes demais, inclusive quando erram.

O modelo usado no protótipo está publicado como anexo da Release [`modelos-v1`](https://github.com/dortad/cardioia-fase4-tarefa1/releases/tag/modelos-v1), fora do histórico do git. O protótipo baixa **só os pesos** (`cnn_do_zero.weights.h5`), confere o SHA-256 e monta a arquitetura pelo próprio código. Assim, roda no Colab com exatamente o modelo destes resultados, mesmo com outra versão do Keras: o arquivo `.keras` completo, gravado pelo Keras 3.15, não abria na versão mais antiga do Colab. As previsões com os pesos recarregados são idênticas às do modelo original. Se o download falhar, o notebook retreina o modelo pelo notebook 02, e então os números podem variar um pouco, por causa do não determinismo da GPU.

## 7. Ambiente e reprodutibilidade no Colab

**Execução registrada (resultados oficiais deste relatório):** local, em WSL2 (Ubuntu 24.04) com GPU NVIDIA RTX 3060 12 GB, Python 3.12.3, TensorFlow 2.21.0 e Keras 3.15.1. O ambiente completo está em [`config/ambiente_fase4.md`](../config/ambiente_fase4.md).

**Teste no Google Colab (29/11/2026, GPU L4):** os três notebooks rodaram do zero, abertos direto do repositório. O pré-processamento e o protótipo reproduziram exatamente os resultados locais. O notebook de classificação retreinou os modelos, e os números variaram, como é esperado entre GPUs e execuções diferentes:

| | Local (oficial) | Colab |
|---|---|---|
| CNN do zero: acurácia | 0,878 | 0,892 |
| ResNet50: acurácia | 0,838 | 0,797 |
| ResNet50: F1 macro | 0,645 | 0,689 |
| ResNet50: recall do infarto | 0/4 | 2/4 |

A conclusão principal se manteve: **a CNN do zero superou a ResNet50** também no Colab. A variação do recall do infarto da ResNet50 (0/4 → 2/4) confirma na prática a ressalva da seção 5: com 4 exemplos, um ou dois acertos mudam o recall em 25 a 50 pontos, e esse número não serve para comparar modelos com segurança.

## 8. Limitações e próximos passos

- Poucos exemplos de infarto e exames de uma única instituição e de um único aparelho. Generalizar exigiria mais dados e de fontes diversas.
- Validação simples (um único sorteio). Com mais tempo, a validação cruzada daria uma estimativa mais estável, como sugere o Cap. 11 (§4.2).
- Possíveis melhorias: arquiteturas leves (MobileNet, EfficientNet), mais aumento de dados realista e calibração das probabilidades.

## Referências

- KHAN, A. H.; HUSSAIN, M. *ECG Images dataset of Cardiac Patients*. Mendeley Data, v2, 2021. DOI 10.17632/gwbz3fsgp8.2.
- HE, K. et al. Deep residual learning for image recognition. *CVPR*, 2016 (ResNet).
- FIAP. Fase 4, Cap. 11: Decifrando imagens: arquiteturas, fine-tuning e o futuro da visão (§2, §4 e §5).
