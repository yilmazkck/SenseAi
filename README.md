# SenseAI

**Toplumsal Refah Odaklı, Yapay Zekâ Destekli Yeni Nesil Sosyal Medya Platformu**

SenseAI, sosyal medya ekosistemindeki toksik içerik, manipülatif (spam/bot) etkileşim ve kutuplaştırıcı söylemi kaynağında engellemeyi amaçlayan bir platform prototipidir. Gerçek zamanlı içerik moderasyonu ve duygu durumuna duyarlı öneri sistemleriyle kullanıcıya güvenli, huzurlu ve nitelikli bir dijital deneyim sunmayı hedefler.

> Bu proje, **N Sosyal İnovasyon 2026** yarışması kapsamında geliştirilmektedir.

---

## 🎯 Proje Hakkında

Sosyal medya platformlarındaki mevcut moderasyon sistemleri büyük ölçüde anahtar kelime tabanlı filtreleme veya geç müdahale eden insan moderasyonuna dayanır. SenseAI bu yaklaşımı tersine çevirir:

- **Moderasyon, içerik yayınlanmadan/yayınlandığı anda** devreye girer (şikâyet sonrası değil)
- **Duygu analizi**, kullanıcının o anki etkileşim durumunu dikkate alarak öneri motorunu kişiselleştirir
- **"Moderasyon = ceza" değil, "moderasyon = önleyici tasarım"** felsefesi benimsenir

### Hitap Ettiği Tematik Alanlar
- Sosyal Yapay Zeka
- İçerik Ekonomisi

---

## 🧩 Temel Özellikler

- 🛡️ Gerçek zamanlı toksisite / manipülasyon (bot-spam) tespiti
- 💬 Duygu durumuna duyarlı, kişiselleştirilmiş içerik öneri motoru
- 🔒 Mahremiyeti merkeze alan, şeffaf kullanıcı deneyimi
- ♿ Erişilebilirlik odaklı arayüz (yüksek kontrast, ekran okuyucu uyumu, ayarlanabilir yazı boyutu)

---

## 🛠️ Teknoloji Altyapısı

| Katman | Teknoloji |
|---|---|
| Backend | Python (FastAPI), mikroservis mimarisi |
| Veritabanı | MySQL |
| Önbellekleme / Gerçek Zamanlı İşlemler | Redis |
| Yapay Zekâ (Moderasyon & Duygu Analizi) | OpenAI API (GPT tabanlı model) + prompt mühendisliği |

Ekip, geliştirme süresinin sınırlı olması nedeniyle kendi dil modelini sıfırdan eğitmek yerine OpenAI API'sini temel altyapı olarak kullanmayı tercih etmiştir. Projenin özgün bileşeni; Türkçe sosyal medya bağlamına özel tasarlanan **prompt şablonları, moderasyon karar mantığı ve duygu-duyarlı öneri algoritmasıdır.**

---

## 📁 Proje Yapısı

```
SenseAI/
├── backend/           # FastAPI servisleri
│   ├── moderation/     # İçerik moderasyon modülü
│   ├── recommendation/ # Duygu-duyarlı öneri motoru
│   └── api/             # REST API uç noktaları
├── frontend/           # Kullanıcı arayüzü
├── prompts/             # Prompt mühendisliği şablonları
├── docs/                # Proje dokümantasyonu
└── README.md
```

*(Bu yapı taslak niteliğindedir; geliştirme ilerledikçe güncellenecektir.)*

---

## 🚀 Kurulum

```bash
# Depoyu klonlayın
git clone https://github.com/yilmazkck/SenseAi.git
cd SenseAi

# Backend bağımlılıklarını yükleyin
cd backend
pip install -r requirements.txt

# Ortam değişkenlerini ayarlayın (.env dosyası)
cp .env.example .env
# OPENAI_API_KEY, MYSQL_URI, REDIS_URL değerlerini girin

# Sunucuyu başlatın
uvicorn main:app --reload
```

---

## 👥 Takım

| Rol | Sorumluluk Alanı |
|---|---|
| Yazılım Geliştirici / YZ Mühendisi | Backend mimarisi, LLM entegrasyonu, sürüm kontrolü |
| UI/UX Tasarımcı | Kullanıcı akışları, arayüz tasarımı, erişilebilirlik |

*(Değerlendirme esasları gereği takım üyelerinin isim bilgisi bu dosyada paylaşılmamıştır.)*

---

## 📅 Proje Takvimi

| İş Paketi | Zaman Aralığı |
|---|---|
| Planlama ve Veri | 24 Ağustos – 1 Eylül 2026 |
| Model/Prompt Geliştirme | 2 – 7 Eylül 2026 |
| Entegrasyon | 8 – 11 Eylül 2026 |
| Test ve İyileştirme | 12 – 13 Eylül 2026 |
| Final Sunum Hazırlığı | 14 Eylül 2026 |

---

## 📄 Lisans

Bu proje [MIT Lisansı](LICENSE) ile lisanslanmıştır.
