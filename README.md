# goit-js-hw-04

Домашнє завдання з курсу GoIT «JS fundamentals»: три задачі на роботу з функціями, масивами, об'єктами та методами.

## Структура проєкту

```
├── index.html      # підключає всі скрипти завдань
└── js/
    ├── task-1.js   # Задача 1. Пакування товарів
    ├── task-2.js   # Задача 2. Розрахунок калорій
    └── task-3.js   # Задача 3. Профіль гравця
```

## Завдання

### Задача 1. Пакування товарів

`isEnoughCapacity(products, containerSize)` перевіряє, чи поміститься сумарна кількість товарів з об'єкта `products` у контейнер розміром `containerSize`. Повертає `true` або `false`.

### Задача 2. Розрахунок калорій

`calcAverageCalories(days)` обчислює середньодобову кількість калорій за масивом об'єктів `{ day, calories }`. Для порожнього масиву повертає `0`.

### Задача 3. Профіль гравця

Об'єкт `profile` з властивостями `username`, `playTime` та методами `changeUsername(newName)`, `updatePlayTime(hours)`, `getInfo()`.

## Запуск

Відкрий [index.html](index.html) у браузері та подивись результати у консолі розробника, або виконай кожен файл окремо через Node.js:

```bash
node js/task-1.js
node js/task-2.js
node js/task-3.js
```

## Форматування коду

Проєкт використовує [Prettier](https://prettier.io/) для форматування.

```bash
npm install
npm run format        # відформатувати всі файли
npm run format:check  # перевірити форматування без змін
```
