# Código-fonte

Notebooks da Fase 4, executados nesta ordem (cada um gera ou baixa sozinho o que precisa):

- Parte 1: pré-processamento e organização das imagens.
  - [`01_preprocessamento.ipynb`](01_preprocessamento.ipynb): notebook do pipeline (download, recorte, remoção de duplicatas, divisão, conversão, redimensionamento e normalização).
  - [`divisao_ecg_khan.csv`](divisao_ecg_khan.csv): divisão treino/validação/teste das 491 imagens únicas, usada também na Parte 2. Contém só a lista de arquivos; o dataset é baixado pelo notebook.
- Parte 2: classificação com CNN (do zero e com Transfer Learning) e protótipo de apresentação.
  - [`02_classificacao.ipynb`](02_classificacao.ipynb): CNN treinada do zero e ResNet50 com Transfer Learning, avaliação no conjunto de teste e comparação.
  - [`03_prototipo.ipynb`](03_prototipo.ipynb): interface interativa (ipywidgets) que classifica exames com a CNN do zero; o modelo é baixado da Release [`modelos-v1`](https://github.com/dortad/cardioia-fase4-tarefa1/releases/tag/modelos-v1).

O código da Fase 3 está preservado em [`document/other/fase3/src/`](../document/other/fase3/src/README.md).
