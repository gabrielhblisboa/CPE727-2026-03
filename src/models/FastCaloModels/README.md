# FastCalo Models

Arquiteturas comparadas na classificação elétron × jato com os anéis do calorímetro. Todas recebem um vetor com os 100 anéis seguidos das shower shapes e retornam um logit por evento.

| Nome | Arquitetura | Parâmetros |
|---|---|---|
| `mlp_rings` | 100 → 5 → 1, ReLU (referência do Ringer, só anéis) | 511 |
| `mlp` | 106 → 5 → 1, ReLU | 541 |
| `kan` | BatchNorm + KAN [106, 16, 1], B-splines cúbicas, grade de 5 intervalos | 17.332 |
| `cnn1d` | Conv1D 32 e 64 canais (núcleo 3) sobre os anéis, shower shapes concatenadas antes das camadas densas 128 → 64 → 1 | 425.345 |
| `ftt` | FT-Transformer com um token por camada do calorímetro (7), um por shower shape (6) e [CLS]; 2 blocos, d = 32 | 21.025 |

A KAN segue a implementação vetorizada do [efficient-kan](https://github.com/Blealtan/efficient-kan) e o FT-Transformer segue [Gorishniy et al. (2021)](https://arxiv.org/abs/2106.11959). No FT-Transformer, os anéis de cada camada passam por uma projeção linear própria e formam um único token, o que reduz a sequência de 107 para 14 tokens.

## Uso

```python
import torch
from fastcalo_models import build_model

model = build_model("ftt", n_rings=100, n_shapes=6)
logits = model(torch.rand(32, 106))   # (32, 1)
```

## Testes

```bash
pip install -e '.[dev]'
pytest
```
