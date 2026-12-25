# Tasarımdan telefona

[Ana sayfa](../README.md) · [Oyun tasarımı](oyun-plani.md) · [Görsel rehber](gorsel-rehber.md)

**Mevcut aşama** Tasarım değerlendirmesi. Çizimler birer hedef görüntü. Henüz çalışan oyun, yüklenebilir paket veya cihaz testi yok.

## Hangi sırayla geliştirelim?

| Aşama | Teslim | Devam kararı |
| --- | --- | --- |
| 0 · Konsept | Kapak, karakterler, sahne örnekleri ve oyun kuralları | Mizahın dozu, ilk oyun ve çizgi dili birlikte seçilir. |
| 1 · Oynanış denemesi | Tek amfi, basit çizimler, dokunma ve bırakma, 20 saniyelik tur, Kıl Payı ve hızlı tekrar | Beş oyuncunun en az dördü ilk uyarıyı yardım almadan okur. Kendi isteğiyle tekrar oynayanlar gözlenir. |
| 2 · İlk tam sahne | Nihat'ın dönüşü, defter animasyonu, kravat kararı, ses, titreşim ve sonuç karikatürleri | Android telefonda oynanır. Aynı sahne için ilk iPhone derlemesi denenir. Elin kapattığı alanlar ve gecikme gözden geçirilir. |
| 3 · Bir kampüs günü | Afiş, kulis, üç derslik program, gazete ve cihazda yerel rekor | Oyuncu üç ayrı hareketi öğrenebilir. Gün bitebilir, gazete doğru sonuçları gösterir ve tekrar başlatmak mümkündür. |
| 4 · İkinci gün | Selin Hoca'nın perspektif dersi, şekil sorusu, rövanş, mikrofon, çıkartmalar ve ek sınav | Beş oyun ve rövanş açılabilir. Soru anında cevap görünmez. 12 ödülün koşulları ayrı ayrı doğrulanır. |
| 5 · Vize haftası | Kopya 101, Son Tost, Bahane Bürosu ve Uçuşa Yasak | Dokuz oyun arasından üçlü programlar kurulabilir. Sınav sonucu disiplin kartına yansır. Sessiz modda her tehdit anlaşılır. |
| 6 · Kapalı test | Android ve iOS test sürümleri, okunaklılık ve içerik kontrolü | Küçük ekran, uzun ekran, çentik, ses kapalı ve tek elle kullanım sonuçlarına göre düzeltmeler yapılır. |

### İlk deneme neden amfide?

Çizim sahnesinde oyuncunun bakması gereken iki yer var. Yukarıda hocanın ensesi, aşağıda giderek komikleşen resim. Hangisine ne zaman bakacağını seçmek oyunun gerilimini yaratıyor. Bu denge çalışmazsa diğer bölümlere ayrı ayrı görsel üretmeden önce düzeltmek daha kolay.

İlk denemede bir menü ağacı, hesap, reklam, mağaza, çevrimiçi sıralama ya da günlük ödül sistemi yok. Oyuncu uygulamayı açınca defter önünde. Komik sonuç karesinden bir dokunuşla aynı sahneye dönebilir.

## Teknik öneri

**Godot 4 ve GDScript** önerisi henüz motor seçimi aşamasında. [Godot'un yerleşik 2D araçları](https://godotengine.org/features/) ile her olay ayrı bir sahne olabilir. Sayaç, ipuçları ve gazete ortak kalırken kalem, tepsi veya uçak kendi hareket kurallarını kullanabilir.

Godot ücretsiz ve açık kaynaklı. [MIT lisansı](https://godotengine.org/license/) ticari kullanıma izin veriyor. Motora abonelik veya gelir payı ödenmiyor. Dağıtımda motorun telif bildirimi, lisans metni ve kullanılan üçüncü taraf bileşenlerin bildirimleri [lisanslar ekranında](https://docs.godotengine.org/en/stable/about/complying_with_licenses.html) sunulacak. Mağaza üyelikleri, cihazlar ve harici görsel ya da ses lisansları ayrı bütçe kalemleri.

- **Ortak kısım** tur süresi, güvenli an, uyarı, bakış, puan, duraklatma ve sonuç ekranı. Her oyunun kendi hareketini ve ilerleme ölçüsünü tanımlaması yeterli.
- **Sahneye özel kısım** çizimde basılı tutma süresi, afişte portrenin boyutu, kuliste kalplerin çakışması, sınavda sürüklenen sembol ve uçakta atış açısı. Uyarı kaynağı da her sahnede farklı.
- **Kayıt** ses ve titreşim tercihleri, açılan çıkartmalar, dersler, son gazete ve mod başına rekor cihazda tutulur. Gazete, oyun içindeki kurgusal olaylardan oluşur. Fotoğraf, rehber, mikrofon ve gerçek mesajlaşma gerekmez.
- **Ekran** 1080 × 1920 dikey tasarım. Çizimler ve arayüz ayrı katmanlarda. Uzun ekranlarda duvar ve masa uzar. Düğmeler ve yüzler güvenli bölgede kalır. Küçük ekranda okunaklılık öncelikli.

### Kurulum ve cihazlar

Motor seçimi onaylanırsa kararlı Godot sürümü ve aynı sürümün dışa aktarma şablonları sabitlenir. Önce boş bir sahneyle her iki platforma giden yol kontrol edilir.

| Hedef | Gerekli hazırlık | İlk doğrulama |
| --- | --- | --- |
| Android | Windows üzerinde Godot, Android SDK ve uyumlu Java kurulumu. Elle kurulumda Godot rehberindeki OpenJDK 17 seçeneği. | İmzalı test APK'sı bir telefonda açılır ve dokunma olayları görülür. |
| iOS | macOS üzerinde Xcode, Godot dışa aktarma şablonları, uygulama kimliği ve imzalama ayarları. | Xcode projesi açılır ve gerçek iPhone'da görüntü, ses, kesintiler kontrol edilir. |

Windows üzerinde oyun mantığı ve çizimler ortak geliştirilebilir. Godot'un iOS dışa aktarımı macOS ve Xcode gerektirir. Bu yüzden iPhone doğrulaması tüm içeriğin bitmesine bırakılmamalı.

Resmî başvurular · [Android dışa aktarımı](https://docs.godotengine.org/en/stable/tutorials/export/exporting_for_android.html) · [iOS dışa aktarımı](https://docs.godotengine.org/en/stable/tutorials/export/exporting_for_ios.html) · [Farklı çözünürlükler](https://docs.godotengine.org/en/stable/tutorials/rendering/multiple_resolutions.html)

## İlk sürüm için kabul listesi

- [ ] Tek parmakla dokuz sahne de tamamlanabilir. Afiş için alternatif dikey sürükleme çalışır.
- [ ] Her tehlikede görsel işaret bulunur. Oyuncunun sesi duyması veya rengi ayırt etmesi gerekmez.
- [ ] Telefon çağrısı, ekran kilidi ve uygulama değişimi turu duraklatır. Oyuna dönünce yeni bir dokunuş beklenir.
- [ ] Aynı anda biten çizgi ve geri sayım oyuncu lehine sonuçlanır. Bitmiş çizim kaybolmaz.
- [ ] Rekorlar ve çıkartmalar uygulama kapatıldığında kalır. Yeni gün başlatmak o günün puanlarını temizler.
- [ ] Tekrar oynanan derste puanlar çift yazılmaz. Bir uyarıdan tek damga çıkar. Her çıkartma yalnızca bir kez açılır.
- [ ] 16:9 ve 20:9 ekranlarda, çentikli telefonda ve küçük iPhone ekranında el, yüz ya da kritik düğme kesilmez.
- [ ] Hedeflenen cihazlarda 60 kare/sn denenir. Performans düştüğünde uyarı süresi ve sayaç gerçek zamana göre tutarlı kalır.
- [ ] Türkçe harfler, özellikle “ÇİZ”, “BIRAK” ve “SIRA” gerçek cihazda kontrol edilir.
- [ ] Kullanılan ses, yazı tipi ve çizimlerin kaynağı ile kullanım koşulları kaydedilir. Mağaza başvurusu öncesi mizah, hedef yaş kitlesi ve içerik beyanları gözden geçirilir.

## Birlikte verilecek üç karar

1. İlk deneme çizimle mi açılsın, doğrudan rakibin afişini bozarak mı?
2. Daha sert mizahın ağırlığı karakterlerin atışmalarında mı, şakaların sonucunda mı olsun?
3. Oyuncu üç turu arka arkaya mı oynasın, önce istediği olayı seçip tek başına mı denesin?
