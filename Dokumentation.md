# Dokumentation 

06/01/2020
Idag började jag med kodningen. Tidigare har jag fokuserat på mitt ER diagram. ER Diagrammet visar en många-till-många relation mellan användare och dokument. På bilden ser man vilka element som finns hos varje användare samt elementen -## för dokumenten. 

Som sagt kodade jag stora delar av lektionen. Jag började med att kolla på tidigare kod och Powerpoint i classroom. Sedan strukturerade jag upp mitt filsystem för att navigationen ska vara enkel. Nu finns ett fullständigt inloggning- och registrering funktion. Det finns även validering till den grad att användarnamnet måste vara unikt och lösenordet måste skrivas två gånger och matcha varandra, annars får man ett felmeddelande. 


20/02/2020
Idag arbetade jag främst med att ta bort gamla buggar och lösa errors som var "specialfall" som kraschade programmet. Nu finns det en backup som initieras om något går väldigt fel.
Jag gjorde även färdigt login/registrering och synkat det med databasen.



27/02/2020
Idag har jag arbetat med att ta bort buggar (vilket det var många av) och fixat så att man kan skapa dokument, ta bort dokument och redigera dokument.



05/03/2020
Idag hade jag mycket problem med buggar. Vi hade ingen lärare och det var svårt att lösa. Med lite hjälp av google och klasskompisar lyckades vi lösa det men nu har jag direkt stött på en ny bugg. help!

I början av lektion fick jag även feedback från Ludvig K. Han tyckte att det såg bra ut men att jag måste "fixa" min kodstruktur och lägga all SQL i ett separat dokumment. Detta tänker jag att jag gör i slutet av projektet.



19/03/2020
Idag var jag tvungen att ladda ner ruby på nytt med alla gems. Det var problemet med olika verisioner och att de inte var kompatibla med gems. I mitt projekt jobbade jag med att lägga till funktionen att skapa dokumment med specifika grupp ID som kan delas med varandra för att skapa den andra många till många relationen. Jag har även lagt till så att man kan uppdatera doc_name och till och med radera docs. Jag har lite problem med att vissa namn inte vill visas när man använder special täcken som "é" men det löser jag nästa vecka genom att lägga på ett filter som bara tillåter UTF-8 symboler.

Jag använder även ny dator så har svårigheter med commit men jag löser det ASAP.



26/03/2020
Jag behövde hjälp från början av lektionen, Emil var aldrig tillgänglig och ingen i min grupp visste vad problemet var. Vad om hjälp flera gånger i google meet men fick ingen hjälp. Kom ingesnstans idag.


16/04/2020
Idag har jag börjat mer Yardoc. Jag kom en bit och är på god väg men vill skriva färdigt koden innan jag gör för mycket eftersom att förändringar i koden kan tillkomma. Jag lyckades även fixa update och delete funktionerna. Nu är det endast dela funktionen kvar innan det är färdigt.