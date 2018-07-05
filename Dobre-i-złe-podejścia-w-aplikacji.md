Tutaj przedstawię złe i dobre podejścia, które zastosowałem przy projektowaniu tej aplikacji, a także w jaki sposób można by rozwinąć tą aplikację.
# Baza danych
Wybrałem bazę danych NoSQL co znaczy że nie ma ona przemślanej struktury danych. Podczas Zwracania danych staram się jednak łączyć posty z autorami za pomocą agregacji co jest bardzo słabym pomysłem, bo to jest traktowanie bazy NoSQL jako bazę relacyjną. Nie jest to wydajne wyjście, i jeśli tak zamierzałem postąpić od początku, to należało użyć bazy relacyjnej jak MySQL albo PostGres.
# Routing
