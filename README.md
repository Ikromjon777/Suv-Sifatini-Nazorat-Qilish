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

