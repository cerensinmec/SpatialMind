# SpatialMind

### Piksel Komşuluk Bilgisinin Derin Öğrenme Modelleri Üzerindeki Etkisi

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![Computer Vision](https://img.shields.io/badge/Computer%20Vision-Research-blue)
![Deep Learning](https://img.shields.io/badge/Deep%20Learning-CNN%20%7C%20MLP-orange)

## Proje Hakkında

SpatialMind, görüntülerdeki doğal piksel komşuluk ilişkilerinin derin öğrenme modellerinin sınıflandırma performansı üzerindeki etkisini inceleyen deneysel bir bilgisayarlı görü araştırmasıdır.

Çalışmada, yaklaşık eşit parametre sayısına sahip CNN ve MLP mimarileri, özgün ve piksel konumları karıştırılmış görüntüler üzerinde kontrollü deneylerle karşılaştırılmıştır.

## Araştırma Sorusu

Bir görüntünün piksel değerleri korunurken uzamsal düzeni bozulursa, farklı sinir ağı mimarilerinin öğrenme ve sınıflandırma performansı nasıl değişir?

## Projenin Öne Çıkan Özellikleri

- 17.092 biyomedikal görüntü
- 8 farklı kan hücresi sınıfı
- 2 farklı derin öğrenme mimarisi
- 4 kontrollü deney koşulu
- 5 farklı rastgelelik tohumu (seed)
- 20 bağımsız model eğitimi
- Toplam 600 eğitim epoch'u
- İstatistiksel hipotez testleri
- Tekrarlanabilir deney tasarımı

## Veri Seti

Çalışmada MedMNIST koleksiyonuna ait BloodMNIST veri seti kullanılmıştır.

| Özellik | Değer |
|---|---|
| Toplam görüntü | 17.092 |
| Eğitim | 11.959 |
| Doğrulama | 1.712 |
| Test | 3.421 |
| Sınıf sayısı | 8 |
| Görüntü boyutu | 28 × 28 |
| Renk kanalı | RGB |

Veri seti: https://medmnist.com/

## Metodoloji

Her seed için 784 piksel konumundan oluşan sabit bir permütasyon üretilmiştir. Bu permütasyon tüm görüntülere, veri ayrımlarına ve RGB kanallarına aynı şekilde uygulanmıştır.

Bu yöntemle piksel değerleri ve sınıf etiketleri korunurken görüntülerin doğal uzamsal komşuluk ilişkileri bozulmuştur.

![Özgün ve karıştırılmış görüntüler](figures/01_original_vs_shuffled.png)

## Model Mimarileri

| Model | Mimari | Parametre sayısı |
|---|---|---:|
| CNN | LeNet-5 tabanlı evrişimsel sinir ağı | 44.556 |
| MLP | Çok katmanlı algılayıcı | 44.630 |

Modeller arasındaki parametre sayısı farkı yaklaşık %0,17'dir. Böylece model büyüklüğünün etkisi mümkün olduğunca kontrol altında tutulmuştur.

## Deney Tasarımı

| Deney | Model | Görüntü türü |
|---|---|---|
| D1 | CNN | Özgün |
| D2 | CNN | Karıştırılmış |
| D3 | MLP | Özgün |
| D4 | MLP | Karıştırılmış |

### Eğitim Parametreleri

| Parametre | Değer |
|---|---|
| Epoch | 30 |
| Batch size | 64 |
| Optimizer | Adam |
| Learning rate | 0.001 |
| Seed sayısı | 5 |
| Model seçim kriteri | En düşük doğrulama kaybı |

## Performans Sonuçları

Beş bağımsız eğitim üzerinden elde edilen ortalama test sonuçları:

| Model | Görüntü türü | Accuracy | Macro F1 |
|---|---|---:|---:|
| CNN | Özgün | %86,00 | %83,42 |
| CNN | Karıştırılmış | %78,61 | %76,11 |
| MLP | Özgün | %79,98 | %76,67 |
| MLP | Karıştırılmış | %81,39 | %78,63 |

### Temel Bulgular

- CNN, özgün görüntüler üzerinde en yüksek ortalama sınıflandırma performansını göstermiştir.
- Piksel komşuluk ilişkilerinin bozulması CNN doğruluğunda 7,39 yüzde puanlık düşüşe neden olmuştur.
- MLP mimarisi sabit piksel permütasyonuna karşı daha düşük duyarlılık göstermiştir.
- MLP performansındaki ortalama artış istatistiksel olarak anlamlı bulunmamıştır.
- Bulgular, model mimarisi ile verinin uzamsal organizasyonu arasındaki uyumun önemini göstermektedir.

## İstatistiksel Analiz

Model performansındaki değişimleri değerlendirmek için eşleştirilmiş t-testi, Wilcoxon işaretli sıralar testi ve Holm çoklu karşılaştırma düzeltmesi kullanılmıştır.

CNN ve MLP arasındaki performans kaybı farkı, eşleştirilmiş t-testlerinde Holm düzeltmesi sonrasında anlamlı bulunmuştur. Ancak Wilcoxon testleri bu sonucu desteklememiştir.

Bu nedenle sonuçlar, deney kapsamı ve örneklem büyüklüğü dikkate alınarak değerlendirilmiştir.

## Proje Yapısı

```text
SpatialMind/
├── BloodMNIST_CNN_MLP.ipynb
├── figures/
├── results/
├── runs/
├── checkpoints/
├── config.yaml
├── requirements.txt
├── .gitignore
└── README.md
```

- `figures/`: Deney grafikleri ve görselleştirmeler
- `results/`: Performans metrikleri ve istatistiksel analizler
- `runs/`: Model eğitim kayıtları
- `checkpoints/`: Eğitilmiş model ağırlıkları
- `config.yaml`: Deney yapılandırması
- `requirements.txt`: Proje bağımlılıkları

## Kurulum ve Çalıştırma

Repository'yi klonlayın:

```bash
git clone https://github.com/cerensinmec/SpatialMind.git
cd SpatialMind
```

Gerekli bağımlılıkları yükleyin:

```bash
pip install -r requirements.txt
```

`BloodMNIST_CNN_MLP.ipynb` dosyasını Jupyter Notebook veya Google Colab üzerinden açarak hücreleri sırasıyla çalıştırın.

BloodMNIST veri seti notebook üzerinden otomatik olarak indirilir.

## Kullanılan Teknolojiler ve Yöntemler

- Python
- PyTorch
- Jupyter Notebook
- MedMNIST
- Convolutional Neural Networks
- Multilayer Perceptron
- Pixel Permutation
- Statistical Hypothesis Testing
- Data Visualization
- Experimental Design

## Sınırlılıklar ve Gelecek Çalışmalar

Araştırma tek bir veri seti, iki model mimarisi ve beş farklı seed ile sınırlıdır.

Gelecek çalışmalarda farklı görüntü çözünürlükleri, daha büyük veri setleri, farklı permütasyon yöntemleri ve Vision Transformer gibi alternatif mimariler değerlendirilebilir.

Bu proje klinik tanı amacıyla geliştirilmemiştir.

## Geliştirici

**Ceren Sinmeç**

Bilgisayar Mühendisliği — İstanbul Medeniyet Üniversitesi

GitHub: https://github.com/cerensinmec

---

Bu proje bilgisayarlı görü ve derin öğrenme alanlarında kontrollü deney tasarımı, model karşılaştırması ve istatistiksel performans analizi amacıyla geliştirilmiştir.
