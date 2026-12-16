# O25 – Senaryo Planı, OPNET Kurulumu ve Sonuç Özeti

**Proje:** O25 – WiMAX ağında uplink ve downlink trafik dağılımı
**Öğrenci:** Semanur Tezcan – 2211502051
**Ortam:** OPNET 14.0 Educational, yalnızca Project Editor (Node/Process Editor ve özel kod kullanılmadı)

## 1. Araştırma sorusu
Aynı toplam sunulan yükün %25, %50 ve %75'i uplink yönünde üretildiğinde, WiMAX ağında BS ve SS düğümlerindeki throughput, gecikme ve düşürülen veri nasıl değişir?

## 2. Topoloji (hazır modeller)
| Rol | Hazır model | Adet | Konum / not |
|---|---|---|---|
| Baz istasyonu (BS) | wimax_bs_router | 1 | (5.03, 5.05) km, sabit |
| FTP sunucusu (kablosuz SS) | wimax_ss_server (Fixed) | 1 | (7.03, 5.05) km, BS'ye yaklaşık 2 km; kablolu bağlantı yok |
| İstemci abone istasyonları | wimax_ss_wkstn | 5 | SS_1…SS_5, BS çevresinde yaklaşık 2 km |
| WiMAX yapılandırması | WiMAX_Config | 1 | PHY: WirelessOFDMA 20 MHz, tüm düğümlerde aynı |
| Uygulama tanımı | Application Config | 1 | FTP_Upload, FTP_Download |
| Profil tanımı | Profile Config | 1 | O25_Profile |

Konu listesindeki hazır modellerin tamamı kullanıldı: wimax_bs_router, wimax_ss_wkstn, wimax_ss_server ve WiMAX_Config. Ağ tek bir sabit BS ve kablosuz SS düğümlerinden oluşur.

**Akış yönleri (kaynak → hedef):**
- **Uplink (UL) akışı:** istemci SS_i → BS → FTP_Server. Bu yön FTP Put (yükleme) trafiğiyle üretilir.
- **Downlink (DL) akışı:** FTP_Server → BS → istemci SS_i. Bu yön FTP Get (indirme) trafiğiyle üretilir.

Sunucu da bir SS olduğu için her akış hava arayüzünü iki kez geçer: bir kez uplink'te SS→BS, bir kez downlink'te BS→SS. Bu, raporda bir sınırlılık olarak yorumlanmıştır (bkz. bölüm 8).

## 3. Trafik tasarımı (toplam yük sabit)
Her istemci SS'de iki FTP uygulaması aynı anda çalışır:
- `FTP_Upload`: Command Mix (Get/Total) = %0, yani yalnızca Put (uplink).
- `FTP_Download`: Command Mix (Get/Total) = %100, yani yalnızca Get (downlink).

Her iki uygulamada **Inter-Request Time = constant(10) s** ayarlıdır. Yön payı yalnızca **File Size (byte)** ile değiştirilir. SS başına toplam yük 50 000 byte / 10 s = **40 kbit/s**, 5 SS için **200 kbit/s** olur.

| Koşul | Uplink payı | FTP_Upload File Size | FTP_Download File Size | SS başına UL | SS başına DL | Toplam (5 SS) |
|---|---|---|---|---|---|---|
| S1_UL25 | %25 | constant(12500) | constant(37500) | 10 kbit/s | 30 kbit/s | 200 kbit/s |
| S2_UL50 | %50 | constant(25000) | constant(25000) | 20 kbit/s | 20 kbit/s | 200 kbit/s |
| S3_UL75 | %75 | constant(37500) | constant(12500) | 30 kbit/s | 10 kbit/s | 200 kbit/s |

Deney yalnızca trafik yönü dağılımını değiştirir. WiMAX_Config'teki çerçeve (DL/UL kaynak oranı) ayarlarına dokunulmamıştır.

## 4. Sabit tutulan ayarlar
| Ayar | Değer |
|---|---|
| PHY profili / frekans | WiMAX_Config: WirelessOFDMA 20 MHz; tüm düğümlerde aynı |
| Servis sınıfı | Bronze = Best Effort, Maximum Sustained Traffic Rate 384 kbps |
| Classifier Definitions | BS, sunucu ve 5 SS'de 1 satır: IP → Bronze |
| SS Service Flows (UL / DL) | Her SS'de ve sunucuda 1 satır Bronze (UL 16-QAM 3/4, DL 64-QAM 3/4) |
| Kanal | Multipath: ITU Pedestrian A; Pathloss: Free Space (varsayılan) |
| SS sayısı ve konumları | 5 istemci SS + 1 sunucu SS; senaryolar Duplicate ile kopyalandı |
| Profil | O25_Profile, Simultaneous; Start Time constant(100) s; End of Simulation |
| Sunucu | Supported Services = All |
| SS hedefi | Destination Preferences: "FTP Server" → Campus Network.FTP_Server |
| Simülasyon | 600 s, seed 128 (her üç senaryoda aynı ölçüm süresi) |

## 5. Toplanan istatistikler
| İstatistik | Düzey | Ne gösterir |
|---|---|---|
| WiMAX Throughput / Delay / Load | Global | Ağ geneli MAC katmanı karşılaştırması |
| WiMAX Throughput / Delay / Data Dropped | BS | BS'nin aldığı veri (uplink'te alınan) ve gecikme |
| WiMAX Throughput / Delay / Data Dropped | FTP_Server (SS) | Sunucuya ulaşan UL akışları |
| WiMAX Throughput / Delay / Data Dropped / Traffic Sent | SS_1 (istemci) | İstemciye ulaşan DL akışları; gönderilen trafik |
| Ftp Traffic Received (bytes/sec) | Global | Uygulama goodput'u (MAC throughput'tan ayrı) |
| Ftp Upload / Download Response Time (sec) | Global | Uygulama düzeyi yanıt süresi (MAC gecikmesinden ayrı) |

Grafikler Results Browser'da üç senaryo üst üste (Overlaid Statistics, time_average) gösterilip ekran görüntüsü olarak alındı. Ham veri her grafik için "Export Graph Data to Spreadsheet" ile dışa aktarıldı (`olcum_dosyalari/`).

## 6. Sonuçlar (time_average, t ≈ 594 s)
| Ölçüt | S1_UL25 | S2_UL50 | S3_UL75 |
|---|---|---|---|
| Global WiMAX Throughput (bits/sec) | 358 400 | 359 100 | 358 800 |
| Global WiMAX Delay (sec) | 0.166 | 0.132 | 0.099 |
| BS WiMAX Throughput (bits/sec) | 179 200 | 179 600 | 179 400 |
| BS WiMAX Delay (sec) | 0.166 | 0.132 | 0.099 |
| BS WiMAX Data Dropped (bits/sec) | 1.39 | 1.39 | 1.39 |
| Sunucu WiMAX Throughput (bits/sec) | 47 740 | 89 990 | 132 000 |
| Sunucu WiMAX Delay (sec) | 0.042 | 0.051 | 0.066 |
| Sunucu WiMAX Data Dropped (bits/sec) | 0 | 0 | 0 |
| SS_1 WiMAX Throughput (bits/sec) | 26 400 | 18 000 | 9 525 |
| SS_1 WiMAX Delay (sec) | 0.224 | 0.191 | 0.107 |
| SS_1 WiMAX Data Dropped (bits/sec) | 0 | 0 | 0 |
| SS_1 WiMAX Traffic Sent (bits/sec) | 9 690 | 18 170 | 26 590 |
| Ftp Traffic Received (bytes/sec) | 21 170 | 21 170 | 21 170 |
| Ftp Upload Response Time (sec) | 1.68 | 1.73 | 1.53 |
| Ftp Download Response Time (sec) | 2.17 | 1.62 | 1.03 |

**Trafik dönemi ortalaması:** time_average, t = 0'dan başlayan birikimli ortalamadır; trafik ise 100. saniyede başlar. Throughput değerlerinin 100–594 s ortalaması = time_average × 594/494:
- BS: 215.5k / 215.9k / 215.7k bits/sec
- Sunucu: 57.4k / 108.2k / 158.7k bits/sec
- SS_1: 31.7k / 21.6k / 11.5k bits/sec
- SS_1 Traffic Sent: 11.7k / 21.8k / 32.0k bits/sec
- FTP goodput: 25 460 bytes/sec

Bunlar tasarlanan 50/100/150 ve 30/20/10 kbit/s değerlerine protokol başlıkları eklenmiş hâlidir. Gecikme ve yanıt süresi düzeltilmez, çünkü yalnızca ulaşan paketlerin ortalamasıdır.

BS Data Dropped yalnızca başlangıçta görülen küçük bir değerdir (en çok yaklaşık 35 bits/sec) ve üç senaryoda aynıdır. Zamanla azalır. Uygulama trafiği başlamadan (t < 100 s) gecikme grafiklerinde değer yoktur. Ham dosyalarda bu bölüm `#N/A` olarak görünür ve "veri ulaşmadı" anlamına gelir; sıfır gecikme olarak yorumlanmaz.

## 7. Yorum
- Toplam sunulan yük sabit olduğu için global ve BS throughput üç senaryoda neredeyse aynıdır. Global değerin yaklaşık 2 × 180 kbit/s olmasının nedeni, her akışın hava arayüzünü iki kez geçmesidir.
- **SS_1 Traffic Sent** değerleri 9.7 / 18.2 / 26.6 kbit/s'dir. Bunlar tasarlanan 10 / 20 / 30 kbit/s UL payını doğrular.
- **Uplink payı arttıkça:**
  - Sunucunun aldığı UL akışları artar (48 → 90 → 132 kbit/s).
  - İstemcinin aldığı DL akışları azalır (26 → 18 → 9.5 kbit/s).
- **Gecikme:**
  - Ağ geneli gecikme en düşük S3_UL75'tedir (99 ms), en yüksek S1_UL25'tedir (166 ms).
  - Nedeni şudur: DL ağırlıklı koşulda indirilen verinin tamamı tek sunucu SS'nin uplink'inden geçmek zorundadır. Bu tek uplink darboğaz olur ve SS_1'e ulaşan DL paketlerinin gecikmesini artırır (224 ms).
  - UL ağırlıklı koşulda yük 5 istemci SS'nin uplink'lerine dağılır.
- Sunucuya ulaşan UL paketlerinin gecikmesi, UL payı arttıkça biraz yükselir (42 → 66 ms).
- **Download yanıt süresi** 2.17 s'den 1.03 s'ye iner; daha küçük dosya ve daha az kuyruk bunun nedenidir.
- **Uygulama goodput'u** (Ftp Traffic Received) üç koşulda aynıdır: time_average 21.2 kB/s. Bu değer trafiğin olmadığı ilk 100 s'yi de içerir; trafik döneminde (100–594 s) 21.2 × 594/494 ≈ 25.5 kB/s ≈ 204 kbit/s'dir. Yani sunulan 200 kbit/s yükün tamamı teslim edilmiştir; Data Dropped SS'lerde ve sunucuda 0'dır.
- **Daha iyi koşul:** Gecikme ve yanıt süresi açısından S3_UL75 en iyisidir. Throughput ve kayıp açısından üç koşul eşittir.

## 8. Sınırlılıklar
- **Sunucu hava arayüzü:** Sunucu konu listesindeki wimax_ss_server modeliyle kablosuz bir SS olarak kurulmuştur. Bu nedenle her senaryoda havadaki toplam UL ve toplam DL miktarı birbirine eşittir; yön dağılımı, trafiğin hangi SS'lerin uplink'inde toplandığını değiştirir.
- **TCP ACK:** TCP onay paketleri ters yönde küçük bir ek trafik oluşturur.
- **Gecikme ve throughput türleri:**
  - WiMAX Delay MAC katmanı gecikmesidir; FTP Response Time uygulama düzeyidir.
  - WiMAX Throughput MAC katmanı değeridir; Ftp Traffic Received ise uygulama goodput'udur.
- **Tek tohum:** Her koşul tek seed (128) ile ve 600 s çalıştırıldı; güven aralığı hesaplanmadı.
- **Başlangıç etkisi:** time_average grafikleri trafik başlangıcının (100 s) geçiş etkisini içerir. Tablodaki değerler simülasyon sonundaki birikimli ortalamalardır.

## 9. OPNET'te yapılan adımlar (Project Editor)
1. File → New → Project `O25_2211502051`, senaryo `S1_UL25`; Campus 10 km × 10 km; model aileleri: wimax, applications, ethernet, utilities.
2. Object Palette'ten Application Config, Profile Config, WiMAX_Config, wimax_bs_router, 5 × wimax_ss_wkstn ve wimax_ss_server yerleştirildi; düğümler yeniden adlandırıldı.
3. WiMAX_Config: Bronze servis sınıfı (Best Effort, 384 kbps), PHY profili varsayılan bırakıldı.
4. BS, sunucu ve SS'ler:
   - WiMAX Parameters → Classifier Definitions: 1 satır, Bronze.
   - SS'lerde ve sunucuda SS Parameters → Uplink/Downlink Service Flows: 1'er satır, Bronze.
5. Application Config: FTP_Upload ve FTP_Download tanımlandı. Profile Config: O25_Profile.
6. SS'ler: Supported Profiles = O25_Profile, Destination Preferences = FTP_Server. Sunucu: Supported Services = All.
7. Choose Individual DES Statistics: Global Ftp ve WiMAX; düğüm düzeyinde Client Ftp, Server Ftp, WiMAX, WiMAX Connection.
8. Kısa deneme koşusu yapıldı; FTP trafiğinin iki yönde aktığı doğrulandı.
9. Scenarios → Duplicate Scenario ile S2_UL50 ve S3_UL75 oluşturuldu. Yalnızca iki File Size değeri değiştirildi.
10. Scenarios → Manage Scenarios: üç senaryo 600 s, seed 128 ile çalıştırıldı.
11. DES → Results → View Results:
    - Üç senaryo üst üste gösterildi ve ekran görüntüleri alındı.
    - Her grafik için "Export Graph Data to Spreadsheet" ile ham veri kaydedildi.
