# Tehtävä 2: Inheritance (Perintä)

## Tavoite

Tämän tehtävän jälkeen osaat:
- Käyttää perintää (inheritance) oikein
- Ymmärtää "is-a" suhteen
- Käyttää virtual ja override avainsanoja
- Käyttää base-avainsanaa
- Ymmärtää milloin perintä on järkevää

## 📚 Teoria-aineisto

Ennen tehtävän aloittamista, tutustu:
- [Inheritance (Perintä)](https://github.com/xamk-mire/Xamk-wiki/blob/main/C%23/fin/02-OOP-Concepts/Inheritance.md)
- [Polymorphism (Polymorfismi)](https://github.com/xamk-mire/Xamk-wiki/blob/main/C%23/fin/02-OOP-Concepts/Polymorphism.md)
- [What is OOP?](https://github.com/xamk-mire/Xamk-wiki/blob/main/C%23/fin/02-OOP-Concepts/What-is-OOP.md#2-perintä-inheritance)

---

## Kuvaus

Laajennat pelinhallintajärjestelmää luomalla erikoistuneita pelityyppejä. Käytät **Tehtävä 1**:n `Game` luokkaa yläluokkana ja luot siitä aliluokat digitaalisille ja fyysisille peleille.

### Miksi perintä?

**Ongelma ilman perintää:**
```csharp
// ❌ Koodi toistuu joka luokassa
public class DigitalGame
{
    public string Title { get; set; }
    public decimal Price { get; set; }
    public int ReleaseYear { get; set; }
    // ... sama koodi ...
}

public class PhysicalGame
{
    public string Title { get; set; }
    public decimal Price { get; set; }
    public int ReleaseYear { get; set; }
    // ... sama koodi taas! ...
}
```

**Ratkaisu perinnällä:**
```csharp
// ✅ Yhteinen koodi yläluokassa
public class Game
{
    public string Title { get; set; }
    public decimal Price { get; set; }
    // ... yhteinen koodi ...
}

public class DigitalGame : Game  // Perii Game:n
{
    // Vain digitaalipelin ominaisuudet
    public double FileSizeGB { get; set; }
}

public class PhysicalGame : Game  // Perii Game:n
{
    // Vain fyysisen pelin ominaisuudet
    public string Format { get; set; }
}
```

**Hyödyt:**
- ✅ Ei koodin toistoa (DRY - Don't Repeat Yourself)
- ✅ Muutokset yhteen paikkaan (muuta Game → kaikki perivät)
- ✅ Polymorfismi (käsittele kaikki pelit yhtenäisesti)
- ✅ Selkeä "is-a" suhde (DigitalGame **ON** Game)

**Tärkeää:** Tässä tehtävässä opimme jakamaan yhteistä toiminnallisuutta ja erikoistamaan sitä ilman koodin toistoa.

---

## Vaatimukset


Luo seuraava rakenne projektiisi (jatko Tehtävä 1:stä):

```
GameLibrarySystem/
│
├── Program.cs              # Pääohjelma - testaa perintää
│
└── Models/
    ├── Game.cs            # Yläluokka (muokattu: virtual metodit, myöhemmin ohjeet)
    ├── DigitalGame.cs     # Aliluokka - perii Game:n
    └── PhysicalGame.cs    # Aliluokka - perii Game:n
```

**Mitä muuttuu Tehtävä 1:stä?**
- `Game.cs` - Lisätty `virtual` metodit (DisplayInfo, Play)
- `DigitalGame.cs` - **UUSI** - Perii Game:n, override metodit
- `PhysicalGame.cs` - **UUSI** - Perii Game:n, override metodit

**Miksi erilliset tiedostot?**
- Yksi luokka per tiedosto = selkeää
- Helpompi löytää ja ylläpitää
- Noudattaa C# konventioita

**Namespace-rakenne:**
```csharp
// Game.cs - MUOKATAAN
namespace GameLibrarySystem.Models
{
    public class Game
    {
        public virtual void DisplayInfo() { ... } // Lisää virtual!
        public virtual void Play() { ... }        // Lisää virtual!
    }
}

// DigitalGame.cs - UUSI
namespace GameLibrarySystem.Models
{
    public class DigitalGame : Game  // Perii Game:n
    {
        public override void DisplayInfo() { ... } // Ylikirjoita
        public override void Play() { ... }
    }
}

// PhysicalGame.cs - UUSI
namespace GameLibrarySystem.Models
{
    public class PhysicalGame : Game  // Perii Game:n
    {
        public override void DisplayInfo() { ... }
        public override void Play() { ... }
    }
}

// Program.cs
using GameLibrarySystem.Models;

namespace GameLibrarySystem
{
    class Program
    {
        static void Main(string[] args)
        {
            // Testaa sekä DigitalGame että PhysicalGame
        }
    }
}
```

### Osa 1: Muokkaa Game luokkaa (yläluokka)

Ota Tehtävä 1:n `Game` luokka ja muokkaa sitä:

**1. Tee konstruktorista protected tai public:**

**Miksi?** Aliluokkien konstruktorit tarvitsevat kutsua yläluokan konstruktoria. Jos se on private, aliluokat eivät voi luoda instansseja.

```csharp
public Game(string title, decimal price, int releaseYear)
{
    Title = title;
    Price = price;
    ReleaseYear = releaseYear;
}
```

**Valinnat:**

`public` konstruktori:
```csharp
public Game(...) { }

// Sallitaan molemmat:
Game game = new Game("Test", 10m, 2020); // ✅ OK
DigitalGame digital = new DigitalGame(...); // ✅ OK
```

`protected` konstruktori:
```csharp
protected Game(...) { }

// Vain periytyminen:
Game game = new Game("Test", 10m, 2020); // ❌ VIRHE!
DigitalGame digital = new DigitalGame(...); // ✅ OK
```

**Milloin käyttää protected?**
- Kun `Game` on abstrakti käsite (ei pidä olla suoria Game-objekteja)
- Pakottaa käyttämään erikoistuneita luokkia (DigitalGame, PhysicalGame)
- Tässä tehtävässä käytä **public** (yksinkertaisempi)

**Esimerkki miksi tärkeää:**
```csharp
// ❌ Jos konstruktori on private
private Game(string title, decimal price, int releaseYear) { }

// DigitalGame
public DigitalGame(...) : base(title, price, releaseYear) // ❌ VIRHE: ei pääsyä!
```

**2. Tee DisplayInfo() metodista virtual:**

**Miksi?** `virtual` sallii aliluokkien **ylikirjoittaa** (override) metodin. Ilman sitä aliluokat eivät voi muokata metodin toimintaa.

```csharp
public virtual void DisplayInfo()
{
    Console.WriteLine($"Peli: {Title}");
    Console.WriteLine($"Hinta: {Price:C}");
    Console.WriteLine($"Julkaisuvuosi: {ReleaseYear}");
    Console.WriteLine($"Ikä: {AgeInYears} vuotta");
    Console.WriteLine($"Arvosana: {Rating:F1}/10");
}
```

**Esimerkki ilman virtual:**
```csharp
// ❌ Ilman virtual - ei voi ylikirjoittaa
public void DisplayInfo() { }

// DigitalGame
public override void DisplayInfo() { } // ❌ VIRHE: ei voi override!
```

**Esimerkki virtual:llä:**
```csharp
// ✅ Virtual - voi ylikirjoittaa
public virtual void DisplayInfo() 
{ 
    Console.WriteLine("Perustiedot...");
}

// DigitalGame
public override void DisplayInfo() // ✅ Toimii!
{
    base.DisplayInfo(); // Tulostaa perustiedot
    Console.WriteLine("+ Digitaalipelin tiedot"); // Lisää omat tiedot
}
```

**Käytännön etu:**
```csharp
Game game = new DigitalGame("Cyberpunk", 60m, 2020, 70.5, "Steam");
game.DisplayInfo(); 
// Tulostaa SEKÄ perustiedot ETTÄ digitaalipelin tiedot
// Polymorfismi valitsee oikean version automaattisesti!
```

**3. Lisää virtual metodi Play():**

**Miksi?** Jokaisella pelityypillä on erilainen tapa käynnistyä (digitaalinen vs. fyysinen). Virtual mahdollistaa tämän erikoistamisen.

```csharp
public virtual void Play()
{
    Console.WriteLine($"Pelataan peliä: {Title}");
}
```

**Polymorfismin voima:**
```csharp
// Ilman virtual:ia
Game game = new DigitalGame(...);
game.Play(); // Kutsuu aina Game.Play(), ei DigitalGame.Play()

// Virtual:in kanssa
Game game = new DigitalGame(...);
game.Play(); // ✅ Kutsuu DigitalGame.Play() - polymorfismi toimii!
```

**Yhteenveto:**
- `virtual` = "Aliluokat voivat muokata tätä"
- `override` = "Minä muokkaan tätä"
- Ilman `virtual` → Ei polymorfismia
- `virtual` + `override` → Polymorfismi toimii!

---

### Osa 2: Luo DigitalGame luokka

`DigitalGame` **perii** `Game` luokan ja lisää digitaalipelin ominaisuuksia.

```csharp
public class DigitalGame : Game
{
    // Uudet propertyt (vain digitaalisille peleille)
    public double FileSizeGB { get; set; }
    public string Platform { get; set; } // Esim. "Steam", "Epic Games"
    
    // Konstruktori
    public DigitalGame(string title, decimal price, int releaseYear, 
                      double fileSizeGB, string platform)
        : base(title, price, releaseYear) // Kutsu yläluokan konstruktoria
    {
        FileSizeGB = fileSizeGB;
        Platform = platform;
    }
    
    // Override DisplayInfo() - Lisää digitaaliset tiedot
    public override void DisplayInfo()
    {
        base.DisplayInfo(); // Kutsu yläluokan versiota ensin
        Console.WriteLine($"Alusta: {Platform}");
        Console.WriteLine($"Tiedostokoko: {FileSizeGB:F1} GB");
    }
    
    // Override Play()
    public override void Play()
    {
        Console.WriteLine($"Avataan {Title} {Platform}-alustalla...");
        Console.WriteLine("Lataillaan...");
        Console.WriteLine("Peli käynnistyy!");
    }
    
    // Uusi metodi (vain digitaalisille)
    public void Download()
    {
        Console.WriteLine($"Ladataan {Title} ({FileSizeGB:F1} GB)...");
        Console.WriteLine("Lataus valmis!");
    }
    
    public bool RequiresHighSpeedInternet()
    {
        return FileSizeGB > 50; // Yli 50GB vaatii nopean yhteyden
    }
}
```

---

### Osa 3: Luo PhysicalGame luokka

`PhysicalGame` **perii** `Game` luokan ja lisää fyysisen pelin ominaisuuksia.

```csharp
public class PhysicalGame : Game
{
    // Uudet propertyt (vain fyysisille peleille)
    public string Format { get; set; } // Esim. "DVD", "Blu-ray", "Cartridge"
    public bool HasManual { get; set; }
    public string Condition { get; set; } // Esim. "New", "Used - Good", "Used - Fair"
    
    // Konstruktori
    public PhysicalGame(string title, decimal price, int releaseYear,
                       string format, bool hasManual, string condition)
        : base(title, price, releaseYear)
    {
        Format = format;
        HasManual = hasManual;
        Condition = condition;
    }
    
    // Override DisplayInfo()
    public override void DisplayInfo()
    {
        base.DisplayInfo(); // Yläluokan versio
        Console.WriteLine($"Formaatti: {Format}");
        Console.WriteLine($"Kunto: {Condition}");
        Console.WriteLine($"Ohjekirja: {(HasManual ? "Kyllä" : "Ei")}");
    }
    
    // Override Play()
    public override void Play()
    {
        Console.WriteLine($"Laitetaan {Title} {Format}-levy laitteeseen...");
        Console.WriteLine("Peli käynnistyy!");
    }
    
    // Uudet metodit (vain fyysisille)
    public void Ship(string address)
    {
        Console.WriteLine($"Lähetetään {Title} osoitteeseen: {address}");
        Console.WriteLine($"Paketti sisältää: {Format}-levy" + 
                         (HasManual ? " ja ohjekirja" : ""));
    }
    
    public decimal GetResaleValue()
    {
        decimal baseValue = Price * 0.6m; // 60% alkuperäisestä
        
        // Kunto vaikuttaa arvoon
        if (Condition.Contains("New"))
            return baseValue * 1.2m;
        else if (Condition.Contains("Good"))
            return baseValue;
        else
            return baseValue * 0.7m;
    }
}
```

---



---

## Testaus

Luo `Program.cs` jossa testaat luokkia:

```csharp
class Program
{
    static void Main(string[] args)
    {
        Console.WriteLine("=== TEHTÄVÄ 2: Inheritance (Perintä) ===\n");

        // Testi 1: DigitalGame
        Console.WriteLine("--- Testi 1: Digitaalinen peli ---");
        DigitalGame digitalGame = new DigitalGame(
            "Cyberpunk 2077", 
            59.99m, 
            2020, 
            70.5, 
            "Steam"
        );
        digitalGame.Rating = 8.5;
        digitalGame.DisplayInfo();
        Console.WriteLine($"Vaatii nopean netin? {digitalGame.RequiresHighSpeedInternet()}");
        Console.WriteLine();
        digitalGame.Download();
        Console.WriteLine();
        digitalGame.Play();
        Console.WriteLine("\n");

        // Testi 2: PhysicalGame
        Console.WriteLine("--- Testi 2: Fyysinen peli ---");
        PhysicalGame physicalGame = new PhysicalGame(
            "The Legend of Zelda: Breath of the Wild",
            49.99m,
            2017,
            "Cartridge",
            true,
            "Used - Good"
        );
        physicalGame.Rating = 9.8;
        physicalGame.DisplayInfo();
        Console.WriteLine($"Jälleenmyyntiarvo: {physicalGame.GetResaleValue():C}");
        Console.WriteLine();
        physicalGame.Ship("Metsätie 5, 12345 Metsäkylä");
        Console.WriteLine();
        physicalGame.Play();
        Console.WriteLine("\n");

        // Testi 3: Polymorfismi - Eri pelit samassa listassa
        Console.WriteLine("--- Testi 3: Polymorfismi ---");
        Game[] games = new Game[]
        {
            new DigitalGame("Elden Ring", 49.99m, 2022, 60, "Steam"),
            new PhysicalGame("Mario Kart 8", 39.99m, 2014, "Cartridge", true, "New"),
            new DigitalGame("Baldur's Gate 3", 59.99m, 2023, 122, "GOG")
        };

        foreach (Game game in games)
        {
            Console.WriteLine($"\n{game.Title}:");
            game.Play(); // Kutsuu oikeaa versiota!
        }
        Console.WriteLine();
    }
}
```

---

## Odotettu tulos

```
=== TEHTÄVÄ 2: Inheritance (Perintä) ===

--- Testi 1: Digitaalinen peli ---
Peli: Cyberpunk 2077
Hinta: 59,99 €
Julkaisuvuosi: 2020
Ikä: 4 vuotta
Arvosana: 8,5/10
Alusta: Steam
Tiedostokoko: 70,5 GB
Vaatii nopean netin? True

Ladataan Cyberpunk 2077 (70,5 GB)...
Lataus valmis!

Avataan Cyberpunk 2077 Steam-alustalla...
Lataillaan...
Peli käynnistyy!


--- Testi 2: Fyysinen peli ---
Peli: The Legend of Zelda: Breath of the Wild
Hinta: 49,99 €
Julkaisuvuosi: 2017
Ikä: 7 vuotta
Arvosana: 9,8/10
Formaatti: Cartridge
Kunto: Used - Good
Ohjekirja: Kyllä
Jälleenmyyntiarvo: 29,99 €

Lähetetään The Legend of Zelda: Breath of the Wild osoitteeseen: Metsätie 5, 12345 Metsäkylä
Paketti sisältää: Cartridge-levy ja ohjekirja

Laitetaan The Legend of Zelda: Breath of the Wild Cartridge-levy laitteeseen...
Peli käynnistyy!


--- Testi 3: Polymorfismi ---

Elden Ring:
Avataan Elden Ring Steam-alustalla...
Lataillaan...
Peli käynnistyy!

Mario Kart 8:
Laitetaan Mario Kart 8 Cartridge-levy laitteeseen...
Peli käynnistyy!

Baldur's Gate 3:
Avataan Baldur's Gate 3 GOG-alustalla...
Lataillaan...
Peli käynnistyy!
```

---

## Jatko-osat

Kun perus perintä toimii, laajennetaan järjestelmää:

### Osa 4: Perintäketju - CollectorsEdition

**Miksi:** Oikea perintä voi olla useamman tason syvä. Keräilyversio ON fyysinen peli, joka ON peli.

Luo `CollectorsEdition` joka perii `PhysicalGame`:
```csharp
public class CollectorsEdition : PhysicalGame
{
    public List<string> BonusItems { get; set; } = new List<string>();
    public bool IsLimitedEdition { get; set; }
    
    public CollectorsEdition(string title, decimal price, int releaseYear,
                            string format, bool hasManual, string condition, bool isLimited)
        : base(title, price, releaseYear, format, hasManual, condition)
    {
        IsLimitedEdition = isLimited;
        Condition = condition;
    }
    
    public void AddBonusItem(string item)
    {
        BonusItems.Add(item);
    }
    
    public override void DisplayInfo()
    {
        base.DisplayInfo(); // Kutsu PhysicalGame:n versiota
        Console.WriteLine($"Keräilyversio: {(IsLimitedEdition ? "Rajoitettu painos" : "Tavallinen")}");
        if (BonusItems.Count > 0)
        {
            Console.WriteLine($"Bonustavarat: {string.Join(", ", BonusItems)}");
        }
    }
    
    public new decimal GetResaleValue()
    {
        decimal baseValue = Price * 0.7m;
        
        // Keräilyversiot arvokkaampia
        if (IsLimitedEdition)
            baseValue *= 1.5m;
        
        baseValue += BonusItems.Count * 10m;
        return baseValue;
    }
}
```

**Testaus:**
```csharp
Console.WriteLine("--- Testi 4: Keräilyversio ---");
CollectorsEdition collectors = new CollectorsEdition(
    "The Witcher 3: Wild Hunt",
    89.99m,
    2015,
    "Blu-ray",
    true,
    "New",
    true
);
collectors.Rating = 9.5;
collectors.AddBonusItem("Steelbook-kotelo");
collectors.AddBonusItem("Kartta");
collectors.AddBonusItem("Soundtrack CD");
collectors.DisplayInfo();
Console.WriteLine($"Jälleenmyyntiarvo: {collectors.GetResaleValue():C}");
```

### Osa 5: ToString() override

**Miksi:** Helpottaa debuggausta ja tulostusta. `Console.WriteLine(game)` tulostaa selkeän esityksen.

Lisää jokaiseen luokkaan:
```csharp
// Game
public override string ToString()
{
    return $"{Title} ({ReleaseYear}) - {Price:C}";
}

// DigitalGame
public override string ToString()
{
    return $"[Digital] {Title} ({Platform}) - {Price:C}";
}

// PhysicalGame
public override string ToString()
{
    return $"[Physical] {Title} ({Format}) - {Price:C}";
}

// CollectorsEdition
public override string ToString()
{
    return $"[Collector's] {Title} ({Format}) - {Price:C}";
}
```

**Testaus:**
```csharp
Console.WriteLine("--- Testi 5: ToString() ---");
Game[] allGames = new Game[]
{
    new Game("Generic Game", 29.99m, 2020),
    digitalGame,
    physicalGame,
    collectors
};

foreach (Game game in allGames)
{
    Console.WriteLine(game); // Kutsuu ToString() automaattisesti
}
```

---

## Vinkit

### 1. Perinnän syntaksi:
```csharp
public class AliLuokka : YläLuokka
{
    // Perii KAIKEN julkisen ja protected:n YläLuokasta
}
```

### 2. base-avainsana - Kommunikoi yläluokan kanssa

**Konstruktorissa - PAKOLLINEN:**
```csharp
public DigitalGame(string title, decimal price, int releaseYear, ...)
    : base(title, price, releaseYear) // ✅ Kutsu ENSIN yläluokan konstruktoria
{
    // Sitten aseta omat kentät
}
```

**Metodissa - VALINNAINEN:**
```csharp
public override void DisplayInfo()
{
    base.DisplayInfo(); // Kutsu yläluokan versiota
    // Lisää omat tiedot tähän
}
```

**Milloin käyttää base.Method()?**
- ✅ Kun haluat **laajentaa** toiminnallisuutta (kutsut + lisäät)
- ❌ Kun haluat **korvata** kokonaan (ei kutsua base:ia)

### 3. virtual vs override - Salli ylikirjoitus

```csharp
// YLÄLUOKKA
public virtual void Method()    // "Tämän saa ylikirjoittaa"
{
    // Oletustoteutus
}

// ALILUOKKA  
public override void Method()   // "Minä ylikirjoitan tämän"
{
    // Uusi toteutus
}
```

**Muista:**
- **virtual** → Yläluokassa
- **override** → Aliluokassa
- Ilman `virtual` → Ei voi ylikirjoittaa!

### 4. Protected kentät ja metodit

Jos Tehtävä 1:ssä `genre` oli protected:
```csharp
// Game-luokka
protected string genre;

// DigitalGame voi käyttää suoraan:
public void ShowGenre()
{
    Console.WriteLine(genre); // ✅ Toimii, koska protected
}
```

### 5. Yleiset virheet ja korjaukset

**Virhe 1: Unohdat base-konstruktorin**
```csharp
// ❌ VÄÄRIN
public DigitalGame(string title, ...)
{
    // VIRHE: Ei kutsua base-konstruktoria!
}

// ✅ OIKEIN
public DigitalGame(string title, ...)
    : base(title, price, releaseYear)
{
    // Nyt toimii
}
```

**Virhe 2: Unohdat override**
```csharp
// ❌ VÄÄRIN - piilottaa metodin
public void DisplayInfo() // Warning!
{
    // Ei ylikirjoita, vaan piilottaa
}

// ✅ OIKEIN - ylikirjoittaa
public override void DisplayInfo()
{
    // Oikea ylikirjoitus
}
```

**Virhe 3: Unohdat virtual**
```csharp
// Game-luokka
// ❌ VÄÄRIN
public void Play() { } // Ei virtual

// DigitalGame
public override void Play() { } // ❌ VIRHE: Ei voi override!
```

**Virhe 4: Käytät new override:n sijaan**
```csharp
// ❌ VÄÄRIN - piilottaa, ei ylikirjoita
public new void Play() { }
// Polymorfismi ei toimi!

// ✅ OIKEIN
public override void Play() { }
// Polymorfismi toimii!
```

---

## Mitä opimme?

### 1. Milloin käyttää perintää?

**Käytä perintää kun:**
- ✅ Selkeä "is-a" suhde (DigitalGame **ON** Game)
- ✅ Haluat jakaa yhteistä koodia
- ✅ Tarvitset polymorfismia
- ✅ Luonteeltaan hierarkinen suhde

**Älä käytä perintää kun:**
- ❌ Vain koodin uudelleenkäyttö (käytä composition!)
- ❌ "Has-a" suhde (Auto **OMISTAA** moottorin)
- ❌ Monimutkainen hierarkia (yli 3 tasoa)

### 2. Virtual/Override pattern
```csharp
// Yläluokka: "Tämän voi ylikirjoittaa"
public virtual void Method() { }

// Aliluokka: "Ylikirjoitan tämän"
public override void Method() 
{
    base.Method(); // Voin kutsua yläluokan versiota
}
```

### 3. Perinnän vaikutus
- Muutokset yläluokkaan vaikuttavat kaikkiin aliluokkiin
- Aliluokat perivät KAIKEN (public/protected)
- Base-konstruktori kutsutaan ENSIN

**Seuraavaksi:** [Tehtävä 3: Composition](Exercise-3-Composition.md) - Opimme milloin perintä EI ole paras valinta!

---

## 📖 Lisälukemista

- [Inheritance - Syvällisempi katsaus](https://github.com/xamk-mire/Xamk-wiki/blob/main/C%23/fin/02-OOP-Concepts/Inheritance.md#best-practices)
- [Polymorphism - Runtime polymorfismi](https://github.com/xamk-mire/Xamk-wiki/blob/main/C%23/fin/02-OOP-Concepts/Polymorphism.md#runtime-polymorfismi)
- [Composition vs Inheritance](https://github.com/xamk-mire/Xamk-wiki/blob/main/C%23/fin/02-OOP-Concepts/Composition.md#composition-vs-inheritance)
