# O25 – Senaryo Planı ve OPNET Kurulum Adımları

**Proje:** O25 – WiMAX ağında uplink ve downlink trafik dağılımı
**Öğrenci:** Semanur Tezcan – 2211502051
**Ortam:** OPNET 14.0 Educational, yalnızca Project Editor

## 1. Araştırma sorusu
Aynı toplam sunulan yükün uplink ve downlink yönleri arasındaki dağılımı (%25, %50, %75 uplink) değiştiğinde WiMAX ağındaki throughput, gecikme ve düşürülen veri nasıl değişir?

## 2. Topoloji
| Rol | Model | Adet | Not |
|---|---|---|---|
| Baz istasyonu (BS) | wimax_bs_router (Object Palette'te WiMAX altındaki BS router modeli) | 1 | Hücre merkezinde, sabit |
| Abone istasyonları (SS) | wimax_ss_wkstn | 5 | BS etrafında eşit uzaklıkta (yaklaşık 1 km), sabit |
| Uygulama sunucusu | ethernet_server | 1 | BS'ye kablolu (100BaseT) bağlı |
| WiMAX yapılandırma | WiMAX_Config | 1 | PHY profili ve servis sınıfları |
| Uygulama tanımı | Application Config | 1 | FTP_Upload, FTP_Download |
| Profil tanımı | Profile Config | 1 | O25_Profile |

**Sunucunun kablolu bağlanma gerekçesi:** Sunucu da bir kablosuz SS olsaydı (wimax_ss_server), her paket önce uplink'te sonra downlink'te taşınırdı. Bu durumda trafik yönü dağılımı ölçülemezdi. Kablosuz erişim, SS ↔ BS bağlantısında kalır.
> Hocaya teyit ettirilecek: Konu listesinde `wimax_ss_server` modeli de anılıyor.

**Akış yönleri:**
- **Uplink (UL):** SS → BS → sunucu. Bu yön FTP Put (yükleme) trafiğiyle üretilir.
- **Downlink (DL):** sunucu → BS → SS. Bu yön FTP Get (indirme) trafiğiyle üretilir.

## 3. Trafik tasarımı (toplam yük sabit)
Her SS'de iki ayrı FTP uygulaması aynı anda çalışır:
- `FTP_Upload` → Command Mix (Get/Total) = 0 (yalnızca Put, yani uplink)
- `FTP_Download` → Command Mix (Get/Total) = 1 (yalnızca Get, yani downlink)

Her iki uygulamada **Inter-Request Time = constant(10) s**. Yön payı yalnızca **File Size** ile ayarlanır. Böylece SS başına sunulan toplam yük her koşulda 50 000 byte / 10 s = **40 kbit/s** olur. 5 SS için toplam **200 kbit/s** eder.

| Koşul | Uplink payı | FTP_Upload File Size | FTP_Download File Size | SS başına UL | SS başına DL | Toplam (5 SS) |
|---|---|---|---|---|---|---|
| S1_UL25 | %25 | constant(12500) byte | constant(37500) byte | 10 kbit/s | 30 kbit/s | 200 kbit/s |
| S2_UL50 | %50 | constant(25000) byte | constant(25000) byte | 20 kbit/s | 20 kbit/s | 200 kbit/s |
| S3_UL75 | %75 | constant(37500) byte | constant(12500) byte | 30 kbit/s | 10 kbit/s | 200 kbit/s |

Bu deney çerçevedeki DL/UL kaynak oranını değil, yalnızca trafik yönü dağılımını değiştirir. WiMAX_Config'teki çerçeve ayarlarına dokunulmaz.

## 4. Sabit tutulan ayarlar
| Ayar | Değer |
|---|---|
| PHY profili / frekans | WiMAX_Config varsayılan OFDMA profili, tüm düğümlerde aynı |
| Servis sınıfı | Tek sınıf (ör. Silver, Best Effort); UL ve DL sınıflandırıcıları her SS'de aynı |
| SS konumları, gönderim gücü | Tüm senaryolarda aynı (senaryolar Duplicate ile kopyalanır) |
| SS sayısı | 5 |
| Uygulama başlangıcı | Profile: Start Time constant(100) s, sona kadar sürer |
| Simülasyon süresi | 600 s; ölçüm aralığı 100–600 s |
| Seed | Aynı (varsayılan 128) |

## 5. Toplanacak istatistikler
**Ortak ölçütler (konu listesi):** WiMAX → Throughput (bits/sec), Delay (sec), Data Dropped (bits/sec). BS ve SS ayrı gösterilir.

| İstatistik | Nereden | Ne gösterir |
|---|---|---|
| WiMAX → Throughput (BS) | Node stat, BS | BS'nin aldığı veri (uplink teslimi) |
| WiMAX → Throughput (SS) | Node stat, her SS | SS'nin aldığı veri (downlink teslimi) |
| WiMAX → Load (BS / SS) | Node stat | Gönderilen yük; alınan trafik gönderilenle birlikte yorumlanır |
| WiMAX → Delay (BS / SS) | Node stat | MAC katmanı gecikmesi (ulaşan paketlere ait) |
| WiMAX → Data Dropped (BS / SS) | Node stat | Düşürülen veri |
| Global WiMAX Throughput / Delay / Data Dropped | Global stat | Ağ geneli karşılaştırma |
| FTP → Traffic Sent / Received (bytes/sec) | Global / node | Uygulama goodput'u (MAC throughput'tan ayrı) |
| FTP → Download / Upload Response Time (sec) | Global | Uygulama uçtan uca süresi (MAC gecikmesinden ayrı) |

Karşılaştırma grafikleri: Results → Compare Results ile üç senaryo aynı grafikte gösterilir (average / time_average). Grafiklerin ekran görüntüleri OPNET'ten alınır. Ham veri "Export Graph Data to Spreadsheet" ile `olcum_dosyalari/` klasörüne kaydedilir.

## 6. OPNET'te kurulum adımları (Project Editor)
1. File → New → Project: proje adı `O25_2211502051`, senaryo adı `S1_UL25`.
2. Startup Wizard: Create Empty Scenario → Campus, 10 km × 10 km → Model Family: wimax (ve utilities).
3. Object Palette'ten şunları yerleştir: WiMAX_Config, Application Config, Profile Config, 1 BS, 5 × wimax_ss_wkstn, ethernet_server. Sunucuyu BS'ye 100BaseT ile bağla.
4. **WiMAX_Config:** Service Class Definitions altında tek sınıf tanımla. Maximum Sustained Traffic Rate değeri yükün üstünde olsun (ör. 1 Mbps). PHY profilini olduğu gibi bırak.
5. **BS ve her SS:** WiMAX Parameters → Classifier Definitions'ta UL ve DL için aynı servis sınıfını seç. Tüm SS'ler aynı BS'ye bağlanır.
6. **Application Config:** `FTP_Upload` (Command Mix 0, Inter-Request constant(10), File Size S1 değeri) ve `FTP_Download` (Command Mix 1, aynı aralık, File Size S1 değeri) tanımla.
7. **Profile Config:** `O25_Profile` profiline her iki uygulamayı ekle (Simultaneous). Start Time constant(100), Duration End of Simulation.
8. **SS'ler:** Application: Supported Profiles = O25_Profile; Application: Destination Preferences = sunucu. **Sunucu:** Application: Supported Services = FTP.
9. Choose Individual Statistics: 5. bölümdeki istatistikleri seç.
10. Bağlantıyı doğrula: kısa bir deneme koşusu yap (ör. 200 s). FTP trafiğinin gidip geldiğini, BS ve SS throughput değerlerinin sıfırdan farklı olduğunu kontrol et.
11. Scenarios → Duplicate Scenario ile `S2_UL50` ve `S3_UL75` senaryolarını oluştur. Yalnızca iki File Size değerini değiştir.
12. Scenarios → Manage Scenarios: üç senaryoyu 600 s ile çalıştır.
13. Results → Compare Results ile grafikleri al, ekran görüntülerini kaydet, verileri dışa aktar.

## 7. Raporda belirtilecek sınırlılıklar
- TCP onay (ACK) paketleri ters yönde küçük bir ek trafik oluşturur. Bu yüzden "saf" uplink/downlink oranı nominal değerden biraz sapar.
- WiMAX Delay MAC katmanı gecikmesidir; FTP yanıt süresi uygulama düzeyidir. İkisi aynı kabul edilmez.
- Veri ulaşmayan bir koşul olursa gecikme sıfır yazılmaz, "veri ulaşmadı" olarak belirtilir.
- Hazır modeller ve değiştirilen öznitelikler rapordaki tabloda listelenir.
