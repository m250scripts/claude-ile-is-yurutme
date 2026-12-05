# 05 - Sık hatalar ve dersler

Her madde gerçek bir olaydan çıktı. Kural dosyana ya da kontrol listene ekle.

## Raporlara güvenip "bitti" demek

Alt ajan "hata 0" dedi; görsele bakınca gövde kaba, dalgalıydı. **Görsel işte (site, video, model) kendin aç, bak.**
Kod işinde: en az bir kez gerçekten çalıştır (sahte veriyle), sözdizimi denetimi yetmez.

## Tanımsız değişken: sözdizimi geçer, çalışma anı çöker

Fonksiyon içinde hiç tanımlanmamış bir değişken, derleme denetiminden geçer ve ilk çağrıda patlar. Yeni ya da değişen
her yolu en az bir kez çalıştır. Tanımı kullanımdan ÖNCE yap (`local`/`const` sırası).

## Hazır "yardımcıyı" yanlış çağırmak

Bazı ortamlar nesne çağrısında ilk argümanı örtük olarak tüketir; çağrı şekli yanlışsa sessizce bozulur. Yeni bir
kütüphaneyi kullanmadan önce çağrı şeklini küçük bir deneyle doğrula.

## Boş dönebilen çağrılar

Önbellekten alınan bir nesne (`cache.get`) boş olabilir. `|| await fetch(...)` ile ikinci deneme yap; hiç
ulaşılamıyorsa kaydı pasife çek, yoksa döngü her dakika aynı kayda takılır.

## Metinden gelen kimlikleri doğrula

Konu satırı, form alanı gibi metinden gelen ID'yi kullanmadan önce biçimini doğrula (ör. 17-20 haneli sayı). Aksi halde
beklenmeyen değer ilerideki çağrıyı bozar.

## Yetki kuralı her yolda aynı olmalı

Komut, buton, seçim menüsü, ret düğmesi: birini kilitleyip diğerini açık bırakırsan yetkisiz biri açık yoldan girer.
Yetki denetimini tek fonksiyona topla ve her yoldan çağır.

## Kilit durumları takılı kalır

"İşleniyor" gibi bir kilit atıp işlem hata verirse, kilit sonsuza dek kalır. İşlemi try/catch'e al; hata olunca durumu
"hata"ya çek.

## İş tekrarında kaynağı iki kez harcama

Yeniden denenen bir işlem (teslimat, kupon, stok kodu) kaynağı ikinci kez tüketmemeli. Kayıt başına tek kullanım,
atomik güncelleme (`UPDATE ... WHERE kullanildi=0`) kullan.

## Web/girdi güvenliği özeti

- Sabit süreli karşılaştırma: iki tarafı önce özetle (hash), sonra `timingSafeEqual`.
- Form gövdesini prototipsiz nesneye oku; `__proto__`, `constructor`, `prototype` anahtarlarını atla.
- Çözülen JSON'un beklenen tipte (nesne, dizi değil) olduğunu doğrula.
- IP sınırında IPv4-mapped IPv6 önekini (`::ffff:`) kaldır.
- Dosya yüklemede: ad temizliği, güvenli karakter, hedef yolun izinli klasörde kaldığını doğrula.

## Savunma sistemi sahte alarm verir

Bir güvenlik botu, ajanın yaptığı normal bir işi saldırı sandı; bot izinleri sıfırlandı ve sahibine "token'ı yenile" alarmı gitti.
Dersler: (1) yeni bir bot mesajına bilinmeyen link koymak sahte alarm çıkarabilir, (2) güvenlik botunun izinli iş listesini
önceden bil, (3) alarm sonrası güvenlik kararını geri almak (yetki iade) insanın işidir.

## Disk dolunca her şey sessiz ölür

Disk %100 olunca süreç yöneticisi çöktü, botlar durdu. Nedenler: büyük arşiv dosyası, git'e yanlışlıkla giren binary
paketler ve bir güncellemenin `.gitignore`'u ezmesi. Dersler: diskte boş yer alarmı kur; büyük binary uzantılarını
`.gitignore`'a koy; yazılım güncellemesi sonrası `.gitignore`'u kontrol et.

## Ağır iş makineyi kastırır

Aynı makinede render ve oyun/hizmet sunucusu çalışıyorsa, render tüm çekirdekleri doldurup sunucuyu dondurabilir.
Ağır işe düşük öncelik ve sınırlı çekirdek ver, kullanıcı aktifken çalıştırma.

## Ajanın "güncel" kabul ettiği iş ezilir

Başka biri (insan ya da başka bir ajan) aynı dosyada çalışıyorsa, onun işini silme/geri alma. Önce durum bak, onun
değişikliğini ayrı bir kayıtla sabitle, sonra çalış. Güvenlik sıkılaştırması bile onun çalışan hâlini bozmamalı.

## Belirsizse sor, ama toplu sor

Eksik kalan noktaları varsayma. Ama her biri için ayrı ayrı rahatsız etme: soruları topla, seçenekli (şu mu bu mu) ve
tek seferde sor. Kullanıcı "sen karar ver" dediyse sormadan ilerle; yine de kalıcı etkisi olan sayılar için onay iste.

## Dikteyle gelen uzun mesajlar

Kullanıcı sesle konuşuyorsa mesajlar uzun ve dağınık olur; bu kasıtlıdır. Her isteği ayrı madde çıkar, hiçbirini atlama,
kararları ve sayıları kullanıcının kendi cümleleriyle kaydet (özet niyeti kaybettirir).

## Aynı işi iki yere yazma

Her mekaniğin tek sahibi olsun. Aynı mantığın iki kopyası zamanla ayrışır ve sessiz hata üretir. Ortak mantığı tek
modüle çıkar.

## Temizlik

Biten işin geçici dosyasını, eski notu, bayat hafıza kaydını sil (geri dönüşüm kutusuna). Az ve doğru bilgi, çok ve karışık
bilgiden iyidir; bayat bir not bir sonraki oturumda yanlış gerçek olarak okunur.
