# Trabalho Prático — Desafio Kaggle (Machine Learning 269922)

* **Instituição:** Universidade de Passo Fundo (UPF)
* **Professor:** Diego Inácio Patricio
* **Dupla:** Artur Mesquita Jaeger (188354) e Octavio Francisco Petry Bortoluzzi (188380)
* **Desafio Kaggle:** [Ghouls, Goblins, and Ghosts... Boo!](https://www.kaggle.com/competitions/ghouls-goblins-and-ghosts-boo)
* **Repositório:** https://github.com/OctavioFPB/Machine_Learning_CompKaggle

## Conteúdo da Entrega

* `Trabalho_MachineLearning_Jaeger_Bortoluzzi.ipynb` — Notebook completo (EDA, preparação sem vazamento, protocolo único + baseline, 3 tentativas com busca de hiperparâmetros e comparação crítica).
* `submissions/` — Arquivos CSV prontos para envio no Kaggle (*Late Submission*):
  * `sub_tentativa1_logreg.csv` (`LogisticRegression`)
  * `sub_tentativa2_rf.csv` (`RandomForestClassifier`)
  * `sub_tentativa3_mlp.csv` (`MLPClassifier`)
* `requirements.txt` — Dependências Python.

## Como Reproduzir os Resultados

1. **Instale as dependências:**
   ```bash
   pip install -r requirements.txt
   ```
2. **Baixe os dados oficiais do Kaggle** (não incluídos neste repositório conforme orientações da disciplina):
   * Acesse https://www.kaggle.com/competitions/ghouls-goblins-and-ghosts-boo/data
   * Salve `train.csv` e `test.csv` na pasta raiz do projeto (ou em uma subpasta `data/`).
3. **Execute o notebook de início ao fim:**
   * Abra `Trabalho_MachineLearning_Jaeger_Bortoluzzi.ipynb` no Jupyter ou Google Colab e clique em **Executar tudo** (*Run All*).
   * Todas as etapas usam semente fixa (`RANDOM_STATE = 42`), reproduzindo exatamente as métricas, figuras (`figures/`) e arquivos de submissão (`submissions/`).
