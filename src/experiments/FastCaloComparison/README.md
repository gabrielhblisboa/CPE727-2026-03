# Comparação de arquiteturas para a identificação de elétrons com os anéis do FastCalo

Experimento do trabalho final. Compara cinco classificadores (MLP só com anéis, MLP, KAN, CNN1D e FT-Transformer) na separação entre elétrons e jatos hadrônicos com os 100 anéis do calorímetro do ATLAS, em simulação da Run 4 com ⟨μ⟩ = 200. A comparação é feita para $30 \le E_T < 40$ GeV em duas regiões: barril ($|\eta| < 0{,}8$) e crack ($1{,}37 \le |\eta| < 1{,}54$). O artigo está em [TrabalhoFinal](../../../TrabalhoFinal).

O experimento usa os pacotes [FastCaloLoader](../../dataloaders/FastCaloLoader), [FastCaloModels](../../models/FastCaloModels) e [BinaryTraining](../../modules/BinaryTraining).

## Protocolo

- Validação cruzada estratificada com 5 *folds* e *seed* 512, com as mesmas partições para todos os modelos.
- Entropia cruzada binária ponderada, Adam com taxa de aprendizado $10^{-3}$, lotes de 1024 eventos.
- Parada antecipada pelo índice SP máximo de validação, com paciência de 25 épocas e limite de 300.
- Várias inicializações por *fold*, das quais é mantida a de maior SP de validação (ver `config.yaml`).
- Figuras de mérito nos pontos de operação Tight, Medium, Loose e Very Loose ($P_D$ de 99,58%, 99,76%, 99,80% e 99,84%), sobre os eventos de validação de cada *fold*, reportadas como média ± desvio padrão entre os *folds*.

## Dados

Os arquivos parquet devem ficar em `Data/mu200/` na raiz do repositório (a pasta `Data/` está no `.gitignore`). O caminho pode ser trocado em `config.yaml` ou com `--data-path` em cada script.

## Instalação

Com `pip`, a partir desta pasta:

```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
```

Com Docker, a partir da raiz do repositório:

```bash
docker build -f src/experiments/FastCaloComparison/Dockerfile -t fastcalo-comparison .
docker run --rm -v "$PWD/Data:/workspace/Data" -v "$PWD/results:/workspace/results" \
    -v "$PWD/TrabalhoFinal:/workspace/TrabalhoFinal" fastcalo-comparison
```

## Execução

Tudo de uma vez (treinos já feitos são pulados):

```bash
./run_all.sh
```

Ou por etapas:

```bash
python train.py --model ftt --region crack                  # todos os folds e inicializações
python train.py --model ftt --region crack --fold 2 --init 1
python evaluate.py --model ftt --region crack
python measure_cost.py                                      # custo de inferência de todos os modelos
python analysis.py                                          # tabelas e figuras do artigo
```

`analysis.py` escreve as tabelas e figuras em `TrabalhoFinal/artigo/tabelas` e `TrabalhoFinal/artigo/figuras`. O custo de inferência é medido em CPU, em três rodadas intercaladas entre os modelos, e é guardada a mediana de cada *fold*.

## Saída

Para cada modelo e região, em `results/FastCaloComparison/<modelo>/<regiao>/`:

| Arquivo | Conteúdo |
|---|---|
| `checkpoints/fold_F_init_I.{ckpt,json}` | pesos da época de maior SP de validação e resumo do treino |
| `history/fold_F_init_I.csv` | *loss* de treino, *loss* de validação e SP de validação por época |
| `folds/val_indices_fold_F.npy` | eventos de validação de cada *fold* |
| `scores/fold_F.parquet` | saída da melhor inicialização do *fold* para todos os eventos da região |
| `folds_long.csv` | PD, FA e SP por *fold* e ponto de operação, AUC e custo |
| `best_model.json` | melhor *fold* e inicialização pelo SP de validação |

## Resultados

$FA$ no ponto Tight (%, média ± desvio padrão entre os *folds*) e tempo de inferência em lote:

| Modelo | Barril | Crack | Inferência [µs/evento] |
|---|---|---|---|
| MLP (anéis) | 0,28 ± 0,02 | 2,99 ± 0,52 | 0,04 |
| MLP | 0,22 ± 0,02 | 1,49 ± 0,36 | 0,04 |
| KAN | 0,18 ± 0,03 | 2,02 ± 1,16 | 11 |
| CNN1D | 0,24 ± 0,03 | 1,36 ± 0,42 | 28 |
| FT-Transformer | 0,19 ± 0,01 | 1,17 ± 0,35 | 11 |
