# GPT-2 Text Generator

Python class untuk melakukan text generation menggunakan model GPT-2 dari Hugging Face Transformers dengan berbagai mode generation.

## 📋 Deskripsi

`GPT2TextGenerator` adalah wrapper class yang mempermudah penggunaan model GPT-2 untuk generate teks. Class ini mendukung berbagai teknik generation seperti beam search, sampling, dan controlled generation dengan parameter yang dapat disesuaikan.

## 🚀 Fitur

- **Multiple Variations**: Generate beberapa variasi teks dari satu prompt
- **Creative Generation**: Mode sampling untuk output yang lebih kreatif dan beragam
- **Controlled Generation**: Mode beam search untuk output yang lebih konsisten dan terkontrol
- **Customizable Parameters**: Kontrol penuh terhadap temperature, top-k, top-p, dan parameter lainnya

## 📦 Requirements

```bash
pip install tensorflow transformers
```

**Dependencies:**
- `tensorflow` - Backend untuk model
- `transformers` - Library Hugging Face untuk GPT-2
- `time` - Untuk tracking waktu generation

## 💻 Instalasi

1. Clone atau download code
2. Install dependencies:
```bash
pip install tensorflow transformers
```

3. Pastikan koneksi internet stabil untuk download model (ukuran model gpt2-large: ~3.25GB)

## 🎯 Penggunaan

### Basic Usage

```python
from gpt2_generator import GPT2TextGenerator

# Inisialisasi generator
generator = GPT2TextGenerator("gpt2-large")

# Generate teks
results = generator.generate_text(
    prompt="Weekend Getaway",
    max_length=100,
    num_return_sequences=3
)
```

### Mode Generation

#### 1. Multiple Variations (Beam Search)

Generate beberapa variasi teks dengan beam search untuk hasil yang berkualitas:

```python
generator.generate_text(
    prompt="Weekend Getaway",
    max_length=100,
    num_return_sequences=3,
    num_beams=5,
    temperature=0.8
)
```

#### 2. Creative Generation (Sampling)

Mode sampling untuk output yang lebih kreatif dan eksploratif:

```python
generator.generate_creative(
    prompt="The future of artificial intelligence",
    max_length=120
)
```

#### 3. Controlled Generation

Mode terkontrol dengan beam search untuk output yang lebih konsisten:

```python
generator.generate_controlled(
    prompt="How to stay productive while working from home",
    max_length=130
)
```

## ⚙️ Parameter

### `generate_text()` Parameters

| Parameter | Default | Deskripsi |
|-----------|---------|-----------|
| `prompt` | - | Teks awal untuk generation |
| `max_length` | 150 | Panjang maksimal output (dalam tokens) |
| `num_return_sequences` | 3 | Jumlah variasi output yang dihasilkan |
| `num_beams` | 5 | Jumlah beam untuk beam search |
| `temperature` | 0.8 | Kreativitas (0.1-1.0, lebih tinggi = lebih kreatif) |
| `top_k` | 50 | Top-K sampling parameter |
| `top_p` | 0.95 | Nucleus sampling parameter |
| `no_repeat_ngram_size` | 2 | Hindari pengulangan n-gram |

## 📊 Performance

Berdasarkan testing dengan Google Colab:

- **Model**: GPT-2 Large (3.25GB)
- **Download Time**: ~46 detik
- **Generation Time**: 
  - 3 variations: ~224 detik
  - 1 creative text: ~5 detik
  - 1 controlled text: ~2 detik
  - 2 blog variations: ~284 detik

*Note: Waktu bervariasi tergantung hardware dan panjang output*

## 📝 Contoh Output

### Input Prompt
```
"Weekend Getaway"
```

### Output
```
Weekend Getaway

The weekend getaway is a great way to get away from the hustle and bustle 
of everyday life. It's a chance to relax, unwind, and enjoy the company of 
your friends and family. You'll have the opportunity to spend time with your 
family and friends, as well as meet new people. The best part is that you'll 
be able to take advantage of all the fun activities that the weekend has to offer.
```

## ⚠️ Catatan Penting

1. **Model Size**: GPT-2 Large berukuran ~3.25GB, pastikan koneksi internet dan storage cukup
2. **First Run**: Download model akan dilakukan otomatis pada run pertama
3. **Memory**: Pastikan RAM/VRAM cukup untuk load model (minimum 8GB recommended)
4. **Deprecation Warning**: TensorFlow classes untuk Transformers akan dihapus di v5, pertimbangkan migrasi ke PyTorch

## 🔧 Troubleshooting

### Model Download Gagal
- Pastikan koneksi internet stabil
- Gunakan Hugging Face token jika diperlukan (untuk private models)

### Out of Memory
- Gunakan model yang lebih kecil: `gpt2`, `gpt2-medium`
- Kurangi `max_length` dan `num_return_sequences`
- Gunakan GPU dengan VRAM lebih besar

### Output Kosong
- Beberapa variasi mungkin kosong (Variation 2 & 3 dalam contoh)
- Coba adjust `temperature` dan `num_beams`
- Gunakan prompt yang lebih deskriptif

## 📚 Model Options

Tersedia beberapa ukuran model GPT-2:

- `gpt2` - 124M parameters (paling kecil, paling cepat)
- `gpt2-medium` - 355M parameters
- `gpt2-large` - 774M parameters (default)
- `gpt2-xl` - 1.5B parameters (paling besar, paling lambat)

Ganti parameter `model_name` saat inisialisasi:
```python
generator = GPT2TextGenerator("gpt2")  # Model kecil untuk testing
```

## 📄 License

Code ini menggunakan model dari Hugging Face yang tersedia secara public. Pastikan mematuhi license dari model yang digunakan.

## 🤝 Contributing

Feel free untuk membuat pull request atau melaporkan issues.

## 📮 Contact

Untuk pertanyaan atau feedback, silakan buat issue di repository ini.

---

**Happy Generating! 🎉**