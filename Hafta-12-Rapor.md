# Bellek ve Performans Derinliği

## 1. Stack vs Heap

- Stack (yığın), genellikle fonksiyon çağrılarının, yerel değişkenlerin ve fonksiyon parametrelerinin tutulduğu bellek alanıdır.

- Heap (öbek), çalışma zamanında dinamik olarak oluşturulan nesnelerin ve verilerin saklandığı bellek alanıdır.

- Stack üzerindeki bellek, fonksiyonların çalışması tamamlandığında otomatik olarak serbest bırakılır.

- Heap üzerindeki bellek ise kullanılan programlama diline bağlı olarak manuel veya otomatik şekilde yönetilebilir.

- Stack üzerinde bellek ayırma işlemleri genellikle daha hızlıdır. Heap ise daha esnek bellek kullanımına olanak sağlar.

## 2. Garbage Collection (GC)

- Garbage Collection (çöp toplama), artık kullanılmayan nesnelerin kapladığı bellek alanının otomatik olarak serbest bırakılması işlemidir.

- Garbage Collector, uygulama tarafından artık erişilemeyen nesneleri belirleyerek bellekte kapladıkları alanı geri kazanır.

- Bu işlem geliştiricinin bellek yönetimini manuel olarak yapma ihtiyacını azaltabilir.

- Java, Kotlin ve C# gibi programlama dillerinde otomatik bellek yönetimi bulunur. Garbage Collection işlemleri uygulamanın performansını geçici olarak etkileyebilir.

## 3. Memory Leak

- Memory leak (bellek sızıntısı), artık ihtiyaç duyulmayan verilerin bellekte tutulmaya devam etmesi durumudur.

- Kullanılmayan nesnelere ait referansların tutulması veya dinamik olarak ayrılan belleğin serbest bırakılmaması nedeniyle oluşabilir.

- Örneğin Android uygulamalarında kapatılmış bir ekranın referansının tutulmaya devam etmesi bellek sızıntısına neden olabilir.

- Bellek sızıntıları zamanla bellek kullanımının artmasına, uygulamanın yavaşlamasına veya çökmesine neden olabilir.

- Gereksiz referansların kaldırılması ve bellek analiz araçlarının kullanılması bellek sızıntılarının önlenmesine ve tespit edilmesine yardımcı olabilir.