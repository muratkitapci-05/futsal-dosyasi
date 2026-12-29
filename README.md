# İstaTistiX — Sporcu Performans Takip Sistemi

**İstaTistiX**, futsal ve salon sporları takımları için geliştirilmiş, tek dosyalık (`index.html`), internetsiz çalışabilen (offline-first) ve mobil uyumlu bir sporcu performans takip uygulamasıdır. Tüm veriler tarayıcının yerel hafızasında (`localStorage`) otomatik olarak saklanır.

## Öne Çıkan Özellikler

- **Çift Takım Desteği:** *Yıldızlar (12-14)* ve *Küçükler (10-11)* kategorileri için ayrı kadro, istatistik, test ve geçmiş takibi; Küçükler kadrosundan Yıldızlar kadrosuna tek tıkla oyuncu terfi ettirme.
- **Müsabaka Analizi (Tablo & Kart Görünümü):**
  - Özelleştirilebilir kriterler (Gol, Asist, Final Pası, Top Kapma, Top Kaptırma, Kurtarış, Aksiyon vb.) ve olumsuz istatistik vurgusu.
  - **Uyarlanabilir Kart Görünümü:**
    - **1–6 oyuncu:** Yeni pencere açılmadan kart üzerinden doğrudan artır/azalt yapılabilen tam ekran düzeni (5–6 oyuncu 2×3, 3–4 oyuncu 2×2, 2 oyuncu tam ekran 2 satır, 1 oyuncu tam ekran). Tek sayılarda sağ alt kare boş kalır.
    - **7–12 oyuncu:** Kutu üzerine dokunulduğunda hızlı puanlama penceresi açılır; ekranı tam kaplayacak şekilde 7–8 (2×4), 9–10 (2×5) ve 11–12 (2×6) düzeninde yerleşir. Tek sayılarda sağ alt kare boş kalır.
    - **13+ oyuncu:** Dikey kaydırılabilir 2 sütunlu görünüm.
- **Performans Karnesi & Kaleciler:** Kondüsyon ve sürat puanlarını otomatik çeken, kriter bazlı değerlendirme ve puana göre sıralama (`Toplam ⇅`) tabloları.
- **Kondüsyon & Sürat Testleri:** Mekik sayısından otomatik metre/derece/durum hesaplama ve sürat derecesine göre otomatik puanlama.
- **Takım Kadrosu & İzin Belgesi:** İlk 5, Yedek ve İzin seçimi, forma/T.C./sınıf/numara bilgileri ve seçili tarihle **Word (.docx)** formatında görevli öğrenci izin belgesi indirme.
- **Müsabaka Takvimi:** Tur, tarih, saat, takımlar ve skor kaydı.
- **Devamsızlık Çizelgesi:** Seçilen antrenman günlerine göre otomatik tarih oluşturma, MEB ara tatil/sömestr ve resmi tatilleri otomatik atlama, tarih sabitleme ve gelmediği gün toplamı.
- **Geçmiş, CSV & Yedekleme:** Her modül için ayrı geçmiş kaydı, Excel uyumlu (UTF-8 BOM) **CSV** dışa aktarma ve tüm veriler için tam **JSON** yedek indir/geri yükle desteği.

## Kurulum ve Kullanım

1. `index.html` dosyasını bilgisayarınızda veya telefonunuzda **Google Chrome** (veya modern bir tarayıcı) ile açın.
   > **Not:** Android'de varsayılan "HTML Görüntüleyici" yerine **Chrome** kullanılması önerilir; aksi hâlde butonlar ve yerel kayıt çalışmayabilir.
2. İsteğe bağlı olarak tarayıcı menüsünden *"Ana ekrana ekle"* seçeneğiyle uygulama gibi kullanabilirsiniz.
3. Veri kaybını önlemek için ana sayfadaki **Yedek İndir** butonuyla düzenli aralıklarla JSON yedeği alabilirsiniz.

## Teknik Yapı

- **Teknoloji:** Saf HTML5, CSS3 ve Vanilla JavaScript (harici kütüphane bağımlılığı yoktur).
- **Veri Saklama:** `localStorage` (`mac_analiz_sayaci_v3` anahtarı altında otomatik kayıt).
- **Çıktılar:** CSV (noktalı virgül ayraçlı, UTF-8 BOM), DOCX (gömülü ZIP/XML oluşturucu) ve JSON yedek dosyaları.
