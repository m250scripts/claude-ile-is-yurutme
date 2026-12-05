# 02 - Limit tasarrufu

Abonelik kotası genelde ilk beklediğinden hızlı biter. Aşağıdakiler en çok fark yaratanlar.

## 1. Model seçimi

Varsayılan orta modeldir. En güçlü model yalnız gerçekten gereken yerde (güvenlik, mimari) ve kısa süreli. Mekanik işte
en küçük model yeterli. Modeli sonradan değiştirmek ilk turu kurtarmaz: iş ilk turda yapılır, o yüzden doğru modelle başlat.

## 2. Bağlamı küçük tut

- Her mesajda bağlamın tamamı yeniden işlenir; uzun sohbet = pahalı sohbet.
- Büyük dosyayı sohbete okutma; ilgili aralığı ya da arama sonucunu iste.
- İş bitince oturumu kapat/arşivle, yeni iş için yeni oturum aç.
- Aynı kural dosyasını yinelenen biçimde şişirme; bayat notları sil.

## 3. Raporlar kısa olsun

Alt ajandan "tek satır durum" iste: `bitti · commit abc123 · doğrulanamayan: X`. Her rapor ana sohbette bağlam yer;
50 satırlık rapor 50 kez yeniden işlenir.

## 4. Önce dar, sonra geniş

- Önce tek dosyada dene, sonra tüm projede çalıştır.
- Araç/script yazdırıyorsan önce örnek veriyle çalıştır; tüm veriye sonra geç.
- Taramalarda "aday" bul, adayları doğrula; her dosyayı uzun uzun okutma.

## 5. Tekrarlayan işi araca çevir

Aynı işi üç kez ajanla yaptırdıysan bir betiğe dönüştür. Betik kota harcamaz, aynı sonucu verir. Ajan betiği yazar,
sonra yalnızca çalıştırır.

## 6. Bekleme ve yoklama

- Uzun bir komutu arka planda başlat, bitince haber gelsin; döngüyle her saniye durumu sorma.
- Kısa aralıklı otomatik yoklamalar (her dakika "bitti mi") sessizce kota yer.

## 7. Zamanlama

Kota pencereli ise (ör. saatlik/haftalık), ağır işleri pencere sıfırlanmadan hemen önceye ya da sonraya planla.
Pencere dolmaya yakınken yalnız kritik işi yap.

## 8. Ölçüm

Haftada bir "kota nereye gitti" bak: hangi oturum, hangi iş? Genelde birkaç uzun sohbet toplamın çoğunu yer.
Onları bölmek en büyük kazanç.
