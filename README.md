# Ritim Samurayları — Bölüm 1 Demosu (v1.4.3)

Samurayların kılıçla değil dans ve ritimle düello yaptığı bir evrende geçen, kan ve fiziksel şiddet içermeyen 2D platformer ve ritim oyunu demosu. Tek bir HTML dosyası üzerinde, hiçbir harici görsel veya ses dosyasına ihtiyaç duymadan doğrudan tarayıcıda çalışır.

## Hikaye Özeti

Dağların arasındaki küçük bir dojoda ritim geleneğiyle yetişen genç bir samurayın kız kardeşi, Kale Lordu'nun 3. Komutanı tarafından alıkonulur. Kahraman, kardeşinin yıllar önce dojodan ayrılmış eski öğretmeninin rehberliğinde kaleye doğru yola çıkar. Ancak bu yolculukta öğreneceği en büyük ders vuruşların kendisi değil, **ritmin içindeki boşluklar** olacaktır.

## Bölümler ve İçerik

* **Prolog — Gün Batımı Dojosu & Baskın:** Temel hareket eğitimi, 96 BPM'lik mini ritim ısınması, 3. Komutan'ın baskını ve gece eski öğretmenle karşılaşma.
* **Bölüm 1 — Sisli Orman & Kapanmış Köy:** Platform geçişleri, çevresel hikaye anlatımı, devriye gezen samuray muhafızları ve Ritim Barı mekaniği.
* **Bölüm 2 — İki Işıklı Geçit & Dış Avlu:**
  * **Kızıl Geçit (132 BPM):** Kısa, yoğun ve hızlı devriyelerle tempolu parkur.
  * **Mavi Geçit (86 BPM):** Uzun, sakin ve ay ışıklı göl köprüsüyle sabır odaklı yolculuk.
  * **Kalenin Dış Avlusu:** Seçime göre değişen öğretmen tepkisi ve 3 elit askere karşı 6 dalgalı ritim mücadelesi.
* **Bölüm 3 — Kale Kapısı (Maskeli Bekçi):** 108 BPM tören müziği, 3 aşamalı maske çatlama efekti ve Eski Öğretmen ile **İkili Paslaşma** mekaniği.
* **Bölüm 4 — Kale İçi Koridor:** 118 BPM kale içi ritmi, üst balkon rotaları ve iki özel düşman tipi (**Sıçrayan** ve **Darbe** Kale Gardiyanları).
* **Bölüm 5 — Büyük Salon (Final):** 115 BPM 4 yönlü ritim düellosu, müzikal motif dönüşümü ve "Bölüm 1 Sonu" kapanış sekansı.

## Kontroller

| Bölüm | Hareket / Eylem | Tuşlar |
| ----- | ----- | ----- |
| **Platformer & Koridor** | Sola / Sağa Hareket | `A` / `D` veya `Sol` / `Sağ Ok` |
| **Platformer & Koridor** | Zıplama | `W`, `Space` veya `Yukarı Ok` |
| **Ritim Düelloları** | 4 Yönlü Ritim Vuruşu | `W` `A` `S` `D` veya `Ok Tuşları` |
| **Genel** | Diyalog Geçişi / Seçim | `Space`, `Enter` veya `Fare Tıklaması` |
| **Yenilgi Ekranı** | Hızlı Tekrar Dene | `R`, `Space` veya `Enter` |

*(Mobil ve dokunmatik ekranlar için ekran altı kontrol butonları otomatik olarak aktif olur.)*

## Oynama ve Çalıştırma

* **Canlı Demo (itch.io):** https://emirhankavgaci.itch.io/ritim-samuraylari
* **Yerel Çalıştırma:** Depoyu indirip `index.html` dosyasını herhangi bir modern tarayıcıda açman yeterlidir. Ek kurulum veya sunucu gerektirmez.
* **Hızlı Bölüm Seçici:** Test ve sunum kolaylığı için üst çubuktan tüm bölümlere anında geçiş yapılabilir.

## Teknik Yapı

* **Teknolojiler:** HTML5 Canvas, Vanilla JavaScript, CSS (tek dosya mimarisi)
* **Görseller:** Harici sprite gerektirmeyen prosedürel 2D piksel-stil çizimler ve paralaks arka planlar
* **Ses & Müzik:** Web Audio API ile gerçek zamanlı ve tamamen telifsiz olarak sentezlenen Japon pentatonik (Hirajoshi & Yo) ezgiler, taiko davulları ve ritim efektleri

## Sürüm Notları

* **v1.4.3:** Pencere odağı kaybolduğunda (`blur` / sekme değişimi) takılı kalan tuşlar temizlendi, başlangıç ekranına çift tıklama geçiş koruması eklendi, Bölüm 1 diyalog ipucu `Enter / Tıkla ▸` olarak güncellendi, Prolog dojo eğitim kutusu metne göre dinamik boyutlandırıldı ve kod içi yorumlar sadeleştirildi.
* **v1.4.2:** Prolog baskın sahnesindeki giriş–çıkış çakışması giderildi; 3. Komutan'ın ekran dışına tamamen çıkması ve ardından geceye yumuşak kararma ile geçilmesi sağlandı.
* **v1.4.1:** Görsel derinlik ve tutarlılık cilası; Kale Kapısı ve Büyük Salon'daki arka plan kalabalığına iki kademeli taş/ahşap izleyici sekileri eklendi, Kale Koridoru shoji paravan gölgeleri oyunun köşeli samuray siluetine uyarlandı.
* **v1.4.0:** **Bölüm 4 (Kale İçi Koridor)** eklendi — Altın hilalli miğferli Sıçrayan ve Darbe Kale Gardiyanları, kırmızı korkuluklu üst balkon rotaları, 118 BPM kale içi müziği ve Büyük Salon çift kapıları.
* **v1.3.2:** Kızıl Geçit'teki uzaktaki kale volkanik kaya zirvesine oturtuldu ve yol ortasına atmosferik öğretmen repliği eklendi; Dış Avlu mücadelesi 6 dalgalı ritim sekansına genişletildi.
* **v1.3.1:** İki geçit arasındaki mekanik fark güçlendirildi — Kızıl Geçit (1.2x uzunluk, yoğun ve hızlı devriyeler), Mavi Geçit (1.5x uzunluk, sakin devriyeler ve ay ışıklı göl köprüsü molası).
* **v1.3.0:** **Bölüm 2 (İki Işıklı Geçit)** seçimi, seçime göre değişen parkur/müzik temaları ve **Kalenin Dış Avlusu** sahnesi eklendi.
* **v1.2.1:** Anlatım "show, don't tell" yaklaşımıyla sadeleştirildi; hikaye için kritik repliklere yanlışlıkla geçilmeyi önleyen seçici okuma kilidi eklendi.
* **v1.2.0:** **Bölüm 3 (Kale Kapısı — Maskeli Bekçi)** mini-boss düellosu, 108 BPM tören müziği, aşamalı maske çatlaması ve İkili Paslaşma mekaniği eklendi.
* **v1.1.0:** **Prolog** (Gün Batımı Dojosu eğitimi, 96 BPM mini ritim ısınması, 3. Komutan baskını ve Gece Sahnesi) eklendi.
* **v1.0.1:** İlk oynanabilir prototip — Orman & Köy platformer bölümü, Ritim Barı, Büyük Salon düellosu ve `WASD` + Ok tuşları desteği.

## Hackathon & Tasarım Ekibi (Emeği Geçenler)
* **[Emirhan Kavgacı](https://github.com/emirhankavgaci)** — Oyun Programlama, Sistem & Sahne Tasarımı, HTML5 Prototip Uygulaması
* **[Emre Onur (@SlyDragon01)](https://github.com/SlyDragon01)** — Orijinal Hikâye Fikri ve Anlatı Tasarımı
* **Perim Melisa Savaşoğlu** — Dünya Kurulumu & Karakter Geliştirme
* **Senem Berfin Şahin** — Pazar & Rakip Araştırması
* **Burak Şen** — Unity Geçişi & Teknik Planlama
* **Ahmet Can** — Kullanıcı Deneyimi & Oyuncu Akışı
* **Merve Barışık** — Oynanış Testi & Kalite Güvence
* **Özlem Göksun** — Ürün Konumlandırma & Sunum Desteği
> *Not: Prototip kodu, prosedürel görsel/ses üretimi ve metin düzenleme aşamalarında üretken yapay zekâ araçlarından destek alınmıştır.*
