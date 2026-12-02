# 🎮 IT Kahramanı — Arıza Çözme Oyunu

Klasik bir "proje listesi" yerine, IT destek bilgisini **oynanabilir bir deneyime** dönüştürdüğüm interaktif bir web oyunu. Zamana karşı gelen ticket'ları doğru teşhisle çözüyorsun; yanlış cevap can kaybettiriyor, doğru cevaplar kombo ile puanı katlıyor.

**[🎮 Oynamak için index.html dosyasını tarayıcıda açın]**

## 🕹️ Nasıl Oynanır

- Ekrana gerçekçi bir kullanıcı şikayeti (ticket) düşer: *"Yazıcıdan çıktı almaya çalışıyorum ama kağıt çıkmıyor..."*
- 4 seçenek arasından **doğru ilk müdahale adımını** 15 saniye içinde seçmelisin
- Doğru cevap → puan + kombo çarpanı artar
- Yanlış cevap veya süre dolması → can kaybı (3 can ile başlarsın)
- 10 ticket'ın sonunda toplam puana göre bir **rütbe** kazanırsın: Stajyer → Çaylak Teknisyen → Usta Destek Uzmanı → Efsane

## 🎯 Neden Bu Proje?

IT destek pozisyonları için başvururken herkes "script yazdım" veya "dashboard yaptım" diyor. Bu proje aynı teknik bilgiyi (yaygın arızalar, doğru ilk müdahale adımları) **akılda kalıcı ve eğlenceli bir formatta** gösteriyor — hem gerçek troubleshooting mantığını kanıtlıyor hem de "bu adayı hatırlıyorum" etkisi yaratıyor.

Senaryolar gerçek IT destek vakalarına dayanıyor: yazıcı, wifi, şifre/hesap kilidi, mavi ekran (BSOD), yavaş sistem, VPN, Outlook, görüntü sorunu, batarya, dosya yetkisi.

## 🛠️ Teknik Detaylar

- **Tek dosya, sıfır bağımlılık:** Sadece HTML + CSS + vanilla JavaScript
- **Oyun mekaniği:** Zamanlayıcı (SVG ile animasyonlu geri sayım halkası), can sistemi, kombo çarpanı, ilerleme çubuğu
- **Rastgele sıralama:** Her oyunda senaryolar ve seçenekler karışık sırada gelir, ezber yapılamaz
- **Görsel geri bildirim:** Doğru cevapta yeşil parlama animasyonu, yanlışta ekran sarsılması (shake)

## 🚀 Geliştirme Fikirleri

- [ ] Senaryo sayısını artırma / zorluk seviyeleri ekleme (Kolay/Orta/Zor)
- [ ] Skor tablosunu localStorage ile kaydedip "en yüksek skor" gösterme
- [ ] Gerçek IT konularına göre kategori seçimi (Ağ, Donanım, Yazılım, Güvenlik)
- [ ] Sesli efektler (doğru/yanlış sesleri)
- [ ] Çoklu dil desteği

## 👤 Yazar

[Adın Soyadın] — YBS Mezunu. IT destek bilgisini interaktif ve yaratıcı bir formatta göstermek amacıyla geliştirildi.

## 📄 Lisans

MIT License
