# Unique Archives Atelier — Ergin Kaplan

**Ergin Kaplan'ın özgün yazılım projeleri, geliştirici araçları, sistem laboratuvarları ve teknik araştırmaları için seçilmiş proje kataloğu.**

🌐 **Canlı katalog:** https://eerrgin.github.io/unique-archives-atelier/  
👤 **Geliştirici:** [Ergin Kaplan](https://eerrgin.github.io/ergin-kaplan/)  
💻 **GitHub:** [@eerrgin](https://github.com/eerrgin)

---

## Bu arşiv ne sunar?

Unique Archives Atelier, Ergin Kaplan tarafından geliştirilen ve kamuya açık depolarda yayımlanan çalışmaların tek bir giriş noktasında düzenlenmiş kataloğudur.

Katalog şu alanları kapsar:

- **Yazılım araçları:** Link Guard, ImageForge, Dev Toolkit ve yerel yardımcı uygulamalar.
- **Sistem mühendisliği:** Linux, eBPF, C/C++, bellek yönetimi ve gözlemlenebilirlik deneyleri.
- **Güvenlik:** Yerel kod hijyeni, HTTP güvenlik başlıkları ve yalnızca yetkili testler için tasarlanmış araçlar.
- **Eğitim:** Linux, işletim sistemleri, matematik-programlama, C ve temel yapay sinir ağı çalışmaları.
- **Laboratuvar ve deneyler:** MycelForge, İstanbul Cockpit, tarayıcı ses stüdyoları ve etkileşim prototipleri.
- **Kayıt ve arşiv:** Olay kayıtları ve laboratuvar defteri altyapıları.

Her proje kartı, mevcut olduğunda canlı uygulamaya veya indirme sayfasına; her durumda kaynak depoya bağlanır. Deneysel prototipler, eğitim projeleri ve güvenlik incelemesi bekleyen yazılımlar üretim ürünü gibi sunulmaz.

## Proje ekleme ve düzenleme

Katalog, index.html dosyasının içindeki PROJECTS veri dizisinden beslenir. Yeni bir kayıt eklerken şu alanları kullan:

- `name`: Görünen proje adı
- `category`: `tool`, `system`, `security`, `learning`, `lab`, `experiment` veya `archive`
- `type`: Teknoloji ve çalışma alanı
- `status`: Projenin gerçek durumu
- `description`: Depodaki README ve çalışan kodla uyumlu, ölçülü açıklama
- `repo`: Kaynak GitHub deposu
- `url` ve `action`: Yalnızca doğrulanmış canlı uygulama veya sürüm bağlantısı varsa

Canlı bağlantısı olmayan bir projeye tahmini Pages adresi ekleme. Sadece README veya planı bulunan bir çalışma için tamamlanmış ürün iddiasında bulunma.

## Editoryal ve sahiplik ilkeleri

- Proje sahipliği, depo ve dosya geçmişiyle uyumlu şekilde gösterilir.
- Başka geliştiricilerin depolarından alınmış fork'lar Ergin Kaplan'ın özgün üretimi olarak listelenmez.
- Özel depolar ve içeriği belirsiz/boş test depoları kamuya açık kataloğa eklenmez.
- Güvenlik araçlarının yetki sınırları açıklanır; yalnızca izinli sistemlerde kullanılmaları gerektiği belirtilir.
- Lisans belirtilmeyen depolar için yeniden kullanım izni varmış gibi davranılmaz.
- Performans, güvenlik ve bilimsel doğruluk iddiaları README'de açıklanmayan ölçüde büyütülmez.

## Teknik tasarım

Katalog tek bir statik HTML dosyasıdır. Çalışma zamanı framework'ü veya harici JavaScript kütüphanesi gerektirmez. Duyarlı düzen, kategori filtreleri, metin araması, klavye erişilebilirliği, azaltılmış hareket tercihi, temel SEO metaverileri ve yapılandırılmış sayfa bilgisi içerir.

## Lisans

Katalog arayüzünün lisansı depo kökündeki LICENSE dosyasında tanımlıdır. Buradaki bağlantılarla gösterilen projelerin lisansları birbirinden farklı olabilir; her proje kendi deposundaki lisans ve kullanım koşullarına tabidir.

© 2026 Ergin Kaplan.