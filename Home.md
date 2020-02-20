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