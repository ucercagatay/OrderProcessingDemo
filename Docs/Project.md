# 🛠️ Order Processing Demo — Detaylı Proje Rehberi

---

## 🎯 Ne Yapıyoruz?

Bir **sipariş işleme sistemi** yapıyoruz. Gerçek dünyada şöyle çalışır:

1. Müşteri sipariş verir (Order oluşturulur)
2. Sipariş veritabanına kaydedilir
3. Stok kontrol edilir (Inventory Service)
4. Müşteriye bildirim gönderilir (Notification Service)

Bu sistemi **3 ayrı microservice** olarak yazacağız ve aralarında **Kafka** ile haberleşecekler.

---

## 🏗️ Mimari (Büyük Resim)

```
┌─────────────┐      Kafka Event      ┌──────────────────┐
│             │ ──────────────────────>│                  │
│ Order       │   "OrderCreated"       │ Inventory        │
│ Service     │                        │ Service          │
│             │      Kafka Event       │                  │
│ (REST API)  │ ──────────────────────>├──────────────────┤
│             │   "OrderCreated"       │ Notification     │
│             │                        │ Service          │
└──────┬──────┘                        └──────────────────┘
       │
       │ Outbox Pattern
       │ (aynı DB transaction'ında
       │  hem Order hem Event kaydedilir)
       │
  ┌────┴────┐
  │PostgreSQL│
  └─────────┘
```

### Gün 1: Order Service (bugün)
### Gün 2: Kafka + Outbox Pattern
### Gün 3: Inventory + Notification Services + Docker Compose

---

## 📂 Klasör Yapısı (Gün 1 Sonunda Böyle Görünecek)

```
OrderProcessingDemo/
├── OrderProcessingDemo.sln
├── docker-compose.yml
│
├── OrderService.Domain/              ← Saf iş mantığı, hiçbir şeye bağımlı değil
│   ├── Entities/
│   │   └── Order.cs                  ← Sipariş entity'si
│   └── Enums/
│       └── OrderStatus.cs            ← Sipariş durumu (Pending, Confirmed, vs.)
│
├── OrderService.Application/         ← Use case'ler, DTO'lar, interface'ler
│   ├── DTOs/
│   │   ├── CreateOrderDto.cs         ← Sipariş oluşturma isteği
│   │   └── OrderDto.cs               ← Sipariş yanıtı (dış dünyaya gösterilen)
│   ├── Interfaces/
│   │   ├── IOrderRepository.cs       ← Repository sözleşmesi
│   │   └── IOrderService.cs          ← Service sözleşmesi
│   └── Services/
│       └── OrderAppService.cs        ← İş mantığı implementasyonu
│
├── OrderService.Infrastructure/       ← DB erişimi, dış servisler
│   ├── Persistence/
│   │   └── OrderDbContext.cs          ← EF Core DbContext
│   └── Repositories/
│       └── OrderRepository.cs         ← Repository implementasyonu
│
└── OrderService.Api/                  ← HTTP entry point
    ├── Controllers/
    │   └── OrdersController.cs        ← REST API endpoint'leri
    ├── Program.cs                     ← DI registration, middleware
    └── appsettings.json               ← Connection string, config
```

---

# 📅 GÜN 1 — Adım Adım

---

## ✅ Adım 1: Domain Layer — Entity ve Enum

### Hedef: Sipariş verisinin yapısını tanımla

### 📄 Dosya: `OrderService.Domain/Enums/OrderStatus.cs`

```
namespace: OrderService.Domain.Enums

Bir enum oluştur, adı OrderStatus.
Değerleri:
  - Pending = 0      (sipariş oluşturuldu, henüz onaylanmadı)
  - Confirmed = 1    (sipariş onaylandı)
  - Shipped = 2      (sipariş kargoya verildi)
  - Cancelled = 3    (sipariş iptal edildi)
```

### 📄 Dosya: `OrderService.Domain/Entities/Order.cs`

```
namespace: OrderService.Domain.Entities

Bir class oluştur, adı Order.

Property'ler (hepsi public, set kısmı private):
┌──────────────┬──────────┬─────────────────────────────────────┐
│ Adı          │ Tipi     │ Açıklama                            │
├──────────────┼──────────┼─────────────────────────────────────┤
│ Id           │ Guid     │ Benzersiz kimlik (Primary Key)      │
│ CustomerId   │ Guid     │ Hangi müşteri sipariş verdi         │
│ ProductId    │ Guid     │ Hangi ürünü sipariş etti            │
│ Quantity     │ int      │ Kaç adet                            │
│ Price        │ decimal  │ Birim fiyat                         │
│ Status       │ OrderStatus │ Sipariş durumu (enum)            │
│ CreatedAt    │ DateTime │ Ne zaman oluşturuldu                │
└──────────────┴──────────┴─────────────────────────────────────┘

Constructor #1 (public) — Yeni sipariş oluşturmak için:
  Parametreler: customerId, productId, quantity, price
  İçinde:
    - Id = Guid.NewGuid()
    - CustomerId = customerId
    - ProductId = productId
    - Quantity = quantity
    - Price = price
    - Status = OrderStatus.Pending  (her yeni sipariş Pending başlar)
    - CreatedAt = DateTime.UtcNow

Constructor #2 (private, parametresiz) — EF Core için gerekli:
  EF Core veritabanından veri okurken parametresiz constructor ister.
  private Order() { }

Neden "private set"?
  Dışarıdan kimse Order.Status = "Cancelled" diyemesin.
  Status değiştirmek için ileride method yazacağız (örn: order.Cancel())
```

### ✅ Kontrol
- `dotnet build` → hatasız geçmeli
- `git commit -am "Add Order entity and OrderStatus enum"`

---

## ✅ Adım 2: Application Layer — DTO'lar

### Hedef: Dış dünyayla iletişim için veri şekilleri tanımla

DTO = Data Transfer Object. Entity'yi doğrudan dışarıya göstermiyoruz.
Neden? Güvenlik (bazı field'ları gizleyebilirsin) ve esneklik (entity değişirse API değişmez).

### 📄 Dosya: `OrderService.Application/DTOs/CreateOrderDto.cs`

```
namespace: OrderService.Application.DTOs

Bu bir "record" olabilir (immutable, kısa syntax):

Field'lar:
┌──────────────┬──────────┬─────────────────────────────────────┐
│ Adı          │ Tipi     │ Açıklama                            │
├──────────────┼──────────┼─────────────────────────────────────┤
│ CustomerId   │ Guid     │ Müşteri ID (kullanıcı gönderir)     │
│ ProductId    │ Guid     │ Ürün ID (kullanıcı gönderir)        │
│ Quantity     │ int      │ Adet (kullanıcı gönderir)           │
│ Price        │ decimal  │ Fiyat (kullanıcı gönderir)          │
└──────────────┴──────────┴─────────────────────────────────────┘

Neden Id yok? → Id veritabanı oluşturur, kullanıcı göndermez.
Neden Status yok? → Her yeni sipariş otomatik Pending başlar.
Neden CreatedAt yok? → Server tarafında otomatik set edilir.
```

### 📄 Dosya: `OrderService.Application/DTOs/OrderDto.cs`

```
namespace: OrderService.Application.DTOs

Bu da record olabilir. API response'ta döndürülecek veri.

Field'lar:
┌──────────────┬──────────┬─────────────────────────────────────┐
│ Adı          │ Tipi     │ Açıklama                            │
├──────────────┼──────────┼─────────────────────────────────────┤
│ Id           │ Guid     │ Sipariş ID                          │
│ CustomerId   │ Guid     │ Müşteri ID                          │
│ ProductId    │ Guid     │ Ürün ID                             │
│ Quantity     │ int      │ Adet                                │
│ Price        │ decimal  │ Fiyat                               │
│ Status       │ string   │ Durum (string olarak, enum değil)   │
│ CreatedAt    │ DateTime │ Oluşturulma tarihi                  │
└──────────────┴──────────┴─────────────────────────────────────┘

Neden Status string? → API kullanıcısı "0" yerine "Pending" görsün.
  order.Status.ToString() ile enum'u string'e çevirirsin.
```

### ✅ Kontrol
- `dotnet build` → hatasız
- `git commit -am "Add CreateOrderDto and OrderDto"`

---

## ✅ Adım 3: Application Layer — Interface'ler

### Hedef: Repository ve Service sözleşmelerini tanımla

Interface = "Bu methodlar olacak" demek, ama nasıl çalışacağını söylememek.
Neden? → Dependency Injection. Api katmanı "IOrderRepository" bilir,
ama "OrderRepository" bilmez. Böylece veritabanını değiştirsen bile
Api katmanı etkilenmez.

### 📄 Dosya: `OrderService.Application/Interfaces/IOrderRepository.cs`

```
namespace: OrderService.Application.Interfaces

Bir interface, adı IOrderRepository.

Method'lar:
┌─────────────────────────────────────────────────────────────────────┐
│ Task<Order> AddAsync(Order order, CancellationToken ct)             │
│   → Yeni sipariş ekle, eklenen siparişi döndür                     │
│                                                                     │
│ Task<Order?> GetByIdAsync(Guid id, CancellationToken ct)            │
│   → ID ile sipariş bul, yoksa null döndür                           │
│                                                                     │
│ Task<IEnumerable<Order>> GetAllAsync(CancellationToken ct)          │
│   → Tüm siparişleri döndür                                         │
└─────────────────────────────────────────────────────────────────────┘

Not: CancellationToken neden var?
  HTTP isteği iptal edilirse (kullanıcı sayfayı kapattı), DB sorgusu
  da iptal olsun diye. Best practice.

Not: Order? nedeki "?" ne?
  Nullable reference type. "Bu method null dönebilir" demek.
  Bulamazsa null döner.
```

### 📄 Dosya: `OrderService.Application/Interfaces/IOrderService.cs`

```
namespace: OrderService.Application.Interfaces

Bir interface, adı IOrderService.

Method'lar:
┌─────────────────────────────────────────────────────────────────────┐
│ Task<OrderDto> CreateOrderAsync(CreateOrderDto dto,                  │
│                                 CancellationToken ct)               │
│   → DTO'dan Order oluştur, kaydet, OrderDto döndür                  │
│                                                                     │
│ Task<OrderDto?> GetOrderByIdAsync(Guid id, CancellationToken ct)    │
│   → ID ile sipariş bul, OrderDto olarak döndür                      │
│                                                                     │
│ Task<IEnumerable<OrderDto>> GetAllOrdersAsync(CancellationToken ct) │
│   → Tüm siparişleri OrderDto listesi olarak döndür                  │
└─────────────────────────────────────────────────────────────────────┘

Not: Neden IOrderService ayrı?
  Controller doğrudan repository çağırmasın.
  Service katmanı iş mantığı ekler (validasyon, mapping, event yayınlama vs.)
```

### ✅ Kontrol
- `dotnet build` → hatasız
- `git commit -am "Add repository and service interfaces"`

---

## ✅ Adım 4: Application Layer — Service Implementasyonu

### Hedef: İş mantığını yaz (DTO → Entity → Repository → DTO)

### 📄 Dosya: `OrderService.Application/Services/OrderAppService.cs`

```
namespace: OrderService.Application.Services

Bir class, adı OrderAppService. IOrderService implement eder.

Constructor:
  private readonly IOrderRepository _repository;
  public OrderAppService(IOrderRepository repository)
  {
      _repository = repository;
  }

Method: CreateOrderAsync
  1. CreateOrderDto'dan yeni Order entity oluştur:
     var order = new Order(dto.CustomerId, dto.ProductId, dto.Quantity, dto.Price);
  2. Repository'e kaydet:
     var saved = await _repository.AddAsync(order, ct);
  3. Entity'yi OrderDto'ya dönüştür (manuel mapping):
     return new OrderDto(
         saved.Id,
         saved.CustomerId,
         saved.ProductId,
         saved.Quantity,
         saved.Price,
         saved.Status.ToString(),
         saved.CreatedAt
     );

Method: GetOrderByIdAsync
  1. Repository'den Order getir:
     var order = await _repository.GetByIdAsync(id, ct);
  2. Null check:
     if (order is null) return null;
  3. OrderDto'ya dönüştür ve döndür

Method: GetAllOrdersAsync
  1. Repository'den tüm Order'ları getir
  2. Her birini OrderDto'ya dönüştür (LINQ Select kullan)
  3. Döndür

Not: Neden OrderAppService, OrderService değil?
  OrderService.Application.Services.OrderService → namespace ile
  class adı çakışır. "App" prefix karışıklığı önler.
```

### ✅ Kontrol
- `dotnet build` → hatasız
- `git commit -am "Add OrderAppService implementation"`

---

## ✅ Adım 5: Infrastructure Layer — EF Core + PostgreSQL

### Hedef: Veritabanı bağlantısını kur

### NuGet Paketleri Ekle (terminal'de):

```bash
cd OrderService.Infrastructure
dotnet add package Microsoft.EntityFrameworkCore
dotnet add package Npgsql.EntityFrameworkCore.PostgreSQL
cd ../OrderService.Api
dotnet add package Microsoft.EntityFrameworkCore.Design
cd ..
```

### 📄 Dosya: `OrderService.Infrastructure/Persistence/OrderDbContext.cs`

```
namespace: OrderService.Infrastructure.Persistence

Bir class, DbContext'ten extend eder.

Property:
  public DbSet<Order> Orders { get; set; }

Constructor:
  public OrderDbContext(DbContextOptions<OrderDbContext> options)
      : base(options) { }

Override: OnModelCreating(ModelBuilder modelBuilder)
  modelBuilder.Entity<Order>(entity =>
  {
      entity.HasKey(e => e.Id);                           // Primary Key
      entity.Property(e => e.CustomerId).IsRequired();    // Zorunlu
      entity.Property(e => e.ProductId).IsRequired();     // Zorunlu
      entity.Property(e => e.Quantity).IsRequired();      // Zorunlu
      entity.Property(e => e.Price).HasColumnType("decimal(18,2)");  // Para birimi hassasiyeti
      entity.Property(e => e.Status)
            .HasConversion<string>()                      // Enum'u DB'de string olarak sakla
            .HasMaxLength(20);
      entity.Property(e => e.CreatedAt).IsRequired();
  });

Not: HasConversion<string>() neden?
  DB'de "0" yerine "Pending" yazması daha okunabilir.
  Debug/query yaparken kolaylık sağlar.

Not: decimal(18,2) neden?
  Para birimi için standart: 18 hane toplam, 2 hane virgülden sonra.
```

### 📄 Dosya: `OrderService.Infrastructure/Repositories/OrderRepository.cs`

```
namespace: OrderService.Infrastructure.Repositories

Bir class, IOrderRepository implement eder.

Constructor:
  private readonly OrderDbContext _context;
  public OrderRepository(OrderDbContext context)
  {
      _context = context;
  }

Method: AddAsync
  1. await _context.Orders.AddAsync(order, ct);
  2. await _context.SaveChangesAsync(ct);
  3. return order;

Method: GetByIdAsync
  1. return await _context.Orders.FirstOrDefaultAsync(o => o.Id == id, ct);

Method: GetAllAsync
  1. return await _context.Orders.ToListAsync(ct);

Not: SaveChangesAsync neden AddAsync'te var, Get'lerde yok?
  Add = veritabanını değiştiriyor (INSERT), kaydetmek lazım.
  Get = sadece okuma (SELECT), kaydetmeye gerek yok.
```

### ✅ Kontrol
- `dotnet build` → hatasız
- `git commit -am "Add EF Core DbContext and OrderRepository"`

---

## ✅ Adım 6: Docker Compose — PostgreSQL

### Hedef: Tek komutla PostgreSQL ayağa kaldır

### 📄 Dosya: `docker-compose.yml` (solution kök klasöründe)

```yaml
version: '3.9'

services:
  postgres-orders:
    image: postgres:16-alpine
    container_name: postgres-orders
    environment:
      POSTGRES_DB: orders_db
      POSTGRES_USER: postgres
      POSTGRES_PASSWORD: postgres
    ports:
      - "5432:5432"
    volumes:
      - postgres_orders_data:/var/lib/postgresql/data

volumes:
  postgres_orders_data:
```

### Terminal:

```bash
docker compose up -d
docker ps                    # postgres-orders çalışıyor olmalı
```

### ✅ Kontrol
- `docker ps` → postgres-orders RUNNING
- `git commit -am "Add docker-compose for PostgreSQL"`

---

## ✅ Adım 7: API Layer — Her Şeyi Birleştir

### Hedef: Controller + DI + Migration + Swagger

### 📄 Dosya: `OrderService.Api/appsettings.json`

ConnectionStrings ekle:
```json
{
  "ConnectionStrings": {
    "OrdersDatabase": "Host=localhost;Port=5432;Database=orders_db;Username=postgres;Password=postgres"
  },
  ... (geri kalanı olduğu gibi kalsın)
}
```

### 📄 Dosya: `OrderService.Api/Program.cs`

```
Mevcut Program.cs'i düzenle. Şunları ekle:

1. DbContext register et:
   builder.Services.AddDbContext<OrderDbContext>(options =>
       options.UseNpgsql(builder.Configuration
           .GetConnectionString("OrdersDatabase")));

2. Repository register et (Scoped):
   builder.Services.AddScoped<IOrderRepository, OrderRepository>();

3. Service register et (Scoped):
   builder.Services.AddScoped<IOrderService, OrderAppService>();

4. Controllers ekle (zaten var olabilir):
   builder.Services.AddControllers();

5. Swagger ekle (zaten var olabilir):
   builder.Services.AddEndpointsApiExplorer();
   builder.Services.AddSwaggerGen();

Neden Scoped?
  Her HTTP request için yeni bir instance oluşturulur.
  DbContext Scoped olmalı (request boyunca aynı connection).
  Repository ve Service de DbContext'e bağlı → Scoped.

Gerekli using'ler:
  using OrderService.Infrastructure.Persistence;
  using OrderService.Application.Interfaces;
  using OrderService.Application.Services;
  using OrderService.Infrastructure.Repositories;
  using Microsoft.EntityFrameworkCore;
```

### Migration Oluştur (terminal):

```bash
# dotnet-ef tool yoksa yükle:
dotnet tool install --global dotnet-ef

# Migration oluştur:
cd OrderService.Api
dotnet ef migrations add InitialCreate \
    --project ../OrderService.Infrastructure \
    --startup-project .

# Veritabanına uygula:
dotnet ef database update \
    --project ../OrderService.Infrastructure \
    --startup-project .

cd ..
```

### 📄 Dosya: `OrderService.Api/Controllers/OrdersController.cs`

```
namespace: OrderService.Api.Controllers

[ApiController]
[Route("api/[controller]")]
class OrdersController : ControllerBase

Constructor:
  private readonly IOrderService _orderService;
  public OrdersController(IOrderService orderService)
  {
      _orderService = orderService;
  }

Endpoint #1: POST /api/orders
  [HttpPost]
  public async Task<IActionResult> CreateOrder(
      [FromBody] CreateOrderDto dto,
      CancellationToken ct)
  {
      var result = await _orderService.CreateOrderAsync(dto, ct);
      return CreatedAtAction(
          nameof(GetOrderById),
          new { id = result.Id },
          result);
  }

  CreatedAtAction ne yapar?
    HTTP 201 Created döndürür + Location header'da yeni kaynağın
    URL'ini verir. REST best practice.

Endpoint #2: GET /api/orders/{id}
  [HttpGet("{id:guid}")]
  public async Task<IActionResult> GetOrderById(Guid id, CancellationToken ct)
  {
      var order = await _orderService.GetOrderByIdAsync(id, ct);
      if (order is null) return NotFound();
      return Ok(order);
  }

Endpoint #3: GET /api/orders
  [HttpGet]
  public async Task<IActionResult> GetAllOrders(CancellationToken ct)
  {
      var orders = await _orderService.GetAllOrdersAsync(ct);
      return Ok(orders);
  }
```

### Test Et:

```bash
dotnet run --project OrderService.Api
```

Tarayıcıda: `https://localhost:7XXX/swagger` (port numarasını terminal'de göreceksin)

Swagger UI'da:
1. POST /api/orders → "Try it out" → şu JSON'u gönder:
   {
   "customerId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
   "productId": "3fa85f64-5717-4562-b3fc-2c963f66afa7",
   "quantity": 2,
   "price": 29.99
   }
2. 201 Created dönmeli
3. GET /api/orders → az önce oluşturduğun siparişi görmeli

### ✅ Kontrol
- Swagger'da POST çalışıyor
- GET çalışıyor
- `git commit -am "Add API layer, DI setup, migrations, OrdersController"`
- `git push`

---

# 🎉 GÜN 1 TAMAMLANDI

Bu noktada elinde:
- ✅ Clean Architecture katmanlı .NET 8 Web API
- ✅ PostgreSQL'e Order kaydetme
- ✅ Swagger UI ile test
- ✅ Dependency Injection (Scoped)
- ✅ Entity Framework Core migrations
- ✅ Repository Pattern
- ✅ DTO Pattern (Entity dışarıya çıkmıyor)
- ✅ Docker Compose ile PostgreSQL

TestGorilla için pratik ettiğin konular:
- async/await + CancellationToken
- LINQ (FirstOrDefaultAsync, ToListAsync, Select)
- DI lifetimes (Scoped)
- Records (DTO'lar için)
- Nullable reference types (Order?)
- EF Core (DbContext, DbSet, migrations, OnModelCreating)

---

# 📅 GÜN 2 — Kafka + Outbox Pattern (Yarın)

> Gün 1'i bitirince bana söyle, Gün 2 rehberini bu detayda yazacağım.

Genel hatlar:
- Kafka'yı docker-compose'a ekle
- OutboxMessage entity + tablosu oluştur
- Order oluşturulurken aynı transaction'da OutboxMessage yaz
- BackgroundService ile Outbox'ı poll edip Kafka'ya gönder
- Idempotency için MessageId

---

# 📅 GÜN 3 — Inventory + Notification + Final (Perşembe)

> Gün 2'yi bitirince yazılacak.

Genel hatlar:
- Inventory Service: Kafka'dan OrderCreated event dinler
- Notification Service: OrderCreated event dinler
- Docker Compose: tüm servisler + Kafka + PostgreSQL
- README.md: mimari diyagram, kurulum, endpoints
- GitHub'a push, pinle

---

# 💡 Sık Sorulacak Sorular

**Q: record nedir, class'tan farkı ne?**
record = immutable veri taşıyıcı. Otomatik Equals, GetHashCode, ToString verir.
DTO'lar için ideal çünkü bir kere oluşturup değiştirmezsin.

**Q: CancellationToken nedir?**
HTTP isteği iptal edildiğinde (kullanıcı sayfayı kapattı) devam eden
DB sorgusunu da iptal etmeye yarar. Her async method'a eklemek best practice.

**Q: Neden Repository Pattern?**
DbContext'i doğrudan Controller'da kullanabilirdik. Ama:
1. Test edilebilirlik: Mock repository yapabilirsin
2. Soyutlama: Yarın MongoDB'ye geçsen sadece Repository değişir
3. Separation of Concerns: Her katman kendi işini yapar

**Q: Neden DTOs?**
Entity'yi doğrudan API'ye döndürürsen:
1. Tüm field'lar açığa çıkar (güvenlik riski)
2. Entity değişince API da değişir (kırılgan)
3. Circular reference problemi (Entity'de navigation property varsa)

**Q: Scoped vs Singleton vs Transient ne zaman?**
- Scoped: Her request'te yeni (DbContext, Repository, Service)
- Singleton: Uygulama boyunca tek (Cache, Logger, Configuration)
- Transient: Her çağrıda yeni (hafif utility class'lar)

**Q: FirstOrDefault vs SingleOrDefault?**
- FirstOrDefault: Birden fazla sonuç olabilir, ilkini al
- SingleOrDefault: Sadece 1 sonuç bekliyorum, 2+ varsa HATA fırlat
- ID ile arama → SingleOrDefault daha doğru (ama FirstOrDefault da çalışır)