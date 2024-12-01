# Архитектура приложения AdhanKivy

## Структура проекта в диаграмме

```mermaid
graph TD
    A[AdhanKivy] --> B[UI]
    A --> C[Core]
    B --> D[Windows]
    B --> E[Widgets]
    D --> F[Main Window]
    D --> G[Test Window]
    E --> H[Clock Widget]
    E --> I[Buttons Widget]
    C --> J[Prayer Times]
    C --> K[Settings]
```

## Описание компонентов

### UI
- **Windows**: Основные окна приложения
  - Главное окно
  - Тестовое окно
- **Widgets**: Переиспользуемые компоненты интерфейса
  - Виджет часов
  - Виджет кнопок

### Core
- **Prayer Times**: Логика расчета времен молитв
- **Settings**: Управление настройками приложения
