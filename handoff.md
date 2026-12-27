# StarkTech — Teknik devir ve iş planı

27 Aralık 2026 · İncelemeye hazır · [İncelenen main sürümü](https://github.com/suleyman2180/StarkTech/commit/6877361bf3ea044e10cf1546afe08c4d6828b047) · Çalışma dalı `handoff/repo-review-20261227-7750`

## Mevcut durum ve kanıtlar

StarkTech Suite için ortak platform işlevleri `CrossPlatform_Core/common.py` içinde. `get_os()` dört sonuç tanımlıyor. `run()` ham metin komutlarını reddediyor, eksik araç ve diğer yürütme hatalarında `None` döndürebiliyor. Son değişiklik ayrıca `CrossPlatform_Core/falcao.py` dosyasını etkiliyor. Buradaki plan ortak katmanın taşınabilirliği ve hata davranışıyla sınırlı.

## İlk adım

`python3 -m py_compile CrossPlatform_Core/common.py CrossPlatform_Core/falcao.py` ile sözdizimini kontrol et. Birim testlerinde işletim sistemi ve alt süreç sonuçlarını taklit et. Ağ veya yönetim işlemi başlatma.

## Öncelikli işler ve kabul ölçütleri

- [ ] **P1 — Hata sözleşmesini tanımla** `run()` çağrısında eksik araç, zaman aşımı ve sıfırdan farklı çıkış kodunu ayrı örneklerle belgele. Çağıran kod `None` üzerinde alan okumamalı. Kullanıcıya hangi bağımlılığın eksik olduğu açıkça gösterilmeli.

- [ ] **P2 — Platform eşlemesini sınayarak belgele** `get_os`, `is_admin`, `tool_exists` ve `elevate_hint` için Linux, Darwin, Windows ve bilinmeyen platform yanıtlarını taklit et. Desteklenmeyen ortam açıklayıcı bilgi vermeli, kendiliğinden yetki yükseltmemeli.

- [ ] **P3 — README bakımını sadeleştir** Her platform için doğrulanmış Python sürümünü, isteğe bağlı bağımlılıkları ve test edilmeyen bileşenleri işaretle. `show_module_status` ile belgelerdeki destek tablosu aynı anlamı taşımalı.

## Doğrulama ve teslim

Testleri `unittest.mock` ile dış komutlardan yalıt. Başarılı dönüş, araç yokluğu ve iptali ayrı doğrula. Her işletim sistemi için taklit edilen sonuçlarla gerçek cihaz doğrulamalarını ayrı kaydet. Yapılandırma değerleri ve yerel sistem bilgilerini rapora ekleme.

Bu devirde yalnızca belge değişti. Bulgular seçili dosyaların statik incelemesine dayanıyor. Çalışma zamanı testleri yapılmadı. İşleri kapatırken denenen sürümü, ortamı ve beklenen sonuçla gerçekleşen sonucu kaydet.
