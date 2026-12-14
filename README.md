# Satranç Takvimi — turnuva verisi

Bu depo, **Satranç Takvimi** mobil uygulamasının indirdiği turnuva listesini içerir.
Veriler Türkiye Satranç Federasyonu il temsilciliklerinin herkese açık turnuva
kayıt sayfalarından, duyurularından ve yönergelerinden otomatik olarak derlenir
ve gün içinde birkaç kez güncellenir.

- `tournaments.json` — kaydı açık ve yakın zamanda kapanmış turnuva kategorileri
- `provinces.json` — il temsilciliği siteleri
- `meta.json` — son güncelleme özeti
- `cr_links.json` — son duyuruların chess-results.com'daki olası karşılıkları
- `cr_index/` — chess-results.com'daki Türkiye turnuvalarının başlangıç listelerinden derlenen
  dizin: sporcu adının tek yönlü özeti → turnuva ve başlangıç numarası. Açık ad, doğum yılı,
  kulüp ya da puan içermez; uygulama takip edilen sporcunun hangi turnuvalarda olduğunu
  bulmak için kullanır. Kaynak bilgiler chess-results.com'da herkese açıktır.

- `reg_index.json` — il temsilciliklerinin kayıt sayfalarında (kayıtlar açıkken herkese açık)
  görünen sporcu adlarının tek yönlü özeti, turnuva kategorisine göre. Açık ad, il, puan
  içermez; uygulama takip edilen sporcunun hangi turnuvalara kaydolduğunu göstermek için
  kullanır.

TSF kayıt listelerindeki sporcu isimleri açık olarak saklanmaz.

**Önemli:** Bu veri resmi değildir ve TSF ile bir bağlantısı yoktur. Kategori ve
tarih bilgileri otomatik çıkarıldığı için hatalı olabilir; kesin bilgi için her zaman
ilgili il temsilciliğinin sitesindeki turnuva yönergesine bakın.
