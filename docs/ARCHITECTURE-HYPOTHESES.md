# Mantıksal mimari hipotezleri — karar değildir

[Merkez indeks](INDEX.md) · [Ürün başlangıcı](PRODUCT-BASELINE.md) · [Karar kaydı](DECISION-REGISTER.md)

| Mantıksal alan | Sorumluluk | Güven sınırı |
|---|---|---|
| Experience | Panel, terminal, kullanıcı dokümantasyonu | Sadece güvenli ve yetkili sonuçlar |
| Control | Tenant, kimlik, entitlement, politika, quota | Yönetim yetkisi ayrı |
| Integration | Connector, kaynak veri, retry, karantina; [sağlayıcı sözleşmesi](INTEGRATION-STANDARD.md) | Dış veri güvenilmez; kimlik bilgileri izole |
| Commerce/Finance | Kanonik olaylar, finans kuralları, mutabakat | Tenant bazında özel veri ve sonuç |
| Semantic/Query | Metrik, boyut, filtre, toplama, veri kalitesi | Türetilmiş veri yetkisi |
| Shared Knowledge | Lisanslı global olay/ekonomi/bilim verisi | Özel müşteri girdisi içermez |
| Restricted Intelligence | Bilimsel yürütme, hesaplama grafiği, etki, tahmin | Sunucu tarafında, tenant kapsamı |
| Research | Deney, model registry, benchmark, release | Üretimden ayrılmış; yetkili erişim |
| Management | Telemetri, yedek, kurtarma, güvenlik | Ayrı operasyon rolleri |

Bu alanlar fiziksel servis listesi değildir. Kritik finansal sonuçların doğruluğu ile dış istihbarat/AI kullanılabilirliği birbirinden bağımsız olmalıdır (SRC-115, 138, 245–251, 289).

<a id="teknoloji-adaylari"></a>
## İlk teknoloji karşılaştırması (öneri)

- Ana backend: Go, Java + Spring Boot/Modulith, TypeScript + Fastify, C# + ASP.NET Core. Rust/Axum ve Rails de alternatif olarak değerlendirilir.
- Panel: React/Vite ve Next.js aynı yoğun analitik senaryoda karşılaştırılır; kamu sitesi ve oturumlu uygulama ayrı ihtiyaçtır.
- İşlemsel veri: PostgreSQL güçlü aday; alternatifler ve tenant modeli doğrulanmalıdır.
- Bilimsel yürütme: Python ekosistemi; DuckDB/Polars/Arrow gibi açık araçlar, gerekli durumda Rust; üretim hesaplaması referans testlere tabi.
- Analitik: PostgreSQL özetleri ile ClickHouse veya uygun analitik motorlar karşılaştırılır. Başlangıçtan her veri sistemi kurulmaz.
- Başlangıç topolojisi: modüler çekirdek, ayrılabilir worker, özel araştırma ve hesaplama güven sınırları. Fiziksel ayrımlar tehdit, iş yükü ve operasyon maliyetine göre seçilir.

İlk araştırma referansları: [Go diagnostics](https://go.dev/doc/diagnostics), [Spring Modulith](https://spring.io/projects/spring-modulith/), [Fastify plugins](https://fastify.dev/docs/latest/Reference/Plugins/), [ASP.NET Core performance](https://learn.microsoft.com/en-us/aspnet/core/performance/overview), [DuckDB Python](https://duckdb.org/docs/stable/clients/python/overview). Bu kaynaklar araç yeteneklerini destekler; projeye özgü performans üstünlüğünü kanıtlamaz.

**3 Aralık 2026 — adayların ölçüm kapsamı.** API ve bağlayıcı için Go, JVM, TypeScript veya .NET arasından iş yüküne ve bakım kapasitesine göre kısa liste oluşturulur. Rust/Axum uygun bir API adayı olarak aynı koşullarda denenebilir. Hesaplamada önce uygun hazır motor ölçülür. Örneğin Python üzerinden Polars'ın Rust çekirdeği kullanılabilir. Özel bir Rust uygulaması, profil belirli bir hesaplama darboğazı gösterdiğinde aynı veri, doğruluk koşulları ve kaynak bütçesinde karşılaştırılır. Dağıtım ve yönetilen servis kararı D-007, uygulama adayları D-008, bilimsel yöntem ve veri uygunluğu D-009 kapsamında açık. [Axum](https://github.com/tokio-rs/axum) · [Rust bellek sahipliği](https://doc.rust-lang.org/book/ch04-01-what-is-ownership.html) · [Polars](https://docs.pola.rs/) · [G3 ölçüm planı](platform/PERFORMANCE_ENGINEERING_STANDARD.md#teknoloji-poc-olcum-plani)

Shopify'ın modüler çekirdek deneyimi, bileşen bağımlılıklarının yönetimi için bir örnektir. Discord'un Read States vakası, belirli bir Go servisinde ölçülen gecikme sıçramalarının Rust alternatifini deneme gerekçesi olduğunu gösterir. Projemiz için karar kanıtı, kendi iş yükümüzün sonuçlarıdır. [Shopify mühendislik yazısı](https://shopify.engineering/shopify-monolith) · [Discord Read States vakası](https://discord.com/blog/why-discord-is-switching-from-go-to-rust)

<a id="adr-d008-taslak"></a>
## ADR taslağı — D-008 teknoloji ve fiziksel sınırlar (öneri, karar değildir)

**Durum:** 3 Aralık 2026 öneri; PoC yapılmadı. [D-021](DECISION-REGISTER.md#onaylı-kararlar) uyarınca hedef duruma göre değerlendirilir: çok bölgeli, çok sağlayıcılı (pazar yeri, ödeme, muhasebe, reklam), çok mağazalı veri çekme; simülasyon ve kişiselleştirilebilir arayüz; mobil, tablet ve masaüstü istemciler. Kütüphane olgunluğu, lisans ve mevzuat uygunluğu kesinleşmeden güncel birincil kaynakla yeniden kontrol edilir.

**Önerilen dil ve iş yükü eşlemesi**

| İş yükü | Doğası | Önerilen dil | Gerekçe |
|---|---|---|---|
| Entegrasyon ve veri çekme | Yoğun eşzamanlı ağ isteği, sağlayıcı limitleri, webhook, yeniden deneme | Go (PoC alternatifi .NET) | Düşük bellekle yüksek eşzamanlılık, öngörülebilir gecikme, tek dosyalık dağıtım, bölgelere çoğaltma kolaylığı |
| Finans çekirdeği ve ürün API'si | İş kuralı, finansal doğruluk, tenant ve yetki | Entegrasyonla aynı backend dili | Finansal kurallar tek dilde ve tek yerde kalır |
| Simülasyon, tahmin, istatistik | Ağır sayısal hesap | Python | Bilimsel ekosistem; sıcak noktalar Rust uzantısıyla (PyO3) hızlandırılabilir |
| Arayüz | Yoğun etkileşim, büyük tablo/grafik, cihaz profilleri | TypeScript + React | Tipler OpenAPI'den üretilen istemciyle paylaşılır |
| Kullanıcı formülü yürütme | Güvenli ve sınırlı hesap | SQL'e derlenen kısıtlı ifade dili; gerekirse Rust/WASM sandbox | `eval` yok; [güvenli yürütme ilkeleri](platform/tooling/DATA-VIEWS-AND-EDITORS.md#362-güvenli-yürütme-ilkeleri) |

Toplam dil sayısı üçtür (TypeScript, backend dili, Python); Rust yalnız aşağıdaki tetiklerle ve tanımlı sınırlarda eklenir. TypeScript ana backend dili olarak önerilmez: hedef iş yükünde veri çekme yoğunluğu, işletim maliyeti ve para hesabının sayı tipi riski ağır basar. Go'da yerleşik decimal tipi yoktur; para kütüphanesi PoC'de yuvarlama ve referans örneklerle sınanır. .NET'in yerleşik `decimal` tipi bu noktada karşılaştırma gerekçesidir.

**Rust tetikleri (baştan yeri belli, ölçümle açılır)**

| Yer | Tetik koşulu |
|---|---|
| Python hesaplama çekirdeği (PyO3) | Profil, hazır motorların (Polars/DuckDB/NumPy) aynı doğruluk ve kaynak bütçesinde hedefi karşılamadığı belirli bir sıcak noktayı gösterir. |
| Tarayıcıda WASM modülü | Hedef cihaz profilinde büyük veri hesabı veya çizimi etkileşim bütçesini aşar ve sunucu tarafı toplama çözüm değildir. |
| Formül/ifade sandbox'ı | SQL'e derleme ihtiyacı karşılamaz ve kullanıcı tanımlı hesabın izole yürütülmesi gerekir. |
| Bağlayıcı veya API sıcak yolu | Backend dili, ölçülen bir gecikme/bellek sorununu aynı yükte çözemez (örnek: [Discord Read States](https://discord.com/blog/why-discord-is-switching-from-go-to-rust)). |

**Hedefe göre baştan kurulacak yapılar (altyapı miktarı yükle büyür)**

- **Modüler sınırlar ve fiziksel parçalar:** başlangıçta API + alan modülleri, aynı kod tabanından ayrı süreç olarak entegrasyon/arka plan işçisi ve Python hesaplama işçisi. Mikroservis sayısı artırılmaz; ayrı servis yalnız güven sınırı, iş yükü veya bölge gerektirdiğinde çıkarılır.
- **Bölge farkında tenant modeli:** her işletmenin ev bölgesi ve tenant kimliği bütün kayıtlarda; ölçek yeni hücre (cell) ekleyerek büyür. Veri yerelleştirme kuralları (KVKK, GDPR vb.) birincil kaynak ve hukuki inceleme ile doğrulanır ([D-007](DECISION-REGISTER.md)).
- **Veri çekme hattı:** sağlayıcı başına bağlayıcı; (tenant, sağlayıcı) başına hız sınırı ve adil zamanlama; imza doğrulama → ham kaydı kalıcı yaz → kabul → asenkron işleme; karantina; idempotent tekilleştirme ([ikas §6](integrations/commerce-platforms/IKAS.md#6-senkronizasyon-ve-değişiklik-güvenliği)).
- **Ham ve normalize kayıt, iki zaman ekseni:** ham yanıt hash ve alınma zamanıyla saklanır; finansal kayıtlarda olay zamanı ile öğrenilme zamanı ayrıdır. Geç gelen düzeltme ve "o tarihte bilinen" görünüm ([OY-26](CAPABILITY-MAP.md#oy-26)) buna dayanır.
- **Para temsili:** tutarlar kayan noktalı sayı ile tutulmaz; veritabanında `NUMERIC`, uygulamada decimal tip veya en küçük para birimi cinsinden tam sayı; yuvarlama kuralı referans örneklerle sabitlenir.
- **Olay ve kuyruk sözleşmesi (outbox):** başlangıçta PostgreSQL tabanlı kuyruk; yük gerektirirse aynı sözleşmeyle NATS/Kafka benzeri bir sisteme geçilir.
- **Analitik ayrımı:** metrik sorguları semantik katman üzerinden; arkadaki motor PostgreSQL özetlerinden ClickHouse benzeri bir motora ölçümle geçebilir, API değişmez.
- **Hesaplama iş sözleşmesi:** simülasyon ve uzun işler kabul/durum/iptal/kota sözleşmesiyle; motor ve dil bu sözleşmenin arkasındadır.
- **API ve istemci:** REST + OpenAPI, uzun işlerde kabul + durum, ilerleme için SSE; mobil, tablet ve masaüstü [istemci profilleri](platform/PERFORMANCE_ENGINEERING_STANDARD.md#istemci-performans-profilleri) sayfalama ve sunucu tarafı toplama sözleşmesine girer.

<a id="sistem-bilesenleri"></a>
**Sistem bileşenleri ve karar zamanı (öneri)**

| Bileşen | Önerilen yön ve adaylar | Ne zaman kararlaşır | Bağlı karar |
|---|---|---|---|
| Backend dili | Go veya .NET, PoC ile | Faz 0 | D-008 |
| Oturumlu uygulama arayüzü | React + TypeScript; yoğun etkileşimli çalışma alanı için Vite tabanlı tek sayfa uygulama | Faz 0 | D-008 |
| İşlemsel veritabanı | PostgreSQL | Faz 0 | D-008 |
| İş kuyruğu | PostgreSQL tabanlı, değiştirilebilir sözleşme arkasında | Faz 0 | D-008 |
| Kimlik ve oturum | İki yol: uygulama içi kütüphane veya kimlik sağlayıcı (kendi barındırılan: Keycloak, Zitadel; yönetilen: Auth0, Clerk vb.). Ölçütler: MFA ve passkey, kurumsal SSO/SAML ve SCIM ([SRC-247](sources/12-enterprise-guvenlik-ve-davranis.md)), D-020 çok şirketli üyelik, veri yerleşimi, maliyet ve bağımlılık riski | Faz 0; pilotta iç giriş gerektiği için | D-022, D-006 |
| İşlem e-postası | Şifre sıfırlama, davet, e-posta doğrulama ve bildirimler için gönderim servisi; SPF/DKIM/DMARC | Yerel pilot onaylandıktan sonra, sunucuya geçişte (D-023) | D-022 |
| Sır ve anahtar yönetimi | Zarf şifreleme; yerelde yerel anahtar, sunucuda yönetilen anahtar servisi | Faz 0 (yerel); sunucuya geçişte (yönetilen, D-023) | D-007 |
| Barındırma ve bölge | Yönetilen konteyner + yönetilen PostgreSQL | Yerel pilot onaylandıktan sonra, sunucuya geçişte (D-023) | D-007 |
| Gözlem ve hata izleme | OpenTelemetry + hata izleme | Yerel pilot onaylandıktan sonra, sunucuya geçişte (D-023) | D-005 |
| Yedekleme ve geri yükleme | Yönetilen veritabanı yedeği ve düzenli geri yükleme testi | Gerçek veri sunucuya girmeden önce | D-005, D-007 |
| Tanıtım web sitesi | Uygulamadan ayrı; arama motoru için sunucu tarafında veya statik üretilen sayfalar (ör. Next.js, Astro) | Açılış hazırlığı | D-022 |
| Alan adı, DNS, CDN | Marka adı seçildikten sonra; pilot geçici teknik alan adıyla çalışabilir | Açılış hazırlığı | D-015, D-022 |
| Abonelik ve ödeme alma | Paket ve kota modeline göre | Açılış hazırlığı | D-011 |
| Yardım merkezi ve durum sayfası | Barındırılan veya statik | Açılış hazırlığı | D-022 |

<a id="alan-adi-ve-url"></a>
**Alan adı ve URL yapısı ilkeleri (öneri)**

- **Marka bağımsızlığı ([D-014](DECISION-REGISTER.md#onaylı-kararlar)):** Alan adı kodda sabit yazılmaz, yapılandırmadan gelir. Ad seçilene kadar pilot geçici bir teknik alan adıyla çalışır.
- **Yüzeylerin ayrılması** (`ornek.com` yer tutucudur): `www.` tanıtım sitesi; `app.` oturumlu uygulama; `help.` veya `docs.` yardım; `status.` durum sayfası; `api.` dışa açık API (ileride). Tanıtım sitesi ile uygulama ayrı yayınlanır; biri diğerinin yayınını beklemez.
- **Uygulama adresi için öneri: `app.ornek.com`.** Alternatif olarak ayrı bir alan adı (`ornek.app` gibi) değerlendirildi. `app.` alt alan adı tercih edilir: kullanıcı tek markayı ve tek alan adını görür (sahte giriş sayfalarına karşı daha anlaşılır), alınacak ve yenilenecek tek alan adı vardır, e-posta da aynı alan adından gider. Ayrı alan adının tek üstünlüğü tanıtım sitesiyle çerezlerin tamamen ayrılmasıdır; aynı ayrım oturum çerezini yalnız `app.` alanına bağlayarak sağlanır. Marka adı seçildiğinde `.app` ve benzeri uzantılar savunma amaçlı alınıp ana adrese yönlendirilebilir. Kesin karar [D-022](DECISION-REGISTER.md) ve D-015 ile verilir.
- **İşletme bağlamı yolda, alt alan adında değil:** `app.ornek.com/o/{isletme}/...`. Gerekçe: D-020 şirketler arası geçiş, tek oturum çerezi, sertifika ve DNS sadeliği. İşletmeye özel alan adı kurumsal talep doğarsa ayrıca değerlendirilir.
- **Hesap sayfaları:** `app.ornek.com/giris`, `/kayit`, `/sifremi-unuttum`, `/sifre-sifirla/{belirteç}`, `/davet/{belirteç}`, `/eposta-dogrula/{belirteç}`. Belirteçler tek kullanımlık ve sürelidir; URL'de e-posta veya kişisel veri bulunmaz. Şifre sıfırlama, hesabın var olup olmadığını açığa vurmaz ("Bu e-posta kayıtlıysa bağlantı gönderildi").
- **Demo:** Ayrı bir kod tabanı değil, uygulamanın içinde salt okunur bir sentetik işletmedir. Tanıtım sitesindeki "Demoyu incele" bu işletmeye geçici oturumla girer. Demo verisi sentetik sınıfta tutulur ve gerçek finansal sonuçlara hiçbir zaman karışmaz ([veri sınıfları](discovery/HOLISTIC-ECOSYSTEM-CAPABILITY-AUDIT.md)). Bu yüzden veri modeli sentetik işletme işaretini baştan taşır.
- **Dil:** Tanıtım sitesinde `/tr/`, `/en/` yolları; uygulamada dil kullanıcı tercihinden gelir, URL'de zorunlu değildir.
- **Çok bölge ([D-021](DECISION-REGISTER.md#onaylı-kararlar)):** Kullanıcı tek `app.` adresine girer; işletmenin ev bölgesine yönlendirme arka planda yapılır. Bölgesel alt alan adı yalnız ölçüm gerektirirse kullanılır.
- **Güvenlik:** Oturum çerezi yalnız `app.` alanında geçerlidir; tanıtım sitesi oturum çerezini görmez.

**Başlangıçta kurulmayacaklar (gerekçe ölçümle ortaya çıkınca):** Kubernetes, Kafka, ikinci işlemsel veritabanı, GraphQL, CRDT/ortak düzenleme altyapısı, LLM.

**Karar için PoC:** Go ve .NET (+ ortak TypeScript arayüz ve Python işçisi) [G3 ölçüm planındaki](platform/PERFORMANCE_ENGINEERING_STANDARD.md#teknoloji-poc-olcum-plani) senaryolarla ve hedef yük profiliyle karşılaştırılır. Önce finansal doğruluk ve tenant izolasyonu testlerinden geçen sonuçlar, sonra performans, kaynak kullanımı ve işletim maliyeti değerlendirilir. Sonuç D-008 onaylı kararı olarak gerekçe, alternatif, risk ve geri alınabilirlikle kaydedilir.

<a id="api-ve-hesaplama-sinirlari"></a>
## API ve hesaplama sınırları

| Alan | Başlangıç yaklaşımı |
|---|---|
| Ürün API'si | Web, mobil ve eklenti için sürümlü veri, hata, sayfalama ve iş durumu sözleşmeleri. Her istek ve sonuç erişiminde işletme, kanal ve işlem yetkisi sunucuda doğrulanır. OpenAPI, HTTP sözleşmesini tanımlamak için bir adaydır. |
| İçe aktarım ve finans | Sağlayıcıya özgü kimlik, izin, hız sınırı ve tekrar davranışı bağlayıcıda ele alınır. Kanonik sipariş, iade ve maliyet kayıtları finansal hesapların kaynağıdır. Para birimi, hassasiyet, yuvarlama ve eksik maliyet davranışı referans örneklerle doğrulanır. |
| Formül ve simülasyon | Kullanıcı formülleri izinli ve tür denetimli ifadelerle hesaplanır. Uzun iş için API kabul ve durum bilgisi döndürür. Çalışan, yetkili ve sürümü sabitlenmiş veri kesitini kaynak kotasıyla işler. Senaryo sonucu kendi kaydına yazılır ve işlem kayıtları üzerinde yazma yetkisi bulunmaz. |
| Rapor sorguları | Temsilî filtre, sıralama ve kayıt dağılımında sorgu planı ve yazma yükü ölçülür. İndeks, önceden hesaplanan özet ve analitik motor seçenekleri bu ölçümle değerlendirilir. |

Modül sahipliği ve veri sözleşmesi başlangıçta tanımlanır. API ile çalışanların fiziksel ayrımı eşzamanlı yük, gecikme, güven sınırı ve işletim maliyetiyle değerlendirilir. İş kabulü, ilerleme, tekrar ve iptal durumu istemciden bağımsız izlenebilir. [OpenAPI](https://spec.openapis.org/oas/latest.html) · [Asenkron istek ve yanıt](https://learn.microsoft.com/en-us/azure/architecture/patterns/asynchronous-request-reply) · [PostgreSQL sayısal türleri](https://www.postgresql.org/docs/current/datatype-numeric.html) · [PostgreSQL sorgu planı](https://www.postgresql.org/docs/current/sql-explain.html) · [Formül ve simülasyon sözleşmeleri](discovery/CUSTOM-ANALYTICS-AND-SIMULATION.md#4-semantik-ve-güvenli-hesaplama)

<a id="mobil-ve-chrome-hazirligi"></a>
## Mobil ve Chrome eklentisi hazırlığı

- Web ve ilerideki istemciler ortak ürün API'sini, kimlik ve erişim kurallarını kullanabilir. İstemciye gereken veri miktarı, sayfalama ve iş durumu olayları sözleşmede açık tutulur. Yoğun tablo ve senaryo düzenleme masaüstü için, özet, uyarı ve iş takibi mobil için örnek kapsamdır. Yerel mobil kapsamı ve çerçevesi kullanım kanıtıyla belirlenir. Yerel uygulamada OAuth seçilirse sistem tarayıcısı ve PKCE, giriş tasarımının referansıdır. [RFC 8252](https://www.rfc-editor.org/rfc/rfc8252.html)
- Chrome eklentisi seçilirse kullanıcı eylemine ve izin verilen sitelere göre dar yetki kapsamı tanımlanır. Sağlayıcı sırları sunucuda kalır. Sekme kapanması veya service worker'ın durması sonrasında iş durumu, yetki yeniden denetlenerek API'den okunabilir. Uygun siteler ve işlemler sağlayıcı izinlerine göre belirlenir. [Chrome izinleri](https://developer.chrome.com/docs/extensions/develop/concepts/declare-permissions) · [Chrome service worker yaşam döngüsü](https://developer.chrome.com/docs/extensions/develop/concepts/service-workers/lifecycle)
- Yerel mobil ve eklenti ayrı teslimat adaylarıdır. Mobil yüzey seçilirse yayın öncesi ilgili mağaza kuralları yeniden doğrulanır. [İstemci ölçüm profilleri](platform/PERFORMANCE_ENGINEERING_STANDARD.md#istemci-performans-profilleri) · [Apple App Review](https://developer.apple.com/app-store/review/guidelines/) · [Google Play politikaları](https://play.google/developer-content-policy/)

## Önemli sınırlar

- Çoklu matris = ortak boyut/metrikler + hesaplama sözleşmeleri; her matris ayrı tablo/servis değildir.
- Adapter, gerçek sağlayıcı sınırına konur; her kütüphane için gereksiz abstraction oluşturulmaz.
- Lisanslı ortak veri bir kez edinilebilir; özel tenant analizleri ve çıktılar paylaşılmaz.
- Kullanıcı rolü, abonelik yetkisi, veri ve bilimsel uygunluk ayrı kararlardır (SRC-161).
- Keşif belgelerindeki mimari öğeler adaydır ([belge durumu sözlüğü](INDEX.md#belge-durumu)); hiçbiri yeni fiziksel servis kararı değildir. Bir yetenek grubu ayrı servis gerektirmez; gruplama için [ortak yetenek haritası](CAPABILITY-MAP.md) kullanılır. Belgeye özgü ek sınırlar:

| Belge | Mimari aday | Ayrıca karar değildir |
|---|---|---|
| [Kurumsal ekosistem](discovery/ENTERPRISE-ECOSYSTEM-INTEGRATION.md) | Özel veri girişi/çıkışı, sektörel semantik uzantılar | Hazır sektör desteği |
| [Uyarlanabilir bilimsel ekosistem](discovery/ADAPTIVE-SCIENTIFIC-ECOSYSTEM-AND-INNOVATION.md) | Model bağlama, kontrollü dinamikler, Ar-Ge yaşam döngüsü | Doğrulanmış bilimsel model |
| [Erken öngörü ve aksiyon](discovery/ANTICIPATORY-INTELLIGENCE-AND-EARLY-ACTION.md) | Sinyal yaşam döngüsü, etki grafiği, uyarı sözleşmesi | Otonom işlem, ayrı uyarı servisi |
| [Bilimsel yetenek evrimi](discovery/SCIENTIFIC-CAPABILITY-EVOLUTION-AND-DECISION-INTELLIGENCE.md) | Model uygunluğu, karar bağımlılığı, yetenek bileşimi | 26 yeni servis, onaylı model |
| [Kültürel ve davranışsal yatkınlık](discovery/CULTURAL-AND-BEHAVIORAL-PROPENSITY-INTELLIGENCE.md) | Ortak bilimsel sözleşmelere bağlı bağlam, tercih ve müdahale modelleri | Ayrı servis, kişisel hassas profil |
| [Yaşayan bilimsel deneyim](discovery/LIVING-SCIENTIFIC-EXPERIENCE-ARCHITECTURE.md) | Nesne ve bağlam sürekliliği, bağlı görünümler (UX) | Frontend mimarisi, renderer seçimi |

## AI ve ajan sınırı (onaylı ürün kısıtı)

Çalışma zamanı AI/ajan yetenekleri arka plan görevleri ve yetkilendirilmiş yapılandırılmış sonuçlarla sınırlandırılır. Metrik ve bilimsel motorlar doğruluk kaynağıdır; LLM bunların yerine geçmez. Son kullanıcıya AI sohbet arayüzü sunulmaz. Ayrıntılar: [AI-AGENT-POLICY.md](AI-AGENT-POLICY.md).
