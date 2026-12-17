GEOMANGROVE STUDIO

Cara menjalankan secara lokal:
1. Ekstrak folder project.
2. Buka terminal pada folder GeoMangrove_Studio.
3. Install dependensi: pip install -r requirements.txt
4. Jalankan: streamlit run app.py
5. Browser akan membuka alamat lokal Streamlit.

Deploy melalui GitHub + Streamlit Community Cloud:
1. Upload app.py dan requirements.txt ke repository GitHub.
2. Buat aplikasi baru pada Streamlit Community Cloud.
3. Pilih repository, branch, dan file utama app.py.
4. Deploy.

Catatan:
- Koneksi internet diperlukan saat pertama kali untuk mengunduh checkpoint MobileSAM.
- Model MobileSAM tetap diatribusikan ke repositori resmi ChaoningZhang/MobileSAM.
- Validitas luas bergantung pada GSD yang benar.
- Evaluasi IoU/Dice memerlukan Ground Truth yang benar-benar sejajar secara spasial dengan citra.
