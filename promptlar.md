# Prompt Hazırlama ve İyileştirme

Bu çalışmada kişiselleştirilmiş ders çalışma planı oluşturmak için beş farklı görev ele alınmıştır. Her görevde ilk prompt ve geliştirilmiş prompt karşılaştırılmıştır.

## 1. Haftalık plan oluşturma

**İlk prompt:**
> Bana bir haftalık ders çalışma programı hazırla.

**İyileştirilmiş prompt:**
> Sen deneyimli bir akademik çalışma planlayıcısısın. Üniversite öğrencisi için 7 günlük uygulanabilir bir çalışma programı hazırla. Öğrencinin sınavları Matematik (7 gün sonra), Programlama (9 gün sonra) ve İngilizce (12 gün sonra). Hafta içi günde 3 saat, hafta sonu günde 4 saat çalışabilir. Matematikte fonksiyonlar ve türev; programlamada döngüler ve diziler konusunda eksikleri var. İngilizcede kelime ve okuma-anlama çalışmak istiyor. Matematik ve programlamaya daha fazla ağırlık ver. 50 dakika çalışma ve 10 dakika mola düzeni kullan. Her gün kısa tekrar, haftada bir telafi bloğu ekle. Planı gün, saat, ders, konu ve çalışma yöntemi sütunlarıyla tablo olarak ver. Belirtilmeyen saatleri varsayım olarak açıkla.

**İyileştirme gerekçesi:** Dersler, sınav tarihleri, süre ve eksikler belirtilerek planın kişiye uyarlanması sağlanır.

## 2. Öncelik belirleme

**İlk prompt:**
> Hangi derse önce çalışmalıyım?

**İyileştirilmiş prompt:**
> Aşağıdaki sınavları önceliklendir: Matematik 7 gün sonra, Programlama 9 gün sonra, İngilizce 12 gün sonra. Öğrencinin Matematik ve Programlama derslerinde konu eksikleri daha fazla. Öncelik sırasını belirlerken sınava kalan süreyi ve eksik düzeyini birlikte değerlendir. Kullandığın mantığı açıkla; her ders için önerilen haftalık çalışma payını yüzde olarak ver. Bu yüzdelerin kesin bilimsel ölçüm değil, planlama önerisi olduğunu belirt.

**İyileştirme gerekçesi:** Yapay zekâdan yalnızca seçim değil, gerekçeli ve şeffaf önceliklendirme istenir.

## 3. Zor konuyu parçalara ayırma

**İlk prompt:**
> Türev konusunu çalışmama yardım et.

**İyileştirilmiş prompt:**
> Üniversite düzeyinde türev konusunu temel bilgisi eksik bir öğrenciye öğretmek için 3 aşamalı mini çalışma planı hazırla. Aşamalar: ön koşul bilgileri, temel türev kuralları, örnek soru ve bağımsız alıştırma. Her aşama için tahmini süre, öğrenme hedefi ve öğrencinin kendini kontrol edebileceği iki soru türü belirt. Konuyu gereksiz karmaşıklaştırma. Öğrencinin seviyesini bilmediğin noktaları varsayım olarak açıkla.

**İyileştirme gerekçesi:** Büyük bir konu küçük, takip edilebilir öğrenme adımlarına ayrılır.

## 4. Tekrar ve kalıcılık

**İlk prompt:**
> Nasıl tekrar yapmalıyım?

**İyileştirilmiş prompt:**
> Matematik, Programlama ve İngilizce dersleri için bir haftalık tekrar düzeni öner. Yeni öğrenilen konuların kısa aralıklarla yeniden gözden geçirilmesini, aktif hatırlama ve soru çözümünü kullan. Her tekrar oturumunun süresini ve nasıl yapılacağını yaz. Öğrencinin günde en fazla 3 saat (hafta sonu 4 saat) çalışabileceği sınırını aşma. Biriken konular için telafi zamanı bırak.

**İyileştirme gerekçesi:** Genel tavsiye yerine zaman sınırına uyan, uygulanabilir tekrar adımları istenir.

## 5. Planı değerlendirme ve güncelleme

**İlk prompt:**
> Bu program iyi mi?

**İyileştirilmiş prompt:**
> Aşağıdaki ders çalışma planını uygulanabilirlik açısından değerlendir. Şu ölçütleri kullan: günlük toplam süre, dersler arası denge, sınav tarihine göre öncelik, mola ve tekrar bulunması, telafi zamanı ve gerçekçi iş yükü. Eksik gördüğün noktaları gerekçeleriyle belirt. Ardından planı bozmadan en fazla üç iyileştirme öner. Öğrencinin günlük süre sınırını aşma ve emin olmadığın bilgileri varsayım olarak işaretle.

**İyileştirme gerekçesi:** Yapay zekânın kendi çıktısını belirli ölçütlerle eleştirmesi sağlanır.

## ChatGPT ve Gemini için ortak test promptu

> Üniversite öğrencisi için 7 günlük kişiselleştirilmiş çalışma planı oluştur. Sınavlar: Matematik 7 gün sonra, Programlama 9 gün sonra, İngilizce 12 gün sonra. Hafta içi günde 3 saat, hafta sonu günde 4 saat çalışabilir. Matematikte fonksiyonlar ve türev; programlamada döngüler ve diziler eksik. İngilizcede kelime ve okuma-anlama çalışmak istiyor. Matematik ve programlamaya daha çok zaman ayır. 50 dakika çalışma + 10 dakika mola düzenini uygula. Her güne kısa tekrar ve haftaya bir telafi bloğu ekle. Çıktıyı gün, süre, ders, konu ve yöntem sütunlarıyla tablo halinde sun. Toplam günlük çalışma süresini kontrol et, verilen sınırları aşma. Varsayımlarını açıkça belirt ve öğrenciyi aşırı yoğun bir programa zorlama.

**Deney:** Bu promptu değiştirmeden ChatGPT ve Google Gemini'ye ayrı ayrı gönderin. Yanıtları `karsilastirma.md` dosyasına kaydedin.
