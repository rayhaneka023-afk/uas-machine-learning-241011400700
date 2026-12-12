- **Nama** : Rayhan eka putra
- **NIM** : 241011400700
- **Kelas** : (Reg B / Reg C)
- **RANDOM_STATE** : 100 (dua digit terakhir NIM = 00)

Seluruh algoritma (StandardScaler, KMeans, silhouette score, PCA, GridWorld, Q-Learning) ditulis sendiri dengan NumPy. Library lain hanya `pandas` dan `matplotlib`; scikit-learn dipakai hanya pada bagian Bonus. Notebook lengkap: [`tugas_UAS.ipynb`](tugas_UAS.ipynb).

## Bagian A: K-Means pada data pelanggan kedai kopi (120 data)

- **K terpilih = 4** (elbow jelas di K=4; silhouette tertinggi 0,6325).
- Inisialisasi acak berpengaruh: 9 dari 10 `random_state` menghasilkan inertia 23,69, satu (`random_state=108`) terjebak minimum lokal dengan inertia 45,79. `kmeans_best` (10 inisialisasi) mengatasinya.
- Segmen: pelanggan reguler menengah (31), pelanggan royal/belanja besar (24), pelanggan kasual/jarang datang (30), pelanggan harian hemat (35).
- Pelanggan baru P1-P5 diprediksi ke segmen yang sesuai; P5 paling meragukan (berada di perbatasan segmen royal dan reguler).

## Bagian B: PCA + K-Means pada data smartphone (120 data, 7 fitur)

- Explained variance: PC1 44,52%, PC2 34,43%; **2 komponen = 78,95%**, 3 komponen = 85,81% (minimal 80% dicapai pada 3 komponen).
- PC1 = tingkat spesifikasi/harga; PC2 = ukuran fisik dan baterai.
- **K terpilih = 4** pada ruang PCA, silhouette 0,7091.
- Dibanding K-Means pada 7 fitur: hanya 3 dari 120 HP (2,5%) yang dikelompokkan berbeda.
- Segmen: Entry-level (30), Mid-range kamera ringkas (33), Gaming / baterai jumbo (30), Flagship (27).
- Data baru harus melewati urutan scaling, PCA, lalu K-Means yang sudah dilatih.

## Bagian C: Q-Learning pada labirin 7 x 9 dengan lumpur

- Random agent (1000 episode): 5,4% mencapai goal, 92,7% jatuh ke lubang, rata-rata reward -53,61.
- Q-Learning (alpha 0,1; gamma 0,9; epsilon 1,0 -> 0,05; 500 episode): rata-rata reward 50 episode terakhir **+5,16** (50 episode pertama -43,68); hampir selalu mencapai goal mulai episode 151-200.
- **Jalur yang dipelajari (reward lumpur -10)**: (0,0) -> (1,0) -> (2,0) -> (2,1) -> (2,2) -> (3,2) -> (4,2) -> (4,1) -> (4,0) -> (5,0) -> (6,0); 10 langkah, total reward 11, **tidak melewati lumpur**.
- Eksperimen reward lumpur: -1 dan -2 -> lewat lumpur; -5 dan -10 -> jalur memutar; total reward kedua jalur sama pada -3.
- Hyperparameter: `alpha=0.01` gagal belajar dalam 500 episode; `epsilon_decay=0.999` membuat training banyak jatuh ke lubang, tetapi policy akhir tetap benar.

## Bagian D dan Bonus

- Jawaban konsep (supervised/unsupervised/RL, inertia vs silhouette, kehilangan informasi PCA, eksplorasi vs eksploitasi, reward +1 per langkah) ada di notebook.
- Bonus: hasil implementasi sendiri identik dengan scikit-learn untuk scaler, K-Means kopi, dan PCA; K-Means di ruang PCA berbeda tipis (inertia 57,9853 vs 57,9624; 1 data berbeda) karena perbedaan inisialisasi.

## Isi repositori

`README.md`, `tugas_UAS.ipynb`, `Kopi_Data.csv`, `Smartphone_Data.csv`, `Maze_Map.csv`
