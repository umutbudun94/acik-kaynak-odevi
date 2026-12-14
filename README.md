# Açık Kaynak Katkı Ödevi

### 4 proje · herdr, Zig, pi, Sunshine · 175 yeni otomatik test · her proje kendi test takımıyla CI'da doğrulandı

| | |
|---|---|
| **Hazırlayan** | Umut Büdün — Ankara Üniversitesi, Yapay Zeka ve Veri Mühendisliği |
| **Tarih** | Aralık 2026 |

> Bu depo ödevin **tek giriş noktasıdır**. Her projenin raporu kendi klasöründedir; kod, ilgili projenin fork'unda ya da yama dosyasında durur. Raporlardaki sonuç iddiaları bir CI çalıştırmasına, commit'e ya da yama dosyasına bağlanmıştır; yerel ölçümler (ör. kapsam oranı) ayrıca belirtilmiştir.

## 📁 Klasörler

| Klasör | Proje | Ne yapıldı | Yeni test | Kod |
|---|---|---|---|---|
| [`herdr/`](herdr/README.md) | [herdrdev/herdr](https://github.com/herdrdev/herdr) (Rust) | 38 hata düzeltmesi, 8 yeni özellik | 76 | [fork, `herdr-fixes-v19` dalı](https://github.com/umutbudun94/herdr/tree/herdr-fixes-v19) |
| [`zig-ve-pi/`](zig-ve-pi/README.md) | [Zig](https://codeberg.org/ziglang/zig) ve [pi](https://pi.dev/) | 12 yenilik (Zig 4, pi 8) | 32 | [yama dosyaları](https://github.com/umutbudun94/herdr/tree/master/odev/yenilikler) |
| [`sunshine/`](sunshine/README.md) | [SunshineStream/Sunshine](https://github.com/SunshineStream/Sunshine) (C++ / Vue) | Hocanın istediği Linux çözünürlük eşleştirme ve arayüz + 3 ek yenilik | 67 | [fork, `odev-yenilikler-v3` dalı](https://github.com/umutbudun94/Sunshine/tree/odev-yenilikler-v3) |

## 🎯 Hocanın Sunshine istekleri nerede?

| İstek | Karşılığı | Nasıl doğrulanır |
|---|---|---|
| Ayrı bir fork | [umutbudun94/Sunshine](https://github.com/umutbudun94/Sunshine) | Dal `odev-yenilikler-v3`, upstream'in üstüne 4 commit |
| Çözünürlük problemi | S1: Linux'ta ekran, istemcinin çözünürlüğüne geçer ve yayından sonra (çökme sonrası da) eski hâline döner | CI'da gerçek bir X sunucusunun modu `xrandr` ile değiştirilip geri alınır |
| GUI yok | S2: ekran ayarları paneli Linux'ta web arayüzünde görünür ve kullanılabilir | Web arayüzü testleri |
| En az 3 ek yenilik | S3 en yakın mod seçimi, S4 hazırlık komutu önizlemesi, S5 ayar yedeği | Her birinin kendi testleri |

## ✅ Doğrulama özeti

| Proje | Sonuç | CI çalıştırması |
|---|---|---|
| herdr | Tüm takım: 4.223 test geçti, 17 atlandı. Bu çalışmadan sonra eklenen, yalnızca bir test dosyasını değiştiren son commit tüm takımla henüz çalıştırılmadı ([ayrıntı](herdr/README.md#bolum-1)) | [48296820378](https://github.com/umutbudun94/herdr/actions/runs/48296820378) |
| Zig ve pi | pi `coding-agent` takımı ve Zig std testleri / `zig build` senaryoları geçti | [48298227159](https://github.com/umutbudun94/herdr/actions/runs/48298227159) |
| Sunshine | Web arayüzü 243/243 · yeni ve etkilenen C++ testleri 218/219 · gerçek X sunucusunda mod değiştirme ✅ · tüm C++ takımı 1234 testin 1227'si geçti, 0 başarısız (7 test bu makinede çalışamadığı için atlandı) | [49258335846](https://github.com/umutbudun94/Sunshine/actions/runs/49258335846) |

## 🧭 Nasıl incelenir

1. Önce bu sayfadaki tablolara bakın; her satır bir projedir.
2. Ayrıntı için projenin klasöründeki `README.md` dosyasını açın.
3. Kodu görmek için "Kod" sütunundaki dala ya da yama dosyasına gidin.
4. Sonuçları kontrol etmek için "CI çalıştırması" bağlantısını açın.

## ⚠️ Sınırlar

- Değişiklikler upstream projelere gönderilmedi; fork'larda ve yama dosyalarında duruyor.
- Zig'in davranış kuralları yapay zekâ ile üretilmiş katkıyı yasakladığı için Zig yamaları yalnızca ders çalışmasıdır.
- Sunshine, gerçek bir bilgisayarda Moonlight ile canlı yayında denenmedi. Mod değiştirme CI'daki gerçek bir X sunucusunda (Xvfb) test edildi. GNOME'un Wayland oturumu desteklenmiyor; GNOME'un X11 oturumu `xrandr` ile çalışır.
- Arayüz değişiklikleri için ekran görüntüsü eklenmedi; davranışları web arayüzü testleriyle doğrulandı.
- Çalışma yapay zekâ desteğiyle (Claude) yapıldı. Bu, her commit'te `Co-Authored-By` satırıyla ve raporlarda belirtilmiştir. İlk sürümler bağımsız yapay zekâ incelemelerinden geçirildi ve bulunan hatalar düzeltildi.

## 📜 Lisans

Fork'lar ve yamalar, değiştirilen projelerin lisanslarına tabidir (Sunshine GPL-3.0, herdr Apache-2.0, Zig MIT, pi kendi deposundaki lisans). Bu depodaki raporlar öğrencinin kendi ders çalışmasıdır.

## 🗂️ Diğer kaynaklar

- herdr düzeltmelerinin Excel tablosu: [`herdr-odev-duzeltmeler.xlsx`](https://github.com/umutbudun94/herdr/blob/master/odev/herdr-odev-duzeltmeler.xlsx)
- herdr testlerinin "düzeltmesiz kırmızı" ham ölçümü: [`failbefore.json`](https://github.com/umutbudun94/herdr/blob/master/odev/kanit/failbefore.json)
- Zig ve pi yama dosyaları: [`zig-yenilikler.patch`](https://github.com/umutbudun94/herdr/blob/master/odev/yenilikler/zig-yenilikler.patch), [`pi-yenilikler.patch`](https://github.com/umutbudun94/herdr/blob/master/odev/yenilikler/pi-yenilikler.patch)
