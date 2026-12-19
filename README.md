# depthofRAW Camera — açık veri paketi / open data pack

Bu klasör, depthofRAW Camera uygulamasında kullanılan ve **CC BY-SA** lisanslı kaynaklardan türetilmiş verileri içerir. Bu dosyalar **CC BY-SA 4.0 (LUT) ve CC BY-SA 3.0 (lens verisi)** altında paylaşılır: https://creativecommons.org/licenses/by-sa/4.0/ · https://creativecommons.org/licenses/by-sa/3.0/

## Atıf / Attribution
- **Film LUT'ları:** RawTherapee Film Simulation Collection (HaldCLUT) — Pat David, Pavlov Dmitry, Michael Ezra (https://rawpedia.rawtherapee.com/Film_Simulation); spektrafilm — Andrea Volpato (https://github.com/andreavolpato/spektrafilm) M-MODE LUT koleksiyonu (Monoproxy Studio) üzerinden (https://github.com/monoproxy/m-mode-luts).
- **Lens verisi** (`lens_profiles/`): Lensfun kalibrasyon veritabanı (https://lensfun.github.io/) — distorsiyon, yanal renk sapması ve vinyet değerleri.

## Yapılan değişiklikler / Changes
LUT'lar 33×33×33 HaldCLUT PNG olarak küçültüldü (yeniden örneklendi). Lens JSON dosyaları uygulamanın profil biçimine çevrildi ve uygulamaya özgü, gözle ayarlı parametrelerle birleştirildi. Orijinal verilerin yazarları bu değişiklikleri onaylamamıştır.

## Notlar
- spektrafilm LUT'ları ayrıca yazarın şartlarını taşır: ticari kullanım serbest, serbest paylaşım, **yeniden satış yok**.
- Film adları ilgili sahiplerinin markalarıdır; yalnızca hangi filme benzetildiğini belirtir, bağlantı/onay yoktur.

## LUT dosyaları
| Dosya | Film | Kaynak |
|---|---|---|
| `luts/acros100.png` | Fujifilm Acros II 100 | RawTherapee Film Simulation Collection (HaldCLUT), "Fuji Neopan Acros 100" |
| `luts/delta100.png` | Ilford Delta 100 | RawTherapee Film Simulation Collection (HaldCLUT), "Ilford Delta 100" |
| `luts/delta3200.png` | Ilford Delta 3200 | RawTherapee Film Simulation Collection (HaldCLUT), "Ilford Delta 3200 2" |
| `luts/fomapan100.png` | Fomapan 100 | HaldCLUT koleksiyonu: Agfa APX 100 |
| `luts/fp4.png` | Ilford FP4 Plus 125 | RawTherapee Film Simulation Collection (HaldCLUT), "Ilford FP4 Plus 125" |
| `luts/hp5.png` | Ilford HP5 Plus 400 | RawTherapee Film Simulation Collection (HaldCLUT), "Ilford HP5 Plus 400" |
| `luts/panf50.png` | Ilford Pan F Plus 50 | RawTherapee Film Simulation Collection (HaldCLUT), "Ilford Pan F Plus 50" |
| `luts/tmax100.png` | Kodak T-Max 100 | RawTherapee Film Simulation Collection (HaldCLUT), "Kodak T-Max 100" |
| `luts/tmax400.png` | Kodak T-Max 400 | RawTherapee Film Simulation Collection (HaldCLUT), "Kodak T-Max 400" |
| `luts/trix400.png` | Kodak Tri-X 400 | RawTherapee Film Simulation Collection (HaldCLUT), "Kodak TRI-X 400 2" |
| `luts/cs800t.png` | CineStill 800T | M-MODE LUT koleksiyonu, spektrafilm kökenli: Kodak Vision3 500T (spektrafilm) |
| `luts/apx400.png` | AgfaPhoto APX 400 | HaldCLUT koleksiyonu: Agfa APX 100 |
| `luts/c200.png` | Fujifilm Fujicolor C200 | RawTherapee Film Simulation Collection (HaldCLUT), "Fuji Superia 200" |
| `luts/pro400h.png` | Fujifilm Pro 400H | RawTherapee Film Simulation Collection (HaldCLUT), "Fuji 400H 2" |
| `luts/superia400.png` | Fujifilm Superia X-TRA 400 | RawTherapee Film Simulation Collection (HaldCLUT), "Fuji Superia 400 2" |
| `luts/colorplus200.png` | Kodak ColorPlus 200 | M-MODE LUT koleksiyonu, spektrafilm kökenli: Kodak Gold 200 (spektrafilm) |
| `luts/ektar100.png` | Kodak Ektar 100 | RawTherapee Film Simulation Collection (HaldCLUT), "Kodak Ektar 100" |
| `luts/gold200.png` | Kodak Gold 200 | M-MODE LUT koleksiyonu, spektrafilm kökenli: Kodak Gold 200 (spektrafilm, Portra Endura baskı) |
| `luts/portra160.png` | Kodak Portra 160 | RawTherapee Film Simulation Collection (HaldCLUT), "Kodak Portra 160 2" |
| `luts/portra400.png` | Kodak Portra 400 | RawTherapee Film Simulation Collection (HaldCLUT), "Kodak Portra 400 2" |
| `luts/portra800.png` | Kodak Portra 800 | RawTherapee Film Simulation Collection (HaldCLUT), "Kodak Portra 800 2" |
| `luts/ultramax400.png` | Kodak UltraMax 400 | M-MODE LUT koleksiyonu, spektrafilm kökenli: Kodak UltraMax 400 (spektrafilm, Ektacolor Edge baskı) |
| `luts/e100.png` | Kodak Ektachrome E100 | RawTherapee Film Simulation Collection (HaldCLUT), "Kodak E-100 GX Ektachrome 100" |
| `luts/kodachrome64.png` | Kodak Kodachrome 64 | RawTherapee Film Simulation Collection (HaldCLUT), "Kodak Kodachrome 64" |
| `luts/provia100f.png` | Fujifilm Provia 100F | RawTherapee Film Simulation Collection (HaldCLUT), "Fuji Provia 100F" |
| `luts/velvia100.png` | Fujifilm Velvia 100 | RawTherapee Film Simulation Collection (HaldCLUT), "Fuji Velvia 100 Generic" |
| `luts/velvia50.png` | Fujifilm Velvia 50 | RawTherapee Film Simulation Collection (HaldCLUT), "Fuji Velvia 50" |
| `luts/vision250d.png` | Kodak Vision3 250D | M-MODE LUT koleksiyonu, spektrafilm kökenli: Kodak Vision3 250D (spektrafilm, Kodak 2383 baskı) |
| `luts/vision500t.png` | Kodak Vision3 500T | M-MODE LUT koleksiyonu, spektrafilm kökenli: Kodak Vision3 500T (spektrafilm, Kodak 2383 baskı) |
