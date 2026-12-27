# Status terjemahan Indonesia

Diperiksa pada 2026-12-27. Acuan sumber: `b1e42e52ed99a07801b5b53327cabadace10ce7f`.

Seluruh 11.247 entri aktif katalog Indonesia telah terisi: 0 fuzzy dan 0 kosong. Inventaris mencakup 955 berkas Markdown sumber: 928 halaman materi buku, satu berkas navigasi, empat potongan yang disisipkan ke halaman lain, 12 berkas pendukung atau WIP yang tidak masuk navigasi upstream, dan sepuluh berkas sumber yang hanya berisi judul dan tidak dipakai navigasi. Dua belas berkas pendukung diterjemahkan terpisah di `translation-supplements/id/`; status WIP dan referensi lama dari sumber tetap dijelaskan. Berkas sumber Inggris dan seluruh source code tidak diubah.

Pembaruan 2026-12-27 menyinkronkan sumber dari `baf25efd` ke `b1e42e52`, menerjemahkan kursus baru Everyday Unsafe secara lengkap, menulis ulang kursus lanjutan (Android, Chromium, bare-metal, concurrency, macros, Idiomatic Rust, dan Unsafe Deep Dive), serta merapikan Rust Fundamentals. Teks ditulis dengan Claude Code dan diperiksa berpasangan dengan sumbernya oleh dua agent terpisah: satu untuk Everyday Unsafe, satu untuk kursus lanjutan dan entri Fundamentals yang berubah. Tidak ada temuan berat; 40 temuan sedang dan 82 temuan ringan dinilai satu per satu, dan yang diterima sudah diterapkan. Terjemahan sebelumnya dibuat dengan bantuan Codex dan worker OpenCode/Hermes menggunakan DeepSeek. Semua ini review AI, bukan review manusia atau sertifikasi kebenaran materi.

## Validasi aktual

- GNU `msgfmt --check` dan audit katalog lulus; seluruh 955 hash sumber cocok dengan acuan.
- Build HTML Inggris dan Indonesia lulus tanpa pemulihan sumber berdasarkan tanggal PO.
- Sebanyak 1.158 HTML dibandingkan; seluruh 1.910 block `pre` dan multiset literal inline code identik. Urutan inline code boleh mengikuti tata bahasa Indonesia setelah review makna.
- Sebanyak 9.140 tautan lokal lulus pada mount proyek sebenarnya `/comprehensive-rust/`, mencakup tautan lintas locale, anchor, dan ZIP latihan.
- Contoh halaman diperiksa di Chromium pada lebar 1280 px dan 390 px; tidak ada halaman yang melebar horizontal.
- ZIP latihan dibuat untuk kedua locale. PDF Indonesia tidak dibuat; tautan PDF secara eksplisit mengarah ke PDF sumber Inggris. Badge CI upstream dihapus dari beranda Indonesia karena tidak menggambarkan build situs ini.
- Picker bahasa hanya menawarkan locale Inggris dan Indonesia yang diterbitkan oleh fork ini.

## Kejanggalan di materi sumber

Hal-hal berikut ditemukan di sumber Inggris pada commit acuan. Sumber dan kode tidak diubah; jika maksudnya jelas, terjemahan mengikuti maksud tersebut.

- everyday-unsafe/day1-morning/07-operation-vs-interface/06-safe-checked-or-unsafe-fn.md | "Whether to panic or UB if non-empty is up to the caller": konteksnya slice kosong (empty), bukan non-empty; terjemahan memakai slice kosong
- everyday-unsafe/day2-morning/07-the-raw-pointer-checklist/03-initialized.md, "A pointer can be valid for writes and not for reads at the same moment, like `sp` before the `write`": longgar terhadap definisi `std::ptr` yang dipakai di kalimat berikutnya dan di 10-picking-the-lifetime-of-a-raw-borrow/06-shorthands.md ("valid for reads" tidak mencakup "initialized"). Diterjemahkan apa adanya.
- everyday-unsafe/day2-afternoon/01-abi/06-exercises/01-spot-the-binding-bugs.md, "If they say a null callback is fine "only if we call it"": susunan kalimatnya terbalik; solusinya memakai "only if we call it" sebagai jawaban keliru untuk "kapan ini UB". Terjemahan memakai maksudnya: baru bermasalah kalau dipanggil.
- idiomatic/foundations-api-design/predictable-api/common-traits/debug.md, "Allows for use of `{:?}` and `{#?}` interpolation": bentuk pretty-print yang benar adalah `{:#?}`; `{#?}` tidak valid sebagai format string. Terjemahan mempertahankan kode sumber.
- idiomatic/leveraging-the-type-system/borrow-checker-invariants/generalizing-ownership.md, "Value is dropped when the scope ends, unless it is not returned to another scope": negasinya berlebih; nilai tidak di-drop justru jika ia dikembalikan. Diterjemahkan sesuai maksud.
- idiomatic/polymorphism/generics/default-impls.md, "`Ord`'s `compare`": method wajib milik `Ord` bernama `cmp`. Kode sumber dipertahankan.
- idiomatic/polymorphism/generics/sized.md, "... whose size are known at runtime is useful for": kalimat sumber terputus.
- idiomatic/polymorphism/dyn/dyn-compatible.md, "it has no associated constants/types": terlalu ketat; trait dengan associated type tetap bisa dipakai sebagai `dyn Trait<Assoc = T>`. Terjemahan mengikuti sumber.
- unsafe-deep-dive/safety-preconditions/common-preconditions.md: empat butir (Validity, Alignment, Aliasing, Initialization) terputus di tengah kalimat; terjemahan memakai elipsis. Butir "Casting a `usize` to a raw pointer is no longer allowed" juga terlalu mutlak.
- unsafe-deep-dive/introduction/warm-up/unsafe-impl.md, "Send types can be shared between threads by value. Sync types must be shared by reference": penyederhanaan yang longgar.
- everyday-unsafe day2-morning: cast `(bool)` di C disebut "would check the value", padahal mengonversi. Terjemahan mengikuti sumber.
- everyday-unsafe day2-morning: definisi niche ("semua pola bit tidak valid") tidak cocok dengan "most types have zero or one niche".
- everyday-unsafe day2-afternoon: "a safety invariant that holds raw addresses"; yang menyimpan alamat adalah `Registry`.
- unsafe-deep-dive/pinning/unpin-trait.md, "when a trait implements `Unpin`": yang dimaksud tipe (type), bukan trait; diterjemahkan sesuai maksud.
- unsafe-deep-dive/pinning/what-a-move-is.md, "look at the or [the Compiler Explorer]" dan ffi/rand.md, "Show calling the functions from the exported.": kalimat sumber kehilangan kata.
- idiomatic: `slice::get_unchecked_mut(&self …) -> &T` seharusnya memakai `&mut self` dan `&mut T`; teks menyebut `ext::StringExt`, `lock_door`, dan `shared_again_again`, sedangkan kodenya memakai `ext::StrExt`, `close_door`, dan `shared`.
- idiomatic/.../token-types, "The code here panics!": bertentangan dengan catatan sebelumnya; `get_unchecked` di luar batas adalah undefined behavior dan tidak dijamin panic.
- unsafe-deep-dive, "sound when ... documented" dan "lack safety comments. Therefore, this code is unsound": mencampuradukkan dokumentasi dengan soundness.
- unsafe-deep-dive/pinning: teks menyebut `move_and_expect()`, kodenya `move_and_inspect`; bagian lain membahas `slice_assume_init_ref`, kodenya memakai `slice::from_raw_parts`.
- concurrency/send-sync, "if a type is Sync ... it is safe to move it to another thread": Sync tidak menyiratkan Send; `MutexGuard` di halaman yang sama adalah contoh penyangkalnya. Teks juga menyebut `LockGuard`, seharusnya `MutexGuard`.
- concurrency, "a `oneshot` channel every 100ms": channel oneshot hanya bisa mengirim satu kali.
- bare-metal: teks menyebut grup `plugdev`, sedangkan aturan udev memakai `GROUP="logindev"`; NVIC seharusnya "Nested Vectored Interrupt Controller".
- android/aidl: `BnBinderService` seharusnya `BnBirthdayService`; path contoh `aidl/com/example/IBirthdayService.aidl` tidak cocok dengan paket `com.example.birthdayservice`.

## Materi sumber dan lisensi

Penulis asli: Google dan kontributor Comprehensive Rust. Materi berlisensi CC BY 4.0; source code mengikuti notice Apache 2.0 yang menyertainya. Notice asli, kode, komentar kode, perintah, output, identifier, dan target rujukan dipertahankan. Terjemahan komunitas ini tidak menyiratkan dukungan resmi Google.

Warning HTML tidak seimbang dan outline Unsafe yang tidak ditemukan muncul pada build Inggris maupun Indonesia. Keduanya merupakan diagnostik sumber yang dipertahankan, bukan perubahan terjemahan. Pernyataan historis dan contoh unsafe yang sengaja unsound tetap mengikuti sumber. Tidak ada klaim bahwa setiap latihan atau seluruh contoh telah dieksekusi.

README pendukung tentang pemulihan sumber menurut tanggal PO menggambarkan workflow upstream historis. Workflow fork `scripts/build-pages.sh` membangun source pin secara langsung dan tidak menghapus atau me-restore `src/` maupun `third_party/`.

## Publikasi dan pemeliharaan

Situs fork menggunakan project Pages dan pengaturan domain akun yang diwariskan, tanpa mengubah DNS atau repository situs pribadi.

Saat upstream berubah, perbarui source pin dan inventaris hash, lalu tinjau ulang entri terdampak. Jangan menghapus fuzzy tanpa review. Laporan koreksi dapat dikirim melalui GitHub Issues fork dengan path, kutipan, dan rujukan sumber. Penulis asli dan kontributor terjemahan sebelumnya tetap dikreditkan.
