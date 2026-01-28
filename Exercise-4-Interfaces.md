# Tehtävä 4: Interfaces (Rajapinnat)

## Tavoite

Tämän tehtävän jälkeen osaat:
- Luoda ja käyttää rajapintoja (interfaces)
- Ymmärtää "can-do" suhteen
- Toteuttaa useita rajapintoja yhdessä luokassa
- Käyttää rajapintoja polymorfismiin

## 📚 Teoria-aineisto

Ennen tehtävän aloittamista, tutustu:
- [Interfaces (Rajapinnat)](https://github.com/xamk-mire/Xamk-wiki/blob/main/C%23/fin/02-OOP-Concepts/Interfaces.md)
- [Interface Segregation](https://github.com/xamk-mire/Xamk-wiki/blob/main/C%23/fin/02-OOP-Concepts/Interfaces.md#interface-segregation)
- [What is OOP?](https://github.com/xamk-mire/Xamk-wiki/blob/main/C%23/fin/02-OOP-Concepts/What-is-OOP.md#6-rajapinnat-interfaces)

---

## Kuvaus

Lisäät peleihin **kykyjä** (capabilities) rajapintojen avulla. Jotkut pelit voidaan ladata, toiset lähettää, joitakin voi pelata verkossa. Käytät rajapintoja määrittelemään nämä kyvyt.

### Miksi rajapinnat?

**Ongelma 1: Moniperintä ei toimi**
```csharp
// ❌ Perintä ei ratkaise - C# ei salli useampaa yläluokkaa!
public class DownloadableGame : Game { }
public class ShippableGame : Game { }
public class HybridGame : DownloadableGame, ShippableGame { }  // ❌ VIRHE!
```

**Ongelma 2: Composition ei ole oikea ratkaisu**
```csharp
// ❌ Composition sopii "has-a", ei "can-do" suhteisiin
public class Game
{
    public DownloadCapability downloadCapability; // ??? Hämmentävää
}
```

**Ratkaisu: Rajapinnat!**
```csharp
// ✅ Luokka voi toteuttaa USEITA rajapintoja!
public class HybridGame : Game, IDownloadable, IShippable
{
    // Toteuttaa molempien rajapintojen metodit
    // Selkeästi: HybridGame ON Game, VOI ladata, VOI lähettää
}
```

**Käytännön esimerkki:**
```csharp
// Eri peleillä eri kyvyt:
DigitalGame digital = new DigitalGame(...);  // VOI ladata
PhysicalGame physical = new PhysicalGame(...); // VOI lähettää
HybridGame hybrid = new HybridGame(...);      // VOI ladata JA lähettää

// Polymorfismi toimii:
IDownloadable item = digital; // ✅ Käsittele latauskykyisenä
item.Download();

IShippable box = physical;   // ✅ Käsittele lähetyskykyisenä  
box.Ship("Address");
```

**Kolme suurta hyötyä:**

**1. Useita rajapintoja** (ei moniperintäongelmaa!)
```csharp
// Luokka voi periä vain YHDESTÄ luokasta
public class Dog : Animal { } // ✅ OK
public class Dog : Animal, Mammal { } // ❌ VIRHE!

// Mutta voi toteuttaa USEITA rajapintoja
public class Dog : Animal, IFlyable, ISwimmable, IFeedable { } // ✅ OK!
```

**2. Selkeä "can-do" suhde** - Kuvaa kykyjä
```csharp
IDownloadable  → "VOI ladata"
IShippable     → "VOI lähettää"
IPlayable      → "VOI pelata"
IMultiplayer   → "VOI pelata useamman kanssa"
```

**3. Polymorfismi** - Käsittele eri objekteja yhtenäisesti
```csharp
// Kaikki IPlayable-objektit samalla tavalla:
List<IPlayable> games = new List<IPlayable>
{
    new DigitalGame(...),    // Eri luokka
    new PhysicalGame(...),   // Eri luokka
    new MobileGame(...)      // Eri luokka
};

foreach (IPlayable game in games)
{
    game.Play(); // ✅ Toimii kaikille!
}
```

**Miksi ei vain perintä tai composition?**

| Tilanne | Väline | Miksi? |
|---------|--------|--------|
| Dog **ON** Animal | Inheritance | Luonnollinen hierarkia |
| Car **OMISTAA** Engine | Composition | "Has-a" suhde |
| Car **VOI** ajaa | **Interface** | **"Can-do" suhde - kyky!** |
| Dog **VOI** juosta | **Interface** | **"Can-do" suhde - kyky!** |

**Tärkeää:** 
- Inheritance = **Mitä objekti ON**
- Composition = **Mitä objekti OMISTAA**
- Interface = **Mitä objekti VOI TEHDÄ**

---

## Vaatimukset

## Projektirakenne

Luo seuraava rakenne projektiisi (jatko Tehtävä 3:stä):

```
GameLibrarySystem/
│
├── Program.cs              # Pääohjelma - testaa rajapintoja
│
├── Interfaces/             # UUSI KANSIO - rajapinnat omaan kansioon!
│   ├── IDownloadable.cs   # Rajapinta - latauskyky
│   ├── IShippable.cs      # Rajapinta - lähetyskyky
│   ├── IPlayable.cs       # Rajapinta - pelattavuus
│   └── IMultiplayer.cs    # Rajapinta - moninpeli
│
└── Models/
    ├── Game.cs            # Sama kuin ennen
    ├── DigitalGame.cs     # Muokattu: Toteuttaa rajapintoja!
    ├── PhysicalGame.cs    # Muokattu: Toteuttaa rajapintoja!
    ├── Developer.cs       # Sama kuin ennen
    ├── Review.cs          # Sama kuin ennen
    └── GameLibrary.cs     # Sama kuin ennen
```

**Mitä muuttui Tehtävä 3:stä?**
- `Interfaces/` - **UUSI KANSIO** - kaikki rajapinnat yhteen paikkaan
- `IDownloadable.cs` ym. - **UUDET** - Rajapintadefinitiot
- `DigitalGame.cs` - Muokattu: Toteuttaa IDownloadable, IPlayable, IMultiplayer
- `PhysicalGame.cs` - Muokattu: Toteuttaa IShippable, IPlayable

**Miksi oma kansio rajapinnoille?**
- Selkeä erottelu: Interfaces vs. Models
- Helppo löytää kaikki rajapinnat
- Ammattimaiset projektit tekevät näin

**Interface-hierarkia:**
```
IDownloadable       IShippable       IPlayable       IMultiplayer
     ↑                   ↑               ↑    ↑            ↑
     |                   |               |    |            |
     |                   |               |    |            |
DigitalGame ─────────────┴───────────────┘    └────────────┘
                                              
PhysicalGame ────────────┬───────────────────┘
                         ↑
                    IShippable
```

**Namespace-rakenne:**
```csharp
// IDownloadable.cs - UUSI
namespace GameLibrarySystem.Interfaces
{
    public interface IDownloadable
    {
        double GetDownloadSizeGB();
        void Download();
        bool RequiresFastInternet();
    }
}

// IShippable.cs, IPlayable.cs, IMultiplayer.cs - UUDET (sama rakenne)

// DigitalGame.cs - MUOKATAAN
using GameLibrarySystem.Interfaces; // Käytä rajapintoja!

namespace GameLibrarySystem.Models
{
    public class DigitalGame : Game, IDownloadable, IPlayable, IMultiplayer
    {
        // Täytyy toteuttaa KAIKKI rajapintojen metodit!
    }
}

// PhysicalGame.cs - MUOKATAAN
using GameLibrarySystem.Interfaces;

namespace GameLibrarySystem.Models
{
    public class PhysicalGame : Game, IShippable, IPlayable
    {
        // Täytyy toteuttaa KAIKKI rajapintojen metodit!
    }
}

// Program.cs
using GameLibrarySystem.Models;
using GameLibrarySystem.Interfaces;

namespace GameLibrarySystem
{
    class Program
    {
        static void Main(string[] args)
        {
            // Testaa rajapintoja
        }
    }
}
```


### Osa 1: Luo rajapinnat

**Miksi useita pieniä rajapintoja eikä yhtä isoa?**

```csharp
// ❌ HUONO - Yksi iso rajapinta
public interface IGame
{
    void Download();
    void Ship(string address);
    void Play();
    int GetMaxPlayers();
    // 20 muuta metodia...
}
// Ongelma: PhysicalGame joutuu toteuttamaan Download() vaikka ei tarvitse!

// ✅ HYVÄ - Pienet erikoistuneet rajapinnat
public interface IDownloadable { void Download(); }
public interface IShippable { void Ship(string address); }
// Jokainen luokka toteuttaa vain tarvitsemansa!
```

**Interface Segregation Principle:** Parempi monta pientä rajapintaa kuin yksi iso!

Luo seuraavat rajapinnat:

```csharp
// Rajapinta 1: Ladattavuus
// Miksi: Vain digitaaliset pelit voidaan ladata
public interface IDownloadable
{
    double GetDownloadSizeGB();
    void Download();
    bool RequiresFastInternet();
}

// Rajapinta 2: Lähetettävyys  
// Miksi: Vain fyysiset pelit voidaan lähettää postissa
public interface IShippable
{
    decimal GetShippingCost();
    void Ship(string address);
    int GetEstimatedDeliveryDays();
}

// Rajapinta 3: Moninpeli
// Miksi: Ei kaikki pelit tue moninpeliä
public interface IMultiplayer
{
    int GetMaxPlayers();
    bool SupportsOnlinePlay();
    bool SupportsLocalCoop();
}

// Rajapinta 4: Pelattavuus
// Miksi: Sekä digitaaliset että fyysiset pelit voidaan pelata
public interface IPlayable
{
    void Play();
    void Pause();
    void Stop();
}
```

**Huomaa:**
- Rajapinnan nimi alkaa `I`-kirjaimella (konventio)
- Rajapinnat sisältävät vain metodin signatuurit, ei toteutusta
- Rajapintojen metodit ovat automaattisesti `public`

---

### Osa 2: Toteuta rajapinnat

**Miksi DigitalGame toteuttaa nämä rajapinnat?**
- `IDownloadable` - Digitaalisen pelin **VOI** ladata
- `IPlayable` - Digitaalista peliä **VOI** pelata
- `IMultiplayer` - Digitaalinen peli **VOI** tukea moninpeliä
- **EI** `IShippable` - Digitaalista peliä ei voi lähettää postissa!

**Syntaksi:**
```csharp
public class DigitalGame : Game, IDownloadable, IPlayable
//                          ^       ^             ^
//                       Yläluokka   Rajapinta1    Rajapinta2
{
    // Täytyy toteuttaa KAIKKI rajapintojen metodit!
}
```

**DigitalGame** toteuttaa `IDownloadable`, `IPlayable` ja `IMultiplayer`:

```csharp
public class DigitalGame : Game, IDownloadable, IPlayable, IMultiplayer
{
    public double FileSizeGB { get; set; }
    public string Platform { get; set; }
    public int MaxPlayers { get; set; } = 1;
    public bool OnlinePlay { get; set; } = false;
    
    public DigitalGame(string title, decimal price, int releaseYear, 
                      Developer developer, double fileSizeGB, string platform)
        : base(title, price, releaseYear, developer)
    {
        FileSizeGB = fileSizeGB;
        Platform = platform;
    }
    
    // ═══════════════════════════════════════════════════════
    // IDownloadable toteutus - PAKOLLINEN
    // ═══════════════════════════════════════════════════════
    // Luokka LUPAA toteuttaa nämä metodit kun sanoo: IDownloadable
    
    public double GetDownloadSizeGB()
    {
        return FileSizeGB;
    }
    
    public void Download()
    {
        Console.WriteLine($"Ladataan {Title} ({FileSizeGB:F1} GB)...");
        Console.WriteLine("Lataus valmis!");
    }
    
    public bool RequiresFastInternet()
    {
        return FileSizeGB > 50;
    }
    
    // ═══════════════════════════════════════════════════════
    // IPlayable toteutus - PAKOLLINEN
    // ═══════════════════════════════════════════════════════
    
    public void Play()
    {
        Console.WriteLine($"Avataan {Title} {Platform}-alustalla...");
        Console.WriteLine("Peli käynnistyy!");
    }
    
    public void Pause()
    {
        Console.WriteLine($"{Title} pysäytetty");
    }
    
    public void Stop()
    {
        Console.WriteLine($"{Title} suljettu");
    }
    
    // ═══════════════════════════════════════════════════════
    // IMultiplayer toteutus - PAKOLLINEN
    // ═══════════════════════════════════════════════════════
    
    public int GetMaxPlayers()
    {
        return MaxPlayers;
    }
    
    public bool SupportsOnlinePlay()
    {
        return OnlinePlay;
    }
    
    public bool SupportsLocalCoop()
    {
        return MaxPlayers > 1 && !OnlinePlay;
    }
}

// ⚠️ TÄRKEÄÄ: Jos unohdat toteuttaa jonkin metodin, saat COMPILE ERROR!
// Interface on SOPIMUS - lupaat toteuttaa kaikki metodit.
```

**Miksi PhysicalGame toteuttaa nämä rajapinnat?**
- `IShippable` - Fyysisen pelin **VOI** lähettää postissa
- `IPlayable` - Fyysistä peliä **VOI** pelata
- **EI** `IDownloadable` - Fyysistä peliä ei voi ladata!
- **EI** `IMultiplayer` - Tämä esimerkki ei tue moninpeliä

**PhysicalGame** toteuttaa `IShippable` ja `IPlayable`:

```csharp
public class PhysicalGame : Game, IShippable, IPlayable
{
    public string Format { get; set; }
    public bool HasManual { get; set; }
    public string Condition { get; set; }
    
    public PhysicalGame(string title, decimal price, int releaseYear,
                       Developer developer, string format, bool hasManual)
        : base(title, price, releaseYear, developer)
    {
        Format = format;
        HasManual = hasManual;
        Condition = "New";
    }
    
    // IShippable toteutus
    public decimal GetShippingCost()
    {
        // Cartridge halvempi lähettää kuin DVD/Blu-ray
        if (Format == "Cartridge")
            return 2.99m;
        else
            return 4.99m;
    }
    
    public void Ship(string address)
    {
        Console.WriteLine($"Lähetetään {Title} osoitteeseen: {address}");
        Console.WriteLine($"Toimituskulu: {GetShippingCost():C}");
        Console.WriteLine($"Arvioitu toimitusaika: {GetEstimatedDeliveryDays()} päivää");
    }
    
    public int GetEstimatedDeliveryDays()
    {
        return 3; // 3 päivää
    }
    
    // IPlayable toteutus
    public void Play()
    {
        Console.WriteLine($"Laitetaan {Title} {Format}-levy laitteeseen...");
        Console.WriteLine("Peli käynnistyy!");
    }
    
    public void Pause()
    {
        Console.WriteLine($"{Title} pysäytetty");
    }
    
    public void Stop()
    {
        Console.WriteLine($"Otetaan {Title} levy pois");
    }
}
```

---

### Osa 3: Käytä rajapintoja polymorfismiin

**Miksi tämä on tehokasta?**

Rajapinnat mahdollistavat polymorfismin - voit käsitellä **eri tyyppisiä** objekteja **yhtenäisesti** jos ne toteuttavat saman rajapinnan.

**Esimerkki ilman rajapintoja:**
```csharp
// ❌ Joudut kirjoittamaan erillisen metodin jokaiselle tyypille
public void DownloadDigitalGame(DigitalGame game) { ... }
public void DownloadDLC(DLC dlc) { ... }
public void DownloadUpdate(GameUpdate update) { ... }
// Paljon toistoa!
```

**Esimerkki rajapinnoilla:**
```csharp
// ✅ Yksi metodi toimii KAIKILLE IDownloadable-objekteille!
public void DownloadAll(List<IDownloadable> downloadables)
{
    foreach (IDownloadable item in downloadables)
    {
        item.Download(); // Toimii DigitalGame, DLC, GameUpdate...
    }
}
```

**Käytännön toteutus:**

```csharp
// Metodi joka ottaa IDownloadable - toimii KAIKILLE jotka VOI ladata
public void DownloadAll(List<IDownloadable> downloadables)
{
    Console.WriteLine($"Ladataan {downloadables.Count} kohdetta...\n");
    
    foreach (IDownloadable item in downloadables)
    {
        item.Download(); // Polymorfismi: Kutsuu oikeaa toteutusta!
    }
}

// Metodi joka ottaa IShippable - toimii KAIKILLE jotka VOI lähettää
public void ShipAll(List<IShippable> shippables, string address)
{
    decimal totalCost = 0;
    
    foreach (IShippable item in shippables)
    {
        item.Ship(address); // Polymorfismi toimii!
        totalCost += item.GetShippingCost();
    }
    
    Console.WriteLine($"\nKokonaistoimituskulu: {totalCost:C}");
}

// Käyttö:
List<IDownloadable> items = new List<IDownloadable>
{
    new DigitalGame(...),      // ✅ Toteuttaa IDownloadable
    new DLC(...),              // ✅ Toteuttaa IDownloadable
    new GameUpdate(...)        // ✅ Toteuttaa IDownloadable
};

DownloadAll(items); // Toimii kaikille!
```

**Voima:** Voit lisätä uusia luokkia (esim. `MobileGame`, `VRGame`) ilman että muutat `DownloadAll()`-metodia!

---



---

## Testaus

```csharp
class Program
{
    static void Main(string[] args)
    {
        Console.WriteLine("=== TEHTÄVÄ 4: Interfaces ===\n");

        Developer cdpr = new Developer("CD Projekt Red", "Puola", 1994);
        Developer nintendo = new Developer("Nintendo", "Japani", 1889);

        // Digital game - toteuttaa useita rajapintoja
        DigitalGame digitalGame = new DigitalGame(
            "Cyberpunk 2077", 59.99m, 2020, cdpr, 70, "Steam"
        );
        digitalGame.MaxPlayers = 1;
        digitalGame.OnlinePlay = false;

        // Physical game
        PhysicalGame physicalGame = new PhysicalGame(
            "Zelda BOTW", 49.99m, 2017, nintendo, "Cartridge", true
        );

        // Testaa IDownloadable
        Console.WriteLine("--- IDownloadable ---");
        digitalGame.Download();
        Console.WriteLine($"Vaatii nopean netin: {digitalGame.RequiresFastInternet()}\n");

        // Testaa IShippable
        Console.WriteLine("--- IShippable ---");
        physicalGame.Ship("Metsätie 5, 12345 Metsäkylä");
        Console.WriteLine();

        // Testaa IPlayable - molemmat toteuttavat!
        Console.WriteLine("--- IPlayable ---");
        IPlayable playable1 = digitalGame;
        IPlayable playable2 = physicalGame;
        
        playable1.Play();
        playable1.Pause();
        playable1.Stop();
        Console.WriteLine();
        
        playable2.Play();
        playable2.Pause();
        playable2.Stop();
        Console.WriteLine();

        // Polymorfismi listoilla
        Console.WriteLine("--- Polymorfismi ---");
        List<IDownloadable> downloadables = new List<IDownloadable>
        {
            digitalGame,
            new DigitalGame("Elden Ring", 59.99m, 2022, cdpr, 60, "Steam")
        };
        
        Console.WriteLine("Ladataan kaikki digitaaliset pelit:");
        foreach (IDownloadable d in downloadables)
        {
            d.Download();
        }

        Console.WriteLine("\nPaina Enter lopettaaksesi...");
        Console.ReadLine();
    }
}
```

---

## Jatko-osat

Kun perus rajapinnat toimivat, laajennetaan järjestelmää:

### Osa 4: Lisää rajapintoja

**Miksi:** Oikeat sovellukset tarvitsevat usein lisää toiminnallisuutta. Rajapinnat tekevät tästä helppoa - lisää vain uusi rajapinta, ei tarvitse muuttaa hierarkiaa!

**Esimerkki laajennettavuudesta:**
```csharp
// Aluksi:
public class DigitalGame : Game, IDownloadable, IPlayable { }

// Lisätään Steam-ominaisuudet:
public class DigitalGame : Game, IDownloadable, IPlayable, IRefundable { }
// ✅ Ei muita muutoksia tarvita! Vain yksi rajapinta lisää.

// Verrataan perintään:
// ❌ Pitäisi luoda: RefundableDownloadablePlayableGame : ... 
//    Perintähierarkia kasvaa hallitsemattomaksi!
```

Luo seuraavat rajapinnat:

```csharp
// Tallennettavuus - kaikki modernit pelit
public interface ISaveable
{
    void SaveProgress();
    void LoadProgress();
    bool HasSaveData();
}

// Palautettavuus - digitaaliset pelit (Steam, Epic jne.)
public interface IRefundable
{
    bool CanRefund(DateTime purchaseDate);
    void RequestRefund();
    int GetRefundDays(); // Kuinka monta päivää palautukseen
}

// Vuokrattavuus - fyysiset pelit (pelikaupat, kirjastot)
public interface IRentable
{
    decimal GetRentalPrice(int days);
    DateTime GetRentalDueDate(DateTime rentalDate, int days);
    decimal GetLateFee(int daysLate);
}
```

Toteuta ne sopivissa luokissa:

```csharp
// DigitalGame toteuttaa IRefundable (Steam/Epic palautusoikeus)
public class DigitalGame : Game, IDownloadable, IPlayable, IMultiplayer, IRefundable
{
    // ... aiempi koodi ...
    
    // ═══════════════════════════════════════════════════════
    // IRefundable toteutus - Steam tyyliin
    // ═══════════════════════════════════════════════════════
    
    public bool CanRefund(DateTime purchaseDate)
    {
        TimeSpan timeSincePurchase = DateTime.Now - purchaseDate;
        return timeSincePurchase.TotalDays <= 14; // 14 päivän palautusoikeus
    }
    
    public void RequestRefund()
    {
        Console.WriteLine($"Palautuspyyntö pelille {Title} käsitellään...");
        Console.WriteLine("Rahat palautetaan 5-7 päivässä.");
    }
    
    public int GetRefundDays() => 14;
}

// PhysicalGame toteuttaa IRentable (pelikauppa vuokraus)
public class PhysicalGame : Game, IShippable, IPlayable, IRentable
{
    // ... aiempi koodi ...
    
    // ═══════════════════════════════════════════════════════
    // IRentable toteutus - pelikauppa vuokraus
    // ═══════════════════════════════════════════════════════
    
    public decimal GetRentalPrice(int days)
    {
        return days * 2.99m; // 2.99€ per päivä
    }
    
    public DateTime GetRentalDueDate(DateTime rentalDate, int days)
    {
        return rentalDate.AddDays(days);
    }
    
    public decimal GetLateFee(int daysLate)
    {
        return daysLate * 5.00m; // 5€ per myöhässä oleva päivä
    }
}
```

**Testaus:**
```csharp
// Digitaalinen peli - palautus
DigitalGame steamGame = new DigitalGame(...);
DateTime purchaseDate = DateTime.Now.AddDays(-10);

if (steamGame.CanRefund(purchaseDate))
{
    Console.WriteLine($"Voit palauttaa! {steamGame.GetRefundDays()} päivän oikeus.");
    steamGame.RequestRefund();
}

// Fyysinen peli - vuokraus
PhysicalGame rentalGame = new PhysicalGame(...);
int rentalDays = 7;
Console.WriteLine($"Vuokrahinta 7 päivälle: {rentalGame.GetRentalPrice(rentalDays):C}");

DateTime dueDate = rentalGame.GetRentalDueDate(DateTime.Now, rentalDays);
Console.WriteLine($"Palautuspäivä: {dueDate:dd.MM.yyyy}");
```

---

## Vinkit

### 1. Rajapinnan toteutus - Perussyntaksi

**Yksi rajapinta:**
```csharp
public class MyClass : IMyInterface
{
    // Täytyy toteuttaa KAIKKI IMyInterface:n metodit!
    // Compile error jos unohdat jonkin.
}
```

**Perintä + Rajapinta:**
```csharp
public class Dog : Animal, IFlyable
//                  ^       ^
//              Yläluokka   Rajapinta
{
    // Perii Animal:in + toteuttaa IFlyable:n
}
```

**Huom!** Yläluokka aina ensin, sitten rajapinnat.

### 2. Useita rajapintoja - Voima!

```csharp
// ✅ Voit toteuttaa niin monta rajapintaa kuin haluat!
public class DigitalGame : Game, IDownloadable, IPlayable, IMultiplayer, IRefundable
{
    // Toteuta kaikkien rajapintojen metodit
}
```

**Verrattuna perintään:**
```csharp
// ❌ Ei toimi - vain yksi yläluokka!
public class Dog : Animal, Mammal, Pet
{
}

// ✅ Toimii - useita rajapintoja!
public class Dog : Animal, IFlyable, ISwimmable, IFeedable
{
}
```

### 3. Rajapinta polymorfismissa - Käsittele yhtenäisesti

```csharp
// Luo konkreettinen objekti
DigitalGame game = new DigitalGame(...);

// Viittaa rajapinnan kautta
IDownloadable downloadable = game;
downloadable.Download(); // ✅ Kutsuu DigitalGame:n toteutusta

IPlayable playable = game; 
playable.Play(); // ✅ Kutsuu DigitalGame:n toteutusta

// Sama objekti, eri "näkymä" rajapintojen kautta!
```

**Käytännön hyöty:**
```csharp
// Metodi ei välitä mikä konkreettinen tyyppi on
public void ProcessDownloadable(IDownloadable item)
{
    Console.WriteLine($"Koko: {item.GetDownloadSizeGB()} GB");
    item.Download();
    // Toimii DigitalGame, DLC, GameUpdate, MobileGame...
}
```

### 4. Interface Segregation - Pienet rajapinnat

**❌ HUONO - Yksi iso rajapinta:**
```csharp
public interface IGame
{
    void Download();
    void Ship(string address);
    void Play();
    void Pause();
    void Stop();
    void SaveProgress();
    void LoadProgress();
    int GetMaxPlayers();
    // ... 20 muuta metodia
}

// Ongelma: PhysicalGame joutuu toteuttamaan Download() vaikka ei tarvitse!
public class PhysicalGame : Game, IGame
{
    public void Download() 
    { 
        throw new NotImplementedException(); // ❌ Ei järkevää!
    }
}
```

**✅ HYVÄ - Pienet erikoistuneet rajapinnat:**
```csharp
public interface IDownloadable { void Download(); }
public interface IShippable { void Ship(string address); }
public interface IPlayable { void Play(); void Pause(); void Stop(); }

// Jokainen luokka toteuttaa VAIN tarvitsemansa:
public class DigitalGame : Game, IDownloadable, IPlayable { }
public class PhysicalGame : Game, IShippable, IPlayable { }
// ✅ Selkeää ja joustavaa!
```

**Nyrkkisääntö:** 1-5 metodia per rajapinta.

### 5. Milloin käyttää Interface vs Abstract Class?

| Ominaisuus | Interface | Abstract Class |
|------------|-----------|----------------|
| Useita? | ✅ Voi toteuttaa monta | ❌ Vain yksi yläluokka |
| Toteutus? | ❌ Ei toteutusta (vain allekirjoitukset) | ✅ Voi olla toteutuksia |
| Kentät? | ❌ Ei kenttiä | ✅ Voi olla kenttiä |
| Konstruktori? | ❌ Ei konstruktoria | ✅ Voi olla konstruktori |
| Käyttö | "Can-do" suhde | "Is-a" suhde |

**Käytännön valinta:**
```csharp
// ✅ Interface - "Can-do"
public interface IFlyable 
{ 
    void Fly(); 
}

// ✅ Abstract Class - "Is-a" + yhteinen koodi
public abstract class Animal
{
    public string Name { get; set; }
    public abstract void MakeSound();
    
    public void Sleep() // Yhteinen toteutus kaikille
    {
        Console.WriteLine($"{Name} nukkuu");
    }
}

// Yhdistä molemmat:
public class Bird : Animal, IFlyable
{
    public override void MakeSound() { Console.WriteLine("Chirp!"); }
    public void Fly() { Console.WriteLine("Lentää!"); }
}
```

### 6. Yleiset virheet ja korjaukset

**Virhe 1: Unohdat toteuttaa metodin**
```csharp
// ❌ VÄÄRIN - ei toteuteta kaikkia
public class MyClass : IDownloadable
{
    public void Download() { ... }
    // ❌ Compile error! Unohdit GetDownloadSizeGB() ja RequiresFastInternet()
}

// ✅ OIKEIN - toteuta kaikki
public class MyClass : IDownloadable
{
    public void Download() { ... }
    public double GetDownloadSizeGB() { ... }
    public bool RequiresFastInternet() { ... }
}
```

**Virhe 2: Väärä järjestys (rajapinta ennen yläluokkaa)**
```csharp
// ❌ VÄÄRIN - rajapinta ensin
public class DigitalGame : IDownloadable, Game { } // Compile error!

// ✅ OIKEIN - yläluokka ensin
public class DigitalGame : Game, IDownloadable { }
```

**Virhe 3: Yrität toteuttaa useita luokkia**
```csharp
// ❌ VÄÄRIN - kaksi yläluokkaa
public class MyClass : BaseClass1, BaseClass2 { } // Ei toimi!

// ✅ OIKEIN - yksi luokka, useita rajapintoja
public class MyClass : BaseClass1, IInterface1, IInterface2 { }
```

**Virhe 4: Private metodi rajapinnalle**
```csharp
// ❌ VÄÄRIN - rajapinnan metodit ovat aina public
public class MyClass : IDownloadable
{
    private void Download() { ... } // ❌ Ei toteuta rajapintaa!
}

// ✅ OIKEIN - public
public class MyClass : IDownloadable
{
    public void Download() { ... }
}
```

---

## Mitä opimme?

### 1. Kolme tapaa yhdistää luokkia - Yhteenveto

```
┌─────────────────────────────────────────────────────────────┐
│  INHERITANCE (Perintä) - "IS-A"                             │
│  ═══════════════════════════════                            │
│  DigitalGame IS-A Game                                      │
│                                                              │
│     Game                                                     │
│       ↑                                                      │
│       │ perii                                                │
│   DigitalGame                                                │
│                                                              │
│  ✅ Käytä: Luonnollinen hierarkia                           │
│  ❌ Raja: Vain yksi yläluokka!                              │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│  COMPOSITION (Yhdistäminen) - "HAS-A"                       │
│  ══════════════════════════════════                         │
│  Game HAS-A Developer                                       │
│                                                              │
│     Game ─────────> Developer                               │
│          (omistaa)                                           │
│                                                              │
│  ✅ Käytä: Omistussuhde, joustavuus                         │
│  ❌ Raja: Ei sovi "can-do" suhteisiin                       │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│  INTERFACE (Rajapinta) - "CAN-DO"                           │
│  ══════════════════════════════                             │
│  Game CAN Download, CAN Play, CAN Ship                      │
│                                                              │
│  IDownloadable ←─── Game (implements)                       │
│  IPlayable     ←─┘                                           │
│  IShippable    ←─┘                                           │
│                                                              │
│  ✅ Käytä: Kyvyt, toiminnallisuudet                         │
│  ✅ Raja: EI RAJAA - useita rajapintoja!                    │
└─────────────────────────────────────────────────────────────┘
```

**Suunnittelupäätös taulukko:**

| Kysymys | Vastaus | Käytä |
|---------|---------|-------|
| Onko X luonnostaan Y? | Kyllä | **Inheritance** |
| Omistaako X Y:n? | Kyllä | **Composition** |
| Voiko X tehdä Y:tä? | Kyllä | **Interface** |

### 2. Rajapintojen 5 suurta hyötyä

**1. Useita rajapintoja - Ei moniperintäongelmaa**
```csharp
// ❌ Ei toimi - moniperintä luokille ei sallittu
public class HybridCar : ElectricCar, GasCar { }

// ✅ Toimii - rajapintoja voi olla useita!
public class HybridCar : Car, IElectric, IGas, IAutonomous
{
    // Toteuttaa kaikki rajapinnat!
}
```

**2. Polymorfismi - Käsittele eri objekteja yhtenäisesti**
```csharp
// Metodi ei välitä konkreettista tyyppiä
public void ProcessAllPlayable(List<IPlayable> games)
{
    foreach (IPlayable game in games)
    {
        game.Play(); // Toimii DigitalGame, PhysicalGame, MobileGame...
    }
}

// Lisää uusi tyyppi ilman että muutat metodia!
public class VRGame : Game, IPlayable
{
    public void Play() { Console.WriteLine("VR peli käynnistyy!"); }
}
// ✅ ProcessAllPlayable() toimii heti myös VRGame:lle!
```

**3. Testattavuus - Mock-objektit**
```csharp
// Tuotantokoodi käyttää rajapintaa
public class GameService
{
    private IDownloadable downloader;
    
    public GameService(IDownloadable downloader)
    {
        this.downloader = downloader;
    }
}

// Testissä voit antaa mock-toteutuksen:
public class MockDownloader : IDownloadable
{
    public void Download() { /* Ei oikeasti lataa */ }
}

// Testi:
var mock = new MockDownloader();
var service = new GameService(mock); // ✅ Testi helppo!
```

**4. Joustavuus - Lisää kykyjä helposti**
```csharp
// Vaihe 1: Perus peli
public class Game { }

// Vaihe 2: Lisää kyky
public class DigitalGame : Game, IDownloadable { }

// Vaihe 3: Lisää toinen kyky
public class DigitalGame : Game, IDownloadable, IPlayable { }

// Vaihe 4: Lisää kolmas...
public class DigitalGame : Game, IDownloadable, IPlayable, IRefundable { }

// ✅ Ei muita muutoksia tarvita! Vain rajapinta lisää.
```

**5. Sopimus - Takaa toteutuksen**
```csharp
// Rajapinta on SOPIMUS
public interface IDownloadable
{
    void Download();
}

// Luokka LUPAA toteuttaa
public class DigitalGame : Game, IDownloadable
{
    public void Download() { ... } // PAKKO toteuttaa!
}

// Jos unohdat:
public class DigitalGame : Game, IDownloadable
{
    // ❌ Compile error! Unohdit Download():n
}
```

### 3. Interface Segregation Principle - Pienet rajapinnat

**Ongelma - Yksi iso rajapinta:**
```csharp
// ❌ "God Interface" - liikaa vastuuta
public interface IGame
{
    void Download();
    void Ship(string address);
    void Play();
    void Pause();
    void Stop();
    void SaveProgress();
    void LoadProgress();
    void Refund();
    // ... 20 muuta
}

// Ongelma: PhysicalGame joutuu toteuttamaan Download() vaikka ei voi ladata!
```

**Ratkaisu - Pienet erikoistuneet rajapinnat:**
```csharp
// ✅ Pienet, fokusoidut rajapinnat
public interface IDownloadable { void Download(); }
public interface IShippable { void Ship(string address); }
public interface IPlayable { void Play(); void Pause(); void Stop(); }
public interface ISaveable { void SaveProgress(); void LoadProgress(); }

// Luokat toteuttavat VAIN tarvitsemansa:
public class DigitalGame : Game, IDownloadable, IPlayable, ISaveable { }
public class PhysicalGame : Game, IShippable, IPlayable { }
```

**Hyödyt:**
- Joustavuus (valitse tarvittavat)
- Selkeys (tarkoitus selvä)
- Ylläpidettävyys (pienet muutokset)

### 4. Käytännön esimerkki - Laajennettavuus

**Skenaario:** Haluat lisätä VR-pelin tukemaan:

**Inheritance-tavalla:**
```csharp
// ❌ Pitäisi luoda uusi luokka hierarkiassa
public class Game { }
public class DigitalGame : Game { }
public class VRDigitalGame : DigitalGame { }
// Hierarkia kasvaa, muutoksia joka puolella
```

**Interface-tavalla:**
```csharp
// ✅ Lisää vain rajapinta
public interface IVRSupported 
{
    void InitializeVR();
    void RenderVR();
}

public class VRGame : Game, IDownloadable, IPlayable, IVRSupported
{
    // Toteuta vain IVRSupported-metodit!
    // Ei muita muutoksia tarvita.
}

// Metodi joka käsittelee VR-pelejä:
public void SetupVRGames(List<IVRSupported> vrGames)
{
    foreach (IVRSupported game in vrGames)
    {
        game.InitializeVR();
    }
}
```

### 5. Yhteenveto - Milloin käyttää Interface?

**Käytä Interface kun:**
- ✅ Kuvaat **kykyjä** ("can-do"): Voi ladata, Voi lähettää
- ✅ Tarvitset **useita kykyjä**: IDownloadable + IPlayable + IRefundable
- ✅ Haluat **polymorfismia**: Käsittele eri tyyppejä yhtenäisesti
- ✅ Tarvitset **joustavuutta**: Lisää kykyjä helposti
- ✅ Haluat **testattavuutta**: Mock-objektit
- ✅ Epävarma perintä vs interface → **Käytä interface!**

**Älä käytä Interface kun:**
- ❌ Tarvitset **yhteistä toteutusta** → Käytä abstract class
- ❌ Tarvitset **kenttiä** → Käytä luokka/abstract class
- ❌ Tarvitset **konstruktoria** → Käytä luokka/abstract class
- ❌ Kuvaat **omistussuhdetta** → Käytä composition

---

**Seuraavaksi:** [Tehtävä 5: Polymorphism](Exercise-5-Polymorphism.md) - Yhdistävä tehtävä joka kokoaa kaiken!

---

## 📖 Lisälukemista

- [Interfaces - Syvällisempi katsaus](https://github.com/xamk-mire/Xamk-wiki/blob/main/C%23/fin/02-OOP-Concepts/Interfaces.md#best-practices)
- [Interface design patterns](https://github.com/xamk-mire/Xamk-wiki/blob/main/C%23/fin/02-OOP-Concepts/Interfaces.md#design-patterns-rajapinnoilla)
- [Dependency Injection with Interfaces](https://github.com/xamk-mire/Xamk-wiki/blob/main/C%23/fin/02-OOP-Concepts/Interfaces.md#dependency-injection)
