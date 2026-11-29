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

**Estado atual:** em desenvolvimento. A Parte 1 (pré-processamento) está concluída: notebook [`src/01_preprocessamento.ipynb`](src/01_preprocessamento.ipynb) e [relatório](document/relatorio_parte1.md). A Parte 2 também: [`src/02_classificacao.ipynb`](src/02_classificacao.ipynb) (CNN do zero e ResNet50), [`src/03_prototipo.ipynb`](src/03_prototipo.ipynb) (protótipo) e [relatório](document/relatorio_parte2.md). Falta a revisão final da documentação.

## 🔗 Links rápidos

- [Enunciado da atividade](document/Enunciado.md)
- [Documento do projeto no formato FIAP](document/ai_project_document_fiap.md)
- [Acervo da Fase 3](document/other/fase3/README.md)
- [Repositório da Fase 3](https://github.com/dortad/cardioia-fase3-tarefa1)

## 📁 Estrutura de pastas

A organização segue o [template de repositório da FIAP](https://github.com/agodoi/templateFiapVfinal):

```text
.
├── .github/                  integração contínua e modelos de issue
├── assets/                   imagens usadas na documentação
├── config/                   registro de versões e configurações
├── document/                 documento do projeto, enunciado e relatórios
│   └── other/                acervos preservados das fases 1, 2 e 3
├── scripts/                  validação automática da entrega
├── src/                      notebooks e código da Fase 4
├── requirements.txt          dependências Python acumuladas das fases anteriores
└── README.md                 apresentação e instruções da entrega
```

## 🔧 Como executar o código

As instruções de execução serão adicionadas conforme as partes forem construídas.

A estrutura documental pode ser conferida com Python 3.12, sem instalar dependências:

```powershell
python scripts/validar_entrega.py
```

Essa verificação é executada automaticamente pelo [GitHub Actions](.github/workflows/ci.yml) a cada push e pull request.

## 🗃 Histórico de lançamentos

- **0.1.0 — 26/11/2026**
  - Estrutura inicial da Fase 4 a partir da entrega da Fase 3, preservada em `document/other/fase3/`.

## 📋 Licença e atribuição do template

Este repositório acadêmico segue o [Modelo Git FIAP](https://github.com/agodoi/templateFiapVfinal), disponibilizado pela FIAP sob [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/). Fontes, datasets e demais materiais de terceiros permanecem sujeitos às condições de seus respectivos autores.
