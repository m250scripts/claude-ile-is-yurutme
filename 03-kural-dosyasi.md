# 03 - Kural dosyası (CLAUDE.md) nasıl yazılır

Kural dosyası, ajanın her oturum başında otomatik okuduğu, projeye özel talimat metnidir. Ajan bir önceki sohbeti
hatırlamaz; hatırladığı tek şey bu dosyadır (ve varsa hafıza dosyaları). Bu yüzden iyi yazılmış bir kural dosyası,
her sohbetin ilk dakikasını kurtarır.

Hazır şablon: [ornek/CLAUDE.md.ornek](../ornek/CLAUDE.md.ornek)

## Altın kurallar

1. **Kısa tut.** Her satır her oturumda okunur ve işlenir. 150-300 satırı geçiyorsa böl ve ayrıntıyı ayrı dosyalara koy,
   kural dosyasından bağla.
2. **Somut yaz.** "Güvenli kod yaz" yerine "Kullanıcıdan gelen sayıyı sunucuda yeniden doğrula" de.
3. **Doğrulanabilir yaz.** "Kaliteli olsun" yerine "bitirmeden önce testi çalıştır ve çıktısını raporla".
4. **Nedenini ekle.** "Kalıcı silme yok, çünkü geri dönüşü yok" gibi tek cümle. Neden bilen ajan, kuralın kapsamını
   doğru genişletir.
5. **Yasakları ayır.** En üstte "kesin yasaklar" bölümü olsun; ihlali ciddi sonuç doğuran kurallar orada.
6. **Güncel tut.** Biten işi, geçersiz kararı sil. Bayat bilgi, eksik bilgiden kötüdür.

## Önerilen bölümler

| Bölüm | İçerik |
|---|---|
| Kiminle çalışıyorsun | Kullanıcının tarzı: teknik mi değil mi, rapor uzunluğu, dil, hitap |
| Kesin yasaklar | Sır, yayın, silme, para, kişisel veri |
| Harita | Önemli klasörler ve araçlar; "neyin nerede olduğu" tablo olarak |
| Çalışma kuralları | Kod kalitesi, test, biçim, commit düzeni |
| Araçlar | Doğrulama komutları (derleme, lint, test) tek satırda |
| Oturum modeli | Hangi iş hangi modele, kim kullanıcıyla konuşur |
| Git | Hangi dosyalar commit'lenir, neler yasak (`git add -A` gibi) |

## Kullanıcı tarzını yaz

Ajan kullanıcıyı tanımaz. Bir kez yaz, hep geçerli olsun:

- "Sesle dikte ediyor; her isteği ayrı madde çıkar, hiçbirini atlama, anlamadığını sor."
- "Raporlar çok kısa; soruları topla, tek seferde sor."
- "Test listesi yazma; kendisi test ediyor."
- "Hep Türkçe yaz."

## Kuralları sıkı ama dar tut

Geniş yasak ("asla komut çalıştırma") ajanı işe yaramaz yapar; dar yasak ("onaysız dış sunucuya veri gönderme")
işe yarar. Yasağın istisnasını ve onay yolunu da yaz: "VDS ayarı değişikliği: önce onay".

## Genel ilkeleri tek yerde topla, proje özelini ayır

- Kullanıcı düzeyinde (tüm projeler): dil, rapor tarzı, güvenlik temelleri.
- Proje düzeyinde: klasör haritası, araç komutları, projeye özel yasaklar.
- Tek seferlik/geçici notlar kural dosyasına girmez; ayrı bir durum dosyasına yazılır.

## Hafıza dosyaları

Kural dosyası "ne yapılır"ı söyler; hafıza dosyaları "neler öğrendik"i tutar. Küçük, konu başına bir dosya:

```
- Başlık satırı: tek cümlelik açıklama
- Ne oldu (tarih ile)
- Neden önemli
- Nasıl uygulanır
```

Bir dizin dosyasında tek satırlık bağlantılarla listele. Bayat kaydı sil.

## Sınama

Yeni bir kural eklediğinde yeni oturumda kasıtlı olarak o kurala aykırı bir iş iste. Ajan reddediyor ya da onay
istiyorsa kural çalışıyor demektir. Reddetmiyorsa kuralı daha somut yaz.
