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



### 🛠️ Kullanışlı OSINT Kaynakları ve Araçları
- **Google Hacking Database (GHDB):** Exploit-DB üzerinde güncel dork arşivleri.
- **Shodan / Censys:** İnternete açık cihaz, port ve servis arama motorları.
- **crt.sh:** SSL/TLS sertifika kayıtları üzerinden alt alan adı (subdomain) tespiti.
- **Wayback Machine:** Hedef sitenin geçmiş yıllardaki arşivlenmiş sürümlerini inceleme.
