# Struktur Folder Proyek

## TEST1/ (Halaman Utama)

```
TEST1/
├── hallo.html              # File HTML utama
├── saya.css               # (DEPRECATED - gunakan folder styles/)
├── kamu.js                # (DEPRECATED - gunakan folder js/)
├── poster1.png            # Gambar thumbnail
│
├── styles/
│   ├── base.css           # CSS dasar (reset, body, container)
│   ├── menu.css           # CSS menu navigasi
│   └── sidebar.css        # CSS sidebar & ranking list
│
└── js/
    ├── app.js             # Inisialisasi utama & event listeners
    └── view-counter.js    # Tracking views per device
```

## test 2/ (Halaman Novel)

```
test 2/
├── part2.html             # File HTML novel reader
│
├── styles/
│   └── base-dark.css      # CSS dark theme & header
│
└── js/
    └── novel-app.js       # Inisialisasi novel & view tracking
```

---

## Penjelasan File

### TEST1/styles/base.css
- Reset CSS (margin, padding, box-sizing)
- Tema dasar (background gelap #121212)
- Layout container (flex, gap, max-width)

### TEST1/styles/menu.css
- Styling menu navigasi top (.menu-navigasi-top)
- Grid navigation items (.nav-item)
- Hover effects

### TEST1/styles/sidebar.css
- Styling sidebar header
- Ranking list styling
- Ranking item links (.ranking-link)

### TEST1/js/app.js
- Manga cards interactivity
- View count update display
- DOMContentLoaded initialization

### TEST1/js/view-counter.js
- Device fingerprinting (getDeviceFingerprint)
- View counter logic (device-based)
- Reading time tracking

### test 2/styles/base-dark.css
- CSS Variables (--gold, --text, --border, dll)
- Dark theme konsisten
- Back button styling (#back-btn)

### test 2/js/novel-app.js
- View counter untuk halaman novel
- Reading progress tracking
- Device fingerprinting

---

## Cara Menggunakan

### TEST1/hallo.html
```html
<!-- Link CSS terungkus -->
<link rel="stylesheet" href="styles/base.css">
<link rel="stylesheet" href="styles/menu.css">
<link rel="stylesheet" href="styles/sidebar.css">

<!-- Link JS terpisah -->
<script src="js/app.js"></script>
<script src="js/view-counter.js"></script>
```

### test 2/part2.html
```html
<!-- Link CSS -->
<link rel="stylesheet" href="styles/base-dark.css">

<!-- Link JS -->
<script src="js/novel-app.js"></script>
```

---

## Keuntungan Struktur Baru

✅ **Mudah Dipbaiki** - Setiap bagian dalam file terpisah  
✅ **Reusable** - CSS/JS dapat digunakan di file lain  
✅ **Organized** - Folder terstruktur (styles/ & js/)  
✅ **Maintainable** - Kode lebih rapi & dokumentasi jelas  
✅ **Scalable** - Mudah menambah fitur baru  

---

## TODO: Migrasi

- [ ] Update `hallo.html` untuk link file CSS/JS baru
- [ ] Update `part2.html` untuk link file CSS/JS baru
- [ ] Hapus `saya.css` lama (setelah verifikasi)
- [ ] Hapus `kamu.js` lama (setelah verifikasi)
