<p align="center">
  <a href="https://sakuraceviri.com">
    <img src="https://sakuraceviri.com/og.png" alt="Sakura Çeviri" width="100%">
  </a>
</p>

# Sakura Çeviri · Türkçe Yamalar

Bu depo, [sakuraceviri.com](https://sakuraceviri.com) üzerinde yayımlanan Türkçe oyun yamalarının **indirme dosyalarını** barındırır.
Her yama ayrı bir sürüm (release) olarak yayımlanır; dosyalar doğrudan GitHub'dan, reklamsız iner.

> Kurulum adımları, uyumlu oyun sürümü ve yamanın içeriği için önce oyunun sitedeki sayfasına bak.

## 🌸 Yamalar

| Oyun | Yama sürümü | Uyumlu oyun sürümü | Boyut | İndir |
|---|---|---|---|---|
| **Moral Dilemma: The Interview** | 1.0 | Steam · Eylül 2026 | 148 MB | [Sayfası](https://sakuraceviri.com/oyun/moral-dilemma-the-interview) · [İndir](https://github.com/Sakura-Ceviri/yamalar/releases/tag/moral-dilemma-the-interview-v1.0) |

## 🛠️ Genel kurulum

1. Oyunu kapat.
2. İndirdiğin arşivi bir klasöre çıkar.
3. Arşivin içindeki **BENİ OKU.txt** dosyasını oku ve kurulum aracını (`KUR.bat`) çalıştır.
4. Kurulum aracı oyun klasörünü kendisi bulur; bulamazsa Steam'de oyuna sağ tıklayıp
   **Yönet › Yerel dosyalara göz at** ile açılan klasörün yolunu yapıştır.

**Kaldırmak için:** arşivdeki `KALDIR.bat` dosyasını çalıştır ya da Steam'de oyuna sağ tıklayıp
**Özellikler › Yüklü Dosyalar › Oyun dosyalarının bütünlüğünü doğrula** de.

## 🔐 Dosya doğrulama

Her sürümün notunda arşivin **SHA-256** özeti yazar. İndirdiğin dosyanın bozulmadığını PowerShell'de şöyle kontrol edebilirsin:

```powershell
Get-FileHash ".\Moral-Dilemma-The-Interview-Turkce-Yama-v1.0.zip" -Algorithm SHA256
```

Çıkan değer sürüm notundakiyle aynı olmalı. Yamaları yalnız bu depodan ya da sakuraceviri.com'dan indir.

## 💌 İstek ve hata bildirimi

- Türkçe görmek istediğin oyun: [sakuraceviri.com/istek](https://sakuraceviri.com/istek)
- Yama çalışmıyor ya da çeviride hata var: aynı sayfada **Güncelleme talebi** sekmesi

İletişim: gokhanakkayailetisim@gmail.com

## ⚖️ Haklar

Oyunlar ve oyunlara ait bütün içerik hak sahiplerine aittir; bu depo yalnız Türkçe çeviri yamalarını dağıtır.
Yamayı kullanmak için oyunun yasal bir kopyasına (Steam) sahip olman gerekir.
Çeviriler Sakura Çeviri'ye aittir; izin almadan başka sitelerde yeniden yayımlama. Bağlantı paylaşmak her zaman serbest. 🌸
