# FastCalo Loader

Leitura dos dados de simulação do ATLAS para a Run 4 (⟨μ⟩ = 200) usados na identificação de elétrons no trigger. Cada linha é um candidato reconstruído na etapa rápida de calorimetria (FastCalo), com os 100 anéis concêntricos de energia e as variáveis do *cluster* das quais são calculadas as *shower shapes*.

Os arquivos são parquet com, entre outras, as colunas:

| Coluna | Conteúdo |
|---|---|
| `trig_L2_calo_rings` | lista com os 100 anéis (PS 8, EM1 64, EM2 8, EM3 8, HAD1–3 4 cada) |
| `trig_L2_calo_et`, `trig_L2_calo_eta` | energia transversa (MeV) e pseudorrapidez |
| `trig_L2_calo_e237`, `e277`, `emaxs1`, `e2tsts1`, `ehad1`, `fracs1`, `weta2`, `wstot` | variáveis do *cluster* |
| `target` | 1 para elétrons (Z→ee), 0 para jatos |
| `bkg_provenance` | fatia JZ das amostras de jatos |
| `mc_isTruthElectronFromZ`, `mc_isTruthElectronAny`, `el_lhmedium`, `el_lhvloose` | informação de simulação e critérios offline usados na seleção |

## Uso

```python
from fastcalo_loader import REGIONS, DatasetConfig, FastCaloPreprocessor, load_region

config = DatasetConfig(
    data_path="Data/mu200",
    rings_col="trig_L2_calo_rings", et_col="trig_L2_calo_et", eta_col="trig_L2_calo_eta",
    label_col="target", id_col="id",
    background_col="bkg_provenance", background_values=["JZ0", "JZ1", "JZ2", "JZ3"],
    signal_cuts=["mc_isTruthElectronFromZ", "el_lhmedium"],
    background_vetoes=["mc_isTruthElectronAny", "el_lhvloose"],
)
df = load_region(config, REGIONS["crack"])
preprocessor = FastCaloPreprocessor()
X = preprocessor.fit_transform(df)   # (N, 106): anéis norm1 + 6 shower shapes padronizadas
y = df["label"].to_numpy()
```

`load_region` aplica a seleção de treino (sinal: elétron verdadeiro do Z que passa LHMedium; ruído de fundo: jatos JZ0–JZ3 sem associação a elétron verdadeiro que falham LHVLoose) e restringe a uma região de $E_T \times |\eta|$. As regiões definidas são `barrel` ($30 \le E_T < 40$ GeV, $|\eta| < 0{,}8$) e `crack` ($30 \le E_T < 40$ GeV, $1{,}37 \le |\eta| < 1{,}54$).

`FastCaloPreprocessor` normaliza os anéis pela soma absoluta de cada evento (norm1) e calcula as shower shapes $R_\eta$, $E_\text{ratio}$, $R_\text{had,1}$, $f_1$, $w_{\eta,2}$ e $w_\text{stot}$, padronizadas pela média e desvio padrão da região e limitadas a $\pm 10\sigma$. Com `with_shapes=False`, retorna apenas os anéis.

## Testes

```bash
pip install -e '.[dev]'
pytest
```
