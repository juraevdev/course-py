# Python kursi: 1–13-mavzular uchun qo'shimcha materiallar

## Cursor uchun ko'rsatma

Quyida o'quvchilar uchun 13 ta mavzuning qo'shimcha materiallari bor. Har bir mavzu bir xil tuzilishga ega:

1. **Qisqacha mazmun**: mavzu kartasi uchun 1–2 gap
2. **Qo'shimcha tushuntirish**: asosiy matn
3. **Asosiy tushunchalar**: lug'at (atama va izoh)
4. **Kod namunalari**: faqat kod mavzularida
5. **Tez-tez uchraydigan xatolar**
6. **Resurslar**: havolalar va tavsiflar
7. **Topshiriqlar**: har biri alohida topshiriq sifatida saqlanadi (raqami, turi, qiyinlik darajasi, sharti, maslahati, kutilgan natija)

Saytga joylashda:
- Har bir mavzu alohida sahifa bo'lsin, `slug` maydoni URL uchun ishlatilsin.
- Har bir topshiriq mavzuga bog'langan alohida yozuv bo'lsin. O'quvchi o'z hisobidan bajarilgan/bajarilmagan holatini belgilay olsin.
- Kod bloklari sintaksis ranglanishi bilan ko'rsatilsin va yonida "Nusxalash" tugmasi bo'lsin.
- "Maslahat" va "Kutilgan natija" bloklari boshida yopiq turib, tugma bosilganda ochilsin.
- Matnni o'zgartirmasdan, faqat tuzilishga joylashtiring.
- **Kutilgan natija** to'liq javob yoki tayyor kod bo'lmasin: kod topshiriqlarida faqat namuna chiqish (I/O), nazariy/xato topishda esa tekshiruv mezonlari yozilsin.

---

# 1-mavzu: Dasturlash tushunchasi

`slug: dasturlash-tushunchasi`

## Qisqacha mazmun
Dasturlash nima ekanini, kompyuter qanday ishlashini va dastur yozish nimani anglatishini tushunamiz.

## Qo'shimcha tushuntirish

**Dastur nima?**
Dastur kompyuterga nima qilishni bosqichma-bosqich tushuntiradigan ko'rsatmalar to'plami. Telefondagi kalkulyator, Telegram, o'yinlar, bank ilovasi, bularning hammasi dasturlar.

**Kompyuter nima uchun ko'rsatma kutadi?**
Kompyuter o'zi o'ylamaydi. U juda tez, lekin juda "ishonuvchan": aytilganini aynan bajaradi, ortiq ham, kam ham emas. Shuning uchun ko'rsatmalar aniq va tartibli bo'lishi kerak.

**Oddiy misol: choy damlash algoritmi**
1. Choynakka suv quy.
2. Suvni qaynat.
3. Choynakka choy sol.
4. 5 daqiqa kut.
5. Piyolaga quy.

Bu **algoritm**: muayyan natijaga olib boradigan aniq qadamlar ketma-ketligi. Agar 2-qadamni tashlab ketsak, natija boshqacha bo'ladi. Dasturlashda ham qadamlar tartibi muhim.

**Dasturlash tili nima uchun kerak?**
Kompyuter faqat 0 va 1 dan iborat "mashina tilini" tushunadi. Odam uni yoza olmaydi, shuning uchun Python, JavaScript, Java kabi odam o'qiy oladigan tillar yaratilgan. Maxsus dastur (interpretator yoki kompilyator) bizning kodimizni kompyuter tushunadigan tilga o'giradi.

**Dasturchi nima qiladi?**
- Muammoni tushunadi
- Yechim rejasini (algoritm) o'ylaydi
- Uni kodga aylantiradi
- Sinab ko'radi va xatolarni tuzatadi

Ko'p vaqt kod yozishga emas, **o'ylashga va xatolarni topishga** ketadi. Bu normal.

**Dasturlar qayerlarda ishlatiladi?**
Veb-saytlar, mobil ilovalar, o'yinlar, banklar, tibbiyot, transport, sun'iy intellekt. Deyarli har soha.

## Asosiy tushunchalar
- **Dastur**: kompyuterga berilgan ko'rsatmalar to'plami
- **Algoritm**: masalani yechish uchun aniq qadamlar ketma-ketligi
- **Kod**: dasturlash tilida yozilgan ko'rsatmalar
- **Dasturlash tili**: odam kompyuter bilan gaplashadigan til
- **Xato (bug)**: dasturdagi noto'g'ri ish. Uni topib tuzatish jarayoni **debugging** deyiladi
- **Interpretator / kompilyator**: koddi kompyuter tushunadigan holatga o'giruvchi dastur

## Tez-tez uchraydigan xato tushunchalar
- "Dasturchi hamma narsani yoddan biladi": yo'q, hatto tajribali dasturchilar ham doim qidiradi va hujjatlarga qaraydi.
- "Dasturlash faqat matematikani yaxshi bilganlar uchun": asosan mantiqiy fikrlash va sabr kerak.
- "Bir marta xato qilsam, buzaman": kod yozishda xato qilish o'rganishning bir qismi.

## Resurslar
- [roadmap.sh: Backend yo'l xaritasi](https://roadmap.sh/backend): dasturlashga kirgach nimalarni o'rganish mumkinligini ko'rsatadigan xarita
- [Python.org: Python haqida](https://www.python.org/about/): Python nima va nima uchun mashhur
- [CS50 (Harvard) kursi](https://cs50.harvard.edu/x/): dasturlash asoslarini tushuntiradigan mashhur bepul kurs (ingliz tilida, subtitrlar bor)
- [Code.org: Hour of Code](https://hourofcode.com/): o'yin shaklida dasturlashga kirish

## Topshiriqlar

### Topshiriq 1.1: O'z algoritmingni yoz
- **Turi:** yozma
- **Qiyinlik:** oson
- **Shart:** Kundalik hayotdan biror ishni tanlab (masalan, non sotib olish, telefonni zaryadlash, osh pishirish), uni kamida 6 qadamli algoritm qilib yozing. Har bir qadam aniq va bitta ish haqida bo'lsin.
- **Maslahat:** Har bir qadamni shunday yozingki, hech narsani bilmaydigan odam ham bajara olsin.
- **Kutilgan natija:** 6 va undan ko'p qadamdan iborat tartibli ro'yxat.

### Topshiriq 1.2: To'g'ri tartibni top
- **Turi:** mantiqiy
- **Qiyinlik:** oson
- **Shart:** Quyidagi qadamlar aralashib ketgan. Ularni to'g'ri tartibga soling: "Eshikni och", "Uyga kel", "Oyoq kiyimni yech", "Kalitni eshikka sol", "Ichkariga kir".
- **Maslahat:** Avval nima birinchi bo'lishi kerakligini o'ylab ko'ring.
- **Kutilgan natija:** Uyga kel → Kalitni eshikka sol → Eshikni och → Ichkariga kir → Oyoq kiyimni yech.

### Topshiriq 1.3: Xatoni top
- **Turi:** mantiqiy
- **Qiyinlik:** o'rta
- **Shart:** Quyidagi "choy damlash" algoritmida xato bor. Uni toping va tuzating: 1) Choy sol. 2) Suvni qaynat. 3) Choynakka suv quy. 4) Piyolaga quy.
- **Maslahat:** Choy solishdan oldin choynakda nima bo'lishi kerak?
- **Kutilgan natija:** To'g'ri tartib: suv quy → qaynat → choy sol → (kut) → piyolaga quy. Qadamlar tartibi o'zgarganda natija ham o'zgarishini tushuntiring.

### Topshiriq 1.4: Dasturlar atrofimizda
- **Turi:** kuzatish
- **Qiyinlik:** oson
- **Shart:** Bugun kun davomida ishlatgan kamida 5 ta dastur yoki ilovani yozing (masalan, Telegram, Click, kalkulyator). Har biri uchun bitta gapda "u nima qiladi?" deb javob bering.
- **Maslahat:** Telefoningizdagi ilovalar ro'yxatiga qarang.
- **Kutilgan natija:** 5 ta ilova va ularning vazifasi.

### Topshiriq 1.5: Savol-javob
- **Turi:** nazariy
- **Qiyinlik:** oson
- **Shart:** O'z so'zlaringiz bilan javob bering: (a) algoritm nima? (b) kompyuter nima uchun dasturlash tilini to'g'ridan-to'g'ri tushunmaydi? (c) "bug" nima?
- **Maslahat:** Darsdagi misollarni eslang.
- **Kutilgan natija:** Har bir savolga 1–2 gaplik tushunarli javob.

---

# 2-mavzu: Backend tushunchasi

`slug: backend-tushunchasi`

## Qisqacha mazmun
Veb-sayt yoki ilova ichida nima sodir bo'lishini, frontend va backend farqini va ma'lumotlar qanday harakatlanishini o'rganamiz.

## Qo'shimcha tushuntirish

**Restoran o'xshatishi**
Restoranni tasavvur qiling:
- **Zal (frontend):** mijoz ko'radigan joy. Menyu, stollar, ofitsiant. Foydalanuvchi ko'radigan va bosadigan hamma narsa.
- **Oshxona (backend):** mijoz ko'rmaydigan joy. Buyurtma shu yerda tayyorlanadi.
- **Ombor (ma'lumotlar bazasi):** masalliqlar saqlanadigan joy.
- **Ofitsiant (API):** zal va oshxona o'rtasida buyurtma va javobni olib yuradi.

**Frontend nima?**
Brauzerda yoki telefon ekranida ko'rinadigan qism: tugmalar, rasmlar, matnlar, formalar. U HTML, CSS, JavaScript (yoki mobil uchun Flutter kabi texnologiyalar) bilan yoziladi.

**Backend nima?**
Serverda ishlaydigan, foydalanuvchi to'g'ridan-to'g'ri ko'rmaydigan qism. Vazifalari:
- Foydalanuvchini tekshirish (login va parol)
- Ma'lumotlarni saqlash va o'qish
- Hisob-kitoblar (masalan, buyurtma narxi)
- Xavfsizlik (kim nimani ko'ra olishi)
- Boshqa xizmatlar bilan bog'lanish (to'lov tizimi, SMS)

**So'rov va javob (request / response)**
Hamma narsa shu sxema bo'yicha ishlaydi:
1. Foydalanuvchi tugma bosadi (masalan, "Kirish").
2. Brauzer serverga **so'rov** yuboradi.
3. Backend so'rovni qayta ishlaydi, kerak bo'lsa bazaga murojaat qiladi.
4. Backend **javob** qaytaradi.
5. Frontend javobni ekranda ko'rsatadi.

**Server nima?**
Server bu har doim yoqiq turadigan va so'rovlarga javob beradigan kompyuter (yoki bulutdagi virtual kompyuter). Uning vazifasi foydalanuvchilarga xizmat ko'rsatish.

**Ma'lumotlar bazasi nima?**
Ma'lumotlar tartibli saqlanadigan ombor. Masalan, o'quvchilar ro'yxati, ularning topshiriqlari, baholari. Bu saytdagi ma'lumotlar ham bazada saqlanadi.

**Backend uchun qaysi tillar bor?**
Python, JavaScript (Node.js), Java, Go, PHP, C# va boshqalar. Biz Python bilan boshlaymiz, chunki u o'qishga oson va backendda keng ishlatiladi (masalan, Django, FastAPI kutubxonalari).

## Asosiy tushunchalar
- **Frontend:** foydalanuvchi ko'radigan qism
- **Backend:** serverda ishlaydigan, ko'rinmas qism
- **Server:** so'rovlarga javob beruvchi kompyuter
- **So'rov (request):** mijozdan serverga yuboriladigan murojaat
- **Javob (response):** serverning qaytargan natijasi
- **API:** dasturlar bir-biri bilan gaplashadigan "ko'prik"
- **Ma'lumotlar bazasi:** ma'lumotlar saqlanadigan tartibli ombor

## Tez-tez uchraydigan xato tushunchalar
- "Backend bu faqat baza": yo'q, baza backendning bir qismi, xolos.
- "Frontend oson, backend qiyin (yoki aksincha)": ikkalasi ham o'z murakkabligiga ega, ular bir-birini to'ldiradi.
- "Parolni frontendda tekshirsa bo'ladi": xavfsiz tekshiruv doim backendda bo'lishi kerak.

## Resurslar
- [MDN: Client-server overview](https://developer.mozilla.org/en-US/docs/Learn/Server-side/First_steps/Client-Server_overview): mijoz-server aloqasi haqida (ingliz tilida)
- [MDN: Server-side nima?](https://developer.mozilla.org/en-US/docs/Learn/Server-side/First_steps/Introduction): backend haqida kirish
- [roadmap.sh: Backend](https://roadmap.sh/backend): backend dasturchi bo'lish uchun yo'l xaritasi
- [Django rasmiy sayti](https://www.djangoproject.com/): Python bilan backend yozish uchun mashhur freymvork (keyinchalik o'rganamiz)

## Topshiriqlar

### Topshiriq 2.1: Frontend yoki backend?
- **Turi:** tasniflash
- **Qiyinlik:** oson
- **Shart:** Har bir vazifa frontendga yoki backendga tegishli ekanini aniqlang: (a) tugma rangini o'zgartirish, (b) parolni tekshirish, (c) foydalanuvchi ma'lumotini bazaga saqlash, (d) menyuni ekranda chiroyli joylashtirish, (e) buyurtma narxini hisoblash, (f) rasmni ekranda ko'rsatish.
- **Maslahat:** Foydalanuvchi ko'radimi yoki serverda yashirin bajariladimi, shuni o'ylang.
- **Kutilgan natija:** Frontend: a, d, f. Backend: b, c, e.

### Topshiriq 2.2: Telegramga kirish jarayoni
- **Turi:** tahlil
- **Qiyinlik:** o'rta
- **Shart:** Bankning mobil ilovasida "Balansni ko'rish" tugmasi bosilganda nima sodir bo'lishini so'rov-javob sxemasi bo'yicha bosqichma-bosqich yozing (kamida 5 qadam). Qaysi qadam frontendda, qaysi biri backendda bajarilishini belgilang.
- **Maslahat:** Tugma bosiladi → so'rov ketadi → server tekshiradi → bazadan o'qiydi → javob qaytadi → ekranda ko'rinadi.
- **Kutilgan natija:** 5+ qadamli tartibli tavsif va har bir qadam uchun "frontend/backend" belgisi.

### Topshiriq 2.3: Restoran o'xshatishini davom ettir
- **Turi:** ijodiy
- **Qiyinlik:** o'rta
- **Shart:** Restoran o'xshatishini boshqa narsaga qo'llang (masalan, kutubxona, dorixona yoki taksi xizmati). "Frontend", "backend", "baza" va "API" nimaga to'g'ri kelishini yozing.
- **Maslahat:** Mijoz ko'radigan va ko'rmaydigan qismlarni ajrating.
- **Kutilgan natija:** 4 ta tushunchaning tanlangan misoldagi o'rni va qisqa izohi.

### Topshiriq 2.4: Saytni kuzat
- **Turi:** kuzatish
- **Qiyinlik:** oson
- **Shart:** Biror saytga (masalan, onlayn do'kon) kiring va 3 ta harakatni tanlang (qidirish, savatga qo'shish, kirish). Har biri uchun "backend nima qilgan bo'lishi mumkin?" degan savolga o'z taxminingizni yozing.
- **Maslahat:** Ma'lumot kerakmi? Demak, baza ishtirok etgan. Tekshiruv kerakmi? Demak, backend ishlagan.
- **Kutilgan natija:** 3 ta harakat va ularga mos backend ishlari haqida taxmin.

### Topshiriq 2.5: Savol-javob
- **Turi:** nazariy
- **Qiyinlik:** oson
- **Shart:** O'z so'zlaringiz bilan javob bering: (a) frontend va backend farqi nima? (b) server nima? (c) API nima uchun kerak? (d) parolni nega backendda tekshirish kerak?
- **Maslahat:** Restoran o'xshatishini eslang.
- **Kutilgan natija:** Har bir savolga 1–2 gaplik javob.

---

# 3-mavzu: Python tushunchasi

`slug: python-tushunchasi`

## Qisqacha mazmun
Python nima, nima uchun uni tanlaymiz, qayerlarda ishlatiladi va birinchi dasturimizni qanday ishga tushiramiz.

## Qo'shimcha tushuntirish

**Python nima?**
Python bu yuqori darajadagi, o'qishga oson dasturlash tili. 1991-yilda Gvido van Rossum tomonidan yaratilgan. Nomi ilon haqida emas, "Monty Python" komediya guruhi sharafiga qo'yilgan.

**Nega Python?**
- **Oddiy sintaksis:** kod ingliz tiliga yaqin va o'qishga oson
- **Ko'p yo'nalish:** veb-backend, ma'lumotlar tahlili, sun'iy intellekt, avtomatlashtirish, o'yinlar, Telegram botlar
- **Katta jamoa:** savol bersangiz, javob topish oson
- **Tayyor kutubxonalar:** ko'p ishni qaytadan yozish shart emas

**Python qayerlarda ishlatiladi?**
- Veb-saytlar (Django, FastAPI)
- Telegram botlar
- Ma'lumotlar tahlili va sun'iy intellekt
- Avtomatlashtirish (masalan, Excel hisobotlarini avtomatik tayyorlash)

**Python kodi qanday ishlaydi?**
Biz `.py` kengaytmali fayl yaratib, unga kod yozamiz. Python **interpretatori** kodni yuqoridan pastga, qatorma-qator o'qib bajaradi. Xato bo'lsa, bajarishni to'xtatib, xato haqida xabar beradi.

**Birinchi dastur**
```python
print("Salom, dunyo!")
```
Bu dastur ekranga matn chiqaradi. Dasturlashni o'rganishda deyarli hamma shu dasturdan boshlaydi.

**Python da bo'sh joy (indent) muhim**
Boshqa tillarda `{ }` qavslar ishlatiladi, Python da esa kod bloklari **chekinish (4 ta probel)** bilan belgilanadi. Hozircha bu keraksiz, lekin keyingi mavzularda juda muhim bo'ladi.

**Izohlar (comment)**
`#` belgisidan keyingi matn Python tomonidan e'tiborsiz qoldiriladi. Bu o'zingizga va boshqalarga tushuntirish uchun:
```python
# Bu izoh, Python buni bajarmaydi
print("Salom")  # Bu ham izoh
```

**Kodni qayerda yozamiz?**
- Kompyuteringizga Python o'rnatib, VS Code yoki PyCharm kabi muharrirda
- Brauzerda (o'rnatmasdan): onlayn muharrirlar

## Asosiy tushunchalar
- **Python:** oddiy va keng qo'llaniladigan dasturlash tili
- **Interpretator:** kodni qator-qator bajaruvchi dastur
- **`.py` fayl:** Python kodi saqlanadigan fayl
- **Sintaksis:** tilning yozuv qoidalari
- **Izoh (`#`):** Python bajarmaydigan tushuntirish matni
- **Chekinish (indent):** kod bloklarini ajratuvchi bo'sh joy

## Kod namunalari
```python
# 1. Oddiy chiqarish
print("Salom, Python!")

# 2. Bir nechta qator
print("Mening ismim Ali")
print("Men Python o'rganyapman")

# 3. Oddiy hisob-kitob
print(5 + 3)
print(10 * 2)
```

## Tez-tez uchraydigan xatolar
- **Qo'shtirnoqni yopmaslik:** `print("Salom)` xato beradi.
- **Katta-kichik harf:** `Print("Salom")` ishlamaydi, to'g'risi `print`.
- **Qavsni unutish:** `print "Salom"` Python 3 da xato.
- **Matnni qo'shtirnoqsiz yozish:** `print(Salom)` Python uchun "Salom" nomli o'zgaruvchini qidiradi va topa olmaydi.

## Resurslar
- [Python.org: rasmiy sayt](https://www.python.org/): yuklab olish va yangiliklar
- [Python rasmiy qo'llanmasi (tutorial)](https://docs.python.org/3/tutorial/index.html): ingliz tilida, eng ishonchli manba
- [W3Schools: Python kirish](https://www.w3schools.com/python/python_intro.asp): qisqa va misolli tushuntirishlar
- [W3Schools: Python Try it](https://www.w3schools.com/python/trypython.asp?filename=demo_default): brauzerning o'zida kod sinab ko'rish
- [Real Python](https://realpython.com/): chuqurroq maqolalar (keyinroq foydali)

## Topshiriqlar

### Topshiriq 3.1: Birinchi dastur
- **Turi:** kod
- **Qiyinlik:** oson
- **Shart:** `print()` yordamida ekranga "Salom, men Python o'rganyapman!" matnini chiqaring.
- **Maslahat:** Matn qo'shtirnoq ichida bo'lishi kerak.
- **Kutilgan natija:**
```
Salom, men Python o'rganyapman!
```

### Topshiriq 3.2: Tanishtiruv
- **Turi:** kod
- **Qiyinlik:** oson
- **Shart:** Ekranga 3 qator chiqaring: ismingiz, yoshingiz va yashash shahringiz. Har biri alohida `print()` bilan bo'lsin.
- **Maslahat:** Uchta alohida `print()` yozing.
- **Kutilgan natija:** (qiymatlar sizniki bo'ladi)
```
Ismim: Ali
Yoshim: 17
Shahrim: Toshkent
```

### Topshiriq 3.3: Izoh qo'shish
- **Turi:** kod
- **Qiyinlik:** oson
- **Shart:** 3.2-topshiriq kodiga `#` yordamida kamida 2 ta izoh qo'shing. Izoh kod nima qilayotganini tushuntirsin. Dasturni ishga tushirib, izohlar natijaga ta'sir qilmasligini tekshiring.
- **Maslahat:** `# Bu yerda ismim chiqariladi`
- **Kutilgan natija:** Chiqish 3.2 bilan bir xil, kodda esa izohlar bor.

### Topshiriq 3.4: Xatoni top va tuzat
- **Turi:** xato qidirish
- **Qiyinlik:** o'rta
- **Shart:** Quyidagi kodda 3 ta xato bor. Toping va tuzating:
```python
Print("Salom)
print(Men dasturchiman)
print("Python yoqadi"
```
- **Maslahat:** Birinchi qatorda katta harf va qo'shtirnoq, ikkinchisida qo'shtirnoq, uchinchisida qavs.
- **Kutilgan natija:**
```python
print("Salom")
print("Men dasturchiman")
print("Python yoqadi")
```

### Topshiriq 3.5: Python haqida mini-tadqiqot
- **Turi:** yozma
- **Qiyinlik:** o'rta
- **Shart:** Python qo'llaniladigan 3 ta sohani toping va har biri uchun bitta real misol (kompaniya yoki mahsulot) yozing. Eng qiziq ko'ringan sohani va nima uchun qiziqligini yozing.
- **Maslahat:** Internetda "what is Python used for" deb qidirib ko'ring.
- **Kutilgan natija:** 3 ta soha, misollar va 2–3 gaplik fikr.

---

# 4-mavzu: print() va o'zgaruvchilar

`slug: print-va-ozgaruvchilar`

## Qisqacha mazmun
`print()` funksiyasining imkoniyatlarini va ma'lumotni nomlab saqlash uchun o'zgaruvchilarni o'rganamiz.

## Qo'shimcha tushuntirish

**print() chuqurroq**

`print()` ekranga ma'lumot chiqaradi. Uning bir nechta foydali imkoniyati bor:

```python
# Bir nechta qiymat (vergul bilan), orasiga probel qo'yiladi
print("Ali", "Vali", "Sardor")      # Ali Vali Sardor

# sep: qiymatlar orasidagi ajratgich
print("Ali", "Vali", "Sardor", sep=", ")   # Ali, Vali, Sardor

# end: qator oxirida nima chiqishi (odatda yangi qator)
print("Salom", end=" ")
print("dunyo")                        # Salom dunyo (bir qatorda)

# \n: yangi qator belgisi
print("Birinchi qator\nIkkinchi qator")
```

**O'zgaruvchi nima?**
O'zgaruvchi bu ma'lumot saqlanadigan **nomlangan quti**. Quti ustiga yorliq yopishtiramiz (nom), ichiga narsa solamiz (qiymat).

```python
ism = "Ali"
yosh = 17
print(ism)
print(yosh)
```

Bu yerda `=` belgisi "teng" degani emas, "**qiymat berish**" degani: o'ng tomondagi qiymatni chap tomondagi nomga saqlaydi.

**Qiymatni o'zgartirish**
O'zgaruvchi nomi "o'zgaruvchi" deyilishining sababi shu:
```python
ball = 50
print(ball)    # 50
ball = 75
print(ball)    # 75
```

**O'zgaruvchi nomlash qoidalari**
- Harf yoki `_` bilan boshlanishi kerak (raqam bilan emas)
- Faqat harf, raqam va `_` bo'lishi mumkin (probel va `-` bo'lmaydi)
- Katta-kichik harf farq qiladi: `yosh` va `Yosh` boshqa-boshqa o'zgaruvchi
- Python ning maxsus so'zlari (`print`, `if`, `for` va h.k.) nom bo'la olmaydi

**Yaxshi nomlash**
Kod boshqalar (va kelajakdagi o'zingiz) o'qiydigan matn. Ma'noli nom tanlang:
```python
# Yomon
a = 17
b = "Ali"

# Yaxshi
yosh = 17
ism = "Ali"
```
Python da odatda `kichik_harf_bilan_va_pastki_chiziq` (snake_case) uslubi ishlatiladi: `talaba_ismi`, `umumiy_ball`.

**O'zgaruvchilarni matn ichida chiqarish: f-string**
```python
ism = "Ali"
yosh = 17
print(f"Mening ismim {ism}, men {yosh} yoshdaman.")
```
`f` harfi va `{ }` qavslar o'zgaruvchi qiymatini matn ichiga joylaydi. Bu eng qulay usul.

**Bir nechta o'zgaruvchiga bir vaqtda qiymat berish**
```python
x, y, z = 1, 2, 3
a = b = 0
```

**O'zgaruvchilar bilan amallar**
```python
narx = 12000
soni = 3
jami = narx * soni
print(jami)    # 36000
```

## Asosiy tushunchalar
- **`print()`:** ekranga chiqaruvchi funksiya
- **`sep`:** `print()` da qiymatlar orasidagi ajratgich
- **`end`:** `print()` oxirida chiqadigan belgi
- **O'zgaruvchi:** nomlangan ma'lumot saqlash joyi
- **Qiymat berish (`=`):** o'ng tomondagini chapdagi nomga saqlash
- **f-string:** matn ichiga o'zgaruvchi joylash usuli
- **snake_case:** nomlarni `kichik_harf_bilan` yozish uslubi

## Tez-tez uchraydigan xatolar
- **O'zgaruvchini e'lon qilmasdan ishlatish:** `print(ism)` oldin `ism = ...` bo'lmasa, `NameError` beradi.
- **Raqam bilan boshlash:** `1ism = "Ali"` xato.
- **Probel bilan nom:** `talaba ismi = "Ali"` xato, to'g'risi `talaba_ismi`.
- **Matnni qo'shtirnoqsiz yozish:** `ism = Ali` Python uchun `Ali` nomli o'zgaruvchi topilmaydi.
- **`=` ni tenglik deb o'ylash:** `=` qiymat beradi, tenglikni tekshirish boshqa belgi bilan (keyinroq o'tamiz).
- **f-string da `f` ni unutish:** `print("Ismim {ism}")` o'zgaruvchi qiymatini emas, `{ism}` matnining o'zini chiqaradi.

## Resurslar
- [Python docs: print() funksiyasi](https://docs.python.org/3/library/functions.html#print): rasmiy hujjat
- [W3Schools: Python o'zgaruvchilar](https://www.w3schools.com/python/python_variables.asp): misollar bilan
- [W3Schools: o'zgaruvchi nomlari](https://www.w3schools.com/python/python_variables_names.asp): nomlash qoidalari
- [W3Schools: f-string](https://www.w3schools.com/python/python_string_formatting.asp): matn formatlash
- [Real Python: Python Variables](https://realpython.com/python-variables/): chuqurroq tushuntirish

## Topshiriqlar

### Topshiriq 4.1: Kartochka
- **Turi:** kod
- **Qiyinlik:** oson
- **Shart:** `ism`, `yosh`, `shahar` o'zgaruvchilarini yarating va ularni `print()` bilan 3 qatorda chiqaring.
- **Maslahat:** `ism = "Ali"` kabi, matnlar qo'shtirnoqda, raqam qo'shtirnoqsiz.
- **Kutilgan natija:** 3 qator, har birida o'zgaruvchi qiymati.

### Topshiriq 4.2: f-string bilan tanishtiruv
- **Turi:** kod
- **Qiyinlik:** oson
- **Shart:** 4.1 dagi o'zgaruvchilardan foydalanib, bitta f-string bilan quyidagicha gap chiqaring: `Mening ismim Ali, men 17 yoshdaman va Toshkentda yashayman.` (qiymatlar sizniki).
- **Maslahat:** `print(f"... {ism} ... {yosh} ...")`
- **Kutilgan natija:** Bitta qatorda to'liq gap.

### Topshiriq 4.3: sep va end
- **Turi:** kod
- **Qiyinlik:** o'rta
- **Shart:** Faqat `print()` ning `sep` va `end` parametrlaridan foydalanib quyidagi natijani oling:
```
Python-dasturlash-tili!
```
Ya'ni `"Python"`, `"dasturlash"`, `"tili"` so'zlarini bitta `print()` bilan "-" ajratgichi bilan, oxirida "!" belgisi bilan chiqaring.
- **Maslahat:** `sep="-"` va `end="!"`. Oxirida yangi qator bo'lmasligi uchun nima qilish kerakligini o'ylab ko'ring.
- **Kutilgan natija:** `Python-dasturlash-tili!`

### Topshiriq 4.4: Do'kon hisobi
- **Turi:** kod
- **Qiyinlik:** o'rta
- **Shart:** Do'konda 1 kg olma narxi 14000 so'm. Siz 3 kg olma va 2 kg nok (1 kg nok 18000 so'm) olmoqchisiz. O'zgaruvchilar yordamida (`olma_narxi`, `olma_kg`, `nok_narxi`, `nok_kg`) umumiy summani hisoblab, f-string bilan chiqaring.
- **Maslahat:** `jami = olma_narxi * olma_kg + nok_narxi * nok_kg`
- **Kutilgan natija:**
```
Jami to'lov: 78000 so'm
```

### Topshiriq 4.5: Qiymat almashtirish
- **Turi:** mantiqiy
- **Qiyinlik:** qiyin
- **Shart:** `a = 5` va `b = 10` berilgan. Ularning qiymatlarini almashtiring (a = 10, b = 5 bo'lsin). Avval uchinchi o'zgaruvchi yordamida, keyin Python ning qisqa usulida bajaring.
- **Maslahat:** Ikki stakan suyuqlikni almashtirish uchun uchinchi bo'sh stakan kerak bo'ladi. Python da esa `a, b = b, a` ishlaydi.
- **Kutilgan natija:**
```
a = 10
b = 5
```

### Topshiriq 4.6: Xatoni top
- **Turi:** xato qidirish
- **Qiyinlik:** o'rta
- **Shart:** Quyidagi koddagi xatolarni toping va tuzating:
```python
1-ism = "Ali"
talaba yoshi = 17
print("Ism: {ism}")
print(talaba_yoshi)
```
- **Maslahat:** Nomlash qoidalari va f-stringdagi `f` ni eslang.
- **Kutilgan natija:**
```python
ism = "Ali"
talaba_yoshi = 17
print(f"Ism: {ism}")
print(talaba_yoshi)
```

---

# 5-mavzu: Ma'lumot turlari: int, str, float, bool

`slug: malumot-turlari`

## Qisqacha mazmun
Python dagi asosiy ma'lumot turlarini (butun son, matn, kasr son, mantiqiy qiymat) va ular o'rtasidagi farqlarni o'rganamiz.

## Qo'shimcha tushuntirish

**Nima uchun turlar kerak?**
Kompyuter uchun `5` (son) va `"5"` (matn) bir xil emas. Sonlar bilan hisob-kitob qilinadi, matn bilan esa yozuv ustida ishlanadi. Ma'lumot turi Python ga "bu qiymat bilan nima qilish mumkin" degan savolga javob beradi.

**4 ta asosiy tur**

| Tur | Nomi | Misol | Nima uchun |
|---|---|---|---|
| `int` | butun son | `17`, `-5`, `0` | yosh, soni, tartib raqami |
| `float` | kasr son | `3.14`, `-0.5`, `12000.0` | narx, vazn, o'rtacha ball |
| `str` | matn | `"Ali"`, `"Toshkent"`, `"5"` | ism, manzil, xabar |
| `bool` | mantiqiy qiymat | `True`, `False` | ha/yo'q, to'g'ri/noto'g'ri |

**Turni aniqlash: `type()`**
```python
print(type(17))        # <class 'int'>
print(type(3.14))      # <class 'float'>
print(type("Ali"))     # <class 'str'>
print(type(True))      # <class 'bool'>
```

**int: butun sonlar**
```python
yosh = 17
print(yosh + 3)    # 20
print(yosh * 2)    # 34
print(7 // 2)      # 3  (butun bo'lish)
print(7 % 2)       # 1  (qoldiq)
print(2 ** 3)      # 8  (daraja)
print(7 / 2)       # 3.5 (oddiy bo'lish har doim float beradi)
```

**float: kasr sonlar**
Kasr qismi nuqta bilan yoziladi (vergul bilan emas): `3.14`.
```python
narx = 12500.50
print(narx * 2)    # 25001.0
```
Diqqat: kasr sonlar kompyuterda taxminiy saqlanadi:
```python
print(0.1 + 0.2)   # 0.30000000000000004
```
Bu xato emas, kompyuterlar kasrlarni shunday saqlaydi. Pul bilan ishlaganda buni eslab qoling (keyinroq maxsus yechimlarni o'rganamiz).

**str: matn**
Matn qo'shtirnoq (`"..."` yoki `'...'`) ichida yoziladi.
```python
ism = "Ali"
familiya = 'Valiyev'
print(ism + " " + familiya)   # Ali Valiyev (birlashtirish)
print(ism * 3)                # AliAliAli (takrorlash)
print(len(ism))               # 3 (uzunligi)
```
Eng muhim farq:
```python
print("5" + "3")   # 53  (matnlar yopishadi)
print(5 + 3)       # 8   (sonlar qo'shiladi)
```

**bool: mantiqiy qiymat**
Faqat ikki qiymat: `True` (rost) va `False` (yolg'on). Birinchi harf katta bo'lishi shart.
```python
print(5 > 3)       # True
print(5 == 3)      # False  (tenglikni tekshirish: ikkita =)
print(10 != 7)     # True   (teng emas)
```
bool qiymatlari shartli dasturlashda (keyingi mavzular) asosiy rol o'ynaydi.

**Turlarni o'zgartirish (type casting)**
```python
print(int("25"))        # 25   (matn -> butun son)
print(float("3.5"))     # 3.5  (matn -> kasr)
print(str(100))         # "100" (son -> matn)
print(int(3.9))         # 3    (kasr -> butun, qismi kesib tashlanadi, yaxlitlanmaydi)
print(bool(0))          # False
print(bool(5))          # True
print(bool(""))         # False (bo'sh matn)
print(bool("salom"))    # True
```
Qoida: bo'sh yoki nol qiymatlar `False`, qolganlari `True` hisoblanadi.

**Turlarni aralashtirish xatosi**
```python
yosh = 17
print("Yoshim: " + yosh)      # TypeError!
print("Yoshim: " + str(yosh)) # to'g'ri
print(f"Yoshim: {yosh}")      # eng qulay yo'l
```

## Asosiy tushunchalar
- **int:** butun sonlar
- **float:** kasr sonlar (nuqta bilan)
- **str:** matn (qo'shtirnoq ichida)
- **bool:** `True` yoki `False`
- **`type()`:** qiymat turini ko'rsatadi
- **Type casting:** turni o'zgartirish (`int()`, `float()`, `str()`, `bool()`)
- **`len()`:** matn uzunligini beradi
- **Taqqoslash amallari:** `==`, `!=`, `>`, `<`, `>=`, `<=`

## Tez-tez uchraydigan xatolar
- **"5" + 3:** matn va sonni qo'shib bo'lmaydi (`TypeError`).
- **`true` yoki `false` (kichik harf):** to'g'risi `True`, `False`.
- **`=` va `==` ni aralashtirish:** `=` qiymat beradi, `==` tenglikni tekshiradi.
- **Kasrda vergul ishlatish:** `3,14` emas, `3.14`.
- **`int("3.5")`:** bu xato beradi. Avval `float("3.5")`, keyin `int(...)` kerak.
- **`int(3.9)` yaxlitlaydi deb o'ylash:** u qismini kesib tashlaydi (natija 3).

## Resurslar
- [Python docs: ichki turlar (built-in types)](https://docs.python.org/3/library/stdtypes.html): rasmiy hujjat
- [W3Schools: Python Data Types](https://www.w3schools.com/python/python_datatypes.asp): umumiy tur ro'yxati
- [W3Schools: Python Numbers](https://www.w3schools.com/python/python_numbers.asp): sonlar haqida
- [W3Schools: Python Casting](https://www.w3schools.com/python/python_casting.asp): turni o'zgartirish
- [W3Schools: Python Booleans](https://www.w3schools.com/python/python_booleans.asp): bool haqida
- [Real Python: Basic Data Types](https://realpython.com/python-data-types/): chuqurroq tushuntirish

## Topshiriqlar

### Topshiriq 5.1: Turlarni aniqla
- **Turi:** nazariy + kod
- **Qiyinlik:** oson
- **Shart:** Har bir qiymatning turini avval o'zingiz taxmin qiling, keyin `type()` bilan tekshiring: `42`, `"42"`, `4.2`, `True`, `"True"`, `-7`, `0.0`, `""`.
- **Maslahat:** Qo'shtirnoq ichidagi hamma narsa `str`.
- **Kutilgan natija:** `int`, `str`, `float`, `bool`, `str`, `int`, `float`, `str`.

### Topshiriq 5.2: Bashorat qil
- **Turi:** nazariy
- **Qiyinlik:** o'rta
- **Shart:** Quyidagi qatorlar nima chiqarishini avval yozing, keyin kompyuterda tekshiring:
```python
print(10 / 4)
print(10 // 4)
print(10 % 4)
print("10" + "4")
print("10" * 3)
print(2 ** 5)
print(int(7.9))
print(bool(""))
```
- **Maslahat:** `/`, `//`, `%` amallarini darsdagi misollar bilan solishtiring.
- **Kutilgan natija:** `2.5`, `2`, `2`, `104`, `101010`, `32`, `7`, `False`.

### Topshiriq 5.3: Talaba ma'lumoti
- **Turi:** kod
- **Qiyinlik:** o'rta
- **Shart:** Bitta talaba haqida 4 ta o'zgaruvchi yarating, har biri turli turda: `ism` (str), `yosh` (int), `ortacha_ball` (float), `kontrakt_tolangan` (bool). Har birini turi bilan birga chiqaring:
```
ism: Ali -> <class 'str'>
```
va hokazo.
- **Maslahat:** `print(f"ism: {ism} -> {type(ism)}")`
- **Kutilgan natija:** 4 ta qator, har birida qiymat va uning turi.

### Topshiriq 5.4: Turni o'zgartirish
- **Turi:** kod
- **Qiyinlik:** o'rta
- **Shart:** `a = "15"` va `b = "27"` matnlari berilgan. Ularni sonlarga aylantirib, yig'indisini toping va `"15 + 27 = 42"` ko'rinishida chiqaring.
- **Maslahat:** `int(a) + int(b)` va f-string.
- **Kutilgan natija:** `15 + 27 = 42`

### Topshiriq 5.5: Yosh hisoblagich
- **Turi:** kod
- **Qiyinlik:** o'rta
- **Shart:** `tugilgan_yil = 2008` va `hozirgi_yil = 2026` o'zgaruvchilari berilgan. Yoshni hisoblang va quyidagicha chiqaring: `Siz 18 yoshdasiz. Voyaga yetganmi: True` (`yosh >= 18` natijasini bool sifatida chiqaring).
- **Maslahat:** `yosh = hozirgi_yil - tugilgan_yil`, `voyaga_yetgan = yosh >= 18`.
- **Kutilgan natija:** `Siz 18 yoshdasiz. Voyaga yetganmi: True`

### Topshiriq 5.6: Xatoni top
- **Turi:** xato qidirish
- **Qiyinlik:** o'rta
- **Shart:** Quyidagi kod xato beradi. Sababini tushuntiring va 2 xil usulda tuzating:
```python
yosh = 17
print("Mening yoshim " + yosh)
```
- **Maslahat:** `str()` yoki f-string.
- **Kutilgan natija:** Sabab: matn bilan sonni `+` bilan qo'shib bo'lmaydi (`TypeError`). Tuzatish: `"..." + str(yosh)` yoki `f"Mening yoshim {yosh}"`.

### Topshiriq 5.7: Taqqoslash
- **Turi:** kod
- **Qiyinlik:** o'rta
- **Shart:** `ball = 72` o'zgaruvchisi berilgan. Quyidagi savollarning natijasini (`True` yoki `False`) chiqaring: ball 60 dan kattami? ball 100 ga tengmi? ball 50 ga teng emasmi? ball 70 dan kichik yoki tengmi?
- **Maslahat:** `>`, `==`, `!=`, `<=` operatorlarini ishlating.
- **Kutilgan natija:** `True`, `False`, `True`, `False`.

---

# 6-mavzu: input()

`slug: input-funksiyasi`

## Qisqacha mazmun
Foydalanuvchidan ma'lumot qabul qilishni va uni kerakli turga aylantirib ishlatishni o'rganamiz.

## Qo'shimcha tushuntirish

**input() nima qiladi?**
Shu paytgacha dasturlarimiz faqat ma'lumot **chiqarar** edi. `input()` yordamida dastur foydalanuvchidan ma'lumot **so'raydi** va kutadi. Foydalanuvchi yozib, Enter bosgach, dastur davom etadi.

```python
ism = input("Ismingiz nima? ")
print(f"Salom, {ism}!")
```
Qavs ichidagi matn foydalanuvchiga ko'rsatiladigan **savol (prompt)**.

**Eng muhim qoida: input() har doim str qaytaradi**
Foydalanuvchi `17` deb yozsa ham, Python uni son emas, `"17"` matni sifatida oladi:
```python
yosh = input("Yoshingiz: ")
print(type(yosh))      # <class 'str'>
```
Shuning uchun hisob-kitob qilishdan oldin turni o'zgartirish kerak:
```python
yosh = int(input("Yoshingiz: "))
print(yosh + 1)
```

**Nima uchun bu muhim?**
```python
a = input("Birinchi son: ")    # 5 kiritildi
b = input("Ikkinchi son: ")    # 3 kiritildi
print(a + b)                    # 53 (matnlar yopishdi!)

a = int(input("Birinchi son: "))
b = int(input("Ikkinchi son: "))
print(a + b)                    # 8
```

**Qaysi turga aylantirish kerak?**
- Butun son kerak bo'lsa (yosh, soni): `int(input(...))`
- Kasr son kerak bo'lsa (narx, vazn): `float(input(...))`
- Matn kerak bo'lsa (ism, manzil): shunchaki `input(...)`

**Dastur namunasi: oddiy kalkulyator**
```python
son1 = float(input("Birinchi son: "))
son2 = float(input("Ikkinchi son: "))

print(f"Yig'indi: {son1 + son2}")
print(f"Ayirma: {son1 - son2}")
print(f"Ko'paytma: {son1 * son2}")
print(f"Bo'linma: {son1 / son2}")
```

**Yaxshi so'rov yozish**
Foydalanuvchi nima kiritishni tushunishi uchun savol aniq bo'lsin:
```python
# Yomon
x = input()

# Yaxshi
yosh = int(input("Yoshingizni kiriting: "))
```

**Xatolarga ehtiyot bo'lish**
Agar foydalanuvchi son o'rniga matn kiritsa:
```python
yosh = int(input("Yoshingiz: "))   # "abc" kiritilsa -> ValueError
```
Bu xatoni qanday boshqarishni keyingi mavzularda (xatoliklarni ushlash) o'rganamiz. Hozircha dasturimizni to'g'ri kiritiladi deb yozamiz va sinab ko'rayotganda to'g'ri qiymat kiritamiz.

**Ma'lumot qabul qilib, qayta ishlab, chiqarish**
Deyarli har bir dastur shu uch bosqichdan iborat:
1. **Kirish:** `input()`
2. **Qayta ishlash:** hisob-kitoblar
3. **Chiqish:** `print()`

## Asosiy tushunchalar
- **`input()`:** foydalanuvchidan ma'lumot oluvchi funksiya
- **Prompt:** `input()` qavsidagi savol matni
- **Qaytish turi:** `input()` har doim `str` beradi
- **`int(input())`:** kiritilgan matnni butun songa aylantirish
- **`float(input())`:** kiritilgan matnni kasr songa aylantirish
- **`ValueError`:** noto'g'ri formatda kiritilganda chiqadigan xato

## Tez-tez uchraydigan xatolar
- **Turni o'zgartirmaslik:** `input()` natijasi bilan hisoblab, `"5" + "3" = "53"` kabi natija olish.
- **`int()` ni unutish:** `yosh = input(...)` keyin `yosh + 1` bu `TypeError` beradi.
- **Kasr kiritishda `int()` ishlatish:** `int(input())` ga `3.5` kiritilsa xato bo'ladi; `float()` ishlating.
- **Kasrda vergul kiritish:** `3,5` emas, `3.5` kiritilishi kerak.
- **Prompt'ni bo'sh qoldirish:** foydalanuvchi nima kiritishni bilmay qoladi.
- **Prompt oxirida probel qoldirmaslik:** `input("Ism:")` javob yozuvga yopishib qoladi. `input("Ism: ")` qulayroq.

## Resurslar
- [Python docs: input()](https://docs.python.org/3/library/functions.html#input): rasmiy hujjat
- [W3Schools: Python User Input](https://www.w3schools.com/python/python_user_input.asp): qisqa misollar
- [Real Python: Basic Input and Output](https://realpython.com/python-input-output/): chuqurroq tushuntirish
- [Programiz: Python input()](https://www.programiz.com/python-programming/methods/built-in/input): qo'shimcha misollar

## Topshiriqlar

### Topshiriq 6.1: Salomlashuv
- **Turi:** kod
- **Qiyinlik:** oson
- **Shart:** Foydalanuvchidan ismini so'rang va `Salom, [ism]! Python kursiga xush kelibsiz!` deb javob bering.
- **Maslahat:** `ism = input("Ismingiz: ")` va f-string.
- **Kutilgan natija:** (Ali kiritilsa)
```
Salom, Ali! Python kursiga xush kelibsiz!
```

### Topshiriq 6.2: Kelasi yil necha yoshda bo'laman?
- **Turi:** kod
- **Qiyinlik:** oson
- **Shart:** Foydalanuvchidan yoshini so'rang va kelasi yili necha yoshda bo'lishini chiqaring.
- **Maslahat:** `yosh = int(input(...))`, keyin `yosh + 1`.
- **Kutilgan natija:** (17 kiritilsa)
```
Kelasi yili siz 18 yoshda bo'lasiz.
```

### Topshiriq 6.3: Ikki son yig'indisi
- **Turi:** kod
- **Qiyinlik:** oson
- **Shart:** Foydalanuvchidan ikkita butun son so'rang va ularning yig'indisi, ayirmasi, ko'paytmasi va butun bo'linmasini chiqaring.
- **Maslahat:** Ikkala sonni ham `int(input())` bilan oling.
- **Kutilgan natija:** (8 va 3 kiritilsa)
```
Yig'indi: 11
Ayirma: 5
Ko'paytma: 24
Butun bo'linma: 2
```

### Topshiriq 6.4: Do'kon kassasi
- **Turi:** kod
- **Qiyinlik:** o'rta
- **Shart:** Foydalanuvchidan mahsulot nomini, bir dona narxini (so'mda) va nechta olmoqchi ekanini so'rang. Umumiy summani hisoblab chiqaring.
- **Maslahat:** Narx va sonni `int()` ga aylantiring, nomi esa matn bo'lib qoladi.
- **Kutilgan natija:** (non, 4000, 5 kiritilsa)
```
Mahsulot: non
Jami to'lov: 20000 so'm
```

### Topshiriq 6.5: Doira yuzi
- **Turi:** kod
- **Qiyinlik:** o'rta
- **Shart:** Foydalanuvchidan doira radiusini (kasr son bo'lishi mumkin) so'rang va yuzini hisoblang (π ≈ 3.14, formula: `3.14 * r * r`).
- **Maslahat:** Radiusni `float(input())` bilan oling.
- **Kutilgan natija:** (radius 5 kiritilsa)
```
Doira yuzi: 78.5
```

### Topshiriq 6.6: Harorat konvertori
- **Turi:** kod
- **Qiyinlik:** o'rta
- **Shart:** Foydalanuvchidan Selsiy bo'yicha haroratni so'rang va Farengeytga aylantiring. Formula: `F = C * 9 / 5 + 32`.
- **Maslahat:** Harorat kasr bo'lishi mumkin, shuning uchun `float()` ishlating.
- **Kutilgan natija:** (25 kiritilsa)
```
25.0°C = 77.0°F
```

### Topshiriq 6.7: Xatoni top
- **Turi:** xato qidirish
- **Qiyinlik:** o'rta
- **Shart:** Quyidagi dastur noto'g'ri natija beradi. Nima uchun va qanday tuzatish mumkinligini tushuntiring:
```python
a = input("Birinchi son: ")
b = input("Ikkinchi son: ")
print("Yig'indi:", a + b)
```
(4 va 6 kiritilganda `46` chiqadi.)
- **Maslahat:** `input()` qaysi turni qaytaradi?
- **Kutilgan natija:** Sabab: `input()` matn qaytaradi, matnlar `+` bilan yopishadi. Tuzatish: `int(input(...))` ishlatish.

### Topshiriq 6.8: Mini loyiha: "Tanishuv anketasi"
- **Turi:** loyiha
- **Qiyinlik:** qiyin
- **Shart:** Foydalanuvchidan ism, familiya, tug'ilgan yil va shahrini so'rang. Hozirgi yilni o'zingiz o'zgaruvchiga yozing (2026). Quyidagi ko'rinishda chiroyli anketa chiqaring:
```
===== ANKETA =====
Ism: Ali
Familiya: Valiyev
Yosh: 18
Shahar: Toshkent
==================
```
Yoshni tug'ilgan yildan hisoblang.
- **Maslahat:** `yosh = hozirgi_yil - tugilgan_yil`; chiziqlar uchun `print("=" * 18)` kabi ishlatish mumkin.
- **Kutilgan natija:** Yuqoridagi shaklda chiqish.

---

# 7-mavzu: if / elif / else

`slug: if-elif-else`

## Qisqacha mazmun
Shartli operatorlar bilan dastur qaror qabul qilishni o'rganamiz: `if`, `elif`, `else` va taqqoslash / mantiqiy operatorlar.

## Qo'shimcha tushuntirish

**Nima uchun shart kerak?**
Hozirgacha dasturlar har doim bir xil yo'l bilan ishlardi. Hayotda esa shart bor: yomg'ir yog'sa soyabon olamiz, aks holda olmaymiz. Dasturlashda ham: ma'lum shart rost bo'lsa bir ish, yolg'on bo'lsa boshqa ish qilinadi.

**Eng oddiy if**
```python
yosh = 17
if yosh >= 18:
    print("Voyaga yetgan")
```
`if` dan keyin **shart** yoziladi, oxirida `:` qo'yiladi. Keyingi qator(lar) **bo'sh joy (indent)** bilan ichkariga suriladi — bu Python uchun "shu blok `if` ga tegishli" degani.

**else: aks holda**
```python
yosh = 17
if yosh >= 18:
    print("Voyaga yetgan")
else:
    print("Voyaga yetmagan")
```
Shart yolg'on bo'lsa, `else` bloki ishlaydi. `else` da shart yozilmaydi.

**elif: yana bir nechta shart**
```python
ball = 72
if ball >= 90:
    print("A'lo")
elif ball >= 70:
    print("Yaxshi")
elif ball >= 50:
    print("Qoniqarli")
else:
    print("Qayta topshirish kerak")
```
Python yuqoridan pastga tekshiradi. **Birinchi rost** shartning bloki bajariladi, qolganlari o'tkazib yuboriladi.

**Taqqoslash operatorlari**
| Operator | Ma'nosi |
|---|---|
| `==` | tengmi? |
| `!=` | teng emasmi? |
| `>` `<` | katta / kichik |
| `>=` `<=` | katta yoki teng / kichik yoki teng |

Eslatma: `=` qiymat beradi, `==` solishtiradi.

**Mantiqiy operatorlar**
```python
yosh = 20
passport = True

if yosh >= 18 and passport:
    print("Kirish mumkin")

if yosh < 7 or yosh > 65:
    print("Chegirma bor")

if not passport:
    print("Passport kerak")
```
- `and` — ikkalasi ham rost
- `or` — hech bo'lmaganda bittasi rost
- `not` — teskari qiladi

**input() bilan if**
```python
ball = int(input())
if ball >= 60:
    print("O'tdi")
else:
    print("O'tmadi")
```

**Ichma-ich (nested) if**
```python
yosh = 20
if yosh >= 18:
    if yosh >= 65:
        print("Nafaqa yoshi")
    else:
        print("Ishlash yoshi")
else:
    print("Voyaga yetmagan")
```
Boshlang'ichda nested o'rniga `elif` bilan yozish odatda osonroq va tushunarliroq.

**Truthy / Falsy (qisqa)**
Bo'sh matn `""`, `0`, `False`, `None` — shart sifatida **yolg'on** hisoblanadi. Boshqa qiymatlar odatda rost.

## Asosiy tushunchalar
- **`if`**: shart rost bo'lsa blokni bajaradi
- **`elif`**: oldingi shartlar yolg'on bo'lsa, yangi shartni tekshiradi
- **`else`**: hech qaysi shart rost bo'lmasa ishlaydi
- **Shart (condition)**: `True` yoki `False` beradigan ifoda
- **Indentatsiya**: Python da blokni belgilovchi bo'sh joy (odatda 4 probel)
- **`==` / `!=` / `>` / `<` / `>=` / `<=`**: taqqoslash
- **`and` / `or` / `not`**: mantiqiy bog'lovchilar
- **Tarmoqlanish (branching)**: dastur yo'lining shartga qarab ajralishi

## Kod namunalari

```python
# 1) Juft yoki toq
n = int(input())
if n % 2 == 0:
    print("Juft")
else:
    print("Toq")
```

```python
# 2) Parol tekshiruvi
parol = input()
if parol == "python123":
    print("Xush kelibsiz")
else:
    print("Parol xato")
```

```python
# 3) Baholash
ball = int(input())
if ball < 0 or ball > 100:
    print("Noto'g'ri ball")
elif ball >= 90:
    print("A")
elif ball >= 80:
    print("B")
elif ball >= 70:
    print("C")
elif ball >= 60:
    print("D")
else:
    print("F")
```

## Tez-tez uchraydigan xatolar
- **`:` ni unutish:** `if yosh >= 18` oxirida ikki nuqta bo'lishi shart.
- **Indent yo'q:** `if` dan keyingi qator ichkariga surilmasa `IndentationError`.
- **`=` o'rniga `==`:** `if yosh = 18` xato; to'g'risi `if yosh == 18`.
- **Matnni son bilan solishtirish:** `input()` matn qaytaradi; `int()` qilmasdan `>=` ishlatmang.
- **`elif` o'rniga ketma-ket `if`:** ba'zan bir nechta blok ishlab ketadi; "faqat bittasi" kerak bo'lsa `elif` ishlating.
- **Bo'sh blok:** hozircha hech narsa qilmaslik uchun `pass` yoziladi (keyinroq).

## Resurslar
- [W3Schools: Python If ... Else](https://www.w3schools.com/python/python_conditions.asp): qisqa misollar
- [Python docs: if statements](https://docs.python.org/3/tutorial/controlflow.html#if-statements): rasmiy qo'llanma
- [Real Python: Conditional Statements](https://realpython.com/python-conditional-statements/): chuqurroq tushuntirish
- [W3Schools: Python Operators](https://www.w3schools.com/python/python_operators.asp): taqqoslash va mantiqiy operatorlar

## Topshiriqlar

### Topshiriq 7.1: Voyaga yetganmi?
- **Turi:** kod
- **Qiyinlik:** oson
- **Shart:** Foydalanuvchidan yoshni (`int`) so'rang. Agar `yosh >= 18` bo'lsa `Voyaga yetgan`, aks holda `Voyaga yetmagan` chiqaring.
- **Maslahat:** `yosh = int(input())` va `if/else`.
- **Kutilgan natija:** (17 kiritilsa)
```
Voyaga yetmagan
```
(20 kiritilsa)
```
Voyaga yetgan
```

### Topshiriq 7.2: Juft yoki toq
- **Turi:** kod
- **Qiyinlik:** oson
- **Shart:** Foydalanuvchidan butun son so'rang. Juft bo'lsa `Juft`, toq bo'lsa `Toq` chiqaring.
- **Maslahat:** `n % 2 == 0` juftlikni tekshiradi.
- **Kutilgan natija:** (8 kiritilsa) `Juft`; (7 kiritilsa) `Toq`.

### Topshiriq 7.3: Imtihon natijasi
- **Turi:** kod
- **Qiyinlik:** oson
- **Shart:** Foydalanuvchidan ball so'rang (0–100). `ball >= 60` bo'lsa `O'tdi`, aks holda `O'tmadi` chiqaring.
- **Maslahat:** Oddiy `if/else`.
- **Kutilgan natija:** (72) `O'tdi`; (45) `O'tmadi`.

### Topshiriq 7.4: Baholash tizimi
- **Turi:** kod
- **Qiyinlik:** o'rta
- **Shart:** Ballga qarab baho chiqaring: 90+ → `A`, 80–89 → `B`, 70–79 → `C`, 60–69 → `D`, 60 dan past → `F`.
- **Maslahat:** `if / elif / else` zanjiri; yuqoridan pastga tekshiring.
- **Kutilgan natija:** (95) `A`; (83) `B`; (55) `F`.

### Topshiriq 7.5: Login (parol)
- **Turi:** kod
- **Qiyinlik:** o'rta
- **Shart:** Foydalanuvchidan parol so'rang. Agar parol `python123` bo'lsa `Xush kelibsiz`, aks holda `Parol xato` chiqaring.
- **Maslahat:** Matnlarni `==` bilan solishtiring.
- **Kutilgan natija:** (`python123`) `Xush kelibsiz`; (`12345`) `Parol xato`.

### Topshiriq 7.6: Eng katta son
- **Turi:** kod
- **Qiyinlik:** o'rta
- **Shart:** Foydalanuvchidan ikkita butun son so'rang va kattasini chiqaring. Agar teng bo'lsa `Teng` deb yozing.
- **Maslahat:** `if a > b` / `elif a < b` / `else`.
- **Kutilgan natija:** (8 va 3) `8`; (4 va 9) `9`; (5 va 5) `Teng`.

### Topshiriq 7.7: Xatoni top
- **Turi:** xato qidirish
- **Qiyinlik:** o'rta
- **Shart:** Quyidagi kodda xatolar bor. Toping va tuzating (natija: yosh 20 bo'lsa `Katta`):
```python
yosh = 20
if yosh = 18
print("Kichik")
elif yosh > 18:
print("Katta")
```
- **Maslahat:** `==` va `:`, indentatsiyani tekshiring.
- **Kutilgan natija:**
```python
yosh = 20
if yosh == 18:
    print("Kichik")
elif yosh > 18:
    print("Katta")
```

### Topshiriq 7.8: Mini loyiha: "Chipta narxi"
- **Turi:** loyiha
- **Qiyinlik:** qiyin
- **Shart:** Foydalanuvchidan yoshni so'rang va chipta narxini hisoblang: 0–6 yosh bepul (`Bepul`), 7–17 yosh `15000 so'm`, 18–64 yosh `25000 so'm`, 65+ yosh `10000 so'm`. Natijani shu matnlar bilan chiqaring.
- **Maslahat:** `elif` zanjiri; chegaralarni diqqat bilan yozing (`yosh <= 6`, `yosh <= 17`, ...).
- **Kutilgan natija:** (5) `Bepul`; (15) `15000 so'm`; (30) `25000 so'm`; (70) `10000 so'm`.

---

# 8-mavzu: list (ro'yxat)

`slug: list`

## Qisqacha mazmun
Bir nechta qiymatni bitta o'zgaruvchida saqlashni o'rganamiz: `list` yaratish, indeks, `len`, `append`, elementni o'zgartirish va `in` tekshiruvi.

## Qo'shimcha tushuntirish

**Nima uchun list kerak?**
Hozirgacha har bir qiymat alohida o'zgaruvchida edi: `a = 1`, `b = 2`, `c = 3`. Ko'p narsani (mevalar, baholar, ismlar) saqlash uchun **ro'yxat** qulay: bitta nom, ichida tartibli elementlar.

**Ro'yxat yaratish**
```python
mevalar = ["olma", "anor", "banan"]
sonlar = [10, 20, 30]
aralash = ["Ali", 18, True]
bosh = []
```
Kvadrat qavslar `[]` ichida qiymatlar vergul bilan ajratiladi. Bo'sh ro'yxat ham mumkin.

**Indeks (tartib raqami)**
Elementlar **0** dan boshlanadi:
```python
mevalar = ["olma", "anor", "banan"]
print(mevalar[0])   # olma
print(mevalar[1])   # anor
print(mevalar[-1])  # banan (oxirgi)
```
`-1` — oxirgi element. Mavjud bo'lmagan indeks (`mevalar[10]`) — `IndexError`.

**Uzunlik: len()**
```python
mevalar = ["olma", "anor", "banan"]
print(len(mevalar))  # 3
```

**Elementni o'zgartirish**
```python
mevalar = ["olma", "anor", "banan"]
mevalar[1] = "shaftoli"
print(mevalar)  # ['olma', 'shaftoli', 'banan']
```

**Oxiriga qo'shish: append()**
```python
mevalar = ["olma", "anor"]
mevalar.append("banan")
print(mevalar)  # ['olma', 'anor', 'banan']
```

**Bor-yo'qligi: in**
```python
mevalar = ["olma", "anor", "banan"]
if "anor" in mevalar:
    print("Bor")
else:
    print("Yo'q")
```

**input() bilan**
```python
royxat = ["kitob", "qalam"]
yangi = input()
royxat.append(yangi)
print(royxat)
print(len(royxat))
```

**Eslatma:** bu mavzuda `for` tsikli yo'q. Har bir element bilan ishlashni keyingi mavzularda o'rganamiz. Hozircha indeks, `len`, `append` va `in` yetarli.

## Asosiy tushunchalar
- **`list` (ro'yxat)**: tartibli, o'zgaruvchan qiymatlar to'plami
- **`[]`**: ro'yxat yaratish sintaksisi
- **Indeks**: elementning o'rni (`0` dan boshlanadi; `-1` oxirgi)
- **`len(royxat)`**: elementlar soni
- **`append(x)`**: oxiriga element qo'shadi
- **`in`**: element ro'yxatda bormi?
- **O'zgaruvchan (mutable)**: yaratilgandan keyin o'zgartirish mumkin

## Kod namunalari

```python
# 1) Yaratish va chiqarish
ismlar = ["Ali", "Vali", "Sami"]
print(ismlar)
print(len(ismlar))
print(ismlar[0])
print(ismlar[-1])
```

```python
# 2) append + input
savat = ["non", "sut"]
mahsulot = input()
savat.append(mahsulot)
print(savat)
```

```python
# 3) in + if
baholar = [5, 4, 3, 5]
ball = int(input())
if ball in baholar:
    print("Topildi")
else:
    print("Topilmadi")
```

## Tez-tez uchraydigan xatolar
- **Indeks 1 dan deb o'ylash:** birinchi element `royxat[0]`, `royxat[1]` emas.
- **`IndexError`:** mavjud bo'lmagan indeksga murojaat.
- **`append` natijasini o'zgaruvchiga yozish:** `savat = savat.append(x)` — `None` bo'lib qoladi; to'g'risi `savat.append(x)`.
- **Qavs aralashtirish:** ro'yxat `[]`, funksiya chaqiruvi `()`.
- **Matnni list bilan solishtirish:** `"olma" == mevalar` emas; `"olma" in mevalar`.

## Resurslar
- [W3Schools: Python Lists](https://www.w3schools.com/python/python_lists.asp): qisqa misollar
- [Python docs: Lists](https://docs.python.org/3/tutorial/introduction.html#lists): rasmiy kirish
- [W3Schools: List Methods](https://www.w3schools.com/python/python_lists_methods.asp): `append` va boshqalar
- [Real Python: Lists and Tuples](https://realpython.com/python-lists-tuples/): chuqurroq tushuntirish

## Topshiriqlar

### Topshiriq 8.1: Mevalar ro'yxati
- **Turi:** kod
- **Qiyinlik:** oson
- **Shart:** `mevalar` nomli ro'yxat yarating: `olma`, `anor`, `banan`. Avval butun ro'yxatni, keyin uning uzunligini (`len`) chiqaring.
- **Maslahat:** `print(mevalar)` va `print(len(mevalar))`.
- **Kutilgan natija:**
```
['olma', 'anor', 'banan']
3
```

### Topshiriq 8.2: Birinchi va oxirgi
- **Turi:** kod
- **Qiyinlik:** oson
- **Shart:** `ismlar = ["Ali", "Vali", "Dilnoza", "Sami"]` berilgan. Birinchi ismni (`[0]`) va oxirgi ismni (`[-1]`) alohida qatorda chiqaring.
- **Maslahat:** `print(ismlar[0])`, `print(ismlar[-1])`.
- **Kutilgan natija:**
```
Ali
Sami
```

### Topshiriq 8.3: Savatga qo'sh
- **Turi:** kod
- **Qiyinlik:** oson
- **Shart:** `savat = ["non", "sut"]` dan boshlang. Foydalanuvchidan bitta mahsulot nomini (`input`) so'rang, `append` qiling, so'ng yangilangan savatni chiqaring.
- **Maslahat:** `mahsulot = input()`; `savat.append(mahsulot)`.
- **Kutilgan natija:** (`tuxum` kiritilsa)
```
['non', 'sut', 'tuxum']
```

### Topshiriq 8.4: Elementni almashtir
- **Turi:** kod
- **Qiyinlik:** o'rta
- **Shart:** `ranglar = ["qizil", "yashil", "ko'k"]` berilgan. Indeks `1` dagi elementni `sariq` ga o'zgartiring va ro'yxatni chiqaring.
- **Maslahat:** `ranglar[1] = "sariq"`.
- **Kutilgan natija:**
```
['qizil', 'sariq', "ko'k"]
```
(yoki `ko'k` uchun bir xil ma'noli chiqish).

### Topshiriq 8.5: Ro'yxatda bormi?
- **Turi:** kod
- **Qiyinlik:** o'rta
- **Shart:** `mevalar = ["olma", "anor", "banan"]` berilgan. Foydalanuvchidan meva nomini so'rang. Agar u ro'yxatda bo'lsa `Bor`, aks holda `Yo'q` chiqaring.
- **Maslahat:** `if meva in mevalar:` va `else`.
- **Kutilgan natija:** (`anor`) `Bor`; (`uzum`) `Yo'q`.

### Topshiriq 8.6: Baholar
- **Turi:** kod
- **Qiyinlik:** o'rta
- **Shart:** `baholar = [5, 4, 3, 5, 4]` berilgan. Ro'yxat uzunligini, birinchi bahoni va oxirgi bahoni alohida qatorlarda chiqaring.
- **Maslahat:** `len`, `[0]`, `[-1]`.
- **Kutilgan natija:**
```
5
5
4
```

### Topshiriq 8.7: Xatoni top
- **Turi:** xato qidirish
- **Qiyinlik:** o'rta
- **Shart:** Quyidagi kodda xatolar bor. Toping va tuzating (natija: `['Ali', 'Vali', 'Sami']` va keyingi qatorda `3`):
```python
ismlar = ["Ali", "Vali"]
ismlar = ismlar.append("Sami")
print(ismlar[1])
print(len(ismlar))
```
- **Maslahat:** `append` `None` qaytaradi; butun ro'yxatni chiqaring.
- **Kutilgan natija:**
```python
ismlar = ["Ali", "Vali"]
ismlar.append("Sami")
print(ismlar)
print(len(ismlar))
```

### Topshiriq 8.8: Mini loyiha: "Do'kon savati"
- **Turi:** loyiha
- **Qiyinlik:** qiyin
- **Shart:** Bo'sh savatdan boshlang: `savat = []`. Foydalanuvchidan ketma-ket **3 ta** mahsulot nomini so'rang (`input` ni uch marta chaqiring) va har birini `append` qiling. So'ng: (1) butun savatni, (2) mahsulotlar sonini, (3) birinchi mahsulotni, (4) oxirgi mahsulotni chiqaring. Agar birinchi mahsulot `non` bo'lsa, alohida qatorda `Asosiy mahsulot: non` ham chiqaring; aks holda bu qatorni yozmang.
- **Maslahat:** uch marta `append`; `if savat[0] == "non":`. `for` ishlatmang.
- **Kutilgan natija:** (`non`, `sut`, `tuxum` kiritilsa)
```
['non', 'sut', 'tuxum']
3
non
tuxum
Asosiy mahsulot: non
```
(`olma`, `anor`, `banan` kiritilsa — oxirgi `Asosiy mahsulot` qatori chiqmasin).

---

# 9-mavzu: tuple (kortej)

`slug: tuple`

## Qisqacha mazmun
Bir nechta qiymatni tartibli va **o'zgarmas** ko'rinishda saqlashni o'rganamiz: `tuple` yaratish, indeks, `len`, `in` tekshiruvi va `list` bilan farqi.

## Qo'shimcha tushuntirish

**Nima uchun tuple kerak?**
`list` kabi bir nechta qiymatni bitta o'zgaruvchida saqlaydi. Farqi shundaki, tuple yaratilgach **o'zgartirib bo'lmaydi** (immutable). Masalan, tug'ilgan sana `(2008, 5, 12)` yoki GPS koordinata `(41.31, 69.24)` kabi ma'lumotlar odatda tuple da saqlanadi — qadrsiz o'zgarish bo'lmasligi kerak.

**Tuple yaratish**
```python
sana = (2008, 5, 12)
nuqta = (41.31, 69.24)
bitta = (42,)          # bitta element — vergul muhim
ikkita = 10, 20        # qavssiz ham tuple (packing)
bo_sh = ()
```
Oddiy qavslar `()` ichida qiymatlar vergul bilan ajratiladi. Bitta elementli tuple da oxirida **vergul** qoldiring: `(42,)`, aks holda bu oddiy `int` bo'ladi.

**Indeks va len**
`list` dagi kabi indeks `0` dan boshlanadi:
```python
sana = (2008, 5, 12)
print(sana[0])   # 2008
print(sana[-1])  # 12
print(len(sana)) # 3
```

**O'zgartirish mumkin emas**
```python
sana = (2008, 5, 12)
# sana[1] = 6  # TypeError — tuple o'zgarmaydi
```

**append yo'q**
Tuple ga element qo'shib bo'lmaydi. Yangi qiymatlar kerak bo'lsa, yangi tuple yarating yoki `list` dan foydalaning.

**Bor-yo'qligi: in**
```python
ranglar = ("qizil", "yashil", "ko'k")
if "sariq" in ranglar:
    print("Bor")
else:
    print("Yo'q")
```

**Unpacking (qisqa tanishuv)**
```python
kun, oy, yil = (12, 5, 2008)
print(kun, oy, yil)  # 12 5 2008
```
Qiymatlarni alohida o'zgaruvchilarga ajratish mumkin. Bu mavzuda asosan o'qish va oddiy misollar yetarli.

**list va tuple solishtirish**
| | `list` | `tuple` |
|---|--------|---------|
| Sintaksis | `[]` | `()` |
| O'zgartirish | mumkin (`append`, indeks bilan) | mumkin emas |
| Qachon tanlash | ma'lumot o'zgarishi kerak bo'lsa | ma'lumot doimiy bo'lsa |

**Eslatma:** bu mavzuda `for` tsikli yo'q. Indeks, `len`, `in` va tuple yaratish yetarli.

## Asosiy tushunchalar
- **`tuple` (kortej)**: tartibli, o'zgarmas qiymatlar to'plami
- **`()`**: tuple yaratish sintaksisi
- **Indeks**: elementning o'rni (`0` dan; `-1` oxirgi)
- **`len(tuple)`**: elementlar soni
- **`in`**: element tuple da bormi?
- **Immutable (o'zgarmas)**: yaratilgandan keyin ichidagi qiymatlar o'zgartirilmaydi
- **Packing / unpacking**: qiymatlarni tuple ga yig'ish va qaytadan ajratish

## Kod namunalari

```python
# 1) Yaratish va chiqarish
manzil = ("Toshkent", "Chilonzor", 15)
print(manzil)
print(len(manzil))
print(manzil[0])
print(manzil[-1])
```

```python
# 2) in + if
kunlar = ("dushanba", "seshanba", "chorshanba")
kun = input()
if kun in kunlar:
    print("Ish kuni")
else:
    print("Boshqa kun")
```

```python
# 3) list vs tuple
sonlar_list = [1, 2, 3]
sonlar_list.append(4)
sonlar_tuple = (1, 2, 3)
# sonlar_tuple.append(4)  # AttributeError
print(sonlar_list)
print(sonlar_tuple)
```

## Tez-tez uchraydigan xatolar
- **Bitta element:** `(5)` — bu `int`; `(5,)` — tuple.
- **`TypeError` indeks bilan o'zgartirish:** `t[0] = 1` tuple da ishlamaydi.
- **`append` chaqirish:** tuple da bunday metod yo'q.
- **Qavs aralashtirish:** tuple `()`, funksiya `()`.
- **`list` va tuple ni `==` bilan to'g'ridan-to'g'ri solishtirish:** `[1, 2] == (1, 2)` — `False` (turlari boshqa).

## Resurslar
- [W3Schools: Python Tuples](https://www.w3schools.com/python/python_tuples.asp): qisqa misollar
- [Python docs: Tuples](https://docs.python.org/3/tutorial/datastructures.html#tuples-and-sequences): rasmiy tushuntirish
- [Real Python: Lists and Tuples](https://realpython.com/python-lists-tuples/): list bilan birga taqqoslash
- [Programiz: Python Tuple](https://www.programiz.com/python-programming/tuple): boshlang'ich uchun

## Topshiriqlar

### Topshiriq 9.1: Sana tuple
- **Turi:** kod
- **Qiyinlik:** oson
- **Shart:** `tugilgan_sana = (2010, 3, 25)` berilgan. Butun tuplen, uzunligini va ikkinchi elementini (oy) chiqaring.
- **Maslahat:** `print(tugilgan_sana)`, `len`, `[1]`.
- **Kutilgan natija:**
```
(2010, 3, 25)
3
3
```

### Topshiriq 9.2: Birinchi va oxirgi
- **Turi:** kod
- **Qiyinlik:** oson
- **Shart:** `ranglar = ("qizil", "yashil", "ko'k", "sariq")` berilgan. Birinchi va oxirgi rangni alohida qatorlarda chiqaring.
- **Maslahat:** `[0]` va `[-1]`.
- **Kutilgan natija:**
```
qizil
sariq
```

### Topshiriq 9.3: Tuplen ichida bormi?
- **Turi:** kod
- **Qiyinlik:** oson
- **Shart:** `shaharlar = ("Toshkent", "Samarqand", "Buxoro")` berilgan. Foydalanuvchidan shahar nomini so'rang. Tuplen ichida bo'lsa `Bor`, aks holda `Yo'q` chiqaring.
- **Maslahat:** `if shahar in shaharlar:`.
- **Kutilgan natija:** (`Samarqand`) `Bor`; (`Farg'ona`) `Yo'q`.

### Topshiriq 9.4: Unpacking
- **Turi:** kod
- **Qiyinlik:** o'rta
- **Shart:** `ism_yosh = ("Dilnoza", 16)` berilgan. Uni `ism` va `yosh` o'zgaruvchilariga ajrating va bitta qatorda `Ism: Dilnoza, yosh: 16` formatida chiqaring (f-string).
- **Maslahat:** `ism, yosh = ism_yosh`.
- **Kutilgan natija:**
```
Ism: Dilnoza, yosh: 16
```

### Topshiriq 9.5: list yoki tuple?
- **Turi:** nazariy
- **Qiyinlik:** o'rta
- **Shart:** Quyidagi vaziyatlarda `list` yoki `tuple` tanlang va bitta gap bilan izoh bering: (1) o'quvchi baholarini yig'ish va yangi baho qo'shish; (2) tug'ilgan sana (kun, oy, yil); (3) xarid savati mahsulotlari (har safar yangi mahsulot qo'shiladi).
- **Maslahat:** O'zgaradigan ma'lumot — `list`, doimiy — `tuple`.
- **Kutilgan natija:** (1) list — append kerak; (2) tuple — sana o'zgarmaydi; (3) list — savat o'zgaradi.

### Topshiriq 9.6: Koordinata
- **Turi:** kod
- **Qiyinlik:** o'rta
- **Shart:** `nuqta = (41.31, 69.28)` berilgan. Birinchi qiymatni `Kenglik`, ikkinchisini `Uzunlik` deb nomlangan o'zgaruvchilarga ajrating va `Kenglik: 41.31, Uzunlik: 69.28` chiqaring.
- **Maslahat:** unpacking.
- **Kutilgan natija:**
```
Kenglik: 41.31, Uzunlik: 69.28
```

### Topshiriq 9.7: Xatoni top
- **Turi:** xato qidirish
- **Qiyinlik:** o'rta
- **Shart:** Quyidagi kodda xatolar bor. Toping va tuzating (natija: `3` va keyingi qatorda `olma`):
```python
mevalar = ("olma", "anor")
mevalar.append("banan")
print(len(mevalar))
print(mevalar[0])
```
- **Maslahat:** tuple o'zgarmaydi; to'g'ri qiymatlar bilan yangi tuple yarating.
- **Kutilgan natija:**
```python
mevalar = ("olma", "anor", "banan")
print(len(mevalar))
print(mevalar[0])
```

### Topshiriq 9.8: Mini loyiha: "Talaba kartochkasi"
- **Turi:** loyiha
- **Qiyinlik:** qiyin
- **Shart:** Foydalanuvchidan ism (`str`), yosh (`int`) va sinf (`str`) so'rang. Ularni `talaba = (ism, yosh, sinf)` ko'rinishida tuple ga yig'ing. So'ng chiqaring: (1) butun kartochka, (2) elementlar soni, (3) ism (`[0]`), (4) yosh 18 dan katta yoki kichik: agar `yosh >= 18` bo'lsa `Voyaga yetgan`, aks holda `Voyaga yetmagan`. `for` ishlatmang.
- **Maslahat:** `int(input())`, tuple packing, `if` va indeks.
- **Kutilgan natija:** (Sami, 17, 9-A kiritilsa)
```
('Sami', 17, '9-A')
3
Sami
Voyaga yetmagan
```

---

# 10-mavzu: set (to'plam)

`slug: set`

## Qisqacha mazmun
Takrorlanmas qiymatlarni saqlash uchun `set` dan foydalanamiz: yaratish, `add`, `remove`/`discard`, `in`, `len` va `list` bilan farq.

## Qo'shimcha tushuntirish

**Nima uchun set kerak?**
Ba'zan bizga **tartib muhim emas**, lekin har bir qiymat **faqat bir marta** bo'lishi kerak: masalan, kursga yozilgan noyob ismlar, bir kunda tashrif buyurgan foydalanuvchilar, takrorlanmas teglar ro'yxati. `list` da `["olma", "olma", "anor"]` ikkita `olma` bo'lishi mumkin; `set` da bular bitta `olma` ga aylanadi.

**Set yaratish**
```python
mevalar = {"olma", "anor", "banan"}
sonlar = set([1, 2, 2, 3])   # list dan — takrorlar tashlanadi
bo_sh = set()                # bo'sh set ({} emas!)
bitta = {42}                 # bitta elementli set
```
`{}` bo'sh **lug'at** (dict) yaratadi; bo'sh set faqat `set()` bilan.

**Takrorlar avtomatik olib tashlanadi**
```python
raqamlar = {1, 2, 2, 3, 3, 3}
print(raqamlar)   # tartib har safar boshqacha bo'lishi mumkin, masalan {1, 2, 3}
print(len(raqamlar))  # 3
```

**Indeks yo'q**
Set da `element[0]` kabi indeks ishlatilmaydi — tartib kafolatlanmaydi va pozitsiya tushunchasi yo'q. Elementni tekshirish uchun `in`, o'zgartirish uchun metodlar ishlatiladi.

**Element qo'shish: add()**
```python
mevalar = {"olma", "anor"}
mevalar.add("banan")
mevalar.add("olma")   # bor — o'zgarmaydi
print(mevalar)
print(len(mevalar))     # 3
```

**O'chirish: remove() va discard()**
```python
mevalar = {"olma", "anor", "banan"}
mevalar.discard("anor")      # yo'q bo'lsa ham xato bermaydi
mevalar.remove("olma")       # yo'q bo'lsa KeyError
# mevalar.remove("uzum")     # KeyError
```

**Bor-yo'qligi: in**
```python
teglar = {"python", "dasturlash", "kurs"}
if "python" in teglar:
    print("Bor")
else:
    print("Yo'q")
```

**list, tuple va set solishtirish**
| | `list` | `tuple` | `set` |
|---|--------|---------|-------|
| Sintaksis | `[]` | `()` | `{}` yoki `set()` |
| Tartib | bor | bor | indeks yo'q |
| Takror | mumkin | mumkin | mumkin emas |
| O'zgartirish | `append`, indeks | mumkin emas | `add`, `remove` |

**List dan noyob elementlar**
```python
baholar = [5, 4, 5, 3, 4, 5]
noyob = set(baholar)
print(noyob)
print(len(noyob))   # 3
```

**Eslatma:** bu mavzuda `for` tsikli yo'q. `add`, `discard`, `remove`, `in`, `len` va set yaratish yetarli. Birlashtirish (`union`) va kesishish (`intersection`) keyingi mavzularda.

## Asosiy tushunchalar
- **`set` (to'plam)**: tartibsiz, takrorlanmas, o'zgaruvchan qiymatlar to'plami
- **`{}` / `set()`**: set yaratish (`bo'sh` uchun faqat `set()`)
- **`add(x)`**: element qo'shadi (takror qo'shilmaydi)
- **`remove(x)`**: elementni o'chiradi; yo'q bo'lsa `KeyError`
- **`discard(x)`**: elementni o'chiradi; yo'q bo'lsa jim o'tadi
- **`in`**: element setda bormi?
- **`len(set)`**: noyob elementlar soni
- **Noyoblik (uniqueness)**: har bir qiymat ko'pi bilan bir marta

## Kod namunalari

```python
# 1) Yaratish va uzunlik
fakultetlar = {"IT", "matematika", "fizika"}
print(fakultetlar)
print(len(fakultetlar))
```

```python
# 2) add + in
savat = set()
savat.add("non")
savat.add("sut")
savat.add("non")
print(savat)
if "sut" in savat:
    print("Savatda sut bor")
```

```python
# 3) list takrorlarini tozalash
kitob_idlari = [101, 102, 101, 103, 102]
noyob_idlar = set(kitob_idlari)
print(noyob_idlar)
print(len(noyob_idlar))
```

## Tez-tez uchraydigan xatolar
- **Bo'sh `{}`:** bu `dict`, set emas — `set()` ishlating.
- **Indeks bilan murojaat:** `s[0]` — `TypeError`.
- **`remove` mavjud bo'lmagan elementda:** `KeyError`; xavfsizroq `discard`.
- **`add` natijasini qayta tayinlash:** `s = s.add(x)` — `None`; `s.add(x)` yetarli.
- **Tartibga ishonish:** set chiqish tartibi barqaror deb o'ylamang; indeks o'rniga `in` va `len`.

## Resurslar
- [W3Schools: Python Sets](https://www.w3schools.com/python/python_sets.asp): qisqa misollar
- [Python docs: Sets](https://docs.python.org/3/tutorial/datastructures.html#sets): rasmiy tushuntirish
- [Programiz: Python Set](https://www.programiz.com/python-programming/set): boshlang'ich uchun
- [Real Python: Sets in Python](https://realpython.com/python-sets/): chuqurroq qo'llanma

## Topshiriqlar

### Topshiriq 10.1: Mevalar to'plami
- **Turi:** kod
- **Qiyinlik:** oson
- **Shart:** `mevalar = {"olma", "anor", "banan"}` berilgan. Butun setni va uning uzunligini chiqaring.
- **Maslahat:** `print(mevalar)`, `print(len(mevalar))`.
- **Kutilgan natija:**
```
{'olma', 'anor', 'banan'}
3
```
(chiqish tartibi farq qilishi mumkin).

### Topshiriq 10.2: Takror yo'q
- **Turi:** kod
- **Qiyinlik:** oson
- **Shart:** `sonlar = {1, 2, 2, 3, 3, 3}` yarating. Setni va uzunligini chiqaring.
- **Maslahat:** Python takrorlarni avtomatik olib tashlaydi.
- **Kutilgan natija:**
```
{1, 2, 3}
3
```
(tartib o'zgarishi mumkin).

### Topshiriq 10.3: Setda bormi?
- **Turi:** kod
- **Qiyinlik:** oson
- **Shart:** `shaharlar = {"Toshkent", "Samarqand", "Buxoro"}` berilgan. Foydalanuvchidan shahar nomini so'rang. Set ichida bo'lsa `Bor`, aks holda `Yo'q` chiqaring.
- **Maslahat:** `if shahar in shaharlar:`.
- **Kutilgan natija:** (`Samarqand`) `Bor`; (`Farg'ona`) `Yo'q`.

### Topshiriq 10.4: add bilan kengaytirish
- **Turi:** kod
- **Qiyinlik:** o'rta
- **Shart:** `tillar = {"python", "javascript"}` dan boshlang. `add` bilan avval `python` (takror), keyin `go` qo'shing. So'ng butun set va `len` ni chiqaring.
- **Maslahat:** takror `add` uzunlikni oshirmaydi.
- **Kutilgan natija:**
```
{'python', 'javascript', 'go'}
3
```
(tartib o'zgarishi mumkin).

### Topshiriq 10.5: list, tuple yoki set?
- **Turi:** nazariy
- **Qiyinlik:** o'rta
- **Shart:** Quyida qaysi tuzilma mos va nega (bitta gap): (1) o'quvchi baholari ro'yxati (5, 4, 3 tartib bilan yozish kerak); (2) saytga bir kunda kirgan **noyob** foydalanuvchi ID lari; (3) GPS nuqtasi (kenglik, uzunlik) o'zgarmasligi kerak; (4) xarid savatidagi mahsulotlar (har safar yangi mahsulot qo'shiladi).
- **Maslahat:** tartib va takror talablariga qarang.
- **Kutilgan natija:** (1) list; (2) set; (3) tuple; (4) list.

### Topshiriq 10.6: discard
- **Turi:** kod
- **Qiyinlik:** o'rta
- **Shart:** `ranglar = {"qizil", "yashil", "ko'k", "sariq"}` berilgan. `discard` bilan `yashil` va mavjud bo'lmagan `qora` ni o'chirib ko'ring. So'ng set va uzunligini chiqaring.
- **Maslahat:** `discard` xato bermaydi.
- **Kutilgan natija:**
```
{'qizil', "ko'k", 'sariq'}
3
```
(tartib o'zgarishi mumkin).

### Topshiriq 10.7: Xatoni top
- **Turi:** xato qidirish
- **Qiyinlik:** o'rta
- **Shart:** Quyidagi kodda xatolar bor. Toping va tuzating (natija: `3` va keyin `True`):
```python
mevalar = {}
mevalar.add("olma")
mevalar.add("anor")
print(len(mevalar))
print("olma" in mevalar)
```
- **Maslahat:** bo'sh set `set()`; `{}` dict.
- **Kutilgan natija:**
```python
mevalar = set()
mevalar.add("olma")
mevalar.add("anor")
print(len(mevalar))
print("olma" in mevalar)
```

### Topshiriq 10.8: Mini loyiha: "Ishtirokchilar ro'yxati"
- **Turi:** loyiha
- **Qiyinlik:** qiyin
- **Shart:** `ishtirokchilar = set()` dan boshlang. Foydalanuvchidan ketma-ket **uch marta** ism so'rang (`input`). Har birini `add` qiling (bir xil ism qayta kiritilsa, set bir xil qoladi). So'ng chiqaring: (1) butun set, (2) noyob ishtirokchilar soni, (3) agar `"Ali"` setda bo'lsa `Ali bor`, aks holda `Ali yo'q`. `for` ishlatmang.
- **Maslahat:** uch marta `input` va `add`; `if "Ali" in ishtirokchilar:`.
- **Kutilgan natija:** (`Ali`, `Vali`, `Ali` kiritilsa)
```
{'Ali', 'Vali'}
2
Ali bor
```

---

# 11-mavzu: dict (lug'at)

`slug: dict`

## Qisqacha mazmun
Kalit–qiymat juftliklarini `dict` da saqlashni o'rganamiz: yaratish, kalit bo'yicha o'qish/yozish, `in`, `get`, `len` va list/set bilan farq.

## Qo'shimcha tushuntirish

**Nima uchun dict kerak?**
`list` da qiymatni **indeks** (0, 1, 2…) bilan topamiz. Ba'zan esa nom bilan qidirish qulayroq: `"ism" → "Ali"`, `"yosh" → 17`. Bunday juftliklar uchun **lug'at (`dict`)** ishlatiladi.

**Dict yaratish**
```python
talaba = {
    "ism": "Ali",
    "yosh": 17,
    "shahar": "Toshkent",
}
bosh = {}                 # bo'sh dict
bosh2 = dict()            # shuningdek bo'sh dict
```
Kalit odatda `str` (matn). Qiymat `str`, `int`, `bool` yoki boshqa tur bo'lishi mumkin.

**Eslatma:** `{1, 2, 3}` — bu **set**. `{"a": 1}` — bu **dict**. Farq: dict da `kalit: qiymat` bor.

**Kalit bo'yicha o'qish**
```python
talaba = {"ism": "Ali", "yosh": 17}
print(talaba["ism"])    # Ali
print(talaba["yosh"])   # 17
# print(talaba["telefon"])  # KeyError — bunday kalit yo'q
```

**Qiymat yozish / yangilash**
```python
talaba = {"ism": "Ali", "yosh": 17}
talaba["yosh"] = 18           # mavjud kalitni yangilaydi
talaba["telefon"] = "901112233"  # yangi kalit qo'shadi
print(talaba)
```

**Kalit bormi: in**
```python
talaba = {"ism": "Ali", "yosh": 17}
if "ism" in talaba:
    print("Kalit bor")
else:
    print("Kalit yo'q")
```
`in` dict da **kalitni** tekshiradi (qiymatni emas).

**Xavfsiz o'qish: get()**
```python
talaba = {"ism": "Ali", "yosh": 17}
print(talaba.get("ism"))              # Ali
print(talaba.get("telefon"))          # None (xato emas)
print(talaba.get("telefon", "yo'q"))  # yo'q — default qiymat
```

**Uzunlik: len()**
```python
talaba = {"ism": "Ali", "yosh": 17, "shahar": "Toshkent"}
print(len(talaba))  # 3 — juftliklar soni
```

**Qisqa solishtirish**
| | `list` | `set` | `dict` |
|---|--------|-------|--------|
| Qanday qidiriladi | indeks | `in` (element) | kalit |
| Juftlik | yo'q | yo'q | kalit → qiymat |
| Misol | `["Ali", 17]` | `{"Ali"}` | `{"ism": "Ali"}` |

**Eslatma:** bu mavzuda `for` yo'q. Kalit bilan `[]`, `get`, `in`, `len` yetarli.

## Asosiy tushunchalar
- **`dict` (lug'at)**: kalit–qiymat juftliklari to'plami
- **Kalit (key)**: qiymatni topish uchun nom (`"ism"`, `"yosh"`)
- **Qiymat (value)**: kalitga bog'langan ma'lumot
- **`d[kalit]`**: o'qish yoki yozish (`KeyError` bo'lishi mumkin)
- **`d.get(kalit, default)`**: xavfsiz o'qish
- **`in`**: kalit dict ichida bormi?
- **`len(d)`**: juftliklar soni

## Kod namunalari

```python
# 1) Yaratish va o'qish
kontakt = {"ism": "Dilnoza", "tel": "901112233"}
print(kontakt)
print(kontakt["ism"])
print(len(kontakt))
```

```python
# 2) Yangilash + input
profil = {"ism": "Ali", "yosh": 17}
yangi_yosh = int(input())
profil["yosh"] = yangi_yosh
print(profil["yosh"])
```

```python
# 3) in + get
mahsulot = {"nomi": "non", "narx": 4000}
kalit = input()
if kalit in mahsulot:
    print(mahsulot[kalit])
else:
    print(mahsulot.get(kalit, "Topilmadi"))
```

## Tez-tez uchraydigan xatolar
- **Set bilan aralashtirish:** `{"a", "b"}` set; `{"a": 1}` dict.
- **`KeyError`:** yo'q kalitga `d["x"]` — avval `in` yoki `get` ishlating.
- **`in` qiymatni emas, kalitni tekshiradi:** `"Ali" in talaba` odatda `False` (agar kalit `"Ali"` bo'lmasa).
- **Kalit sifatida list:** list kalit bo'la olmaydi; matn/son ishlating.
- **Bo'sh qavs chalkashligi:** `{}` bo'sh **dict**; bo'sh set esa `set()`.

## Resurslar
- [W3Schools: Python Dictionaries](https://www.w3schools.com/python/python_dictionaries.asp): qisqa misollar
- [Python docs: Dictionaries](https://docs.python.org/3/tutorial/datastructures.html#dictionaries): rasmiy kirish
- [Programiz: Python Dictionary](https://www.programiz.com/python-programming/dictionary): boshlang'ich uchun
- [Real Python: Dictionaries in Python](https://realpython.com/python-dicts/): chuqurroq qo'llanma

## Topshiriqlar

### Topshiriq 11.1: Talaba lug'ati
- **Turi:** kod
- **Qiyinlik:** oson
- **Shart:**
  1. `talaba` nomli dict yarating.
  2. Unda uchta juftlik bo'lsin: `"ism" → "Ali"`, `"yosh" → 17`, `"shahar" → "Toshkent"`.
  3. Avval butun dict ni, keyin `len(talaba)` ni chiqaring.
- **Maslahat:** qiymatlar orasida vergul; kalitlar qo'shtirnoqda.
- **Kutilgan natija:** (namuna chiqish)
```
{'ism': 'Ali', 'yosh': 17, 'shahar': 'Toshkent'}
3
```

### Topshiriq 11.2: Kalit bo'yicha o'qish
- **Turi:** kod
- **Qiyinlik:** oson
- **Shart:**
  1. Berilgan: `kitob = {"nomi": "Python asoslari", "muallif": "Ali", "yil": 2024}`.
  2. Faqat `"nomi"` kalitidagi qiymatni chiqaring.
  3. Keyingi qatorda `"yil"` kalitidagi qiymatni chiqaring.
- **Maslahat:** `kitob["nomi"]` va `kitob["yil"]`.
- **Kutilgan natija:** (namuna chiqish)
```
Python asoslari
2024
```

### Topshiriq 11.3: Yangi maydon qo'sh
- **Turi:** kod
- **Qiyinlik:** oson
- **Shart:**
  1. Boshlang'ich: `talaba = {"ism": "Sami", "yosh": 16}`.
  2. Foydalanuvchidan bitta matn so'rang (`input`) — bu telefon raqami.
  3. Uni `"telefon"` kaliti bilan dict ga yozing.
  4. Yangilangan dict ni chiqaring.
- **Maslahat:** `talaba["telefon"] = ...`
- **Kutilgan natija:** (`901112233` kiritilsa, namuna)
```
{'ism': 'Sami', 'yosh': 16, 'telefon': '901112233'}
```

### Topshiriq 11.4: Kalit bormi?
- **Turi:** kod
- **Qiyinlik:** o'rta
- **Shart:**
  1. Berilgan: `profil = {"ism": "Dilnoza", "shahar": "Samarqand"}`.
  2. Foydalanuvchidan kalit nomini so'rang (masalan `ism` yoki `email`).
  3. Shu kalit dict da bo'lsa `Bor`, bo'lmasa `Yo'q` chiqaring.
- **Maslahat:** `if kalit in profil:`
- **Kutilgan natija:** (namuna) `ism` → `Bor`; `email` → `Yo'q`.

### Topshiriq 11.5: get bilan o'qish
- **Turi:** kod
- **Qiyinlik:** o'rta
- **Shart:**
  1. Berilgan: `mahsulot = {"nomi": "non", "narx": 4000}`.
  2. Foydalanuvchidan kalit so'rang.
  3. `get` yordamida qiymatni oling: kalit topilmasa `"Topilmadi"` chiqsin.
  4. Natijani bitta `print` bilan chiqaring.
- **Maslahat:** `mahsulot.get(kalit, "Topilmadi")`
- **Kutilgan natija:** (namuna) `narx` → `4000`; `rang` → `Topilmadi`.

### Topshiriq 11.6: Qaysi tuzilma?
- **Turi:** nazariy
- **Qiyinlik:** o'rta
- **Shart:** Har bir holat uchun `list`, `tuple`, `set` yoki `dict` tanlang va **bitta qisqa gap** bilan sabab yozing:
  1. O'quvchining ismi, yoshi va shahri — maydon nomi bilan saqlash kerak.
  2. Darsdagi baholar ketma-ketligi (tartib muhim, yangi baho qo'shiladi).
  3. Bir kunda saytga kirgan **noyob** foydalanuvchi ID lari.
  4. GPS nuqtasi (kenglik, uzunlik) — o'zgarmas juftlik.
- **Maslahat:** "nom bilan qidirish" → dict; "takrorlanmas" → set; "o'zgarmas tartib" → tuple.
- **Kutilgan natija:** 4 ta holatning har birida tuzilma nomi + 1 gap izoh bor. (Tayyor javoblar yozilmasin — o'zingiz asoslang.)

### Topshiriq 11.7: Xatoni top
- **Turi:** xato qidirish
- **Qiyinlik:** o'rta
- **Shart:** Quyidagi kod ishlamaydi yoki noto'g'ri natija beradi. Xatolarni toping va tuzating.
```python
talaba = {"ism", "Ali", "yosh", 17}
print(talaba["ism"])
print(len(talaba))
```
Dastur tuzatilgach chiqishi kerak:
```
Ali
2
```
- **Maslahat:** bu yerda set emas, dict kerak — `kalit: qiymat` ko'rinishi.
- **Kutilgan natija:** Kod ishga tushadi; chiqishda birinchi qator `Ali`, ikkinchi qator `2`. To'liq yechim kodini shu yerga ko'chirib qo'ymang — o'zingiz yozing.

### Topshiriq 11.8: Mini loyiha: "Kontakt"
- **Turi:** loyiha
- **Qiyinlik:** qiyin
- **Shart:**
  1. Bo'sh dict dan boshlang: `kontakt = {}`.
  2. Foydalanuvchidan ketma-ket so'rang: ism, telefon, shahar (`input` — 3 marta).
  3. Ularni dict ga yozing: kalitlar `"ism"`, `"telefon"`, `"shahar"`.
  4. Chiqaring:
     - butun `kontakt`;
     - juftliklar soni (`len`);
     - faqat ism (`kontakt["ism"]`);
     - agar `"telefon"` kaliti bo'lsa `Telefon kiritilgan`, aks holda `Telefon yo'q`.
  5. `for` ishlatmang.
- **Maslahat:** avval uchta `input`, keyin kalitlarga yozing; oxirida `if "telefon" in kontakt:`.
- **Kutilgan natija:** (`Ali`, `901112233`, `Toshkent` kiritilsa — namuna)
```
{'ism': 'Ali', 'telefon': '901112233', 'shahar': 'Toshkent'}
3
Ali
Telefon kiritilgan
```

---

# 12-mavzu: for va while

`slug: for-va-while`

## Qisqacha mazmun
Takrorlanadigan ishlarni avtomatlashtirishni o'rganamiz: `for` (ro'yxat / `range` bo'ylab) va `while` (shart rost ekan), hamda `break` / `continue`.

## Qo'shimcha tushuntirish

**Nima uchun tsikl kerak?**
Ba'zi ishlarni bir necha marta takrorlash kerak: 10 ta son chiqarish, ro'yxatdagi har bir meva nomini yozish, foydalanuvchi to'g'ri javob berguncha so'rash. Har safar `print` ni qo'lda ko'paytirish o'rniga **tsikl** yoziladi.

**for: ketma-ketlik bo'ylab**
`for` har bir elementni birma-bir oladi:
```python
mevalar = ["olma", "anor", "banan"]
for meva in mevalar:
    print(meva)
```
Bu yerda `meva` — har safar keyingi element. Blok `:` dan keyin **indent** bilan yoziladi.

**range(): sonlar ketma-ketligi**
Aniq marta takrorlash yoki 0..n sonlar uchun `range` qulay:
```python
for i in range(5):        # 0, 1, 2, 3, 4
    print(i)

for i in range(1, 6):     # 1, 2, 3, 4, 5
    print(i)

for i in range(0, 10, 2): # 0, 2, 4, 6, 8
    print(i)
```
`range(start, stop)` da `stop` **kirmaydi**. `range(n)` — `0` dan `n-1` gacha.

**for + list: yig'indi / sanash**
```python
sonlar = [2, 5, 8]
yigindi = 0
for s in sonlar:
    yigindi = yigindi + s
print(yigindi)  # 15
```

**while: shart rost ekan**
`while` shart `True` bo'lganicha takrorlaydi:
```python
n = 1
while n <= 5:
    print(n)
    n = n + 1
```
Diqqat: shartni o'zgartiruvchi qadam (`n = n + 1`) bo'lmasa, tsikl **cheksiz** davom etadi.

**break va continue (qisqa)**
```python
for i in range(10):
    if i == 3:
        continue   # shu qadamni o'tkazib yuboradi
    if i == 7:
        break      # tsiklni to'liq to'xtatadi
    print(i)
```
- `continue` — joriy qadamni tashlab, keyingisiga o'tadi
- `break` — tsiklni butunlay to'xtatadi

**for yoki while?**
| Holat | Tanlov |
|---|---|
| Ro'yxat / `range` bo'ylab aniq marta | `for` |
| "Shart rost ekan" (necha marta noma'lum) | `while` |
| Foydalanuvchi to'g'ri kiritguncha | odatda `while` |

**input() bilan while**
```python
javob = ""
while javob != "ha":
    javob = input("Davom etamizmi? (ha/yo'q): ")
print("Yaxshi")
```

**Eslatma:** `for` va `while` bloklarida ham indent muhim. `else` tsikl bilan ham bor, lekin bu mavzuda asosiy e'tibor `for`, `range`, `while`, `break`/`continue` ga.

## Asosiy tushunchalar
- **Tsikl (loop)**: bir xil ishni qayta-qayta bajarish
- **`for`**: ketma-ketlik (list, tuple, `range`, ...) bo'ylab aylanadi
- **`range(start, stop, step)`**: sonlar ketma-ketligi (`stop` kirmaydi)
- **`while`**: shart rost ekan takrorlaydi
- **`break`**: tsiklni to'xtatadi
- **`continue`**: joriy qadamni o'tkazib yuboradi
- **Cheksiz tsikl**: shart hech qachon yolg'on bo'lmasa (ehtiyot bo'ling)

## Kod namunalari

```python
# 1) for + list
ismlar = ["Ali", "Vali", "Sami"]
for ism in ismlar:
    print(f"Salom, {ism}!")
```

```python
# 2) for + range
for i in range(1, 6):
    print(i * i)
```

```python
# 3) while: hisoblash
son = int(input())
yigindi = 0
i = 1
while i <= son:
    yigindi = yigindi + i
    i = i + 1
print(yigindi)
```

```python
# 4) break
while True:
    x = input()
    if x == "stop":
        break
    print(x)
```

## Tez-tez uchraydigan xatolar
- **`:` ni unutish:** `for x in royxat` oxirida ikki nuqta kerak.
- **Indent yo'q:** tsikl tanasi ichkariga surilmasa `IndentationError`.
- **`range` da stop kiritish:** `range(5)` → 0..4, 1..5 emas.
- **while da qadam yo'q:** `n` o'zgarmasa cheksiz tsikl.
- **`=` va `==` chalkashligi:** `while javob = "ha"` xato; `==` kerak.
- **for ichida listni o'zgartirish:** boshlang'ichda yangi list yig'ing yoki `append` ni diqqat bilan ishlating.

## Resurslar
- [W3Schools: Python For Loops](https://www.w3schools.com/python/python_for_loops.asp): `for` va `range`
- [W3Schools: Python While Loops](https://www.w3schools.com/python/python_while_loops.asp): `while`, `break`, `continue`
- [Python docs: for statements](https://docs.python.org/3/tutorial/controlflow.html#for-statements): rasmiy qo'llanma
- [Real Python: Python for Loops](https://realpython.com/python-for-loop/): chuqurroq tushuntirish

## Topshiriqlar

### Topshiriq 12.1: Ro'yxatni chiqar
- **Turi:** kod
- **Qiyinlik:** oson
- **Shart:** `mevalar = ["olma", "anor", "banan"]` berilgan. `for` yordamida har bir meva nomini alohida qatorda chiqaring.
- **Maslahat:** `for meva in mevalar:` va `print(meva)`.
- **Kutilgan natija:**
```
olma
anor
banan
```

### Topshiriq 12.2: 1 dan N gacha
- **Turi:** kod
- **Qiyinlik:** oson
- **Shart:** Foydalanuvchidan butun son `n` so'rang. `for` va `range` yordamida 1 dan `n` gacha (n ham kiradi) sonlarni chiqaring.
- **Maslahat:** `range(1, n + 1)`.
- **Kutilgan natija:** (`5` kiritilsa)
```
1
2
3
4
5
```

### Topshiriq 12.3: Juft sonlar
- **Turi:** kod
- **Qiyinlik:** oson
- **Shart:** `for` va `range` bilan 2 dan 10 gacha juft sonlarni chiqaring (2, 4, 6, 8, 10).
- **Maslahat:** `range(2, 11, 2)` yoki `if i % 2 == 0`.
- **Kutilgan natija:**
```
2
4
6
8
10
```

### Topshiriq 12.4: Yig'indi
- **Turi:** kod
- **Qiyinlik:** o'rta
- **Shart:** `sonlar = [3, 7, 2, 8]` berilgan. `for` bilan yig'indini hisoblab chiqaring.
- **Maslahat:** `yigindi = 0`, keyin har bir elementni qo'shing.
- **Kutilgan natija:**
```
20
```

### Topshiriq 12.5: while bilan sanash
- **Turi:** kod
- **Qiyinlik:** o'rta
- **Shart:** Foydalanuvchidan butun son `n` so'rang. `while` yordamida `n` dan 1 gacha (pasayib) sonlarni chiqaring.
- **Maslahat:** `while n >= 1:`, ichida `print(n)` va `n = n - 1`.
- **Kutilgan natija:** (`4` kiritilsa)
```
4
3
2
1
```

### Topshiriq 12.6: stop gacha
- **Turi:** kod
- **Qiyinlik:** o'rta
- **Shart:** Foydalanuvchidan matn so'rang (`input`). Agar matn `stop` bo'lsa, tsiklni to'xtating. Aks holda matnni chiqarib, yana so'rang. `while True` va `break` ishlating.
- **Maslahat:** `if x == "stop": break`.
- **Kutilgan natija:** (`salom`, `dunyo`, `stop` kiritilsa)
```
salom
dunyo
```

### Topshiriq 12.7: Xatoni top
- **Turi:** xato qidirish
- **Qiyinlik:** o'rta
- **Shart:** Quyidagi kodda xatolar bor. Toping va tuzating (natija: 1 2 3 4 5, har biri alohida qatorda):
```python
i = 1
while i <= 5
print(i)
i = i + 1
```
- **Maslahat:** `:` va indentatsiya; `i` ni oshirish `while` ichida bo'lishi kerak.
- **Kutilgan natija:**
```python
i = 1
while i <= 5:
    print(i)
    i = i + 1
```

### Topshiriq 12.8: Mini loyiha: "Baholar o'rtachasi"
- **Turi:** loyiha
- **Qiyinlik:** qiyin
- **Shart:** Foydalanuvchidan nechta baho kiritishini so'rang (`n`, butun son). Keyin `n` marta baho so'rang (`for` + `input`). Barcha baholar yig'indisidan o'rtachani hisoblang va chiqaring. Agar `n <= 0` bo'lsa, `Noto'g'ri` deb yozing va boshqa hech narsa so'ramang.
- **Maslahat:** avval `if n <= 0`, aks holda `for _ in range(n):`; o'rtacha = yig'indi / n.
- **Kutilgan natija:** (`3`, keyin `5`, `4`, `5` kiritilsa)
```
4.666666666666667
```
(`0` kiritilsa)
```
Noto'g'ri
```

---

# 13-mavzu: def (funksiyalar)

`slug: def-funksiyalar`

## Qisqacha mazmun
Takrorlanadigan kodni `def` bilan funksiyaga ajratishni o'rganamiz: parametrlar, `return`, chaqirish va oddiy misollar.

## Qo'shimcha tushuntirish

**Nima uchun funksiya kerak?**
Bir xil kodni bir necha joyda yozish o'rniga uni **bir marta** yozib, kerak joyda **chaqiramiz**. Masalan, salomlashish, yig'indi hisoblash, bahoni tekshirish — bular funksiya bo'lishi mumkin.

**Eng oddiy funksiya**
```python
def salom():
    print("Salom!")

salom()   # chaqirish
salom()
```
`def` — funksiya e'lon qilish. Nomdan keyin `()` va `:`. Ichidagi kod **indent** bilan yoziladi. Funksiya o'zi ishlamaydi — uni `nom()` bilan chaqirish kerak.

**Parametrlar (kirish qiymatlari)**
```python
def salomlash(ism):
    print(f"Salom, {ism}!")

salomlash("Ali")
salomlash("Dilnoza")
```
`ism` — parametr. Chaqirganda berilgan qiymat (`"Ali"`) **argument** deyiladi.

**Bir nechta parametr**
```python
def yigindi(a, b):
    print(a + b)

yigindi(3, 5)   # 8
```

**return: natijani qaytarish**
`print` faqat ekranga chiqaradi. `return` qiymatni **qaytaradi** — uni o'zgaruvchiga saqlash yoki boshqa joyda ishlatish mumkin:
```python
def yigindi(a, b):
    return a + b

natija = yigindi(3, 5)
print(natija)        # 8
print(yigindi(10, 2) * 2)  # 24
```
`return` dan keyin funksiya to'xtaydi.

**Default (standart) qiymat**
```python
def salomlash(ism="mehmon"):
    print(f"Salom, {ism}!")

salomlash()         # Salom, mehmon!
salomlash("Ali")    # Salom, Ali!
```

**Funksiya ichida if / for**
```python
def juftmi(n):
    if n % 2 == 0:
        return "Juft"
    else:
        return "Toq"

print(juftmi(8))
```

```python
def royxat_yigindisi(sonlar):
    s = 0
    for x in sonlar:
        s = s + x
    return s

print(royxat_yigindisi([1, 2, 3]))  # 6
```

**Nomlash**
Funksiya nomi ham o'zgaruvchi kabi: `snake_case`, ma'noli (`hisobla_yosh`, `tekshir_parol`). Python ning maxsus so'zlari (`print`, `if`, `def`) nom bo'la olmaydi.

**Eslatma:** bu mavzuda asosiy e'tibor `def`, parametr, `return` va chaqirishga. `*args`, `**kwargs`, lambda keyingi darajada.

## Asosiy tushunchalar
- **`def`**: funksiya e'lon qilish
- **Funksiya**: qayta ishlatiladigan kod bloki
- **Parametr**: funksiya qavsida e'lon qilingan o'zgaruvchi
- **Argument**: chaqirishda berilgan qiymat
- **`return`**: natijani qaytaradi va funksiyani to'xtatadi
- **Chaqirish (`nom()`)**: funksiyani ishga tushirish
- **Default qiymat**: argument berilmasa ishlatiladigan qiymat

## Kod namunalari

```python
# 1) Oddiy funksiya
def xayr():
    print("Xayr!")

xayr()
```

```python
# 2) parametr + return
def kvadrat(n):
    return n * n

print(kvadrat(5))
```

```python
# 3) input bilan
def yosh_hisobla(tugilgan_yil, hozirgi_yil=2026):
    return hozirgi_yil - tugilgan_yil

yil = int(input())
print(yosh_hisobla(yil))
```

```python
# 4) for + funksiya
def eng_katta(sonlar):
    m = sonlar[0]
    for x in sonlar:
        if x > m:
            m = x
    return m

print(eng_katta([3, 9, 2, 7]))
```

## Tez-tez uchraydigan xatolar
- **Chaqirmaslik:** `def salom():` yozib, `salom()` ni unutish — hech narsa chiqmaydi.
- **`:` ni unutish:** `def salom()` oxirida ikki nuqta kerak.
- **Indent yo'q:** funksiya tanasi ichkariga surilmasa xato.
- **`return` o'rniga faqat `print`:** keyin qiymatni ishlatib bo'lmaydi.
- **Argument soni noto'g'ri:** `def f(a, b)` ni `f(1)` bilan chaqirish — `TypeError`.
- **Funksiyani e'londan oldin chaqirish:** avval `def`, keyin chaqirish (odatda).

## Resurslar
- [W3Schools: Python Functions](https://www.w3schools.com/python/python_functions.asp): `def`, parametr, `return`
- [Python docs: Defining Functions](https://docs.python.org/3/tutorial/controlflow.html#defining-functions): rasmiy qo'llanma
- [Real Python: Defining Your Own Python Function](https://realpython.com/defining-your-own-python-function/): chuqurroq tushuntirish
- [Programiz: Python Functions](https://www.programiz.com/python-programming/function): boshlang'ich misollar

## Topshiriqlar

### Topshiriq 13.1: Salom funksiyasi
- **Turi:** kod
- **Qiyinlik:** oson
- **Shart:** `salom` nomli funksiya yozing. U hech narsa qabul qilmasin va ekranga `Salom, Python!` chiqarsin. Funksiyani bir marta chaqiring.
- **Maslahat:** `def salom():` va ichida `print(...)`, oxirida `salom()`.
- **Kutilgan natija:**
```
Salom, Python!
```

### Topshiriq 13.2: Ism bilan salomlash
- **Turi:** kod
- **Qiyinlik:** oson
- **Shart:** `salomlash(ism)` funksiyasini yozing. U `Salom, [ism]!` chiqarsin. Foydalanuvchidan ism so'rab (`input`), funksiyaga bering.
- **Maslahat:** `ism = input()` keyin `salomlash(ism)`.
- **Kutilgan natija:** (`Ali` kiritilsa)
```
Salom, Ali!
```

### Topshiriq 13.3: Yig'indi funksiyasi
- **Turi:** kod
- **Qiyinlik:** oson
- **Shart:** `yigindi(a, b)` funksiyasi ikki sonning yig'indisini **`return`** qilsin. Foydalanuvchidan ikkita butun son so'rang, funksiyani chaqirib natijani `print` qiling.
- **Maslahat:** `return a + b`; `print(yigindi(x, y))`.
- **Kutilgan natija:** (`3` va `7` kiritilsa)
```
10
```

### Topshiriq 13.4: Juft-toq funksiyasi
- **Turi:** kod
- **Qiyinlik:** o'rta
- **Shart:** `tekshir(n)` funksiyasi son juft bo'lsa `"Juft"`, toq bo'lsa `"Toq"` qaytarsin (`return`). Foydalanuvchidan son so'rab, natijani chiqaring.
- **Maslahat:** `n % 2 == 0` va `if/else` + `return`.
- **Kutilgan natija:** (`8`) `Juft`; (`5`) `Toq`.

### Topshiriq 13.5: Kvadratlar
- **Turi:** kod
- **Qiyinlik:** o'rta
- **Shart:** `kvadrat(n)` funksiyasi `n * n` ni qaytarsin. Keyin `for` va `range(1, 6)` yordamida 1 dan 5 gacha har bir sonning kvadratini chiqaring (har biri alohida qator).
- **Maslahat:** `for i in range(1, 6): print(kvadrat(i))`.
- **Kutilgan natija:**
```
1
4
9
16
25
```

### Topshiriq 13.6: Ro'yxat yig'indisi
- **Turi:** kod
- **Qiyinlik:** o'rta
- **Shart:** `yig(sonlar)` funksiyasi list ichidagi sonlar yig'indisini `return` qilsin. `sonlar = [4, 1, 7, 3]` uchun funksiyani chaqirib natijani chiqaring.
- **Maslahat:** `for` bilan yig'ing yoki `sum(sonlar)` (agar bilasangiz); asosiysi `def` va `return`.
- **Kutilgan natija:**
```
15
```

### Topshiriq 13.7: Xatoni top
- **Turi:** xato qidirish
- **Qiyinlik:** o'rta
- **Shart:** Quyidagi kodda xatolar bor. Toping va tuzating (natija: `12`):
```python
def kopaytir(a, b)
    return a * b
print(kopaytir(3, 4)
```
- **Maslahat:** `:` va yopilmagan qavsni tekshiring.
- **Kutilgan natija:**
```python
def kopaytir(a, b):
    return a * b
print(kopaytir(3, 4))
```

### Topshiriq 13.8: Mini loyiha: "Kalkulyator funksiyalari"
- **Turi:** loyiha
- **Qiyinlik:** qiyin
- **Shart:** To'rtta funksiya yozing: `qoshing(a, b)`, `ayir(a, b)`, `kopaytir(a, b)`, `bol(a, b)` — har biri mos amal natijasini `return` qilsin. Foydalanuvchidan ikkita son (`float` bo'lishi mumkin) va amal belgisini (`+`, `-`, `*`, `/`) so'rang. Mos funksiyani chaqirib natijani chiqaring. Agar belgi noma'lum bo'lsa, `Noto'g'ri amal` chiqaring. Bo'lishda `b == 0` bo'lsa `Nolga bo'lib bo'lmaydi` chiqaring (funksiyani chaqirmang yoki ichida tekshiring).
- **Maslahat:** `if amal == "+": ... elif ...`; avval `a` va `b` ni `float(input())` bilan oling.
- **Kutilgan natija:** (`10`, `2`, `*` kiritilsa)
```
20.0
```
(`/` va `b=0` bo'lsa)
```
Nolga bo'lib bo'lmaydi
```

---

# Qo'shimcha: umumiy takrorlash topshiriqlari (1–13-mavzular)

`slug: umumiy-takrorlash`

Bu bo'lim alohida sahifa bo'lib, barcha mavzular bo'yicha bilimni mustahkamlaydi.

### Takrorlash 1: Mavzularni bog'la
- **Turi:** nazariy
- **Qiyinlik:** o'rta
- **Shart:** Quyidagi tushunchalarni mos mavzuga joylang: algoritm, API, interpretator, f-string, bool, request/response, `type()`, `input()`, snake_case, ma'lumotlar bazasi, `if/elif/else`, `and/or/not`, `list`, `append`, indeks, `tuple`, immutable, unpacking, `set`, `add`, `discard`, noyoblik, `dict`, kalit, `get`, `for`, `while`, `range`, `break`, `continue`, `def`, parametr, `return`, argument.
- **Kutilgan natija:** Har bir tushuncha tegishli mavzu (1–13) ostida joylashgan; javob jadvali berilmagan.

### Takrorlash 2: Yagona dastur
- **Turi:** loyiha
- **Qiyinlik:** qiyin
- **Shart:** Foydalanuvchidan ismini, yoshini va oylik maoshini (so'mda, butun son) so'rang. Dastur quyidagilarni chiqarsin: ism bilan salomlashuv, yilda necha so'm ishlashi (12 oy), 5 yildan keyingi yoshi, va "Yoshi 18 dan katta: True/False" ko'rinishida bool natija.
- **Maslahat:** Kirish → qayta ishlash → chiqish tartibida yozing. Har bir `input()` ni mos turga aylantiring.
- **Kutilgan natija:** (Ali, 17, 3000000 kiritilsa)
```
Salom, Ali!
Yillik daromad: 36000000 so'm
5 yildan keyin yoshingiz: 22
Yoshi 18 dan katta: False
```
