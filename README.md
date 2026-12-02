📌 Hafta 5: Canny Kenar Algoritması ve Adımların İncelenmesi
Bu eğitim kapsamında Canny Kenar Bulma Algoritması Python, NumPy ve OpenCV ile sıfırdan 4 temel fonksiyon halinde kodlanmıştır.

1. düzenli Bastırma (5x5 Gauss Filtresi)
Neden Gerekli? Kenar ayrıntıları pikseller arasındaki türev (ani dağılım değişimleri) hesabına dayanıklıdır. Türev operatörleri görüntüdeki yüksek frekanslı parazit ve gürültülere karşı aşırı duyarlıdır. İlk Gauss filtresi ile pürüzsüzleştirme yapılmazsa görüntüdeki rastgele gürültüler yanlışlıkla kenar olarak algılanır.
2. Sobel Filtresi ile Gradyan ve Yön Hesabı
Neden Gerekli? Kenarlar, piksel parçalarının değişiminin sınır çizgileridir. Yatay (
Ben
x
) ve dikey (
Ben
y
) Sobel filtreleri konvolüsyon ile uygulanarak her pikselin gradyan boyutu (kenarın verimliliği) ve gradyan yönü (
θ
) oransal olarak hesaplanır.
3. Maksimum Olmayan Bastırma (NMS - Kenar İnceltme)
Neden Gerekli? Gradyan programlaması sonrasında elde edilen kenar çizgileri kalın ve kapsamlıdır. NMS adımı, hesaplanan gradyan açısı yerel maksimum (tepe noktası) olmayan pikselleri sıfırlayarak parçaları tek piksel genişliğine indirir ve keskinleştirir.
4. Histerezis Eşikleme (Çift Eşikleme ve Kenar Bağlama)
Neden Gerekli? Tek bir sabit eşik kırılması gerçek kenarlarda kopukluklar meydana gelebilir veya parazitler kenarı geçebilir. Çift eşikleme (alt ve üst eşik) uygulanarak kesin kenarlar doğrudan seçilir; zayıf kenarlar yalnızca güçlü bir kenarla bağlantılıysa kabul edilir. Böylece gerçek bilgilerin sürekliliği korunur.
