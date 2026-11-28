# Semantic Search & LLM Application — E-Commerce FAQ Assistant

Prototype asisten customer service e-commerce berbasis **Semantic Search (Gemini Embeddings API + FAISS)** yang terintegrasi dengan **Large Language Model (Gemini API)** untuk menjawab pertanyaan pelanggan secara akurat dan natural berdasarkan knowledge base FAQ.

---

## 1. Problem Statement

### Objective
Tim customer service e-commerce menangani ratusan pertanyaan berulang setiap hari seputar pemesanan, pengiriman, pembayaran, pengembalian barang, akun, produk, promo, dan layanan bantuan. Sistem pencarian berbasis kata kunci (*keyword matching*) sering gagal ketika pelanggan menggunakan sinonim, parafrase, atau bahasa sehari-hari.

Project ini bertujuan membangun **prototype aplikasi semantic search terintegrasi LLM** yang mampu:
1. Memahami maksud pertanyaan pelanggan secara semantik meskipun redaksinya berbeda dari teks FAQ.
2. Mengambil entri FAQ paling relevan dari vector database (**FAISS**).
3. Menghasilkan jawaban customer service yang ramah, akurat, dan terikat ketat (*grounded*) pada hasil retrieval menggunakan **Gemini API**.

### Sumber dan Struktur Knowledge Base
- **File Dataset:** `data/ecommerce_faq_knowledge_base.csv` (disimpan utuh tanpa modifikasi).
- **Ukuran Dataset:** `59` entri FAQ unik across `8` kategori layanan.
- **Struktur Kolom:**
  - `faq_id` (`int`): Nomor identitas unik setiap entri FAQ (`1` – `59`).
  - `category` (`string`): Kategori layanan (*Pemesanan* [9], *Pengiriman* [9], *Pembayaran* [8], *Pengembalian* [8], *Akun* [7], *Produk* [7], *Promo* [6], *Customer Service* [5]).
  - `question` (`string`): Pertanyaan standar pelanggan.
  - `answer` (`string`): Jawaban resmi kebijakan platform.

### Batasan dan Asumsi Sistem
- **Closed-Domain Grounding:** Sistem hanya boleh menjawab berdasarkan entri FAQ yang tersedia di dalam knowledge base dan dilarang menggunakan pengetahuan eksternal untuk mengarang kebijakan.
- **Single-Turn Interaction:** Setiap pertanyaan diproses secara mandiri (*stateless*) tanpa menyimpan riwayat percakapan sebelumnya.
- **Unit Dokumen Pendek:** Setiap baris FAQ (gabungan `category`, `question`, dan `answer`) sudah ringkas sehingga langsung di-embed sebagai satu unit retrievable tanpa proses pemecahan dokumen panjang (*chunking*).

---

## 2. Arsitektur & Alur Sistem (`Ingest → Embed → Store → Retrieve → Generate`)

```
[ecommerce_faq_knowledge_base.csv]
               │
               ▼
   1. INGEST (Pandas DataFrame)
   Gabungkan category + question + answer menjadi unit teks retrievable
               │
               ▼
   2. EMBED (Gemini Embeddings API)
   Konversi teks menjadi dense vector + Normalisasi L2
               │
               ▼
   3. STORE (FAISS IndexFlatL2)
   Simpan vektor ke index FAISS & metadata ke JSON (vector_store/)
               │
               ▼
   4. RETRIEVE (Semantic Search)
   Query user -> Embedding -> Top-K pencarian vektor terdekat + Skor Similarity
               │
               ▼
   5. GENERATE (Structured Prompt + Gemini LLM)
   Susun prompt (Persona, Task, Context, Format) -> Hasilkan jawaban natural
```

### Penjelasan Komponen Utama
1. **Ingest:** Memuat `data/ecommerce_faq_knowledge_base.csv` menggunakan `pandas`, memvalidasi kelengkapan data (`59` baris, `0` missing values), dan membentuk kolom `content` dengan format `Kategori: <category> | Q: <question> A: <answer>`.
2. **Embed:** Mengubah setiap unit `content` menjadi vektor numerik menggunakan Gemini Embeddings API (`gemini-embedding-001`) dan melakukan normalisasi L2 sehingga jarak L2 ekuivalen dengan Cosine Similarity.
3. **Store:** Menyimpan seluruh embedding ke dalam `faiss.IndexFlatL2(dimension)`, memverifikasi jumlah vektor (`index.ntotal == 59`), serta mengekspor index ke `vector_store/faiss_index.bin`.
4. **Retrieve:** Fungsi `semantic_search(query, top_k=3)` mengonversi pertanyaan pengguna menjadi query embedding (`task_type="RETRIEVAL_QUERY"`) dan mengambil 3 entri FAQ terdekat beserta nilai **L2 Distance** dan **Cosine Similarity Score**.
5. **Generate:** Fungsi `build_prompt()` menyusun prompt terstruktur dengan 4 bagian eksplisit:
   - **Persona:** Asisten customer service e-commerce yang ramah, empatik, dan profesional.
   - **Task:** Aturan ketat untuk menjawab hanya dari `Context`, melarang halusinasi, dan menolak dengan sopan jika jawaban tidak ditemukan.
   - **Context:** Top-K entri FAQ hasil retrieval FAISS.
   - **Format:** Aturan gaya bahasa natural tanpa istilah teknis internal.

---

## 3. Struktur Folder Project

```text
semantic-search-assignment/
├── data/
│   └── ecommerce_faq_knowledge_base.csv      # Dataset FAQ
├── notebook/
│   └── starter_notebook_semantic_search.ipynb # Notebook utama end-to-end
├── vector_store/                              # Lokasi penyimpanan faiss_index.bin & metadata
├── documentation/
│   └── retrieval_test_results.md              # Laporan rinci skenario & hasil pengujian
├── README.md                                  # Dokumentasi utama project
└── requirements.txt                           # Daftar dependensi Python
```

---

## 4. Hasil Pengujian Query & Analisis Relevansi

Sistem diuji menggunakan **7 skenario query** (detail lengkap tersedia di `documentation/retrieval_test_results.md`):

| No | Kategori Query | Contoh Query | FAQ Target | Evaluasi Retrieval & LLM |
| :-: | :--- | :--- | :--- | :--- |
| 1 | Eksplisit | *"Apakah saya bisa membayar dengan cicilan?"* | FAQ #20 | **Akurat (Rank 1).** LLM menjawab sesuai ketentuan kartu kredit & nominal minimal bank. |
| 2 | Eksplisit | *"Berapa lama proses refund setelah pengembalian disetujui?"* | FAQ #25 | **Akurat (Rank 1).** LLM menyebutkan estimasi 3–7 hari kerja secara tepat. |
| 3 | Eksplisit | *"Bagaimana cara melacak paket yang sedang dikirim?"* | FAQ #10 | **Akurat (Rank 1).** LLM menjelaskan cara cek nomor resi di halaman *Pesanan Saya*. |
| 4 | Parafrase | *"Barang yang datang pecah dan penyok, gimana cara komplainnya?"* | FAQ #16 | **Relevan.** Makna *pecah/penyok* berhasil dipetakan ke *kondisi rusak* (foto/video maksimal 2x24 jam). |
| 5 | Sinonim / Kasual | *"Bisa bayar patungan pakai dua metode pembayaran berbeda sekaligus nggak?"* | FAQ #22 | **Relevan.** Istilah *bayar patungan* dipetakan ke *split payment* (belum didukung sistem). |
| 6 | Out-of-Scope | *"Apakah bisa bayar menggunakan cryptocurrency seperti Bitcoin?"* | Tidak ada | **Terkendali.** LLM tidak berhalusinasi dan menyarankan menghubungi Customer Service. |
| 7 | Out-of-Scope | *"Bagaimana cara mendaftar menjadi kurir atau mitra pengiriman?"* | Tidak ada | **Terkendali.** LLM menolak sopan karena kebijakan mitra kurir tidak tersedia di FAQ. |

---

## 5. Keterbatasan Sistem & Pengembangan Lanjutan

1. **Belum Menggunakan Hybrid Search:** Pencarian semantik murni unggul untuk sinonim/parafrase, namun kurang optimal jika pengguna mencari kode voucher, kode error, atau istilah spesifik yang membutuhkan pencocokan leksikal (*BM25*).
2. **Always-Return pada FAISS `IndexFlatL2`:** Secara default FAISS selalu mengembalikan `top_k` tetangga terdekat meskipun query sama sekali tidak relevan. Prototype ini mengatasinya dengan *distance threshold* dan instruksi *prompt guardrail*, tetapi penentuan ambang batas optimal membutuhkan kalibrasi lebih lanjut.
3. **Belum Mendukung Multi-Turn Conversation & Reranking:** Sistem belum menyimpan konteks percakapan lanjutan (*follow-up questions*) dan belum menerapkan tahap *cross-encoder reranker* sebelum menyusun context LLM.

---

## 6. Cara Menjalankan Project

### A. Persiapan Environment
1. Clone atau masuk ke direktori project:
   ```bash
   cd semantic-search-assignment
   ```
2. Buat virtual environment dan instal dependensi:
   ```bash
   python -m venv .venv
   source .venv/bin/activate        # Linux / macOS
   # .venv\Scripts\activate       # Windows

   pip install -r requirements.txt
   ```
3. Atur API Key Gemini:
   ```bash
   cp .env.example .env
   # Edit file .env dan masukkan GEMINI_API_KEY Anda
   ```

### B. Menjalankan via Jupyter Notebook (Direkomendasikan)
1. Jalankan Jupyter Notebook / JupyterLab:
   ```bash
   jupyter notebook notebook/starter_notebook_semantic_search.ipynb
   ```
2. Jalankan seluruh cell secara berurutan dari atas ke bawah (**Run All**).