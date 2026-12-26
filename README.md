# Buyurtmalar-sxemasi-uchun-kalitlar-va-ON-DELETE-amallarini-tanlash
Quyida **PostgreSQL** standartiga mos keluvchi (`GENERATED ALWAYS AS IDENTITY`), surrogate va natural kalitlar strategiyasi hamda `CASCADE`, `RESTRICT` va `SET NULL` referensial yaxlitlik qoidalarini namoyish etuvchi to'liq SQL sxema va amaliy `DELETE` misollari keltirilgan.

---

### 1. Sxema: Kalitlar strategiyasi va `ON DELETE` qarorlari

```sql
-- ============================================================================
-- SURROGATE BIRLAMCHI KALITLAR STRATEGIYASI: IDENTITY vs SERIAL vs UUID
-- ============================================================================
-- 1. GENERATED ALWAYS AS IDENTITY (Tavsiya etiladi):
--    - ANSI SQL standartiga to'liq mos keladi.
--    - Sequence jadvalga qat'iy bog'lanadi va tasodifan qo'lda ID kiritib
--      sequence sinxronizatsiyasini buzishni oldini oladi (OVERRIDING SYSTEM
--      VALUE ishlatilmasa).
-- 2. SERIAL:
--    - PostgreSQL ning eski qisqartmasi; orqa fonda sequence yaratadi, lekin
--      standart SQL emas, ruxsatlar (GRANT) va nusxalashda noqulayliklar tug'diradi.
-- 3. UUID (masalan, UUIDv4 / UUIDv7):
--    - Taqsimlangan (distributed) tizimlarda bazaga ulanmasdan ID yaratish va
--      API da ketma-ket ID larni yashirish uchun qulay, ammo hajmi katta (16 bayt vs
--      4/8 bayt) va indekslarda fragmentatsiya (ayniqsa UUIDv4) keltirib chiqaradi.
-- ============================================================================

-- 1) MIJOZLAR JADVALI
-- NEGA email NI PRIMARY KEY QILISH YOMON FIKR?
--   1. O'zgaruvchanlik: Foydalanuvchi elektron pochtasini o'zgartirishi mumkin;
--      PK o'zgarsa, unga bog'langan barcha jadvallardagi FK larni yangilashga
--      to'g'ri keladi (qimmat va xavfli operatsiya).
--   2. Hajm va tezlik: VARCHAR(255) indeksda BIGINT (8 bayt) ga nisbatan ancha
--      ko'p joy egallaydi va JOIN operatsiyalarini sekinlashtiradi.
--   3. Maxfiylik: Email shaxsiy ma'lumot (PII) bo'lib, URL yoki loglarda PK
--      sifatida ochiq ko'rinib qolishi xavfsizlikka zid.
--   Shu sababli surrogate `id` PK qilinadi, `email` esa UNIQUE cheklovida saqlanadi.
CREATE TABLE mijozlar (
    id          BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    ism         VARCHAR(120) NOT NULL,
    email       VARCHAR(150) NOT NULL UNIQUE
);

-- 2) XODIMLAR (MENEJERLAR) JADVALI (ON DELETE SET NULL namoyishi uchun)
CREATE TABLE xodimlar (
    id          BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    ism         VARCHAR(120) NOT NULL,
    lavozim     VARCHAR(80) NOT NULL
);

-- 3) MAHSULOTLAR JADVALI
-- Natural kalit `sku` biznes mantiqda mahsulotni aniqlaydi, lekin kompaniya
-- kodlash tizimi o'zgarishi mumkinligi sababli `id` surrogate PK, `sku` esa UNIQUE.
CREATE TABLE mahsulotlar (
    id          BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    sku         VARCHAR(40) NOT NULL UNIQUE,
    nomi        VARCHAR(150) NOT NULL,
    narx        NUMERIC(12, 2) NOT NULL CHECK (narx >= 0)
);

-- 4) BUYURTMALAR JADVALI
CREATE TABLE buyurtmalar (
    id              BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    mijoz_id        BIGINT NOT NULL,
    masul_xodim_id  BIGINT NULL,
    sana            DATE NOT NULL DEFAULT CURRENT_DATE,
    holat           VARCHAR(30) NOT NULL DEFAULT 'yangi',

    -- ON DELETE RESTRICT: Mijozning buyurtma tarixi mavjud bo'lsa, mijozni
    -- bazadan o'chirishni taqiqlaydi (moliyaviy va savdo hisobotlari himoyalanadi).
    FOREIGN KEY (mijoz_id) REFERENCES mijozlar(id) ON DELETE RESTRICT,

    -- ON DELETE SET NULL: Qachon to'g'ri tanlov?
    --   Buyurtmaga biriktirilgan mas'ul xodim ishdan bo'shab, bazadan o'chirilsa,
    --   buyurtmaning o'zini o'chirib yuborish (CASCADE) mantiqsiz, xodimni o'chirishni
    --   butunlay bloklash (RESTRICT) esa ortiqcha cheklov bo'ladi. Ustun ixtiyoriy
    --   (NULL bo'lishi mumkin) bo'lganda va ota yozuv o'chirilganda bola yozuv
    --   mustaqil yashashda davom etishi kerak bo'lganda SET NULL eng to'g'ri tanlovdir.
    FOREIGN KEY (masul_xodim_id) REFERENCES xodimlar(id) ON DELETE SET NULL
);

-- 5) BUYURTMA_ELEMENTLARI JADVALI
CREATE TABLE buyurtma_elementlari (
    id              BIGINT GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
    buyurtma_id     BIGINT NOT NULL,
    mahsulot_id     BIGINT NOT NULL,
    miqdor          INT NOT NULL CHECK (miqdor > 0),
    birlik_narx     NUMERIC(12, 2) NOT NULL CHECK (birlik_narx >= 0),

    UNIQUE (buyurtma_id, mahsulot_id),

    -- ON DELETE CASCADE: Buyurtma elementi (qatori) o'zining ota buyurtmasisiz
    -- hech qanday ma'noga ega emas. Buyurtma o'chirilganda uning ichidagi barcha
    -- elementlar ham avtomatik o'chirilishi shart.
    FOREIGN KEY (buyurtma_id) REFERENCES buyurtmalar(id) ON DELETE CASCADE,

    -- ON DELETE RESTRICT: Savdo tarixida qatnashgan mahsulotni o'chirib
    -- yuborishni taqiqlaydi — aks holda eski buyurtmalarda qaysi mahsulot
    -- sotilgani haqidagi ma'lumot uzilib qoladi.
    FOREIGN KEY (mahsulot_id) REFERENCES mahsulotlar(id) ON DELETE RESTRICT
);

```

---

### 2. Namunaviy ma'lumotlar va `DELETE` xatti-harakatlarini tekshirish

```sql
-- Namuna ma'lumotlarni kiritish
INSERT INTO mijozlar (ism, email) VALUES
('Aziza Karimova', 'aziza@example.com'),
('Bekzod Rustamov', 'bekzod@example.com');

INSERT INTO xodimlar (ism, lavozim) VALUES
('Sardor Aliyev', 'Sotuv menejeri');

INSERT INTO mahsulotlar (sku, nomi, narx) VALUES
('NB-PRO-15', 'Noutbuk Pro 15', 9500000.00),
('MS-WLS-01', 'Simsiz sichqoncha', 180000.00),
('KB-MCH-02', 'Mexanik klaviatura', 550000.00); -- Hali hech bir buyurtmada yo'q

-- 1-buyurtma (mijoz_id=1, masul_xodim_id=1) va 2-buyurtma (mijoz_id=2, masul_xodim_id=1)
INSERT INTO buyurtmalar (mijoz_id, masul_xodim_id, holat) VALUES
(1, 1, 'yakunlangan'),
(2, 1, 'yangi');

INSERT INTO buyurtma_elementlari (buyurtma_id, mahsulot_id, miqdor, birlik_narx) VALUES
(1, 1, 1, 9500000.00),
(1, 2, 2, 180000.00),
(2, 2, 1, 180000.00);


-- ============================================================================
-- HAR BIR ON DELETE STRATEGIYASINI AMALDA SINASH
-- ============================================================================

-- 1) ON DELETE RESTRICT (XATO QAYTARADI — kutilgan xatti-harakat):
-- 'NB-PRO-15' (id=1) mahsuloti 1-buyurtmada sotilgani uchun o'chirish rad etiladi:
-- ERROR: update or delete on table "mahsulotlar" violates foreign key constraint ...
DELETE FROM mahsulotlar WHERE id = 1;

-- Xuddi shunday, buyurtmasi bor mijozni (id=1) ham o'chirib bo'lmaydi (RESTRICT):
DELETE FROM mijozlar WHERE id = 1;

-- Lekin hech qachon buyurtmada qatnashmagan mahsulotni (id=3) bemalol o'chirish mumkin:
DELETE FROM mahsulotlar WHERE id = 3;


-- 2) ON DELETE SET NULL (MUVAFFAQIYATLI ISHLAYDI):
-- Mas'ul xodim (id=1) o'chirilganda, 1- va 2-buyurtmalar saqlanib qoladi,
-- faqat ularning `masul_xodim_id` ustuni avtomatik NULL ga aylanadi.
DELETE FROM xodimlar WHERE id = 1;
-- Tekshirish: SELECT id, mijoz_id, masul_xodim_id FROM buyurtmalar; -> masul_xodim_id = NULL


-- 3) ON DELETE CASCADE (MUVAFFAQIYATLI ISHLAYDI):
-- 2-buyurtma o'chirilganda, unga tegishli `buyurtma_elementlari` qatori
-- (buyurtma_id = 2) ham avtomatik ravishda o'chib ketadi.
DELETE FROM buyurtmalar WHERE id = 2;
-- Tekshirish: SELECT * FROM buyurtma_elementlari WHERE buyurtma_id = 2; -> 0 ta qator

```
Surrogate kalitlar va ON DELETE (CASCADE**Surrogate kalitlar va ON DELETE (CASCADE, RESTRICT, SET NULL) amallari bo'yicha 4 savollik test tayyorlandi. Unda tabiiy kalitlar o'rniga surrogate kalit tanlash sabablari va tashqi kalit o'chirish qoidalari tekshiriladi. Qiyinlik darajasi yoki mavzu yo'nalishini istalgan vaqt o'zgartirishingiz mumkin.Surrogate kalitlar va ON DELETE (CASCADE, RESTRICT, SET NULL) amallari bo'yicha 4 savollik test tayyorlandi. Unda tabiiy kalitlar o'rniga surrogate kalit tanlash sabablari va tashqi kalit o'chirish qoidalari tekshiriladi. Qiyinlik darajasi yoki mavzu yo'nalishini istalgan vaqt o'zgartirishingiz mumkin.
https://share.gemini.google/lE1XPUuysluN**
