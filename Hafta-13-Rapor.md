# Concurrency & Parallel Programming

## 1. Concurrency vs Parallelism

- Concurrency (eşzamanlılık), birden fazla görevin aynı zaman aralığında ilerlemesini sağlayan çalışma yöntemidir.

- Parallelism (paralellik), birden fazla görevin aynı anda farklı işlemci çekirdeklerinde yürütülmesidir.

- Concurrency, görevler arasında geçiş yapılarak tek çekirdekli sistemlerde de gerçekleştirilebilir.

- Parallelism, görevlerin aynı anda çalıştırılması sayesinde işlem süresinin azaltılmasını ve performansın artırılmasını sağlayabilir.

## 2. Race Condition

- Race condition (yarış durumu), birden fazla işlemin veya thread'in paylaşılan bir veriye kontrolsüz şekilde erişmesi sonucunda işlemlerin sırasına bağlı olarak hatalı sonuçların oluşması durumudur.

- Özellikle birden fazla thread aynı veriyi eşzamanlı olarak değiştirmeye çalıştığında ortaya çıkabilir.

- Örneğin iki thread aynı sayaç değerini artırmaya çalıştığında güncellemelerden biri kaybolabilir.

- Race condition, uygun senkronizasyon mekanizmaları kullanılarak önlenebilir.

## 3. Mutex – Semaphore – Lock

- `Mutex` (mutual exclusion), paylaşılan bir kaynağa aynı anda yalnızca bir thread'in erişmesini sağlayan senkronizasyon mekanizmasıdır.

- `Semaphore`, belirli sayıda thread'in aynı anda bir kaynağa erişmesine izin veren sayaç tabanlı bir senkronizasyon mekanizmasıdır.

- `Lock` (kilit), paylaşılan kaynaklara erişimi kontrol etmek ve eşzamanlı işlemler arasında veri tutarlılığını korumak için kullanılan genel bir mekanizmadır.

- Bu mekanizmalar sayesinde race condition gibi eşzamanlılık kaynaklı hatalar önlenebilir ve paylaşılan kaynakların güvenli şekilde kullanılması sağlanabilir.