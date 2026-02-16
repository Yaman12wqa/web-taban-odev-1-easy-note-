# Easy Notes

Easy Notes, Firebase Firestore ile calisan paylasimli bir not uygulamasidir.  
Modern bir arayuz, klasorleme, favori sistemi ve toplu islem ozellikleri sunar.

## Ozellikler

- Gercek zamanli not listeleme (Firestore `onSnapshot`)
- Yeni not ekleme
- Notlari favoriye ekleme / favoriden cikarma
- Klasor olusturma ve nota klasor atama
- Tum notlar, favoriler ve klasore gore filtreleme
- Arama kutusu ile notlarda hizli arama
- Toplu secim ile:
  - Secilenleri favorilere ekleme
  - Secilenleri favoriden cikarma
  - Secilenleri klasore tasima
  - Secilenleri klasorden cikarma
- Responsive (mobil + masaustu) tasarim

## Kullanilan Teknolojiler

- HTML5
- CSS3
- Vanilla JavaScript (ES Modules)
- Firebase Web SDK
- Cloud Firestore

## Proje Yapisi

```text
.
|-- index.html
`-- README.md
```

## Kurulum

1. Bu repoyu klonlayin:

```bash
git clone <repo-url>
cd <repo-klasoru>
```

2. Firebase projesi olusturun ve Firestore'u aktif edin.

3. `index.html` icindeki `firebaseConfig` alanini kendi bilgilerinizle guncelleyin.

4. Uygulamayi bir local server ile calistirin.
   Ornek:

```bash
npx serve .
```

veya VS Code `Live Server` kullanabilirsiniz.

## Firestore Koleksiyonlari

### `notlar`

- `isim` (string)
- `metin` (string)
- `favori` (boolean)
- `klasorId` (string | null)
- `tarih` (timestamp)

### `klasorler`

- `ad` (string)
- `tarih` (timestamp)

## Notlar

- Uygulama su an tek sayfa (`index.html`) uzerinden calisir.
- Gercek zamanli senkronizasyon oldugu icin ayni anda birden fazla kullanici notlari gorebilir.

## Lisans

Bu proje egitim amaclidir. Isterseniz MIT lisansi ekleyebilirsiniz.
