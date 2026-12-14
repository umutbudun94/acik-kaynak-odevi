# Açık Kaynak Katkı Ödevi

### 4 proje · herdr, Zig, pi, Sunshine · 165 yeni otomatik test · tüm değişiklikler CI ile doğrulandı

| | |
|---|---|
| **Hazırlayan** | Umut Büdün — Ankara Üniversitesi, Yapay Zeka ve Veri Mühendisliği |
| **Tarih** | Aralık 2026 |

> Bu depo ödevin **tek giriş noktasıdır**. Her projenin raporu kendi klasöründedir; kod, ilgili projenin fork'unda ya da yama dosyasında durur. Raporlardaki her iddia bir CI çalıştırmasına, commit'e ya da yama dosyasına bağlanmıştır.

## 📁 Klasörler

| Klasör | Proje | Ne yapıldı | Test | Kod |
|---|---|---|---|---|
| [`herdr/`](herdr/README.md) | [herdrdev/herdr](https://github.com/herdrdev/herdr) (Rust) | 38 hata düzeltmesi, 8 yeni özellik | 76 | [fork, `herdr-fixes-v19` dalı](https://github.com/umutbudun94/herdr/tree/herdr-fixes-v19) |
| [`zig-ve-pi/`](zig-ve-pi/README.md) | [Zig](https://codeberg.org/ziglang/zig) ve [pi](https://pi.dev/) | 12 yenilik (Zig 4, pi 8) | 32 | [yama dosyaları](https://github.com/umutbudun94/herdr/releases/tag/diger-projeler-v4) |
| [`sunshine/`](sunshine/README.md) | [SunshineStream/Sunshine](https://github.com/SunshineStream/Sunshine) (C++ / Vue) | Hocanın istediği çözünürlük ve arayüz + 3 ek yenilik | 57 | [fork, `odev-yenilikler-v2` dalı](https://github.com/umutbudun94/Sunshine/tree/odev-yenilikler-v2) |

## ✅ Doğrulama özeti

| Proje | Sonuç | CI çalıştırması |
|---|---|---|
| herdr | Tüm takım: 4.223 test geçti, 17 atlandı | [48296820378](https://github.com/umutbudun94/herdr/actions/runs/48296820378) |
| Zig ve pi | pi `coding-agent` takımı ve Zig std testleri / `zig build` senaryoları geçti | [48298227159](https://github.com/umutbudun94/herdr/actions/runs/48298227159) |
| Sunshine | Web 239/239 · yeni C++ testleri 213/213 · tüm C++ takımı 1222/1228 (0 başarısız, 6 donanım testi atlandı) | [48558881955](https://github.com/umutbudun94/Sunshine/actions/runs/48558881955) |

## 🧭 Nasıl incelenir

1. Önce bu sayfadaki tabloya bakın; her satır bir projedir.
2. Ayrıntı için projenin klasöründeki `README.md` dosyasını açın.
3. Kodu görmek için "Kod" sütunundaki dala ya da yama dosyasına gidin.
4. Sonuçları kontrol etmek için "CI çalıştırması" bağlantısını açın.

## ⚠️ Sınırlar

- Değişiklikler upstream projelere gönderilmedi; fork'larda ve yama dosyalarında duruyor.
- Zig'in davranış kuralları yapay zekâ ile üretilmiş katkıyı yasakladığı için Zig yamaları yalnızca ders çalışmasıdır.
- Sunshine değişiklikleri gerçek bir cihazla canlı yayında denenmedi; ekran değiştirme sahte bir masaüstüyle, gerçek `xrandr` okuması sanal ekranda test edildi. GNOME masaüstü desteklenmiyor.
- Çalışma yapay zekâ desteğiyle yapıldı; raporlarda hangi kısmın nasıl doğrulandığı ayrıca belirtilmiştir.

## 🗂️ Diğer kaynaklar

- herdr düzeltmelerinin Excel tablosu: [`herdr-odev-duzeltmeler.xlsx`](https://github.com/umutbudun94/herdr/blob/master/odev/herdr-odev-duzeltmeler.xlsx)
- herdr testlerinin "düzeltmesiz kırmızı" ham ölçümü: [`failbefore.json`](https://github.com/umutbudun94/herdr/blob/master/odev/kanit/failbefore.json)
- Raporların ilk yayımlandığı yer: [`herdr/odev/`](https://github.com/umutbudun94/herdr/tree/master/odev) (aynı içerik)
