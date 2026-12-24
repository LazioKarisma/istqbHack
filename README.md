# istqbHack
Lazio karisma website to learning istqb hack

Langkah pertama: siapkan environment lokal dan hubungkan repo GitHub Anda ke komputer.

1. Pastikan tools terinstal

Git
Python 3.10+ (centang "Add Python to PATH" saat instalasi di Windows)

Cek dengan:

bash
git --version
python --version

2. Clone repo

bash
git clone https://github.com/LazioKarisma/istqbHack.git
cd istqbHack

3. Buat virtual environment

bash
python -m venv venv

Aktifkan:

Windows: venv\Scripts\activate
Mac/Linux: source venv/bin/activate

4. Tambahkan .gitignore agar folder venv tidak ikut ter-push:

bash
echo venv/ > .gitignore
echo site/ >> .gitignore

5. Install MkDocs Material (tema yang sama dengan contoh ISTQB Anda):

bash
pip install mkdocs-material
mkdocs --version

Jika mkdocs --version menampilkan versi, langkah pertama selesai.

Langkah berikutnya (preview):

Generate struktur awal dengan mkdocs new .
Atur mkdocs.yml (tema, navigasi, sesuai ISTQB Foundation v4.0)
Tulis konten Markdown per chapter di folder docs/
Preview lokal dengan mkdocs serve
Deploy ke GitHub Pages dengan GitHub Actions

Kirim hasil output mkdocs --version atau pesan error jika ada, lalu kita lanjut ke langkah 2.