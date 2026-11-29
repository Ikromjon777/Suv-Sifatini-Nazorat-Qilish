
# ESP32 Asosida Suv Sifatini Monitoring Qilish Tizimi

## Loyiha haqida

Ushbu loyiha ESP32 mikrokontrolleri asosida suv sifatini monitoring qilish tizimini ishlab chiqishga qaratilgan. Tizim suvning muhim fizik-kimyoviy ko'rsatkichlarini uchta sensor yordamida o'lchash va monitoring qilish imkonini beradi.

Qurilmada TDS sensori, DS18B20 harorat sensori va turbidity (loyqalik) sensori qo'llaniladi. Sensorlardan olingan ma'lumotlar ESP32 mikrokontrolleri tomonidan qayta ishlanadi va OLED displeyda namoyish etiladi.

## Loyihaning maqsadi

Suv sifatining asosiy ko'rsatkichlarini real vaqt rejimida o'lchash, sensorlardan olingan ma'lumotlarni qayta ishlash va foydalanuvchiga qulay shaklda taqdim etuvchi elektron monitoring tizimini yaratish.

## Loyihaning vazifalari

- ESP32 mikrokontrolleri asosida monitoring qurilmasini yaratish.
- Suvdagi erigan moddalar miqdorini TDS sensori orqali o'lchash.
- Suv haroratini DS18B20 sensori yordamida aniqlash.
- Suv loyqaligini turbidity sensori orqali o'rganish.
- Sensorlardan olingan ma'lumotlarni qayta ishlash.
- O'lchov natijalarini OLED displeyda ko'rsatish.
- Qurilmaning ishlashini tajribalar orqali tekshirish va natijalarni tahlil qilish.

## Qurilmaning asosiy komponentlari

| Komponent | Vazifasi |
|---|---|
| ESP32 | Sensor ma'lumotlarini qabul qilish va qayta ishlash |
| TDS sensor | Suvdagi erigan moddalar miqdorini aniqlash |
| DS18B20 | Suv haroratini o'lchash |
| Turbidity sensor | Suv loyqaligini aniqlash |
| OLED SSD1306 | O'lchov natijalarini ko'rsatish |

## Monitoring qilinadigan parametrlar

- **TDS:** Total Dissolved Solids, ppm.
- **Temperature:** Suv harorati, °C.
- **Turbidity:** Suv loyqaligi, sensor signali va kalibrlash asosida NTU.

## Loyihaning ishlash prinsipi

Sensorlar suvning tegishli ko'rsatkichlarini o'lchaydi va elektr signallari orqali ESP32 mikrokontrolleriga uzatadi. ESP32 ushbu signallarni qayta ishlaydi, tegishli hisoblashlarni amalga oshiradi va olingan natijalarni OLED displeyda namoyish etadi.

## Loyiha holati

- [x] ESP32 mikrokontrollerini tanlash
- [x] TDS sensorini ulash
- [x] DS18B20 harorat sensorini ulash
- [x] OLED displeyni ulash
- [ ] Turbidity sensorini ulash va tekshirish
- [ ] Sensorlarni kalibrlash
- [ ] Tajriba natijalarini to'plash
- [ ] Natijalarni tahlil qilish

## Xulosa

Mazkur loyiha suv sifatini kuzatish uchun ESP32 mikrokontrolleri va uchta sensor asosida elektron monitoring tizimini yaratishga qaratilgan. Tizimning funksional imkoniyatlari sensorlar orqali ma'lumotlarni olish, qayta ishlash va displeyda ko'rsatishga asoslangan.
