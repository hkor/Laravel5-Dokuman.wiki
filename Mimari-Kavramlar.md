## **Yaşam Döngüsü Gereksinimleri**

**#Giriş**

**#Yaşam Döngüsüne Genel Bakış**

**#Servis Sağlayıcılara Odaklanma**

***


## **#Giriş**

"Gerçek dünyada" herhangi bir aracı kullanırken, bu aracın nasıl çalıştığı anladığımızda, kendinden emin hissederiz. Uygulama geliştirmede bu durum farklı değildir. Geliştirme araçlarınızın nasıl çalıştığını anladığınızda, bunları kullanırken daha rahat ve kendinden emin hissedersiniz.

Bu dokümanın amacı, Laravel Framework'ün nasıl çalıştığına dair kullanışlı ve üst düzey bilgiler sunmaktır.Genel Faremwork yapısını daha iyi tanıtarak, her şey daha az "büyülü" hissedilirr ve uygulamalarınızı geliştirmeye kendinizden emin olabilirsiniz. Eğer tüm kavramları aynı anda anlamıyorsa cesaretini kırmamalısın! Neler olup bittiğinin temelini kavramaya çalışın ve dokumanın diğer bölümlerini incelerken bilginiz artacaktır.

## **#Yaşam Döngüsüne Genel Bakış**

### Öncelikli Şeyler
Bir Laravel uygulamasında tüm isteklerin giriş noktası `public/index.php` dosyasıdır.Tüm istekler web sunucusu yapılandırılması sayesinde(Apache / Nginx)   bu dosyaya yönlenir. index.php dosyası fazla kod içermez. Daha doğrusu, framework'ün arka planının yüklenmesi için basit bir başlangıç noktasıdır.

Index.php dosyası Composer tarafından oluşturulan otomatik yükleyici tanımlamasını yükler ve daha sonra Bootstrap / app.php komut dosyasından Laravel uygulamasının bir örneğini alır. Laravel'in kendisi tarafından yapılan ilk iş, uygulamanın bir örneğini oluşturmaktır. Bknz(service container).

### HTTP / Konsol Çekirdekleri

Sonra, gelen istek, uygulamaya giren istek türüne bağlı olarak HTTP çekirdeği veya konsol çekirdeğine gönderilir.Bu iki çekirdek, tüm taleplerin bir uçtan bir uca aktığı merkez konum olarak hizmet eder. Şimdilik, yalnızca `app/Http/Kernel.php`'de bulunan HTTP çekirdeğine odaklanalım.