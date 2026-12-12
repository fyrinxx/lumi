# Aplikácia pre detských psychológov – LUMI

## 1. O projekte

Cieľom projektu je vytvoriť interaktívnu aplikáciu určenú pre detských psychológov, ktorá podporí organizáciu práce s klientmi, evidenciu sedení a uchovávanie výstupov z aktivít realizovaných počas sedení.

Aplikácia bude mať dve hlavné prostredia:

- **Prostredie psychológa** – správa klientov, sedení, odborných poznámok a výstupov z aktivít.
- **Prostredie dieťaťa** – jednoduché a intuitívne rozhranie s interaktívnymi aktivitami.

Aplikácia bude slúžiť ako podporný nástroj. Nebude samostatne stanovovať diagnózy ani automaticky psychologicky interpretovať výber zvierat, farieb alebo kresby. Odborné vyhodnotenie zostáva v kompetencii psychológa.

## 2. Použité technológie

Plánované technológie:

- **Swift** – hlavný programovací jazyk.
- **SwiftUI** – tvorba používateľského rozhrania pre iPadOS.
- **PencilKit** – kresliaca plocha.
- **Swift Concurrency** – asynchrónne operácie a ich rušenie.
- **SwiftData** – ukladanie údajov a vzťahov medzi modelmi priamo v aplikácii.
- **LocalAuthentication** – systémové biometrické overenie pomocou Face ID a prípadný záložný spôsob overenia zariadenia.
- **Keychain** – bezpečné uchovávanie citlivých prihlasovacích údajov a tokenov.
- **XCTest** – jednotkové a integračné testovanie.
- **Firebase Authentication alebo Supabase Auth** – plánovaná externá služba na registráciu účtov, overenie e-mailovej adresy a obnovu hesla; konkrétna služba bude vybraná počas implementácie.

Aplikácia je plánovaná ako natívna iPad aplikácia. Nepočíta sa s vlastným serverom, home serverom, samostatným backendom ani databázovým serverom. Na správu používateľských účtov sa môže použiť externá autentifikačná služba, ktorá zabezpečí registráciu a prihlasovanie. Samotné údaje klientov, sedení a výstupov budú ukladané lokálne pomocou SwiftData.

Použitie jazyka Swift namiesto C# a natívneho rozhrania SwiftUI namiesto požadovanej platformy musí byť schválené priamo Vami. Swift podporuje objektovo orientovaný návrh prostredníctvom tried, zapuzdrenia, protokolov a polymorfizmu.

## 3. Funkcionalita aplikácie

### 3.1 Prostredie psychológa

Psychológ bude mať k dispozícii:
- registráciu účtu pomocou profesionálnej e-mailovej adresy a hesla,
- potvrdenie e-mailovej adresy a možnosť obnovy hesla,
- nastavenie vlastného PIN kódu na odomykanie aplikácie,
- možnosť aktivovať prihlasovanie pomocou Face ID,
- možnosť zostať prihlásený v aplikácii,
- uzamknutie a opätovné odomknutie psychologického rozhrania,
- vytváranie, zobrazovanie a úpravu klientov,
- vytváranie a správu jednotlivých sedení,
- pridávanie súkromných odborných poznámok,
- zobrazovanie výstupov aktivít dieťaťa,
- prezeranie histórie sedení konkrétneho klienta,
- vyhľadávanie, filtrovanie a triedenie záznamov,
- štatistiky a súhrnné prehľady,
- spúšťanie exportov a sledovanie stavu úloh na pozadí.

#### Registrácia a prihlasovanie psychológa

Pri prvej registrácii si psychológ vytvorí účet pomocou profesionálnej e-mailovej adresy a hesla. E-mailová adresa bude overená prostredníctvom zvolenej autentifikačnej služby.

Po prvom prihlásení si psychológ bude môcť nastaviť vlastný PIN kód, aktivovať Face ID a rozhodnúť sa, či chce zostať prihlásený. Pri ďalších otvoreniach aplikácie bude možné použiť Face ID alebo PIN podľa zvolených nastavení. Ak Face ID nebude dostupné alebo overenie zlyhá, aplikácia ponúkne PIN ako alternatívny spôsob odomknutia. Pri zabudnutí prihlasovacích údajov bude možné obnoviť prístup prostredníctvom e-mailu.

### 3.2 Prostredie dieťaťa

Detské prostredie bude navrhnuté s dôrazom na jednoduchosť, prehľadnosť a intuitívne ovládanie.

#### Výber zvierat

Dieťa si bude môcť vyberať z ilustrovaných kariet zvierat. Po výbere sa karta zväčší a zobrazí sa jej jednoduchý opis. Dieťa bude môcť vysvetliť, prečo si dané zviera vybralo.

#### Kresliaca plocha

Kresliaca plocha bude obsahovať:

- výber farieb,
- nastavenie hrúbky štetca,
- gumu,
- možnosť vymazať kresbu,
- uloženie kresby k aktuálnemu sedeniu.

#### Farebná guľa

Dieťa bude môcť vytvárať vlastné farebné kompozície výberom a kombinovaním farieb. Výslednú kompozíciu bude možné uložiť k aktuálnemu sedeniu.

Aplikácia nebude automaticky priraďovať farbám ani výberom zvierat psychologický význam.

### 3.3 Uzamknutie detského rozhrania

Pri používaní detského prostredia bude mať psychológ možnosť uzamknúť prístup k svojmu rozhraniu. Pri návrate z detského prostredia do psychologickej časti bude potrebné opätovné overenie totožnosti.

- Primárnym spôsobom overenia môže byť Face ID.
- Ak Face ID nebude dostupné alebo overenie zlyhá, aplikácia ponúkne PIN kód.
- Po úspešnom overení sa sprístupní psychologické rozhranie.
- Bez overenia nebude možné otvoriť odborné poznámky, históriu sedení ani správu klientov.

Uzamknutie bude využívať rovnaké bezpečnostné nastavenia ako prístup psychológa do aplikácie. Nejde o samostatný druhý používateľský účet.

## 4. Dátový model

Plánované základné entity:

| Entita | Popis |
|---|---|
| `Psychologist` | Používateľský profil psychológa a väzba na autentifikačný účet |
| `Client` | Evidovaný klient |
| `Session` | Jednotlivé sedenie klienta |
| `Drawing` | Kresba vytvorená počas sedenia |
| `AnimalSelection` | Výber zvierat dieťaťom |
| `ColorComposition` | Farebná kompozícia vytvorená dieťaťom |
| `ProfessionalNote` | Odborná poznámka psychológa |
| `BackgroundJob` | Úloha na pozadí vrátane typu, stavu, identifikátora a výsledku spracovania |

Údaje potrebné na autentifikáciu, ako napríklad heslo alebo autentifikačné tokeny, nebudú ukladané ako bežné polia modelu `Psychologist`. Ich správu zabezpečí autentifikačná služba a citlivé lokálne údaje budú uchovávané v Keychain.

### Vzťahy medzi entitami

- Jeden psychológ môže spravovať viacerých klientov.
- Jeden klient môže mať viacero sedení.
- Jedno sedenie môže obsahovať viacero kresieb.
- Jedno sedenie môže obsahovať viacero výberov zvierat.
- Jedno sedenie môže obsahovať viacero farebných kompozícií.
- Jedno sedenie môže obsahovať odborné poznámky.
- Úlohy na pozadí budú evidované samostatne a podľa potreby prepojené s exportovaným sedením.

Konkrétna implementácia vzťahov a pravidiel mazania bude určená pri návrhu databázy.

## 5. Doménové pravidlá

Aplikácia bude dodržiavať tieto pravidlá:

1. Ukončené sedenie nie je možné upravovať ani dopĺňať, pokiaľ ho psychológ opätovne neotvorí.
2. Psychológ môže pristupovať iba ku klientom, ktorých spravuje.
3. Každá aktivita musí byť priradená ku konkrétnemu sedeniu a klientovi.
4. Sedenie nie je možné ukončiť bez vyplnenia povinných údajov.
5. K psychologickému rozhraniu a citlivým údajom sa používateľ dostane až po úspešnom overení.

Pravidlá budú kontrolované v doménovej alebo aplikačnej vrstve, nie iba v používateľskom rozhraní. Keďže údaje klientov budú v navrhovanej verzii uložené lokálne, pravidlo prístupu ku klientom sa bude uplatňovať v rámci lokálneho profilu psychológa. Externá autentifikačná služba bude slúžiť na správu účtu a overenie identity, nie na ukladanie terapeutických záznamov.

## 6. Architektúra aplikácie

Projekt bude rozdelený na samostatné vrstvy:

- **Presentation Layer** – používateľské rozhranie vytvorené pomocou SwiftUI.
- **Application Layer** – aplikačné služby a spracovanie používateľských požiadaviek.
- **Domain Layer** – doménové entity, protokoly a pravidlá.
- **Data Layer** – práca s údajmi a ich ukladanie pomocou SwiftData.

Závislosti budú odovzdávané cez inicializátory (constructor injection), aby aplikačná logika nebola priamo závislá od konkrétnej implementácie úložiska alebo používateľského rozhrania.

Pre splnenie objektovo orientovaného návrhu sa plánuje vytvoriť vlastný protokol pre úložisko a aspoň dve jeho použité implementácie, napríklad produkčné úložisko založené na SwiftData a testovacie úložisko pracujúce v pamäti. Kód bude pracovať s protokolovým typom a volať implementáciu polymorfne. Konkrétne triedy a názvy budú doplnené po implementácii.

## 7. Pokročilé programátorské koncepty

Nasledujúce koncepty budú implementované ako súčasť aplikačnej logiky, nie iba formálne uvedené v dokumentácii.

### 7.1 Generiká

Bude vytvorený vlastný generický typ alebo metóda, ktorá bude reálne použitá minimálne s dvoma rôznymi typmi, napríklad `Client` a `Session`.

Plánovaný príklad návrhu:

- generické úložisko alebo pomocná služba s obmedzením na identifikovateľné modely,
- použitie tej istej generickej implementácie pre klientov aj sedenia.

### 7.2 Protokoly, delegáti a udalosti

Bude vytvorený vlastný protokol s minimálne dvoma implementáciami, ktoré budú používané cez spoločné rozhranie.

Požiadavka na delegáta alebo udalosť bude riešená jedným z týchto spôsobov:

- vlastným protokolom delegáta a metódou, ktorá prijíma delegáta, alebo
- vlastným mechanizmom udalostí s registráciou odberateľa a reálnym vyvolaním udalosti.

Samotné použitie closures bez delegáta alebo vlastnej udalosti sa nebude považovať za splnenie tejto požiadavky.

### 7.3 Spracovanie kolekcií – ekvivalenty LINQ

Na filtrovanie, triedenie, projekciu a agregáciu údajov sa využijú štandardné operácie Swift nad kolekciami:

- `filter` – filtrovanie klientov alebo sedení podľa zadaných podmienok,
- `sorted(by:)` – triedenie napríklad podľa dátumu sedenia,
- `map` – vytvorenie zjednodušeného prehľadu alebo DTO,
- `reduce` / `reduce(into:)` – výpočet súhrnných hodnôt,
- `Dictionary(grouping:by:)` – zoskupenie sedení napríklad podľa klienta alebo mesiaca,
- `mapValues` – výpočet agregovaných hodnôt pre jednotlivé skupiny.

Tieto operácie budú použité vo funkciách, ktoré majú význam pre používateľa, napríklad vo filtrovaní histórie a v reportoch. Ide o natívne Swift ekvivalenty typických operácií LINQ; nejde o použitie knižnice LINQ. Uznanie ekvivalentu v rámci zadania je potrebné potvrdiť s vyučujúcim.

### 7.4 Asynchrónnosť a rušenie operácií

Asynchrónne operácie budú použité pri reálnych operáciách, napríklad pri exporte dát sedenia a kresieb, spracovaní väčších súborov alebo pri generovaní súhrnných prehľadov. Konkrétne použitie bude zvolené tak, aby išlo o skutočnú asynchrónnu prácu, nie iba o umelé oneskorenie.

Plánované nástroje:

- `async` a `await` na asynchrónne volanie,
- `Task` na spustenie a správu asynchrónnej práce,
- `Task.cancel()` na požiadavku na zrušenie úlohy,
- `Task.isCancelled` alebo `Task.checkCancellation()` na kontrolu zrušenia,
- podľa potreby `withTaskCancellationHandler` na reakciu na zrušenie.

Operácie budú navrhnuté tak, aby zrušenie vedeli rešpektovať; samotné zavolanie `cancel()` bez kontroly zrušenia v práci nestačí.

## 8. Plánovaný bonus – variant B, ekvivalent pre Swift

Ako preferovaný bonusový variant by som chcela **variant B – spracovanie úloh na pozadí**. Pôvodné zadanie opisuje tento variant v kontexte API/Blazor aplikácie. Keďže projekt navrhujem ako natívnu aplikáciu pre iPad v jazyku Swift, chcela by som požiadať o možnosť implementovať funkčne ekvivalentné riešenie pomocou natívnych technológií SwiftData a Swift Concurrency bez potreby vlastného servera.

### Navrhovaná funkcionalita v aplikácii

Úlohy na pozadí budú využité napríklad pri exporte dát sedenia a kresieb do súhrnného súboru. Psychológ bude môcť spustiť export a sledovať jeho stav v samostatnom prehľade úloh.

Navrhovaný ekvivalent jednotlivých požiadaviek variantu B:

| Požiadavka bonusu B | Navrhované riešenie v Swift |
|---|---|
| Trvalé úlohy na pozadí a ich stav | Vlastný model `BackgroundJob` uložený cez SwiftData; evidencia typu úlohy, vstupných údajov, stavu, dátumu vytvorenia a výsledku/chyby |
| Obmedzenie súbežného spracovania | Vlastný `JobQueue`/worker riadený cez Swift Concurrency, ktorý povoľuje spracovanie najviac stanoveného počtu úloh naraz |
| Zrušenie čakajúcej alebo práve vykonávanej úlohy | Zrušenie úlohy vo fronte a kooperatívne rušenie bežiacej úlohy pomocou `Task.cancel()` a kontrol `Task.checkCancellation()` |
| Obnovenie po opätovnom spustení aplikácie | Pri spustení aplikácie sa načítajú uložené úlohy; nedokončené úlohy sa podľa svojho stavu bezpečne vrátia do frontu alebo označia na opätovné spracovanie |
| Idempotencia a zabránenie duplicitám | Každá úloha bude mať stabilný identifikátor alebo jedinečný kľúč požiadavky; opakované spustenie rovnakej požiadavky nevytvorí duplicitný výstup |

### Plánované technológie a komponenty

- `SwiftData` – trvalé uloženie frontu úloh a ich stavov.
- `Swift Concurrency` (`Task`, `TaskGroup`, `actor`) – riadenie asynchrónneho spracovania a bezpečný prístup k frontu.
- `BackgroundJob` – model jednej úlohy vrátane jej stavu.
- `JobQueue` – správa čakajúcich úloh, limitu súbežnosti a ich spúšťania.
- `ExportService` – vykonanie konkrétnej práce, napríklad exportu dát sedenia a kresieb.

Front úloh bude ukladať údaje potrebné na opätovné vykonanie úlohy, nie samotný objekt `Task`. Po opätovnom spustení aplikácie sa podľa uloženého stavu vytvorí nová úloha. Samotný `TaskGroup` automaticky nezaručuje limit súbežnosti; ten bude zabezpečovať vlastný worker pool alebo riadený front.

iPadOS obmedzuje vykonávanie aplikácie po jej uspaní alebo ukončení. Návrh preto počíta s uložením stavu a obnovením nedokončených úloh pri ďalšom spustení aplikácie. Nepredpokladá nepretržité vykonávanie ľubovoľných úloh po zatvorení aplikácie.

## 9. Ochrana údajov a prístup do aplikácie

Aplikácia bude pracovať s citlivými údajmi detí, preto bude ochrana prístupu a uložených informácií súčasťou návrhu.

- Registrácia a správa používateľského účtu budú zabezpečené autentifikačnou službou.
- Prihlasovacie tokeny a ďalšie citlivé lokálne údaje budú uchovávané v iOS Keychain.
- Face ID bude implementované prostredníctvom LocalAuthentication.
- PIN bude slúžiť ako alternatívny spôsob odomknutia; jeho bezpečné uloženie bude riešené tak, aby sa neukladal ako obyčajný text.
- Psychologické rozhranie bude uzamknuté pri prechode do detského prostredia a na návrat bude potrebné opätovné overenie.
- Terapeutické záznamy a výstupy budú ukladané lokálne pomocou SwiftData; nebudú automaticky odosielané do autentifikačnej služby.
- Export údajov bude spúšťať psychológ a aplikácia mu zobrazí stav exportu.

Konkrétne nastavenia ochrany lokálnych súborov, záloh a prístupu k zariadeniu budú overené počas implementácie. Tento návrh sám osebe nepredstavuje potvrdenie súladu s konkrétnymi právnymi alebo bezpečnostnými štandardmi; tie by bolo potrebné posúdiť samostatne podľa spôsobu reálneho používania aplikácie.

## 10. Testovanie

Projekt bude obsahovať jednotkové a integračné testy vytvorené pomocou XCTest.

Plánované oblasti testovania:

1. vytvorenie a úprava klienta,
2. vytvorenie a ukončenie sedenia,
3. zákaz úpravy ukončeného sedenia,
4. kontrola prístupu psychológa ku klientom,
5. ukladanie a načítavanie výstupov aktivít,
6. filtrovanie a triedenie záznamov,
7. zaradenie úlohy do frontu a zmena jej stavu,
8. dodržanie limitu súbežne spracovávaných úloh,
9. zrušenie čakajúcej a bežiacej úlohy,
10. obnovenie nedokončenej úlohy po opätovnom spustení aplikácie,
11. ochrana pred duplicitným vykonaním exportu.

Cieľom je vytvoriť minimálne päť zmysluplných testov. Konkrétne testy a výsledky budú doplnené po implementácii.

## 11. Spustenie projektu

Presné požiadavky a postup spustenia budú doplnené po vytvorení a konfigurácii projektu.

Plánované prostredie:

- macOS s nainštalovaným Xcode,
- Swift a SwiftUI,
- iPad simulátor alebo kompatibilné iPad zariadenie.

Aplikácia bude ukladať terapeutické údaje lokálne pomocou SwiftData. Na registráciu a overenie používateľského účtu bude potrebné nakonfigurovať zvolenú autentifikačnú službu. Po dokončení konfigurácie budú uvedené presné kroky na spustenie aplikácie a prípravu vzorových dát.

## 12. Demonštračný scenár

Plánovaný demonštračný scenár:

1. Psychológ si vytvorí účet pomocou profesionálnej e-mailovej adresy a hesla.
2. Potvrdí e-mail a nastaví si PIN a prípadne Face ID.
3. Vytvorí nového klienta.
4. Vytvorí nové sedenie pre daného klienta.
5. Dieťa otvorí detské prostredie.
6. Vyberie zvieratá a vytvorí farebnú kompozíciu.
7. Vytvorí kresbu pomocou kresliacej plochy.
8. Výstupy sa uložia k aktuálnemu sedeniu.
9. Psychológ uzamkne detské prostredie a pri návrate sa overí pomocou Face ID alebo PIN-u.
10. Otvorí detail sedenia, prezrie si uložené výstupy, doplní odbornú poznámku a ukončí sedenie.
11. Psychológ spustí export výstupov sedenia a sleduje stav úlohy v prehľade úloh.

## 13. Mapovanie kritérií zadania na implementáciu

| Kritérium | Plánované riešenie |
|---|---|
| Funkcionalita a doménová logika | Správa klientov, sedení a aktivít; doménové pravidlá; registrácia a zabezpečený prístup do rozhraní |
| Objektovo orientovaný návrh | Doménové modely, vlastný protokol, dve implementácie, polymorfné volanie a oddelené vrstvy s Dependency Injection |
| Generiká a delegáti/udalosti | Vlastný generický typ alebo metóda použitá s `Client` a `Session`; vlastný delegát alebo udalosť s odberateľom |
| LINQ / spracovanie kolekcií | `filter`, `sorted(by:)`, `map`, `reduce`, `Dictionary(grouping:by:)`, `mapValues` |
| Persistencia | SwiftData; zachovanie vzťahov medzi modelmi a ošetrenie chýb čítania a zápisu |
| Asynchrónnosť | Reálne asynchrónne spracovanie/export a kooperatívne rušenie úloh cez Swift Concurrency |
| Testovanie | Minimálne päť zmysluplných unit/integration testov cez XCTest |
| Dokumentácia | README, návod na spustenie, vzorové dáta, demo scenár a mapa kritérií na kód |
| Bonus B (+10) – návrh ekvivalentu | Trvalý front úloh cez SwiftData, riadenie limitu súbežnosti a rušenia cez Swift Concurrency, obnova po opätovnom spustení a ochrana pred duplicitami; potrebné schválenie vyučujúcim |

Konkrétne názvy súborov, tried, metód a výsledky testov budú doplnené po vytvorení a overení implementácie.
