# Değişiklik günlüğü — S-IT-3Kopier

S-IT-3Kopier'deki tüm önemli değişiklikler, en yeniden eskiye.

## v3.5.1 — Aralık 2026 · Güvenli taşıma

“Taşı” işlevini kullanan herkese önerilen güncelleme.

- **Düzeltildi:** Taşırken kaynak dosya artık yalnızca hedefte eksiksiz olarak bulunduğunda silinir. Hedefte aynı ada sahip, içeriği farklı ve üzerine yazılmayan bir dosya varsa kaynak dosya korunur ve günlük nedenini belirtir.
- **Düzeltildi:** Bir çalışma, örneğin hedefte yeterli alan olmadığı için yarıda kesilirse hedefte eksik bir dosya kalmaz. Hedefteki mevcut dosya değişmeden kalır.
- **Düzeltildi:** Kaynak ve hedefin aynı klasör olduğu veya hedefin kaynağın içinde bulunduğu işler yürütülmez ve hata olarak bildirilir.
- **Düzeltildi:** Kısaltılmış uzun dosya adları artık benzersizdir. Önceki bir sürümle kısaltılmış dosyalar bir kez yeni adla kaydedilir.
- **Düzeltildi:** Yeni bir günlük veya haftalık zamanlama, ayarlanan saat bugün geçmişse artık hemen başlamaz; gösterilen bir sonraki zamanda başlar.
- Mevcut profiller, süzgeçler ve ayarlar değişmeden kalır.

## v3.5 — Aralık 2026 · Koyu görünüm ve daha hızlı NAS çalışmaları

- **Yeni:** Koyu görünüm – ⚙ altındaki bir onay kutusu, zamanlayıcı dahil tüm pencereleri koyu arka plan ve açık renkli yazıya geçirir. Uzun ekran çalışmasında gözleri daha az yorar; düzen ve düğmeler aynı kalır.
- **İyileştirildi:** Dosyaların çoğu zaten hedefteyken NAS ve ağ sürücülerine yapılan çalışmalar belirgin şekilde daha hızlıdır – değişmemiş dosyalar artık çok daha hızlı tanınır. Kopyalamanın kendisi değişmedi.
- **Düzeltildi:** Bir profil silinemiyordu ve zaten kullanılan bir adla „Yeni“ mevcut profilin üzerine yazıyordu. Silme artık çalışıyor, kullanılan bir ad için bir uyarı görünür.
- **Düzeltildi:** Birçok dilde metin düzeltmeleri.
- Mevcut profiller, süzgeçler ve ayarlar değişmeden kalır.

## v3.3.2.15 — Eylül 2026 · On sekiz dil ve düzenlenmiş program dizini

- **Yeni:** On iki ek dil – **Hırvatça, Slovence, Sırpça, Boşnakça, Karadağca, Bulgarca, Makedonca, Arnavutça, Romence, Türkçe, Lehçe ve Danca**. Program artık on sekiz dil konuşuyor. Programın adı da dile göre değişiyor: 3Kopiraj, 3Copiază, 3Kopyala, 3Kopiuj.
- Her zamanki gibi arayüz, iletişim kutuları, mesajlar, zamanlama ve günlükler çevrildi; her dilin kendine ait bir yardım sayfası bulunuyor.
- **Yeni:** Program dizini artık düzenli. Dil dosyaları, yardım sayfaları, ayarlar ve profiller artık kendi klasörlerinde (`Lang`, `Help`, `Config`, `Profile`); ana dizinde yalnızca program ve `_internal` kalıyor. Mevcut kurulumlar ilk çalıştırmada kendilerini otomatik olarak düzenliyor; profiller, zamanlamalar ve ayarlar korunuyor ve değiştirilmeleri gerekmiyor.
- **Yeni:** Kurulum programı da on sekiz dil konuşuyor. Dil dosyaları artık kurulum dosyasının içinde değil, yanında bulunuyor; böylece yeni diller yeni bir program derlemesine gerek kalmadan eklenebiliyor.
- **İyileştirildi:** ⚙ altındaki dil seçimi bulunan dil sayısına göre iki, üç veya dört sütuna uyarlanıyor. Bayraklar sola hizalanıyor; bu sayede on sekiz girişte bile düzenli bir görünüm sağlanıyor.
- **İyileştirildi:** Yardım sayfaları artık birbirlerine bağlantı vermiyor. Bunun yerine yardım, ⚙ altında seçilen dili takip ediyor; böylece bir paket tüm dilleri içermiyorsa hiçbir bağlantı artık boş bir sayfaya yönlenmiyor.
- İşlev kapsamı değişmedi – mevcut profiller, filtreler ve ayarlar aynen korunuyor.

## v3.3.2.10 — Eylül 2026 · Felemenkçe ve İtalyanca

- **Yeni:** İki ek dil – **Felemenkçe** ve **İtalyanca**. Program artık altı dil konuşuyor. Programın adı da dile göre değişiyor: 3Kopieer ve 3Copia.
- Her zamanki gibi arayüz, iletişim kutuları, mesajlar, zamanlama ve günlükler çevrildi; her iki dilin de kendine ait yardım sayfası bulunuyor.
- Tüm yardım sayfalarındaki dil çubuğu artık altı dili gösteriyor.
- Programın kendisi değişmedi – mevcut profiller, filtreler ve ayarlar aynen korunuyor.

## v3.3.2.9 — Ağustos 2026 · Uluslararası sürüm

- **Yeni:** Program dört dil konuşuyor – Almanca, İngilizce, Fransızca ve İspanyolca. Dil kurulum sırasında seçiliyor ve istenildiği zaman ⚙ altında değiştirilebiliyor; seçimde her dilin ilgili bayrağı gösteriliyor. Programın adı da dile göre değişiyor: 3Kopier, 3Copy, 3Copier, 3Copiar.
- Arayüz, tüm iletişim kutuları, kopyalama sırasındaki mesajlar, zamanlama ve günlükler çevrildi. Her dilin kendine ait yardım sayfası var; sayfalar birbirine bağlı.
- Dosya adları ve ayarlar tüm dillerde aynı kalıyor (`3Kopier.ini`, `.3ko` profilleri, `Logs` klasörü); dil değiştirmek mevcut profilleri, filtreleri ve ayarları etkilemiyor.
- **İyileştirildi:** Ayarlar (⚙) artık iki sütun halinde gösteriliyor – solda dil ve ölçeklendirme, sağda günlüklerin saklama süresi ve ayrıntı düzeyi. Pencere böylece çok daha alçak oluyor ve yüksek ölçeklendirmede bile ekrana tamamen sığıyor.
- **İyileştirildi:** Profil çubuğundaki düğmeler etiketlerinin uzunluğuna uyum sağlıyor; böylece her dilde metin için yeterli kenar boşluğu bulunuyor.

## v3.3.2.8 — Ağustos 2026

- **Yeni:** NAS ve ağ sürücülerindeki zaman damgası farklılıklarına karşı tolerans – „yalnızca daha yeniyse” modunda, zaman damgalarındaki bir saniyelik farklar nedeniyle değişmemiş dosyalar artık yanlışlıkla daha yeni kabul edilmiyor ve her çalıştırmada yeniden kopyalanmıyor (Robocopy /FFT'deki gibi 2 saniye tolerans).
- **Yeni:** Her profil için 🛡 simgesi (🚫 yanında) – bu toleransı ayarlar (Otomatik / Her Zaman / Kapalı); „Otomatik” yalnızca `\` ağ yollarında etkilidir ve varsayılan ayardır, „Her Zaman” sürücü harfiyle bağlanmış ağ sürücülerinde (`X:`, `Y:` …) yardımcı olur.
- **İyileştirildi:** İş genel görünümündeki yollar artık kenardan kesilmiyor, düzenli biçimde kısaltılıyor (başlangıç…son); tam yol araç ipucunda gösteriliyor.
- **Düzeltildi:** Açık zamanlama penceresinden başlatıldığında işlem penceresi simge durumuna küçültülemiyordu; kapatma (X) düğmesi artık ⏹ Stop gibi davranıyor ve yalnızca ilgili çalıştırmayı düzgün biçimde iptal ediyor.

## v3.3.2 — Temmuz 2026

- **Yeni:** Hız göstergesi – kopyalama sırasında durum çubuğu güncel aktarım hızını gösteriyor (ör. `157.4 MB/s`); zamanlama ilerleme penceresinde de gösteriliyor.
- **Yeni:** İş başına iş filtreleri (🔰) – yalnızca ilgili iş için ek hariç tutmalar veya bir SADECE kuralı („yalnızca belirli dosya türlerini kopyala”), ör. İş 1 yalnızca `*.pdf`. Bir kural ayarlandığında 🔰 simgesi yeşile dönüyor; profil genelindeki hariç tutmalar uygulanmaya devam ediyor.
- **Yeni:** Günlük ayrıntı düzeyi seçilebilir (⚙) – Kompakt (varsayılan), her iş için bir özet satırı; Ayrıntılı, her dizin için bir satır. Hatalar günlükte her zaman tam olarak listeleniyor.
- **Yeni:** Zamanlama için kuyruk – çakışan çalıştırmalar artık kaybolmuyor, sırayla yürütülüyor; sonuç pencereleri bir sonraki çalıştırmayı engellemiyor, ⏹ Stop yalnızca o anda çalışan işlemi iptal ediyor. İşlem penceresi tray modunda da görünüyor ve simge durumuna küçültülebiliyor; iptaller günlükte „SONUÇ (İPTAL EDİLDİ)” olarak kaydediliyor.

## v3.3.1 — Temmuz 2026 · Python'a geçiş

- AutoIt'ten Python'a tamamen geçildi – kullanım ve iş akışı değişmedi, mevcut `3Kopier.ini` ve `.3ko` profil dosyaları değişiklik yapılmadan çalışmaya devam ediyor.
- Kopyalama işlemleri arka planda çalışıyor – çok sayıda dosyada veya yavaş ağ sürücülerinde bile arayüz yanıt vermeye devam ediyor; bloklu kopyalama, „Stop” hemen etkili oluyor.
- **Yeni:** Otomatik zamanlama – profilleri arka planda zamanlamaya göre çalıştırma; sessiz mod ve otomatik başlatmalı tray modu dahil.
- **Yeni:** Hariç tutma listesi – dosyalar ve tüm klasörler (tarayıcı önbellekleri, geçici dosyalar, büyük resim biçimleri) kopyalama dışında bırakılabiliyor; hazır varsayılanlar içeriyor ve profil bazında ayarlanabiliyor.
- **Yeni:** Kopyalama sonrasında kapatma yerine uyku modu (iki seçenek birbirini dışlar).
- Yeni ayarlar (⚙): ölçeklendirme 90–200 %, günlük saklama süresi (1 günden sınırsıza) ve anında temizleme; günlükler artık `Logs` klasöründe her çalıştırma için ayrı bir dosya.
- Sonuç penceresi yenilendi (her iş için ayrı sütun); profil açılır listesi „Yükle” düğmesi olmadan hemen yükleniyor; çok uzun yollar kısaltılmış gösteriliyor (başlangıç…son), tam yol araç ipucunda.
- Ağ/NAS yolları (UNC) iyileştirildi, veri miktarı hesaplaması donmadan yapılıyor; sonuç özeti artık üstte; küçük düzen düzeltmeleri; `Lizenz.txt` dahil.

## v3.2.1 — AutoIt sürümü

- Uzun yolların (MAX_PATH) otomatik işlenmesi: 260 karakterden uzun hedef yollar otomatik olarak kısaltılıyor – önce dosya adı, gerekirse son alt klasör de kısaltılıyor. Kısaltılmış adlara `-3k` işareti ekleniyor.
- Uzun yollarda bile veri miktarı gösterimde ve ilerleme çubuğunda doğru şekilde dikkate alınıyor.
- Günlük boyutu otomatik olarak 512 KB ile sınırlandırılıyor – en eski kayıtlar siliniyor, mevcut çalıştırmalar korunuyor.

## v3.2.0 — AutoIt sürümü

- İş başına Üzerine Yaz/Taşı seçenekleri artık hem INI'de hem de `.3ko` profillerinde kaydediliyor.
- Hedef dizinler doğrulamadan önce oluşturuluyor; ağ yolları veri miktarı hesaplamasında programı dondurmadan atlanıyor.
- Görsel düzeltmeler: başlık aralıkları, etiket genişlikleri ve onay kutularının konumları gözden geçirildi.

---

© 2026 Sattler IT-Service, Greifenstein · Yazar: Hans Udo Sattler
