# 🔴 Red Team & Sızma Testi Saha Rehberi (Field Manual)

> [!CAUTION]
> **Yasal Uyarı ve Sorumluluk Reddi (Disclaimer)**
> 
> Bu depoda yer alan tüm teknik bilgiler, komutlar ve metodolojiler **yalnızca eğitim, kişisel gelişim ve yetkili siber güvenlik laboratuvar ortamlarında (Siber Vatan, TryHackMe, Hack The Box, Hackviser vb.)** kullanılmak üzere hazırlanmıştır. İzinsiz sistemlere karşı yapılan her türlü işlem yasa dışıdır ve tüm sorumluluk uygulayıcıya aittir.

---

## 📖 Rehbere Erişim (GitHub Wiki)

Tüm modüller, terminal komutları ve saha notları düzenli bir kütüphane yapısı halinde **Wiki** bölümünde yayınlanmaktadır:

### 👉 **[Saha Rehberini Açmak İçin Tıklayın (GitHub Wiki)](../../wiki)**

---

## 🗺️ Rehber İçeriği ve Modüller

Aşağıdaki başlıklara tıklayarak doğrudan ilgili Wiki sayfasına geçiş yapabilirsiniz:

| Modül | Konu Başlığı | İçerik Özeti |
| :--- | :--- | :--- |
| **00** | **[Temeller (Linux, Windows & Ağ)](../../wiki/linux-windows-temelleri)** | İşletim sistemi komutları, dosya izinleri, OSI katmanları ve kritik portlar |
| **01** | **[Keşif ve Tarama (Recon & Nmap)](../../wiki/pasif-osint)** | Pasif OSINT, Subdomain keşfi, Nmap tarama stratejileri ve NSE scriptleri |
| **02** | **[Enumeration (Derinleştirme)](../../wiki/web-enumeration)** | Web dizin tarama (Gobuster/Ffuf), SMB, FTP, SSH ve SNMP analizi |
| **03** | **[Web Uygulama Güvenliği](../../wiki/sqli-xss)** | SQLi, XSS, LFI/RFI, File Upload Bypass ve Burp Suite kullanımı |
| **04** | **[İstismar ve Kabuk Yönetimi](../../wiki/metasploit)** | Searchsploit, Metasploit Framework, Reverse Shell ve TTY yükseltme |
| **05** | **[Parola Saldırıları & Kriptografi](../../wiki/hydra-hashcat-john)** | Online Brute-Force (Hydra) ve Offline Hash kırma (John, Hashcat) |
| **06** | **[Yetki Yükseltme (PrivEsc)](../../wiki/linux-privesc)** | Linux (SUID, Sudo, Cron, LinPEAS) ve Windows (Token, WinPEAS) |
| **07** | **[Lab ve CTF Çözüm Arşivi](../../wiki/lab-notlari)** | Tamamlanan makine analizleri ve saha çıkarımları |

---

## 🔄 Sızma Testi Metodolojisi

```mermaid
graph LR
    A[01. Keşif / Recon] --> B[02. Enumeration]
    B --> C[03. Web & Zafiyet]
    C --> D[04. İstismar / Shell]
    D --> E[05. Parola Saldırıları]
    E --> F[06. Yetki Yükseltme]
```

---

## 🔵 Savunma Tarafı (Blue Team)
Bu rehberdeki saldırı vektörlerinin tespit ve savunma yöntemleri için: **[Blue Team & SOC Saha Rehberi](#)** *(Yakında)*
