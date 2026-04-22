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

Untuk membuat chatbot menggunakan LLM, kita memerlukan API Key yang akan digunakan untuk mengakses model LLM. Pada modul ini, kita akan menggunakan **Google Gemini** sebagai LLM yang akan digunakan. Berikut adalah langkah-langkah untuk mendapatkan API Key Gemini:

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
            model="gemini-3.1-flash-lite-preview",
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
