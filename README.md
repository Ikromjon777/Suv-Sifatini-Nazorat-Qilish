# IoT asosida ESP32 yordamida ichimlik suvi sifatini monitoring qilish tizimi
<p align="center">
  <img src="images/q1.jpg" width="600">
</p>

## Loyiha haqida umumiy ma'lumot

  Ushbu loyihada ESP32 Wi-Fi mikrokontrolleri, TDS sensori, DS18B20 harorat sensori va Turbidity (loyqalik) sensori yordamida suv sifatini monitoring qilish tizimi ishlab chiqiladi. Mazkur tizim suv sifatini baholashda muhim bo'lgan fizik-kimyoviy ko'rsatkichlarni kuzatish, o'lchash va tahlil qilish uchun mo'ljallangan.

  Tizim suvdagi erigan moddalar miqdorini (TDS), suv haroratini hamda uning loyqalik darajasini aniqlash imkonini beradi. Sensorlardan olingan ma'lumotlar ESP32 mikrokontrolleri tomonidan qabul qilinadi va qayta ishlanadi. O'lchash natijalari OLED displeyda namoyish etiladi.

  Ushbu qurilma suv sifatining asosiy parametrlarini kuzatish orqali monitoring jarayonini avtomatlashtirishga yordam beradi. TDS, harorat va loyqalik ko'rsatkichlarini birgalikda kuzatish suvning fizik-kimyoviy holati haqida dastlabki ma'lumot olish imkonini beradi.

  Loyihada TDS sensori orqali suvdagi umumiy erigan moddalar miqdori aniqlanadi, DS18B20 suv haroratini o'lchaydi va Turbidity sensori suvning loyqalik holatini aniqlash uchun ishlatiladi. Olingan ma'lumotlar qurilmaning OLED displeyida foydalanuvchiga qulay tarzda ko'rsatiladi.
## Kerakli komponentlar

IoT asosida ESP32 yordamida suv sifatini monitoring qilish tizimini yaratish uchun quyidagi elektron komponentlar va qurilmalar talab etiladi. Ushbu komponentlar sensorlardan ma'lumotlarni olish, qayta ishlash va o'lchov natijalarini ko'rsatish uchun foydalaniladi.

| № | Komponent nomi | Soni |
|---|---|---|
| 1 | ESP32 mikrokontrolleri | 1 |
| 2 | TDS sensori | 1 |
| 3 | DS18B20 suv harorati sensori | 1 |
| 4 | Turbidity (loyqalik) sensori | 1 |
| 5 | OLED SSD1306 displey (I2C) | 1 |
| 6 | Rezistorlar (10 kΩ, 10 kΩ va 20 kΩ) | 3 |
| 7 | Ulash simlari (jumper wires) | 15 |
| 8 | Breadboard | 1 |
## Suvning elektr o'tkazuvchanligi (EC) nima?

Suvning elektr o'tkazuvchanligi (EC — Electrical Conductivity) — suvning elektr tokini o'tkazish qobiliyatini ifodalovchi ko'rsatkich. Suvda erigan tuzlar va boshqa moddalar ionlarga ajraladi. Ushbu ionlar elektr tokini o'tkazadi, shu sababli suvning elektr o'tkazuvchanligi undagi ionlar miqdoriga bog'liq. Suv tarkibida erigan ionlar miqdori ortishi bilan, odatda, elektr o'tkazuvchanlik ham ortadi. Distillangan suvda ionlar miqdori kam bo'lgani uchun elektr o'tkazuvchanlik past, tuzli suvda esa yuqori bo'ladi.

TDS (Total Dissolved Solids) suvda erigan umumiy moddalar miqdorini bildiradi. TDS va EC o'zaro bog'liq ko'rsatkichlar bo'lib, TDS qiymatidan foydalanib EC ni taxminiy hisoblash mumkin.
<p align="center">
  <img src="images/photo2.jpg" width="400">
</p>

## Analog TDS sensori
Analog TDS sensori suv tarkibidagi umumiy erigan moddalar miqdorini (TDS) o'lchash uchun mo'ljallangan. Ushbu sensor ichimlik suvi, gidroponika va boshqa suv sifatini tekshirish sohalarida qo'llanilishi mumkin. Sensor 3.3 ~ 5.5V kuchlanish kirishini qo'llab-quvvatlaydi va 0 ~ 2.3V analog chiqish kuchlanishiga ega bo'lib, uni 5V yoki 3.3V boshqaruv tizimlari va mikrokontrollerlar bilan ishlatish imkonini beradi.
<p align="center">
  <img src="images/photo3.jpg" width="400">
</p>
Sensorning signal hosil qilish manbai AC signal bo'lib, u zondning polarizatsiyasini samarali ravishda oldini olish va zondning ishlash muddatini uzaytirishga yordam beradi. Shu bilan birga, chiqish signalining barqarorligini oshiradi. TDS sensorining zondi suv o'tkazmaydigan bo'lib, uzoq muddatli o'lchash uchun suvga tushirilishi mumkin.
<p align="center">
  <img src="images/photo4.jpg" width="400">
</p>
Sensorning TDS o'lchash diapazoni 0 ~ 1000 ppm bo'lib, o'lchash aniqligi 25 °C haroratda ±10% F.S. ni tashkil etadi. Sensor zondidan 55 °C dan yuqori haroratdagi suvda foydalanish tavsiya etilmaydi.

### Texnik xususiyatlari 

- Kirish kuchlanishi: 3.3 ~ 5.5V
- Chiqish kuchlanishi: 0 ~ 2.3V
- Ishlash toki: 3 ~ 6mA
- TDS o'lchash diapazoni: 0 ~ 1000ppm
- TDS o'lchash aniqligi: ±10% F.S. (25 °C)
- Suv o'tkazmaydigan sensor zondi

## DS18B20 suv o'tkazmaydigan harorat sensori
DS18B20 sensori haroratni o'lchash uchun mo'ljallangan, suv o'tkazmaydigan va oldindan simlar bilan ulangan sensor versiyasidir. U uzoqroq masofadagi yoki nam muhitdagi haroratni o'lchashda foydalaniladi. Sensor haroratni −55°C dan +125°C gacha o'lchashi mumkin. Sensor kabeli PVC qoplama bilan himoyalangan.

DS18B20 — 1-Wire raqamli harorat sensori bo'lib, o'lchash diapazonining katta qismida ±0.5°C aniqlikni ta'minlaydi. U mikrokontrollerlar bilan bitta raqamli pin orqali ishlash imkoniyatiga ega.
<p align="center">
  <img src="images/photo5.jpg" width="400">
</p>
DS18B20 sensoridan foydalanish uchun Dallas Temperature Sensor Library va One-Wire Library kutubxonalari talab qilinadi. Sensorning DATA liniyasini barqaror ishlatish uchun 4.7 kΩ rezistor DATA va VCC liniyalari orasida pull-up rezistor sifatida ulanadi.

## Turbidity (loyqalilik) sensori
Turbidity sensori suv tarkibidagi muallaq zarrachalar miqdoriga bog'liq loyqalilikni optik usulda aniqlash uchun mo'ljallangan. Sensor yorug'likning suv orqali o'tishi va tarqalishidagi o'zgarishlarni aniqlash prinsipi asosida ishlaydi. Suv tarkibidagi zarrachalar yorug'likning o'tishiga ta'sir qiladi, natijada sensorning analog chiqishida kuchlanish o'zgarishi yuzaga keladi. Ushbu o'zgarishlar suvning loyqalilik darajasini baholashda foydalaniladi.
<p align="center">
  <img src="images/photo6.jpg" width="400">
</p>
Sensor 5 V kuchlanish bilan ishlaydi va maksimal 40 mA tok iste'mol qiladi. Uning analog chiqish kuchlanishi 0–4.5 V diapazonida o'zgarishi mumkin. Sensor yorug'likning suv tarkibidagi zarrachalar tomonidan tarqalishi va yutilishi bilan bog'liq o'zgarishlarni elektr signaliga aylantiradi. Sensorning javob berish vaqti 500 ms dan kam bo'lib, o'lchash jarayonida suv loyqaliligining o'zgarishini kuzatish imkonini beradi.
<p align="center">
  <img src="images/photo7.jpg" width="400">
</p>
Sensor analog (AO) va raqamli (DO) signal chiqishlariga ega. Loyihamizda suv loyqaliligini kuzatish uchun analog AO chiqishidan foydalaniladi. Sensorning analog signalidan olingan kuchlanish ESP32 mikrokontrollerining analog kirishiga uzatiladi. Sensor chiqish kuchlanishi 4.5 V gacha yetishi mumkinligi sababli, ESP32 analog kirishiga uzatiladigan kuchlanishni mikrokontrollerning ruxsat etilgan darajasiga moslashtirish uchun kuchlanishni pasaytiruvchi rezistorlar zanjiridan foydalaniladi.


Sensor 5°C dan 90°C gacha bo'lgan harorat oralig'ida ishlashga mo'ljallangan. Analog signal ESP32 tomonidan raqamli qiymatga aylantiriladi va dasturiy qayta ishlash orqali suv loyqaliligining o'zgarishi aniqlanadi. Loyqalilik NTU (Nephelometric Turbidity Units) birligida ifodalanishi mumkin. Sensor kuchlanishi va NTU qiymati o'rtasidagi aniq bog'liqlikni aniqlash uchun kalibrlash talab etiladi.

## Qurilmani ulash sxemasi: ESP32 asosida IoT suv sifatini monitoring qilish tizimi
Endi TDS sensori, DS18B20 harorat sensori va Turbidity (loyqalilik) sensorini ESP32 mikrokontrolleriga ulash jarayonini ko'rib chiqamiz. Loyihamizda ushbu uchta sensor suvning fizik-kimyoviy ko'rsatkichlarini kuzatish uchun ishlatiladi.

Harorat sensoridan foydalanishimizning asosiy sababi shundaki, suv harorati TDS orqali hisoblanadigan elektr o'tkazuvchanlik (EC) ko'rsatkichiga ta'sir qiladi. Haroratning oshishi yoki pasayishi suvning elektr o'tkazuvchanligi qiymatini o'zgartiradi. Shu sababli, DS18B20 sensori yordamida suv harorati o'lchanadi va TDS/EC ko'rsatkichlarini harorat ta'sirini hisobga olgan holda tahlil qilish imkoniyati yaratiladi.

Bundan tashqari, Turbidity sensori suvning loyqalilik darajasidagi o'zgarishlarni aniqlaydi. Uchta sensor orqali olingan ma'lumotlar ESP32 tomonidan qayta ishlanadi va monitoring tizimida foydalaniladi.

Quyida loyihamiz uchun sensorlarni ESP32 mikrokontrolleriga ulash sxemasi keltirilgan.
<p align="center">
  <img src="images/photo8.jpg" width="400">
</p>

TDS sensori, DS18B20 harorat sensori va Turbidity (loyqalilik) sensorini ESP32 mikrokontrolleriga ulash uchun sensorlarning quvvat, signal va yer (GND) liniyalari tegishli pinlarga ulanadi. TDS va Turbidity sensorlarining VCC hamda GND pinlari quvvat manbai va GND liniyalariga, analog signal chiqishlari (AO) esa ESP32 ning analog kirish pinlariga ulanadi. Loyihamizda TDS sensorining analog chiqishi GPIO34 (ADC) piniga, Turbidity sensorining analog chiqishi esa GPIO35 (ADC) piniga ulanadi.

DS18B20 harorat sensorining DATA chiqishi ESP32 ning GPIO4 piniga ulanadi. Sensorning DATA va 3.3V liniyalari orasiga 4.7 kΩ pull-up rezistor ulash signal uzatishning barqarorligini ta'minlash uchun tavsiya etiladi.

### Bizning qurilmamizdagi pinlar

| Sensor | ESP32 piniga ulanish |
|---|---|
| TDS Sensor AO | GPIO34 |
| DS18B20 DATA | GPIO4 |
| Turbidity AO | GPIO35 |
| Sensor VCC | Quvvat liniyasi |
| Sensor GND | GND |

Mening qurilmamda harorat sensori xona haroratini ko‘rsatadi. TDS sensori suvga tushirilmaganda EC qiymati 0 bo‘ladi. Bundan tashqari, Turbidity (loyqalik) sensori ham mavjud bo‘lib, u havoda turganida RAW qiymatini ko‘rsatadi. Ushbu ma’lumotlarni OLED displeyda ko‘rish mumkin.

<p align="center">
  <img src="images/q2.jpg" width="600">
</p>

Suvga botirilganda: Qurilmadagi 4 ta sensor — harorat, TDS, EC va Turbidity — suv haqidagi ma’lumotlarni ko‘rsatadi. Harorat sensori suv haroratini, TDS sensori suvdagi erigan moddalar miqdorini, EC suvning elektr o‘tkazuvchanligini, Turbidity sensori esa suvning loyqalik darajasini aniqlashga yordam beradi. Barcha o‘lchov natijalari ESP32 orqali qayta ishlanib, OLED displeyda aks ettiriladi.

<p align="center">
  <img src="images/q4.jpg" width="600">
</p>

Suvga tuz qo‘shilganda TDS va EC qiymatlarining o‘zgarishi: Suvga tuz qo‘shilishi natijasida undagi erigan ionlar miqdori ortadi. Shu sababli TDS sensori ko‘rsatkichi oshadi. EC (elektr o‘tkazuvchanlik) qiymati ham ortadi, chunki suv tarkibidagi ionlar elektr tokini yaxshiroq o‘tkazadi.

<p align="center">
  <img src="images/q5.jpg" width="600">
</p>

Loyqa suvga botirilganda: Turbidity sensori suvning loyqalik darajasiga qarab RAW qiymatini o‘zgartiradi. Tajriba davomida loyqa suvga botirilganda RAW qiymati kamaydi. Suv qanchalik loyqa bo‘lsa, sensor ko‘rsatkichi shunchalik past bo‘lishi kuzatildi. Olingan natijalar ESP32 orqali qayta ishlanib, OLED displeyda namoyish etildi.

<p align="center">
  <img src="images/q3.jpg" width="600">
</p>
