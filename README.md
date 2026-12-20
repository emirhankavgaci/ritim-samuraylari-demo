# Ritim Samurayları (Prototip v1.0.1)

Samurayların kılıçla değil dans ve ritimle düello yaptığı bir evrende geçen, kan ve fiziksel şiddet içermeyen 2D platformer ve ritim oyunu prototipi. Game jam için geliştirilen bu demo, tek bir HTML dosyası üzerinde hiçbir harici görsel veya ses dosyasına ihtiyaç duymadan tarayıcıda çalışır.

## Hikaye Özeti

Dağların arasındaki küçük bir dojoda ritim geleneğiyle yetişen genç bir samurayın kız kardeşi, Kale Lordu'nun 3. Komutanı tarafından alıkonulur. Kahraman, kardeşinin yıllar önce dojodan ayrılmış eski öğretmeninin rehberliğinde kaleye doğru yola çıkar. Ancak bu yolculukta öğreneceği en büyük ders vuruşların kendisi değil, **ritmin içindeki boşluklar** olacaktır.

## Mevcut Sürümde Neler Var? (v1.0.1)

* **Bölüm 1 — Platformer (Sisli Orman & Köy):** Temel hareket, platform geçişleri, çevresel hikaye detayları, devriye gezen samuray muhafızları, **Ritim Barı (100/100)** ve yenilgi sonrası anında yeniden başlama mekaniği.
* **Bölüm 2 — Ritim Düellosu (Büyük Salon):** 4 yönlü ritim sistemi, kombo ve zamanlama geri bildirimi, sabit tempolu müzik senkronizasyonu ve ikili paslaşma sekansı.
* **Final Sekansı:** Müzikal geçiş (köydeki huzurlu ezginin karanlık marşa dönüşmesi), ani sessizlik kırılması ve "Bölüm 1 Sonu" kapanışı.
* **Bölüm Seçici:** Test ve sunum kolaylığı için üst panelden sahneler arası anında geçiş.

## Kontroller

| Bölüm | Hareket / Eylem | Tuşlar |
| :--- | :--- | :--- |
| **Platformer** | Sola / Sağa Hareket | `A` / `D` veya `Sol` / `Sağ Ok` |
| **Platformer** | Zıplama | `W`, `Space` veya `Yukarı Ok` |
| **Ritim Düellosu** | 4 Yönlü Ritim Vuruşu | `W` `A` `S` `D` veya `Ok Tuşları` |
| **Genel** | Diyalog Geçişi / Devam | `Space` veya `Enter` |

## Çalıştırma

* **Canlı Demo:** *(GitHub Pages veya itch.io linkini buraya ekleyebilirsin)*
* **Yerel Çalıştırma:** Depoyu indirip `index.html` dosyasını herhangi bir modern tarayıcıda açman yeterlidir. Ek kurulum veya sunucu gerektirmez.

## Teknik Yapı

* **Teknolojiler:** HTML5 Canvas, Vanilla JavaScript, CSS
* **Görseller:** Harici sprite gerektirmeyen prosedürel 2D siluet ve atmosfer çizimleri *(ilerleyen sürümlerde özel pixel art asset'lerle değiştirilmeye uygundur)*
* **Ses & Müzik:** Web Audio API ile gerçek zamanlı ve tamamen telifsiz olarak sentezlenen Japon pentatonik ezgiler ve ritim efektleri

## Sürüm Notları

* **v1.0.1:** Platformer bölümüne Ritim Barı, yeniden başlama döngüsü ve samuray muhafızları eklendi; platform yerleşimi düzenlendi; tüm kontroller `WASD` + `Ok Tuşları` olarak birleştirildi.
