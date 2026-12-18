# PROJECT BRAND — Ters Köşe sürümü (v1.3)

Normal sürümden tek farkı: küfür ya da hakarete her seferinde rastgele seçilen bir **ters köşe tekniğiyle** (övgü tuzağı, hata raporu, VAR incelemesi, resmî tebligat, spiker anlatımı vb. 18 teknik) karşılık verir; son 6 cevapta kullanılan teknik tekrar seçilmez.

Tek dosyalık (`index.html`), sunucusuz ve **sıfır maliyetli** yapay zekâ asistanı. Tarayıcıda çalışır; GitHub Pages'te ücretsiz yayınlanabilir.

## Hızlı başlangıç

1. `index.html` dosyasını tarayıcıda aç (ya da GitHub Pages'e yükle).
2. **Ayarlar › Sağlayıcılar** bölümüne en az bir ücretsiz API anahtarı yapıştır:
   - **Google Gemini** → https://aistudio.google.com/apikey (kart gerekmez; faturalandırma bağlı olmayan proje kullan)
   - **Groq** → https://console.groq.com/keys (Free plan, kart gerekmez)
   - **OpenRouter** → https://openrouter.ai/keys (yalnızca `:free` modeller kullanılır)
   - **Ollama** (isteğe bağlı, yerel) → `OLLAMA_ORIGINS="*" ollama serve`
3. Gemini/Groq için "ücretsiz plan" onay kutusunu işaretle → **Bağlantıyı test et**.

> Anahtarı **kodun içine yazma**. Ayarlar ekranına girilen anahtar yalnızca o tarayıcının `localStorage` alanında durur; dosya GitHub'a anahtarsız gider.

## GitHub Pages'te yayınlama

1. Yeni bir depo aç, `index.html` ve `README.md` dosyalarını yükle.
2. **Settings › Pages › Branch: main / root** → Kaydet.
3. Birkaç dakika sonra `https://KULLANICIADI.github.io/DEPOADI/` adresinde açılır.

Not: Aynı `KULLANICIADI.github.io` alan adındaki tüm sayfalar aynı tarayıcı deposunu paylaşır. Anahtarlarının güvende kalması için o alan adında güvenmediğin kod çalıştırma.

## Neler var

| Modül | Durum |
|---|---|
| Akışlı sohbet, Markdown, tablo, KaTeX formül, sözdizimi renklendirme | ✅ |
| Model yönlendirici (Kod · Matematik · Genel → en uygun ücretsiz model) | ✅ |
| Derin düşünme: analiz ve plan → yazım → bağımsız kontrol ve düzeltme | ✅ |
| Otomatik sözdizimi kontrolü (JS, JSON, HTML betikleri, Python) | ✅ |
| Korumalı alanda kod çalıştırma: JavaScript (Worker), Python (Pyodide: numpy, sympy, matplotlib) | ✅ |
| HTML/oyun önizleme (iframe korumalı alan, konsol yakalama, CSS/JS dosyalarını birleştirme) | ✅ |
| Çok dosyalı projeyi ZIP olarak indirme | ✅ |
| Sıfır maliyet koruması (izinli adresler, ücretsiz model doğrulaması, OpenRouter `max_price=0`, günlük sınırlar) | ✅ |
| Dosya/görsel ekleme, sesle yazma, sesli okuma, sohbet geçmişi, arama, dışa/içe aktarma | ✅ |
| Kullanıcı kontrollü hafıza, koyu/açık tema, mobil uyumlu arayüz | ✅ |
| Küfre/hakarete karşılık: Kapalı · Sert (küfürsüz, varsayılan) · Küfürlü (18+ onayıyla, yalnızca o tarayıcıda) | ✅ |
| İnternet araştırması, görsel/video üretimi, PDF/Word/Excel, hesap sistemi, yönetici paneli | ⏳ Sonraki fazlar |

## Marka adını değiştirme

`index.html` içinde en üstteki `BRAND` nesnesini düzenle (`name`, `tagline`, `welcome`, `gradient`). Logo, başlık, favicon ve sistem talimatı otomatik güncellenir.

## Bilinen sınırlar

- Ücretsiz kotalar sağlayıcıya ve modele göre değişir; 429 hatası "kota doldu" demektir, ücret çıkmaz.
- Derin düşünme modu her mesajda 3 istek kullanır.
- Python ilk çalıştırmada ~10 MB indirir; `input()` ve ağ erişimi yoktur.
- Görseller yalnızca o oturumda tutulur; sohbet geçmişine kaydedilmez.
