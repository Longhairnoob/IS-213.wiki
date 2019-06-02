Prosjektet er klart til nedlasting, og du trenger bare Xcode for å laste ned, og begynne å videreutvikle om du ønsker. Alle swift-filer ligger i prosjektmappen. 
For å få tilgang til databasefunksjoner må du laste ned og installere [Cocoapods](https://cocoapods.org/) og installere relevante pods (disse er deklarert i Podfile). 
Du kan også knytte prosjektet til en egen database via Firebase, om ønskelig.

# Setup
## 1. Installer Xcode via appstore.
* Åpne App Store
* Søk etter Xcode
* Last ned Xcode 
* Kjør Xcode

## 2. Installer Cocoapods.

Cocoapods er bygget med Ruby, og kan installeres direkte via macOS. Les mer om Cocoapods [her](https://cocoapods.org/about)

kjør Ruby-kommando for inatallasjon:
`$ sudo gem install cocoapods`

Dette sørger for at du har cocoapods installert og klar på maskinen. Deretter naviger til prosjektmappen.
Sørg for at Podfile ligger i samme mappe som prosjektfilen.

![](https://i.imgur.com/TO2u8qw.png)

Deretter kjør kommando: `$ pod install`

Dette installerer pods deklarert i podfile, og oppretter en ny workspace-fil med integrerte pods. For videre utikling bruk .xcodeproj filen.


Prosjektet er nå ferdig installert, og klart for testing, eller videre utvikling.

## Database setup (Valgfritt)
Prosjektet har allerede en integrert firebase database. Denne er knyttet opp mot en privat google konto, så om du ønsker å ha tilgang til databasen selv for testing, eller bare for å holde informasjon privat kan du sette opp en egen database-connection med din egen google konto.

Prosjektet bruker Firebase som database les mer om Firebase [her](https://firebase.google.com/)

Du kan finne guide til oppsett og bruk av firebase under
[Firebase docs](https://firebase.google.com/docs/database)

1. ### Lag ditt eget firebase prosjekt

Logg inn med din google konto i [Firebase konsollen](Https://console.firebase.google.com), velg "Nytt Prosjekt", og velg et navn på prosjektet.

2. ### Registrer prosjektet mot Firebase

I prosjektoversikten velg iOS ikonet og følg anvisningene fra firebase. 

Skriv inn prosjektets bundle ID, dette finner du her:

![](https://cocoacasts.s3.amazonaws.com/what-are-app-ids-and-bundle-identifiers/figure-project-configuration-1.jpg)

I dette tilfellet er bundle ID'en com.cocoacasts.Memos. Dette kan du endre selv om du ønsker.

3. ### Last ned Firebase konfigureringsfil

I Firebase konsollen, klikk `Download GoogleService-Info.plist` og erstatt denne filen med .plist filen som allerede ligger i prosjektet

Du har nå knyttet din egen databasekonsoll opp mot prosjektet, og har full kontroll over egne data. Lykke til!
