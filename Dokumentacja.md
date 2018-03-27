# Dokumentacja Projektu Maturalnie Krzysztofa Widackiego.  

## Aplikacja pozwala na:  
* Tworzenie bezpiecznych kont użytkowników i logowanie się na nie
* Tworzenie postów z obrazkami i inną zawartością tekstową
* Przeglądanie tych postów i sortowanie ich po ich tagach

## Struktura:  
Główny skrypt to /main.js  
W folderze /lib/ znajdują się pozostałe skrypty napisane przeze mnie, które wykonują się na serwerze.  
W folderze /paths/ znajdują się układy stron, które są wysyłane przez skrypt /lib/routerLogic.js  
W folderze /public/ są wszystkie skrypty wykonywane po stronie klienta i arkusze stylów potrzebne na większości stron.  
## Skrypty node.js:  
### /main.js  
Główny punkt aplikacji, który łączy wszystkie inne, i to od niego włącza się tą aplikację poprzez polecenie  
`node main.js`  
  
Na wyróżnienie tutaj zasługuje ustawianie portu jaki aplikacja będzie zajmowała na komputerze (tutaj 8080):  
```javascript
var port = process.env.PORT || 8080; 
```
  
Późniejsze trzy linijki:  
```javascript
app.set('view engine', 'pug');
app.use(mainRouter);
app.use(express.static('public'));
```
Najpierw ustawiam silnik pug, z którego korzystam by prowadzić bardziej przejrzysty kod od HTML-a i móc dodawać do niego dynamicznie wartości przy wysyłaniu do klienta.  
Następnie każę aplikacji przekierowywać wszystkie zapytania do `mainRouter` który importuje z innego pliku skryptu, dokładniej /lib/routerLogic.js, dla zachowania przejrzystości aplikacji.  
Ostatnia pozwala na wolny dostęp do wszystkich plików w folderze public. Są to głównie skrypty wykonywane u klienta i arkusze stylów.  
  
Ostatnia ważna linijka zaczyna właściwe działanie całej aplikacji, i nasłuchuje zapytań pod adresem komputera i określonym portem.
```javascript
app.listen(port);
```
***

### /lib/routerLogic.js
Prawie najważniejszy skrypt w całej aplikacji, przekierowuje cały ruch na stronie i decyduje o stronie którą aplikacja wysyła do klienta. Decyduje ona również o sposobie wysłania strony do klienta, który może nie potrzebuje już całej strony z nagłówkami i arkuszami stylów, a tylko potrzebuje zawartości. Pozwala to na większą płynność działania strony i zmniejsza zużycie limitu danych mobilnych jaki użytkownik może mieć.  
  
Skrypt zawiera dużą ilość dodawanych importów z innych skryptów:
```javascript
var express = require('express');
var fs      = require('fs');
var bodyParser = require('body-parser')
var pug     = require('pug');
var auth = require('./userAuth');
var posts = require('./postsLogic');
var uploadLib = require('./uploadLib');
var jwt = require('jsonwebtoken');
var expressJWT = require('express-jwt');
var router  = express.Router();
var upload = require('express-fileupload');
```  

Każę każde żądanie przesyłać przez bodyParser.urlencoded, by móc w każdym żądaniu sczytywać dane przesyłane w formie POST.
```javascript 
router.use(bodyParser.urlencoded({ extended: false })) 
```
  
Reszta funkcji w tym skrypcie ma za zadanie wyłapać typ żądania (POST lub GET) i odpowiednią trasę. Np:  
```javascript
router.get("/", function(req, res){
    if(req.get("insides")){
        loadInsides(req, res, "home")
    }else{
        loadLayoutAndInsides(req, res, "home")
    }
});
```
Ten blok kodu wykonuje się gdy klient wpisze po prostu "adresStrony/" w adres url przeglądarki.
Skrypt sprawdza czy jest to zapytanie wymagające przesłania całej strony z nagłówkami i skryptami, czy może tylko samą zawartość. W ten sam sposób działa prawie każde zapytanie.  
  
Bardziej skomplikowane są zapytania, do których powinni mieć dostęp tylko zalogowani użytkownicy. Dodana jest do procesu funkcja `ensureToken` która przerabia zapytanie by dało się z niego wyciągnąć token, który każdy zalogowany użytkownik powinien mieć. W samej funkcji która przetwarza zapytanie dodaję funkcję sprawdzającą ten token:  
`checkJwt(req.token,function(){},function(){})` Funkcja ta wykona pierwszą funkcję w argumentach jeśli token będzie prawidłowy, a jeśli będzie błędny to wykona drugą. W praktyce wygląda to tak:  
```javascript
//TODO: Delete this insertPost
router.post("/insertPost", ensureToken,function(req, res){

    checkJwt(req.token, 
        (username)=>{
            let sentPost = JSON.parse(req.body.post);
            sentPost.author = username;
            posts.createPost(sentPost, (isOk)=>{
                if(isOk){
                    res.status(200).send("All ok")
                }else{
                    res.status(500).send("Something gone wrong")
                }
            });
        },
        ()=>{
            //error
            res.status(401).send("Bad Token, Can't create this post")
        });
});
```
***

### /lib/postsLogic.js
Skrypt zawierający same funkcje pomocnicze, używane w skrypcie /lib/routerLogic.js . Zawiera on same funkcje używane w kontekście tworzenia, modyfikowania, usuwania i zwracania postów użytkowników.  
  
`createPost(sentObj, next)` pozwala na stworzenie postu poprzez dodanie go do bazy danych w takiej postaci w jakiej wysłał go użytkownik.  
  
`getPost(req, res, which)` jest metodą która znajduje w żądaniu numer postu do zwrócenia i wysyła go z bazy danych do klienta w postaci JSON. Pozwala to klientowi pokazywać taki post bez odświeżania strony.  
  
`getPosts(req, res, which, howMany)` robi dokładnie to samo co `getPost`, ale dodaje możliwość poproszenia o kilka postów naraz, które zwraca w postaci JSON w tablicy.  
  
`escapeHtml(html)` usuwa potencjalne ataki umieszczające szkodliwe skrypty lub formatowanie w bloku HTML.  
  
`escapeHtmlTags(html)` robi to samo, ale z tagami w poście.  
  
### /lib/userAuth.js
Skrypt zawierający same funkcje pomocnicze, używane w skrypcie /lib/routerLogic.js i /lib/postsLogic.js . Zawiera on same funkcje używane w kontekście tworzenia, sprawdzania istnienia użytkowników. Skrypt deklaruje funkcje pozwalające na logowanie się i rejestracje do systemu i haszowanie haseł.
  
`userExists(name)` Sprawdza czy użytkownik o danej nazwie istnieje w systemie. Zwraca ona 'obietnicę' która po zwróceniu z bazy danych rezultatu kwerendy staje się wartością true albo false  
  
`insertUserIntoDB(name, pass)` to funkcja która wprowadza do bazy danych użytkownika. to wszystko co robi.  
  
`createUser(name, pass)` to funkcja Async, której zadaniem jest wykonanie po sobie dwuch asynchronicznych funkcji: userExists i insertUserIntoDB.  
  
`login: (name, pass, req, res)` to funkcja która sprawdza czy istnieje użytkownik do którego klient próbuje się zalogować i sprawdza czy hasze hasła które podał i hasła które jest w bazie danych się zgadzają. Jeśli wszystko przebiegło pomyślnie to zwraca użytkownikowi token, który ten może wysyłać do serwera, by pokazać swój stan zalogowania.  
  
`getUserId(name, next)` zwraca ID użytkownika którego nazwę podamy w argumencie. Następnie wykona funkcję next() podaną w argumencie.  
  
`encryptPassword` i `decryptPassword` są funkcjami które w przyszłości pozwalałyby na enkrypcję danych użytkownika i ich dekrypcję. Nie nadają się do zabezpieczania haseł w bazie danych, bo administrator systemu nie powinien móc odkryć jakich haseł używają jego użytkownicy.

`hashPassword(password)` haszuje hasło podane w argumencie algorytmem sha256. Jest to przydatne w zabezpieczniu haseł, bo z haszu nie da się wyciągnąć w rozsądnym czasie zakodowanego hasła.  
  
## Skrypty javascript klienta:  
### /public/layout.js
Główny skrypt klienta, który pozwala na nawigację bez odświeżania strony, a także logowanie się i wylogowywanie się z tej strony. Zawiera on również pomocniczą funkcję `toast` która wywołuje powiadomienie na stronie w dolnym prawym rogu przeglądarki.  
  
### /public/createPostTools.js
Skrypt obsługujący stronę z tworzeniem postów. Pozwala on na wysyłanie postów do systemu po ich poprzednim sformatowaniu na JSON, by zmniejszyć wielkość żądania.  
  
### /public/postAjax.js
Skrypt obsługujący stronę "Explore", który wczytuje posty przesłane przez użytkowników i pilnuje ilości pokazanych na stronie postów.
  
### /public/postSelectedAjax.js
Skrypt który wczytuje wskazany post, wraz z jego całą zawartością, a nie tylko jego podgląd.  
  
### /public/tagSystem.js
Funkcję pomocnicze na stronie z tworzeniem postów. Skrypt pozwala na dodawanie tagów w polu tekstowym i klikanie ich na podglądzie by je usunąć. Zawiera także funkcję dynamicznie renderującą listę tagów na podglądzie.  
  
### /public/uploadImageTools.js
Skrypt przeznaczony do pomocy w przyszłej implementacji przesyłania plików do aplikacji.