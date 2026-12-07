# DSP-PSD-Foyager1

Tugas Akhir Mata Kuliah Pengolahan Sinyal Digital (DSP): perhitungan *Power Spectral Density* (PSD) melalui fungsi autokorelasi (teorema Wiener-Khinchin dan metode Blackman-Tukey dengan jendela lag Parzen) serta penerapannya pada rekonstruksi citra *Voyager Golden Record*.

**Penyusun:** Sandy Fauzi Amrulloh (NPM 140310240054)  
**Program Studi:** Fisika, FMIPA Universitas Padjadjaran

## Isi Repositori

- `140310240054_Sandy_Fauzi_Amrulloh_PSD_Autokorelasi_Voyager.ipynb` — notebook Python lengkap (validasi sinyal sintetis, autokorelasi & PSD 1D, variasi lag, perbandingan kanal RGB, dan rekonstruksi citra).
- `140310240054_Sandy_Fauzi_Amrulloh_PSD_Autokorelasi_Voyager.pdf` — laporan tugas akhir dalam format PDF.
- `Voyager_Golden_Record/` — empat potongan berkas audio WAV 384 kHz *lossless* dari arsip digitalisasi pita master *Voyager Golden Record*:
  - `voyager_01_calibration_circle_384kHz.wav` (Monokrom)
  - `voyager_08_solar_spectrum_RGB_384kHz.wav` (RGB)
  - `voyager_12_earth_RGB_384kHz.wav` (RGB)
  - `voyager_112_astronaut_ed_white_RGB_384kHz.wav` (RGB)
