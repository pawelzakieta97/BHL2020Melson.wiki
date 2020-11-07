# SmartTrash
## Opis projektu
W dzisiejszych czasach wybór ludzie mają dostęp do szerokiej gamy urządzeń pozwalających na oszczędzanie zasobów w gospodarstwie domowym (inteligentne energooszczędne żarówki, panele fotowoltaiczne itp.). Ekonomiczny tryb życia nie jest jest jednak tożsamy z byciem ekologicznym. Równie istotne z punktu widzenia czystości naszej planety jest zachowywanie pewnych nawyków, takich jak segregowanie śmieci. 

## Zasada działania
![](https://i.imgur.com/jRIEvVt.png)

Urządzenie SmartTrash skanuje obiekt za pomocą zestawu kamer w celu identyfikacji przedmiotu. Kiedy się to powiedzie, urządzenie łączy się z naszą bazą danych w celu przydziału odpowiedniej kategorii śmieci. Proces podziału śmieci można podzielić na 3 główne fazy

### Detekcja
Pierwsza faza polega na detekcji umieszczenia przedmiotu w pojemniku. Jeśli kamery obserwujące pojemnik wykrywają gwałtowną zmianę obrazu, inicjują proces segregacji.
### Identyfikacja
Następnie obrazy z kamer są analizowane w poszukiwaniu kodu kreskowego, który jest najpewniejszą metodą identyfikacji przedmiotów. Jeśli kod kreskowy nie zostanie znaleziony, obraz odpadu może zostać poddany analizie przez silnik Google. 
### Podział
Trzecia faza to wyznaczenie odpowiedniego rodzaju pojemnika dla danego odpadu. Jeśli odnaleziony został kod kreskowy, przeszukana zostaje nasza baza danych. Jeśli nie ma go w bazie dancyh, to za pomocą web scrapera szukamy informacji w internecie na temat danego artykułu, zwracając uwagę na słowa kluczowe (takie jak "puszka", "szklana" itp). Podobny web scraping może zostać wykonany w przypadku, kiedy kodu kreskowego nie udało się odnaleźć, tylko korzystając z wyników z silnika. 

## Hardware
Hardware SmartTrash'a składa się z części:

_mechanicznych:_
- __listwa__
- __2 rurki PCV__
- __elementy wydrukowane w 3D__
- __łożyska__

Cały wózek wraz z kołami jest wydrukowany w 3d. Napędzany jest przez 2 silniki umieszczone w jego górnej części i porusza się po 2 rurkach PCV.
 
![](https://github.com/pawelzakieta97/BHL2020Melson/blob/master/images/wózek.png)

Element jeżdżący połączony jest z serwem poprzez płytkę, która jest dociążana poprzez magnesy umieszczone po przeciwnej stronie

![](https://github.com/pawelzakieta97/BHL2020Melson/blob/master/images/płytka.png)

Sam serwomechanizm łączy się z chwytakiem który uległ w trakcie realizacji projektu różnym modyfikacją które polepszyły jego działanie.


_elektronicznych:_
- __RaspberryPi 4__
- __2 silniki DC__
- __serwomechanizm__
- __czujnik światła__
- __kamera z telefonu__

Po otrzymaniu informacji do którego śmietnika wyrzucić śmieć (szkło, metal/plastik, papier) urządzenie przystępuje do działania.
3 śmietniki są od siebie oddalone o ok. 40cm. Chwytak ze śmieciem przesuwa się do odpowiedniego miejsca, a następnie zrzuca odpad obracając się na serwomechaniźmie o 90 stopni. Wózek, do którego jest podłączony serwomechanizm z chwytakiem bada swoje położenie na podstawie enkodera optycznego. Składa się na niego czujnik natężenia światła, który jest umieszczony nad listwą, na której są czarno-białe paski (każdy o szerokości 15mm). Czujnik światła znajdując się nad białym paskiem zwraca stan wysoki, a nad czarnym stan niski. Dzięki temu można zastosować enkoder inkrementalny, który zlicza ilość przejść z czarnego na biały pasek.

![](https://github.com/pawelzakieta97/BHL2020Melson/blob/master/images/Solid.png)

## Miejsce SmartTrasha w gospodarstwie domowym
Nasze urządzenie  pozwala ułatwić optymalny podział odpadów. To pozornie trywialne zadanie może okazać się problematyczne dla niektórych artykułów (takich jak kartony po mleku). 

![confused](https://hookagency.com/wp-content/uploads/2017/07/shitty-stock-photos.jpg)

Równie istotne co znajomość przydziału pojemnika do danego produktu jest przyzwyczajenie domowników do segregacji odpadów od najmłodszych lat. Nie każdy rodzic ma jednak czas na baczne obserwowanie, czy jego pociecha stosuje się do zasad segregacji. W takim wypadku, nasze rozwiązanie zapewni dziecku zabawę poprzez naukę. Zapewniamy, że dzieci będą z przyjemnością segregowały śmieci :) .
![child](https://previews.123rf.com/images/oksun70/oksun701210/oksun70121000242/15971636-happy-child-girl-with-hands-thumbs-up.jpg)




## Potencjał rozwoju

[![IMAGE ALT TEXT HERE](https://img.youtube.com/vi/JaY-3npJ9Ao/0.jpg)](https://www.youtube.com/watch?v=JaY-3npJ9Ao&feature=youtu.be)

### Udoskonalenie mechanizmu
Aktualna wersja projektu dysponuje jedną kamerą smartfona, która szuka kodów QR. W przyszłości, system może zostać rozbudowany o większą ilość kamer oraz wykorzystanie API Google do wyszukiwania rezultatów za pomocą obrazu. 

### Możliwości rynkowe
Cały projekt ma bardzo szerokie spektrum rozwoju. Nasz SmartTrash może działać zdecydowanie szybciej i dokładniej. Ponadto dostrzegamy w nim zastosowanie w fastfoodach, galeriach lub w miejscach gdzie śmieci nie są segregowane. Można chociażby zastosować jeden kosz który doprowadzałby śmieci do naszego układu segregującego i tam po wykryciu odpad byłby segregowany do odpowiedniego pojemnika na śmieci.

