# 🛡️ Siber Güvenlik Saha Rehberi (Cyber Security Field Manual)

> [!CAUTION]
> **Yasal Uyarı ve Sorumluluk Reddi (Disclaimer)**
> 
> Bu depoda yer alan tüm notlar, komutlar, araç kullanımları ve senaryolar **yalnızca eğitim, kişisel gelişim ve yetkili siber güvenlik laboratuvar ortamlarında (Siber Vatan, CTF, TryHackMe, Hack The Box vb.)** uygulanmak üzere hazırlanmıştır. Burada paylaşılan bilgilerin izinsiz sistemlere karşı kullanılması yasa dışıdır. Oluşabilecek herhangi bir yasal sorumluluk veya zarardan yalnızca ilgili işlemi gerçekleştiren kişi sorumludur.
>
> *All notes, commands, and methodologies in this repository are strictly for educational purposes and authorized security testing environments only.*

---

## 📌 Rehber Hakkında
Bu saha rehberi, **Siber Vatan** eğitim müfredatı ve bireysel laboratuvar çalışmaları doğrultusunda; **Keşif (Reconnaissance)** aşamasından **Yetki Yükseltme (Privilege Escalation)** ve **Savunma/Log Analizi** aşamalarına kadar öğrenilen pratik teknikleri, kritik komut parametrelerini ve metodolojileri bir araya getirmek amacıyla oluşturulmuştur.

---

## 🗺️ Eğitim Müfredatı ve İlerleme Durumu

| Sıra | Modül / Konu Başlığı | Odak Alanı | Durum |
| :--- | :--- | :--- | :--- |
| **01** | **OSINT & Google Dorking** | Pasif Bilgi Toplama, Arama Operatörleri | 🟡 Devam Ediyor |
| **02** | **Aktif Keşif ve Ağ Taraması** | Nmap, Netdiscover, Servis Tespiti | ⚪ Planlandı |
| **03** | **Web Uygulama Güvenliği** | OWASP Top 10, SQLi, XSS, Burp Suite, Gobuster | ⚪ Planlandı |
| **04** | **Zafiyet Analizi ve İstismar** | Metasploit, Searchsploit, Ters Kabuk (Reverse Shell) | ⚪ Planlandı |
| **05** | **Parola Saldırıları ve Kriptografi** | Hydra, John the Ripper, Hashcat | ⚪ Planlandı |
| **06** | **Ağ Trafiği ve Log Analizi** | Wireshark, Paket İnceleme, 5651 Loglama Mantığı | ⚪ Planlandı |

---

## 🔄 Saldırı ve Savunma Metodolojisi Akışı

```mermaid
graph LR
    A[1. Pasif Keşif / OSINT] --> B[2. Aktif Tarama / Nmap]
    B --> C[3. Zafiyet Tespiti]
    C --> D[4. İstismar / Exploitation]
    D --> E[5. Yetki Yükseltme]
    E --> F[6. Raporlama & Log Analizi]
```

---

# 🔍 Modül 01: OSINT & Google Dorking

**OSINT (Open Source Intelligence / Açık Kaynak İstihbaratı)**, hedef sistemle doğrudan hiçbir paket alışverişi yapmadan (pasif olarak), internet üzerindeki halka açık kaynaklardan bilgi toplama sürecidir.

> [!TIP]
> **Saha İpucu:** Pasif keşif aşamasında hedef sistemin güvenlik duvarlarında (WAF/IDS) veya log kayıtlarında hiçbir iz bırakmazsın. Aktif taramaya geçmeden önce toplanan her bilgi saldırı yüzeyini daraltır.

### 1. Temel Google Dork Operatörleri

| Operatör | İşlevi | Örnek Kullanım |
| :--- | :--- | :--- |
| `site:` | Aramayı sadece belirli bir alan adı veya uzantı ile sınırlar. | `site:hedefsite.com` |
| `filetype:` / `ext:` | Belirli dosya uzantılarını (PDF, SQL, LOG, ENV vb.) arar. | `site:hedefsite.com filetype:pdf` |
| `inurl:` | URL adresinin içinde belirli bir kelime geçen sayfaları getirir. | `site:hedefsite.com inurl:admin` |
| `intitle:` | Sayfa başlığında (HTML `<title>`) aranan kelimeyi bulur. | `intitle:"index of" "parent directory"` |
| `intext:` | Sayfa içeriğinde geçen spesifik metinleri veya hata mesajlarını arar. | `intext:"sql syntax near"` |
| `cache:` | Google'ın sayfa için aldığı en son önbellek (kayıt) görüntüsünü açar. | `cache:hedefsite.com` |
| `-` (Eksi) | İstenmeyen kelimeleri veya alt alan adlarını sonuçlardan hariç tutar. | `site:hedefsite.com -www` |

---

### 2. Hedef Odaklı Dork Senaryoları

#### 📂 Dizin Listeleme (Directory Listing) Tespiti
Sunucu yapılandırma hatası nedeniyle dışarıya açık kalmış klasörleri tespit etmek için kullanılır:
```text
site:hedefsite.com intitle:"index of"
site:hedefsite.com intitle:"index of" "backup" OR "config"
```

#### 🔑 Hassas Dosya ve Yapılandırma Tespiti
Unutulmuş veritabanı yedekleri, ortam değişkenleri veya parola dosyalarını aramak için:
```text
site:hedefsite.com ext:sql | ext:dbf | ext:mdb
site:hedefsite.com ext:env | ext:log | ext:conf
```

#### 🖥️ Yönetim Panelleri ve Giriş Ekranları
Hedef sistemdeki oturum açma noktalarını haritalandırmak için:
```text
site:hedefsite.com inurl:login | inurl:admin | inurl:panel
intitle:"Login" site:hedefsite.com
```

---

### 3. Pratik Laboratuvar Notları ve Örnek Çıktılar

> [!NOTE]
> Aşağıdaki açılır menüye kendi testlerinde elde ettiğin örnek ekran görüntülerini veya bulguları ekleyebilirsin.

<details>
<summary>📸 Örnek Dork Çıktısı ve Analizi (Görmek İçin Tıkla)</summary>

* **Kullanılan Dork:** `site:example.com filetype:log`
* **Bulgu:** Sunucu kök dizininde unutulmuş hata kayıt dosyası (`error.log`) tespit edildi.
* **Risk:** Dosya içeriğinde sunucunun tam dizin yolu (`/var/www/html/...`) ve kullanılan yazılım sürümü ifşa oluyor.
* **Çözüm / Sıkılaştırma:** Hassas uzantıların erişimi `.htaccess` veya web sunucusu yapılandırması üzerinden engellenmelidir.

</details>

---

### 🛠️ Kullanışlı OSINT Kaynakları ve Araçları
- **Google Hacking Database (GHDB):** Exploit-DB üzerinde güncel dork arşivleri.
- **Shodan / Censys:** İnternete açık cihaz, port ve servis arama motorları.
- **crt.sh:** SSL/TLS sertifika kayıtları üzerinden alt alan adı (subdomain) tespiti.
- **Wayback Machine:** Hedef sitenin geçmiş yıllardaki arşivlenmiş sürümlerini inceleme.
