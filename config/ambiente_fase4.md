# Ambiente de execução da Fase 4

## Execução local registrada (resultados oficiais)

Os resultados dos relatórios e as saídas salvas nos notebooks vêm desta execução:

| Item | Valor |
|---|---|
| Sistema | Windows com WSL2 (kernel 6.18), Ubuntu 24.04.5 LTS |
| Processador e memória | CPU com AVX-512; 64 GB de RAM (30 GB disponíveis ao WSL) |
| GPU | 2× NVIDIA GeForce RTX 3060 12 GB (driver 621.24); os treinos usam só a GPU 0 |
| Python | 3.12.3, em ambiente virtual (`venv`) |
| Bibliotecas | TensorFlow 2.21.0 (CUDA 12, cuDNN 9), Keras 3.15.1, NumPy 2.5.5, pandas 3.1.1, Pillow 13.0.0, scikit-learn 1.9.1, matplotlib 3.11.2, ipywidgets 8.1.9 ([`requirements-fase4.txt`](requirements-fase4.txt)) |
| Editor | VS Code conectado ao WSL, com um kernel Jupyter próprio (o `LD_LIBRARY_PATH` aponta para as bibliotecas CUDA do `venv`) |

O TensorFlow não usa a GPU no Windows nativo desde a versão 2.11; por isso, o WSL2.

## Teste no Google Colab (29/11/2026)

Os três notebooks foram executados do zero no Colab (Colab Pro, GPU L4, Python 3.13), abertos direto do repositório público:

| Notebook | Resultado |
|---|---|
| `01_preprocessamento` | **idêntico** ao local: 491 imagens únicas, divisão 343 / 74 / 74, mesmas estatísticas da normalização |
| `03_prototipo` | pesos baixados da Release `modelos-v1` e conferidos; o exame PMI(10) foi classificado igual ao local (histórico de infarto, 100%) |
| `02_classificacao` | rodou do início ao fim, retreinando os dois modelos; os números variaram um pouco (ver o [relatório da Parte 2](../document/relatorio_parte2.md), seção 7) |

Diferenças encontradas e tratadas:

- O Colab tem uma versão **mais antiga do Keras**, que não abre o arquivo `.keras` gravado pelo Keras 3.15. Por isso, o protótipo baixa só os **pesos** (`.weights.h5`) e monta a arquitetura pelo código.
- O aviso "Unrecognized runtime 'cardioia'" no Colab é inofensivo: os notebooks guardam o nome do kernel local, e o Colab usa o Python padrão dele.
