# Tehtävä 1: Encapsulation ja Access Modifiers

## Tavoite

Tämän tehtävän jälkeen osaat:
- Käyttää access modifiereitä oikein (private, public, protected, internal)
- Toteuttaa kapselointia (encapsulation)
- Validoida dataa propertyjien avulla
- Ymmärtää miksi data pitää suojata

## 📚 Teoria-aineisto

Ennen tehtävän aloittamista, tutustu:
- [Encapsulation (Kapselointi)](https://github.com/xamk-mire/Xamk-wiki/blob/main/C%23/fin/02-OOP-Concepts/Encapsulation.md)
- [Access Modifiers](https://github.com/xamk-mire/Xamk-wiki/blob/main/C%23/fin/00-Basics/Access-Modifiers.md)
- [What is OOP?](https://github.com/xamk-mire/Xamk-wiki/blob/main/C%23/fin/02-OOP-Concepts/What-is-OOP.md)

---

## Kuvaus

Luot pelinhallintajärjestelmän ensimmäisen luokan: `Game`. Tämä luokka edustaa yhtä peliä ja sisältää pelin perustiedot kuten nimen, hinnan ja julkaisuvuoden.



## Vaatimukset

Luo uusi projekti/solution repoon (nimeä se GameLibrarySystem), jonka latasit ja tee sinne alla oleva projektirakenne.

Projektirakenne

Luo seuraava rakenne projektiisi:

```
GameLibrarySystem/
│
├── Program.cs              # Pääohjelma - testauskoodia
│
└── Models/                 # Kansio luokille (Models = Tietomallit)
    └── Game.cs            # Game-luokka kapseloinnilla
```

**Miksi näin?**
- `Program.cs` - Sisältää Main-metodin, testaa Game-luokkaa
- `Models/` - Kaikki tietomallit omaan kansioon (hyvä käytäntö)
- `Game.cs` - Yksi luokka per tiedosto (selkeää!)

**Namespace-rakenne:**
```csharp
// Game.cs
namespace GameLibrarySystem.Models
{
    public class Game
    {
        // ... Osa 1 & 2 koodi tähän
    }
}

// Program.cs
using GameLibrarySystem.Models; // Käytä Models-kansion luokkia

namespace GameLibrarySystem
{
    class Program
    {
        static void Main(string[] args)
        {
            // Testaa Game-luokkaa
        }
    }
}
```

**Luonti komentoriviltä:**J

Jos haluat luoda uuden ilman käyttöliittymää

```bash
# 1. Luo projekti
dotnet new console -n GameLibrarySystem
cd GameLibrarySystem

# 2. Luo Models-kansio
mkdir Models

# 3. Luo Game.cs tiedosto Models-kansioon
# (Visual Studiossa: Right click Models → Add → Class → "Game.cs")
```

---


### Osa 1: Perus-Game luokka

Luo `Game` luokka joka sisältää:

**Private kentät:** (Joita propertyt mutatoi ja palauttaa)
- `title` (string) - Pelin nimi
- `price` (decimal) - Pelin hinta
- `releaseYear` (int) - Julkaisuvuosi
- `rating` (double) - Arvosana 0-10

**Public propertyt (get/set):** (Katso alempaa vielä, miten tehdä propertyt, joilla on backing field)
- `Title` - Pelin nimi
  - **Validointi:** Ei voi olla tyhjä tai null
  - **Virhe:** Heitä `ArgumentException` jos tyhjä tai null
  
- `Price` - Pelin hinta
  - **Validointi:** Ei voi olla negatiivinen
  - **Virhe:** Heitä `ArgumentOutOfRangeException` jos negatiivinen
  
- `ReleaseYear` - Julkaisuvuosi
  - **Validointi:** 1970-2030 välillä
  - **Virhe:** Heitä `ArgumentOutOfRangeException` jos ei välillä 1970-2030
  
- `Rating` - Arvosana
  - **Validointi:** 0-10 välillä
  - **Virhe:** Heitä `ArgumentOutOfRangeException` jos ei välillä 0-10

**Public read-only property:**
- `AgeInYears` (get) - Laske pelin ikä vuosina (nykyinen vuosi - julkaisuvuosi)

**Konstruktori:**
```csharp
public Game(string title, decimal price, int releaseYear)
{
    // Aseta arvot käyttäen propertyja (validointi tapahtuu automaattisesti)
}
```

**Metodit:**
```csharp
// Tulostaa pelin tiedot
public void DisplayInfo()

// Palauttaa onko peli kallis (yli 40€)
public bool IsExpensive()

// Palauttaa onko peli uusi (alle 2 vuotta vanha)
public bool IsNew()
```


---

### Kapselointi pelkkiä propertyjä käyttämällä

**Ongelma ilman kapselointia:**
```csharp
// ❌ Ilman suojausta
public class Game
{
    public string title;
    public decimal price;
}

Game game = new Game();
game.price = -50;  // ❌ Virheellinen hinta! Ei mitään estä tätä.
game.title = "";   // ❌ Tyhjä nimi! Ei validointia.
```

**Ratkaisu kapseloinnilla ja exceptioneilla:**
```csharp
// ✅ Kapselointi suojaa ja ilmoittaa virheistä
public class Game
{
    private decimal price;
    
    public decimal Price
    {
        get { return price; }
        set 
        { 
            if (value < 0)
                throw new ArgumentOutOfRangeException(nameof(value), 
                    "Hinta ei voi olla negatiivinen");
            price = value;
        }
    }
}

Game game = new Game();
game.Price = -50;  // ✅ Heittää selkeän virheen - ohjelma kaatuu!
```

**Tärkeää:** Exceptionit tekevät virheet näkyviksi **kehitysvaiheessa**. Ohjelma kaatuu ja näyttää selkeän virheviestin → kehittäjä korjaa bugin. Tämä on "**fail fast**" -periaate: virheet havaitaan heti, ei piiloteta. Sekä voidaan kirjoittaa testit myös näille skenaarioille helpommin

---

### Osa 2: Demonstroi Access Modifierit

Lisää luokkaan:

**Protected kenttä:**
```csharp
protected string genre; // Subluokat voivat käyttää
```

**Internal kenttä:**
```csharp
internal string developerId; // Sama assembly voi käyttää
```

**Private metodi:**
```csharp
private decimal CalculateTax()
{
    return Price * 0.24m; // ALV 24%
}
```

**Public metodi joka käyttää private metodia:**
```csharp
public decimal GetPriceWithTax()
{
    return Price + CalculateTax();
}
```

---



## Testaus

Luo `Program.cs` jossa testaat luokkaa:

```csharp
class Program
{
    static void Main(string[] args)
    {
        Console.WriteLine("=== TEHTÄVÄ 1: Encapsulation ja Access Modifiers ===\n");

        // Testi 1: Normaali peli
        Console.WriteLine("--- Testi 1: Normaali peli ---");
        Game game1 = new Game("The Witcher 3", 29.99m, 2015);
        game1.Rating = 9.5;
        game1.DisplayInfo();
        Console.WriteLine($"Kallis? {game1.IsExpensive()}");
        Console.WriteLine($"Uusi? {game1.IsNew()}");
        Console.WriteLine($"Hinta ALV:lla: {game1.GetPriceWithTax():C}\n");

        // Testi 2: Toinen toimiva peli
        Console.WriteLine("--- Testi 2: Kallis peli ---");
        Game game2 = new Game("Cyberpunk 2077", 59.99m, 2020);
        game2.Rating = 8.5;
        game2.DisplayInfo();
        Console.WriteLine($"Kallis? {game2.IsExpensive()}");
        Console.WriteLine($"Uusi? {game2.IsNew()}\n");

        // Testi 3: Uusi halpa peli
        Console.WriteLine("--- Testi 3: Uusi indie-peli ---");
        Game game3 = new Game("Hollow Knight", 14.99m, 2023);
        game3.Rating = 9.8;
        game3.DisplayInfo();
        Console.WriteLine($"Ikä: {game3.AgeInYears} vuotta\n");

        Console.WriteLine("✓ Kaikki testit toimivat!");
        
        // HUOM! Testaa validointi kommentoimalla nämä pois yksi kerrallaan:
        // Game invalid1 = new Game("Test", -10m, 2023);        // Heittää: ArgumentOutOfRangeException
        // Game invalid2 = new Game("Test", 50m, 2050);         // Heittää: ArgumentOutOfRangeException
        // Game invalid3 = new Game("", 30m, 2020);             // Heittää: ArgumentException
        // game1.Rating = 15;                                   // Heittää: ArgumentOutOfRangeException
    }
}
```

> **Tärkeää:** Kun validointi heittää exceptionin, ohjelma kaatuu ja näyttää selkeän virheviestin. Tämä on **tarkoituksellista** - bugit pitää korjata, ei piilottaa!

---

## Odotettu tulos

```
=== TEHTÄVÄ 1: Encapsulation ja Access Modifiers ===

--- Testi 1: Normaali peli ---
Peli: The Witcher 3
Hinta: 29,99 €
Julkaisuvuosi: 2015
Ikä: 9 vuotta
Arvosana: 9,5/10
Kallis? False
Uusi? False
Hinta ALV:lla: 37,19 €

--- Testi 2: Kallis peli ---
Peli: Cyberpunk 2077
Hinta: 59,99 €
Julkaisuvuosi: 2020
Ikä: 4 vuotta
Arvosana: 8,5/10
Kallis? True
Uusi? False

--- Testi 3: Uusi indie-peli ---
Peli: Hollow Knight
Hinta: 14,99 €
Julkaisuvuosi: 2023
Ikä: 1 vuotta
Arvosana: 9,8/10
Ikä: 1 vuotta

✓ Kaikki testit toimivat!
```

### Virheelliset arvot

Jos testaat virheellisiä arvoja (poista kommentit), ohjelma kaatuu:

```
Unhandled exception. System.ArgumentOutOfRangeException: Hinta ei voi olla negatiivinen (Parameter 'value')
   at GameLibrarySystem.Game.set_Price(Decimal value)
   at GameLibrarySystem.Program.Main(String[] args)
```

**Tämä on hyvä asia!** Exception pysäyttää ohjelman ja pakottaa korjaamaan bugin.

---

## Vinkit

### Jos et tiedä mistä aloittaa:
1. Luo ensin tyhjä `Game` luokka
2. Lisää private kentät
3. Lisää yksi property kerrallaan
4. Testaa jokainen property erikseen

### Access Modifierit:
- **private** - Vain tämä luokka näkee
- **protected** - Tämä luokka ja aliluokat näkevät
- **internal** - Sama assembly näkee
- **public** - Kaikki näkevät

### Property validointi exceptioneilla:
```csharp
public decimal Price
{
    get { return price; }
    set 
    { 
        if (value < 0)
            throw new ArgumentOutOfRangeException(nameof(value), 
                "Hinta ei voi olla negatiivinen");
        price = value;
    }
}
```

### Eri exceptionien käyttö:
```csharp
// Arvo ei sallitulla alueella
throw new ArgumentOutOfRangeException(nameof(value), "Syy");

// Tyhjä tai null string
if (string.IsNullOrWhiteSpace(value))
    throw new ArgumentException("Nimi ei voi olla tyhjä", nameof(value));

// Null arvo
if (value == null)
    throw new ArgumentNullException(nameof(value));
```

### Milloin käyttää try-catch?

**EI tarvita** validointitesteissä:
- Kehitysvaiheessa haluat että virheet kaatavat ohjelman
- Näet heti mistä bugi tulee
- "Fail fast" - virheet korjataan, ei piilotetaan

**Tarvitaan** käyttäjän syötteissä:
```csharp
// Käyttäjä syöttää hinnan - tämä voi epäonnistua
string input = Console.ReadLine();
try 
{
    decimal price = decimal.Parse(input);
    game.Price = price;
}
catch (FormatException)
{
    Console.WriteLine("Virheellinen hinta, yritä uudelleen");
}
catch (ArgumentOutOfRangeException ex)
{
    Console.WriteLine($"Virhe: {ex.Message}");
}
```

### Nykyinen vuosi:
```csharp
int currentYear = DateTime.Now.Year;
```

### Yleiset virheet:
- **Unohdat validoida** - Muista tarkistaa arvot ja heittää exception jos virheellinen
- **Käytät kenttiä suoraan** - Käytä aina propertyja konstruktorissa
- **Unohdat get/set** - Property tarvitsee molemmat (tai vain get read-only:lle)
- **Väärä exception-tyyppi** - Käytä ArgumentOutOfRangeException arvoaluevirheisiin, ArgumentException muihin


## Mitä opimme?

Kun saat tämän tehtävän valmiiksi, ymmärrät:

### 1. Miksi kapselointi on tärkeää?
- **Turvallisuus:** Data ei voi olla virheellistä - validointi tapahtuu automaattisesti
- **Fail Fast:** Virheet havaitaan heti kehitysvaiheessa, eivät tuotannossa
- **Joustavuus:** Voit muuttaa sisäistä toteutusta ilman että ulkoinen koodi rikkoutuu
- **Ylläpidettävyys:** Muutokset paikallisia, eivät leviä kaikkialle
- **Ymmärrettävyys:** Selkeä rajapinta - käyttäjän ei tarvitse tietää sisäisistä yksityiskohdista
- **Debuggaus:** Exceptionit näyttävät tarkan virheen ja sijainnin

### 2. Access Modifierien käyttö:
- **private:** Vain tämä luokka näkee → suojaa sisäiset yksityiskohdat
- **public:** Kaikki näkevät → julkinen rajapinta
- **protected:** Periytyvä → aliluokat voivat käyttää (opitaan Tehtävä 2)
- **internal:** Sama projekti → jaetaan projektissa, mutta ei ulkopuolelle

### 3. Property vs Field:
```csharp
private decimal price;        // Field - piilotettu
public decimal Price { ... }  // Property - suojattu pääsy validoinnilla
```

**Seuraavaksi:** [Tehtävä 2: Inheritance](Exercise-2-Inheritance.md) - Opimme jakamaan yhteistä koodia!

---


