# Belediye Teknik Destek Terminali (ESP32-P4-Pico)

Belediye bilgi işlemi için sahada kullanılan bir teşhis ve onarım terminali. Teknisyen Pico'yu
sorunlu PC'ye takar, PC'de önceden kurulu dinleyici bunu görüp bildirim gösterir, teknisyen
Enter'a basınca onarım terminali açılır. İnternet varsa DeepSeek modeli, izin verilen araç
listesinden teşhis araçlarını çağırarak bir onarım önerir; internet yoksa yerel kural tabanlı
teşhis çalışır. Sistemi değiştiren her adım teknisyenin onayını bekler.

## Donanım kısıtı ve mimari

Waveshare ESP32-P4-Pico'daki tek USB-C soketi kart üzerindeki CH343 USB-UART çipine bağlıdır;
bu port yalnızca seri haberleşme taşır (yükleme, seri monitör). ESP32-P4'ün kendi USB OTG
hattı, lehim gerektiren ayrı bir 4 pinlik başlığa çıkar. Bu yüzden:

- Pico lehim yapılmadan USB bellek (MSC) olarak kullanılamıyor.
- Pico'yu HID klavye yapıp komutları kendiliğinden yazdırmak bilerek seçilmedi. Bu, onaysız
  kod çalıştıran BadUSB yönteminin aynısı olurdu.
- Pico, çalışan seri bağlantı üzerinden yalnızca "hazırım" sinyali gönderir. Terminali açan
  ve her onarımı onaylayan teknisyendir.

```
[ESP32-P4-Pico]  --USB-C (seri)-->  [PC: DINLEYICI.exe arka planda calisir]
  her 1 sn "HAZIR"                             │
  sinyali yollar                     Pico'yu gorunce bildirim gosterir
                                                │
                                   teknisyen onaylar (Enter / tik)
                                                ▼
                                      [ONARIM_BASLAT.exe acilir]
                                                │
                           internet var mi? ────┼── evet → DeepSeek API (arac cagirma)
                                                └── hayir → yerel kural
                                                             tabanli teshis
```

## DeepSeek araç çağırma

`pc_terminal.py` içindeki `ARAC_KAYDI` sözlüğü modelin çağırabileceği araçların beyaz
listesidir. Model komut yazıp çalıştıramaz; yalnızca bu listedeki bir aracın adını ister,
aracı program çalıştırır.

- **Salt okunur araçlar** (`disk_durumu`, `event_log_oku`, `servis_durumu`,
  `baslangic_programlari`, `ag_durumu`, `kaynak_kullanimi`) sistemi değiştirmez ve onay
  sormadan çalışır. `kaynak_kullanimi` anlık CPU/RAM kullanımını ve en çok kaynak tüketen
  süreçleri gösterir.
- **Onarım araçları** (`sfc_tarama`, `dism_onarim`, `dns_temizle`, `ip_yenile`,
  `disk_temizligi`, `yazici_kuyrugu_temizle`, `disk_kontrolu`, `windows_update_sifirla`,
  `geri_yukleme_noktasi`, `defender_tarama`) sistemi değiştirir. Model birini çağırmak
  istediğinde ekranda "Çalıştırılsın mı? [E/h]" sorulur; onay yoksa çalışmaz. Sistem talimatı,
  riskli bir onarımdan önce `geri_yukleme_noktasi` çağrılmasını ister.

DeepSeek'e giden her metinden (sorun açıklaması ve araç çıktıları) `gizlilik_filtrele()`
bilgisayar adını, kullanıcı adını, `C:\Users\<ad>\...` yollarını, e-postaya benzeyen
dizgileri, IPv4 ve MAC adreslerini maskeler. Gönderilen sistem özeti işletim sistemi sürümü,
disk doluluğu ve son sistem hatalarıyla sınırlıdır.

## Diğer özellikler

- **Sık sorunlar:** `liste` komutu en yaygın 9 şikâyeti numaralı listeden seçtirir.
- **Demirbaş kaydı:** her oturum sonunda girilen demirbaş/PC adıyla
  `demirbas_kayit_defteri.csv` dosyasına bir satır eklenir.
- **Oturum raporu:** görüşülen sorunlar, verilen cevaplar ve çalışan araçlar
  `raporlar/rapor_*.txt` dosyasına yazılır. Tüm araç çağrıları ve onaylar ayrıca
  `loglar/` altına kaydedilir.

Rapor, kayıt defteri ve loglar `ONARIM_BASLAT.exe`'nin bulunduğu klasöre yazılır (kodda adı
hâlâ `USB_DIZIN`; ilk tasarımda program USB bellekten çalışacaktı). Aşağıdaki kurulumda bu
klasör PC'deki `C:\TeknikDestek\` olur.

## Klasör yapısı

```
firmware/firmware_trigger/  ESP32-P4'e yüklenen firmware: seri porttan "hazırım" sinyali yollar
firmware/firmware_msc/      kullanılmıyor: bu kartta donanım yüzünden çalışmayan MSC denemesi
pc-listener/                PC'ye önceden kurulan dinleyici (DINLEYICI.exe)
pc-terminal/                onarım terminali (ONARIM_BASLAT.exe)
pc-bridge/                  kullanılmıyor: eski seri port köprüsü prototipi
usb-paket/OKU_BENI.txt      teknisyen için kısa kullanım notu
```

## Kurulum

### 1. Tetikleyici firmware'i yükle (bir kez)

1. Arduino IDE'de Kart Yöneticisi'nden `esp32` (Espressif) paketini kur. ESP32-P4 desteği
   için 3.x sürümü gerekir.
2. **Araçlar → Kart:** `ESP32P4 Dev Module`.
3. **Araçlar → Flash Size:** 32MB.
4. `firmware/firmware_trigger/firmware_trigger.ino` dosyasını yükle.
5. Seri monitörde (115200 baud) her saniye `TEKNIKDESTEK_HAZIR` satırı görünmeli.

### 2. Onarım terminalini derle

```powershell
cd pc-terminal
# DEEPSEEK_API_KEY'i pc_terminal.py içine yaz ya da ortam değişkeni olarak ver
powershell -ExecutionPolicy Bypass -File .\derle.ps1
```

Çıktı: `pc-terminal\dist\ONARIM_BASLAT.exe`.

### 3. Dinleyiciyi derle ve PC'lere kur (PC başına bir kez)

```powershell
cd pc-listener
powershell -ExecutionPolicy Bypass -File .\derle.ps1
```

Çıktı: `pc-listener\dist\DINLEYICI.exe`. Her PC'de:

1. `C:\TeknikDestek\` gibi bir klasör aç.
2. `DINLEYICI.exe` ve `ONARIM_BASLAT.exe` dosyalarını oraya kopyala.
3. `DINLEYICI.exe`'nin kısayolunu başlangıç klasörüne koy (`Win+R` → `shell:startup`), böylece
   dinleyici her açılışta arka planda başlar.

Çok sayıda PC için bilgi işlemin kullandığı dağıtım aracı (GPO, SCCM vb.) daha pratik olur.

## Sahada kullanım

1. USB-C kabloyu sorunlu PC'ye tak. Dinleyici 3. adımda kurulmuş olmalı.
2. Birkaç saniye içinde "Teknik Destek Terminali Hazır — e/evet ile onayla" bildirimi çıkar.
3. `e` veya `evet` yazarak onayla. 20 saniye içinde onaylamazsan Pico'yu çıkarıp yeniden tak.
4. `ONARIM_BASLAT.exe` açılır. İstersen demirbaş/PC adını yaz, boş da geçebilirsin.
5. Sorunu kısaca yaz (`bilgisayar cok yavas acilirken takiliyor` gibi) ya da `liste` yazıp
   listeden seç.
6. İnternet varsa modelin çağırdığı teşhis adımlarını ve önerisini, yoksa yerel teşhis
   listesini oku. Sistemi değiştiren her adımda ayrıca onay sorulur.
7. `hizli` ile hazır onarım komutlarından birini seçip onaylayarak doğrudan çalıştırabilirsin.
8. `cikis` ile kapat. Oturum özeti `raporlar/` klasörüne ve kayıt defterine yazılır.

## DeepSeek API anahtarı

`pc-terminal/pc_terminal.py` içinde:

```python
DEEPSEEK_API_KEY = os.environ.get("DEEPSEEK_API_KEY", "BURAYA_DEEPSEEK_API_ANAHTARINI_YAZ")
```

Anahtarı buraya yazabilir ya da derlemeden önce `$env:DEEPSEEK_API_KEY = "sk-..."` ile
verebilirsin. Anahtar exe'nin içine gömülür: genel bir repoya gönderme, exe'nin olduğu bir
makine kaybolursa anahtarı DeepSeek panelinden iptal edip yenisini çıkar.

## Genişletme

- **Yerel teşhis kuralı:** `pc_terminal.py` içindeki `ANAHTAR_KELIME_KURALLARI` listesine bir
  `(anahtar_kelimeler, oneriler)` çifti ekle. İnternet yokken bu kurallar kullanılır.
- **Yeni araç:** `arac_...` adlı bir Python fonksiyonu yaz ve `ARAC_KAYDI`'na `aciklama`,
  `params`, `destructive` ve `fn` alanlarıyla kaydet. Hem model hem `hizli` menüsü bu tek
  kayıttan beslenir. `destructive: True` verilen araç her seferinde onay ister.
