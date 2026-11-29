# FIAP - Faculdade de Informática e Administração Paulista

<p align="center">
  <a href="https://www.fiap.com.br/">
    <img src="assets/logo-fiap.png" alt="FIAP - Faculdade de Informática e Administração Paulista" width="40%">
  </a>
</p>

<br>

# CardioIA — Fase 4: Assistente Cardiológico Virtual com Visão Computacional

## Grupo AI4Success — Turma 2TIAOR

[![CI](https://github.com/dortad/cardioia-fase4-tarefa1/actions/workflows/ci.yml/badge.svg)](https://github.com/dortad/cardioia-fase4-tarefa1/actions/workflows/ci.yml)

## 👨‍🎓 Integrantes

- Durval de Oliveira Dorta Junior — RM 567007
- Guilherme da Nobrega Gontijo — RM 562211

## 👩‍🏫 Professores

### Tutor

- Leonardo Ruiz Orabona

### Coordenador

- [Andre Godoi Chiovato](https://www.linkedin.com/in/andregodoi/)

## 📜 Descrição

Nesta fase, o CardioIA passa a analisar imagens médicas com Visão Computacional. O objetivo é preparar um dataset público de imagens, treinar e avaliar redes neurais convolucionais (uma CNN treinada do zero e outra com Transfer Learning) e apresentar a classificação em um protótipo simples.

A Fase 4 continua o trabalho das fases anteriores. Na [Fase 1](document/other/fase1/README.md), reunimos bases numéricas, textuais e visuais de cardiologia; na [Fase 2](document/other/fase2/README.md), fizemos a extração de sintomas e a classificação de risco de relatos sintéticos; e na [Fase 3](document/other/fase3/README.md), simulamos um monitor cardíaco vestível com ESP32, MQTT e dashboard.

Os dados usados são públicos ou simulados, e o protótipo não foi validado para uso clínico.

**Estado atual:** concluído. A Parte 1 (pré-processamento) e a Parte 2 (CNN do zero, Transfer Learning com ResNet50 e protótipo) estão prontas e documentadas, e os três notebooks foram testados no Google Colab.

## 🔗 Links rápidos

**Parte 1: pré-processamento e organização das imagens**
- [Notebook `01_preprocessamento.ipynb`](src/01_preprocessamento.ipynb) ([abrir no Colab](https://colab.research.google.com/github/dortad/cardioia-fase4-tarefa1/blob/main/src/01_preprocessamento.ipynb))
- [Relatório da Parte 1](document/relatorio_parte1.md)

**Parte 2: classificação com CNN e protótipo**
- [Notebook `02_classificacao.ipynb`](src/02_classificacao.ipynb): CNN do zero e ResNet50
- [Notebook `03_prototipo.ipynb`](src/03_prototipo.ipynb): protótipo interativo ([abrir no Colab](https://colab.research.google.com/github/dortad/cardioia-fase4-tarefa1/blob/main/src/03_prototipo.ipynb))
- [Prints das métricas e do protótipo](document/prints_parte2/)
- [Relatório da Parte 2](document/relatorio_parte2.md)
- [Modelo treinado (Release `modelos-v1`)](https://github.com/dortad/cardioia-fase4-tarefa1/releases/tag/modelos-v1)

**Documentação geral**
- [Enunciado da atividade](document/Enunciado.md)
- [Documento do projeto no formato FIAP](document/ai_project_document_fiap.md)
- [Ambiente de execução e testes no Colab](config/ambiente_fase4.md)
- [Acervo da Fase 3](document/other/fase3/README.md)
- [Repositório da Fase 3](https://github.com/dortad/cardioia-fase3-tarefa1)

## 📁 Estrutura de pastas

A organização segue o [template de repositório da FIAP](https://github.com/agodoi/templateFiapVfinal):

```text
.
├── .github/                  integração contínua e modelos de issue
├── assets/                   imagens usadas na documentação
├── config/                   ambiente de execução e dependências da Fase 4
├── document/                 documento do projeto, enunciado e relatórios
│   └── other/                acervos preservados das fases 1, 2 e 3
├── scripts/                  validação automática da entrega
├── src/                      notebooks e código da Fase 4
├── requirements.txt          dependências Python acumuladas das fases anteriores (a Fase 4 usa config/requirements-fase4.txt)
└── README.md                 apresentação e instruções da entrega
```

## 🔧 Como executar o código

Os três notebooks ficam em [`src/`](src/README.md) e devem ser executados na ordem. Cada um baixa ou gera sozinho o que precisa: o dataset vem do Mendeley Data e os pesos do modelo do protótipo vêm da Release [`modelos-v1`](https://github.com/dortad/cardioia-fase4-tarefa1/releases/tag/modelos-v1).

**No Google Colab** (sem instalar nada): abra o notebook, escolha um ambiente com GPU (*Ambiente de execução → Alterar o tipo*) e use *Executar tudo*. O aviso "Unrecognized runtime 'cardioia'" pode ser ignorado.

| Notebook | Abrir no Colab | Tempo aproximado |
|---|---|---|
| Parte 1: pré-processamento | [01_preprocessamento.ipynb](https://colab.research.google.com/github/dortad/cardioia-fase4-tarefa1/blob/main/src/01_preprocessamento.ipynb) | 3 a 8 min |
| Parte 2: CNN do zero e ResNet50 | [02_classificacao.ipynb](https://colab.research.google.com/github/dortad/cardioia-fase4-tarefa1/blob/main/src/02_classificacao.ipynb) | 10 a 15 min |
| Protótipo | [03_prototipo.ipynb](https://colab.research.google.com/github/dortad/cardioia-fase4-tarefa1/blob/main/src/03_prototipo.ipynb) | 5 a 8 min |

**Localmente** (execução registrada, WSL2 com GPU NVIDIA): crie um ambiente com Python 3.12, instale as dependências de [`config/requirements-fase4.txt`](config/requirements-fase4.txt) e rode os notebooks em `src/`. O ambiente usado e os testes no Colab estão descritos em [`config/ambiente_fase4.md`](config/ambiente_fase4.md).

A estrutura documental pode ser conferida com Python 3.12, sem instalar dependências:

```powershell
python scripts/validar_entrega.py
```

Essa verificação é executada automaticamente pelo [GitHub Actions](.github/workflows/ci.yml) a cada push e pull request.

## 🗃 Histórico de lançamentos

- **1.0.0 — 29/11/2026**
  - Partes 1 e 2 concluídas: notebooks de pré-processamento, classificação (CNN do zero e ResNet50) e protótipo; relatórios, prints e documento FIAP.
  - Modelo do protótipo publicado na Release `modelos-v1`; os três notebooks testados no Google Colab.
- **0.1.0 — 26/11/2026**
  - Estrutura inicial da Fase 4 a partir da entrega da Fase 3, preservada em `document/other/fase3/`.

## 📋 Licença e atribuição do template

Este repositório acadêmico segue o [Modelo Git FIAP](https://github.com/agodoi/templateFiapVfinal), disponibilizado pela FIAP sob [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/). Fontes, datasets e demais materiais de terceiros permanecem sujeitos às condições de seus respectivos autores.
