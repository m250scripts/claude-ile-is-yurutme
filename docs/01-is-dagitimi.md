# 01 - İş dağıtımı

## Temel fikir

Tek bir uzun sohbette hem konuşup hem her işi yapmak iki şeyi bozar: bağlam şişer (model eski ayrıntıyı unutur)
ve kota hızla biter. Çözüm iş bölümü:

- **Ana sohbet** (en güçlü model): seni dinler, belirsizliği sorar, planı yapar, kararı verir, sonucu doğrular.
- **Alt ajanlar** (daha ucuz/hızlı model): dosya okur, kod yazar, araştırma yapar, tarayıcıda gezer, render alır.
  Her biri temiz bir bağlamla başlar ve işi bitirince kısa bir rapor verir.

Ana sohbetin bağlamı temiz kalır; ağır çıktılar (uzun dosyalar, log, tarama sonuçları) alt ajanın bağlamında kalıp
ana sohbete yalnız özet döner.

## Hangi işi kime

| İş türü | Öneri |
|---|---|
| Mekanik: dosya kopyalama, toplu yeniden adlandırma, tablo, düz metin | En küçük/ucuz model |
| Normal kod yazma/düzenleme, araştırma, doğrulama | Orta model |
| Mimari, güvenlik incelemesi, zor tasarım | En güçlü model, kısa tutarak |
| Web gezme + doğrulama | Orta model (en küçük model bu işte sonuçsuz döndü) |

## İyi bir iş tarifi

Alt ajan, senin bağlamını görmez. Tarif kendi başına yeterli olmalı:

1. **Hedef** tek cümle: "X klasöründeki Y'yi yapıp Z'yi doğrula."
2. **Girdiler**: hangi dosya/klasör, hangi kural dosyası okunacak.
3. **Sınırlar**: neye dokunmaz, neyi yayınlamaz, neyi silmez.
4. **Bitiş ölçütü**: "çalıştırdım, çıktı şu" gibi doğrulanabilir.
5. **Rapor biçimi**: tek satır durum ya da en fazla birkaç madde. Uzun rapor ana sohbetin bağlamını yer.

Kötü tarif: "siteyi düzelt". İyi tarif: "`site/` altında ana sayfanın mobil menüsü 400 px altında taşıyor; düzelt,
tarayıcıda 375 px'te ekran görüntüsü alıp bak, değişen dosyaları listele."

## Paralel çalıştırma

- Birbirinden bağımsız işleri aynı anda başlat (üç ayrı repo taraması gibi).
- Aynı dosyaya yazan iki ajanı aynı anda çalıştırma; her ajana ayrı dosya/klasör ver.
- Tarayıcı kullanan ajan sayısını 2-3 ile sınırla; fazlası makineyi ve oturumları karıştırır.
- Ağır işler (render, derleme) için ajana düşük öncelik ve sınırlı çekirdek ver; aynı makinede başka bir hizmet
  çalışıyorsa onu kastırmasın.

## Ana sohbet ne yapmaz

- Büyük dosya okumaz; "şu dosyada şu var mı" sorusunu alt ajana sorar.
- Görsel/çıktı denetimini devretmez ([bkz. 05](05-hatalar-ve-dersler.md), "Bitti demeden bak").
- Para, ad, yayın gibi sahibine ait kararları kendisi vermez.

## Birden çok oturum arası koordinasyon

Birden çok ajan oturumu aynı projede çalışıyorsa:

- Tek bir "muhatap" oturum belirle; kullanıcıyla yalnız o konuşsun. Diğerleri soru sormaz, makul varsayımı seçer,
  kararı bir not dosyasına yazar ve işine devam eder.
- Ortak bir mesaj defteri dosyası tut; her oturum başında oku, bitirince ne yaptığını ve nedenini kısaca yaz.
- Başkasının (insan ya da ajan) yaptığı değişikliği ezme: çalışmaya başlamadan `git status` bak, önce onun
  değişikliğini ayrı bir kayıt olarak kaydet, sonra kendi işine başla.
