
Eldeki derlemler iki gruba ayrılır. Haber, kitap, alt-yazı türü derlemler temiz (clean), forum, tweet türü derlemler gürültülü (noisy) olacak şekilde.

Daha sonta morfolojik analiz kullanarak her iki derlem için doğru (correct) ve yanlış (incorrect) kelime listeleri üretilir. Bunu yaparken morfolojik analiz aracı içindeki köy-mahalle isimlerini içeren kısmı iptal ettim. Rakamlar, url, hashtag vs ise ihmal edilen kelimeler (ignored) listesine girer. Listeye girmeden kelimeler küçük harfe dönüştürülür ve kesme işaretleri silinir.

Bu listelerden bazı yararlı veriler kurallar ile elde edilebilir. Hata payı elbette mevcut.

- Türkçe karakter kullanılmayan kelimelerin türkçe karakter kullanılan hallerinin bulunması (sadece adaylar)
- Yanlışıkla bitişik yazılan kelimelerin büyük oranda bulunması
- Soru eklerinin bulunması
- Temiz-doğru ve gürültülü-doğru içerisinde aslında doğru olmayan ama morfolojik analizden geçen kelimelerin bir kısmı bulunur. Bunlar "muhtemelen yanlış (possibly incorrect)" listesi olarak elde edilir. temiz-doğru ve gürültülü-doğru birleştirilir, oluşan listeden "muhtemelen yanlış" çıkarılır. Temiz-yanlış ve gürültülü-yanlış birleştirilir. 

Sonuçta elimizde üç liste oluşur (ihmal edilen kelimeleri kullanmıyoruz).

- Doğru
- Yanlış
- Muhtemelen Yanlış


