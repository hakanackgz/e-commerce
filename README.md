# E-Commerce (COSTY)

Ürünlerin `db.json`'dan çekildiği, sepetin localStorage'da tutulduğu e-ticaret arayüzü.

![Uygulama ekrani](docs/ekran.png)

## Özellikler

- Ürün listeleme
- Sepete ekleme, adet artırma/azaltma, ürün silme
- Sepet toplamı hesaplama
- Sepet localStorage'da saklanır
- SCSS ile partial'lara ayrılmış stiller

## Kullanılan teknolojiler

- HTML5
- SCSS
- JavaScript (fetch, ES Modules, localStorage)

## Çalıştırma

Kod `fetch` ve ES Modules kullandığı için dosyayı çift tıklayıp açmak yerine yerel bir sunucuyla açın:

```bash
npx http-server . -p 5500
```

ya da VS Code'da **Live Server** eklentisiyle `index.html`'i açın.

---

Udemig Full Stack & Mobil Uygulama Geliştirme programı kapsamında geliştirilmiştir.
