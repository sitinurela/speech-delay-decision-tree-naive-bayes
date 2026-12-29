# Classification Models for Early Speech Delay Detection Using Decision Tree and Naive Bayes

This project uses **10-Fold Cross Validation** to evaluate and compare **Decision Tree (CART)** and **Naive Bayes** on **80 anonymized medical records** of children aged 2–6 years as an early screening tool for speech delay risk.

## Key Results

Evaluation metrics below reflect the published study results, with `Typical (0)` as the default reference class in `caret::confusionMatrix()`:

| Metric | Decision Tree (`rpart`) | Naive Bayes (`klaR`) |
| :--- | :---: | :---: |
| Accuracy (10-Fold CV) | 87.46% | 71.13% |
| Kappa (10-Fold CV) | 0.7613 | 0.3546 |
| Accuracy (Confusion Matrix) | 87.50% | 55.00% |
| Precision | 78.26% | Undefined (`NA`) |
| Recall / Sensitivity | 100.00% | 0.00% |
| F1-score | 87.80% | Undefined (`NA`) |
| Specificity | 77.27% | 100.00% |
| Kappa (Confusion Matrix) | 0.7537 | 0.0000 |

## Dataset and Variables

The dataset (`data/data_bicara.csv`) contains 80 anonymized records with the following variables:

- `usia_bulan`: child's age in months (24–72 months)
- `jenis_kelamin`: child's sex (`0` = Female, `1` = Male)
- `jenis_persalinan`: delivery method (`0` = Vaginal / Normal, `1` = Cesarean)
- `riwayat_keluarga`: family history of speech delay (`0` = No, `1` = Yes)
- `kalimat_2_3_kata`: ability to form 2–3 word phrases (`0` = Not yet, `1` = Yes)
- `instruksi_sederhana`: ability to follow simple instructions (`0` = Not yet, `1` = Yes)
- `status_bicara`: target class (`0` = Typical, `1` = Speech Delay)

## Most Influential Predictors (Decision Tree Variable Importance)

1. **Ability to form 2–3 word phrases** (`100.00`) — primary root split in the tree
2. **Age in months** (`28.87`)
3. **Ability to follow simple instructions** (`21.57`)
4. **Delivery method** (`16.27`)
5. **Family history of speech delay** (`0.42`)
6. **Child's sex** (`0.00`)

## Key Technical Takeaway

Decision Tree performed far more reliably on this dataset. When binary `0`/`1` indicators were treated as numeric inputs under continuous density assumptions, Naive Bayes predicted every record into the `Speech Delay` class due to sensitivity to binary feature distributions and the conditional independence assumption.

![Decision Tree for Early Speech Delay Screening](outputs/pohon_keputusan.png)

![Decision Tree vs. Naive Bayes Performance](outputs/perbandingan_metrik.png)

## Repository Structure

- `laporan_speech_delay.qmd` & `laporan_speech_delay.html` — reproducible Quarto source and rendered HTML report
- `data/data_bicara.csv` — anonymized dataset (80 observations)
- `naskah/artikel_speech_delay.pdf` — full research article (in Indonesian, PDF)
- `outputs/` — exported Decision Tree diagram and metric comparison chart

## Disclaimer

This model is intended strictly as an **early screening aid**, not as a substitute for clinical diagnosis by a pediatrician or speech-language pathologist.
