O25 - WiMAX Aginda Uplink ve Downlink Trafik Dagilimi
Kablosuz Aglar Dersi 2026-2027
Semanur Tezcan - 2211502051

ARASTIRMA SORUSU
Ayni toplam sunulan yukun %25, %50 ve %75'i uplink yonunde uretildiginde,
WiMAX aginda BS ve SS dugumlerindeki throughput, gecikme ve dusurulen veri
nasil degisir?

KULLANILAN YAZILIM
- OPNET Modeler 14.0 Educational (yalnizca Project Editor kullanildi;
  Node Editor, Process Editor ve ozel kod kullanilmadi)
- Isletim sistemi: Windows XP (VMware sanal makinesi)
- Hazir modeller: wimax_bs_router, wimax_ss_wkstn, wimax_ss_server,
  WiMAX_Config, Application Config, Profile Config
- Hazir bir ornek proje kullanilmadi; proje bos bir Campus senaryosundan
  kuruldu, modeller Object Palette'ten yerlestirilip Edit Attributes ile
  ayarlandi.

KLASORLER
- opnet_proje/O25_2211502051.project/   CALISAN PROJE
    O25_2211502051.prj            proje dosyasi
    *-S1_UL25.*, *-S2_UL50.*, *-S3_UL75.*
                                  senaryo dosyalari (.seq, .nt.m, .pb.m, .cml)
    *-DES-1.ov / .ot / .ef        simulasyon sonuc ve ayar dosyalari
- rapor/O25_2211502051_rapor.pptx  kisa rapor (PPT): amac, topoloji, parametre
                                  tablosu, sonuc grafikleri, yorumlar, kaynaklar
- sunum/O25_2211502051_sunum.pptx  sunum dosyasi (konusmaci notlari ile)
- olcum_dosyalari/                grafiklerin dayandigi veriler (CSV)
    ham_opnet_export/             OPNET'in "Export Graph Data to Spreadsheet"
                                  ile yazdigi ham dosyalar (sekme ayrilmis)
- ekran_goruntuleri/              OPNET'ten alinan ekran goruntuleri
- docs/senaryo_plani.md           senaryo plani, parametre tablosu, sonuc ozeti

PROJEYI ACMA
1. opnet_proje icindeki "O25_2211502051.project" klasorunu OPNET model
   dizinine kopyalayin. Ornek:
   C:\Documents and Settings\<kullanici>\op_models\O25_2211502051.project
   (Bu dizin Edit > Preferences > mod_dirs listesinde olmalidir.)
2. OPNET Modeler 14.0'i acin: File > Open > Project > O25_2211502051.
3. Senaryolar: S1_UL25, S2_UL50, S3_UL75
   (Scenarios > Switch To Scenario).

SIMULASYONU CALISTIRMA
1. Scenarios > Manage Scenarios.
2. Uc senaryonun "Results" sutununu <collect> (veya <recollect>) yapin, OK.
   Sure 600 s, seed 128 (senaryolara kayitlidir). Ilk calistirmada OPNET
   process modellerini derler; bu birkac dakika surer.
3. Sonuclar: DES > Results > View Results. Uc senaryoyu secin, istatistigi
   isaretleyin, Presentation: Overlaid Statistics + time_average, Show.
4. Ham veri: grafik paneline sag tik > Export Graph Data to Spreadsheet.

SENARYOLAR (degisen tek ayar: FTP uygulamalarinin File Size degeri)
- Toplam sunulan yuk her senaryoda ayni: 5 SS x 40 kbit/s = 200 kbit/s
  (Inter-Request Time constant(10) s).
- S1_UL25: FTP_Upload 12500 byte, FTP_Download 37500 byte (%25 uplink)
- S2_UL50: FTP_Upload 25000 byte, FTP_Download 25000 byte (%50 uplink)
- S3_UL75: FTP_Upload 37500 byte, FTP_Download 12500 byte (%75 uplink)
- Uplink akisi: SS_i -> BS -> FTP_Server; downlink akisi: FTP_Server -> BS -> SS_i
- Cerceve DL/UL kaynak orani degistirilmedi.

OLCUTLER
- WiMAX Throughput (bits/sec), WiMAX Delay (sec), WiMAX Data Dropped (bits/sec)
- BS, sunucu (FTP_Server) ve istemci SS (SS_1) sonuclari ayri gosterilmistir.
- Uygulama duzeyi: Ftp Traffic Received (goodput), Upload/Download Response
  Time. Bunlar MAC duzeyi degerlerden (WiMAX Throughput/Delay) ayridir.

OLCUM DOSYALARI HAKKINDA
- Degerler OPNET'in time_average gosterimidir (6 s aralikli), t=0'dan
  baslayan birikimli ortalamadir.
- Uygulama trafigi 100. saniyede baslar. Throughput degerlerinin trafik
  donemi (100-594 s) ortalamasi = time_average x 594 / 494 (raporda "*").
- "#N/A": o anda veri ulasmadi. Bu degerler sifir gecikme olarak
  yorumlanmamalidir.
