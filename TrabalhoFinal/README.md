# Trabalho Final

**Comparação de Arquiteturas Profundas para a Identificação Online de Elétrons com os Anéis do Calorímetro do ATLAS na Run 4**

Gabriel Henrique Braga Lisboa

O artigo ([artigo/artigo.pdf](artigo/artigo.pdf)) compara uma MLP, uma CNN1D, uma KAN e um FT-Transformer na separação entre elétrons e jatos hadrônicos com os anéis da etapa rápida de calorimetria do trigger do ATLAS, em simulação da Run 4 com ⟨μ⟩ = 200.

O código do experimento está em [src/experiments/FastCaloComparison](../src/experiments/FastCaloComparison), que usa:

- [src/dataloaders/FastCaloLoader](../src/dataloaders/FastCaloLoader): leitura e pré-processamento dos dados;
- [src/models/FastCaloModels](../src/models/FastCaloModels): arquiteturas;
- [src/modules/BinaryTraining](../src/modules/BinaryTraining): treinamento em validação cruzada e avaliação.

As tabelas (`artigo/tabelas`) e as figuras geradas (`artigo/figuras`, exceto `externas/`) são produzidas por `src/experiments/FastCaloComparison/analysis.py`. Para compilar o artigo:

```bash
cd artigo
pdflatex main && bibtex main && pdflatex main && pdflatex main
```
