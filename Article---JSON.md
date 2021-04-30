## Overal JSON Structure

[HEAD]

[Article 1]

[Article 2]

...

## HEAD Structure

|key| example| obligated or not| description| characters allowed|
| ---| ---|---|---|---|
|date| 19.07.2020| +|start date| date format|
|dateend| 19.07.2020|-|end date, for more then 1 day travels| date format|
|name|Белая Церковь - Дендропарк Александрия|+|Summary title|any text characters|
|duration| 999|-|duration of travel| digits only|
|distance| 999|+|distance of travel| digits only|
|country|["Ukraine","France"]|+|countries|array, Eng, Urk, Rus characters only|
|map|"https://www.google.com/maps/embed?pb=!1m34!1m12!1m3!1d654803.3113192053!2d29.7457|+|Google Map link|any characters, without special|




## Article structure
|key| example| obligated or not| description| characters allowed|
| ---| ---|---|---|---|
|date| 19.07.2020| +|start date| date format|
|dateend| 19.07.2020|-|end date, for more then 1 day travels| date format|
|name|Белая Церковь - Дендропарк Александрия|+|Summary title|any text characters|
|country|["Ukraine","France"]|+|countries|array, Eng, Urk, Rus characters only|
|map|https://www.google.com/maps/embed?pb=!1m34!1m12!1m3!1d654803.3113192053!2d29.7457|+|Google Map link|any characters, without special|
|city| Белая Церковь| -|city name| Eng, Urk, Rus characters only|
|tag|park| -|tags|array, Eng characters only|
|foto|01|-|folders for fotos| Eng characters only|
|video||-|youtube link|any characters, without special|       
|description||-|description of travel|any characters|   
|descriptionarticle||-|link to description HTML file|Eng characters only|   
|link_booking||-|link to booking|any characters, without special|   

