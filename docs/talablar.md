
# FOOD — Restoran boshqaruvi va onlayn buyurtma platformasi

## 1. Loyihaning asosiy maqsadi

FOOD — restoran, fast-food, kafe va ovqatlanish shoxobchalarining kundalik ishlarini bitta platformada boshqarish uchun yaratilayotgan tizim.

Loyiha quyidagi jarayonlarni bir-biriga bog‘laydi:

- restoran va uning filiallarini boshqarish;
- restoran menyusi va mahsulotlarini yuritish;
- mahsulotlar qaysi ish joyida tayyorlanishini belgilash;
- xodimlar va ularning ish joylarini boshqarish;
- buyurtmalarni qabul qilish;
- buyurtmani kerakli ish joylariga yuborish;
- tayyorlanish jarayonini kuzatish;
- tayyor buyurtmani mijozga chiqarish;
- stollar va ular uchun QR-kodlar yaratish;
- mijozning telefon orqali menyuni ko‘rib, buyurtma berishi;
- buyurtma va ish jarayonlarini boshqaruvchilar uchun ko‘rsatish.

**Asosiy g‘oya:** buyurtma qabul qilinganidan boshlab, uning barcha mahsulotlari tayyorlanib, mijozga topshirilguniga qadar jarayon tartibli va boshqariladigan bo‘lishi kerak.

---

## 2. Foydalanuvchi turlari va vakolatlari

### 2.1. Super Admin

Super Admin — butun FOOD platformasini boshqaruvchi eng yuqori darajadagi foydalanuvchi.

Super Admin quyidagilarni bajaradi:

- yangi admin yaratadi;
- mavjud adminlarni ko‘radi va boshqaradi;
- admin uchun restoran yaratish limitini belgilaydi;
- har bir restorandagi ish turkumlari limitini belgilaydi;
- har bir restorandagi xodimlar limitini belgilaydi;
- adminning login va parolini belgilaydi;
- admin hisobini o‘zgartirish yoki boshqarish imkoniyatiga ega bo‘ladi.

#### Admin yaratish formasidagi maydonlar

1. **Ism / nom** — adminni tanib olish uchun.
2. **Login** — tizimga kirish uchun ishlatiladi.
3. **Parol** — adminning tizimga kirish paroli.
4. **Restoran yaratish limiti** — admin nechta restoran yaratishi mumkinligini belgilaydi.
5. **Ish turkumlari limiti** — admin boshqaradigan har bir restoranda nechta ish turkumi bo‘lishi mumkinligini belgilaydi.
6. **Xodimlar limiti** — admin boshqaradigan har bir restoranda nechta xodim bo‘lishi mumkinligini belgilaydi.
7. **Saqlash** — admin va uning limitlarini saqlaydi.

Bu qiymatlar admin yaratilayotgan paytda birgalikda belgilanishi kerak. Keyinchalik Super Admin admin ma’lumotlarini tahrirlash orqali limitlarni ham o‘zgartira olishi kerak.

**Muhim talab:** limitlar faqat formada ko‘rsatilishi yetarli emas. Tizim tegishli amal bajarilayotgan vaqtda limitni tekshirishi shart.

Masalan:
- restoran yaratishda restoran limiti tekshiriladi;
- ish turkumi qo‘shishda ish turkumlari limiti tekshiriladi;
- xodim qo‘shishda xodimlar limiti tekshiriladi.

Limit tugagan bo‘lsa, tizim yangi yozuv yaratishga ruxsat bermaydi va foydalanuvchiga tushunarli xabar ko‘rsatadi.

### 2.2. Admin

Admin — Super Admin tomonidan yaratilgan va unga belgilangan limitlar doirasida restoranlarni boshqaradigan foydalanuvchi.

Admin quyidagilarni bajaradi:

- o‘ziga ruxsat etilgan miqdorda restoran yaratadi;
- o‘z restoranlarini ko‘radi va tanlaydi;
- restoran ma’lumotlarini boshqaradi;
- menyu turkumlari va mahsulotlarini boshqaradi;
- ish turkumlarini yaratadi;
- xodimlar qo‘shadi;
- ish turkumlari, mahsulotlar va xodimlar o‘rtasidagi bog‘lanishlarni sozlaydi;
- buyurtmalar va ish jarayonlarini boshqaradi;
- stollar va QR-kodlarni boshqaradi.

Admin faqat o‘ziga tegishli yoki unga biriktirilgan restoranlar bilan ishlashi kerak. Boshqa adminning restoranlariga ruxsatsiz kira olmasligi kerak.

### 2.3. Restoran egasi / Owner

Owner — o‘ziga biriktirilgan restoran yoki restoranlarni boshqaradigan foydalanuvchi.

Ownerning imkoniyatlari tizimda unga berilgan vakolatga bog‘liq bo‘ladi.

Owner quyidagilarni bajarishi mumkin:

- restoran ma’lumotlarini ko‘rish va boshqarish;
- ish turkumlarini yaratish va sozlash;
- menyu turkumlari va mahsulotlarini boshqarish;
- mahsulotlarni kerakli ish turkumlariga biriktirish;
- ish turkumlari orasidagi buyurtma yo‘nalishini belgilash;
- xodimlarni yaratish va ularni ish turkumlariga biriktirish;
- stollar yaratish va ular uchun QR-kod olish;
- restoran buyurtmalarini va ish jarayonlarini kuzatish.

Agar Owner bir nechta restoranga ega bo‘lsa, har bir restoran alohida boshqarilishi kerak. Bir restorandagi sozlamalar boshqasiga o‘z-o‘zidan ta’sir qilmasligi kerak.

### 2.4. Xodim

Xodim — restoranda muayyan ish turkumiga biriktirilgan foydalanuvchi.

Xodim:

- o‘z login yoki maxsus kirish kodi orqali tizimga kiradi;
- o‘ziga biriktirilgan ish turkumidagi vazifalarni ko‘radi;
- o‘ziga yuborilgan buyurtma mahsulotlarini ko‘radi;
- mahsulot tayyorlashni boshlaydi;
- tayyor bo‘lgan mahsulot yoki vazifani bajarilgan deb belgilaydi;
- o‘z vakolatidan tashqaridagi restoran yoki ish turkumlarini boshqarmaydi.

Xodim boshqa ish turkumiga biriktirilmagan bo‘lsa, u turkumning vazifalarini boshqara olmasligi kerak.

### 2.5. Mijoz

Mijoz FOOD tizimiga xodim sifatida kirmaydi.

Mijoz quyidagilarni bajaradi:

- restoran menyusini ochadi;
- mahsulotlarni ko‘radi;
- buyurtmaga mahsulot qo‘shadi;
- miqdorlarni o‘zgartiradi;
- buyurtmani yuboradi;
- stol QR-kodi orqali kirgan bo‘lsa, buyurtmasi shu stolga bog‘lanadi.

Mijoz uchun alohida ro‘yxatdan o‘tish talab qilinishi yoki qilinmasligi hozircha yakuniy tasdiqlanmagan.

---

## 3. Restoran tuzilmasi

Har bir restoran mustaqil boshqariladigan obyekt bo‘lishi kerak.

Restoran tarkibida quyidagi ma’lumotlar bo‘ladi:

- restoran nomi va asosiy ma’lumotlari;
- menyu turkumlari;
- menyu mahsulotlari;
- ish turkumlari;
- xodimlar;
- mahsulot va ish turkumlari o‘rtasidagi bog‘lanishlar;
- ish turkumlari orasidagi buyurtma yo‘nalishlari;
- stollar;
- stol QR-kodlari;
- mijozlar buyurtmalari;
- buyurtmalarni tayyorlash holatlari.

Bir restoran ichidagi ma’lumotlar boshqa restoranning ma’lumotlaridan ajratilgan bo‘lishi kerak.

---

## 4. Menyu turkumlari va mahsulotlar

### 4.1. Menyu turkumi

Menyu turkumi — mijoz menyuda ko‘radigan mahsulotlar guruhi.

Misollar:

- Burgerlar;
- Lavashlar;
- Hot-doglar;
- Ichimliklar;
- Pitsalar;
- Shirinliklar.

Menyu turkumlari mijozga mahsulotlarni qulay topish uchun kerak.

### 4.2. Mahsulot

Har bir mahsulotda kamida quyidagi ma’lumotlar bo‘lishi kerak:

- mahsulot nomi;
- narxi;
- tegishli menyu turkumi;
- mahsulot haqida qisqacha ma’lumot;
- mavjud yoki mavjud emasligi;
- mahsulot rasmi bo‘lishi mumkin.

Mahsulotlar menyuda ko‘rsatilishi bilan birga, buyurtma tayyorlash jarayoniga ham bog‘lanadi.

### 4.3. Menyu turkumi va ish turkumi — ikki xil tushuncha

Bu ikkisini aralashtirmaslik kerak.

**Menyu turkumi** — mijoz mahsulotni qaysi bo‘limdan topadi.

**Ish turkumi** — restoran xodimlari buyurtmaning qaysi qismini qayerda bajaradi.

Masalan, “Ichimliklar” menyu turkumi mijozga ko‘rinadi. Lekin ichimliklarni tayyorlash yoki berish “Bar” ish turkumiga biriktirilishi mumkin.

---

## 5. Ish turkumlari

Ish turkumi — restorandagi alohida ish joyi yoki buyurtma bajariladigan bosqich.

Misollar:

- Kassa;
- Razdasha;
- Bar;
- Fri meyker;
- Burger tayyorlash;
- Lavash tayyorlash;
- Oshxona.

Ish turkumlari har bir restoranning ish tartibiga qarab yaratiladi. Barcha restoranlarda bir xil ish turkumlari bo‘lishi shart emas.

### 5.1. Ish turkumini yaratish

Admin yoki Owner:

1. yangi ish turkumini yaratadi;
2. unga nom beradi;
3. kerak bo‘lsa, izoh yoki boshqa ma’lumotlarini kiritadi;
4. saqlaydi;
5. keyin uni mahsulotlar, xodimlar va ish yo‘nalishlari bilan bog‘laydi.

Ish turkumini shunchaki yaratishning o‘zi yetarli emas. U buyurtma jarayonida qanday vazifa bajarishini ham sozlash kerak.

### 5.2. Asosiy ish turkumlari

Kassa va Razdasha ayrim mavjud sozlamalarda asosiy ish turkumlari sifatida ishlatiladi.

- **Kassa** — buyurtma qabul qilish jarayoni bilan bog‘liq.
- **Razdasha** — tayyor mahsulotlarni yig‘ish, ushlab turish yoki mijozga chiqarish jarayonida qatnashishi mumkin.

Biroq har bir restoranning amaldagi ish tartibi alohida sozlanishi kerak. Eski ish turkumlari avtomatik o‘chirib yuborilmasligi kerak, chunki ularga xodimlar yoki buyurtmalar bog‘langan bo‘lishi mumkin.

---

## 6. Mahsulotlarni ish turkumlariga bog‘lash

Admin yoki Owner har bir mahsulot qaysi ish turkumida tayyorlanishini belgilaydi.

Misol:

| Mahsulot | Ish turkumi |
|---|---|
| Cola | Bar |
| Fri | Fri meyker |
| Burger | Burger tayyorlash |
| Lavash | Lavash tayyorlash |

Bu bog‘lanish buyurtma kelganda tizimga mahsulotni kerakli ish joyiga yuborishni bildiradi.

Agar mahsulot uchun ish turkumi belgilanmagan bo‘lsa, tizim buyurtmani noto‘g‘ri joyga yubormasligi kerak. Bunday holatni foydalanuvchiga aniq ko‘rsatishi kerak.

---

## 7. Ish turkumlari orasidagi yo‘nalishlar

Ish yo‘nalishi — buyurtma yoki uning mahsuloti bir ish turkumidan keyingisiga qanday o‘tishini belgilaydigan sozlama.

Admin yoki Owner yo‘nalishni qo‘lda sozlay olishi kerak.

### 7.1. Yo‘nalish misoli

Kassa → Razdasha → Fri meyker → Razdasha → Mijoz ekrani

Bu misolda:

1. Kassa buyurtmani qabul qiladi.
2. Buyurtma Razdashaga keladi.
3. Fri tayyorlanishi uchun Fri meykerga yuboriladi.
4. Fri meyker tayyor bo‘lgan mahsulotni bajarilgan deb belgilaydi.
5. Mahsulot Razdashaga qaytadi.
6. Razdasha buyurtmaning boshqa mahsulotlari tayyor bo‘lganini tekshiradi.
7. Buyurtma to‘liq tayyor bo‘lsa, Mijoz ekraniga chiqariladi.

Bu faqat misol. Har bir restoran o‘zining haqiqiy ish tartibiga mos yo‘nalish yaratishi kerak.

### 7.2. Muhim talablar

- Yo‘nalishlar oldindan bitta qat’iy tartib bilan cheklanmasligi kerak.
- Admin yoki Owner ularni qo‘lda sozlay olishi kerak.
- Mahsulotlar turli ish turkumlaridan o‘tishi mumkin.
- Bir buyurtmada bir nechta mahsulot bo‘lsa, har bir mahsulot o‘ziga tegishli yo‘nalishda ishlanishi kerak.
- Oraliq ish tugamasdan mahsulot keyingi bosqichga o‘tmasligi kerak.
- Tizim buyurtma qaysi bosqichda ekanini saqlashi va ko‘rsatishi kerak.
- Ish turkumlari yo‘nalishini o‘zgartirish mavjud buyurtmalarni buzib yubormasligi kerak.

---

## 8. Buyurtmani qabul qilish va tayyorlash

### 8.1. Buyurtma kelishi

Buyurtma quyidagi manbalardan kelishi mumkin:

- kassa orqali;
- restoran onlayn menyusi orqali;
- stol QR-kodi orqali.

Buyurtma qabul qilinganda tizim buyurtma ma’lumotlarini saqlashi kerak.

### 8.2. Buyurtma tarkibi

Buyurtmada quyidagilar bo‘lishi mumkin:

- buyurtma raqami;
- restoran;
- mahsulotlar;
- har bir mahsulot miqdori;
- narxlar va umumiy summa;
- buyurtma manbasi;
- stol raqami, agar stol orqali berilgan bo‘lsa;
- buyurtmaning joriy holati;
- mahsulotlarning ish jarayonidagi holati.

### 8.3. Aralash buyurtma

Bitta buyurtmada turli ish turkumlarida tayyorlanadigan mahsulotlar bo‘lishi mumkin.

Misol:

- Burger — Burger tayyorlash bo‘limida;
- Fri — Fri meykerda;
- Cola — Barda.

Har bir mahsulot alohida tayyorlanadi. Lekin mijozga butun buyurtma tayyor deb ko‘rsatilishi uchun barcha kerakli mahsulotlar tayyor bo‘lishi kerak.

**Muhim qoida:** faqat bitta mahsulot tayyor bo‘lgani uchun butun buyurtma tayyor deb belgilanmasligi kerak.

---

## 9. Xodimlar va ularning ish joylari

Admin yoki Owner xodim yaratadi va uni tegishli ish turkumiga biriktiradi.

Xodim ma’lumotlari quyidagilarni o‘z ichiga olishi mumkin:

- ism yoki nom;
- login yoki kirish kodi;
- parol, agar tizimda parol ishlatilsa;
- biriktirilgan restoran;
- biriktirilgan ish turkumi;
- faol yoki faol emasligi.

Xodimning ish turkumi uning tizimga kirganda ko‘radigan vazifalarini belgilaydi.

Misol:

- Bar xodimi — Bar vazifalarini ko‘radi.
- Fri meyker — Fri meykerga yuborilgan vazifalarni ko‘radi.
- Razdasha xodimi — Razdashadagi buyurtmalarni yig‘adi va chiqaradi.

Xodimlar soni Super Admin belgilagan limitdan oshmasligi kerak.

---

## 10. Buyurtma ekranlari va mijozga chiqarish

### 10.1. Xodim ekrani

Xodim o‘z ish turkumiga tegishli vazifalarni ko‘rishi kerak.

Ekranda kamida quyidagilar ko‘rsatilishi maqsadga muvofiq:

- buyurtma raqami;
- mahsulot nomi;
- miqdori;
- buyurtma vaqti;
- kerakli izohlar;
- joriy holat;
- bajarish yoki tayyor deb belgilash amali.

### 10.2. Mijoz ekrani

Mijoz ekrani tayyor bo‘lgan buyurtmalarni ko‘rsatish uchun mo‘ljallangan.

Buyurtma faqat barcha kerakli mahsulotlari tayyor bo‘lgandan keyin mijoz ekraniga chiqarilishi kerak.

Mijoz ekranida buyurtma raqami va mijozga kerakli holat ko‘rsatilishi mumkin.

### 10.3. Real vaqt rejimi

Xodimlar, Razdasha va mijoz ekrani o‘rtasidagi yangilanishlar real vaqt rejimida ishlashi kerak.

Biroq real vaqt sinxronlashining to‘liq ishlashi amalda tekshirilmaguncha, uni tasdiqlangan funksiya deb hisoblamaslik kerak.

---

## 11. Stollar va QR-kodlar

Restoran ichidagi har bir stol alohida yozuv sifatida boshqariladi.

Admin yoki Owner quyidagilarni bajarishi kerak:

- stol yaratish;
- stol raqamini belgilash;
- stol ma’lumotlarini tahrirlash;
- stolni vaqtincha faol bo‘lmagan holatga o‘tkazish;
- stolni qayta faollashtirish;
- kerak bo‘lsa, stolni o‘chirish;
- stol uchun QR-kod olish.

### 11.1. QR-kod orqali buyurtma

Mijoz stol ustidagi QR-kodni telefonida skaner qiladi.

QR-kod mijozni shu stolga bog‘langan menyuga olib boradi.

Mijoz:

1. menyuni ochadi;
2. mahsulotlarni tanlaydi;
3. miqdorlarni belgilaydi;
4. buyurtmani yuboradi.

QR-kod orqali kirilganda stol raqami avtomatik aniqlanishi va mijoz uni boshqa stolga almashtira olmasligi kerak.

### 11.2. QR-kod holatlari

- Faol stol QR-kodi buyurtma berishga olib boradi.
- Faol bo‘lmagan yoki topilmagan stol uchun tushunarli xabar ko‘rsatiladi.
- QR-kod boshqa restoran yoki boshqa stolga noto‘g‘ri bog‘lanmasligi kerak.
- Stol raqami kassa yoki buyurtma boshqaruv ekranida ham ko‘rinishi kerak.

QR-kodning manzili va stol ma’lumotlari backenddagi haqiqiy stol yozuviga mos kelishi kerak. Faqat QR-rasm yaratishning o‘zi yetarli emas.

---

## 12. Onlayn menyu va buyurtma

Onlayn menyu mijozlar uchun ochiq bo‘ladi.

Mijoz:

- menyu turkumlarini ko‘radi;
- mahsulotlarni ko‘radi;
- mahsulotlarni buyurtmaga qo‘shadi;
- miqdorlarni o‘zgartiradi;
- buyurtma tarkibini tekshiradi;
- buyurtmani yuboradi.

Oddiy onlayn menyu orqali kirgan mijoz stol tanlashi mumkinligi alohida sozlama sifatida ko‘rib chiqiladi.

Stol QR-kodi orqali kirgan mijozda esa stol avtomatik biriktiriladi va qulflanadi.

---

## 13. Restoran boshqaruv sahifalari

Restoran boshqaruv panelida quyidagi bo‘limlar bo‘lishi kerak.

### 13.1. Umumiy ma’lumot

Restoran bo‘yicha asosiy ko‘rsatkichlar:

- ish turkumlari soni;
- menyu turkumlari soni;
- mahsulotlar soni;
- xodimlar soni;
- stollar soni;
- buyurtmalar va ularning holatlari.

Ko‘rsatkichlar haqiqiy saqlangan ma’lumotlardan olinishi kerak.

### 13.2. Ish turkumlari

- ish turkumlarini ko‘rish;
- yangi ish turkumi yaratish;
- nomini tahrirlash;
- kerak bo‘lsa, faol yoki faol emas qilish;
- mahsulotlar va xodimlar bilan bog‘lash;
- ish yo‘nalishlarini sozlash.

### 13.3. Menyu va mahsulotlar

- menyu turkumlarini yaratish va tahrirlash;
- mahsulotlarni yaratish va tahrirlash;
- narx va mavjudlikni boshqarish;
- mahsulotni tegishli ish turkumiga bog‘lash.

### 13.4. Xodimlar

- xodimlarni ko‘rish;
- xodim yaratish;
- xodim ma’lumotlarini tahrirlash;
- xodimni ish turkumiga biriktirish;
- xodimni faol yoki faol emas qilish;
- xodimlar limitini nazorat qilish.

### 13.5. Ish yo‘nalishlari

- mahsulot yoki ish turkumi qayerdan boshlanishini belgilash;
- keyingi ish turkumlarini tanlash;
- qaytish yoki oraliq bosqichlarni belgilash;
- oxirgi bosqichni mijoz ekraniga bog‘lash;
- sozlamalarni saqlash;
- yo‘nalishning to‘g‘ri ishlashini tekshirish.

### 13.6. Stollar va QR-kodlar

- stollar ro‘yxati;
- stol yaratish va tahrirlash;
- stolni faollashtirish yoki vaqtincha to‘xtatish;
- QR-kodni ko‘rish yoki olish;
- stolga bog‘langan buyurtmalarni aniqlash.

---

## 14. Super Admin limitlari — aniq talab

Super Admin admin yaratishda uchta limitni birgalikda belgilaydi.

### A. Restoran yaratish limiti

Admin nechta restoran yaratishi mumkinligini bildiradi.

Masalan, limit 3 bo‘lsa, admin uchta restoran yaratishi mumkin. To‘rtinchi restoran yaratishga uringanda tizim ruxsat bermasligi kerak.

### B. Ish turkumlari limiti

Har bir restoranda nechta ish turkumi yaratish mumkinligini bildiradi.

Masalan, limit 8 bo‘lsa, admin boshqaradigan har bir restoranda 8 tagacha ish turkumi yaratish mumkin.

Bu limit barcha restoranlar bo‘yicha umumiy son emas, **har bir restoran uchun alohida** hisoblanishi kerak.

### C. Xodimlar limiti

Har bir restoranda nechta xodim yaratish mumkinligini bildiradi.

Masalan, limit 20 bo‘lsa, har bir restoranda 20 tagacha xodim bo‘lishi mumkin.

Bu limit ham **har bir restoran uchun alohida** hisoblanishi kerak.

### Limitlar bo‘yicha texnik talablar

- Limitlar admin yozuviga saqlanishi kerak.
- Admin tahrirlanganda limitlar yangilanishi kerak.
- Yangi restoran, ish turkumi yoki xodim yaratishdan oldin tegishli limit tekshirilishi kerak.
- Limit tugaganda yozuv yaratish bloklanishi kerak.
- Foydalanuvchiga qaysi limit tugagani aniq ko‘rsatilishi kerak.
- Limitni kamaytirish mavjud ma’lumotlarni avtomatik o‘chirib yubormasligi kerak.
- Limitdan ortiq mavjud yozuvlar bo‘lsa, tizim ularni saqlab qolishi va yangi yozuv yaratishni cheklashi kerak.
- Bir adminning limiti boshqa adminning limitiga ta’sir qilmasligi kerak.

---

## 15. Kirish manzillari va sahifalar

Loyihada quyidagi yo‘nalishlar ishlatiladi:

- `/#/super-admin` — Super Admin paneli;
- `/#/admin` — Admin paneli;
- `/#/super` — qo‘shimcha Super Admin yo‘nalishi;
- `/#/owner` — Owner paneli;
- `/#/restaurant/<id>` — restoran boshqaruv sahifasi;
- `/#/restaurant/<id>/stations` — ish turkumlari;
- `/#/restaurant/<id>/menu` — menyu va mahsulotlar;
- `/#/restaurant/<id>/staff` — xodimlar;
- `/#/restaurant/<id>/routes` — ish yo‘nalishlari;
- `/#/restaurant/<id>/tables` — stollar va QR-kodlar;
- `/#/staff/<code>` — xodimning maxsus kirish sahifasi;
- `/#/display/<staff-code>` — mijoz ekrani;
- `/#/order/<staff-code>` — onlayn buyurtma menyusi;
- `/#/table/<staffCode>/<tableNumber>` — stol QR-kodi orqali ochiladigan buyurtma sahifasi.

Sahifalar bir-biriga to‘g‘ri bog‘langan bo‘lishi va foydalanuvchi roliga mos ruxsatlarni tekshirishi kerak.

---

## 16. Ma’lumotlarni saqlash va xavfsizlik

- Har bir restoran ma’lumotlari alohida ajratilishi kerak.
- Foydalanuvchi faqat o‘ziga ruxsat berilgan ma’lumotlarni ko‘rishi va o‘zgartirishi kerak.
- Login va parollar xavfsiz boshqarilishi kerak.
- Maxfiy kalitlar frontend kodiga joylashtirilmasligi kerak.
- Ma’lumotlar saqlanayotganda boshqa restoran yoki admin ma’lumotlari o‘zgarmasligi kerak.
- Mavjud ma’lumotlarni tasdiqsiz o‘chirish yoki qayta boshlang‘ich holatga keltirish mumkin emas.
- Ish turkumlari yoki yo‘nalishlari o‘zgartirilganda mavjud buyurtmalar buzilmasligi kerak.
- QR-kodlar haqiqiy stol yozuvlari bilan tekshirilishi kerak.

---

## 17. Hozirgi holatni baholash qoidasi

Funksiya quyidagi holatlardan biri sifatida baholanishi kerak:

1. **Talab qilingan** — loyiha uchun kerak, lekin hali ishlashi tasdiqlanmagan.
2. **Kodda mavjud** — kodda uning qismi bor, ammo to‘liq ishlashi tekshirilmagan.
3. **Tekshirilgan** — amalda bajarib ko‘rilgan va natijasi tasdiqlangan.
4. **Muammoli** — mavjud, lekin noto‘g‘ri ishlaydi yoki xatolik bor.
5. **Rejalashtirilgan** — keyingi bosqichda bajarilishi kerak.

Kodda biror forma yoki tugma borligi uning butun jarayoni ishlaydi degani emas. Masalan, limit formasi mavjud bo‘lishi mumkin, lekin yangi xodim yaratishda limit tekshirilmasa, bu funksiya to‘liq bajarilgan hisoblanmaydi.

---

## 18. Loyihaning yakuniy maqsadi

FOOD yakunida restoran boshqaruvchisi quyidagilarni qila olishi kerak:

1. restoran yaratish va boshqarish;
2. menyu va mahsulotlarni kiritish;
3. ish turkumlarini o‘z restoraniga mos yaratish;
4. mahsulotlarni tegishli ish turkumlariga biriktirish;
5. ish turkumlari orasidagi yo‘nalishlarni qo‘lda sozlash;
6. xodimlarni yaratish va ish joylariga biriktirish;
7. stollarni yaratish va QR-kodlarini chiqarish;
8. mijozlarga onlayn menyu orqali buyurtma berish imkonini yaratish;
9. buyurtmalarni kerakli ish joylariga yuborish;
10. tayyorlanish jarayonini kuzatish;
11. barcha mahsulotlar tayyor bo‘lgandagina buyurtmani mijozga chiqarish;
12. Super Admin belgilagan limitlar doirasida ishlash.

**Eng muhim tamoyil:** FOOD shunchaki menyu va buyurtma formasi emas. U restoran ichidagi ish jarayonlarini restoran egasi o‘zi sozlay oladigan, buyurtma har bir kerakli bosqichdan o‘tishini boshqaradigan platforma bo‘lishi kerak.
