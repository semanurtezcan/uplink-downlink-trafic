O25 - WiMAX Aginda Uplink ve Downlink Trafik Dagilimi
Kablosuz Aglar Dersi 2026-2027
Semanur Tezcan - 2211502051

KULLANILAN YAZILIM
- OPNET 14.0 Educational (yalnizca Project Editor kullanildi)
- Isletim sistemi: Windows XP (sanal makine)

KLASORLER
- opnet_proje/        OPNET proje (.prj) ve senaryo (.seq) dosyalari
- olcum_dosyalari/    OPNET'ten disa aktarilan ham istatistikler
- sunum/              Rapor (PPT)

PROJEYI ACMA
1. opnet_proje klasorunu OPNET model dizinine kopyalayin
   (ornek: C:\Documents and Settings\<kullanici>\op_models\O25_2211502051).
2. OPNET'i acin: File > Open > Project > O25_2211502051.
3. Senaryolar: S1_UL25, S2_UL50, S3_UL75 (Scenarios > Switch To Scenario).

SIMULASYONU CALISTIRMA
1. Scenarios > Manage Scenarios.
2. Uc senaryonun Results sutununu "<collect>" veya "<recollect>" yapin.
3. Sure: 600 s (Duration), seed: 128. OK ile calistirin.
4. Sonuclar: Results > Compare Results.

SENARYOLAR
- Toplam sunulan yuk her senaryoda ayni: 5 SS x 40 kbit/s = 200 kbit/s.
- S1_UL25: yukun %25'i uplink, %75'i downlink
- S2_UL50: %50 uplink, %50 downlink
- S3_UL75: %75 uplink, %25 downlink
- Degisen tek ayar: FTP_Upload ve FTP_Download uygulamalarinin File Size degerleri.

OLCUTLER
- WiMAX Throughput (bits/sec), WiMAX Delay (sec), WiMAX Data Dropped (bits/sec)
- BS ve SS sonuclari ayri gosterilmistir.
