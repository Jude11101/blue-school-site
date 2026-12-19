# Сайт Blue School — как выложить

Папка целиком (index.html, assets, lesson) — это готовый сайт.

## 1. Заполни настройки (один раз, перед публикацией)
Открой `index.html` в Блокноте, найди в самом начале строку:
    window.SCHOOL = {leadUrl: "", telegram: "", email: "", legal: ""};
и впиши:
- leadUrl  — адрес сервера для заявок: https://ИМЯ-ПРИЛОЖЕНИЯ.herokuapp.com/lead
- telegram — ссылка на Telegram школы, например https://t.me/blueschool
- email    — почта школы
- legal    — реквизиты одной строкой (ФОП / название, адрес, номер), если уже есть
Пустые поля просто не показываются. Но без leadUrl форма заявки покажет ошибку.

В файле `lesson/index.html` найди строку `const WS_URL = ''` и впиши
    const WS_URL = 'wss://ИМЯ-ПРИЛОЖЕНИЯ.herokuapp.com'

## 2. Публикация на GitHub Pages
1. github.com → New repository → `blue-school-site` → Public → Create.
2. Add file → Upload files → перетащи СОДЕРЖИМОЕ папки (index.html, assets, lesson), не саму папку. Commit.
3. Settings → Pages → Source: Deploy from a branch → main / (root) → Save.
4. Через 1–2 минуты сайт откроется по адресу https://ТВОЙ-ЛОГИН.github.io/blue-school-site/
5. В настройках Heroku (Config Vars) в ALLOWED_ORIGINS впиши https://ТВОЙ-ЛОГИН.github.io
   (без слэша на конце, без /blue-school-site). Для своего домена потом добавишь его через запятую.

Ссылка на урок для ученика: .../lesson/index.html?role=student&session=ЛЮБОЕ-СЛОВО
Для учителя та же, но role=teacher и ТО ЖЕ слово в session. Слово лучше длинное и случайное, например bs-k7x93q.
