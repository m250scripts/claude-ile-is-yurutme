# Claude ile İş Yürütme

Yapay zeka ajanlarıyla (Claude Code ve benzerleri) aylardır gerçek iş yürütürken öğrendiklerimizin derlemesi.
Teori değil, yaşanmış hatalardan çıkan pratik kurallar.

> English version: [README.en.md](README.en.md)

## İçindekiler

| Bölüm | Konu |
|---|---|
| [01 - İş dağıtımı](docs/01-is-dagitimi.md) | Ana sohbet düşünür, alt ajanlar yapar |
| [02 - Limit tasarrufu](docs/02-limit-tasarrufu.md) | Aynı işi daha az kotayla yapmak |
| [03 - Kural dosyası (CLAUDE.md)](docs/03-kural-dosyasi.md) | Nasıl yazılır, neler girer, neler girmez |
| [04 - Güvenlik kuralları](docs/04-guvenlik.md) | Sır, yayın, silme, onay |
| [05 - Sık hatalar ve dersler](docs/05-hatalar-ve-dersler.md) | Tekrar tekrar düştüğümüz tuzaklar |
| [Örnek kural dosyası](ornek/CLAUDE.md.ornek) | Kopyalayıp kendine göre uyarla |

## Beş cümlede özet

1. Ana sohbeti konuşmak ve karar vermek için ayır; dosya okuma, kod, araştırma gibi ağır işi alt ajanlara ver.
2. Kural dosyası kısa, somut ve doğrulanabilir olsun; her kuralın yanında nedeni yazsın.
3. Sır, yayın ve kalıcı silme kural dosyasında "asla" sınıfındadır; ajanın bunları kendi başına yapmasına izin verme.
4. "Bitti" demek için ajanın raporuna değil çıktıya bak: çalıştır, aç, görüntüle.
5. Ajan hata yaptığında yalnız düzeltme; dersi de kural dosyasına yaz.

## Kimin için

Yazılımcı olmayan ama ajanlarla iş yürüten kişiler (tasarımcı, girişimci, içerik üreticisi) ve küçük ekipler.
Belirli bir ürüne bağlı değildir; ilkeler farklı ajan araçlarında da geçerlidir.

## Katkı

Düzeltme ve ekleme önerileri açık. Kişisel veri, sır ya da özel proje bilgisi içeren örnek göndermeyin.

## Lisans

MIT, telif M250 Development. Bkz. [LICENSE](LICENSE).
