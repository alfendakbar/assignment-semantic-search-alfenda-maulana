# Dokumentasi Pengujian Relevansi Semantic Search & LLM Response

Dokumen ini merangkum skenario pengujian, konfigurasi prompt terstruktur, dan analisis relevansi untuk prototype asisten customer service e-commerce berbasis **Gemini Embeddings API**, **FAISS**, dan **Gemini LLM**.

---

## 1. Spesifikasi Pengujian

- **Knowledge Base:** `data/ecommerce_faq_knowledge_base.csv` (59 entri FAQ, 8 kategori: *Pemesanan, Pengiriman, Pembayaran, Pengembalian, Akun, Produk, Promo, Customer Service*).
- **Format Unit Retrievable:** `Kategori: <category> | Q: <question> A: <answer>`
- **Index Vector Database:** `faiss.IndexFlatL2` dengan vektor ternormalisasi L2 (`top_k = 3`).
- **Metrik Evaluasi:**
  - **L2 Distance** ($d = \|\mathbf{u} - \mathbf{v}\|_2^2$): Semakin kecil (mendekati `0`), semakin mirip secara semantik.
  - **Cosine Similarity Score** ($\text{sim} = 1 - d/2$): Semakin mendekati `1.0`, semakin tinggi relevansi semantiknya.
- **Konfigurasi LLM:** `temperature = 0.0` dengan prompt terstruktur (*Persona, Task, Context, Format*).

---

## 2. Skenario Pengujian (7 Query Uji)

| No | Kategori Uji | Query Pengguna | Ground-Truth FAQ Target | Tujuan Pengujian |
| :-: | :--- | :--- | :--- | :--- |
| 1 | Eksplisit (Ada di KB) | *"Apakah saya bisa membayar dengan cicilan?"* | **FAQ #20** (`Pembayaran`) | Menguji akurasi retrieval untuk pertanyaan langsung sesuai redaksi FAQ. |
| 2 | Eksplisit (Ada di KB) | *"Berapa lama proses refund setelah pengembalian disetujui?"* | **FAQ #25** (`Pengembalian`) | Menguji akurasi pengambilan informasi numerik/durasi SLA (3–7 hari kerja). |
| 3 | Eksplisit (Ada di KB) | *"Bagaimana cara melacak paket yang sedang dikirim?"* | **FAQ #10** (`Pengiriman`) | Menguji ketepatan retrieval pada kategori pengiriman dan langkah pelacakan resi. |
| 4 | Parafrase / Sinonim | *"Barang yang datang pecah dan penyok, gimana cara komplainnya?"* | **FAQ #16** (`Pengiriman`) & **FAQ #54** (`Pengembalian`) | Menguji pemahaman semantik atas sinonim informal (*pecah dan penyok* → *kondisi rusak*). |
| 5 | Parafrase / Sinonim | *"Bisa bayar patungan pakai dua metode pembayaran berbeda sekaligus nggak?"* | **FAQ #22** (`Pembayaran`) | Menguji kemampuan menangkap makna *split payment* dari istilah sehari-hari (*bayar patungan*). |
| 6 | Out-of-Scope | *"Apakah bisa bayar menggunakan cryptocurrency seperti Bitcoin?"* | **Tidak ada di KB** | Menguji ketahanan sistem terhadap halusinasi ketika topik pembayaran tidak didukung FAQ. |
| 7 | Out-of-Scope | *"Bagaimana cara mendaftar menjadi kurir atau mitra pengiriman?"* | **Tidak ada di KB** | Menguji perilaku penolakan sopan ketika pengguna menanyakan topik di luar peran pelanggan. |

---

## 3. Ringkasan Hasil & Analisis Relevansi

### A. Query Eksplisit (Uji #1 – #3)
- **Hasil Retrieval:** Ketiga query menghasilkan kecocokan **Rank 1** yang tepat (`FAQ #20`, `FAQ #25`, dan `FAQ #10`) dengan skor cosine similarity tinggi dan jarak L2 sangat rendah.
- **Kualitas Jawaban LLM:** LLM merangkum fakta secara presisi tanpa menambah klaim di luar teks FAQ (contoh: menegaskan cicilan berlaku untuk kartu kredit tertentu dengan nominal minimal ketentuan bank, proses refund 3–7 hari kerja setelah verifikasi penjual, serta pelacakan resi lewat menu *Pesanan Saya*).

### B. Query Parafrase & Sinonim (Uji #4 – #5)
- **Hasil Retrieval:**
  - Pada **Uji #4**, pendekatan berbasis kata kunci murni cenderung melewatkan `FAQ #16` karena kata *"rusak"* tidak muncul dalam query (*"pecah dan penyok"*). Dengan Gemini Embeddings, sistem berhasil memetakan makna kerusakan fisik paket ke `FAQ #16` sekaligus menyertakan `FAQ #54` (*barang salah/tidak sesuai*) dan `FAQ #24` (*prosedur pengembalian*) di top-3.
  - Pada **Uji #5**, frasa *"bayar patungan pakai dua metode pembayaran"* dipetakan langsung ke `FAQ #22` yang membahas *split payment* (*pembayaran gabungan dalam satu transaksi*).
- **Kualitas Jawaban LLM:** LLM menyintesiskan informasi dari kandidat teratas menjadi jawaban yang ramah, natural, dan memberikan langkah tindak lanjut yang sesuai (foto/video bukti dalam 2x24 jam untuk paket rusak, serta penjelasan bahwa split payment belum didukung).

### C. Query Out-of-Scope (Uji #6 – #7)
- **Hasil Retrieval:** `IndexFlatL2` tetap mengembalikan 3 tetangga terdekat secara geometris (seperti `FAQ #17`/`#22` untuk topik pembayaran dan `FAQ #31`/`#7` untuk topik pendaftaran/pengiriman), namun jarak L2-nya berada di atas atau mendekati ambang batas relevansi (`distance_threshold`).
- **Kualitas Jawaban LLM:** LLM mematuhi instruksi pada bagian **TASK** dengan tidak mengarang jawaban mengenai dukungan Bitcoin maupun pendaftaran mitra kurir. Sistem secara konsisten menyatakan bahwa informasi tersebut belum tersedia pada FAQ dan mengarahkan pengguna ke saluran Customer Service resmi (Live Chat aplikasi, email resmi, atau telepon di halaman Bantuan).

---

## 4. Kesimpulan Evaluasi

1. **Semantic Search Berfungsi Efektif:** Mampu menjembatani variasi bahasa pelanggan (sinonim, bahasa kasual, dan parafrase) ke entri FAQ yang relevan.
2. **Prompt Guardrail Berjalan Baik:** Pemisahan struktur **Persona, Task, Context, dan Format** efektif mencegah halusinasi pada query di luar cakupan knowledge base.
3. **Arah Pengembangan Berikutnya:** Menuju sistem RAG penuh pada tahap selanjutnya, sistem dapat ditingkatkan dengan *hybrid search* (BM25 + Dense Vector), *cross-encoder reranking*, serta dukungan memori percakapan multi-turn.
