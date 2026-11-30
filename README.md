# 🩺 Щоденник тиску / Blood Pressure Diary

Простий, теплий щоденник артеріального тиску для батьків і бабусь з дідусями. Один файл, без реклами, працює на планшеті й телефоні.

A simple, friendly blood-pressure diary for parents and grandparents. Single-page web app, no ads, works on tablet and phone.

## Можливості / Features
- 🎤 голосовий ввід: «сто тридцять на вісімдесят, пульс сімдесят» — заповнює всі поля
- 💊 ліки, самопочуття, настрій, їжа
- 📈 графіки, календар, таблиця для лікаря (друк / PDF)
- 🇺🇦 / 🇷🇺 інтерфейс, звернення до людини (мама, тато, бабуся…)
- 📲 встановлюється як додаток (PWA), працює офлайн
- 🔐 необов'язковий вхід по пошті із синхронізацією між пристроями (Netlify Identity)

## Запуск / Deploy (Netlify)
1. Завантажте цю папку на GitHub, у Netlify оберіть **Add new site → Import from Git**.
2. Для входу по пошті: **Site configuration → Identity → Enable Identity**.
3. Готово: дані зберігаються в браузері, а після входу синхронізуються (`netlify/functions/sync.mjs`, Netlify Blobs).

Без Netlify (наприклад GitHub Pages) щоденник працює, але без входу й синхронізації.

## ⚠️ Застереження
Це не медичний виріб і не замінює лікаря. Дані — лише для особистого обліку. Про лікування й дози питайте лікаря.

## Автор
[@ZhannaProduct](https://www.linkedin.com/in/zhannaproduct/)

## Ліцензія
MIT — див. `LICENSE`.
