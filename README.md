# CRM Database (PostgreSQL)

**A customer relationship management database: customers, segments, campaigns, sales, stock, support tickets and events, with the business rules written in PL/pgSQL.**

Course project for Database Management and Modelling (2024).

*[Türkçe açıklama aşağıda](#türkçe)*

![Entity-relationship diagram](crm-db.jpeg)

## Schema

13 tables, all linked to `musteriler` (customers) through foreign keys:

| Area | Tables |
| --- | --- |
| Customers | `musteriler`, `musterisegmentleri`, `musteritercihleri` (preferences), `notlar` (notes) |
| Campaigns | `kampanyalar` (each targets a segment), `kampanyaetkilesimleri` (how each customer responded) |
| Sales and stock | `urunler` (products), `satislar` (sales), `satisdetaylari` (sale lines) |
| Support | `destektalepleri` (tickets with status), `etkilesimler` (calls, SMS, e-mails) |
| Events | `etkinlikler`, `etkinlikmusteri` (attendance) |

Table definitions: [`tablolar.sql`](tablolar.sql)

## Business logic in the database

Everything below is in [`query.sql`](query.sql).

**Stored procedures**
- `satisdetayi_ekle`: adds a sale line only if there is enough stock and raises an error otherwise ("out of stock" / "not enough stock").
- `stok_miktari_arttir`: restocks a product.
- `ekle_musteri`, `urun_ekle`, `etkinlik_ekle`: inserts with a single call.

**Triggers**
- `stok_guncelle`: lowers `stok_miktari` when a sale line is written.
- `stok_durumunu_guncelle`: keeps the product's status text ("in stock" / "out of stock") in sync with the quantity.

**Functions and views**
- `etkinlige_katilan_musteriler(id)`: customers who attended an event.
- `kampanya_katilim(id)`: table-valued function returning participants' contact details for a campaign.
- `kampanya_etkilesim_view`: customer, campaign, channel and outcome in one view, for measuring campaign response.

The same file also holds sample data (products, segments, ten campaigns, interactions, events) and example queries.

## Run it

```bash
createdb crm
psql -d crm -f tablolar.sql
```

Then run the blocks in `query.sql` in order (in pgAdmin or psql). It is a working script with procedures, triggers and example calls side by side, not a single migration.

---

## Türkçe

# CRM Veritabanı (PostgreSQL)

**Müşteri ilişkileri yönetimi veritabanı: müşteriler, segmentler, kampanyalar, satışlar, stok, destek talepleri ve etkinlikler. İş kuralları PL/pgSQL ile veritabanının içinde yazıldı.**

Veritabanı Yönetimi ve Modellemesi dersi projesi (2024).

### Şema

Hepsi yabancı anahtarlarla `musteriler` tablosuna bağlı 13 tablo:

| Alan | Tablolar |
| --- | --- |
| Müşteriler | `musteriler`, `musterisegmentleri`, `musteritercihleri`, `notlar` |
| Kampanyalar | `kampanyalar` (her biri bir segmenti hedefler), `kampanyaetkilesimleri` (müşterinin kampanyaya tepkisi) |
| Satış ve stok | `urunler`, `satislar`, `satisdetaylari` |
| Destek | `destektalepleri` (durumlu talepler), `etkilesimler` (arama, SMS, e-posta) |
| Etkinlikler | `etkinlikler`, `etkinlikmusteri` (katılım) |

Tablo tanımları: [`tablolar.sql`](tablolar.sql)

### Veritabanındaki iş mantığı

Hepsi [`query.sql`](query.sql) dosyasında.

**Saklı yordamlar (stored procedure)**
- `satisdetayi_ekle`: Satış satırını yalnızca yeterli stok varsa ekler, yoksa hata verir ("Ürün stokta yok!" / "Yeterli stok yok!").
- `stok_miktari_arttir`: Ürüne stok ekler.
- `ekle_musteri`, `urun_ekle`, `etkinlik_ekle`: Tek çağrıyla kayıt ekler.

**Tetikleyiciler (trigger)**
- `stok_guncelle`: Satış satırı yazıldığında `stok_miktari` değerini düşürür.
- `stok_durumunu_guncelle`: Ürünün "Stokta Var / Stokta Yok" durumunu miktara göre günceller.

**Fonksiyonlar ve görünümler**
- `etkinlige_katilan_musteriler(id)`: Bir etkinliğe katılan müşteriler.
- `kampanya_katilim(id)`: Bir kampanyanın katılımcılarını iletişim bilgileriyle döndüren tablo değerli fonksiyon.
- `kampanya_etkilesim_view`: Kampanya tepkisini ölçmek için müşteri, kampanya, kanal ve sonucu tek görünümde toplar.

Aynı dosyada örnek veriler (ürünler, segmentler, on kampanya, etkileşimler, etkinlikler) ve örnek sorgular da var.

### Çalıştırma

```bash
createdb crm
psql -d crm -f tablolar.sql
```

Ardından `query.sql` içindeki blokları sırayla çalıştırın (pgAdmin veya psql). Bu dosya tek seferde çalışan bir migration değil; yordamlar, tetikleyiciler ve örnek çağrılar yan yana duruyor.
