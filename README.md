# TURAN FORGE

[English documentation](README.en.md) · [Sürümler](https://github.com/AlperenKALAYCI/TURAN-FORGE/releases) · [GitHub Issues](https://github.com/AlperenKALAYCI/TURAN-FORGE/issues)

**Windows’ta yerel yapay zekâ modeli eğitimi ve deney yönetimi.** TURAN FORGE, veri hazırlama, eğitim planı, donanım takibi ve değerlendirme adımlarını tek bir masaüstü arayüzünde toplar. TURAN FORGE uygulamanın, TURAN Coder ise ayrı model projesinin adıdır.

> **Dağıtım notu:** v2.0.0 bir kullanıcı arayüzü ve çalışma bileşenleri paketidir. Model projesi, ağırlıklar, tokenizer, veri setleri ve özel ayarlar dahil değildir. Paketi açmak tek başına eğitim başlatmak için yeterli değildir.

## İndir

| Paket | Ne zaman seçilmeli? |
| --- | --- |
| [Windows x64 kurulum EXE’si](https://github.com/AlperenKALAYCI/TURAN-FORGE/releases/download/v2.0.0/TURAN_FORGE_2_0_0_Windows_x64_Kurulum.exe) | Normal kurulum. Mevcut `E:\TURAN_Coder` altında ayrı bir sürüm klasörü kullanır. |
| [Windows x64 taşınabilir ZIP](https://github.com/AlperenKALAYCI/TURAN-FORGE/releases/download/v2.0.0/TURAN_FORGE_2_0_0_Windows_x64.zip) | Kurucu çalıştırmadan kullanmak için. ZIP’in tamamını yeni bir klasöre çıkarıp `TURAN_FORGE.exe` dosyasını aç. |

İki paketten biri yeterli. Dosyalar imzasızdır. İndirilen dosyanın SHA-256 değerini [yayımlanan özetlerle](SHA256SUMS-v2.0.0.txt) karşılaştır; eşleşme, dijital yayıncı imzası yerine geçmez. GitHub’ın otomatik **Source code** arşivleri yalnızca bu dağıtım deposundaki belgeleri içerir.

## Neler yapabilirsin?

| Alan | Uygulamadaki araçlar |
| --- | --- |
| **Veri ve tokenizer** | Veri hazırlama ve filtreleme, eğitim/doğrulama ayrımı, tokenizer yönetimi. |
| **Eğitim ve deneyler** | Ön eğitim ve ince ayar planları, koşu geçmişi ve kontrol kayıtları, desteklenen koşularda kesintiden devam. |
| **Değerlendirme** | Model çıktısı ve koşu sonuçlarını inceleme, deneyleri kıyaslama, uygun ortamda işlev testleri. |
| **İzleme ve otomasyon** | CPU, RAM ve GPU göstergeleri, koşu planlama ve donanım yönetimi. Otomasyon için uygulama açık kalmalı. |

Gelişmiş iş akışları (SFT, DPO, LoRA, Docker işlev testleri ve uzak GPU yönetimi) kendi uyumlu proje dosyalarını ve çalışma ortamını gerektirir. Bir seçeneğin arayüzde bulunması, her donanımda çalıştığı veya dağıtım paketinin gereken tüm girdileri sağladığı anlamına gelmez.

## İlk kullanım

1. **Ortamı hazırla:** Windows x64, **.NET 8 Desktop Runtime x64**, **CPython 3.13 x64** ve seçilen Python ortamında `torch`, `numpy`, `tokenizers`, `safetensors`. Eğitim için CUDA uyumlu NVIDIA GPU ve CUDA destekli PyTorch gerekir. Docker tabanlı işlev testleri için Docker’ın **Linux motoru** ayrıca çalışır durumda olmalı.
2. Paketi aç. **F1** üzerinden Python çalıştırıcısını, uyumlu proje kökünü ve veri kökünü seç. Ayarları kaydet ve uygulamayı yeniden aç.
3. **Ctrl+Shift+H** ile paket ve ortam denetimini çalıştır. Bu denetim gerçek eğitim başlatmaz. Proje denetimi geçmiyorsa model tanımı, yapılandırma ve tokenizer dosyalarının doğru projeye ait olduğunu kontrol et.
4. **F4** ile GPU’yu kontrol et. **Ctrl+E** ile yeni bir eğitim planı aç; ayrı eğitim ve doğrulama verileri seç, diskte yer olduğundan emin ol ve planın **Ön kontrol** adımını çalıştır. Bu sürümde gerçek eğitim için proje çalışma alanı **E:** üzerinde olmalı.
5. Eski geliştirici paketinde yarım kalmış koşuyu aynı eski sürümle sürdür. Bu kullanıcı sürümünde yeni plan oluştur; eski ağırlıkların üzerine yazma.

## Doğrulama ve destek

Sürüm kabulünde tek GPU’da küçük bir CUDA/FP16 işlemi ve sentetik kesintiden devam testi geçti. Uzun süreli gerçek eğitim, Docker işlev testleri, fiziksel çoklu GPU ve canlı uzak sunucu senaryoları uçtan uca doğrulanmadı. Bu sonuçlar, modelin kod üretim kalitesine dair bir ölçüm değildir.

Sorun bildirirken [GitHub Issues](https://github.com/AlperenKALAYCI/TURAN-FORGE/issues) üzerinden uygulama sürümünü, Windows/Python sürümünü, GPU modelini, izlenen adımları ve hata metnini ekle. Kişisel yolları, anahtarları, özel verileri ve model ağırlıklarını paylaşma.
