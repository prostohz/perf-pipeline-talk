# Ускоряем интерфейс с кодинг-агентом

[Исходник Slidev](slides.md) · [Дизайн-система](DESIGN.md) · [Стили](style.css) · [PDF](build/deck.pdf)

## Запуск

Команды выполняются из корня репозитория на Node.js 24 LTS.

```sh
npm --prefix presentation ci
npm --prefix presentation run dev
```

## Экспорт

Для PDF один раз установите Chromium.

```sh
npm --prefix presentation exec -- playwright install chromium
npm --prefix presentation run pdf
```

Команда `npm --prefix presentation run build` собирает веб-версию в `presentation/dist/`.
