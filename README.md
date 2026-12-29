# QuickPG

PostgreSQL üçün yüngül və sürətli Windows proqramı.

## Quraşdırmaq

1. [QuickPG-Setup.exe](QuickPG-Setup.exe) faylını yükləyin ("Download raw file").
2. Faylı açın, setup-ın dilini seçin və "Quraşdır" basın. Administrator icazəsi lazım deyil.
3. Windows "Windows protected your PC" yazsa, "More info", sonra "Run anyway" basın. Bu yazı setup-ın rəqəmsal imzası olmadığı üçün çıxır.

Tələb: 64 bitlik Windows 10 və ya 11. Yeni versiyanı köhnənin üstünə qurmaq olar, bağlantılarınız və tarixçəniz qalır.

## Dili seçmək

Proqram ilk dəfə **ingilis dilində** açılır. Yuxarıda sağda **Language** düyməsini basıb dili seçin, sonra proqramı bağlayıb yenidən açın.

![Dil menyusu](screenshots/12-dil-menyusu.png)

| English | Русский |
|---|---|
| ![English](screenshots/01-esas-pencere-en.png) | ![Русский](screenshots/01-esas-pencere-ru.png) |

Aşağıdakı şəkillər Azərbaycan dilindədir.

## Əsas pəncərə

![Əsas pəncərə](screenshots/01-esas-pencere.png)

- **Solda** serverlər, bazalar, cədvəllər, view-lar və funksiyalar. Cədvələ iki klik onun məlumatını açır, sağ klik başqa əmrləri göstərir.
- **Yuxarıda sağda** SQL yazdığınız redaktor. Hər sorğu ayrıca tabdadır, tabı × ilə bağlayırsınız.
- **Aşağıda** nəticə. Sütun başlığına klik sıralayır, "Filtr" sahəsi sətirləri süzür.
- **Ən altda sağda** proqramın sahibi: Maharram Mammadov. Kliklədikdə [LinkedIn səhifəsi](https://www.linkedin.com/in/maharram-mammadov-0ab69363/) açılır.

| Düymə | Nə edir |
|---|---|
| **Yeni bağlantı** | Yeni server əlavə edir |
| **Yeni sorğu** (Ctrl+T) | Boş SQL tabı açır |
| **Aç / Yadda saxla** (Ctrl+O / Ctrl+S) | SQL faylını açır, saxlayır |
| **Tarixçə** (Ctrl+H) | Əvvəl işlətdiyiniz sorğular |
| **Aktivlik** | Serverdə indi işləyən sorğular, kimin kimi gözlədiyi |
| **Axtar** (Ctrl+Shift+F) | Cədvəl, sütun, funksiya və s. axtarır |
| **AI** (Ctrl+I) | AI köməkçi |
| **İcra et** (F5) | Sorğunu işə salır |
| **Plan** (F7) | Sorğunun hansı addımda vaxt itirdiyini göstərir |
| **Dayandır** (Shift+F5) | İşləyən sorğunu dayandırır |
| **Hamısını yüklə** | Böyük nəticənin qalan sətirlərini də gətirir |
| **Tema** | Rənglər və redaktorun şrifti |
| **Dil** | İngilis, Azərbaycan və ya rus dili |

## Serverə qoşulmaq

![Yeni bağlantı](screenshots/03-yeni-baglanti.png)

Serverin ünvanını, bazanı, istifadəçini və parolu yazın. Parol yalnız bu kompüterdə, şifrələnmiş saxlanır. Real iş serveri üçün "Real (production) server" qutusunu işarələyin.

## Məlumatı dəyişmək

![Redaktə](screenshots/04-redakte.png)

Dəyişmək üçün xanaya iki klik edin. **Sətir** yeni sətir əlavə edir, **Sil** seçilmişləri silir. Dəyişikliklər "Bazaya yaz…" basana qədər bazaya düşmür, yazmazdan əvvəl isə proqram gedəcək SQL-i göstərir. **Export** nəticəni CSV və ya Excel faylına yazır.

## Sorğu niyə yavaşdır?

![Plan](screenshots/05-plan.png)

"Plan" sorğunu addımlara bölür. Vaxtın çox getdiyi addımlar rənglə seçilir: sarı, narıncı, qırmızı. Diqqət: plan üçün sorğu həqiqətən icra olunur.

## Xəta olanda

![Xəta](screenshots/06-xeta.png)

Xəta "Mesajlar" tabında görünür. "AI-dən soruş…" sorğunu və xətanı AI köməkçi üçün hazırlayır.

## AI köməkçi

![AI köməkçi](screenshots/07-ai-komekci.png)

Sualınızı adi sözlərlə yazın, proqram cədvəl və sütun adlarını özü əlavə edir.

- **Browser ilə:** "Kopyala və browserdə aç" basın, saytda Ctrl+V edin, cavabı kopyalayıb "Buferdən SQL götür" basın.
- **Claude API ilə:** öz açarınızla birbaşa göndərin (istifadəsi ödənişlidir).

Yalnız pəncərədə gördüyünüz mətn göndərilir. AI-nin yazdığı SQL özü işə düşmür, onu əvvəlcə siz oxuyursunuz.

## Obyekt axtarışı və tarixçə

![Obyekt axtarışı](screenshots/08-obyekt-axtarisi.png)

Adın bir hissəsini yazmaq kifayətdir. "SQL kodu" seçilənin kodunu, "Məlumata bax" cədvəlin sətirlərini açır.

![Tarixçə](screenshots/09-tarixce.png)

İşlətdiyiniz sorğular burada qalır, "Yeni tabda aç" onu geri qaytarır.

## Real serverdə qoruma

![Real server](screenshots/10-real-server.png)

Real server kimi işarələnmiş bağlantı qırmızı görünür. Bazanı dəyişən hər əmrdən əvvəl proqram soruşur, `WHERE` yazılmamış `UPDATE` və `DELETE` haqqında isə hər serverdə xəbərdarlıq edir:

![Təhlükəsizlik sualı](screenshots/11-tehlukesizlik-suali.png)

## Temalar

![Tema menyusu](screenshots/02-tema-menyusu.png)

"Avtomatik" Windows-un açıq və ya tünd rejiminə uyğunlaşır.

| | |
|---|---|
| **İşıqlı** ![İşıqlı](screenshots/tema-1-aciq.png) | **Kağız** ![Kağız](screenshots/tema-2-kagiz.png) |
| **Nanə** ![Nanə](screenshots/tema-3-nane.png) | **Gecə** ![Gecə](screenshots/tema-4-gece.png) |
| **Okean** ![Okean](screenshots/tema-5-okean.png) | **Meşə** ![Meşə](screenshots/tema-6-mese.png) |

## CSV import, backup və bərpa

Cədvələ sağ klik edib CSV faylından import, bazaya sağ klik edib backup və ya bərpa seçin.

---

Şəkillərdəki bütün məlumat uydurmadır. Proqram PostgreSQL-in öz kitabxanalarını (libpq, pg_dump, pg_restore, psql) işlədir, lisenziyaları quraşdırılan qovluğun `licenses` alt qovluğundadır. QuickPG pgAdmin layihəsinin məhsulu deyil.
