# Yazılım Mimarisi Temelleri

## 1. Monolith vs Microservice

- Monolith (monolitik mimari), bir uygulamanın tüm bileşenlerinin tek bir uygulama içerisinde geliştirildiği ve çalıştırıldığı mimari yapıdır.

- Microservice (mikroservis mimarisi), bir uygulamanın farklı görevleri yerine getiren bağımsız servislerden oluştuğu mimari yapıdır.

- Mikroservis mimarisinde her servis bağımsız olarak geliştirilebilir, dağıtılabilir ve ölçeklendirilebilir.

- Monolitik mimarinin yönetilmesi başlangıçta daha kolay olabilirken mikroservis mimarisi büyük projelerde daha fazla esneklik sağlayabilir.

## 2. MVC – MVVM

- MVC (Model–View–Controller), uygulamanın veri, kullanıcı arayüzü ve kontrol işlemlerini birbirinden ayıran bir mimari desendir.

- `Model` verileri yönetir, `View` verileri kullanıcıya gösterir ve `Controller` kullanıcıdan gelen istekleri yönetir.

- MVVM (Model–View–ViewModel), kullanıcı arayüzü ile uygulamanın veri ve iş mantığını birbirinden ayıran bir mimari desendir.

- `ViewModel`, Model'den gelen verileri kullanıcı arayüzüne uygun hale getirir ve arayüzün durumunu yönetir.

## 3. State Management

- State management (durum yönetimi), bir uygulamanın mevcut durumunun saklanması ve güncellenmesi işlemidir.

- Kullanıcının giriş durumu veya alışveriş sepetindeki ürünler uygulama durumuna örnek olarak verilebilir.

- Uygulamanın durumu değiştiğinde kullanıcı arayüzünün de bu değişikliğe uygun şekilde güncellenmesi sağlanabilir.

- Android uygulamalarında `ViewModel`, `StateFlow` ve `LiveData` gibi yapılar durum yönetiminde kullanılabilir.

## 4. Katmanlı Mimari (Service–Repository–Controller)

- Layered architecture (katmanlı mimari), bir uygulamanın farklı sorumluluklara sahip katmanlara ayrıldığı mimari yapıdır.

- `Controller`, kullanıcıdan gelen istekleri karşılamak ve ilgili Service katmanına iletmek için kullanılır.

- `Service`, uygulamanın iş mantığını ve iş kurallarını yönetmek için kullanılır.

- `Repository`, veritabanı veya diğer veri kaynaklarına erişim işlemlerini yönetmek için kullanılır.

- Bu katmanlar sayesinde kodun daha düzenli, yönetilebilir ve test edilebilir olması sağlanabilir.