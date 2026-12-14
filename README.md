Bu projede meme tümörlerinin iyi huylu (benign) veya kötü huylu (malignant) olarak sınıflandırılması için **Destek Vektör Makinesi (SVM)** ve **Random Forest** algoritmaları karşılaştırılmıştır.

## Veri Seti

- **Ad:** Breast Cancer Wisconsin (Diagnostic)
- **Kaynak:** [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/17/breast+cancer+wisconsin+diagnostic)
- **Boyut:** 569 örnek, 30 sayısal özellik
- **Sınıf dağılımı:** 357 iyi huylu, 212 kötü huylu
- **Eksik değer:** Yok

Özellikler, meme kitlesinden alınan ince iğne aspirasyonu (FNA) görüntülerindeki hücre çekirdeklerinin ölçümlerinden (yarıçap, doku, çevre, alan, düzgünlük vb.) oluşmaktadır.

## Yöntem

1. Keşifsel veri analizi (sınıf dağılımı, korelasyon analizi)
2. Eğitim/test ayrımı: %80 eğitim, %20 test (sınıf oranları korunarak)
3. SVM için özellik ölçekleme (StandardScaler)
4. 5 katlı çapraz doğrulama ile hiperparametre optimizasyonu (GridSearchCV)
5. Test setinde değerlendirme: Accuracy, Precision, Recall, F1, ROC-AUC
6. Görselleştirme: karmaşıklık matrisi, ROC eğrisi, öğrenme eğrisi, özellik önemleri

## Sonuçlar

| Model | Accuracy | Precision | Recall | F1 | ROC-AUC |
|---|---|---|---|---|---|
| SVM | [...] | [...] | [...] | [...] | [...] |
| Random Forest | [...] | [...] | [...] | [...] | [...] |

## Dosyalar

- `breast_cancer_classification.ipynb`: Projenin tüm kodları
- `wdbc.data`: Veri seti
- `figures/`: Oluşturulan grafikler

## Çalıştırma

1. Notebook'u [Google Colab](https://colab.research.google.com) ile açın.
2. Hücreleri sırayla çalıştırın. Dosya yükleme hücresinde `wdbc.data` dosyasını seçin.

**Kullanılan kütüphaneler:** Python 3, pandas, numpy, scikit-learn, matplotlib, seaborn

## Kaynakça

- Wolberg, W., Mangasarian, O., Street, N., & Street, W. (1993). *Breast Cancer Wisconsin (Diagnostic)* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5DW2B
- Pedregosa, F., et al. (2011). Scikit-learn: Machine learning in Python. *Journal of Machine Learning Research, 12*, 2825–2830.
