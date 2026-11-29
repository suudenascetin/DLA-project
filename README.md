# Rock Paper Scissors Image Classification

Deep Learning dersi kapsamında geliştirilen, taş, kâğıt ve makas el hareketlerini sınıflandırmayı amaçlayan bir görüntü sınıflandırma projesidir.

## 1. Projenin Amacı

Bu projede üç farklı Deep Learning yaklaşımı kullanılarak modellerin sınıflandırma başarısı ve genelleme performansı karşılaştırılmıştır.

- Baseline CNN
- CNN + Data Augmentation
- MobileNetV2 + Transfer Learning ve Fine-tuning

## 2. Veri Seti

Projede toplam 2.892 RGB görüntü içeren Rock Paper Scissors veri seti kullanılmıştır.

| Veri Seti | Görüntü Sayısı |
|---|---:|
| Training | 2.016 |
| Validation | 504 |
| Test | 372 |
| Toplam | 2.892 |

Orijinal görüntüler 300 × 300 piksel boyutundadır. Eğitim öncesinde görüntüler 128 × 128 piksel boyutuna dönüştürülmüştür.

Veri seti notebook içerisindeki kodlar aracılığıyla otomatik olarak indirilmektedir. Ayrıca veri seti indirmeye gerek yoktur.

## 3. Kullanılan Modeller

### 3.1. Baseline CNN

Başlangıç performansını belirlemek amacıyla sıfırdan geliştirilen CNN modelidir.

- Convolutional Layers (32, 64, 128 filtre)
- ReLU
- Max Pooling
- Global Average Pooling
- Dense Layer
- Dropout
- Softmax

### 3.2. CNN + Data Augmentation

Baseline CNN mimarisine veri artırma teknikleri eklenerek modelin genelleme performansının iyileştirilmesi amaçlanmıştır.

Kullanılan veri artırma teknikleri:

- Random Horizontal Flip
- Random Rotation
- Random Zoom
- Random Contrast

### 3.3. MobileNetV2 + Transfer Learning

Önceki modellerin yüksek validation accuracy değerlerine rağmen test verisinde yeterli başarıyı gösterememesi nedeniyle Transfer Learning yaklaşımı uygulanmıştır.

ImageNet üzerinde önceden eğitilmiş MobileNetV2 modeli kullanılmıştır.

Eğitim iki aşamada gerçekleştirilmiştir:

**Feature Extraction:** Önceden eğitilmiş katmanlar dondurularak yalnızca yeni sınıflandırma katmanı eğitilmiştir.

**Fine-tuning:** MobileNetV2 modelinin son 30 katmanı seçilmiş, Batch Normalization katmanları dondurulmuş ve düşük learning rate ile eğitim gerçekleştirilmiştir.

## 4. Model Karşılaştırması

| Model | Accuracy | Precision | Recall | F1-score | Test Loss |
|---|---:|---:|---:|---:|---:|
| Baseline CNN | %73,92 | 0.8110 | 0.7392 | 0.7015 | 1.2208 |
| CNN + Augmentation | %69,35 | 0.8403 | 0.6935 | 0.6957 | 0.9689 |
| MobileNetV2 + Fine-tuning | **%99,19** | **0.9921** | **0.9919** | **0.9919** | **0.0200** |

Precision, Recall ve F1-score değerleri macro averaging yöntemiyle hesaplanmıştır.

En başarılı model MobileNetV2 olmuştur.

- Test görüntüsü: 372
- Doğru tahmin: 369
- Yanlış tahmin: 3
- Test Accuracy: %99,19

Model yalnızca üç Paper görüntüsünü Rock olarak yanlış sınıflandırmıştır.

## 5. Kullanılan Teknolojiler

- Python
- TensorFlow
- Keras
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Google Colab
- JupyterLab

## 6. Repository Yapısı

```text
DLA-project/
├── notebooks/          # Projenin Jupyter Notebook dosyası
├── results/            # Final proje raporu
├── requirements.txt    # Gerekli Python kütüphaneleri
├── README.md           # Proje açıklaması
└── .gitignore
```

## 7. Projeyi Çalıştırma

Repository private olduğu için öncelikle GitHub üzerinden gönderilen Collaborator davetinin kabul edilmesi gerekmektedir.

Projeyi çalıştırmak için aşağıdaki iki yöntemden biri tercih edilebilir.

### Yöntem 1: Google Colab (Önerilen)

Projenin eğitim ve değerlendirme işlemleri Google Colab ortamında gerçekleştirilmiştir.

1. Repository içerisindeki `notebooks/` klasörüne girin.
2. `.ipynb` uzantılı notebook dosyasını indirin.
3. [Google Colab](https://colab.research.google.com/) adresine girin.
4. Dosya → Not Defteri Yükle seçeneğine tıklayın.
5. İndirdiğiniz notebook dosyasını yükleyin.
6. Çalışma Zamanı → Çalışma Zamanı Türünü Değiştir seçeneğine tıklayın.
7. Mevcutsa donanım hızlandırıcı olarak T4 GPU seçin.
8. Çalışma Zamanı → Tümünü Çalıştır seçeneğine tıklayın.

Veri seti ve MobileNetV2 modelinin pretrained ağırlıkları otomatik olarak indirilecektir.

Google Colab ortamında gerekli kütüphanelerin büyük bölümü hazır bulunmaktadır.

### Yöntem 2: Kendi Bilgisayarınızda JupyterLab ile Çalıştırma

Bilgisayarınızda Git ve Anaconda kurulu olmalıdır.

#### Adım 1 — Repository'yi klonlama

Terminal veya Anaconda Prompt üzerinden:

```bash
git clone https://github.com/suudenascetin/DLA-project.git
cd DLA-project
```

#### Adım 2 — Python ortamı oluşturma

```bash
conda create -n rps-project python=3.11 -y
conda activate rps-project
```

#### Adım 3 — Gerekli kütüphaneleri yükleme

```bash
python -m pip install -r requirements.txt
```

#### Adım 4 — JupyterLab başlatma

```bash
jupyter lab
```

#### Adım 5 — Notebook'u çalıştırma

1. `notebooks/` klasörüne girin.
2. `.ipynb` dosyasını açın.
3. Uygun Python kernel'ini seçin.
4. Run → Run All Cells seçeneğine tıklayın.

## 8. Önemli Notlar

- Sadece projeyi incelemek ve sunuma hazırlanmak için modelleri yeniden eğitmenize gerek yoktur.
- Notebook içerisinde eğitim çıktıları, grafikler ve değerlendirme sonuçları kayıtlıdır.
- Tüm hücrelerin yeniden çalıştırılması modelleri yeniden eğitecektir.
- Yeniden eğitim sonucunda performans değerleri farklılık gösterebilir.
- GPU kullanılması eğitim süresini azaltabilir.
- Veri setinin ve pretrained ağırlıkların indirilmesi için internet bağlantısı gereklidir.
- Yerel Python ortamında çalışma ayrıca test edilmemiştir.

## 9. Projenin Sınırlılıkları

- Veri setinin çeşitliliği sınırlıdır.
- Modelin gerçek dünya koşullarındaki performansı değerlendirilmemiştir.
- Deneyler birden fazla random seed ile tekrarlanmamıştır.
- Test veri seti önceki model geliştirme aşamalarında da incelenmiştir.
- Daha güçlü bir genelleme değerlendirmesi için bağımsız bir veri seti kullanılabilir.

## 10. Sonuç

Üç farklı Deep Learning yaklaşımı geliştirilmiş, eğitilmiş ve karşılaştırılmıştır.

MobileNetV2 modeli, Transfer Learning ve Fine-tuning sonucunda %99,19 test accuracy değerine ulaşarak en başarılı model olmuştur.

Bu proje Deep Learning dersi kapsamında akademik amaçlarla geliştirilmiştir.
