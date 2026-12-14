#  Güvenlik Temelleri (Security Basics)

## 1. Authentication vs Authorization

- Authentication (kimlik doğrulama), bir kullanıcının kim olduğunu doğrulamak için kullanılan güvenlik işlemidir.

- Authorization (yetkilendirme), kimliği doğrulanan kullanıcının hangi kaynaklara erişebileceğini ve hangi işlemleri gerçekleştirebileceğini belirleyen güvenlik işlemidir.

- Authentication, kullanıcı adı, şifre veya biyometrik doğrulama gibi yöntemlerle gerçekleştirilebilir.

- Örneğin bir kullanıcının sisteme giriş yapması authentication, yönetici paneline erişim izninin kontrol edilmesi ise authorization işlemidir.

## 2. JWT – OAuth

- `JWT` (JSON Web Token), taraflar arasında bilgilerin taşınmasını sağlayan ve genellikle dijital olarak imzalanan bir token standardıdır.

- JWT, kullanıcı kimliğinin ve yetki bilgilerinin sunucu tarafından doğrulanması amacıyla kullanılabilir.

- `OAuth` (Open Authorization), bir uygulamanın kullanıcının şifresini almadan belirli kaynaklara sınırlı erişim sağlamasına izin veren bir yetkilendirme standardıdır.

- Örneğin bir uygulamanın kullanıcının izniyle Google hesabındaki takvim bilgilerine erişmesi OAuth ile gerçekleştirilebilir.

- JWT bir token formatı, OAuth ise bir yetkilendirme çerçevesidir.

## 3. SQL Injection – XSS

- `SQL Injection` (SQL enjeksiyonu), kullanıcıdan alınan verilerin güvenli şekilde işlenmemesi sonucunda SQL sorgularının kötü amaçlı olarak değiştirilmesine neden olan bir güvenlik açığıdır.

- SQL Injection saldırıları sonucunda veritabanındaki bilgiler yetkisiz kişiler tarafından okunabilir, değiştirilebilir veya silinebilir.

- `XSS` (Cross-Site Scripting), kötü amaçlı script kodlarının web sayfalarına enjekte edilerek kullanıcıların tarayıcılarında çalıştırılmasına neden olan bir güvenlik açığıdır.

- XSS saldırıları sonucunda kullanıcıların oturum bilgileri ele geçirilebilir veya kullanıcı adına yetkisiz işlemler gerçekleştirilebilir.

- SQL Injection, parametreli sorgular kullanılarak; XSS ise bağlama uygun çıktı kodlama ve gerekli durumlarda HTML temizleme yöntemleri kullanılarak önlenebilir.