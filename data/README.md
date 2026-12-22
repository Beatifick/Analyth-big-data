# Данные

Для запуска ноутбука нужны три CSV из MovieLens 100K. Положите их в папку `data/` (локально) или в корень сессии Colab.

## Скачать

1. Откройте https://grouplens.org/datasets/movielens/100k/
2. Скачайте `ml-100k.zip`.
3. Распакуйте архив.
4. Скопируйте и при необходимости переименуйте файлы:

| Исходный файл | Имя в проекте | Разделитель |
|---|---|---|
| `u.data` | `u.data.csv` | табуляция (`\t`) |
| `u.item` | `u.item.csv` | `|` |
| `u.user` | `u.user.csv` | `|` |

`u.item` содержит текст в кодировке Latin-1; это уже учтено в ноутбуке.

## Почему файлов нет в репозитории

Лицензия MovieLens разрешает использовать данные в исследованиях, но не разрешает их свободное распространение. Поэтому в репозитории хранится только инструкция, а не сами CSV.

## Источник

F. Maxwell Harper and Joseph A. Konstan. 2015. The MovieLens Datasets: History and Context. ACM Transactions on Interactive Intelligent Systems (TiiS) 5, 4, Article 19. DOI: 10.1145/2827872.
