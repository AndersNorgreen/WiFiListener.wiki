# Logbog for Afshin, Søren, Michael og Anders

## 2025-05-26
Fået ESP'er til at sniffe pakker og aflæse afsenderes MAC Addresser og RSSI

Forsøgte at finde hoved og hale i opgave, muligheder og løsninger.

## 2025-05-27
Fået ESP'er til at snakke sammen via ESP Now. 2 Esp'er kan lige nu sende og modtage beskeder fra hinanden og mangler at koordinere hvem der skal være den der sender data til MQTT. Design, alle Esp'er vågner og genere et nummer. Alle Esp'er sender deres nummer til de andre Esp'er, Den med lavest nummer bliver central ESP. Alle Esp'er sender nu data til central ESP.

Der skal lave noget så der sniffes og sendes data. for WiFi modulet skal stå i enten promiscous mode eller station mode.

Tilføjet WiFi-funktionalitet og mulighed for at sende topics til en MQTT-server. ESP32 vil tilslutte sig wifi i station-mode, og kan dermede sende og modtage data.
Data til MQTT er formateret som et guid og et sæt koordinater.

## 2025-05-28
Gruppen arbejdede videre på opgaven hjemmefra, da underviseren ikke ville være til stede på skolen.

Udover det udleverede materiale, som gruppen kunne læse videre på, var hvert medlem ansvarlig for specifikke dele af opgaven, som de enten kunne påbegynde eller modificere.

Vi har fået tilføjet triangulering. Vi endte med at bruge et forslag fra AI der understøtter "n" enheder. For at bekræfte det så spurgte vi
2 seperate A.I's. Hvorefter vi kørte en række test værdier gennem for at sikre os at resultatet virkede realistisk

## 2025-06-02
Sniffer og EspNow nu på master. man kan sniffe pakker og sende beskeder til andre ESP'er.
En SniffAndSend service gør det her for dig, hvor der bliver sniffet på en eller flere kanaler i et set antal sekunder. 
Når en besked modtages, bliver det tjekket på størrelsen af beskeden og så behandlet på forskellige måder. Der mangler noget koordinering, så når det modtages en koordningers besked bliver "master/slave" sat og når der bliver modtaget "sniff" beskeder, skal disse samles, der skal laves triangulering og resultatet sendt til mqtt serveren.  

Lavede en refaktor i triangulering for at gøre koden lettere at læse.

TODO på EspNow, der skal nok laves noget tids koordination, så alle samler data i 55 sekunder og så sender data i 5 sekunder, fx. sniff 12:00:00 -> 12:00:54 , send 12:00:55 -> 12:00:59

↑ Dette blev droppet igen, unødvendigt kompleksitet, idet esp'er godt kan modtage og sende beskeder samtidig

## 2025-06-03
Næstsidste dag inden deadlinen diskuterede gruppen, hvordan de forskellige funktioner og klasser skulle struktureres i main.cpp under setup()-funktionen.
Efter noget tid kom gruppen frem til en bestemt opsætning, som der nu arbejdes videre med.

For at de forskellige funktioner kunne kommunikere med hinanden, blev der afsat tid til at modificere dem, så de kan videregive de nødvendige informationer til hinanden. 

Dog stødte gruppen på problemer, da to af projektets klasser benytter den samme ESP callback-funktion: onDataRecv().
Funktionen initialiseres både i forbindelse med, at ESP'erne skal generere deres ID og sende det ud til de andre enheder (idRoleManager.cpp), samt senere i projektet, når enhederne skal sende RSSI-pakker til den centrale ESP (espNowHandler.cpp).

Sammensmeltningen af handshake og sniffer/send voldte, som sagt, en hel del problemer, da hurtig skift mellem WiFi komponenetes states ikke er godt for sniffing og køre esp-now samtidigt. Vi havde forskellige esp_now initilizations som skulle gøres ens. Dermed også flere forskellige callback funktioner til esp_now onDataRec. skulle ligeledes streamlines. Undervejs oplevede vi en masse ustabilitet blandt pakker der blev sendt frem og tilbage, så det blev desværre besluttet ikke at bruge Handshake overhoved og "hardcode" en master. Med mere tid og fejlsøging kunne vi måske få det til at fungere med at finde en master esp dynamisk, for i teorien burde det kunne lade sig gøre - men man kan sige at man altid vil løbe ind i et "two generals problem", som i, hvornår er alle esp'er i netværket enige om en master? Men det er en anden opgave i sigselv. 

Vores klasser, hver i sær, skulle også laves om til singleton services, så vi kunne kalde dem fra flere forskellige klasser uden at løbe ind i multiple initialisereinger. Dette var dog en relativ nem opgave.

## 2025-06-04

Tilføjet triangulering til modtagelse af sniffer data i callback funktionen.

Der er blevet tilføjet et diagram og et flowchart af projekten. 

Med stædighed og en halvhjerneblødning, fik vi løst problemerne fra i går. Nu køres der handshake i 30 sekunder, før en master bliver fundet, hvorefter alt data sendes til den. 
Ved at gennemgå opsætningen og få ryddet op, fik vi løst problemet og ligeledes stabiliteten. Pakker bliver ikke længere tabt. Løsningen var at sætte esp_now og esp_now_wifi og alm wifi op i den rigtige rækkefølge og ryddes op i hvem der registrede peers