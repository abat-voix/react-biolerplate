# React App Template

Базовый шаблон React приложения с Vite, TypeScript и основными инструментами для разработки.

## Установка

```bash
npm install
```

## Доступные команды

- `npm run dev` - Запуск dev сервера (порт 3000)
- `npm run build` - Сборка для production
- `npm run preview` - Просмотр production сборки
- `npm run lint` - Проверка кода
- `npm run lint:fix` - Автоисправление кода
- `npm run check:types` - Проверка типов
- `npm run test` - Запуск тестов
- `npm run test:watch` - Запуск тестов в режиме watch
- `npm run storybook` - Запуск Storybook

## Структура проекта

```
src/
├── main.tsx          # Entry point
├── App.tsx           # Root компонент
├── App.css           # Стили приложения
├── index.css         # Глобальные стили
└── components/       # Компоненты (при необходимости)
```

## Используемые библиотеки

- **React 18** - UI фреймворк
- **Vite** - Build инструмент
- **TypeScript** - Типизация
- **React Router** - Маршрутизация
- **Zustand** - State management
- **React Hook Form** - Работа с формами
- **Framer Motion** - Анимации
- **Lucide React** - Иконки
- **Recharts** - Графики и диаграммы

## Dev Dependencies

- **Vitest** - Тестирование
- **Storybook** - Документация компонентов
- **ESLint** - Линтер кода
- **TypeScript** - Типизация

## Требования

- Node.js >= 20