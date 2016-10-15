##Пошук по місцю

[places](https://dev.twitter.com/overview/api/places) | 
[search-by-place](https://dev.twitter.com/rest/public/search-by-place)

##Будова твітів

https://dev.twitter.com/overview/api/tweets

geo/reverse_geocode - отримати лінк з місцеположенням по координатам

##Витягати твіти з координатами по coordinates

* created_at - для обмеження по часу додавання
* lang - твіти визначеною мовою
* place - місце, з яким асоційовано твіт
* text - текст з твіту

[entities](https://dev.twitter.com/overview/api/entities) | 
[entities-in-twitter-objects#hashtags](https://dev.twitter.com/overview/api/entities-in-twitter-objects#hashtags)

hashtags - масив хештегів з твіту

##Заданий хештег по світу

Через [ось це](https://dev.twitter.com/rest/reference/get/search/tweets) витягаємо твіти з хештегами, потім залишаємо тільки з geocode

###[Всі хештеги з місця](https://dev.twitter.com/rest/public/search-by-place)


##Інший спосіб пошуку геотвітів - [через стріми](https://dev.twitter.com/streaming/reference/post/statuses/filter)



(взято з [звідси](http://www.digital-geography.com/the-geography-of-tweets-reading-tweets-with-qgis/))

-----

QGIS відвавлюється при запихуванні в нього великого GeoJSON. Така ж сама поведінка при конвертації GeoJSON в Shapefile.

-----

Схоже на те, що QGIS конвертує GeoJSON в Shapefile при додаванні в QGIS першого.


Різниця між кількістю реквестів і кількістю геотвітів при незаданих ключових словах - повідомлення про ліміт