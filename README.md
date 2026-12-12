# algida-boom

ADB üzerinden bağlı Android cihaza karakter kombinasyonları üreten ve gönderen
konsol aracı. Sabit bir karakter kümesinden sıradaki kombinasyonu üretir,
`adb shell input text` ile o anki odaklı alana yazar ve ekranın önceden belirlenmiş
noktalarına dokunuş/Enter gönderir.

## Gereksinimler

- Windows + Visual Studio (MSVC çözümü: `adb.sln`)
- USB hata ayıklama açık, `adb` PATH üzerinde ve cihaz `adb devices`ta görünür olmalı

## Kullanım

1. Hedef uygulamayı/ekranı telefonda açık konuma getirin.
2. `main()` içindeki `charset`, `minLength`/`maxLength` ve `tap(x, y)` koordinatlarını
   kendi cihazınıza ve ekranınıza göre düzenleyin (koordinatlar cihaza sabit yazılmıştır).
3. Projeyi derleyip çalıştırın; her kombinasyon 1'er saniye aralıklarla cihaza yazılır.

> **Not:** Otomatik giriş yapmak, hedef uygulamanın kullanım koşullarını ihlal
> edebilir; sorumluluk kullanana aittir.
