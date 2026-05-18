# E-Commerce Sentiment Analysis & Insight Extraction with NLP

Bu proje; bir e-ticaret platformundaki müşteri yorumlarını (text data) analiz ederek **Pozitif, Olumsuz ve Nötr** olarak sınıflandıran ve işletme sahiplerinin aksiyon almasını kolaylaştırmak adına en çok şikayet edilen odak noktalarını (anahtar kelimeler) otomatik olarak tespit eden uçtan uca bir Doğal Dil İşleme (NLP) hattıdır.

## 📌 İş Senaryosu ve Problem Tanımı
Müşterilerin sadece verdikleri yıldız puanlarına bakmak, ürünler veya satıcılar hakkındaki gizli şikayetleri ya da övgüleri anlamak için yetersiz kalır. Binlerce metin verisini manuel incelemek imkansız olduğundan; metin madenciliği yöntemleriyle duygu analizi yapılması ve satıcı kalite puanlarının dinamik olarak güncellenmesi hedeflenmiştir. Ayrıca operasyonel iyileştirmeler için olumsuz geri bildirimlerin kök nedenleri (en sık geçen kelimeler) görselleştirilmiştir.

## 📊 Veri Seti: Women's Clothing E-Commerce Reviews
Projede, gerçek tüketici reflekslerini yansıtan ve Kaggle üzerinde yer alan **Women's Clothing E-Commerce Reviews** veri seti kullanılmıştır. 
* Orijinal veri setinden `Review Text` ve `Rating` sütunları filtrelenmiş, boş yorumlar temizlenmiştir.
* **Etiketleme Stratejisi:** Yıldız puanları iş mantığına göre şu şekilde sınıflandırılmıştır:
  * `1 - 2 Yıldız` ➡️ **Negatif**
  * `3 Yıldız` ➡️ **Nötr**
  * `4 - 5 Yıldız` ➡️ **Pozitif**

## 🛠️ Kullanılan Teknolojiler ve Kütüphaneler
* **Programlama Dili:** Python
* **Veri Manipülasyonu & Analizi:** Pandas, NumPy
* **Veri Görselleştirme:** Matplotlib, Seaborn
* **Doğal Dil İşleme (NLP):** NLTK (Stopwords, WordNetLemmatizer, Tokenizer)
* **Makine Öğrenmesi:** Scikit-learn (TfidfVectorizer, SVC, Train-Test Split)

## ⚙️ Proje Mimarisi ve İşlem Adımları

### 1. Metin Ön İşleme (Text Preprocessing)
Metin verilerinin gürültüden arındırılması ve standartlaştırılması için `clean_text` fonksiyonu altında şu adımlar uygulanmıştır:
* Tüm metin küçük harfe çevrilmiş, regex yardımıyla noktalama işaretleri ve rakamlar kaldırılmıştır.
* `word_tokenize` ile metinler kelimelerine ayrılmıştır.
* İngilizce dilindeki etkisiz kelimeler (`stopwords`) filtrelenmiştir.
* `WordNetLemmatizer` kullanılarak kelimeler kök biçimlerine indirgenmiştir.

### 2. Özellik Çıkarımı (Feature Extraction)
* Temizlenen metin verileri, metindeki kelimelerin önem derecesini ağırlıklandıran **TF-IDF (Term Frequency-Inverse Document Frequency)** yöntemi ile sayısal vektörlere dönüştürülmüştür (`max_features=5000`).

### 3. Model Eğitimi ve Sınıflandırma
* Veri seti **%80 Eğitim** ve **%20 Test** olacak şekilde bölünmüştür.
* Metin sınıflandırma görevlerinde yüksek boyutlu verilerle başarılı çalışan **SVM (Support Vector Classifier)** algoritması, `linear` çekirdek (kernel) parametresi ile eğitilmiştir.
* Model performansı `classification_report` ile (Precision, Recall, F1-Score) analiz edilmiştir.

### 4. İş Kararı ve İçgörü Çıkarımı (Insight Extraction)
* Sistem, 'Negatif' olarak etiketlenen yorumları otomatik olarak filtreler.
* Bu olumsuz yorumlar içinde en sık tekrar eden **ilk 5 anahtar kelime** `Counter` ile tespit edilerek projenin sonunda bir barplot grafiğiyle görselleştirilir. Bu çıktı, tedarik veya operasyon ekiplerine doğrudan hangi konuda aksiyon almaları gerektiğini gösteren bir iş kararı (business decision) desteği sağlar.

## 🚀 Projeyi Yerelde Çalıştırma

1. Bu depoyu klonlayın:
   ```bash
   git clone [https://github.com/kullanici_adi/repo_adi.git](https://github.com/kullanici_adi/repo_adi.git)