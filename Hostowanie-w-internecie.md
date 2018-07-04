# Na jakiej platformie?
Aplikacja jest hostowana na platformie Heroku na darmowej wersji.
# Różnice w hostowaniu w internecie, a lokalnie
Aplikacja hostowana w internecie i posiadająca otwarty kod źródłowy nie może zawierać hasła w czystej postaci. By tego uniknąć skonfigurowałem zmienną środowiskową na serwerze i to ją wykorzystuję do pobierania hasła.
# Co ze skalowalnością aplikacji?
W przypadku gdyby serwer nie wytrzymywał obciążenia można wykupić dodatkowe parametry serwera, co na każdej stronie serwerowej wygląda inaczej. 
# Co się dzieje gdy aplikacja niespodziewanie się zakończy?
Serwis Heroku automatycznie restartuje aplikacje po 10 minutach od jej zamknięcia