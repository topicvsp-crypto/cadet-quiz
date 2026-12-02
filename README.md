# Cadet Quiz (GitHub + Vercel + Supabase)

Вебдодаток квіз-тестування курсантів із групуванням за темами/заняттями, таймером, автозбереженням чернетки у `localStorage`, розбором помилок та збереженням результатів у Supabase (`public.quiz_results`).

## Структура проєкту
- `index.html` — точка входу Vite
- `vite.config.js` — конфігурація збірки
- `package.json` — залежності (`react`, `react-dom`, `@supabase/supabase-js`, `vite`)
- `supabase_schema.sql` — SQL-скрипт створення/перевірки таблиць `tests`, `questions`, `quiz_results` та RLS-політик
- `src/main.jsx` — монтування React-додатку
- `src/styles.css` — стилі інтерфейсу
- `src/supabaseClient.js` — ініціалізація клієнта Supabase через змінні середовища `VITE_*`
- `src/App.jsx` — логіка вибору тесту, проходження, таймера, збереження результатів і вкладки «Результати»

## Змінні середовища (Vercel / `.env`)
- `VITE_SUPABASE_URL` — URL вашого проєкту Supabase
- `VITE_SUPABASE_ANON_KEY` — публічний `anon` ключ Supabase
