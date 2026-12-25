<div align="center">
<img src="docs/icon.png" width="160" alt="DashTube">

# DashTube

**Новый проект: YouTube в Android Auto на весь экран и рядом с картой**

Версия 1.0 · неофициальный, основан на [CarTube Auto](https://github.com/saneru12/cartube-auto) 2.9.6
</div>

DashTube теперь отдельный проект: со своим названием, иконками и пакетами `com.dashtube` и `com.dashtube.split`. Он состоит из двух приложений:

- **DashTube**: лента, поиск и видео на весь экран
- **DashTube Split**: плеер рядом с картой

> [!IMPORTANT]
> DashTube вырос из CarTube Auto и использует его код. CarTube Auto создал [saneru12](https://github.com/saneru12), это платное приложение с пробным периодом и закрытым кодом.
> Здесь можно скачать только DashTube Split, наш собственный плеер рядом с картой. APK DashTube с изменённым CarTube тут нет.
> Оригинал берите у [автора](https://github.com/saneru12/cartube-auto/releases). DashTube не связан ни с ним, ни с Google и YouTube.

> [!WARNING]
> Видео только для стоянки и пассажиров. В плеере рядом с картой изображение во время движения скрывается, звук продолжает играть.

## Скачать

**[DashTubeSplit-v1.0.apk](https://github.com/axotk1k1/dashtube/releases/download/v1.0/DashTubeSplit-v1.0.apk)** · Android 11 и новее

SHA-256: `faf19a79b216a863b828a7ae0b3ea1e0c5d8c413cd770971f45e5cc5a97c9cf6`

> [!NOTE]
> Сам по себе Split видео не открывает: его передаёт DashTube. С обычным CarTube Auto он не работает, там нет кнопки передачи.

> [!TIP]
> Скачивали Split до 25 декабря 2026, 22:50? Удалите его и поставьте этот: имя пакета изменилось, поверх старого он не обновится. DashTube нужен тоже новый, `com.dashtube`.

### Установка
1. Установите APK на телефон.
2. В настройках Android Auto 10 раз нажмите «Версия», затем в меню ⋮ откройте «Настройки для разработчиков» и включите «Неизвестные источники».
3. Откройте DashTube Split на телефоне и выдайте разрешения. Скорость и местоположение нужны, чтобы скрывать видео во время движения.
4. Переподключите телефон к машине.

## Возможности

### Видео рядом с картой: DashTube Split
<img src="docs/icon-split.png" width="80" align="right" alt="DashTube Split">

- Плеер рядом с Google Maps: только видео и кнопки, без комментариев и рекомендаций
- Видео передаётся из DashTube одной кнопкой и продолжается с того же места. Android Auto попросит нажать на карточку
- Кнопки скрываются сами

### Полный экран
- Чистый плеер на весь экран: пауза, ±10 секунд, полоса перемотки
- Выход обратно на страницу видео с того же места

### Качество видео
- «Авто» или от 240p до 1080p, на экранах с большим разрешением и выше
- Кнопка показывает текущее качество, выбор запоминается

### Голосовой поиск
- Скажите, что найти, и выберите видео из результатов
- Слушает микрофон телефона, речь распознаёт служба Google

### Кнопки на руле

| Кнопка | В списке | Во время видео |
|---|---|---|
| Следующий / предыдущий | двигает рамку | другое видео; двойное нажатие: ±10 секунд |
| Пауза | открывает выбранное | пауза и воспроизведение |
| «Предыдущий» с первого видео | выбирает микрофон | |
| Назад | к предыдущей странице или выход | закрывает меню или полный экран |

Стрелки и джойстик Android Auto таким приложениям не передаёт.

## Что проверено
vivo X200 Pro mini (Android 16) и эмулятор Android Auto (Desktop Head Unit). Предыдущая сборка проверялась и на Pixel 8. В настоящей машине ещё не проверялось.

---

**English:** DashTube is a new, unofficial project based on [CarTube Auto](https://github.com/saneru12/cartube-auto) by saneru12. It adds a player next to the map, a clean full-screen player, quality selection, voice search and steering-wheel navigation for Android Auto. Only DashTube Split, our own player, can be downloaded here. It needs DashTube to receive videos and does not work with the original CarTube Auto. The modified CarTube APK is not distributed.
