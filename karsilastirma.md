
# Yapay Zekâ Çıktılarının Karşılaştırılması

## 1. İlk ve iyileştirilmiş prompt karşılaştırması

| Ölçüt | İlk prompt | İyileştirilmiş prompt |
|---|---|---|
| Öğrenci bilgisi | Belirsiz | Dersler, sınav tarihleri ve eksikler belirtilmiş |
| Zaman sınırı | Yok | Günlük 3/4 saat sınırı var |
| Çalışma yöntemi | Belirtilmemiş | 50/10 çalışma-mola düzeni var |
| Çıktı biçimi | Serbest | Günlük tablo isteniyor |
| Kontrol | Yok | Süre, tekrar ve telafi kontrolü isteniyor |

**Değerlendirme:** İyileştirilmiş prompt daha fazla bağlam ve kısıt içerdiği için daha uygulanabilir ve denetlenebilir bir plan üretmeye yönlendirir. Gerçek fark, iki promptun aynı araçta denenmesiyle gözlemlenmelidir.

## 2. ChatGPT ve Google Gemini karşılaştırması

Aynı ortak test promptunu iki araca da aynen gönderin. Sonuçları kendi denemenize göre doldurun.

| Ölçüt | ChatGPT | Google Gemini |
|---|---|---|
| Sınav tarihlerini doğru kullandı mı? | Deney sonrası doldur | Deney sonrası doldur |
| Günlük süre sınırına uydu mu? | Deney sonrası doldur | Deney sonrası doldur |
| Matematik ve programlamaya öncelik verdi mi? | Deney sonrası doldur | Deney sonrası doldur |
| Mola ve tekrar ekledi mi? | Deney sonrası doldur | Deney sonrası doldur |
| Telafi zamanı ayırdı mı? | Deney sonrası doldur | Deney sonrası doldur |
| Plan anlaşılır ve uygulanabilir mi? | Deney sonrası doldur | Deney sonrası doldur |

### ChatGPT gerçek çıktısı
Buraya ChatGPT yanıtından kısa bir alıntı veya kendi özetinizi ekleyin.

### Gemini gerçek çıktısı
Buraya Gemini yanıtından kısa bir alıntı veya kendi özetinizi ekleyin.

### Karşılaştırma sonucu
Hangi aracın zaman sınırlarına daha iyi uyduğunu, hangi aracın daha anlaşılır bir plan sunduğunu ve hangi önerilerin uygulanabilir olduğunu gerçek yanıtları inceleyerek yazın. Sadece yanıtın uzunluğuna göre karar vermeyin.

## 3. Bilgi ve plan doğrulama

1. Her günün toplam çalışma süresini toplayarak günlük sınırın aşılmadığını kontrol edin.
2. Sınav tarihleri ve ders adlarının promptta verilen bilgilerle aynı olduğunu kontrol edin.
3. Çalışma blokları arasında mola olup olmadığını inceleyin.
4. Ders içeriklerinin doğruluğunu ders izlencesi, öğretim elemanı notları veya ders kitabıyla karşılaştırın.
5. Yapay zekânın önerdiği öğrenme yöntemlerini kesin başarı garantisi olarak sunmayın.

**Önemli:** Denemediğiniz bir araca ait sonuç yazmayın. Ekran görüntüsü ve gerçek yanıtla destekleyin.





## Yapay Zekâ Çıktılarının Doğruluk Kontrolü

Gemini tarafından oluşturulan çalışma planı, ikinci bir komutla doğruluk açısından yeniden incelenmiştir.

**Tespit edilen hatalar:**
- İlk varsayımlarda 7 günlük planın tarih aralığı tutarsız verilmiştir.
- Hafta içi ve hafta sonu çalışma ve mola sürelerinin dağılımı daha açık belirtilmeliydi.
- 7 günlük planın matematik sınavıyla aynı güne denk geldiği daha net açıklanmalıydı.
- Gemini, kendi önceki cevabını kontrol ederken 7. günün Çarşamba olduğunu söylemiştir. Ancak ilk oluşturduğu tabloda 7. gün Perşembe olarak belirtilmiştir.

**Doğrulama sonucu:**

Düzeltilmiş tarih aralığı 18–24 Aralık 2026'dır. Hafta içi günlük toplam süre 180 dakika, hafta sonu günlük toplam süre 240 dakikadır.

50 dakika çalışma ve 10 dakika mola düzenine göre hafta içi 150 dakika çalışma ve 30 dakika mola; hafta sonu 200 dakika çalışma ve 40 dakika mola bulunmalıdır.

Bu deney, yapay zekâ tarafından oluşturulan içeriklerin kullanılmadan önce kontrol edilmesi gerektiğini göstermiştir.