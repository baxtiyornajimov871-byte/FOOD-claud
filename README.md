# FOOD — restoran boshqaruvi va onlayn buyurtma platformasi

Restoran, fast-food va kafelar uchun yagona tizim: menyu, ish turkumlari (kassa, razdasha, bar va boshqalar), xodimlar, stol QR-kodlari, onlayn buyurtma va mijozlar ekrani.

To‘liq talablar: [docs/talablar.md](docs/talablar.md)

## Tuzilma

| Fayl | Vazifasi |
|---|---|
| `index.html` | Butun frontend (HTML, CSS va JS bitta faylda), `#/...` yo‘nalishlari bilan ishlaydi |
| `docs/talablar.md` | Loyiha talablari (rollar, limitlar, ish yo‘nalishlari, QR-kodlar) |

Backend — Supabase Edge Functions (`food-api`, `food-display`). **Ularning kodi bu repoda yo‘q.**

## Ishga tushirish

`index.html` ni statik hostingga joylang yoki brauzerda oching. Ma’lumotlar Supabase funksiyalari orqali saqlanadi.

## Asosiy sahifalar

| Manzil | Kim uchun |
|---|---|
| `/#/super-admin` | Super Admin kirishi |
| `/#/admin` | Adminlar kirishi |
| `/#/super`, `/#/owner` | Super Admin va Admin panellari |
| `/#/restaurant/<id>/...` | Restoran boshqaruvi (ish turkumlari, menyu, xodimlar, ish jarayoni, stollar) |
| `/#/staff/<code>` | Xodimlar kirishi |
| `/#/display/<code>` | Mijozlar ekrani |
| `/#/order/<code>` | Onlayn buyurtma menyusi |
| `/#/table/<code>/<stol>` | Stol QR-kodi orqali buyurtma |

## Birinchi tuzatishlar (`claude/tuzatishlar` branchi)

- **Real vaqt:** yangilanish taymeri endi kirgandan keyin ham ishga tushadi (avval faqat sahifa qayta yuklanganda ishlardi). Mijoz ekrani taymeri boshqa sahifaga o‘tganda to‘xtaydi.
- **Sahifa himoyasi:** sessiyasiz `/super`, `/owner` va `/restaurant/...` ochilmaydi, login sahifasiga yo‘naltiriladi.
- **Parollar:** tahrirlash formasida mavjud parol ko‘rsatilmaydi (bo‘sh qoldirilsa o‘zgarmaydi), yangi parol kamida 6 belgi. Login sahifasidagi demo parol matni olib tashlandi.
- **Chiqish:** brauzerdagi mahalliy ma’lumotlar nusxasi tozalanadi.
- **Buyurtma bosqichlari:** buyurtma yaratilganda ish yo‘nalishi mahsulotga saqlanadi, shuning uchun egasi yo‘nalishni keyin o‘zgartirsa ham faol buyurtma buzilmaydi.
- **Bo‘sh yo‘nalish:** ish jarayoni belgilanmagan menyu turkumi bo‘lsa, kassa buyurtmani yubormaydi va qaysi turkum ekanini aytadi.
- **Ish turkumlari:** Kassa va Razdasha o‘chirilmaydi va nomi o‘zgartirilmaydi; xodimi yoki tugallanmagan buyurtmasi bor turkum o‘chirilmaydi.
- **Kichik xatolar:** pauzadagi admin tahrirlanganda qayta faollashmaydi; "Bugungi savdo" endi sana bo‘yicha hisoblanadi; buyurtma raqami takrorlanishi kamaydi; kassa buyurtmasi manbasi "Kassa" deb ko‘rsatiladi; ish yo‘nalishi o‘zgarishlari darhol saqlanadi; HTML atributlaridagi qiymatlar to‘liq ekranlanadi.

Bu o‘zgarishlar 15 ta jsdom smoke-testi bilan tekshirilgan (eski versiya 1/15, yangisi 15/15).

## Hali qilinmagan (backend kerak)

1. **Butun holatni snapshot qilib yozish.** Hozir har `save()` hamma ma’lumotni yuboradi, bir vaqtda ishlayotgan qurilmalar bir-birining o‘zgarishini ustidan yozishi mumkin. Amal darajasidagi API kerak (buyurtma qo‘shish, mahsulotni bajarildi deb belgilash) va revision tekshiruvi.
2. **Rollar va ruxsatlar serverda tekshirilishi kerak.** Xodim tokeni faqat o‘z restorani buyurtmalarini o‘zgartira olsin; `staff-login` butun holatni qaytarmasin; Super Admin kirishi `clientState` qabul qilmasin.
3. **Parollarni serverda hash qilib saqlash** (hozir ochiq matn).
4. **Limitlarni serverda majburiy tekshirish** (hozir faqat brauzerda).
5. **Mahsulot → ish turkumi bog‘lanishi** (talablarning 6-bo‘limi). Hozir yo‘nalish menyu turkumi darajasida beriladi.
6. **Mahsulot maydonlari:** tavsif, mavjudligi, rasm. Buyurtma uchun "topshirildi" holati.
7. **QR-kodni brauzerda yaratish** (hozir tashqi `api.qrserver.com` xizmatiga bog‘liq) va har stol uchun taxmin qilib bo‘lmaydigan token.
