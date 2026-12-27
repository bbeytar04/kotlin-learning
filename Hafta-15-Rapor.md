# HTTP ve Web Derinliği (HTTP & Web)

## 1. HTTP Request – Response

- `HTTP Request` (HTTP isteği), istemcinin sunucudan bir kaynak talep etmek veya sunucuya veri göndermek amacıyla oluşturduğu istektir.

- HTTP Request, istek metodu (method), kaynak adresi, başlıklar (headers) ve gerekli durumlarda gövde (body) bölümlerinden oluşur.

- `HTTP Response` (HTTP yanıtı), sunucunun istemciden gelen isteği işledikten sonra istemciye gönderdiği yanıttır.

- HTTP Response, durum kodu (status code), başlıklar (headers) ve varsa gövde (body) bölümlerinden oluşur.

- Örneğin bir kullanıcının ürün bilgilerini görüntülemek için sunucuya istek göndermesi HTTP Request, sunucunun ürün bilgilerini göndermesi ise HTTP Response işlemidir.

## 2. HTTP Status Codes

- `HTTP Status Code` (HTTP durum kodu), sunucunun istemciden gelen isteğe verdiği yanıtın sonucunu belirten üç basamaklı bir koddur.

- `200 OK`, isteğin başarılı bir şekilde gerçekleştirildiğini belirtir.

- `400 Bad Request`, istemci tarafından gönderilen isteğin hatalı olduğunu belirtir.

- `401 Unauthorized`, geçerli kimlik doğrulama bilgilerinin bulunmadığını belirtir.

- `403 Forbidden`, ilgili kaynağa erişim izninin bulunmadığını belirtir.

- `404 Not Found`, istenen kaynağın sunucuda bulunamadığını belirtir.

- `500 Internal Server Error`, sunucu tarafında beklenmeyen bir hata meydana geldiğini belirtir.

## 3. CORS

- `CORS` (Cross-Origin Resource Sharing), farklı originlere sahip web uygulamaları arasında kontrollü kaynak paylaşımını sağlayan bir mekanizmadır.

- Origin, protokol, alan adı ve port bilgilerinin birleşiminden oluşur.

- CORS, sunucunun hangi originlerin tarayıcı üzerinden kaynaklarına erişebileceğini belirlemesini sağlar.

- CORS, sunucu tarafından gönderilen HTTP yanıt başlıkları aracılığıyla yapılandırılabilir.

- Örneğin farklı portlarda çalışan frontend ve backend uygulamaları arasındaki kaynak paylaşımı uygun CORS izinleri tanımlanarak gerçekleştirilebilir.