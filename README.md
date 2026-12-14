# Sesli Foto

Fotoğraf çekerken o anın sesini de kaydeden mobil web uygulaması. Telefonda linki açıp "Ana ekrana ekle" ile uygulama gibi kullanılabilir.

# Müzik Video (`muzik-video/`)

Yüklenen şarkıya göre telifsiz müzik videosu üreten web uygulaması.

- **Yapay zeka analizi:** Şarkı tarayıcıda çözülür; tempo (BPM), vuruşlar (dinamik programlamalı vuruş takibi), bölüm geçişleri, enerji ve tını çıkarılır.
- **Yönetmen:** Analize göre ruh hali (Enerjik, Neşeli, Gizemli, Sakin) belirlenir; renk paleti ve sahne seti buna göre seçilir. Sahneler bölüm geçişlerinde değişir, efektler her vuruşta tetiklenir.
- **Telifsiz görseller:** 8 sahne (partikül, spektrum halkası, neon tünel, kaleydoskop, yıldızlar, ses dağları, duman, su halkaları) tamamen kodla anlık çizilir; stok görüntü yoktur. İsteğe bağlı VHS retro ve eski film filtresi.
- **Şarkı sözleri:** Sözler yapıştırılır; otomatik olarak ölçülere yayılır ya da şarkı dinlenirken her dize başında dokunarak elle zamanlanır. Kelimeler vuruşla birlikte ekrana gelir.
- **Kendi fotoğrafların:** İsteğe bağlı; vuruşa göre (her 1–2 ölçüde) değişen, yavaş yakınlaşan arka plan olur, efektler üstünde parlar.
- **Çıktı:** 9:16 / 16:9 / 1:1, tüm şarkı veya otomatik seçilen en güçlü 15/30/60 sn, isteğe bağlı başlık yazısı. MP4 (destekleyen tarayıcılarda) ya da WebM olarak indirilir veya paylaşılır.
- **Hızlı üretim:** WebCodecs destekleyen tarayıcılarda (Chrome, Edge) video şarkıyı beklemeden, gerçek zamandan birkaç kat hızlı MP4 olarak üretilir (`mp4-muxer.js`, MIT). Desteklenmezse gerçek zamanlı kayda geçer.
- Dosya hiçbir sunucuya yüklenmez. Not: Görüntü telifsizdir; ses, yüklenen şarkının haklarına bağlıdır.
