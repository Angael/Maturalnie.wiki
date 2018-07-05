Tu zostanie umieszczona analiza procesu implementacji aplikacji na wielu serwerach. Zostanie to zrobione po opublikowaniu aplikacji w Maju 2018.
# Projektowanie Aplikacji pod wiele serwerów
Aplikacja która ma działać niezależnie na wielu serwerach naraz nigdy nie powinna nic zapisywać na swoim dysku. Nie może zapamiętywać ciasteczek sesji poszczególnych użytkowników, ponieważ przy uzyskaniu połączenia z drugim serwerem stan zalogowania uległby zmianie przedwcześnie. Wszystkie dane muszą być przechowywane w bazie danych, albo zewnętrznej usłudze (np. FireBase). 
Aplikacje muszą także wykonywać operacje na czasie uniksowym by uniknąć problemów z różnymi strefami czasowymi na różnych komputerach.
# Instalacja Nginx i wykorzystanie go do równoważenia obciążenia
Po instalacji Nginx na komputerze trzeba go skonfigurować<br>
Plik: `resources/nginx.conf`
```
http {
    upstream myapp1 {
        server srv1.maturalnie.com;
        server srv2.maturalnie.com;
        server srv3.maturalnie.com;
    }

    server {
        listen 80;

        location / {
            proxy_pass http://maturalnie;
        }
    }
}
```
Jeśli połączymy się z adresem serwera nginx, to on przekaże nasze zapytanie do jednego z serwerów:
<br>srv1.maturalnie.com;
<br>srv2.maturalnie.com;
<br>srv3.maturalnie.com;
<br> Dzięki czemu możemy dodać nieskończoną ilość serwerów i w ten sposób nie trzeba się martwić o skalowalność aplikacji ze strony serwerów hostujących aplikacje.

***
Warto zauważyć że nasz serwer ciągle może mieć problemy jeśli naprawdę duża ilość zapytań naraz będzie wymagała wykonywania kwerend do bazy danych. Generalnie bazy danych są bardzo wydajne i szybkie, więc nie powinno to być problemem dla małych/średnich aplikacji.