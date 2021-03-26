1. *Skład grupy:* Maciej Pospiszy, Dawid Dubiela, Marcin Bakalarczyk.
1. *Temat projektu:* Memory card game.
1. *Rodzaj aplickacji:* webowa.
1. *Języki programowania i użyte technologie:* java script, html, node.js, mysql. 
1.  *Opis funkcjonalności:*  
 Rejestracja/logowanie - możliwość utworzenia konta, na któym będą zapisywane wyniki rozegranych partii dla podglądu użytkownika 
 oraz nabędzie on możliwość zapisywania swoich wyników w ogólnym rankingu użytkowników pod swoją nazwą.  
 Bez logowania - użytkownik będzie mógł zagrać w gre, lecz nie będzie miał podglądu do historii, a jego wyniki nie będą umieszczane 
 w rankingu.  
 Gra - użytkownik jest proszony o wybranie poziomu trudności (wstępnie trzy), zależnie od którego zmieni się ilość kart na planszy.  
 Rozgrywka rozpoczyna się od pojawienia się na planszy odwróconych tyłem kart, które można odwracać (maksymalnie 2 w danym momencie).    
 Logika odwracania kart:  
 a) Jeżeli zostanie odsłonięta para, pozostanie ona odsłonięta na planszy i odblokuje się możliwość odsłonięcia kolejnych 2 kart.  
 b) Jeżeli odsłonięte karty nie będą parą zostaną one ponownie odwrócone.  
 Zadaniem gracza jest odkrycie wszystkich par kart w możliwie jak najszybszym czasie oraz jak najmniejszej ilości odsłonięć.  
 Zarówno ilość odsłonięć jak i czas będą na bieżąco liczone.
 
 Tryb wieloosobowy - gracze mogą zagrać rozgrywkę w maksymalnie 4 osoby. Po dołączeniu do stołu i ustaleniu poziomu trudności rozgrywka się rozpoczyna. Gracze wykonują ruchy po kolei a plansza jest ta sama dla wszystkich. W tym trybie czas nie jest liczony, liczą się tylko punkty zdobyte poprzez odkrywanie kart. Jeśli gracz odpowiednio dopasuje karty zdobywa punkt i wykonuje kolejny ruch, jeśli źle dobierze karty ruch wykonuje kolejny gracz.

 