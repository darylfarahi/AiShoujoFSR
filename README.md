# AI Shoujo FSR

Plugin BepInEx 5 (Mono) untuk AI Shoujo: render 3D di resolusi lebih rendah, lalu di-upscale dengan AMD FSR 1.0.

> **Status: eksperimental, belum dites di game.**

## Fitur
- Mode: Off, UltraQuality (1.3x), Quality (1.5x), Balanced (1.7x), Performance (2.0x)
- Slider Sharpness (hanya berlaku jika FSR aktif)
- Pengaturan lewat ConfigurationManager (F1)

Tanpa `fsr1.unity3d`, plugin memakai upscale bilinear biasa (**bukan FSR**).

## Kebutuhan
- AI Shoujo (Unity 2018.2.21f1)
- BepInEx 5.4.x
- BepInEx ConfigurationManager

## Build
1. **Shader:** buat project 3D di Unity 2018.2.21f1, salin isi `UnityBundle/Assets` ke `Assets`, lalu klik **Tools > Build FSR Bundle**.
2. **Plugin:** di folder `Plugin`, jalankan `dotnet build -c Release`.
   Lokasi game lain: tambahkan `-p:GamePath="D:\...\AI-Shoujo"`.

## Pasang
Salin `AiShoujoFSR.dll` dan `fsr1.unity3d` ke `BepInEx/plugins/AiShoujoFSR/`.
Jika berhasil, `LogOutput.log` menampilkan `FSR 1.0 aktif.`

## Rencana
- Menu di setting bawaan game
- XeSS (DirectX 11: hanya GPU Intel Arc)

## Kredit
FSR 1.0 (`ffx_a.h`, `ffx_fsr1.h`) oleh AMD, lisensi MIT: `UnityBundle/Assets/FSR-license.txt`.
