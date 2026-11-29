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
| **Toplam** | **2.892** |

Orijinal görüntüler 300 × 300 piksel boyutundadır. Eğitim öncesinde görüntüler 128 × 128 piksel boyutuna dönüştürülmüştür.

Veri seti notebook içerisindeki kodlar aracılığıyla otomatik olarak indirilmektedir. Manuel olarak veri seti indirmeye gerek yoktur.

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

**Feature Extraction:** Önceden eğitilmiş katmanlar dondurularak yalnızca yeni sınıflandırma katmanının ağırlıkları eğitilmiştir.

**Fine-tuning:** MobileNetV2 modelinin son 30 katmanı seçilmiş, Batch Normalization katmanları dondurulmuş ve eğitime açık katmanlar düşük learning rate ile yeniden eğitilmiştir.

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
├── results/            # Final proje raporu (PDF)
├── requirements.txt    # Gerekli Python kütüphaneleri
├── README.md           # Proje açıklaması
└── .gitignore
```

## 7. Projeyi Çalıştırma

Repository private olduğu için öncelikle GitHub üzerinden gönderilen Collaborator davetinin kabul edilmesi gerekmektedir.

Projeyi çalıştırmak için aşağıdaki iki yöntemden biri tercih edilebilir.

### Yöntem 1: Google Colab (Önerilen)

Bu yöntem için bilgisayarınıza Python, Anaconda, Git veya JupyterLab kurmanız gerekmez. Google hesabınızın ve internet bağlantınızın olması yeterlidir.

#### Adım 1 — Notebook dosyasını indirme

1. GitHub repository'sindeki `notebooks/` klasörüne girin.
2. `.ipynb` uzantılı notebook dosyasını açın.
3. Download raw file seçeneğini kullanarak dosyayı bilgisayarınıza indirin.

#### Adım 2 — Google Colab'a yükleme

1. [Google Colab](https://colab.research.google.com/) adresine girin.
2. Google hesabınızla giriş yapın.
3. File → Upload notebook (Dosya → Not defteri yükle) seçeneğine tıklayın.
4. İndirdiğiniz `.ipynb` dosyasını yükleyin.

#### Adım 3 — GPU etkinleştirme

1. Runtime → Change runtime type (Çalışma zamanı → Çalışma zamanı türünü değiştir) seçeneğine tıklayın.
2. Hardware accelerator (Donanım hızlandırıcı) bölümünden mevcutsa T4 GPU'yu seçin.
3. Save (Kaydet) butonuna tıklayın.

#### Adım 4 — Projeyi çalıştırma

Runtime → Run all (Çalışma zamanı → Tümünü çalıştır) seçeneğine tıklayın.

Notebook içerisindeki hücreler sırasıyla çalıştırılacaktır.

- Veri seti otomatik olarak indirilecektir.
- MobileNetV2 modelinin önceden eğitilmiş ağırlıkları otomatik olarak indirilecektir.
- Gerekli kütüphanelerin büyük bölümü Google Colab ortamında hazır bulunmaktadır.
- Üç model sırasıyla eğitilecek ve değerlendirilecektir.
- Eğitim grafikleri, confusion matrix ve model karşılaştırma sonuçları oluşturulacaktır.

GPU kullanılamıyorsa proje CPU ile de çalıştırılabilir ancak eğitim süresi uzayabilir.

### Yöntem 2: Kendi Bilgisayarınızda JupyterLab ile Çalıştırma

Aşağıdaki yöntem için bilgisayarınızda Git ve Anaconda kurulu olmalıdır.

#### Adım 1 — Repository'yi klonlama

Anaconda Prompt veya uygun bir terminal üzerinden aşağıdaki komutları çalıştırın:

```bash
git clone https://github.com/suudenascetin/DLA-project.git
cd DLA-project
```

Alternatif olarak GitHub repository'sindeki Code → Download ZIP seçeneğiyle projeyi indirebilir, ZIP dosyasını çıkartarak proje klasörüne girebilirsiniz.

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

JupyterLab tarayıcı üzerinden açılacaktır.

#### Adım 5 — Notebook'u çalıştırma

1. `notebooks/` klasörüne girin.
2. `.ipynb` uzantılı notebook dosyasını açın.
3. Oluşturduğunuz Python ortamına ait kernel'i seçin.
4. Run → Run All Cells seçeneğine tıklayın.

Veri seti otomatik olarak indirilecek ve model eğitimleri başlayacaktır.

## 8. Önemli Notlar

- Sadece projeyi incelemek ve sunuma hazırlanmak için modelleri yeniden eğitmenize gerek yoktur.
- Notebook içerisinde eğitim çıktıları, grafikler ve değerlendirme sonuçları kayıtlıdır.
- `results/` klasöründeki PDF dosyasından da projenin tamamını inceleyebilirsiniz.
- Tüm hücrelerin yeniden çalıştırılması modelleri yeniden eğitecektir.
- Yeniden eğitim sonucunda performans değerleri farklılık gösterebilir.
- GPU kullanılması eğitim süresini azaltabilir.
- Veri setinin ve pretrained ağırlıkların indirilmesi için internet bağlantısı gereklidir.
- Kütüphanelerin sürümleri sabitlenmediği için farklı çalışma ortamlarında sürüm farklılıkları oluşabilir.
- Yerel Python ortamında çalışma ayrıca test edilmemiştir. Bu nedenle Google Colab kullanılması önerilmektedir.

## 9. Projenin Sınırlılıkları

- Veri setinin çeşitliliği sınırlıdır.
- Modelin gerçek dünya koşullarındaki performansı değerlendirilmemiştir.
- Deneyler birden fazla random seed ile tekrarlanmamıştır.
- Test veri seti önceki model geliştirme aşamalarında da incelenmiştir.
- Daha güçlü bir genelleme değerlendirmesi için bağımsız bir veri seti kullanılabilir.

## 10. Sonuç

Üç farklı Deep Learning yaklaşımı geliştirilmiş, eğitilmiş ve karşılaştırılmıştır.

CNN modeline Data Augmentation uygulanması test accuracy değerinde iyileşme sağlamamış ancak precision değerini artırmış ve test loss değerini düşürmüştür.

MobileNetV2 modeli ise Transfer Learning ve Fine-tuning sonucunda %99,19 test accuracy değerine ulaşarak değerlendirilen modeller arasında en başarılı model olmuştur.

Bu proje Deep Learning dersi kapsamında akademik amaçlarla geliştirilmiştir.
