Welcome to the storprojekt20 wiki!

01-16

**Gjort idag**

Länkat nuverande projekt till github
Försökt göra någon koll innan man går in på en route

**Ska göra**

- Kunna dela filer med andra användare
- Lägga filer i olika mappar
- Ändra på user information
- Ändra på filer -> Filnamn, vilka man delar med, vilken mapp den ligger i
- Skapa speciell behörighet för admin

__________________________________________________________

01-23

**Gjort idag**

- Gjort klart upload systemet. Man kan nu koppla en skapad folder till en fil du laddar upp. Samt göra den välja att göra den public
- Skapat ett ER diagram för databasen
- Ändrat lite i databasen, lagt till några attribut och har lagt till en relationstabell för users och files
- Jag har även skapat en post-route för när du ska dela en fil med en annan användare

**Ska göra**
- Kunna dela filer med andra användare
- Lägga filer i olika mappar (när du inte laddar upp dem)
- Ändra på user information
- Ändra på filer -> Filnamn, vilka man delar med, vilken mapp den ligger i
- Skapa speciell behörighet för admin

_______________________________

01-30

**Gjort idag**
- Gjort så att andra users kan se filer med public_status satt till 0. Har även gjort så att om du äger filen kan du delete:a den från "home" sidan.
- Skapat och style:at en /user_files route för att se dina filer
- Skapat en route för att ändra på en fil
- Gjort så att admin kan delete:a vilken fil som helst i home, dvs där alla public filer visas.

**Ska göra**
- Kunna dela filer med andra användare
- Lägga filer i olika mappar (när du inte laddar upp dem)
- Ändra på user information
- Ändra på filer -> Filnamn, vilka man delar med, vilken mapp den ligger i

_____________________

02-06

**Gjort idag**
- Skapat ett formulär på /user_files/:file_id
- Skapat en helper funktion för att få usernames när man ger user_ids som input

**Ska göra**
- Kunna dela filer med andra användare
- Ändra på user information
- Ändra på filer -> Filnamn, vilka man delar med, vilken mapp den ligger i
- Skapa mappar

___________________________

02-20

**Gjort idag**
- Skrivit om lite kod för att följa MVC
- skapat en funktion för att load:a databasen

**Ska göra**
- Dela filer med andra användare
- Ändra på user info
- Ändra på filer
- Skapa mappar
- Ge admin lite mer funktionalitet


_____________________________

03-19

**Gjort idag**
- Gjort det möjligt att dela filer med andra
- Gjort det möjligt att se delade filer med dig
- Gjort det möjligt att se vilka användare som filen är delad med

**Ska göra**
- Ta bort delade personer från filen
- Lägga fil i mapp i edit file
- Skapa mappar
- Uppdatera användare, radera användare, ladda upp profilbild
- Lägg till "owner" i delade filer tabellen
- Admin ska kunna ändra på users (kanske logga in som en user, orkar ju inte göra UI för admin)
- Login svårigheter, typ lockout efter 5 försök
- Kanske ändra på routsen och börja med /:user_id samt ge dem en session[:login_token] och se om den är valid om inte redirecta till "/"
- Gör så man kommer till login om man inte är inloggad
- Kanske ta bort .extension för filnamnet i edit file så det inte blir så struligt med att användaren kan ändra på .extension
- Förbättra hur mapparna hanteras
- Max limit på filsize vid uppladdning
- Gör färre sessions fler locals

_________________________________

04-02

**Gjort idag**
- kan skapa mappar
- kan lägga fil i mapp
- nästan klar med att ta bort personer som har tillgång till filen (allt i slim filen är klar men behöver göra en route och en funktion i app.rb och model.rb som tar bort tillgång till filen)
- gjorde även om vissa sessions till locals

**Ska göra**
- Ta bort delade personer från filen
- Uppdatera användare, radera användare, ladda upp profilbild
- Lägg till "owner" i delade filer tabellen
- Admin ska kunna ändra på users (kanske logga in som en user, orkar ju inte göra UI för admin)
- Login svårigheter, typ lockout efter 5 försök
- Kanske ändra på routsen och börja med /:user_id samt ge dem en session[:login_token] och se om den är valid om inte redirecta till "/"
- Gör så man kommer till login om man inte är inloggad
- Kanske ta bort .extension för filnamnet i edit file så det inte blir så struligt med att användaren kan ändra på .extension
- Förbättra hur mapparna hanteras
- Max limit på filsize vid uppladdning
- Gör färre sessions fler locals

________________________________________

04-16

**Skum grej som skedde*
Behövde ha en form innan en annan form för att den andra formen skulle laddas upp som html. Dvs utan den formen innnan visades inte den andra upp. Väldigt skumt

**Gjort idag**
- Kan se filer i dina mappar
- kan nu ta bort delning av en fil

**Ska göra**
- Uppdatera användare, radera användare, ladda upp profilbild
- Lägg till "owner" i delade filer tabellen
- Admin ska kunna ändra på users (kanske logga in som en user, orkar ju inte göra UI för admin)
- Login svårigheter, typ lockout efter 5 försök
- Gör så man kommer till login om man inte är inloggad
- Kanske ta bort .extension för filnamnet i edit file så det inte blir så struligt med att användaren kan ändra på .extension
- Förbättra hur mapparna hanteras
- Max limit på filsize vid uppladdning
- Gör färre sessions fler locals

________________________

25-04

**Gjort idag**
- Kan ta bort mappar
- Timeout på att logga in
- Redirecterar användare utan access
- Gjort dokumentation (yardoc)
- Filmat video

**Ska göra**
- Fixa ON DELETE CASCADE och ON DELETE SET DEFAULT


_______________

26-04

**Gjort idag**
- Fixat ON DELETE CASCADE och ON DELETE SET DEFAULT
