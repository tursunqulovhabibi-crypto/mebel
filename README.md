# Mebel vizualizatori — o'z saytingizda

Bu papkada ikki fayl bor:

- `index.html` — mebel ilovasi (xona, mebel, render, video, AR havola).
- `ar.html` — mijoz ochadigan AR sahifa. Unga o'zingiz kirmaysiz, ilova havolani o'zi tayyorlaydi.

Sayt GitHub Pages'da bepul joylashadi. Bir marta 15–20 daqiqa sozlanadi.

## 1. GitHub hisobi va repozitoriy

1. https://github.com saytida ro'yxatdan o'ting (bepul).
2. O'ng yuqoridagi **+** → **New repository**.
3. Repository name: `mebel` (boshqa nom ham bo'ladi, lotin harflarida).
4. **Public** ni tanlang. Bepul GitHub Pages faqat ochiq repozitoriyda ishlaydi.
5. **Create repository** ni bosing.

## 2. Fayllarni yuklash

1. Yangi repozitoriy sahifasida **uploading an existing file** havolasini bosing.
2. `index.html` va `ar.html` fayllarini sudrab tashlang.
3. Pastdagi **Commit changes** ni bosing.

## 3. Saytni yoqish

1. Repozitoriyda **Settings** → chapdagi **Pages**.
2. **Source**: *Deploy from a branch*. **Branch**: `main`, papka `/ (root)` → **Save**.
3. 1–2 daqiqadan keyin sayt manzili chiqadi: `https://FOYDALANUVCHI.github.io/mebel/`.
   Shu manzilni kompyuterda Chrome yoki Edge'da oching va xatcho'pga saqlang.

## 4. AR uchun token

Ilova mijozning 3D faylini saytga yuklashi uchun ruxsat kerak.

1. GitHub'da o'ng yuqoridagi rasmingiz → **Settings** → eng pastda **Developer settings**.
2. **Personal access tokens** → **Fine-grained tokens** → **Generate new token**.
3. Token name: `mebel-ar`. Expiration: 1 yil (yoki o'zingiz xohlagan).
4. **Repository access** → *Only select repositories* → `mebel`.
5. **Permissions** → *Repository permissions* → **Contents** → *Read and write*.
6. **Generate token** ni bosing va chiqqan kodni nusxalang (u faqat bir marta ko'rinadi).
7. Saytingizda: **7 Natija** → **AR havola** → **Sozlamalar**. GitHub foydalanuvchi nomi, repozitoriy nomi (`mebel`) va tokenni kiriting → **Saqlash**.

Token faqat shu kompyuter brauzerida saqlanadi. Uni hech kimga bermang. Yo'qolsa, GitHub'da o'chirib yangisini yarating.

## 5. Mijozga AR havola yuborish

1. Ilovada xonani va mebelni joylang. Kerak bo'lsa eshik va tortmalarni ochib qo'ying.
2. **7 Natija** → **AR havola** → loyiha nomini yozing → **AR havola yaratish**.
3. **Telegram'da yuborish** tugmasini bosing yoki havolani nusxalab yuboring.
4. Havola 1–2 daqiqadan keyin ishlaydi (sayt yangilanadi).

Mijoz havolani telefonda ochadi va **Xonamda ko'rish** ni bosadi. Mebel kamera orqali uning xonasida haqiqiy o'lchamda paydo bo'ladi.

- **iPhone**: Safari yoki Telegram ichida ishlaydi (Apple Quick Look AR).
- **Android**: ARCore'ni qo'llaydigan telefonlarda ishlaydi (ko'pchilik zamonaviy telefonlar). Telegram ichida ochilmasa, "Brauzerda ochish" kerak.

## Bilish kerak

- Repozitoriy ochiq, shuning uchun havolasi bor har kim o'sha mebel modelini ko'ra oladi. Havolalar tasodifiy, ularni topish qiyin, lekin maxfiy loyihalarni yubormang.
- Bazis modullari kutubxonasi shu kompyuter brauzerida saqlanadi. Boshqa kompyuterda yoki brauzer tozalansa, modullarni qayta yuklash kerak. Claude'dagi ilovaga yuklangan modullar bu yerga o'tmaydi, ularni qayta yuklang.
- Fotorealistik render va video Claude'dagi kabi ishlaydi.
- "Rasmdan uslub" funksiyasidagi aqlli tahlil faqat Claude ichida ishlaydi. Bu yerda faqat rasm ranglari olinadi.
