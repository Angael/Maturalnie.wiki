Tutaj przedstawię złe i dobre podejścia, które zastosowałem przy projektowaniu tej aplikacji, a także w jaki sposób można by rozwinąć tą aplikację.
# Baza danych
Wybrałem bazę danych NoSQL co znaczy że nie ma ona przemślanej struktury danych. Podczas Zwracania danych staram się jednak łączyć posty z autorami za pomocą agregacji co jest bardzo słabym pomysłem, bo to jest traktowanie bazy NoSQL jako bazę relacyjną. Nie jest to wydajne wyjście, i jeśli tak zamierzałem postąpić od początku, to należało użyć bazy relacyjnej jak MySQL albo PostGres.
## Baza danych - o łączeniu danych więcej
Warto dodać, teraz mogę powiedzieć z doświadczenia, że w takim projekcie baza danych relacyjna sprawiła by się wiele lepiej, ze względu na ilośc danych które trzeba łączyć i wyszukiwać w tej aplikacji. Jeśli chciałbym dodać wyszukiwanie po tagach, albo tytule to baza relacyjna dużo łatwiej by sobie z tym poradziła. Jedynym plusem wykorzystania tutaj bazy nierelacyjnej okazało się ćwiczenie i wyzwanie zrozumienia takiej bazy.
# Routing
W skrypcie routerlib.js kopiowałem kod wiele razy, ze względu na problematyczne wysyłanie poszczególnych stron z uwzględnieniem czy klient dopiero wchodzi na moją stronę i trzeba mu wysłać całość, czy może potrzebuje tylko części strony i można oszczędzić na przepustowości. W wyniku wielu przekształceń aplikacja skończyła jako chaotycznie i brzydko napisana.
