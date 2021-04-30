## Overal JSON Structure

[HEAD]

[Article 1]

[Article 2]

...

## HEAD Structure

|key| example| obligated or not| description| characters allowed|type|
| ---| ---|---|---|---|---|
|date| 19.07.2020| +|start date| date format|text|
|dateend| 19.07.2020|-|end date, for more then 1 day travels| date format|text|
|name|Белая Церковь - Дендропарк Александрия|+|Summary title|any text characters|text|
|duration| 999|-|duration of travel| digits only|text|
|distance| 999|+|distance of travel| digits only|text|
|country|["Ukraine","France"]|+|countries|Eng, Urk, Rus characters only|array|
|map|"https://www.google.com/maps/embed?pb=!1m34!1m12!1m3!1d654803.3113192053!2d29.7457|+|Google Map link|any characters, without special|link|




## Article structure
|key| example| obligated or not| description| characters allowed|type|
| ---| ---|---|---|---|---|
|date| 19.07.2020| +|start date| date format|text|
|dateend| 19.07.2020|-|end date, for more then 1 day travels| date format|text|
|name|Белая Церковь - Дендропарк Александрия|+|Summary title|any text characters|text|
|country|["Ukraine","France"]|+|countries|Eng, Urk, Rus characters only|array|
|map|https://www.google.com/maps/embed?pb=!1m34!1m12!1m3!1d654803.3113192053!2d29.7457|+|Google Map link|any characters, without special|link|
|city| Белая Церковь| -|city name| Eng, Urk, Rus characters only|text|
|tag|park| -|tags|array, Eng characters only|array|
|foto|01|-|folders for fotos| Eng characters only|text|
|video||-|youtube link|any characters, without special|  link|     
|description||-|description of travel|any characters|text| 
|descriptionarticle||-|link to description HTML file|Eng characters only|text|
|link_booking||-|link to booking|any characters, without special|link|

