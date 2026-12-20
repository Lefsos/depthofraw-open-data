# depthofRAW Camera — açık veri paketi / open data pack

Bu depo, depthofRAW Camera uygulamasının **Lensfun** kalibrasyon veritabanından türettiği lens düzeltme değerlerini içerir.

## Dosyalar
- `lensfun_derived_lens_values.json` — 19 lens için distorsiyon, yanal renk sapması ve vinyet değerleri (güncel dosya).
- `lens_profiles/` — uygulamanın eski sürümlerinden kalan lens profil dosyaları (aynı kaynaktan türetilmiştir; güncel olan yukarıdaki dosyadır).

## Lisans / License
**CC BY-SA 3.0** — https://creativecommons.org/licenses/by-sa/3.0/ (Lensfun verisiyle aynı lisans). Ticari kullanım dahil kullanabilir, değiştirebilir ve paylaşabilirsiniz; atıf yapmanız ve değişikliklerinizi aynı lisansla paylaşmanız gerekir.

## Atıf / Attribution
Lensfun projesi ve katkıcıları — https://lensfun.github.io/

## Yapılan değişiklikler / Changes
Seçilen kayıtlar uygulamanın kullandığı biçime çevrildi (tek değerli / polinom form, uygulamada belirtilen normalizasyon). Değerler dışında Lensfun ölçümleridir. Lens JSON dosyaları ayrıca uygulamaya özgü, gözle ayarlı parametrelerle birleştirilmişti. Lensfun yazarları bu değişiklikleri onaylamamıştır.

## Not
Dosyalardaki lens adları yalnızca hangi Lensfun kaydının kullanıldığını belirtir; ilgili sahiplerinin markalarıdır, bağlantı veya onay yoktur. Uygulamanın film görünümleri bu depodaki veriden bağımsız, kendi ürettiğimiz verilerdir.
