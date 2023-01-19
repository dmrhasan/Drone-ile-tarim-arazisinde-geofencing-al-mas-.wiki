#
Bu projede tarımda drone kullanımının amaçları ve arazinin sınırlarının geofencing yöntemiyle nasıl haritada gösterileceği anlatılacaktır.


Tarım, yaşamın sürdürebilmesi için hayati bir faaliyet alanı olmakla birlikte, tarım dışı diğer sektörlere hammadde sağlaması, milli gelir ve istihdama katkısı nedeniyle de stratejik bir faaliyet alanıdır. 
Teknolojinin hızla gelişmesiyle ortaya çıkan yeni teknikler veya cihazların tarımda kullanılması tarımsal uygulamaların daha kolay ve etkin yapılabilmesini sağlamaktadır. 
Drone’ların popüler olması ve tarımda kullanımı, tarım dışı farklı disiplinlerden olanların da ilgisini çekmektedir. 

![](https://www.geospatialworld.net/wp-content/uploads/2017/06/precision-farming.jpg)

## Drone Nedir?

Uzaktan kumanda veya otonom olarak kendi güç sistemiyle çalışabilen, kullanım yerine göre ana gövdesine faydalı yük takılıp çıkarılabilen araçlara İnsansız Hava Araçları (İHA) denilmektedir 
Çeşitli görevlerde kullanılabilen, kompakt yapılı İHA’lar arasında, dikey uçuş yapan araçların havada asılı kalabilme yeteneği ile yatay uçuş yapan araçların uzun menzil avantajlarını birleştiren döner-kanatlı araçlar, hareket kabiliyetleri ve çeşitli görevlere adapte edilebilme özellikleri ile dikkat çekmektedir. 
Dikey ve yatay uçuşu birleştiren hava araçlarının uçuş kararlılığı, enerji verimliliği ve kontrol edilebilirlik açısından uygun olması nedeniyle daha çok çift döner-rotorlu ve dört döner-rotorlu araçların tasarımı tercih edilmektedir. 
Sensörler, GPS, atalet ölçüm birimleri ve diğer donanımların daha fazla bulunabilirliği ve daha küçük hale getirilmeleri nedeniyle İHA'ların sivil uygulamaları son yıllarda önemli ölçüde artmıştır
Bu teknoloji, İHA'ların altyapı bakım, tarım, madencilik, acil durum müdahalesi, kargo teslimi vb. uygulamalarla ölçü olarak metre altındaki gerçek büyüklüklerde ve otonom olarak denetleme, haritalama, araştırma ve taşımaya kadar uzanan bir yelpazede olmasını sağlamaktadır.

![](https://www.webtekno.com/images/editor/default/0003/38/80b42fec1ebe5b60d44afbc3dd11724db5e3285f.jpeg)

## Dronların Temel bileşenleri
Drone’un temel bileşenleri mekanik ve elektronik bileşenler olmak üzere ikiye ayrılmakta olup, bu bileşenler aşağıda gösterilmiştir.
Tüm bileşenler, drone’un herhangi bir yönde uçabilmesi, manevra kabiliyeti ve stabilitesinin sağlanması, düşük hızlarda uçabilmesi gibi birçok yönden sağladığı avantajlar ile drone’un daha hızlı, ekonomik ve daha verimli çalışmasını sağlamaktadır. 
![](https://r.resimlink.com/uyvKlo.png)

![](https://r.resimlink.com/46IjQJ.png)

![](https://r.resimlink.com/hofQ0EB.png)

## Olumsuz yanları

Drone kullanımını sınırlayan en büyük dezavantaj pil süresinin yetersiz olmasıdır. Drone pillerinin kullanım süresi genel olarak 20-50 dakika arasında değişmektedir. Pil sorununun çözümü için enerjisini kablolu kullanım ile sağlayan drone’lar geliştirilmiştir. Bu kullanımlarında da kabloların elektrik tellerine veya ağaç gibi çevredeki engellere takılması gibi sorunlar yaşanabilmektedir. 
Ayrıca drone’un havada şarj edilerek kullanım süresinin uzatılmasına yönelik sistemler üzerinde çalışmalar devam etmektedir. Bu sistemler de oluşturulan şarj kulelerinde indüksiyonlu bobin ile alternatif elektromanyetik bir alan oluşturulmakta ve drone üzerinde bulunan ikinci bir bobin ile de pil şarj edilmektedir. 

##Drone’un Temel Hareketleri


Drone’un çalışmasında yandaki şekilde gösterildiği gibi dört temel hareket bulunmaktadır. 
Dikey harekette, bütün motorların hızları eşit miktarlarda değiştirilerek yerçekimi yenilip drone irtifa kazanarak yükselmektedir. Yerçekimi kuvveti ile eşitlendiğinde havada sabit kalabilmekte veya toplam kaldırma yerçekiminin altına indirilmesiyle irtifa kaybederek alçalma hareketi yapmaktadır. 
Yalpalama hareketinde, drone x ekseni etrafında dönmekte ve y ekseni boyunca sağ veya sola hareketini sağlamaktadır. 
Yunuslama hareketinde, drone y ekseni etrafında dönmekte ve x ekseni boyunca ileri veya geri hareketini sağlamaktadır.
Sapma hareketinde ise pervane çiftlerinin hızlarının değiştirilmesiyle drone z ekseni etrafında saat yönüne veya tersine dönme hareketini sağlamaktadır 

![](https://r.resimlink.com/nC8Ez9VD.png)

##Drone ile Kullanılabilen Kamera ve Sensörler


![](https://r.resimlink.com/4VeJBQ.png)

## Sensör Özellikleri

Görünür Işık Sensörleri (RGB):İnsan gözünün kırmızı, yeşil ve mavi ışık bantlarına duyarlı olduğu bilinmektedir. RGB sensör, görüntüyü insan gözünün elektromanyetik spektrumdan dar bir bant olan bu RGB renklerini gördüğü şekilde yakalamaktadır. 

Yakın Kızılötesi (NIR) Sensörler:Yakın kızılötesi (NIR) sensörleri, insan gözünün daha az hassas olduğu 750 ila 2600 nm ışık bant aralığında bilgi toplamaktadır. Bu elektromanyetik aralığın, bitki örtüsü hakkında bilgi edinmede iyi bir korelasyon gösterdiği tespit edilmiştir

Multispektral Sensörler; Multispektral sensörler tipik olarak görüntülenen sahnenin spektral yansımasını yakalamak için kullanılmaktadır. Orijinal olarak uzay tabanlı görüntüleme için geliştirilmiş bir teknolojidir ve görsel menzil ile sınırlı değildir. Aynı zamanda sensörün tepki aralığına bağlı olarak ultraviyole, yakın kızılötesi ve kızılötesi spektrumda da uygulanabilmektedir.

Hiperspektral Sensörler; Hiperspektral sensörler, hedef nesnelerin farklı ölçeklerde ayrıntılı ve yüksek oranda çözülmüş yansıtma özelliklerini oluşturan, invazif (yayılan zararlı etki) olmayan bir yöntemdir. Hedeften yansıyan ışık, iki boyutlu bir görüntünün yüksek spektral ve uzaysal çözünürlüğü ile kaydedilmektedir. 

Termal Sensörler; Termal sensörler, nesneler tarafından yayılan kızılötesi radyasyonun algılanmasına ve sıcaklığın dijital bir radyometrik görüntüde gösterilmesine olanak sağlamaktadır. 

LiDAR; LiDAR, lazer ışınlarıyla bir nesne veya bir yüzeyin uzaklığının belirlenmesini ve ölçülen alanın 3 boyutlu (3D) nokta bilgilerinin çok kısa zamanda, istenilen aralıkta ve yüksek doğrulukta elde edilmesini sağlamaktadır

Sentetik Açıklıklı Radarlar (SAR):Sentetik Açıklıklı Radarlar (SAR) yüksek çözünürlüklü yeryüzünü görüntüleme ve hareketli alan tespitli bir radar sistemidir. SAR sistemlerinin diğer görüntüleme sistemlerine göre en önemli avantajı mikrodalga frekanslarında çalışmasıdır. Böylece her türlü hava koşullarında, aydınlatma kaynağını kendi sağlayıp gece/gündüz yüzeyin elektriksel ve geometrik özelliklerini gösteren bir görüntüleme sağlamaktadır.

##Bitki Hastalık Tespiti 

Drone üzerine yerleştirilmiş RGB ve multispektral kameralardan elde edilmiş görüntüler ile bağda mildiyö hastalığı tespiti üzerine yaptıkları çalışmada, RGB ve kızılötesi görüntülerin kombinasyonuna dayanan bir yöntem ile hastalık haritaları çıkarılmıştır. Çalışmada her bir pikseli gölge, zemin, sağlıklı ve semptom olmak üzere farklı örneklere göre sınıflandırmak için derin öğrenme yöntemiyle segmantasyon uygulanmıştır. Çalışma sonucunda elde edilen hastalık haritaları ile bitkide %92 ve yaprakta %87 doğruluk oranı ile hastalığın tespit edildiğini bildirmişlerdir. 


![](https://r.resimlink.com/5cB7Oua.png)

## Bitki Gelişimi İzleme

Mısır bitkisinin büyüme tahmini için model oluşturulması ve büyüme haritasının hazırlandığı çalışmada, SAR ile donatılmış drone kullanılmıştır. 
SAR, aynı uçuş yolunu takip eden farklı zamanlarda iki uçuş arasındaki arazi yüksekliği yer değiştirmesi hakkında bilgi sağlamıştır. Araştırıcılar, SAR ile veri toplama işleminde öncelikle zemin ve radyometrik kalibrasyon için test alanına üç köşe reflektörü monte etmişlerdir. Ardından GNSS yer istasyonunu drone'nun başlangıç konumuna yakın bir yere yerleştirilip GNSS kaydı başlatılmış ve büyüme haritalarını oluşturmak için dairesel bir uçuş modeli seçmişlerdir. 
Radar açıldıktan sonra drone 120 m yükseklikten aynı dairesel uçuş rotası takip edilerek farklı tarihlerde uçurulmuştur. Bu şekilde dairesel uçuşlardan elde edilen yansıtma görüntüleri 30x30 cm örnekleme kullanılarak geri projeksiyon algoritması ile işlenmiş ve bitki büyüme haritası üretilmiştir. Üç farklı tarih aralığında elde edilen mısır bitkisi büyüme haritaları

![](https://r.resimlink.com/d4UsFvNDOp.png)

## Yabancı Ot tespiti

Mısır bitkisinde yabancı otun mekânsal dağılımını belirlemek ve haritalamak amacıyla yaptıkları çalışmada, düşük maliyetli küçük bir ticari drone kullanmışlardır. 
Yer seviyesinden 35 m yükseklikten 120 coğrafi referanslı fotoğraf elde etmişlerdir. Araştırıcılar, elde edilen görüntüleri yabancı otun tespit edilmesi için üç farklı yöntemle işlemişlerdir. Bu yöntemler Maksimum Olabilirlik Sınıflandırıcısı (MLC), SAGA GIS'de uygulanan OpenCV kitaplığının Yapay Sinir Ağı modeli (ANN), Nesne Tabanlı Görüntü Analizi (OBIA)’dir. Şekil 8’de bu üç yöntem ile elde edilen yabancı ot haritaları gösterilmiştir. 
Çalışma sonucunda tarlada bulunan yabancı otlar ANN yöntemi için %99.55, MLC yöntemi için %99.50 ve OBIA yöntemi için %99.38 doğrulukla başarılı bir şekilde haritalanmıştır. Ayrıca oluşturulan haritalardan, alana özgü yabancı ot yönetimi için reçete haritası oluşturulmuştur.

![](https://r.resimlink.com/lNicsv.png)


##GPS Teknolojisi ile Rota Oluşturma

Gelişmekte olan teknoloji ile birlikte hayatımızda her geçen gün daha fazla konum tabanlı uygulamalar önem kazanmaktadır. 
Nesne takibi, havacılık sanayi, savunma sanayi, marketing uygulamaları ve çok daha fazlası konum tabanlı uygulamalara örnek olarak verebiliriz. Bu uygulamaların arka planında bulunan GPS teknoloji dünya üzerinde herhangi bir koordinat üzerinde bulunan kişi ve nesnelerin konumunun yüksek doğruluk payı ile belirlenmesi amacıyla üretilmiş modüllerdir. 
Temelde GPS modülleri, GPS uyduları ile haberleşerek GPS uydularından gelen yer ve zaman bilgilerini çekmektedir. Ayrıca GPS modülleri GPS uydularından gelen bir tür radyo sinyalini alıp yorumlayarak yer belirlenmesini gerçekleştirirler. 

## Yöntem

Bu projede DJI drone ile yapılan uçuşta realtime olarak alınan birden fazla veri içerisinde GPS Enlem ve Boylam verilerinin işlenerek Google harita servisi üzerinde drone rotasını göstermeyi hedefledik.

##1. Adım
Veri DJI Asistant 2 uygulaması aracılığıyla cihaz üerinden CSV formatında aldık.
DJI drone uçuş esnasında çok fazla bilgiyi bir arada tutan log dosyası oluşturur. Veriyi DJI Asistant uygulaması aracılığıyla aldık. Biz bu log dosyası içerisinde OSD.latitude ve OSD.longitude sütunlarında verileri düzenleyerek yeniden bir CSV dosyası oluşturduk. Oluşturulan bu csv dosyasını Google Earth aktarmak için kml dosyası formatına çevirerek anlık olarak toplanan lokasyon verilerini harita veya uydu görünümünde gösterdik.

Aşağıda DJI drone üzerinden toplanan verilerin c# ile yazmış olduğumuz tools ile işlenerek yeniden csv olarak paketlenmesi işlemini inceleyebiliriz.


![](https://r.resimlink.com/Jz8DQx.png)

![](https://r.resimlink.com/_pfG3lkz7.png)

Kullanılan KOD dizisi

    using System;
    using System.IO;
    using System.Linq;

     namespace ConsoleApplication
     {
     class Program
     {
        static void Main(string[] args)
        {
            Console.Write("Lütfen seçilecek sütunların numaralarını virgülle ayırarak girin:");
            var input = Console.ReadLine();

            // Girdiyi virgülle parçala ve tamsayı dizisine dönüştür
            var columnsToSelect = input.Split(',').Select(int.Parse).ToArray();

            // CSV dosyasını oku
            using (var reader = new StreamReader("input.csv"))
            {
                // Yeni CSV dosyası oluştur
                using (var writer = new StreamWriter("output.csv"))
                {
                    while (!reader.EndOfStream)
                    {
                        var line = reader.ReadLine().Replace(".", string.Empty);
                        var values = line.Split(';');
                        var modifiedValues = values.Select(val =>
                        {
                            if (val.Length > 1)
                            {
                                val = val.Insert(2, ".");
                            }
                            return val;
                        }).ToArray();

                        var selectedColumns = columnsToSelect.Select(i => modifiedValues[i]);
                        // Sadece seçilen sütunları yaz
                        writer.WriteLine(string.Join(",", selectedColumns));
                    }
                    Console.WriteLine("Lokasyon Dosyası Hazır :)");
                }
            }
            Console.ReadKey();
        }
    }
    }


Buradan alınan veriler Google Earth içe aktar sekmesinden kst formatına çevirilerek google da gösterilebilir.

![](https://r.resimlink.com/RhH19.jpg)

![](https://r.resimlink.com/HcJjIg1yav4Z.png)


