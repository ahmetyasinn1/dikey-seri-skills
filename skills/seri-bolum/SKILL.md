---
name: seri-bolum
description: Süren bir dikey kısa video dizisinin (Reels, TikTok, Shorts) yeni bölümünü baştan sona üretir. Önceki oylamanın sonucunu alır, kültür araştırması yapar, izleyiciyi ilk 3 saniyede tutan ve yorum aldıran senaryoyu yazar, senaryoyu test eder, her karaktere kendi duygulu sesini verir, sesi bir dinleyen modele kontrol ettirir, sahneyi kurar, videoyu denetletir ve teslim eder. "Yeni bölüm", "B seçildi devam", "bölüm NN'i yap" isteklerinde kullan. Sıfırdan seri kurmak için seri-olustur skill'ini kullan.
---

# Seri bölümü (süren diziye yeni bölüm)

Kurallar tek bir Türkçe kanalın 12 bölümlük denemesinden çıktı (küçük örnek; örnekler o diziden): kısa (~40 sn) bölüme, izleyiciye soruyla açılışa ve karakterlerin kendi duygulu sesine geçince yorumlar sıfırdan bölüm başına 4'e çıktı, izleyici videoda daha uzun kaldı. Ayrıntı ve kaynaklar: `references/olcum.md`.

## Dosya düzeni (yoksa oluştur)
```
<seri>/SERI_DEFTERI.md        tek doğru kaynak: format (interaktif/düz akan), karakter ve SES kimlikleri, sayaçlar, kararlar, açık iplikler
<seri>/bolumNN/script.txt     senaryo (satır başına bir replik grubu, AD: öneki, [duygu] etiketi)
<seri>/bolumNN/kanca_kontrol.md, yayin.md, ses ve sahne dosyaları
<seri>/videolar/<seri>-NN.mp4 + aynı adla .txt
```
Defter yoksa önce seri-olustur skill'ini çalıştır (aynı repoda). Kazanan seçeneği kullanıcı söyler; söylemediyse sor.

## Sıra (hiçbir adım atlanmaz)
1. **Oku:** seri defteri, önceki bölümün senaryosu, kazanan seçenek. Sayaçlar (gün, kasa) defterden okunur, bölüm sonunda deftere yazılır; ekranda rozet olarak görünür, seslendirilmez. Format (interaktif/düz akan) defterde yazar.
2. **Kültür araştırması (senaryodan ÖNCE):** "Bu durum Türkiye'de gerçekte nasıl yaşanır, insanlar nasıl konuşur, kurallar ne der?" 2-3 madde bul, kaynağıyla deftere yaz. Kültür davranışta ve sözde görünür, dekorda değil.
3. **Senaryo** (aşağıdaki kurallar) → `script.txt`.
4. **Test:** kanca kontrolü + üç izleyicili panel + başka bir modelin görüşü (aşağıda). Düzelt.
5. **Ses** üret, satır satır dinleyen modele kontrol ettir, tutmayanı yeniden üret.
6. **Sahne** kur, kontrol kareleri al, tam render.
7. **Video denetimi:** sesli izleyen modele izlet, iddiaları karelerle doğrula, düzelt.
8. **Teslim listesi** (sonda).

## Senaryo kuralları
**Süre ve tempo**
- 38-45 sn, ~90-100 kelime, konuşma 2,2-2,4 kelime/sn (gerekirse sesi 1,04-1,08 hızlandır, kredi gerekmez).
- Gerekçe: 60-110 sn'lik bölümlerde izleyicinin yarısı 7-8. sn'de gidiyor, sonuna kadar izleyen %3 kalıyordu.

**İlk 10 saniye (en önemli kısım; izleyicilerin çoğu diziyi hiç görmemiş)**
| Saniye | Ne olur |
|---|---|
| 0-3 | 1. satır: "sen" sorusu (≤7 kelime ≈ 2,5-3 sn) |
| 3-8 | 2.-3. satır: bölümün en sert anı |
| 8-15 | gerekirse tek nefes özet + oylama sonucu |
- **1. satır:** izleyiciye soru, en fazla 7 kelime, "sen" ile: "Sen olsan küs olduğun babanı arar mıydın?" Herkesin yarım saniyede cevabı olmalı. Bölümün kararına bağlı olsun.
- **3-8. sn:** bölümün EN SERT anı (tek başına anlaşılan bir şok, bir replik). Örnek: "Benim babam yok!", "Babam öldü mü?"
- **Özet en fazla bir nefes** ve 10. sn'den sonra: "Kız dün karşıma kafe açtı. Babasına söyledim, sen öyle istedin." Oylama sonucu böyle "sen" diye verilir; "Yorumlar konuştu: B" ile açılmaz.
- Yasak açılışlar: "Biraz sonra...", "Ama önce baştan anlatayım", "Gün 8, kasa 26.150" (bu bilgiler ekranda yazar), sakin tanıtım cümlesi.
- Önceki bölümü bilmeyi gerektiren kelimeyle başlama ("liste dedin", "kargocu").

**Gövde**
- İyi ve kötü olaylar dönüşümlü; en az bir aksilik, aksilik kararı doğurur.
- Her yan karakter kendi ağzından konuşur (`AD: [duygu] ...`), anlatıcı aktarmaz.
- Kim kimin babası, kim kimdir ilk göründüğünde netleşsin ("Babası, Necdet Abi."). Aynı kelimeyi (ör. "babam") iki farklı kişi için arka arkaya kullanma.
- Duygu etiketleri senaryoda Türkçe: `[sinirli] [üzgün] [heyecanlı] [fısıltı]` (seslendirilmez, altyazıda görünmez). Sese geçerken İngilizce yönlendirme etiketine çevrilir ve anlama göre inceltilir:
  | Senaryo | TTS etiketi örnekleri |
  |---|---|
  | `[sinirli]` | `[furious]`, `[bitter]`, `[angry, voice shaking]` |
  | `[üzgün]` | `[sad]`, `[heartbroken]`, `[voice breaking]` |
  | `[heyecanlı]` | `[shocked]`, `[excited]`, `[panicked, gasping]` |
  | `[fısıltı]` | `[whispering]`, `[whispering, pleading]` |
  | etiketsiz anlatı | `[curious]`, `[tense]`, `[guilty]`, `[hushed]` |
- Orta noktada (%40-50) görsel yorum çubuğu ve sessiz paylaşım kartı ("... birine gönder") için yer bırak.

**Son**
- İnteraktif: A/B iki seçeneğin de bedeli olsun (A dükkânı kurtarır ama adamı kaybettirir; B tersi). Bir seçenek bedava ise herkes onu yazar, tartışma olmaz.
- "Sen olsan ne yapardın? Yoruma A ya da B yaz." ile biter. Kararın üstünde biter: sonra "Takip et", "yarın..." cümlesi yok (izleyicinin çoğu orada gidiyordu).
- Düz akan dizide son satır cevabı tahmin edilemeyen tek bir merak sorusu.
- Bölüm bir gizli ipucu taşır (ekranda 1-2 sn görünen yazı/nesne); karşılığı ileride gelir, deftere yazılır.

## Senaryo testi
- **Kanca kontrolü** (`references/kontrol-listesi.md`): rapor `kanca_kontrol.md`, son soru puanı ≥7.
- **Üç izleyicili panel** (alt ajan, ucuz model yeter): diziyi hiç bilmeyen 16 yaşında, 24 yaşında oyuncu, 35 yaşında esnaf. Hangi satırda kaydırır, A mı B mi yazar, neden. Panel "yabancı burada kopar" diyorsa o satırı değiştir.
- **İkinci görüş:** başka bir model (ör. Gemini, orta seviye; en ucuzu da en pahalısı da değil) aynı soruları cevaplasın. İkisi aynı yeri gösteriyorsa kesin düzelt.

## Ses
- Ses kimlikleri defterdeki karakter tablosunda (ses adı + kimliği); yeni karakterin sesi seçilince oraya kilitlenir.
- Duygu gereken her satır, duyguyu yönlendiren İngilizce etiketle ve etiketi anlayan TTS modeliyle üretilir (ElevenLabs'te `eleven_v4`): `[whispering, pleading] Yarın dönüyorum. Babama sakın söyleme.` Etiketsiz eski modeller fısıltı/panik veremiyor (dinleyen model 2-3/10 verdi; etiketli ve karakterin kendi sesiyle 9/10).
- Anlatıcı metnini tek parça üret, kelime zamanlarıyla cümlelere böl; böylece ses rengi bölümde değişmez.
- Seslendirilen harfleri kontrol et: `A:` İngilizce "ey" okunabiliyor. Gerekirse yazımı değiştir ("Aa:") ya da doğru okunmuş bir "A" kaydını araya ekle, sonra tekrar dinlet.
- Hangi hesaptan/krediden üretileceğini kullanıcı belirler; bilmiyorsan sor. Kullanıcının onayı olmadan yeni ses kredisi harcama; görsel düzeltme için sesi asla yeniden üretme.
- **Dinletme:** ses bitince sesi dinleyebilen bir modele (ör. Gemini) satır satır sor: "Bu satır fısıltı olmalı; olmuş mu? 1-10, gerekçe; telaffuz hatası, tık, kesik var mı?" OLMAMIŞ satırları yeniden üret. Modelin iddiasını (ör. "iki farklı ses var") mantıkla sına; uydurabilir.

## Sahne ve görüntü
Bu skill render motorundan bağımsızdır (3D sahne, 2D animasyon, görsel montaj olabilir); projenin kendi motorunu ve komutlarını kullan. Yöntem: senaryo satırlarını ses zamanlarına bağla (satır başlangıç/bitiş saniyesi), her satıra bir çekim yaz, önce kontrol kareleri al, sonra tam render.
- **0. kare:** bölümün sorusuna ait karakterin ekranı dolduran yüz yakın planı, kamera 0. karede hareket halinde (yaklaşma ya da hafif sarsıntı). Siyah/beyazdan açılma yok.
- **İlk 2-3 sn:** ekranda 3-5 izleyici tepkisi baloncuğu ("Asla!", "Babadır, affederim"); kullanıcı adı yok, örnek tepki olarak. Üst bilgi şeridi (GÜN/KASA) 2. satırdan sonra.
- **Donuk kare yok:** her 1-1,5 sn'de bir değişiklik (kesme, kamera, ifade, kol pozu, yazı). Uzun kararda poz ve yüz 10-12 karede bir değişsin; kısa kesmelerle karakterler arasında gidilsin.
- **Cümle neyi söylüyorsa ekranda o:** "kamyon yanaştı" → kamyon gelir; "20 bilgisayar" → kutular sayılır; "kepengi indirdi" → kepenk iner. Ekrandaki sayaç sesle aynı anda doğru sayıya ulaşsın.
- **Mantık:** sırrı bilmemesi gereken karakteri, sırrın sahibiyle aynı karede arkada gösterme. Yeni karakter ilk göründüğünde ekranda adı yazsın ("BABASI: NECDET").
- **Okunurluk:** kısa ekran etiketleri (≤4 kelime) koyu yarı saydam zeminde; duvar tabelasının üstüne binmesin. Altyazı ağzı kapatmasın (yükseklik ~%76); yorum çubuğu altyazının altında ayrı dursun. A/B kartları ekranın üst yarısında, yüzlerin üstünde değil.
- Duygusal anda atmosfer: gece ışığı, yağmur, yaş damlası; her aksiyonun kendi ses efekti (kapı, darbe, vınlama, kalabalık sesi değil).
- Kontrol kareleri: her satırdan 2-3 kare al, tek sayfada bak; kadrajdan taşan yüz, kesilen yazı, boş kare ara.

## Video denetimi
- Bitmiş videoyu sesli izleyebilen modele izlet: ilk 10 sn'de yabancı nerede kaydırır; kadraj, yazı çakışması, söylenen-görünen uyumu, donuk an, ses dengesi; yayına engel var mı; 10 üzerinden puan.
- İddiaları kontrol karelerinde doğrula (model saniyeleri ve "kafası kesik" gibi detayları uydurabiliyor). Gerçek olanları düzelt, yeniden render et, son halini bir kez daha izlet.
- Kota/maliyet: orta seviye modeli tercih et; kota dolarsa yedek modele geç ve kullanıcıya söyle.

## Teslim listesi ("bitti" demeden hepsi)
1. Video + aynı adla senaryo `.txt` teslim klasöründe.
2. Yayın paketi (`references/yayin.md`): platforma göre başlık, açıklama, **5 ilgili etiket**, sabit yorum (teori sorusu + gizli ipucu imi), kapak metni (3-5 kelime), ilk saat cevap şablonları, paylaşım cümlesi.
3. Defter: sayaç satırı, karar tablosu ("Bekliyor"), açık iplikler, kültür notları, gizli ipucu, **tam senaryo metni**.
4. **Drive:** defterdeki `Drive yükleme` satırına bak.
   - **Satır yoksa** (bu seride ilk kullanım) bir kere sor: "Her bölümü Google Drive'a yükleyip herkese açık link vereyim mi?" Cevabı deftere yaz (`evet` / `hayır`).
   - **`evet`:** her bölümde sormadan video + senaryoyu yükle, ikisini de "bağlantıya sahip olan herkes görüntüleyebilir" yap, linkleri rapora yaz.
   - **`hayır`:** yükleme ve bir daha sorma. Kullanıcı kendisi "yükle" derse yükle ve satırı `evet` yap; "artık yükleme" derse `hayır` yap.
   - Önceki bölümün dosyalarını yalnız kullanıcı bunu kalıcı kural olarak söylediyse çöpe taşı; kalıcı silme yok.
5. Kısa rapor: süre, sayaç başı/sonu, yeni A/B, puanlar, linkler, harcanan ses kredisi, kalan kredi, doğrulanmayan noktalar.

**Yayından sonra (teslim şartı değil):** kullanıcıdan rakam iste: 3. ve 8. saniyede kalan %, sonuna kadar izleyen %, yorum, gönderme (paylaşım) sayısı; `olcum.md` tablosuna yaz.

## Ölçüm döngüsü
Bu skill'in kuralları başlangıç düzenidir. Ondan sonra her bölüm bir deneydir: bu düzenin üstüne aynı anda tek şeyi değiştir ve `olcum.md` tablosuna yaz. Sıradaki kaldıraçlar: gönderme/paylaşım (Instagram'da takipçi olmayanlara ulaşmanın ana sinyali), TikTok'a bölüm numarası olmadan tek başına duran birleşik sürüm, deneme (trial) Reels ile iki farklı açılışı karşılaştırma.
