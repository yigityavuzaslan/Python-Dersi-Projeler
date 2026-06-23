# 📊 Öğrenci Başarısını Tahmin Etme (Student Success Prediction)

## 📝 Proje Hakkında
Bu proje, bir lisedeki 120 öğrenciye ait çeşitli alışkanlık ve davranış verilerini kullanarak **final sınav puanlarını tahmin etmeyi** amaçlayan 
bir makine öğrenmesi ve veri analizi çalışmasıdır. Veri bilimi adımlarını (veri temizleme, keşfedici ver

## 🗂️ Veri Seti
Projede `ogrenci_basari_verisi.csv` veri seti kullanılmıştır. Veri seti 120 satır ve 21 sütundan oluşmaktadır. Öne çıkan bazı değişkenler şunlardır:
* `haftalik_calisma_saati`: Haftalık ders çalışma süresi
* `gunluk_uyku_saati`: Günlük uyku süresi
* `deneme_sayisi`: Çözülen deneme sınavı sayısı
* `gunluk_ekran_suresi`: Ekrana bakarak geçirilen süre
* `derse_katilim_yuzde`: Derslere katılım oranı
* `final_puani`: Hedef değişkenimiz (Tahmin edilmek istenen final sınavı notu)

## 🛠️ Uygulanan Adımlar
1. **Keşfedici Veri Analizi (EDA):** Veri setinin genel yapısı, eksik veriler ve istatistiksel dağılımlar incelendi.
2. **Veri Temizleme ve Aykırı Değer (Outlier) Yönetimi:**
   * İmkansız/absürt veriler (örneğin günde 24 saatten fazla uyku, %100'den fazla derse katılım, 80 saatten fazla haftalık çalışma) tespit edildi.
   * Veri kaybını önlemek (120 kişiden 21'ini kaybetmemek) adına bu hatalı veriler tamamen silinmek yerine `NaN` yapılıp,
   * ardından sütunların **medyan (ortanca)** değerleri ile dolduruldu.
3. **Korelasyon Analizi:** Final puanını etkileyen faktörler incelendi. 
   * *Pozitif Etki:* Haftalık çalışma saati (%61.4) ve deneme sayısı (%37.9) arttıkça başarının arttığı gözlemlendi.
   * *Negatif Etki:* Günlük ekran süresinin (-%13.4) puanı düşürdüğü belirlendi.
4. **Veri Görselleştirme:** Değişkenlerin final puanı ile olan ilişkileri (Scatter Plot vb.) grafiklerle somutlaştırıldı.
5. **Makine Öğrenmesi Modeli:** `scikit-learn` kullanılarak **Doğrusal Regresyon (Linear Regression)** modeli kuruldu ve eğitildi.

## 🚀 Kullanılan Teknolojiler
* **Python** (Veri işleme ve modelleme)
* **Pandas & NumPy** (Veri analizi ve manipülasyonu)
* **Matplotlib & Seaborn** (Veri görselleştirme)
* **Scikit-Learn** (Makine öğrenmesi)

## 💡 Sonuçlar ve Çıkarımlar
* **Temiz Verinin Önemi:** Veri temizliği, projenin en temel adımıdır. Eksik veya absürt verileri medyan ile doldurmak,
* büyük bir veri kaybının önüne geçmemizi sağlamıştır.

* **Çoklu Değişken Etkisi:** Öğrenci başarısının tek bir değişkene bağlı olmadığı,
* pozitif (çalışma saati vb.) ve negatif (ekran süresi vb.) faktörlerin harmanlanmasıyla oluştuğu saptanmıştır.

* **Gerçek Hayat Modelleri:** Kurulan modelin **R² skoru (%50.5)** ilk bakışta "düşük" gibi algılanabilir.
* Ancak insan davranışlarını hedefleyen gerçek hayat verilerinde başarı sadece ölçülebilen metriklerle değil;
* stres, motivasyon, şans ve IQ gibi ölçülemeyen diğer değişkenlerle de ilişkilidir.
* Bu durum, modelin başarısız olmadığını, aksine **gerçek hayatla son derece uyumlu ve gerçekçi** olduğunu göstermektedir.
