# Binary Training

Treinamento e avaliação de classificadores binários em validação cruzada, com PyTorch Lightning.

- `BinaryClassifier`: `LightningModule` que recebe qualquer rede com um logit de saída. Usa entropia cruzada binária com peso da classe positiva igual a $N_\text{fundo}/N_\text{sinal}$ e o otimizador Adam. A cada época, calcula o índice SP máximo sobre todo o conjunto de validação (`val_sp`).
- `train_one`: treina uma inicialização de um *fold* (`StratifiedKFold`, mesmas partições para todos os modelos). A parada antecipada e o checkpoint usam o `val_sp`. Salva o checkpoint, o histórico por época e um JSON com o resultado.
- `evaluate`: escolhe a melhor inicialização de cada *fold*, calcula PD, FA e SP em cada ponto de operação sobre os eventos de validação do *fold*, mede o custo de inferência e grava `folds_long.csv`.

O índice SP é

$$SP = \sqrt{\sqrt{P_D (1 - FA)} \cdot \frac{P_D + (1 - FA)}{2}}$$

e, em cada ponto de operação, o limiar é o quantil $1 - P_D^\text{ref}$ das saídas do sinal.

## Uso

```python
from binary_training import RunPaths, TrainingConfig, evaluate, train_one

cfg = TrainingConfig(max_epochs=300, batch_size=1024, n_splits=5, n_inits=5, seed=512)
paths = RunPaths("results/meu_modelo")
for fold in range(1, cfg.n_splits + 1):
    for init in range(1, cfg.n_inits + 1):
        train_one(build_network, X, y, fold, init, cfg, paths)
long = evaluate(build_network, X, y, paths, {"tight": 0.9958})
```

`build_network` é uma função sem argumentos que retorna uma nova instância da rede.

## Testes

```bash
pip install -e '.[dev]'
pytest
```
