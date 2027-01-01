# Sinema Odası günlüğü

## 2026-11-09
- Yeni komutlar: `yakindasec|N` (Yakında ekranındaki N. filmi açar), `ajandaac|N` (ajandanın N. satırını açar), `sahnesec|Ankara` ya da `sahnesec|konser` (Sahne ekranında şehir/tür seçer).
- Durum bilgisi genişledi: Yakında ekranında vizyon listesi ve ajanda, Sahne ekranında seçili şehir/tür ve biletçi adları Finduk'a bildirilir.
- Robot tarafında yalnızca KISILIK komut listesi ve sinemaMi anahtar kelimeleri (vizyon, sahne, ajanda, yakinda) güncellendi.
- Nasıl denenir: "Finduk, yakında vizyona girecek ilk filmi aç" ya da "Sahne'de Ankara'yı seç". Sahte DOM (jsdom) ile denendi; gerçek telefonda denenmedi.

## 2026-11-10
- Rafım ekranı genişledi: `rafsec|N` (raftaki N. filmi açar), `rafara|metin` (rafta arar, boş metin aramayı temizler), `rafsirala|yeni/puan/yil/ad`, `rafmenu|biz/atolye/pasaport/gunluk/yil/gorev/rozet` (Rafım'daki bölümleri açar; sadece görüntüleme).
- Durum bilgisi: açık raf sekmesi, sıralama, üç rafın film sayıları ve raf araması Finduk'a bildirilir.
- Hata düzeltme: sinemaMi'de dizi 20 anahtar kelimeydi ama döngü 16'ya kadardı (vizyon, sahne, ajanda, yakinda hiç denenmiyordu); dizi 24 kelimeye çıkarıldı (pasaport, rozet, gunluk, gorev eklendi), döngü 24.
- Nasıl denenir: "Finduk, rafımı puana göre sırala" ya da "Finduk, rozetlerimi aç". Sahte DOM (jsdom) ile denendi; gerçek telefonda ve robotta denenmedi.

## 2026-11-11
- Yeni komutlar: `neizlesem|gul;kisa;cift` ("3 soruda film seç" penceresini açıp ruh hali, süre, kiminle sorularını cevaplar; eksik yazılırsa o adımda durur), `nebaska` (aynı seçimle başka 6 film), `nebastan`, `ovsec|N` (açık penceredeki N. filmi açar), `filmgecesi` (açık biletin film gecesi menüsü), `kadifesor` (açık yapımı Kadife'ye sorar).
- Durum bilgisi: açık pencerenin adımı, seçenekleri, önerilen filmler ve film gecesi menüsü Finduk'a bildirilir. `kapat` artık açık pencereyi de kapatır.
- Nasıl denenir: "Finduk, gülmek istiyorum, kısa bir film, ikimiz izleyeceğiz". Sahte DOM (jsdom) ile denendi; gerçek telefonda ve robotta denenmedi.

## 2026-11-12
- Yeni komutlar: `eslestir|ayni film` (birlikte film eşleştirme penceresini aynı telefon modunda açar; `eslestir|dizi` dizi seçer, sadece `eslestir` mod seçimine kadar açar), `begen` / `gec` (eşleştirme kartını beğenir ya da geçer), `oyla|izleyecek` ya da `oyla|kadife` (3 adaylı oylama penceresini açar, adaylar `ovsec|N` ile işaretlenir), `kadifeses|ac` / `kadifeses|kapat` (Kadife'nin sesli yanıtı).
- Güvenlik: WhatsApp ile gönderen düğmeler `dugme` komutuyla basılamasın diye YASAK listesine whatsapp, gönder, bildir, paylaş, yedekle eklendi; oylama/eşleştirme gönderimini kullanıcı kendisi yapar.
- Durum bilgisi: eşleştirme kartında görünen yapım ve oylamada seçilen adaylar bildirilir. sinemaMi dizisi 28 kelime (esles, oylama, kartta, secilen eklendi), döngü 28.
- Nasıl denenir: "Finduk, Demet'le film eşleştirelim, aynı telefondayız". Sahte DOM (jsdom) ile denendi (aday yüklenmesi ağ olmadığı için denenemedi); gerçek telefonda ve robotta denenmedi.

## 2026-11-13
- Yeni komutlar (Keşfet ekranı): `salon|netflix,hbo` (Salonlarım'da sadece yazılan platformlar açık kalır), `salon|hepsi`, `salon|+hbo` / `salon|-prime` (tek platformu açar/kapatır), `salonyeni|ac` / `salonyeni|kapat` (sadece son 1 yılın yapımları), `paketsec|N` (Paketinde yeni çıkanlar şeridindeki N. yapım), `zevksec|N` (Senin zevkine göre şeridindeki N. yapım), `kadifeayar` (Kadife ayarlarını açar, sadece gösterir).
- Durum bilgisi: açık/kapalı salonlar, Yeni modu, iki şeridin yapım adları ve Kadife ayarları açıksa Kadife'nin zevk notları Finduk'a bildirilir.
- Robot tarafı: yalnızca KISILIK komut cümlesi ve sinemaMi (28 → 32 kelime: salon, paketim, zevk, platform; döngü 32).
- Nasıl denenir: "Finduk, sadece Netflix ve HBO açık kalsın" ya da "Senin zevkine göre ilk filmi aç". Sahte DOM (jsdom) ile salon komutları denendi (bu sırada "salon" sınıf adındaki "on" harflerinden doğan bir hata bulunup düzeltildi); gerçek telefonda ve robotta denenmedi.

## 2026-11-14
- Yeni komutlar: `benzer|N` (açık biletteki "Buna benzeyenler" şeridinin N. yapımını açar), `seri|N` (açık filmin serisindeki N. filmi açar; zaten açık olanı atlar).
- Durum bilgisi: açık biletin benzer yapımları ve serinin filmleri (şu an açık olan işaretli) Finduk'a bildirilir.
- Robot tarafı: yalnızca KISILIK komut cümlesi ve sinemaMi (32 → 34 kelime: benzer, seri; döngü 34). Süslü parantez farkı değişmedi (6).
- Nasıl denenir: "Finduk, buna benzeyen ilk filmi aç" ya da "Serinin ikinci filmini aç". Sahte DOM (jsdom) ile denendi; gerçek telefonda ve robotta denenmedi.

## 2026-11-15 — BÜYÜK GÜNCELLEME
- Yeni komutlar: `gecehazirla|gul;kisa;cift` (çok adımlı: "3 soruda film seç"i cevaplar, ilk önerilen filmi açar, film gecesi menüsünü getirir; `;2` ile ikinci öneri, sona `;fragman` ile fragman da başlar), `rafac|favori;2` / `rafac|izlenecek;Inception` / `rafac|izlenen;1` (raf sekmesini açıp sıraya ya da film adına göre filmi açar).
- Durum bilgisi: yeni "Alışkanlıkların" bölümü (en çok izlenen/favori türler, puan ortalaması, son izlenenler, 5 yıldızlılar, son favoriler, izlenecek sayısı) ve açık biletteki senin puanın/notun; durum metni sınırı 1800 → 2300 karakter.
- Hata düzeltme: `puanla|8` gibi 1-10 puanlar 5 yıldıza çevrilir (önceden 5'ten büyük puan sessizce işe yaramıyordu).
- Robot tarafı: yalnızca KISILIK komut cümleleri (sinemaMi aynı, 34 kelime). Süslü parantez farkı değişmedi (6).
- Nasıl denenir: "Finduk, film gecesi hazırla, gülmek istiyoruz, kısa, ikimiz" ya da "Finduk, favorilerimden ikincisini aç" / "Ne tür filmleri seviyorum?". Sahte DOM (jsdom) ile rafac ve alışkanlık bilgisi denendi; gecehazirla'nın sonuç aşaması (ağ gerektiriyor) ve gerçek telefon/robot denenmedi.

## 2026-11-16
- Yeni komutlar (Kadife): `kadifeoner|N` (Kadife'nin sohbetteki önerdiği N. devam çipine basar; Kadife yazıyorsa basmaz), `kadifehava|esprili/ciddi/uzun/samimi` (Kadife'nin konuşma havasını ayarlar; sadece bu ayarı yazar, Gemini anahtarına ve verilere dokunmaz).
- Durum bilgisi: Kadife ekranında Kadife'nin havası, sesinin açık/kapalı olduğu, yazıp yazmadığı ve önerdiği devam çipleri Finduk'a bildirilir.
- Robot tarafı: yalnızca KISILIK komut cümlesi (sinemaMi aynı, 34 kelime). Süslü parantez farkı değişmedi (6).
- Nasıl denenir: "Finduk, Kadife daha esprili olsun" ya da "Kadife'nin ilk önerisine bas". Sahte DOM (jsdom) ile hava komutu ve durum metni denendi; çip tıklaması jsdom'da Kadife meşgul göründüğü için denenemedi; gerçek telefon/robot denenmedi.

## 2026-11-17
- Yeni komut (Sahne): `biletci|N` ya da `biletci|Biletix` (Sahne ekranındaki N. biletçiyi / adını içeren biletçiyi açar; telefon tarayıcısı açılır pencereyi engellerse açılmayabilir). `sahnesec` artık tek seferde birden fazla seçim alır: `sahnesec|konser;Ankara`.
- Durum bilgisi: Sahne'deki biletçiler artık numaralı bildirilir (1) Bubilet ...).
- Robot tarafı: yalnızca KISILIK komut cümlesi (sinemaMi aynı, 34 kelime; "biletci" zaten "bilet" ile yakalanır). Süslü parantez farkı değişmedi (6).
- Nasıl denenir: "Finduk, Ankara'da konserlere bak" ya da "İkinci biletçiyi aç". Sözdizimi node ile denendi; jsdom ile denenmedi, gerçek telefon/robot denenmedi.

## 2026-11-18
- Yeni komutlar: `oyuncu|2` / `oyuncu|Ayşe` / `oyuncu|yonetmen` (açık biletteki oyuncunun ya da yönetmenin kişi kartını açar), `kisifilm|N` (açık kişi kartındaki N. yapımı açar).
- Durum bilgisi: oyuncular artık numaralı ve rolleriyle, yönetmen ve açık kişi kartı (ad, kısa biyografi, kişinin işleri) Finduk'a bildirilir.
- Robot tarafı: yalnızca KISILIK komut cümlesi (sinemaMi aynı, 34 kelime; "oyuncu" zaten var). Süslü parantez farkı değişmedi (6).
- Nasıl denenir: "Finduk, ikinci oyuncuyu aç" sonra "Onun üçüncü filmini aç". Sahte DOM (jsdom) ile oyuncu/yönetmen/kisifilm ve kişi kartı durumu denendi; açık biletteki oyuncu durum satırı ve gerçek telefon/robot denenmedi.

## 2026-11-19
- Yeni komut: `gorevkadife` (açık "Bu ayın görevleri" penceresinde Kadife'den yapım önerisi ister). Hata düzeltme: `kapat` artık Rozetlerim penceresini de kapatıyor (önceden sadece ana ekrana dönüp pencere açık kalıyordu).
- Durum bilgisi: Rafım ekranında bu ayın görevleri (n/hedef) ve kazanılan rozet sayısı/adları; görev ya da rozet penceresi açıkken ayrıntılı ilerleme ve sıradaki rozetler Finduk'a bildirilir.
- Robot tarafı: yalnızca KISILIK komut cümlesi (sinemaMi aynı, 34 kelime; "gorev" ve "rozet" zaten var). Süslü parantez farkı değişmedi (6).
- Nasıl denenir: "Finduk, bu ayın görevlerini aç, sonra Kadife'den öneri iste" ya da "Rozetlerimi aç, kaç tane kazandım?". Sahte DOM (jsdom) ile görev/rozet açma, durum metni ve kapat denendi; gerçek telefon/robot denenmedi.

## 2026-11-20
- Yeni komutlar: `durak|N` / `durak|Fransa` (açık Sinema Pasaportum penceresinde "Sıradaki duraklar"dan birine basar; çıkan filmler `ovsec|N` ile açılır), `gunlukgun|7` (Sinema Günlüğüm takviminde o günün izlenenlerini açar), `gunlukay|onceki` / `gunlukay|sonraki` (takvimde ay değiştirir).
- Durum bilgisi: Pasaport damgaları (ülke, yapım sayısı), sıradaki duraklar ve günlük ayı/izlenen günler (yapım sayısıyla) Finduk'a bildirilir.
- Robot tarafı: yalnızca KISILIK komut cümlesi (sinemaMi aynı, 34 kelime; "pasaport" ve "gunluk" zaten var). Süslü parantez farkı değişmedi (6).
- Nasıl denenir: "Finduk, sinema pasaportumu aç, sonra Japonya durağına bas" ya da "Günlüğümü aç, geçen aya git". Sahte DOM (jsdom) ile üç komut ve durum metni denendi; gerçek telefon/robot denenmedi.

## 2026-11-21
- Yeni komut: `duello|2` / `duello|Inception` (açık BİZ penceresindeki Puan düellosundan N. filmi ya da adını içeren filmi açar; BİZ penceresi `rafmenu|biz` ile açılır).
- Durum bilgisi: BİZ ekranında zevk uyumu yüzdesi, puan düellosu satırları (numaralı) ve özel günler Finduk'a bildirilir.
- Robot tarafı: yalnızca KISILIK komut cümlesi (sinemaMi aynı, 34 kelime; "biz" ve "rafmenu" zaten var). Süslü parantez farkı değişmedi (6).
- Nasıl denenir: "Finduk, Biz ekranını aç, uyumumuz kaç?" sonra "İlk düelloyu aç". Yalnızca sözdizimi node ile denendi; jsdom yok, gerçek telefon/robot denenmedi (BİZ ekranı için eşin rafının telefonda olması gerekir).

## 2026-11-22 — BÜYÜK GÜNCELLEME (Sinema Atölyesi + Yıl Hikâyem)
- Yeni komutlar: `atolyeac|Inception;atmosfer` (tek seferde Rafım'dan Sinema Atölyesi'ni açar, filmi seçer, istenen bölümü açar: atmosfer, muzik, yonetmen, harita, duello), `atolyefilm|2` / `atolyefilm|Amelie` (atölyede film seçer), `atolyemod|harita` (seçili filmle bölüm açar; `atolyemod|degistir` filmi değiştirir), `hikaye` (Yıl Hikâyem'i açar), `hikaye|ileri` / `hikaye|geri` / `hikaye|3` (sayfa gezer). `kapat` artık Yıl Hikâyem'i de kapatıyor.
- Durum bilgisi: atölyede seçilebilir filmler (numaralı), seçili film ve bölümler; Atmosfer durumu; Yıl Hikâyem'in hangi sayfada olduğu ve sayfa metni; alışkanlıklara "bu yıl N yapım izledin (film/dizi)" eklendi (sınır 520 → 620).
- Robot tarafı: yalnızca KISILIK komut cümlesi ve sinemaMi'ye "atolye", "yil hikaye" kelimeleri (34 → 36, döngü sınırı da 36). Süslü parantez farkı değişmedi (6).
- Nasıl denenir: "Finduk, Amelie ile atölyede atmosferi aç" ya da "Yıl hikâyemi aç, sonraki sayfa". Gerçek Chromium + sahte raf verisiyle atolyeac, atolyefilm, atolyemod, hikaye ve kapat denendi (internet yoktu: harita/müzik gerçek yüklemeleri ve gerçek telefon/robot denenmedi). Önerilen: "Seansa ekle" (takvim dosyası indirir) bilerek eklenmedi.

## 2026-11-23
- Yeni komut: `filtreac` (Keşfet'te Filtre penceresini açar, uygulamaz; `kapat` vazgeçer). `filtre|...` sağlamlaştı: "90'lar" gibi kesme işaretli seçenekler `yil=90lar` ya da `yil=90` ile bulunur, `ne=dizi` de kategori olarak çalışır, boş değer yok sayılır.
- Durum bilgisi: Filtre penceresi açıkken her filtrenin (ne izleyelim, tür, oyuncu, süre, kimle, platform, yıl, puan) şu anki değeri ve seçenekleri Finduk'a bildirilir.
- Robot tarafı: yalnızca KISILIK komut cümlesi (sinemaMi aynı, 36 kelime; "filtre" zaten var). Süslü parantez farkı değişmedi (6).
- Nasıl denenir: "Finduk, filtreleri aç; 90'lardan komedi dizisi olsun". Gerçek Chromium + sahte sayfa ile filtreac, durum metni, filtre ve kapat denendi (internet yoktu); gerçek telefon/robot denenmedi.

## 2026-11-24
- Yeni komut: `sesefekt|ac` / `sesefekt|kapat` (Kadife ayarlarındaki "ses efektleri ve titreşim sesi" ayarını açar/kapatır; Kadife'nin konuşma sesi `kadifeses` ile ayrı kalır).
- Durum bilgisi: Kadife ekranında ses efektlerinin açık/kapalı olduğu da Finduk'a bildirilir.
- Robot tarafı: yalnızca KISILIK komut cümlesi (sinemaMi aynı, 36 kelime). Süslü parantez farkı değişmedi.
- Nasıl denenir: "Finduk, uygulamanın ses efektlerini kapat". Sözdizimi node ile ve komut mantığı ayrıca denendi; jsdom/gerçek telefon/robot denenmedi.

## 2026-11-25
- Yeni komut: `yorum` (açık biletteki izleyici yorumlarını gösterir), `yorum|2` (2. yorumu genişletir). Durumda yorum sayısı, komuttan sonra ilk 3 yorumun metni (ya da seçilen yorum) Finduk'a bildirilir; köşeli parantezler temizlenir.
- Robot tarafı: yalnızca KISILIK komut cümlesi ve sinemaMi (36 → 38 kelime: yorum, ne demis; döngü 38).
- Nasıl denenir: bir film açıkken "Finduk, bu filme ne demişler?" (yorumlar birkaç saniye sonra gelir; gerekirse bir kez daha sor). Gerçek Chromium + sahte yorumlarla denendi (internet yoktu: gerçek yorum/çeviri ve gerçek telefon/robot denenmedi).

## 2026-11-26
- Yeni komut: `takip` (açık kişi kartındaki oyuncu/yönetmeni takibe alır; takipten çıkarmaz, liste 20 kişiyle doluysa eskisi silinmesin diye eklemez). `dugme` ile takip düğmesine basılamaz (YASAK listesine "takip" eklendi).
- Durum bilgisi: kapalı sürpriz zarfın tür/yıl/puan bilgisi ve ipucu (film adı gizli), kişinin takipte olup olmadığı ve takip edilenler (kişi kartında ve Yakında ekranında). Zarf açıkken eski aday listesi bildirilmez.
- Robot tarafı: yalnızca KISILIK komut cümlesi ve sinemaMi (38 → 40 kelime: takip, ipucu; döngü 40). Süslü parantez farkı değişmedi (6).
- Nasıl denenir: "Finduk, sürpriz zarf aç, ipucu ne?" ya da bir film açıkken "Birinci oyuncuyu aç, onu takibe al". Gerçek Chromium + sahte verilerle denendi (internet yoktu); gerçek telefon/robot denenmedi.

## 2026-11-27
- Yeni komutlar: `nerede` / `nerede|netflix` / `nerede|1` (açık biletin "nereden izlenir" kısmını gösterir; telefonda logo parlar, kullanıcı dokunur; TV modunda platform açılır), `fragman|kapat` (açık fragman oynatıcısını kapatır).
- Hata düzeltme: "izlenebileceği yerler" bilgisi Finduk'a hiç gitmiyordu; artık abonelik ve kiralık platformlar sırayla bildirilir. sinemaMi 40 → 42 kelime (nereden, kiralik; döngü 42). Süslü parantez farkı değişmedi (6).
- Nasıl denenir: bir film açıkken "Finduk, bu film nereden izlenir?" ya da "Netflix'i göster". Gerçek Chromium + sahte platform verisiyle telefon ve TV modunda denendi (internet yoktu); gerçek telefon, TV ve robot denenmedi.

## 2026-11-28
- Yeni komut: `izsonrasi` (izlendi işaretli açık yapımda "Kadife merak ediyor" sorularını gösterir), `izsonrasi|muzik;mutlu;herkese` (boş soruları cevaplar; verilmiş cevabı değiştirmez; Kadife not defteri 30 notla doluysa yazmaz). Durumda sorular, seçenekler ve cevaplar Finduk'a bildirilir.
- Hata düzeltme: `izledim` zaten izlenmiş yapımda söylenince kaydı, puanı ve notu siliyordu; artık yalnızca puan bölümünü açar. `dugme` bu düğmeyi ve verilmiş cevapları kaldıramaz.
- Robot tarafı: yalnızca KISILIK komut cümlesi (sinemaMi aynı, 42 kelime). Süslü parantez farkı değişmedi.
- Nasıl denenir: bir filmi "izledim" de, sonra "Finduk, en çok müziği aklımda kaldı, beni mutlu etti, herkese öneririm". Gerçek Chromium + sahte verilerle denendi (internet yoktu); gerçek telefon/robot denenmedi.
- Önerilen: `dugme|İzledim` gibi büyük İ ile başlayan yazılarda eşleştirme zayıf; ayrı bir günde ele alınabilir.

## 2026-11-30
- Güvenlik düzeltmesi: `dugme` komutu artık düğmenin kendi yazısını da denetliyor; raftaki çarpı, notları silme, geçmişi unutturma, yeni sohbet, yedek yükleme/alma, aktarma, paylaşma ve takvim düğmelerine basamaz (önceden "notlar" ya da büyük harfle "SİL" gibi sözlerle basılabiliyordu). Büyük İ içeren yazıların eşleşmemesi de giderildi (28 Kasım önerisi).
- Yeni komutlar: `inciler|ac` / `inciler|kapat` (Az bilinen inciler modu), `ruh|kapat`. `ruh|...` aynı ruh hali tekrar istenince seçimi kaldırmak yerine yeni bilet getiriyor. Durumda seçili ruh hali ve inciler modu görünür.
- Robot tarafı: yalnızca KISILIK komut cümlesi ve sinemaMi (42 → 43 kelime: az bilinen; döngü 43). Süslü parantez farkı değişmedi (6).
- Nasıl denenir: "Finduk, az bilinen incileri aç, gülmek istiyorum". Gerçek Chromium + sahte verilerle denendi (internet yoktu); gerçek telefon/robot denenmedi.
- Not: 29 Kasım Pazar günü için günlükte büyük güncelleme kaydı yok. Önerilen: `favori` / `izlerim` komutları zaten listedeki yapımda tekrar söylenince listeden çıkarıyor; ayrı bir günde ele alınabilir.

## 2026-12-01
- Hata düzeltme (30 Kasım önerisi): `favori` ve `izlerim` artık yalnızca ekler; yapım zaten listedeyse "zaten listede" der, çıkarmaz. `dugme` de listedeki yapımın bu düğmelerine basamaz. Listeden çıkarmayı kullanıcı kendisi yapar.
- Durum bilgisi: açık yapımın favorilerde / izlenecek listesinde / izlenenlerde olup olmadığı Finduk'a bildirilir.
- Robot tarafı: yalnızca KISILIK komut cümlesi (sinemaMi aynı, 43 kelime). Süslü parantez farkı değişmedi.
- Nasıl denenir: bir film açıkken iki kez "Finduk, bunu favorilerime ekle", sonra "Bu film listemde mi?". Gerçek Chromium + sahte film verisiyle denendi (internet yoktu); gerçek telefon/robot denenmedi.

## 2026-12-02
- Durum bilgisi: Sahne ekranında seçilebilir kategoriler (Tiyatro, Konser, Stand-up, Festival, Çocuk) ve şehirler artık Finduk'a bildirilir; Rafım'daki filmler numaralı listelenir (`rafsec|N` doğru filmi açsın diye). Yeni komut yok, mevcut komutlar sağlamlaştı.
- Robot tarafı: yalnızca KISILIK komut cümleleri (sahnesec ve rafsec açıklamaları); sinemaMi aynı, 43 kelime. Süslü parantez farkı değişmedi (6).
- Nasıl denenir: "Finduk, Sahne'yi aç, hangi şehirler var? Stand-up İzmir seç" ya da "Rafımdaki üçüncü filmi aç". Gerçek Chromium ile Sahne durum metni denendi (internet yoktu); raf boştu, gerçek telefon/robot denenmedi.

## 2026-12-03
- Durum bilgisi: uygulamanın ekranda kısa süre gösterdiği uyarı yazıları (son 1 dakika, en fazla 3) Finduk'a bildirilir; böylece bir şey neden olmadı diye sorulunca cevaplayabilir. Yeni komut yok.
- Robot tarafı: yalnızca KISILIK cümlesi ve sinemaMi (43 → 45 kelime: uyari, ne yazdi; döngü 45). Süslü parantez farkı değişmedi (6).
- Nasıl denenir: "Finduk, bunu favorilerime ekle" (zaten listedeyken), sonra "Uygulama ne uyarı verdi?". Gerçek Chromium ile deneme uyarısı denendi (internet yoktu); gerçek telefon/robot denenmedi.

## 2026-12-04
- Yeni komut: `kadifekart|2` / `kadifekart|Amelie` (Kadife'nin sohbette en son gösterdiği film kartlarından birini açar). Durumda bu kartlar numaralı olarak Finduk'a bildirilir.
- Robot tarafı: yalnızca KISILIK komut cümlesi (sinemaMi aynı, 45 kelime; "kadife" zaten var). Süslü parantez farkı değişmedi (6).
- Nasıl denenir: Kadife film önerince "Finduk, Kadife'nin önerdiği ikinci filmi aç". Gerçek Chromium + sahte kartlarla denendi (internet yoktu); gerçek telefon/robot denenmedi.

## 2026-12-05
- Yeni komut: `yorumsitesi|imdb` / `|beyazperde` / `|letterboxd` (açık biletteki yorum sitesi düğmesini parlatır; siteyi kullanıcı dokunarak açar). Durumda açık yapımın film/dizi bilgisi, türleri ve yorum siteleri bildirilir.
- Robot tarafı: yalnızca KISILIK komut cümlesi (sinemaMi aynı, 45 kelime). Süslü parantez farkı değişmedi.
- Nasıl denenir: bir film açıkken "Finduk, bu ne tür bir film?" ya da "Letterboxd yorumlarını göster". Gerçek Chromium + sahte film verisiyle denendi (internet yoktu); gerçek telefon/robot denenmedi.

## 2026-12-06 — BÜYÜK GÜNCELLEME (Dizi takibi, film müziği, spoiler koruması)
- Yeni komutlar: `devam|1` / `devam|Dark` (kaldığın dizinin biletini açar), `takipac|1` / `takipac|Dune` (takipteki yapımı açar), `muzik|spotify` (film gecesi menüsünü açıp müzik düğmesini parlatır; TV modunda açar). İlerleme ve takip kayıtlarına yazılmaz.
- Durum: kalınan diziler (sezon/bölüm), takipteki yapımlar, ajanda tarihleri. Düzeltme: Kadife'nin bulanık (açılmamış) spoiler yazıları artık Finduk'a gitmiyor.
- Robot: yalnızca KISILIK komut cümlesi ve sinemaMi (45 → 49: sezon, bolumde, soundtrack, kaldigim). Süslü parantez farkı değişmedi (6).
- Nasıl denenir: "Finduk, hangi bölümde kaldığım dizi vardı?", "Dark'ı aç", "Bu filmin müziğini Spotify'da göster". Chromium + sahte verilerle denendi (internet yoktu); gerçek telefon/TV/robot denenmedi.

## 2026-12-07
- Durum bilgisi: `kadifeayar` ile Kadife ayarları açıkken Kadife'nin kayıtlı eski sohbet özetleri (en son 2, kısaltılmış) da Finduk'a bildirilir; böylece "Kadife benim hakkımda neler biliyor?" sorusu hem zevk notlarını hem eski sohbetleri kapsar. Yeni komut yok, sadece okuma; veriye dokunulmaz.
- Robot tarafı: yalnızca KISILIK'taki kadifeayar cümlesi (sinemaMi aynı, 49 kelime). Süslü parantez farkı değişmedi (6).
- Nasıl denenir: "Finduk, Kadife ayarlarını aç; benim hakkımda ne biliyor?". Yalnızca sözdizimi node ile denendi (internet/telefon yok); gerçek telefon/robot denenmedi.

## 2026-12-08
- Durum bilgisi: açık biletin "nereden açıldığı" (ekrandaki şerit başlığı: Kadife çekti, raftan, arama sonuçları, yakında vizyonda, puan düellosu vb.) Finduk'a bildirilir. Yeni komut yok, sadece okuma; veriye dokunulmaz.
- Robot tarafı: yalnızca KISILIK cümlesi (sinemaMi aynı, 49 kelime). Süslü parantez farkı değişmedi (6).
- Nasıl denenir: "Finduk, Kadife'nin önerdiği ikinci filmi aç", sonra "Bu filmi nereden buldun?". Chromium + sahte bilet ile durum metni denendi (internet yoktu); gerçek telefon/robot denenmedi.

## 2026-12-09
- Durum bilgisi: açık yapımın izleyici yorumu bölümü boşsa Finduk artık nedenini bilir ("yorumlar yükleniyor" ya da "TMDb'de henüz yorum yazılmamış"); önceden hiçbir şey bildirilmiyordu ve Finduk yorum olup olmadığını tahmin etmek zorundaydı. Yeni komut yok, sadece okuma; veriye dokunulmaz.
- Robot tarafı: yalnızca KISILIK'taki `yorum` cümlesi (sinemaMi aynı, 49 kelime). Süslü parantez farkı değişmedi (6).
- Nasıl denenir: yeni çıkmış, yorumu olmayan bir film aç, "Finduk, bu filme ne demişler?". Yalnızca sözdizimi node ile denendi (internet/telefon yok); gerçek telefon/robot denenmedi.

## 2026-12-10
- Yeni komutlar: `senaryo` / `senaryo|2` / `senaryo|Kötü adam kazansın` / `senaryo|1` (açık filmde Yönetmen Koltuğu oyunu: değişikliği ve sahne yönünü seçer), `mekan` / `mekan|2` (açık filmin çekim yerlerini arar, 2. yerin harita düğmesini parlatır; konum istemez). Kayıtlı hikâye 20'yi doldurduysa son seçimi kullanıcıya bırakır.
- Durum bilgisi: senaryo seçenekleri, sahne metni ve çekim yerleri Finduk'a bildirilir (önceden "Film gecesi menüsü" diye yarım gidiyordu). Robot: KISILIK cümlesi ve sinemaMi (49 → 53, döngü 53); süslü parantez farkı değişmedi (6).
- Nasıl denenir: bir film açıkken "Finduk, bu film nerede çekilmiş?" ya da "Bu filmin senaryosunu değiştirelim, kötü adam kazansın". Chromium + sahte Kadife/mekân cevaplarıyla denendi; gerçek internet, telefon, TV ve robot denenmedi.

## 2026-12-11
- Yeni komut: `atmosfer` (açık filmin Atmosfer ışık ekranını açar; telefon ekranı afişin rengiyle yanar), `atmosfer|basla` (film modu), `atmosfer|giris` / `atmosfer|film` / `atmosfer|isik`. `kapat` bu ekranı artık kendi düğmesiyle kapatır (zamanlayıcı ve "ekran açık kalsın" kilidi de bırakılır).
- Durum bilgisi: ışık ekranının hangi aşamada olduğu durum metninin başında bildirilir (uzun metinde kesilmesin).
- Robot tarafı: yalnızca KISILIK komut cümlesi ve sinemaMi (53 → 55: atmosfer, isik; döngü 55). Süslü parantez farkı değişmedi (6).
- Nasıl denenir: bir film açıkken "Finduk, film modunu başlat", sonra "Finduk, ışıkları aç". Chromium + sahte film ile denendi (internet yoktu); gerçek telefon/robot denenmedi.

## 2026-12-12
- Durum bilgisi: Rafım'daki yapımlar numaralı listelenirken kullanıcının verdiği puan da bildirilir (örn. "2) Amelie (★4 puanın)"). Yeni komut yok, sadece okuma; veriye dokunulmaz.
- Robot tarafı: değişiklik yok (yalnızca uygulama güncellendi; derleme gerekmedi).
- Nasıl denenir: Rafım'da İzlenenler sekmesini aç, "Finduk, en yüksek puan verdiğim film hangisi?". Chromium ile durum kod parçası sahte raf ile denendi (internet yoktu); gerçek telefon/robot denenmedi.

## 2026-12-14
- Yeni komutlar (Sesli Sinema Düellosu): `yarisma|basla` (açık filmle yarışmayı açıp başlatır), `yarisma|pas` / `yarisma|sonraki` / `yarisma|itiraz`, `yarismacevap|cevap`. `kapat` yarışmayı mikrofon ve sesle birlikte kapatır. Durumda soru, sıra, skor ve sonuç bildirilir (cevap ancak cevaplandıktan sonra).
- Robot tarafı: yalnızca KISILIK komut cümlesi ve sinemaMi (55 → 59: yarisma, duello, cevabim, sonraki soru; döngü 59). Süslü parantez farkı değişmedi.
- Nasıl denenir: bir film açıkken "Finduk, sinema yarışmasını başlat", sonra "Cevabım Christopher Nolan", "Sonraki soru". Chromium + sahte sorularla denendi (internet yoktu); gerçek telefon mikrofonu ve robot denenmedi.
- Not: 13 Aralık Pazar için büyük güncelleme kaydı yok.

## 2026-12-15
- Yeni komut: `kadifebuton|1` / `kadifebuton|pasaport` (Kadife'nin mesajının altındaki açma düğmesine basar: film gecesi menüsü, Pasaport, Günlük, Biz, Yıl Hikâyem, ajanda, eşleştirme). Durumda bu düğmeler numaralı bildirilir; gönderme, takvim, yedek düğmeleri listede yok. `dugme` artık "oylat" (WhatsApp oylaması) düğmesine de basamaz.
- Robot tarafı: yalnızca KISILIK komut cümlesi (sinemaMi aynı; "kadife" zaten var). Süslü parantez farkı değişmedi (6).
- Nasıl denenir: Kadife'ye pasaportunu sor, düğme çıkınca "Finduk, Kadife'nin düğmesine bas, pasaportu aç". Gerçek Chromium + sahte düğmelerle denendi (internet yoktu); gerçek telefon/robot denenmedi.
- Not: 13 Aralık Pazar büyük güncellemesi yapılmamıştı; bir sonraki 20 Aralık Pazar.

## 2026-12-16
- Sağlamlaştırma: `profil` komutu artık yalnızca "Demet" ya da "Oğuzhan" ile profil değiştirir; boş ya da tanınmayan ad yazılırsa (örn. yanlış duyulan isim) eskiden hep Demet'e dönerdi, şimdi değişmez ve "Hangi profil?" uyarısı çıkar. Durumda profil adının yanına komutun nasıl kullanılacağı eklendi (okuma; veriye dokunulmaz).
- Robot tarafı: değişiklik yok (derleme gerekmedi).
- Nasıl denenir: "Finduk, profili Oğuzhan yap" ve "Finduk, profili Ahmet yap" (ikincisinde profil değişmemeli). Yalnızca sözdizimi node ile denendi (internet/telefon yok); gerçek telefon/robot denenmedi.

## 2026-12-17
- Sağlamlaştırma: Kadife cevap yazarken gelen `kadife|...` komutu artık sessizce kaybolmaz ve metin kutusundaki yarım yazıyı ezmez; ekranda "Kadife henüz cevap yazıyor" uyarısı çıkar. Boş `kadife|` hiçbir şey göndermez. Durum bilgisine "Kadife şu an cevap hazırlıyor, yeni komut şimdi gönderilmez" eklendi (okuma; veriye dokunulmaz).
- Robot tarafı: değişiklik yok (derleme gerekmedi).
- Nasıl denenir: Kadife'ye uzun bir soru sor, cevap gelirken "Finduk, Kadife'ye şunu sor..." de; uyarı çıkmalı, cevap bitince tekrar söyleyince gitmeli. Chromium + sahte ntfy ve sahte "yazıyor" satırıyla denendi; gerçek telefon/robot denenmedi.

## 2026-12-18
- Sağlamlaştırma: `raf|izlenecekler` (ya da "izlenecek listem") eskiden yanlışlıkla İzlenenler sekmesini açıyordu; artık İzleyeceklerim açılır. `raf|izlenen/izledim` İzlenenler, `raf|favori` Favoriler. Durum metnine Rafım sekme komutlarının nasıl kullanılacağı eklendi (okuma; veriye dokunulmaz).
- Robot tarafı: değişiklik yok (derleme gerekmedi).
- Nasıl denenir: "Finduk, izleyeceklerim listemi aç", sonra "Finduk, izlediklerimi göster". Yalnızca sözdizimi ve seçim mantığı node ile denendi (internet/telefon yok); gerçek telefon/robot denenmedi.

## 2026-12-19
- Sağlamlaştırma: `filtre` komutu eskiden tanınmayan alan ya da seçenek (örn. yanlış duyulan "süre=uzaylı") olunca bunu sessizce atlayıp kalanını uyguluyordu; şimdi ekranda "Filtrede bulunamadı: ..." uyarısı çıkar ve bu uyarı durum metniyle Finduk'a bildirilir (Finduk "şunu bulamadım" diyebilir). Veriye dokunulmaz.
- Robot tarafı: değişiklik yok (derleme gerekmedi).
- Nasıl denenir: "Finduk, bilim kurgu filmleri filtrele, süreyi uzaylı yap" (tür uygulanır, uyarı çıkar). Chromium + sahte ntfy ile denendi (internet yoktu); gerçek telefon/robot denenmedi.

## 2026-12-21
- Televizyon düzeltmesi: TV'de "bilet" deyince çıkan üç mühürlü zarfı Finduk açamıyordu; artık `zarfac|1` / `|2` / `|3` açar (`sec|N` de aynı işi yapar). Zarflar kapalıyken içindeki film adları artık Finduk'a gitmiyor.
- Robot tarafı: yalnızca KISILIK cümlesi (sinemaMi aynı, 59 kelime). Süslü parantez farkı değişmedi.
- Nasıl denenir: televizyonda Sinema Odası açıkken "Finduk, bilet çek", sonra "İkinci zarfı aç". Chromium'da TV modu ve telefon modu sahte film verisiyle denendi (internet yoktu); gerçek TV, telefon ve robot denenmedi.
- Not: 20 Aralık Pazar büyük güncellemesi için günlükte kayıt yok; bir sonraki 27 Aralık Pazar.

## 2026-12-22
- Sağlamlaştırma: `puanla` komutu eskiden yanlış duyulan puanda (örn. "puanla|çok güzel") ya da açık yapım yokken puansız bir "izlendi" kaydı oluşturabiliyordu; şimdi ekranda "Puanı anlayamadım" / "Önce bir yapım aç" uyarısı çıkar ve hiçbir şey kaydedilmez. Durum metnine bilet açıkken puanlama ipucu eklendi (okuma).
- Robot tarafı: değişiklik yok (derleme gerekmedi; KISILIK'ta `puanla` zaten var).
- Nasıl denenir: bir film açıkken "Finduk, bu filme 8 ver" (kaydedilir), "Finduk, puanı çok güzel yap" (uyarı, kayıt yok). Yalnızca sözdizimi ve sayfanın hatasız açılması denendi (internet yoktu); gerçek telefon/robot denenmedi.
- Not: 27 Aralık Pazar büyük güncelleme günü.

## 2026-12-23
- Sağlamlaştırma: `sec|N` şeritte olmayan numara (ya da şerit boşken) söylenince eskiden sessizce yutuluyordu; şimdi ekranda "Şeritte N yapım var, 1 ile N arası söyle" uyarısı çıkar. `sekme|...` yanlış duyulan ekran adında "Hangi ekran?" uyarısı verir; "kadife ekranı" gibi ek kelimeli söylenişler artık doğru ekranı açar. Veriye dokunulmaz.
- Robot tarafı: değişiklik yok (derleme gerekmedi).
- Nasıl denenir: "Finduk, onuncu filmi aç" (şeritte 6 film varsa uyarı), "Finduk, Kadife ekranına geç". Chromium + sahte ntfy ile denendi (internet yoktu); gerçek telefon/robot denenmedi.
- Not: 27 Aralık Pazar büyük güncelleme günü.

## 2026-12-24
- Sağlamlaştırma: `yakindasec`, `ajandaac`, `rafsec` yanlış ya da listede olmayan numara söylenince eskiden sessizce bir şey yapmıyordu; şimdi ekranda "N yapım var, 1 ile N arası söyle" ya da "liste boş" uyarısı çıkar. `sahnesec` bulunamayan kategori/şehir için "Sahnede bulunamadı: ..." der. Veriye dokunulmaz.
- Robot tarafı: değişiklik yok (derleme gerekmedi).
- Nasıl denenir: "Finduk, Yakında'da yirminci filmi aç" (uyarı), "Finduk, sahnede tiyatro Mars seç" (bulunamayan için uyarı). Yalnızca sözdizimi node ile denendi (internet/telefon yok); gerçek telefon/robot denenmedi.
- Not: 27 Aralık Pazar büyük güncelleme günü.

## 2026-12-25
- Sağlamlaştırma: `ruh|...` tanınmayan bir ruh hali (yanlış duyulan kelime) için eskiden sessizce hiçbir şey yapmıyordu; şimdi ekranda "Ruh hali bulunamadı" uyarısı çıkar. Boş `ara|` komutu da "Ne arayayım?" diye sorar. Veriye dokunulmaz.
- Robot tarafı: değişiklik yok (derleme gerekmedi).
- Nasıl denenir: "Finduk, ruh halim uzaylı olsun" (uyarı), "Finduk, ağlamak istiyorum" (çalışır). Yalnızca sözdizimi node ile denendi (internet/telefon yok); gerçek telefon/robot denenmedi.
- Not: 27 Aralık Pazar büyük güncelleme günü.

## 2026-12-26
- Sağlamlaştırma: `paketsec`, `zevksec`, `benzer`, `seri`, `kisifilm`, `ovsec` listede olmayan numara söylenince eskiden sessizce hiçbir şey yapmıyordu; şimdi ekranda "N yapım var, 1 ile N arası söyle" ya da "şu an boş" uyarısı çıkar (ortak `numUyari` işlevi). Veriye dokunulmaz.
- Robot tarafı: değişiklik yok (derleme gerekmedi).
- Nasıl denenir: bir film açıkken "Finduk, benzer yapımlardan ellincisini aç" (uyarı), "Finduk, ikinci benzer filmi aç" (çalışır). Yalnızca sözdizimi node ile denendi (internet/telefon yok); gerçek telefon/robot denenmedi.
- Not: 27 Aralık Pazar büyük güncelleme günü.

## 2026-12-27 — BÜYÜK GÜNCELLEME (alışkanlıklara göre kontrol)
- Yeni komutlar: `sonizlenen|N` (en son izlediğin N. yapımın bileti), `sonfavori|N` (son favorilerinden N.), `bekleyen|N` (İzleyeceklerim listesinde en uzun bekleyen N. yapım), `zevkbilet` (en çok izlediğin/favorilediğin türü bulur, filtreye koyar, bilet çeker; `zevkbilet|2` ikinci tür, `zevkbilet|dizi` ya da `film` sadece o kategori). Hepsi sadece okur/açar; listelere dokunmaz, yanlış numarada ekranda "N yapım var, 1 ile N arası söyle" uyarısı çıkar, liste boşsa "şu an boş" der.
- Durum bilgisi: Alışkanlıkların bölümünde son izlenenler, son favoriler ve en uzun bekleyenler artık numaralı (komutlarla aynı sıra) ve zevkbilet ipucu eklendi. Toplam uzunluk sınırı aynı (2300).
- Robot tarafı: yalnızca KISILIK cümlesi + sinemaMi'ye "bekleyen", "sevdigim tur" (59 → 61 kelime, döngü 61). Süslü parantez farkı değişmedi (6).
- Nasıl denenir: "Finduk, izleyeceklerimde en uzun bekleyen filmi aç", "Finduk, en son izlediğim filmi aç", "Finduk, sevdiğim türden bir dizi bileti çek". Chromium + sahte ntfy ve sahte raf verisiyle denendi (internet yoktu, film bilgisi sahteydi); gerçek telefon/robot denenmedi.

## 2026-12-28
- Durum bilgisi: Rafım ekranındayken Finduk artık sıradaki 3 rozetin ne yapılınca kazanılacağını ve pasaporttaki ülke sayısını da görüyor (sadece okuma, komut değişmedi). Böylece "hangi rozete yakınım?" gibi sorulara cevap verebilir.
- Robot tarafı: değişiklik yok (derleme gerekmedi).
- Nasıl denenir: Rafım ekranındayken "Finduk, hangi rozeti kazanabilirim?". Yalnızca tüm script bloklarının sözdizimi node ile denendi (internet/telefon yok); gerçek telefon/robot denenmedi.
- Not: 3 Ocak Pazar büyük güncelleme günü (Pazar: 3 Ocak 2027).

## 2026-12-29
- Sağlamlaştırma: `biletci`, `oyuncu`, `kadifekart`, `kadifebuton`, `salon` (bilinmeyen salon adı) ve `rafmenu` (bilinmeyen bölüm) yanlış duyulan ad ya da listede olmayan numara için eskiden sessizce hiçbir şey yapmıyordu; şimdi ekranda "bulunamadı / N tane var, 1 ile N arası söyle" uyarısı çıkar. Veriye dokunulmaz.
- Robot tarafı: değişiklik yok (derleme gerekmedi).
- Nasıl denenir: "Finduk, sahnede yirminci biletçiyi aç" (uyarı), "Finduk, Rafım'da hangi bölüm yok desene" yerine "rafmenu|xyz" benzeri yanlış duyulan söz (uyarı). Yalnızca sözdizimi ve sayfanın hatasız açılması Chromium ile denendi (internet yoktu); gerçek telefon/robot denenmedi.
- Not: 3 Ocak Pazar büyük güncelleme günü.

## 2026-12-30
- Sağlamlaştırma: `durak`, `gunlukgun`, `duello`, `atolyefilm`, `atolyemod`, `devam`, `takipac` eskiden pencere açık değilken ya da yanlış numara/ad söylenince sessizce hiçbir şey yapmıyordu; şimdi ekranda "önce pasaportu aç", "N yapım var, 1 ile N arası söyle", "Hangi bölüm?" gibi uyarılar çıkar ve durum metniyle Finduk'a bildirilir. Veriye dokunulmaz.
- Robot tarafı: değişiklik yok (derleme gerekmedi).
- Nasıl denenir: pasaport kapalıyken "Finduk, üçüncü durağı aç" (uyarı), "Finduk, kaldığım dizilerden ikinciyi aç" (liste boşsa uyarı). Chromium + sahte ntfy ile denendi (internet yoktu); gerçek telefon/robot denenmedi.
- Not: 3 Ocak Pazar büyük güncelleme günü.

## 2026-12-31
- Sağlamlaştırma: `sesefekt`, `kadifeses`, `begen`, `gec`, `oyla`, `eslestir` yanlış duyulunca ya da açık eşleştirme/oylama yokken eskiden sessizce hiçbir şey yapmıyordu; şimdi ekranda "açık mı kapalı mı?", "film mi dizi mi?", "Neye oylayalım?" gibi uyarılar çıkar ve durum metniyle Finduk'a bildirilir. Veriye dokunulmaz.
- Durum bilgisi: ses efektlerinin açık/kapalı olduğu Finduk'a bildirilir (`sesefekt|ac` / `sesefekt|kapat`).
- Robot tarafı: değişiklik yok (derleme gerekmedi).
- Nasıl denenir: "Finduk, ses efektlerini bir şey yap" (uyarı), "Finduk, ses efektlerini kapat" (durumda "kapalı"). Chromium + sahte ntfy ile denendi; gerçek telefon/robot denenmedi.
- Not: 3 Ocak Pazar büyük güncelleme günü.

## 2027-01-01
- Sağlamlaştırma: `dugme` (ekranda o yazıda düğme yoksa, söz boşsa ya da silme/yedek/paylaşma gibi yasaklı bir sözse), `inciler` (aç/kapat dışında bir söz duyulursa) ve `izsonrasi` (yapım bileti açık değilken) eskiden sessizce hiçbir şey yapmıyordu; şimdi ekranda açıklayıcı uyarı çıkar ve durum metniyle Finduk'a bildirilir. Yasak listesi ve veriye dokunmama kuralı aynı.
- Robot tarafı: değişiklik yok (derleme gerekmedi).
- Nasıl denenir: "Finduk, ekranda mor ejderha yazan düğmeye bas" (uyarı), "Finduk, az bilinen incileri bir şey yap" (uyarı). Chromium + sahte ntfy ile denendi (internet yoktu); gerçek telefon/robot denenmedi.
- Not: 3 Ocak Pazar büyük güncelleme günü.
