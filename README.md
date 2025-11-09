

#  Multi-Task Transformer ile Endüstriyel İçerik Analizi

Bu proje, T5 Transformer modelini kullanarak bir metinden aynı anda birkaç analiz çıkarmayı amaçlıyor. Yani tek bir model hem metni özetliyor, hem duygusunu buluyor, hem de önemli anahtar kelimeleri çıkarıyor. Bu sayede her iş için ayrı model kurmaya gerek kalmıyor.



##  Amaç

Amacım, uzun ve karmaşık metinlerden hızlıca anlamlı sonuçlar alabilen bir sistem yapmak. Özellikle rapor, haber ya da blog gibi metinleri anında özetleyip içeriğin duygusunu ve öne çıkan kelimelerini göstermek istedim. Böylece analiz süreci çok daha pratik hale geliyor.

---

## ⚙️ Kullandıklarım

Projede T5-base modelini kullandım. Eğitim sırasında `transformers` kütüphanesinden yararlandım.
Veri olarak XSum ve CNN/DailyMail kullandım ama sistem farklı veri setleriyle de çalışabiliyor.
Eğitimden sonra model ve tokenizer ayrı klasörlerde kaydediliyor, böylece sonradan kolayca yeniden yüklenebiliyor.



##  Modelin Mantığı

Modeli eğitirken her görev için özel bir başlık (prefix) ekleniyor.
Bu başlık sayesinde model ne yapacağını anlıyor:
Örneğin “summarize” yazınca özet üretiyor, “classify_sentiment” yazınca duygusunu çıkarıyor.
Bu yöntem sayesinde tek modelle üç işi aynı anda yaptırmak mümkün oluyor.


## 🧹 Veri Hazırlığı

Veri setini yüklerken belleği korumak için satır sayısını sınırladım.
Boş değerlerden hata almamak için gerekli kontrolleri ekledim.
Kayıp hesaplamalarında yanlışlık olmaması için de maskeleme kullandım.
Böylece model eğitimi sırasında hata almadan sorunsuz ilerliyor.



##  Eğitim Süreci

Eğitim süreci boyunca modelin hem öğrenmesi hem de doğrulama sonuçları düzenli olarak takip edildi.
Eğitim bittikten sonra model ve tokenizer dışa aktarılıp saklandı.
Bu aşamadan sonra aynı model başka metinlerde de kullanılabiliyor.

---

##  Test ve Sonuçlar

Modeli test ettiğimde farklı özetleme stratejilerini denedim.
Beam search, length penalty gibi ayarları değiştirerek hangi yöntemin daha iyi sonuç verdiğini inceledim.
Ayrıca farklı görevler için (özet, duygu, anahtar kelime) ayrı ROUGE, accuracy ve precision skorları hesapladım.

---

##  Gözlemler
 Beam search genelde en tutarlı sonuçları verdi.
 Length penalty değeri azaldıkça özetler biraz daha kısa ve net hale geldi.
 Top-p sampling bazen yaratıcı ama tutarsız sonuçlar üretti.
 Prefix’ler arasında “summarize:” en iyi sonucu verdi.

---

##  Öğrendiklerim

Bu proje sayesinde:

 Transformer temelli modellerin nasıl çalıştığını,
 Fine-tuning sürecinde nelere dikkat edilmesi gerektiğini,
 Çok görevli (multi-task) yapının avantajlarını,
 Ve model performansını değerlendirmenin yollarını öğrendim.

---

##  İleride Yapılabilecekler

 Türkçe metinlerle tekrar eğitmek.* Uzun belgeler için LongT5 gibi daha gelişmiş modelleri denemek.
 Basit bir kullanıcı arayüzü eklemek.
 API veya web uygulaması olarak erişilebilir hale getirmek.

---

##  Sonuç

Bu proje, tek bir modelle birden fazla analiz yapılabileceğini gösteren güzel bir örnek oldu.
Hem öğrenme süreci açısından faydalıydı hem de metin analizi konusunda bana epey pratik kazandırdı.
İlerleyen zamanlarda modeli geliştirmeyi ve gerçek uygulamalarda kullanmayı planlıyorum.
