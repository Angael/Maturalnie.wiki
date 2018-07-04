Tutaj informacje o: Zabezpieczaniu haseł, odgraniczeniu bazy danych od klienta, blokadzie wysyłania błędów do klienta i potencjalnym certyfikacie SSL
# Zabezpieczenie bazy danych
Połączenie z bazą danych wymaga posiadania odpowiedniego klucza oraz adresu IP co znaczy, że tylko serwer który wybieram może się tą bazą połączyć. Nikt kto chce wykraść hasła użytkowników tego nie dokona bez dostępu do bazy danych.
# Hasło do bazy danych jest przechowywane w zmiennej środowiskowej, więc nikt nie może zajrzeć do kodu na GitHubie i odkryć jakie ono jest.
# Klient nie widzi błędów
Jeśli serwer zanim przygotuje odpowiedź dla klienta nieoczekiwanie się zamknie, to normalnie wysłałby komunikat błędu do klienta, a ten komunikat może potencjalnie zawierać informacje kluczowe do wykradania haseł lub przechwytywania sesji. Zamiast tego serwer po prostu nic nie wyśle.
#Certyfikat SSL
By dodatkowo zabezpieczyć serwer, powinien on posiadać certyfikat SSL. Pozwolił by on na zaszyfrowaną komunikację z serwerem, co znaczy że nikt nie mógłby złapać hasła poprzez podsłuchiwanie pakietów.