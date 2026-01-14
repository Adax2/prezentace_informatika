## 1. Úvod
Tento dokument slouží jako doplňující textový materiál k prezentaci možnosti vývoje aplikací pro Android.

## 2. Co je Android

### Definice
Android je mobilní operační systém založený na jádru Linux, určený především pro zařízení s dotykovým ovládáním.

Je vyvíjen společností Google a distribuován jako:
- AOSP (Android Open Source Project – otevřená část)
- Google Android (AOSP + soukromé služby Google)

---

### Technická architektura Androidu
Android se skládá z několika vrstev:

#### Linux Kernel
- správa paměti
- správa procesů
- ovladače hardwaru

#### Native Libraries (C/C++)
- grafika (OpenGL, Vulkan)
- multimédia
- databáze (SQLite)

#### Android Runtime (ART)
- prostředí, ve kterém běží aplikace
- provádí Kotlin/Java kód
- nahrazuje klasickou JVM

#### Application Framework
- API pro práci s UI, senzory, sítí, úložištěm
- zde vývojář pracuje nejčastěji

#### Aplikace
- systémové i uživatelské aplikace

---

### Praktický význam pro vývojáře
- aplikace neběží přímo na Linuxu
- běží v řízeném prostředí (ART)
- systém:
  - hlídá paměť
  - ukončuje aplikace kvůli baterii
  - řídí oprávnění

Vývojář nemá plnou kontrolu nad během aplikace.

---

### Důsledek pro vývoj
- nutnost řešit životní cyklus aplikace
- nutnost ukládat stav
- nutnost reagovat na systémové události

---

## 3. Vývojové prostředí – Android Studio

### Definice
Android Studio je oficiální integrované vývojové prostředí (IDE) pro vývoj Android aplikací, vyvíjené a udržované společností Google.

Je postavené na IntelliJ IDEA a je optimalizované přímo pro potřeby Android ekosystému.

---

### Co je IDE
IDE (Integrated Development Environment) je software, který v jednom prostředí integruje:
- editor zdrojového kódu
- nástroje pro sestavení aplikace (build)
- ladění (debugging)
- testování
- správu závislostí

Android Studio obsahuje všechny tyto nástroje specificky přizpůsobené Android platformě.

---

### Hlavní komponenty Android Studia

#### 1. Editor kódu
- podpora jazyků:
  - Kotlin
  - Java
  - XML
  - C / C++
- automatické doplňování kódu
- kontrola chyb při psaní

#### 2. Gradle (build systém)
Gradle je nástroj pro sestavení aplikace.

Zajišťuje:
- stažení knihoven
- překlad zdrojového kódu
- vytvoření výsledného balíčku aplikace (.apk nebo .aab)

Vývojář:
- nepřekládá aplikaci ručně
- vše řídí konfiguračními soubory

#### 3. Emulator a Device Manager
- umožňuje spustit aplikaci bez fyzického telefonu
- simulace:
  - různých verzí Androidu
  - různých velikostí displejů
  - výkonově slabých i silných zařízení

---

### Praktický význam
Android Studio je:
- standard v průmyslu
- nástroj, se kterým se studenti setkají v praxi
- nutný pro publikaci aplikací do Google Play

---

### Shrnutí
- Android Studio = hlavní nástroj pro Android vývoj
- obsahuje vše potřebné od psaní kódu po testování
- bez Android Studia se reálný Android vývoj prakticky neobejde

---

## 4. Zásadní rozdíl: programovací jazyk vs. framework

### Programovací jazyk

#### Definice
Programovací jazyk určuje:
- syntaxi kódu
- datové typy
- práci s pamětí
- způsob provádění programu

Příklady jazyků používaných v Android vývoji:
- Kotlin
- Java
- C++
- Rust

---

### Framework

#### Definice
Framework je sada knihoven, nástrojů a pravidel, která:
- poskytuje hotové funkcionality
- určuje strukturu aplikace
- zjednodušuje opakující se úlohy

Framework:
- není samostatný jazyk
- je postaven nad konkrétním jazykem

---

### Praktický rozdíl

| Jazyk | Framework |
|------|-----------|
| Říká jak psát kód | Říká jak aplikaci stavět |
| Definuje syntaxi | Definuje strukturu |
| Neřeší UI automaticky | Často řeší UI, routing, stav |

---

### Příklady kombinací
- Android (nativně): Kotlin + Android SDK
- Flutter: Dart + Flutter framework
- React Native: JavaScript + React Native

---

### Shrnutí pro studenta
- jazyk = nástroj
- framework = konstrukční sada
- správná kombinace ovlivňuje rychlost i kvalitu vývoje
- 
## 5. Nativní vývoj Android aplikací

### Definice
Nativní vývoj znamená:
- vývoj aplikace přímo pro Android
- použití oficiálních API systému
- maximální integraci se systémem

---

### Používané jazyky
- Java (historicky)
- Kotlin (současný standard)

---

## 5.1 Nativní vývoj – Java (historie)

### Definice
Java byla první oficiální jazyk pro Android vývoj a dlouhá léta jediná možnost, jak Android aplikace psát.

---

### Současný stav
Používá se převážně pro:
- údržbu starších aplikací
- legacy systémy

Nové aplikace se v Javě vyvíjejí minimálně.

---

### Výhody
- stabilní a prověřený jazyk
- obrovské množství dokumentace
- velká komunita

---

### Nevýhody
- vysoká verbosita (hodně kódu)
- časté chyby typu NullPointerException
- pomalejší vývoj oproti Kotlinu

---

## 5.2 Nativní vývoj – Kotlin (současný standard)

### Definice
Kotlin je moderní staticky typovaný programovací jazyk, který běží na JVM (Java Virtual Machine) a je plně kompatibilní s Javou.

Od roku 2019 je oficiálně označen společností Google jako preferovaný jazyk pro Android vývoj („Kotlin First“ přístup).

---

### Vztah Kotlinu k Javě
Kotlin a Java:
- lze kombinovat v jednom projektu
- sdílejí stejné knihovny
- běží na stejném runtime (ART)

Kotlin nenahrazuje Javu, ale staví na jejích základech.
To umožnilo plynulý přechod starších projektů z Javy na Kotlin.

---

### Klíčové vlastnosti Kotlinu

#### 1. Stručnější syntaxe
- méně kódu pro stejnou funkcionalitu
- lepší čitelnost
- menší prostor pro chyby

V praxi:
- běžně o 30–40 % méně kódu než v Javě

---

#### 2. Null Safety

##### Co je problém null hodnot
V Javě může proměnná:
- odkazovat na objekt
- nebo být null

Přístup k null hodnotě způsobí:

NullPointerException

→ velmi častý důvod pádu Android aplikací.

---

##### Jak to řeší Kotlin
Kotlin rozlišuje typy:
- nullable (String?)
- non-null (String)

Překladač:
- nedovolí kód, který by mohl skončit chybou
- nutí vývojáře řešit prázdné hodnoty explicitně

Velký přínos pro stabilitu aplikací.

---

#### 3. Korutiny (Coroutines)

##### Definice
Korutiny jsou mechanismus pro asynchronní programování, který umožňuje:
- práci na pozadí (síť, databáze)
- bez blokování uživatelského rozhraní

---

##### Proč jsou důležité
Android aplikace:
- nesmí blokovat hlavní vlákno
- jinak přestanou reagovat

Korutiny:
- jsou čitelnější než klasické callbacky
- snižují složitost kódu

---

#### 4. Jetpack Compose (UI)

##### Definice
Jetpack Compose je moderní framework pro tvorbu uživatelského rozhraní, který:
- nahrazuje XML layouty
- používá čistě Kotlin kód
- je deklarativní

---

##### Praktický význam
- UI je definováno jako funkce
- UI se automaticky aktualizuje při změně stavu
- podobný přístup jako:
  - React
  - Flutter

Jednoznačný směr budoucího Android vývoje.

---

### Nevýhody Kotlinu
- o něco pomalejší kompilace
- větší nároky na paměť při sestavení
- nutnost naučit se nové koncepty

---

### Shrnutí pro studenta
- Kotlin = současný standard Android vývoje
- řeší hlavní slabiny Javy
- Jetpack Compose mění způsob tvorby UI
- pro nové projekty je Kotlin jednoznačná volba

---

## 6. Další jazyky používané v Android ekosystému

### 6.1 Rust

#### Definice
Rust je systémový programovací jazyk zaměřený na:
- vysoký výkon
- bezpečnou práci s pamětí
- prevenci chyb typu buffer overflow

---

#### Postavení v Androidu
Google postupně zavádí Rust do:
- systémových komponent Androidu
- bezpečnostně citlivých částí

---

#### Použití
- kryptografie
- bezpečnostní moduly
- výkonné knihovny

Ne pro běžné Android aplikace, ale pro kritické části systému.

---

### 6.2 Go (Golang)

#### Definice
Go je programovací jazyk vyvinutý Googlem, zaměřený na:
- jednoduchost
- vysoký výkon
- paralelní programování

---

#### Použití v Android vývoji
- experimentální frameworky (např. Gio)
- nástroje
- backendové služby

Nevhodný pro běžný vývoj uživatelských aplikací s komplexním UI.

---

## 7. Multiplatformní vývoj aplikací

### Definice
Multiplatformní vývoj znamená, že:
- jedna kódová základna
- je použita pro více operačních systémů
- typicky Android a iOS

Cílem je:
- snížit čas vývoje
- snížit náklady
- zjednodušit údržbu aplikace

---

### Základní princip
Místo psaní:
- jedné aplikace pro Android
- a druhé aplikace pro iOS

se píše:
- jedna aplikace
- kterou framework přeloží nebo interpretuje pro cílové platformy

Výsledkem je kompromis mezi rychlostí vývoje a mírou kontroly nad systémem.

---

## 7.1 Flutter (současný trend)

### Definice
Flutter je UI framework vyvinutý společností Google, který používá programovací jazyk Dart.

Je určen pro:
- Android
- iOS
- Web
- Desktop

---

### Jak Flutter funguje (technicky)
Flutter:
- nepoužívá nativní UI komponenty
- vykresluje celé uživatelské rozhraní sám
- pomocí vlastního grafického enginu (Skia)

To znamená:
- stejný vzhled na všech zařízeních
- nezávislost na nativních UI prvcích systému

---

### Programovací jazyk Dart

#### Definice
Dart je:
- objektově orientovaný jazyk
- vyvinutý Googlem
- optimalizovaný pro UI aplikace

---

#### Vlastnosti
- statické typování
- asynchronní programování
- jednoduchá syntaxe

---

### Výhody Flutteru
- jedna kódová základna
- rychlý vývoj
- Hot Reload:
  - okamžité zobrazení změn
  - bez restartu aplikace
- konzistentní vzhled UI

---

### Nevýhody Flutteru
- větší velikost výsledné aplikace
- nižší míra integrace se systémem
- nové funkce Androidu nejsou vždy dostupné ihned
- závislost na frameworku třetí strany

---

### Kdy dává Flutter smysl
- startupy
- MVP aplikace
- malé a střední týmy
- aplikace bez extrémních nároků na výkon

---

### Shrnutí
- Flutter = rychlý multiplatformní vývoj
- dobrý kompromis mezi výkonem a produktivitou
- ne vždy vhodný pro systémově náročné aplikace

---

## 7.2 React Native

### Definice
React Native je multiplatformní framework vyvinutý společností Meta (Facebook), založený na:
- JavaScriptu
- TypeScriptu
- knihovně React

---

### Jak React Native funguje
- aplikační logika běží v JavaScriptu
- UI komponenty jsou nativní
- komunikace probíhá přes tzv. bridge

---

### Výhody
- vhodné pro webové vývojáře
- sdílení kódu s webovou aplikací
- velká komunita

---

### Nevýhody
- složitější ladění
- problémy s výkonem u náročných aplikací
- závislost na JavaScript runtime

---

### Typické použití
- aplikace navazující na webové služby
- projekty, kde tým již zná React

---

## 7.3 .NET MAUI (dříve Xamarin)

### Definice
.NET MAUI je multiplatformní framework od Microsoftu založený na:
- jazyku C#
- platformě .NET

---

### Charakteristika
- silná integrace s Microsoft ekosystémem
- časté použití v korporátním prostředí
- méně rozšířený v Android komunitě

---

### Shrnutí
- vhodný pro firmy s existující .NET infrastrukturou
- méně častý v běžném Android vývoji

---

## 7.4 PWA – Progressive Web Apps

### Definice
PWA jsou:
- webové aplikace
- které se chovají jako mobilní aplikace

---

### Vlastnosti
- běží v prohlížeči
- lze „nainstalovat“ na zařízení
- omezený přístup k hardwaru

---

### Výhody a nevýhody

**Výhody:**
- žádná instalace z obchodu
- jednoduchý vývoj

**Nevýhody:**
- nízký výkon
- omezený přístup k systému
- nevhodné pro složité aplikace

---

### Shrnutí multiplatformního vývoje
- multiplatformní vývoj = kompromis
- Flutter je aktuálně nejvýraznější hráč
- neexistuje univerzální řešení pro všechny projekty

---

## 8. Vývoj zaměřený na výkon – NDK a hry

### Definice NDK
NDK (Native Development Kit) umožňuje:
- psát části Android aplikace v jazycích C a C++
- přistupovat nízkoúrovňově k hardwaru

---

### Typické použití
- hry
- zpracování videa a zvuku
- fyzikální simulace
- výpočetně náročné algoritmy

---

### Nevýhody NDK
- velmi složitý vývoj
- obtížné ladění chyb
- vyšší nároky na zkušenosti vývojáře

---

### Herní enginy

#### Unity
- jazyk: C#
- nejčastější nástroj pro Android hry
- není určen pro běžné aplikace

---

## 9. Shrnutí technologií

| Přístup | Jazyk | Typické použití |
|------|------|----------------|
| Nativní Android | Kotlin | Nejvyšší kvalita, plný přístup k systému |
| Flutter | Dart | Rychlý vývoj pro Android + iOS |
| React Native | JavaScript | Přechod z webu na mobil |
| NDK / Unity | C++ / C# | Hry, maximální výkon |
| PWA | Web | Jednoduché aplikace |

---

## 10. Problémy a výzvy Android vývoje

### 10.1 Rozmanitost
- tisíce typů zařízení
- různé velikosti displejů
- různé verze Androidu

---

### 10.2 Životní cyklus aplikace
- aplikace může být kdykoliv ukončena systémem
- nutnost ukládání stavu
- nutnost reagovat na systémové události

---

### 10.3 Oprávnění 
- přísná kontrola přístupu:
  - poloha
  - kamera
  - soubory
- nutnost žádat uživatele o souhlas

---

### 10.4 Bezpečnost
- ochrana proti reverznímu inženýrství
- práce s citlivými daty
- šifrování

---

## Závěrečné shrnutí
- Android vývoj nabízí mnoho přístupů
- neexistuje univerzální řešení
- správná volba technologie závisí na:
  - typu aplikace
  - týmu
  - požadavcích na výkon
