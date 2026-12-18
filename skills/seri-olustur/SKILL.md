---
name: seri-olustur
description: Sıfırdan dikey kısa video dizisi (Instagram Reels, TikTok, YouTube Shorts) kurar. Format seçimi (izleyicinin oyladığı A/B interaktif dizi mi, düz akan gizem dizisi mi), öncül testi, kademeli bölüm planı (7 bölümde kapanabilen ilk perde), karakter ve ses kartları, mekân kartları, seri defteri ve 1. bölüm kuralları. Yeni seri, yeni dizi fikri, "seri kuralım", "yeni hikâye serisi" isteklerinde kullan. Süren bir dizinin yeni bölümü için seri-bolum skill'ini kullan.
---

# Seri oluştur (sıfırdan dikey dizi)

Türkçe, yüzsüz (faceless), çizgi/3D karakterli, seslendirmeli dikey diziler için. Kurallar tek bir Türkçe kanalın 12 bölümlük denemesinden (örnekler o diziden) ve platform araştırmasından çıktı; kanıtın ne kadar sağlam olduğu `references/olcum.md` içinde.

## 0. Önce kullanıcıya sor (en fazla 5 soru, hepsi birden)
1. Hangi platform öncelikli? (Instagram Reels / TikTok / Shorts)
2. Format: **interaktif** (her bölüm sonunda A/B oylaması, yorumlar hikâyeyi yönetir) mi, **düz akan** (gizem, kurallar, kitap uyarlaması; her bölüm merak sorusuyla biter) mı?
3. Konu ya da his: aile dramı, gizem/korku, dönüşüm/meydan okuma, tarih?
4. Ses ve çizim için elde ne var? (TTS hesabı ve kredisi, render motoru)
5. Her bölümü Google Drive'a yükleyip herkese açık link vereyim mi? (evet/hayır) Cevabı defterdeki `Drive yükleme` satırına yaz; seri boyunca bir daha sorulmaz. Cevap gelmezse satırı yazma, yükleme de yapma; seri-bolum ilk teslimde sorar.
Cevaplanmayan her madde için varsayılan: platform Instagram Reels; konu aile/ilişki dramaysa interaktif, gizem/korku/uyarlamaysa düz akan; araçlar sonradan sorulur. Verilen cevabı varsayılanla ezme.

## 1. Format seçimi
| | İnteraktif A/B | Düz akan |
|---|---|---|
| Ne zaman | Kişisel, kimlik/vicdan kararları olan konu (aile, para, dürüstlük, aşk) | Kurallı gizem, korku, uyarlama; cevabı izleyici bilemez |
| Yorum | Yüksek: "A/B" tek kelime, herkesin fikri var | Teori sorusu ile orta |
| Risk | Karar sıkıcı (işletme, mevzuat) olursa yorum gelmez | Merak düşerse izleyici bırakır |
| Platform (gözlem) | Instagram'da (yetişkin, dram seven kitle) iyi çalıştı | TikTok/Shorts'ta genç kitle; dram konuları zayıf kaldı |
Platform satırı tek kanalın gözlemidir, genel kural değil. Seçimi kullanıcıya gerekçesiyle öner.

## 2. Öncül testi
Ortak (ikisi de şart):
- Tek cümleyle anlatılıyor ve yabancı biri 2 saniyede anlıyor mu? (ör. "30 günde kapalı bir internet kafeyi açacağım.", "Asansör her gece yeni bir kural yazıyor.")
- Ekranda görünür bir sayaç var mı? (gün, kasa, kural numarası, gece)

**İnteraktif** için ek (3'ten 2'si):
- Kararlar **kişisel ve kimliğe dair** mi? İzleyici yarım saniyede cevap verebilmeli: babaya yalan mı doğru mu, kendi adın mı para mı. Mevzuat, işletme, teknik detay kararı OLMAZ; arka planda kalır.
- İyi ve kötü olaylar dönüşümlü gelebilir mi? Her bölümde en az bir aksilik.
- Büyük bir final var mı? (açılış günü, buluşma)

**Düz akan** için ek (3'ten 2'si):
- Tek bir büyük soru var mı ve cevabı tahmin edilemez mi? ("Kuralları kim yazıyor?")
- Her bölüm bir ipucu verip yeni bir soru açabiliyor mu?
- İzleyiciye "sen olsan" diye sorulabilecek kişisel an var mı? (kuralı çiğner miydin, kapıyı açar mıydın)

Türkiye riski: siyaset, din, göç, gerçek kişi/marka, şiddet övgüsü yok. Telifli eser yok; yalnızca kamu malı metinler uyarlanır.

## 3. Kademeli plan (tutmayan seriyi sonuna kadar sürdürme)
- Toplam 20 bölüm planla ama **ilk perde 7 bölüm** olsun. 7. bölümün iki sonu yazılır:
  - **Son A (final):** küçük sorunlar çözülür, duygusal kapanış, "hikâye burada biter".
  - **Son B (devam):** büyük yeni sorun açılır.
- Karar noktaları (ölçü: 1.000 izlenme başına yorum, 8. saniyede kalan %, gönderme sayısı; izlenme sayısı tek başına yanıltır, çünkü ilk dağıtım her videoda benzer):
  - **K1 (3. bölüm sonrası):** üç bölümde de yorum yoksa ve 8. saniyede kalan %30'un altındaysa kancayı değiştir (seri-bolum kuralları), konuyu değil.
  - **K2 (6. bölüm sonrası):** 4-6. bölümler 1-3'ten iyi değilse 7'de Son A ile bitir; iyiyse Son B.
  - Bu eşikler varsayılandır; kullanıcı rakam verirse onunkini kullan.
- **Düz akanda Son A** ana soruyu cevaplar ve tek küçük bir kapı aralık kalır ("Ama kapı hâlâ açık"); böylece "merakla biter" kuralı da korunur.
- **Düz akanda ipucu çizelgesi** yaz: her bölüm hangi ipucunu verir, hangi sahte iz, ana sorunun cevabı hangi bölümde. Bölüm sonu merak türleri: yeni kural/soru, geri dönen kayıp, ters köşe, kendi yazısını görmek gibi kimlik şoku.
- Her perdeye "ana sorun + 3-4 küçük düğüm" yaz. Açık iplikleri numarala.

## 4. Karakter kartları
Her karakter için: ad, yaş, görünüş (render motorunun karakter tanımı, renk kodlarıyla), kişilik, 2-3 huy (her göründüğünde biri olayı yönlendirir), ses.
- **Başrol (anlatıcı) tek ses**, tüm bölümlerde aynı. Kullanıcının seçtiği başrol sesi varsa onu kullan.
- **Her yan karakterin kendi sesi** olsun; anlatıcı onların sözünü aktarmasın. (Tek kanalda gözlem: yan karakter kendi sesiyle ve duygu etiketli modelle konuşunca, dinleyen modelin duygu puanı 3/10'dan 9/10'a çıktı.)
- Ses seçimi: dilin kendi kütüphane seslerinden, karakterin yaşına ve cinsiyetine göre; deneme cümlesini dinleyen bir modele ya da kullanıcıya dinlet. Duygu etiketi anlayan bir TTS modeli tercih et (ör. ElevenLabs `eleven_v4`).
- Sesler seçilince deftere kilitlenir, sonra değişmez.

## 5. Mekân kartları
Her mekân bir kez tarif edilir (ad, renkler, tabela yazısı, ışık: gün/gece/iç mekân) ve bölümlerde aynen kullanılır. Hikâyede geçen her nesne ekranda gerçekten çizilebilmeli ("masada" diyorsa masa çizilir). Dramada gece/yağmur gibi atmosfer duygusal anlar için saklanır; gizem/korkuda temel atmosferdir, orada duygusal anı ışık değişimi ve sessizlik taşır.

## 6. Seri defteri (tek doğru kaynak)
`SERI_DEFTERI.md` oluştur (şablon: `references/defter-sablonu.md`): öncül, karakter ve ses kartları, sayaç defteri (ör. kasa), karar geçmişi tablosu, açık iplikler, kültür notları, gizli ipuçları, her bölümün tam senaryosu. Defter başka dosyayla çelişirse defter kazanır.

## 7. 1. bölüm kuralları
1. bölüm diziyi hiç bilmeyen herkese yazılır ve en güçlü bölümdür. Süre ~40-45 sn. seri-bolum skill'inin bütün kurallarını uygula (bu repoda, `../seri-bolum`); ek olarak:
- İlk cümle öncülü "sen" sorusuna çevirir, en fazla 7 kelime:
  - İnteraktif: "Sen olsan son paranla dükkân açar mıydın?"
  - Düz akan: "Asansör sana kural yazsa, uyar mıydın?"
- 3-8. saniyede öncülün bedeli ya da tehlikesi görünür (para, süre, risk; kaybolan komşu, çiğnenen kural).
- İnteraktifse ilk A/B sonda: "Yorumlara A ya da B yaz, en çok yazılan yarın olacak." Düz akansa son satır teori sorusu: "Sence kuralları kim yazıyor?"
- Bir gizli ipucu (tekrar izletir) ve bir sessiz paylaşım kartı ("... birine gönder") koy; Instagram'da takipçi olmayanlara açılmanın ana sinyali gönderme.
- Profilde dizi akışı kolay bulunsun: her bölümde aynı rozet (BÖLÜM N / GÜN N) ve renk.

## 8. Çıktı
- `SERI_DEFTERI.md`, `PLAN.md` (20 bölüm, perdeler, karar noktaları, 7. bölümün iki sonu), karakter/ses/mekân kartları, 1. bölüm `script.txt`.
- Kullanıcıya kısa özet: format ve gerekçe, öncül, 7 bölümlük ilk perde, açık sorular.
Sonraki bölümler için `seri-bolum` skill'ine geç.
