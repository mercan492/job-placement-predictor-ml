# job-placement-predictor-ml
An HR analytics project that predicts candidate job placement success using Random Forest Classifier with 95% accuracy.
# Job Placement Predictor with ML

Bu proje, iş başvurusu yapan adayların akademik geçmişleri, genel yetenek seviyeleri ve mülakat performanslarına bakarak işe alım (yerleşme) başarılarını tahmin eden uçtan uca bir **İK Analitiği (HR Analytics)** çalışmasıdır.

## 🎯 Projenin Amacı
Şirketlerin İnsan Kaynakları departmanlarında ilk eleme ve değerlendirme süreçlerini otomatize edebilecek, objektif kriterlere dayalı bir makine öğrenmesi prototipi kurgulamak.

## 📊 Kullanılan Değişkenler (Özellikler)
- **Universite_Ortalamasi:** Adayın 10 üzerinden mezuniyet not ortalaması (CGPA).
- **Genel_Yetenek_Skoru:** 100 üzerinden bilişsel yetenek/mantık testi sonucu.
- **Mulakat_Notu:** 100 üzerinden İK mülakat puanı.
- **Ise_Alindi_Mi (Hedef Sınıf / Target):** Adayın işe kabul durumunu gösteren ikili (binary) değişken (0: Elendi, 1: İşe Alındı).

## 🛠️ Kullanılan Teknolojiler
- **Programlama Dili:** Python
- **Veri Manipülasyonu ve Analiz:** Pandas, NumPy
- **Veri Görselleştirme:** Matplotlib, Seaborn
- **Makine Öğrenmesi:** Scikit-Learn

## 🧠 Model ve Mimari Tercihler
Model olarak sınıflandırma problemlerinde oldukça güçlü, ağaç tabanlı bir algoritma olan **Random Forest Classifier** tercih edilmiştir. 
- **Ezberlemeyi (Overfitting) Önleme:** Modelin eğitim verilerini ezberlemesini engellemek ve gerçek hayattaki yeni verilere genellenebilmesini (generalization) sağlamak amacıyla maksimum ağaç derinliği `max_depth=4` olarak sınırlandırılmıştır.
- **Veri Bölme:** Veri seti %80 Eğitim (Train) ve %20 Test (Test) olarak ikiye izole edilmiştir.

## 🚀 Model Performansı
Geliştirilen model, daha önce hiç görmediği %20'lik test verisi üzerinde **%95.0 Doğruluk (Accuracy)** oranına ulaşmıştır. 

## 🛡️ Mühendislik Notu: Data Leakage (Veri Sızıntısı) Önlemi
Adayların işe alınıp alınmayacağını belirleyen mantıksal kural, ham değişkenlerin ağırlıklı toplam puanına dayanmaktadır. Modeli eğitirken bu `Toplam Puan` sütunu girdilerin (X) arasından bilerek silinmiştir. Eğer bu sütun içeride bırakılsaydı, model hedefi doğrudan kopyalayacak ve gerçek hayatta çalışmayacaktı. Bu kritik hamleyle veri biliminde sıkça yapılan **Data Leakage** hatasının önüne geçilmiştir.

## 💻 Nasıl Çalıştırılır?

Bu projeyi yerel bilgisayarınızda çalıştırmak için şu adımları takip edebilirsiniz:

1. Bu depoyu bilgisayarınıza indirin (Clone veya ZIP olarak).
2. Terminal veya komut satırını açarak proje klasörüne gidin.
3. Jupyter Notebook uygulamasını başlatın: `jupyter notebook`
4. Kod hücrelerini sırayla çalıştırın.

## ✉️ İletişim

Proje hakkında sorularınız veya iş birliği önerileriniz için benimle iletişime geçebilirsiniz:

- **LinkedIn:** [www.linkedin.com/in/mercan-köseoğlu-45b93a374]
- **E-posta:** [mercankoseoglu.tech@gmail.com]
<img width="956" height="697" alt="# job-placement-predictor-ml 1" src="https://github.com/user-attachments/assets/dd12f266-df43-46f5-8c25-00aafc155f65" />



