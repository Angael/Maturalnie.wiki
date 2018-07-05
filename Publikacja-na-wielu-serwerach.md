Tu zostanie umieszczona analiza procesu implementacji aplikacji na wielu serwerach. Zostanie to zrobione po opublikowaniu aplikacji w Maju 2018.
# Projektowanie Aplikacji pod wiele serwerów
Aplikacja która ma działać niezależnie na wielu serwerach naraz nigdy nie powinna nic zapisywać na swoim dysku. Nie może zapamiętywać ciasteczek sesji poszczególnych użytkowników, ponieważ przy uzyskaniu połączenia z drugim serwerem stan zalogowania uległby zmianie przedwcześnie. Wszystkie dane muszą być przechowywane w bazie danych, albo zewnętrznej usłudze (np. FireBase). 
Aplikacje muszą także wykonywać operacje na czasie uniksowym by uniknąć problemów z różnymi strefami czasowymi na różnych komputerach.
# Instalacja Nginx i wykorzystanie go do równoważenia obciążenia
Po instalacji Nginx na komputerze trzeba go skonfigurować<br>
```http {
    upstream myapp1 {
        server srv1.example.com;
        server srv2.example.com;
        server srv3.example.com;
    }

    server {
        listen 80;

        location / {
            proxy_pass http://myapp1;
        }
    }
}```