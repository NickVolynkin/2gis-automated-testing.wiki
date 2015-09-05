Для связи:

[[contact me.png]]

## Задача 1.

Реализовано на Java.

[Реализовать конечный автомат состояний льва ⎆](https://github.com/NickVolynkin/2gis-lion)

## Задача 2.

Реализовано на shell.

[Программа, заменяющая все вхождения данной строки в файле ⎆](https://github.com/NickVolynkin/2gis-filter-string)


## Задача 3.

Автоматизация тестов для maps.2gis.ru средствами Selenium IDE и Selenium Webdriver.


### Тест-комплекты:

В процессе создания тест-комплектов были обнаружены 4 бага — по одному на каждый комплект. Описания тест-комплектов содержат по меньшей мере краткую инструкцию для воспроизводства бага вручную, также он воспроизводится одним или несколькими тест-кейсами.

Тесты на Selenium IDE

* [Поиск объекта с помощью синонимов названия](synonyms),
* [Данные на странице /scroll](scroll),
* [Исходный код обоих комплектов ⎆](https://github.com/NickVolynkin/2gis-selenium-ide).

Тесты на Selenium Webdriver и JUnit

* Поведение указателя карты на неоднозначных объектах. Реализован как:
    * [План тестирования + тест-кейсы в свободной форме](leaflet-marker-behaviour-on-ambiguous-objects).
    * [Исходный код  ⎆](https://github.com/NickVolynkin/2gis-automated-testing/blob/master/src/test/java/io/github/nickvolynkin/dgis/LeafletMarkerTests.java). (Selenium Webdriver)
* Поведение указателя входа для организаций внутри одного места (в разработке)

### Фреймворк

Для создания тестов был разработан небольшой фреймворк для Selenium Webdriver:
* [Документация](framework)
* [Javadocs ⎆](http://nickvolynkin.github.io/2gis-automated-testing/)
* [Исходный код ⎆](https://github.com/NickVolynkin/2gis-automated-testing)
