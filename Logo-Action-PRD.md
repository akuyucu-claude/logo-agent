# Logo Action — Product Requirements Document (PRD)

**Versiyon:** 1.1  
**Tarih:** 19 Mayıs 2026  
**Hazırlayan:** Ali Rıza Kuyucu  
**Status:** MVP Detaylı Taslak  
**Ürün Sahibi:** Ali Rıza Kuyucu

---

## 1. Ürün Özeti

**Ürün Adı:** Logo Action  
**Ürün Türü:** Bağımsız SaaS AI Ajan Platformu  
**Slogan:** “Logo’daki rutin işlerin %80’ini yapay zekâya devret. Sadece kritik kararları sen ver.”

### Kısa Açıklama
Logo ERP (Tiger, GO, J-Platform) kullanan KOBİ’lerin günlük rutin operasyonel işlerini (fatura işleme, cari takip, satın alma teklif karşılaştırması) otomatikleştiren, sadece istisnaları (exception) kullanıcıya gösteren **Action Apps** yaklaşımına sahip proaktif AI ajan ürünü.

### Ana Hedef
Kullanıcının Logo ERP’de harcadığı **1-2 saatlik manuel iş yükünü %70-80 azaltarak**, zamanını yalnızca kritik kararlara odaklamasını sağlamak.

---

## 2. Hedef Kitle ve Sorun

### 2.1 Hedef Kitle
- **Şirket Profili:** 10-200 çalışan arası, Logo ERP kullanan Türk KOBİ’ler (Üretim, Toptan Ticaret, İnşaat, Hizmet, Lojistik)
- **Karar Verici:** Genel Müdür / Sahibi (küçük işletmeler), Mali İşler Müdürü / Muhasebe Sorumlusu (orta ölçekli)
- **Teknoloji Alışkanlığı:** Orta seviye — Excel ve WhatsApp’ı yoğun kullanan, yeni yazılıma direnç gösterebilen kullanıcılar

### 2.2 Mevcut Sorunlar (Pain Points)
| Sıra | Sorun | Etkisi | Frekans |
|------|-------|--------|---------|
| 1 | Her gün Logo’da saatlerce manuel fatura kontrolü ve sipariş eşleştirme | Zaman kaybı + hata riski | Günlük |
| 2 | Vadesi geçmiş alacakların takip edilmemesi veya geç hatırlatılması | Nakit akışı sorunu | Günlük |
| 3 | Teklif karşılaştırma sürecinin yavaş ve dağınık olması | Yanlış / geç satın alma kararı | Haftalık |
| 4 | CEO / yönetici zamanının rutin işlerle harcanması | Stratejik işlere odaklanamama | Günlük |

---

## 3. Değer Teklifi (Value Proposition)

**Ana Mesaj:**
> “Logo’daki rutin işlerin %80’ini yapay zekâya devredin. Sadece kritik kararları siz verin.”

### Somut Faydalar
- Günlük **1-2 saatlik** manuel Logo işini **10-15 dakikaya** indirir
- İstisna bazlı çalışma ile dikkat dağılmasını önler
- Proaktif hatırlatma ve önerilerle tahsilat ve satın alma süreçlerini hızlandırır
- WhatsApp + Web Dashboard ile kolay erişim sağlar
- İnsan hatasını azaltır ve denetlenebilirlik sağlar

---

## 4. MVP Kapsamı

MVP’de **3 temel modül** yer alacaktır:

| Modül | Adı | Amaç | MVP Önceliği |
|-------|-----|------|--------------|
| 1 | **Fatura Action Agent** | Gelen faturaları otomatik işlemek | **Çok Yüksek** |
| 2 | **Cari & Tahsilat Agent** | Vade takibi ve tahsilat hatırlatması | **Yüksek** |
| 3 | **Satın Alma Agent** | Teklif karşılaştırma ve satın alma önerisi | **Yüksek** |

---

## 5. Modül Detayları (User Story + Acceptance Criteria)

### 5.1 Fatura Action Agent (En Kritik Modül)

**Amaç:** Gelen e-faturaların büyük kısmını (%75+) otomatik işlemek ve sadece sorunlu faturaları kullanıcıya göstermek.

#### User Stories

| ID | User Story | Acceptance Criteria |
|----|------------|---------------------|
| FA-001 | Kullanıcı olarak, her sabah Logo’ya girmeden yeni gelen faturaları görmek istiyorum | Sistem her sabah 08:00’da Logo’dan yeni faturaları otomatik çeker ve listeler |
| FA-002 | Kullanıcı olarak, faturanın ilgili sipariş ve irsaliyeyle eşleşip eşleşmediğini bilmek istiyorum | Sistem faturayı sipariş numarası + tutar + tarih bazında otomatik eşleştirir |
| FA-003 | Kullanıcı olarak, KDV oranı yanlış olan faturaları otomatik tespit edilmesini istiyorum | Sistem satıcı kartındaki KDV oranıyla faturadaki KDV’yi karşılaştırır ve fark varsa uyarır |
| FA-004 | Kullanıcı olarak, aynı faturanın tekrar işlenmesini önlemek istiyorum | Sistem aynı fatura numarası + satıcı kombinasyonunu kontrol eder ve kopya uyarısı verir |
| FA-005 | Kullanıcı olarak, sadece sorunlu faturaları görmek istiyorum | Sistem normal faturaları otomatik işler ve sadece istisnaları exception listesinde gösterir |
| FA-006 | Kullanıcı olarak, sorumlu faturaya tek tıkla onay / red / yorum eklemek istiyorum | Exception listesinde her fatura için “Onayla”, “Reddet”, “Yorum Ekle” butonları bulunur |
| FA-007 | Kullanıcı olarak, her sabah “Bugün X fatura dikkat gerektiriyor” hatırlatmasını almak istiyorum | Sistem günlük özet maili + opsiyonel WhatsApp bildirimi gönderir |

**MVP’de Olmayan Özellikler:**
- Otomatik fatura oluşturma
- Çoklu şirket desteği
- e-Fatura entegrasyonu (şu anda Logo’dan veri çekiyoruz)

---

### 5.2 Cari & Tahsilat Agent

**Amaç:** Vadesi geçmiş ve yaklaşan alacakları proaktif takip etmek, tahsilat sürecini hızlandırmak.

#### User Stories

| ID | User Story | Acceptance Criteria |
|----|------------|---------------------|
| CA-001 | Kullanıcı olarak, vadesi geçmiş alacakları her sabah görmek istiyorum | Sistem günlük vadesi geçmiş + bugün/yarın vadesi dolacak carileri listeler |
| CA-002 | Kullanıcı olarak, yüksek riskli müşterileri otomatik tespit edilmesini istiyorum | Sistem önceki gecikme geçmişine göre alacağı “Yüksek / Orta / Düşük” risk olarak işaretler |
| CA-003 | Kullanıcı olarak, otomatik tahsilat hatırlatması göndermek istiyorum | Sistem 3. gün, 7. gün ve 15. günde otomatik hatırlatma gönderir |
| CA-004 | Kullanıcı olarak, hatırlatmaya hızlı aksiyon almak istiyorum | “Hatırlatma Gönder”, “Telefon Et”, “Ertele 7 Gün”, “Not Ekle” aksiyonları vardır |
| CA-005 | Kullanıcı olarak, haftalık tahsilat özet raporu almak istiyorum | Sistem her Pazartesi “Toplam vadesi geçmiş: X TL, 12 cari var” raporu gönderir |

**MVP’de Olmayan Özellikler:**
- Otomatik SMS / çağrı entegrasyonu
- Detaylı yaşlandırma raporu (sadece temel takip)

---

### 5.3 Satın Alma Agent

**Amaç:** Aynı ürün için birden fazla tedarikçiden gelen teklifleri karşılaştırarak en uygun olanı hızlıca seçmek.

#### User Stories

| ID | User Story | Acceptance Criteria |
|----|------------|---------------------|
| SA-001 | Kullanıcı olarak, aynı ürünü farklı tedarikçilerden gelen teklifleri karşılaştırmak istiyorum | Sistem teklifleri “Fiyat, Teslim Süresi, Geçmiş Performans” kriterlerine göre karşılaştırır |
| SA-002 | Kullanıcı olarak, sistemin bana “En uygun teklif” önerisi vermesini istiyorum | Sistem fiyat + teslim süresi + geçmiş gecikme verisini ağırlıklandırarak sıralar |
| SA-003 | Kullanıcı olarak, uygun görülen teklife hızlıca “Satın Al” onayı vermek istiyorum | Teklif kartında “Satın Al” butonu vardır, onayla birlikte Logo’ya sipariş önerisi olarak geçer |
| SA-004 | Kullanıcı olarak, riskli teklifleri (çok ucuz / çok uzun teslimat) otomatik tespit edilmesini istiyorum | Sistem standart sapmanın üzerindeki teklifleri “Dikkat” olarak işaretler |

**MVP’de Olmayan Özellikler:**
- Otomatik sipariş oluşturma
- Detaylı tedarikçi performans raporu

---

## 6. Teknik Gereksinimler

| Alan | MVP Gereksinimi | Not |
|------|------------------|-----|
| **Logo Entegrasyonu** | Logo Object veya REST API üzerinden veri çekme | Önce Logo Object ile başlanacak |
| **Veri Güvenliği** | AES-256 şifreleme, veri log kaydı | KVKK uyumlu olacak |
| **Kullanıcı Arayüzü** | Web Dashboard (responsive) | Dark temalı, basit tasarım |
| **Bildirim** | Email + Opsiyonel WhatsApp | WhatsApp Composer ile |
| **Yetkilendirme** | Yönetici + Normal Kullanıcı | RBAC basit seviyede |
| **Log & Denetim** | Tüm otomatik işlemlerin kaydı | ISO 27001’e uygun log yapısı |

---

## 7. Başarı Kriterleri (MVP)

| Metrik | Hedef (İlk 3 Ay) | Ölçüm Yöntemi |
|--------|------------------|---------------|
| Aktif ücretli müşteri | 10-15 | Stripe / Ödeme sistemi |
| Otomatik fatura işleme oranı | %75+ | Günlük log analizi |
| Ortalama günlük kullanım süresi | < 20 dakika | Analytics |
| Net Promoter Score (NPS) | ≥ 40 | 3 ayda bir anket |
| Müşteri churn oranı | <%10 | Aylık takip |
| Ortalama fatura işleme hızı | < 8 saniye | Performance log |

---

## 8. MVP Dışı (İlerideki Sürümler)

| Modül / Özellik | Ne Zaman? | Sebep |
|------------------|-----------|-------|
| Stok Takip Agent | v1.5 | MVP sonrası en çok istenen |
| Banka Mutabakatı Agent | v2.0 | Daha karmaşık entegrasyon |
| Personel / Bordro Agent | v2.0 | Ayrı regülasyon riski |
| Çoklu Şirket Desteği | v1.5 | İlk 10 müşteriden sonra |
| Gelişmiş Analitik Dashboard | v2.0 | MVP’de basit exception listesi yeterli |
| Bayi Komisyon Portalı | v1.5 | MVP sonrası satış kanalı |

---

## 9. Riskler ve Mitigation

| Risk | Olasılık | Etki | Mitigation |
|------|----------|------|------------|
| Logo API erişim sınırlaması | Orta | Yüksek | İlk etapta sadece gerekli transaction’larla ilerleme, Logo ile partner görüşmesi |
| KOBİ adaptasyon direnci | Yüksek | Orta | Çok sade arayüz + kısa eğitim videoları + bayi desteği |
| Rekabet (Logo’nun kendi AI’sı) | Orta | Orta | MVP’yi hızlı çıkarıp ilk hareket avantajı sağlama |
| Entegrasyon gecikmesi | Orta | Yüksek | Logo Object + Compsio kombinasyonu ile paralel ilerleme |
| Bayi kanalı yavaş ilerleme | Yüksek | Orta | Direkt satış + pilot ile paralel ilerleme |

---

## 10. Geliştirme Roadmap (6 Aylık)

| Dönem | Süre | Hedef | Çıktı |
|-------|------|-------|-------|
| **MVP Geliştirme** | 6-8 hafta | 3 modül + temel dashboard | Çalışan demo |
| **Kapalı Beta / Pilot** | 4 hafta | 8-10 müşteri ile gerçek kullanım | Geri bildirim raporu |
| **v1 Lansman** | 3. ay | Profesyonel paketle satışa başlama | 10+ ücretli müşteri |
| **Bayi Programı** | 4-5. ay | Logo bayileriyle anlaşma | 3-5 bayi ile çalışmaya başlama |
| **v1.5** | 5-6. ay | WhatsApp entegrasyonu + Stok modülü | Yeni özelliklerle büyüme |

---

## 11. Sonuç

**Logo Action**, Türkiye’de Logo ERP kullanan KOBİ’ler için **Action Apps** yaklaşımıyla geliştirilmiş ilk gerçek AI ajan ürünlerindendir. MVP’de 3 temel modül ile hızlıca pazara çıkılmalı, pilot müşterilerden alınan geri bildirimlerle ürün hızla geliştirilmelidir.

Bu PRD, MVP geliştirme sürecinde yol haritası olarak kullanılacaktır.

---

**Dosya Konumu:** `~/github/logo-action/Logo-Action-PRD.md`

**Oluşturulma Tarihi:** 19 Mayıs 2026

---