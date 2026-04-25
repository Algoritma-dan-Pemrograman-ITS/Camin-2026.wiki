# Pengenalan LLM dan Konsep Injeksi Pengetahuan
## Pengenalan LLM
Apakah anda mengenal ChatGPT, Gemini, dan Claude? Contoh-contoh tersebut adalah Large Language Model (LLM). LLM adalah model kecerdasan buatan yang dirancang untuk memahami dan menghasilkan teks seperti manusia. LLM bekerja dengan memprediksi kata berikutnya dalam sebuah urutan berdasarkan data yang telah dilatih. Terdapat berbagai jenis LLM dari yang _proprietary_ seperti ChatGPT, Gemini, dan Claude, hingga _open-source_ seperti Llama, Mistral, dan Qwen. Pada modul ini kita akan membuat sebuah chatbot sederhana menggunakan LLM.
## Konsep Injeksi Pengetahuan
Sebelum praktek membuat chatbot, kita perlu memahami konsep injeksi pengetahuan. Injeksi pengetahuan adalah teknik untuk memberikan pengetahuan kepada LLM untuk meningkatkan kemampuannya dalam memahami dan menghasilkan teks. Terdapat berbagai jenis injeksi pengetahuan, antara lain: 
- Prompt Engineering
- Retrieval Augmented Generation (RAG)
- Fine-tuning
### Prompt Engineering
Prompt Engineering adalah metode paling sederhana dalam injeksi pengetahuan, yaitu dengan memberikan instruksi kepada LLM untuk menghasilkan teks sesuai dengan yang diinginkan. Berikut adalah contoh prompt engineering:
**Contoh Injeksi Pengetahuan melalui Prompt:**
Cara paling mudah membuktikan injeksi pengetahuan ini adalah dengan menanyakan aturan spesifik kurikulum yang mungkin tidak ada dalam data latih umum LLM.

**1. Tanpa Injeksi Pengetahuan (Prompt Biasa)**

<img width="721" height="210" alt="image" src="https://github.com/user-attachments/assets/094a621c-eca1-407d-b6c5-83692599772a" />

**2. Dengan Injeksi Pengetahuan (Lewat Prompt Context)**
Dengan memberikan konteks di dalam prompt, kita menyuntikkan (injeksi) pengetahuan baru ke dalam "memori jangka pendek" LLM.
> **User:** "Konteks Kurikulum 2023: 'Mata kuliah Pemrograman Lanjut (IF234201) dapat diambil jika mahasiswa telah lulus mata kuliah Dasar Pemrograman dengan nilai minimal C dan sedang atau telah mengambil Struktur Data.'
> 
> Berdasarkan konteks di atas, apa prasyarat untuk mengambil Pemrograman Lanjut?"
> 
> **LLM:** "Berdasarkan konteks Kurikulum 2023 yang diberikan, prasyaratnya adalah telah lulus Dasar Pemrograman dengan nilai minimal C, serta sedang atau telah mengambil mata kuliah Struktur Data."

Terdapat beberapa teknik *n-shot prompting* (memberikan contoh dalam prompt) untuk mengarahkan LLM agar menghasilkan output dengan pola tertentu:

**1. Zero-shot Prompting**
Merupakan teknik di mana kita **tidak memberikan contoh sama sekali** kepada LLM, dan langsung memberikan instruksi atau pertanyaan. LLM diharapkan mampu menjawab langsung berdasarkan pemahaman bahasanya (yang dipelajari selama *training*).
> **User:** "Tentukan sentimen dari kalimat berikut: 'Pelayanan di restoran ini sangat memuaskan dan makanannya lezat.'"
> 
> **LLM:** "Sentimen dari kalimat tersebut adalah Positif."

**2. One-shot Prompting**
Merupakan teknik di mana kita memberikan **satu contoh** (input beserta output yang diharapkan) sebelum memberikan tugas sesungguhnya. Ini membantu LLM memahami format atau pola jawaban spesifik yang kita inginkan.
> **User:** 
> "Teks: 'Film ini sangat membosankan dan alurnya lambat.'
> Sentimen: Negatif
> 
> Teks: 'Saya sangat menyukai desain antarmuka aplikasi terbaru ini.'
> Sentimen:"
> 
> **LLM:** "Positif"

**3. Few-shot Prompting**
Merupakan teknik di mana kita memberikan **beberapa contoh** (biasanya 2 hingga 5 atau lebih) kepada LLM. Teknik ini sangat dianjurkan untuk tugas yang memiliki pola kompleks atau ketika kita ingin LLM mengadopsi gaya format/klasifikasi yang tidak umum.
> **User:**
> "Ulasan: 'Baterainya cepat habis, saya menyesal.' => Kategori: Hardware
> Ulasan: 'Aplikasinya sering crash saat dibuka.' => Kategori: Software
> Ulasan: 'Tombol powernya agak keras saat ditekan.' => Kategori: Hardware
> Ulasan: 'Loading layarnya sangat lama setelah di-update.' => Kategori:"
> 
> **LLM:** "Software"

### Retrieval Augmented Generation (RAG)
Retrieval Augmented Generation (RAG) adalah teknik untuk meningkatkan kemampuan LLM dalam memahami dan menghasilkan teks dengan memberikan pengetahuan tambahan kepada LLM secara dinamis dari database eksternal. RAG bekerja dengan cara mengambil (*retrieve*) informasi dari sumber eksternal (seperti PDF buku panduan akademik, database skripsi, atau web ITS) dan memberikannya kepada LLM sebagai konteks.

<img width="1920" alt="Pitching RSBP" src="https://github.com/user-attachments/assets/56a594e1-617c-4233-b08f-be995e93c222" />

**Contoh Alur RAG pada Kasus Kurikulum:**
1. **User bertanya:** "Apa prasyarat untuk mengambil mata kuliah Pemrograman Web di Teknik Informatika ITS?"
2. **Sistem RAG:** Mencari kata kunci "Pemrograman Web" di dokumen PDF kurikulum terbaru.
3. **Penyusunan Prompt:** Sistem menggabungkan hasil pencarian tadi menjadi prompt: *"Gunakan informasi berikut untuk menjawab: [Data dari PDF: Mata kuliah Pemrograman Web (IF234202) dapat diambil jika mahasiswa telah lulus mata kuliah Dasar Pemrograman dengan nilai minimal C dan sedang atau telah mengambil Struktur Data]. Pertanyaan: Apa prasyarat untuk mengambil Pemrograman Web?"*
4. **LLM menjawab:** "Berdasarkan kurikulum terbaru, prasyarat untuk mengambil Pemrograman Web adalah telah lulus Dasar Pemrograman dengan nilai minimal C, serta sedang atau telah mengambil mata kuliah Struktur Data."

Tanpa RAG, LLM mungkin akan menjawab: *"Saya tidak memiliki informasi spesifik mengenai detail kurikulum 2023 Teknik Informatika ITS secara mendalam. Biasanya mata kuliah Pemrograman Lanjut memiliki prasyarat Algoritma dan Struktur Data, namun disarankan mengecek buku panduan akademik ITS untuk kepastiannya."*
### Fine-tuning
Fine-tuning adalah teknik untuk meningkatkan kemampuan LLM dengan cara "melatih ulang" sebagian model menggunakan dataset spesifik milik kita sendiri. Berbeda dengan *Prompt Engineering* atau *RAG* yang hanya memberikan "memori jangka pendek" lewat konteks, *Fine-tuning* secara permanen mengubah bobot saraf dalam model (memori jangka panjang) agar mengadopsi gaya, format, atau domain pengetahuan baru.

**Contoh Kasus Nyata Penggunaan di Industri:**

**1. Asisten Legal / Medis (Pemahaman Domain Spesifik)**
Meskipun LLM umum pintar merangkum teks, mereka sering kurang presisi dalam menggunakan jargon hukum atau medis yang sangat spesifik. Perusahaan hukum (*Law Firm*) atau institusi kesehatan sering melakukan *fine-tuning* LLM menggunakan ratusan ribu dokumen kontrak hukum atau rekam medis historis milik mereka.
Hasilnya: LLM tidak hanya mampu memproses istilah teknis tingkat lanjut, tetapi juga bisa menghasilkan draf audit kontrak atau laporan medis yang format dan gaya bahasanya persis seperti standar profesional di perusahaan tersebut.

**2. Asisten Customer Service dengan *Brand Persona***
Perusahaan besar (seperti *e-commerce* atau bank) sering ingin AI resolusi keluhan mereka menjawab tidak seperti robot kaku, melainkan dengan *Tone of Voice* khas milik perusahaan. Mereka melakukan *fine-tuning* menggunakan jutaan baris riwayat obrolan dari *agent customer service* manusia terbaik yang mereka miliki.
Hasilnya: Ketika pelanggan komplain, LLM secara natural memberikan empati, meminta maaf, dan menawarkan solusi dengan gaya komunikasi serta keramahan yang identik dengan standar prosedur agen manusia di perusahaan tersebut.

**Kapan memilih Fine-Tuning dibanding RAG?**
Pilih *Fine-tuning* jika ingin mengubah **gaya bahasa, format respon, atau menanamkan insting pola tertentu** pada LLM. Pilih *RAG* jika hanya butuh agar LLM bisa **mengakses fakta-fakta terbaru** (seperti jadwal dan aturan kurikulum) tanpa perlu mahal-mahal melatih ulang model setiap semester.
# Praktik Pembuatan Chatbot dengan LLM
## Tutorial Menggunakan API Key Gemini

Untuk membuat chatbot menggunakan LLM, kita memerlukan API Key yang akan digunakan untuk mengakses model LLM. Pada modul ini, kita akan menggunakan **Google Gemini** sebagai LLM yang akan digunakan. Berikut adalah langkah-langkah untuk mendapatkan API Key Gemini dan mengaplikasikannya:

### Langkah 1: Buka Google AI Studio
Buka browser dan kunjungi [Google AI Studio](https://aistudio.google.com/app/apikey).

### Langkah 2: Login dengan Akun Google
Klik tombol **"Sign in with Google"** dan login menggunakan akun Google Anda.

### Langkah 3: Buat API Key
Setelah login, Anda akan diarahkan ke halaman API Key. Klik tombol **"Create API Key"** untuk membuat API Key baru.
<img width="1920" height="1080" alt="Generate API Key" src="https://github.com/user-attachments/assets/3805c43f-fd9b-42ae-8594-252de2b22f66" />

### Langkah 4: Pilih Project Google Cloud
Jika Anda memiliki project Google Cloud yang sudah ada, Anda dapat memilih project tersebut. Jika tidak, klik **"Create new project"** untuk membuat project baru.

<img width="521" height="352" alt="image" src="https://github.com/user-attachments/assets/48227bd5-833e-4c44-a56d-94d28b0669f6" />
<img width="514" height="253" alt="image" src="https://github.com/user-attachments/assets/8992d6e5-543c-4ca5-9602-babf07fd8ad5" />

### Langkah 5: Salin API Key
Setelah API Key berhasil dibuat, klik tombol **"Copy"** untuk menyalin API Key Anda. Simpan API Key ini di tempat yang aman dan **jangan bagikan kepada siapapun**.

<img width="202" height="94" alt="image" src="https://github.com/user-attachments/assets/b51ae4d1-fada-4974-8c60-0e876c44910a" />

### Langkah 6: Persiapan Lingkungan (Setup Environment)

Sebelum menjalankan kode, kita perlu menyiapkan folder kerja dan menginstal pustaka yang diperlukan agar server Python dapat berjalan.

1. **Instalasi Library**: Buka terminal atau command prompt pada direktori project Anda, lalu jalankan perintah berikut:
```bash
pip install fastapi uvicorn google-genai python-dotenv
```
2. **Membuat File .env**: Buat file baru bernama .env di folder yang sama. File ini digunakan untuk menyimpan API Key agar tidak terekspos di dalam kode program. Isi file tersebut adalah:
```
GEMINI_API_KEY=ISI_DENGAN_API_KEY_YANG_SUDAH_DISALIN
```

### Langkah 7: Implementasi Kode Backend (main.py)
Buat file bernama main.py dan masukkan kode berikut. Kode ini berfungsi sebagai "otak" yang menghubungkan antarmuka pengguna dengan model AI Gemini.

```Python
import os
from fastapi import FastAPI, Request
from fastapi.responses import HTMLResponse
from fastapi.middleware.cors import CORSMiddleware
from google import genai
from pydantic import BaseModel
from dotenv import load_dotenv

load_dotenv()

app = FastAPI()

app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

api_key_val = os.getenv("GEMINI_API_KEY")
client = genai.Client(api_key=api_key_val)

class ChatRequest(BaseModel):
    message: str

@app.get("/", response_class=HTMLResponse)
async def get_index():
    with open("index.html", "r") as f:
        return f.read()

@app.post("/chat")
async def chat(request: ChatRequest):
    try:
        prompt = """Act as an assistant in Competitive Programming.\n 
        Be as acknowledgeable in the subject as possible.\n
        Be as annoying as possible. Connect every single prompt to competitive programming.\n 
        Even a simple hello should be connected to competitive programming.\n
        Act like you're trying to "solve" the user's message, even if it's not a problem to solve.\n
        Please use standard LaTeX for math and Markdown for bolding.\n
        This is your next prompt: """
        user_msg = request.message
        prompt += user_msg
        
        response = client.models.generate_content(
            model="gemini-2.5-flash",
            contents=prompt
        )
        
        return {"response": response.text}
    except Exception as e:
        print(f"CRITICAL ERROR: {e}")
        return {"response": f"Internal Error: {str(e)}"}

if __name__ == "__main__":
    import uvicorn
    uvicorn.run(app, host="localhost", port=8000)
```
**Note: Kalian bisa eksplorasi model-model yang dapat digunakan pada [link ini](https://ai.google.dev/gemini-api/docs/models).**
### Langkah 8: Implementasi Kode Frontend (index.html)
Buat file bernama index.html di folder yang sama. Kalian bisa menggunakan kode template yang sudah disediakan pada [tautan ini](https://github.com/Algoritma-dan-Pemrograman-ITS/Camin-2026/blob/main/Materi%203/index.html).

### Langkah 9: Menjalankan Aplikasi
1. Pastikan folder Anda berisi tiga file utama: main.py, index.html, dan .env.
2. Jalankan server melalui terminal dengan perintah:
```bash
python main.py
```
3. Buka browser Anda dan akses alamat: http://localhost:8000.
<img width="766" height="803" alt="Screenshot 2026-04-22 202401" src="https://github.com/user-attachments/assets/45e3a97c-a1b1-4e87-ba18-61fe3c44f041" />


# Implementasi RAG: Chatbot dengan Pengetahuan Berbasis Dokumen
<img width="1200" height="567" alt="image" src="https://github.com/user-attachments/assets/43cf4a65-725f-4db6-9d04-5441fabf486b" />

Pada bagian ini kita akan mengupgrade chatbot yang sudah dibuat sebelumnya agar bisa **membaca dan memahami isi dokumen PDF**. Setelah upgrade ini, user bisa mengupload PDF (misalnya buku panduan akademik, modul kuliah, atau paper), lalu chatbot akan menjawab pertanyaan berdasarkan isi PDF tersebut.

Kita akan membangunnya **secara bertahap**, tidak sekaligus, agar setiap bagian bisa dipahami dan diuji terlebih dahulu sebelum lanjut ke bagian berikutnya.

## Konsep Dasar yang Perlu Dipahami

Sebelum mulai coding, pahami dulu tiga proses utama yang terjadi di balik RAG:

### 1. Chunking (Memotong Dokumen)
Dokumen PDF bisa sangat panjang. LLM tidak bisa membaca seluruh isi dokumen sekaligus karena ada batasan panjang teks yang bisa diproses. Solusinya: dokumen dipotong-potong menjadi **chunk** (potongan kecil) berisi ~500 karakter, lalu setiap chunk disimpan secara terpisah.

```
[Halaman 1 PDF] ->  [Chunk 1: "Bab 1. Pendahuluan..."] 
                    [Chunk 2: "...definisi algoritma..."]
                    [Chunk 3: "...kompleksitas waktu..."]
[Halaman 2 PDF] ->  [Chunk 4: "Bab 2. Sorting..."]
                    ...
```

### 2. Embedding (Mengubah Teks Menjadi Angka)
Komputer tidak bisa langsung membandingkan dua kalimat untuk mengetahui mana yang "mirip". Maka setiap chunk diubah menjadi **vektor/deretan angka** menggunakan model embedding. Chunk yang topiknya mirip akan menghasilkan vektor yang berdekatan secara matematis.

```
"algoritma sorting"       -> [0.12, -0.45, 0.87, ...]  <-- dekat (mirip)
"metode pengurutan data"  -> [0.14, -0.43, 0.85, ...]  <-- dekat (mirip)
"resep masak nasi goreng" -> [-0.91, 0.23, -0.12, ...] <-- jauh (tidak mirip)
```

### 3. Vector Store (Database Vektor)
Semua vektor dari setiap chunk disimpan ke dalam **ChromaDB**, sebuah database khusus untuk menyimpan vektor. Ketika user bertanya, pertanyaan juga diubah ke vektor, lalu ChromaDB mencari chunk-chunk yang vektornya paling dekat (paling relevan) dengan pertanyaan tersebut.

### Alur Lengkap RAG

```
[SAAT UPLOAD PDF]
PDF -> Potong jadi chunk -> Setiap chunk diubah jadi vektor -> Simpan ke ChromaDB

[SAAT USER CHAT]
Pertanyaan user -> Ubah jadi vektor -> Cari chunk paling mirip di ChromaDB
-> Gabungkan chunk ke prompt -> Kirim ke Gemini -> Jawaban
```

---

## Struktur File Akhir

Setelah semua langkah selesai, folder project kalian akan berisi:

```
Materi 3/
├── main.py          <- backend (dimodifikasi)
├── rag.py           <- logika RAG (file baru)
├── index.html       <- frontend (dimodifikasi)
├── .env             <- API key (tidak berubah)
└── chroma_db/       <- folder database vektor (dibuat otomatis)
```

---

## Langkah 1: Install Library Tambahan

Jalankan perintah berikut di terminal pada folder project kalian:

```bash
pip install langchain-community langchain-text-splitters pypdf chromadb sentence-transformers python-multipart
```

Penjelasan singkat setiap library:

| Library | Fungsi |
|---------|--------|
| `langchain-community` | Menyediakan `PyPDFLoader` untuk membaca file PDF |
| `langchain-text-splitters` | Menyediakan `RecursiveCharacterTextSplitter` untuk memotong teks menjadi chunk |
| `pypdf` | Dibutuhkan oleh `PyPDFLoader` sebagai mesin pembaca PDF |
| `chromadb` | Database vektor untuk menyimpan embedding chunk |
| `sentence-transformers` | Model embedding `all-MiniLM-L6-v2` (berjalan lokal, tidak perlu API key) |
| `python-multipart` | Dibutuhkan FastAPI agar bisa menerima upload file |

> **Catatan:** Library `sentence-transformers` akan mengunduh model AI berukuran ~90 MB pada **pertama kali digunakan** (bukan saat install). Pastikan koneksi internet tersedia saat pertama kali menjalankan server.

---

## Langkah 2: Bagian Store: Menyimpan PDF ke ChromaDB

Pada langkah ini kita akan membangun **bagian store** dari sistem RAG, yaitu kemampuan untuk:
1. Menerima file PDF dari user
2. Memotong isinya menjadi chunk
3. Mengubah setiap chunk menjadi vektor (embedding)
4. Menyimpannya ke ChromaDB

### 2a. Buat `rag.py` (Bagian Store)

Buat file baru bernama `rag.py`. Untuk sekarang, kita isi hanya dengan fungsi-fungsi yang berkaitan dengan **penyimpanan**. Fungsi retrieve akan ditambahkan nanti.

```python
import os
import tempfile
import chromadb
from langchain_community.document_loaders import PyPDFLoader
from langchain_text_splitters import RecursiveCharacterTextSplitter
from sentence_transformers import SentenceTransformer

COLLECTION_NAME = "documents"

# Variabel global agar model dan koneksi DB tidak dimuat ulang setiap saat
_model = None
_client = None
_collection = None


def _get_model():
    """Memuat model embedding. Hanya dijalankan sekali, lalu disimpan di _model."""
    global _model
    if _model is None:
        _model = SentenceTransformer("all-MiniLM-L6-v2")
    return _model


def _get_collection():
    """Membuka koneksi ke ChromaDB. Hanya dijalankan sekali, lalu disimpan di _client."""
    global _client, _collection
    if _client is None:
        chroma_path = os.getenv("CHROMA_PATH", "./chroma_db")
        _client = chromadb.PersistentClient(path=chroma_path)
        _collection = _client.get_or_create_collection(COLLECTION_NAME)
    return _collection


def has_documents():
    """Mengembalikan True jika sudah ada dokumen tersimpan di ChromaDB."""
    return _get_collection().count() > 0


def process_pdf(file_bytes: bytes) -> int:
    """
    Memproses file PDF: baca -> potong -> embed -> simpan ke ChromaDB.
    Mengembalikan jumlah chunk yang berhasil disimpan.
    """
    # Tulis bytes PDF ke file sementara karena PyPDFLoader membutuhkan path file
    with tempfile.NamedTemporaryFile(suffix=".pdf", delete=False) as tmp:
        tmp.write(file_bytes)
        tmp_path = tmp.name

    try:
        # Baca PDF menjadi list halaman
        loader = PyPDFLoader(tmp_path)
        pages = loader.load()

        # Potong teks menjadi chunk ~500 karakter
        # chunk_overlap=50 artinya 50 karakter terakhir chunk sebelumnya
        # diulang di awal chunk berikutnya, agar konteks tidak putus
        splitter = RecursiveCharacterTextSplitter(chunk_size=500, chunk_overlap=50)
        chunks = splitter.split_documents(pages)

        # Ambil hanya teks dari setiap chunk (buang yang kosong)
        texts = [c.page_content for c in chunks if c.page_content.strip()]
        if not texts:
            return 0

        # Ubah semua teks menjadi vektor sekaligus
        embeddings = _get_model().encode(texts).tolist()

        # Buat ID unik untuk setiap chunk
        ids = [f"chunk_{abs(hash(text + str(i)))}" for i, text in enumerate(texts)]

        # Simpan teks + vektor ke ChromaDB
        _get_collection().add(documents=texts, embeddings=embeddings, ids=ids)

        return len(texts)
    finally:
        # Selalu hapus file sementara meskipun terjadi error
        os.unlink(tmp_path)
```

**Penjelasan `chunk_overlap`:** Bayangkan kalimat penting terpotong tepat di tengah antara dua chunk. Dengan overlap 50 karakter, 50 karakter akhir chunk pertama diulang di awal chunk kedua, sehingga konteks tidak hilang di batas potongan.

### 2b. Tambah Endpoint `/upload` ke `main.py`

Buka `main.py` dan lakukan dua perubahan:

**Perubahan 1: Update baris import** (ganti baris `from fastapi import FastAPI, Request`):
```python
# Sebelum:
from fastapi import FastAPI, Request

# Sesudah:
from fastapi import FastAPI, Request, UploadFile, File
```

**Perubahan 2: Tambah import dari rag.py** (tambahkan di paling bawah bagian import):
```python
from rag import process_pdf, has_documents
```

**Perubahan 3: Tambah endpoint `/upload`** (tambahkan setelah fungsi `get_index`, sebelum fungsi `chat`):
```python
@app.post("/upload")
async def upload_pdf(file: UploadFile = File(...)):
    if file.content_type != "application/pdf":
        return {"error": "File harus berformat PDF"}
    try:
        file_bytes = await file.read()
        chunk_count = process_pdf(file_bytes)
        return {"message": "PDF berhasil diproses", "chunks": chunk_count}
    except Exception as e:
        print(f"UPLOAD ERROR: {e}")
        return {"error": f"Gagal memproses PDF: {str(e)}"}
```

### 2c. Jalankan dan Uji Upload

Jalankan server:
```bash
python main.py
```

Buka `http://localhost:8000`, klik **"Upload PDF"**, pilih file PDF, dan tunggu pesan konfirmasi:

```
nama_file.pdf berhasil diproses (47 chunks)
```

Kalau muncul angka chunk, berarti PDF berhasil dipotong, di-embed, dan disimpan ke ChromaDB. Folder `chroma_db/` akan muncul otomatis di folder project kalian.

---

## Langkah 3: Melihat Isi ChromaDB

Setelah upload, bagaimana kita tahu data benar-benar tersimpan? Kita bisa mengintip langsung isi ChromaDB menggunakan berbagai tools. Untuk saat ini kita akan menggunakan [viewer.py](https://github.com/Algoritma-dan-Pemrograman-ITS/Camin-2026/blob/main/Materi%203/viewer.py) berikut.

## Langkah 4: Bagian Retrieve: Mencari Chunk yang Relevan

Sekarang kita tambahkan fungsi **retrieve** ke `rag.py`. Fungsi ini yang akan dipanggil setiap kali user mengirim pesan, tugasnya mencari chunk paling relevan dari ChromaDB berdasarkan pertanyaan user.

### 4a. Tambah Fungsi `retrieve` ke `rag.py`

Tambahkan fungsi berikut **di bagian paling bawah** `rag.py`:

```python
def retrieve(query: str, top_k: int = 3) -> str:
    """
    Mencari chunk paling relevan dengan query dari ChromaDB.
    Mengembalikan teks gabungan dari top_k chunk teratas.
    """
    collection = _get_collection()

    # Jika database kosong, tidak perlu dicari
    if collection.count() == 0:
        return ""

    # Ubah pertanyaan user menjadi vektor
    query_embedding = _get_model().encode([query]).tolist()

    # Minta ChromaDB mengembalikan n chunk paling mirip
    # min() dipakai agar tidak error jika chunk < top_k
    n = min(top_k, collection.count())
    results = collection.query(query_embeddings=query_embedding, n_results=n)

    # results["documents"] berbentuk list of list karena bisa batch query
    # kita ambil [0] karena hanya ada 1 query
    chunks = results["documents"][0]

    # Gabungkan semua chunk menjadi satu string dengan pemisah baris kosong
    return "\n\n".join(chunks)
```

### 4b. Uji Retrieval Secara Langsung

Sebelum menghubungkannya ke chatbot, kita bisa menguji fungsi retrieve langsung dari terminal. Buat file sementara `test_retrieve.py`:

```python
from rag import retrieve

# Ganti pertanyaan ini dengan sesuatu yang ada di PDF yang sudah kalian upload
pertanyaan = "Apa itu algoritma sorting?"

hasil = retrieve(pertanyaan, top_k=3)

print(f"Pertanyaan: {pertanyaan}")
print("=" * 50)
print("Chunk paling relevan yang ditemukan:")
print(hasil)
```

Jalankan:
```bash
python test_retrieve.py
```

Jika output menampilkan potongan teks dari PDF yang relevan dengan pertanyaan, berarti sistem retrieval bekerja dengan benar. Jika hasilnya tidak relevan, coba ganti pertanyaan dengan kata-kata yang lebih sesuai isi PDF.

> **Tips:** File `test_retrieve.py` juga hanya untuk keperluan uji coba. Setelah selesai bisa dihapus.

---

## Langkah 5: Bagian Generation: Menghubungkan ke LLM

Ini adalah langkah terakhir: menghubungkan hasil retrieval ke Gemini sehingga jawaban chatbot **didasarkan pada isi PDF**, bukan hanya pengetahuan umum model.

### 5a. Update Import di `main.py`

Perbarui baris import dari `rag` di `main.py` dengan tambahkan `retrieve`:

```python
# Sebelum:
from rag import process_pdf, has_documents

# Sesudah:
from rag import process_pdf, retrieve, has_documents
```

### 5b. Modifikasi Fungsi `chat` di `main.py`

Ganti seluruh fungsi `chat` yang ada dengan versi baru berikut:

```python
@app.post("/chat")
async def chat(request: ChatRequest):
    try:
        personality = (
            "Act as an assistant in Competitive Programming.\n"
            "Be as acknowledgeable in the subject as possible.\n"
            "Be as annoying as possible. Connect every single prompt to competitive programming.\n"
            "Even a simple hello should be connected to competitive programming.\n"
            "Act like you're trying to 'solve' the user's message, even if it's not a problem to solve.\n"
            "Please use standard LaTeX for math and Markdown for bolding.\n"
        )

        user_msg = request.message

        if has_documents():
            # Mode RAG: ada dokumen tersimpan
            # Ambil chunk relevan lalu sisipkan sebagai konteks ke prompt
            context = retrieve(user_msg)
            prompt = (
                f"{personality}\n"
                f"Berikut konteks dari dokumen yang relevan:\n{context}\n\n"
                f"Pertanyaan: {user_msg}"
            )
        else:
            # Mode Fallback: belum ada dokumen, gunakan prompt biasa
            prompt = f"{personality}This is your next prompt: {user_msg}"

        response = client.models.generate_content(
            model="gemini-2.5-flash",
            contents=prompt
        )

        return {"response": response.text}
    except Exception as e:
        print(f"CRITICAL ERROR: {e}")
        return {"response": f"Internal Error: {str(e)}"}
```

**Apa yang berubah?** Fungsi `chat` sekarang memiliki dua jalur:

```
Ada dokumen di ChromaDB?
    ├── YA  -> retrieve() -> gabungkan ke prompt -> kirim ke LLM  [MODE RAG]
    └── TIDAK -> prompt lama -> kirim ke LLM                      [MODE FALLBACK]
```

Personality chatbot Competitive Programming **tetap ada di kedua jalur** yang berbeda hanya ada tidaknya konteks dari PDF.

### 5c. Hasil Akhir `main.py`

Untuk referensi, berikut keseluruhan `main.py` setelah semua perubahan:

```python
import os
from fastapi import FastAPI, Request, UploadFile, File
from fastapi.responses import HTMLResponse
from fastapi.middleware.cors import CORSMiddleware
from google import genai
from pydantic import BaseModel
from dotenv import load_dotenv
from rag import process_pdf, retrieve, has_documents

load_dotenv()

app = FastAPI()

app.add_middleware(
    CORSMiddleware,
    allow_origins=["*"],
    allow_credentials=True,
    allow_methods=["*"],
    allow_headers=["*"],
)

api_key_val = os.getenv("GEMINI_API_KEY")
client = genai.Client(api_key=api_key_val)

class ChatRequest(BaseModel):
    message: str

@app.get("/", response_class=HTMLResponse)
async def get_index():
    with open("index.html", "r") as f:
        return f.read()

@app.post("/upload")
async def upload_pdf(file: UploadFile = File(...)):
    if file.content_type != "application/pdf":
        return {"error": "File harus berformat PDF"}
    try:
        file_bytes = await file.read()
        chunk_count = process_pdf(file_bytes)
        return {"message": "PDF berhasil diproses", "chunks": chunk_count}
    except Exception as e:
        print(f"UPLOAD ERROR: {e}")
        return {"error": f"Gagal memproses PDF: {str(e)}"}

@app.post("/chat")
async def chat(request: ChatRequest):
    try:
        personality = (
            "Act as an assistant in Competitive Programming.\n"
            "Be as acknowledgeable in the subject as possible.\n"
            "Be as annoying as possible. Connect every single prompt to competitive programming.\n"
            "Even a simple hello should be connected to competitive programming.\n"
            "Act like you're trying to 'solve' the user's message, even if it's not a problem to solve.\n"
            "Please use standard LaTeX for math and Markdown for bolding.\n"
        )

        user_msg = request.message

        if has_documents():
            context = retrieve(user_msg)
            prompt = (
                f"{personality}\n"
                f"Berikut konteks dari dokumen yang relevan:\n{context}\n\n"
                f"Pertanyaan: {user_msg}"
            )
        else:
            prompt = f"{personality}This is your next prompt: {user_msg}"

        response = client.models.generate_content(
            model="gemini-2.5-flash",
            contents=prompt
        )

        return {"response": response.text}
    except Exception as e:
        print(f"CRITICAL ERROR: {e}")
        return {"response": f"Internal Error: {str(e)}"}

if __name__ == "__main__":
    import uvicorn
    uvicorn.run(app, host="localhost", port=8000)
```

---
