# IoT asosida ESP32 yordamida ichimlik suvi sifatini monitoring qilish tizimi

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
![Suv tarkibidagi ionlar va elektr o'tkazuvchanlik](images/photo2.jpg)
## Analog TDS sensori

Analog TDS sensori suv tarkibidagi umumiy erigan moddalar miqdorini (TDS) o'lchash uchun mo'ljallangan. U suv sifatini tekshirish, ichimlik suvi monitoringi va boshqa suv tahlili jarayonlarida qo'llaniladi. Sensor 3.3–5.5 V kuchlanish oralig'ida ishlashga mo'ljallangan bo'lib, analog chiqish signali orqali mikrokontroller bilan ma'lumot almashadi.
![Analog TDS sensori](images/photo3.jpg)
Sensor zondi suvga tushiriladi va suv tarkibidagi erigan moddalar bilan bog'liq elektr xususiyatlarini aniqlaydi. Elektron modul zond orqali olingan signalni analog kuchlanish ko'rinishida chiqaradi. ESP32 mikrokontrolleri ushbu signalni qabul qilib, qayta ishlaydi va TDS qiymatini ppm (parts per million) birlikda hisoblaydi.

TDS sensorining zondi suv bilan bevosita kontaktda ishlaydi. O'lchash vaqtida elektron modul suvdan tashqarida saqlanishi kerak.
![TDS sensorining elektron moduli](images/photo4.jpg)
Sensor orqali olingan analog signal ESP32 ning analog kirishi orqali qabul qilinadi. Mikrokontroller ushbu signalni qayta ishlash orqali suvning TDS qiymatini aniqlaydi. O'lchov natijasi OLED displeyda ppm birlikda namoyish etiladi.

### Specifications

- Input Voltage: 3.3–5.5 V (sensor modulining ishlab chiqaruvchi ko'rsatmasiga muvofiq)
- Analog Output: Analog signal
- TDS Measurement Unit: ppm
- Microcontroller: ESP32
- Measurement Method: Analog signal asosida o'lchash
- Probe: Suvga tushiriladigan zond

