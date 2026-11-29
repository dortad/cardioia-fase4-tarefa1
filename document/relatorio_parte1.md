# Relatório da Parte 1: pré-processamento e organização das imagens

**CardioIA, Fase 4.** Grupo AI4Success (FIAP, turma 2TIAOR).
Notebook: [`src/01_preprocessamento.ipynb`](../src/01_preprocessamento.ipynb).

> Projeto acadêmico com dados públicos e anonimizados. Não se destina a uso clínico.

## 1. Dataset escolhido

Usamos o *ECG Images dataset of Cardiac Patients* (Khan e Hussain, Mendeley Data, v2, 2021, DOI [10.17632/gwbz3fsgp8.2](https://doi.org/10.17632/gwbz3fsgp8.2), licença CC BY 4.0). Ele reúne 928 relatórios de eletrocardiograma (ECG) de 12 derivações, distribuídos em quatro classes: normal, batimento anormal, histórico de infarto e infarto.

O ECG foi escolhido por continuidade com o CardioIA, um assistente cardiológico que já usou imagens de ECG na Fase 1. O enunciado também cita o ECG como exemplo. O download é feito direto da fonte primária, sem conta, o que permite rodar o notebook localmente ou no Google Colab sem passos manuais.

## 2. Etapas do pipeline e justificativas

| # | Etapa | O que é feito | Por quê |
|---|---|---|---|
| 1 | Configuração | Detecta o ambiente (local ou Colab), usa uma única GPU, fixa a semente (42) e registra as versões | Reprodutibilidade: a mesma divisão e os mesmos resultados em qualquer execução |
| 2 | Download | Baixa o zip só se ele não existir e confere o SHA-256 | Garante que todos usam o mesmo arquivo, íntegro; a célula pode ser rodada de novo sem refazer o trabalho |
| 3 | Inventário | Mede formato, tamanho e cor das 928 imagens e mostra uma amostra por classe | Decidir as etapas com base em medidas. Resultado: todas em JPEG, 2213×1572 px e RGB, com cabeçalho e rodapé impressos |
| 4 | Recorte | Mantém só a grade do traçado (2109×1235 px); a borda é detectada automaticamente e um `assert` confere que a posição é a mesma em todas as imagens | O cabeçalho e o rodapé trazem ID, data, hora e frequência cardíaca. A CNN poderia aprender esses textos como **atalho** em vez do traçado (Zech et al., 2018). O recorte também remove dados de identificação |
| 5 | Duplicatas e divisão | Remove cópias idênticas (por SHA-256) e divide em 70% treino, 15% validação e 15% teste, de forma estratificada e com semente fixa; a divisão fica salva em `src/divisao_ecg_khan.csv` | Evita **vazamento** de dados (ver seção 3); a estratificação mantém a proporção das classes; o CSV garante que a Parte 2 use a mesma divisão |
| 6 | Conversão e redimensionamento | Recorte → tons de cinza → 448×256 px (filtro LANCZOS) → PNG, organizado em `conjunto/classe/` | A cor do ECG é só a grade, sem valor diagnóstico. O tamanho 448×256 **preserva a proporção** do eixo do tempo, e espremer para 224×224 distorceria a largura das ondas. O PNG não tem perdas e não acrescenta artefatos aos traços finos |
| 7 | Normalização | Pixels de 0 a 255 passam a 0 a 1 (`float32`) e ganham o eixo de canal | Uma escala pequena e uniforme deixa o treino mais estável (Cap11, `rescale=1./255`) |

O tamanho final foi escolhido por medição na GPU usada no projeto (RTX 3060, 12 GB). Com 448×256, cada época leva cerca de 1,5 s na CNN simples e 3,5 s na ResNet50. Com 896×512, a memória se esgotou, e a CNN simples passaria de 112 milhões de parâmetros para treinar com 343 imagens, o que favorece o overfitting.

## 3. Achado principal: imagens duplicadas

A comparação das impressões digitais dos arquivos mostrou que só **491 das 928 imagens são únicas**:

| Classe | Arquivos | Únicas | Treino | Validação | Teste |
|---|---|---|---|---|---|
| batimento anormal | 233 | 233 | 163 | 35 | 35 |
| histórico de infarto | 172 | 86 | 60 | 13 | 13 |
| infarto | 239 | **30** | 21 | 5 | 4 |
| normal | 284 | 142 | 99 | 21 | 22 |
| **total** | 928 | 491 | 343 | 74 | 74 |

Nenhuma imagem aparece em duas classes, então os rótulos são coerentes. Se as cópias fossem divididas ao acaso, porém, uma iria para o treino e outra, idêntica, para o teste. O modelo seria avaliado em imagens que já viu, e as métricas sairiam falsamente altas. Por isso as duplicatas são removidas **antes** da divisão, e um `assert` confirma que cada imagem está em um único conjunto.

## 4. Limitações

- **Infarto com poucos exemplos:** depois da remoção das duplicatas, restam 30 imagens, e só 4 delas no teste. Na Parte 2, o desbalanceamento será compensado com pesos por classe. As métricas dessa classe serão relatadas com as contagens (por exemplo, "3 de 4"), porque cada erro muda o recall em 25 pontos. Esses resultados devem ser lidos como indicativos.
- **Representatividade:** todos os exames vêm de um único instituto e do mesmo modelo de aparelho. Um modelo treinado com eles pode não generalizar para outros equipamentos e populações.
- **Duplicatas só exatas:** a verificação encontra arquivos idênticos byte a byte. Imagens quase iguais (por exemplo, o mesmo exame salvo de novo) não seriam detectadas.

## 5. Reprodutibilidade

Basta rodar o notebook de cima a baixo ("Run All"): ele baixa, confere, processa e divide os dados sozinho. O dataset e as imagens processadas ficam fora do repositório, por causa do tamanho e da licença. No repositório ficam só o notebook, com as saídas da execução, e o CSV da divisão.

Ambiente da execução registrada: Python 3.12.3, TensorFlow 2.21.0, Keras 3.15.1, NumPy 2.5.5, Pillow 13.0.0, scikit-learn 1.9.1 e pandas 3.1.1, em WSL2 com GPU. O notebook também detecta e roda no Google Colab.

**Reprodutibilidade conferida no Google Colab (29/11/2026):** executado do zero numa sessão nova do Colab (GPU L4), direto do repositório, o notebook baixou e conferiu o dataset e produziu **resultados idênticos** aos da execução local: as mesmas 491 imagens únicas, a mesma divisão (343 / 74 / 74, com o infarto em 21 / 5 / 4) e as mesmas estatísticas da normalização (média 239,086 → 0,938). O pipeline é, portanto, reprodutível em outro ambiente, com outra máquina e outras versões de bibliotecas.

## Referências

- KHAN, A. H.; HUSSAIN, M. *ECG Images dataset of Cardiac Patients*. Mendeley Data, v2, 2021. DOI 10.17632/gwbz3fsgp8.2.
- KHAN, A. H.; HUSSAIN, M.; MALIK, M. K. ECG Images dataset of Cardiac and COVID-19 Patients. *Data in Brief*, v. 34, 106762, 2021.
- ZECH, J. R. et al. Variable generalization performance of a deep learning model to detect pneumonia in chest radiographs: a cross-sectional study. *PLoS Medicine*, v. 15, n. 11, e1002683, 2018.
- FIAP. Fase 4, Cap. 11: Decifrando imagens: arquiteturas, fine-tuning e o futuro da visão (§5.2 a 5.5).
