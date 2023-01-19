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

## Olumsuz yanları

Drone kullanımını sınırlayan en büyük dezavantaj pil süresinin yetersiz olmasıdır. Drone pillerinin kullanım süresi genel olarak 20-50 dakika arasında değişmektedir. Pil sorununun çözümü için enerjisini kablolu kullanım ile sağlayan drone’lar geliştirilmiştir. Bu kullanımlarında da kabloların elektrik tellerine veya ağaç gibi çevredeki engellere takılması gibi sorunlar yaşanabilmektedir. 
Ayrıca drone’un havada şarj edilerek kullanım süresinin uzatılmasına yönelik sistemler üzerinde çalışmalar devam etmektedir. Bu sistemler de oluşturulan şarj kulelerinde indüksiyonlu bobin ile alternatif elektromanyetik bir alan oluşturulmakta ve drone üzerinde bulunan ikinci bir bobin ile de pil şarj edilmektedir. 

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

![](https://r.resimlink.com/HcJjIg1yav4Z.png)

