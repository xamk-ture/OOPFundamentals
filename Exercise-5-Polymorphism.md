# Tehtävä 5: Polymorphism - Yhdistävä tehtävä

## Tavoite

Tämän tehtävän jälkeen osaat:
- Yhdistää kaikki OOP-konseptit (Encapsulation, Inheritance, Composition, Interfaces)
- Käyttää polymorfismia käytännössä
- Käsitellä eri tyyppisiä objekteja yhtenäisesti
- Rakentaa toimivan pelinhallintajärjestelmän

## 📚 Teoria-aineisto

Ennen tehtävän aloittamista, varmista että hallitset:
- [Polymorphism (Polymorfismi)](https://github.com/xamk-mire/Xamk-wiki/blob/main/C%23/fin/02-OOP-Concepts/Polymorphism.md)
- [All OOP Concepts](https://github.com/xamk-mire/Xamk-wiki/blob/main/C%23/fin/02-OOP-Concepts/What-is-OOP.md)
- [OOP Techniques Overview](https://github.com/xamk-mire/Xamk-wiki/blob/main/C%23/fin/02-OOP-Concepts/OOP-Techniques-Overview.md)

---

## Kuvaus

Rakennat toimivan pelinhallintajärjestelmän joka yhdistää **kaikki** aiemmat tehtävät. Käytät polymorfismia käsittelemään eri tyyppisiä pelejä yhtenäisesti.

### Miksi polymorfismi on tärkeä?

Polymorfismi on **kruunujuveeli** - se yhdistää kaikki aiemmat OOP-konseptit ja tekee koodista todella tehokkaan.

**Ongelma 1: Type checking -helvetti**
```csharp
// ❌ Ilman polymorfismia - if-lauseiden sotku
public void ProcessGames(List<object> games)
{
    foreach (object item in games)
    {
        if (item is DigitalGame)
        {
            DigitalGame dg = (DigitalGame)item;
            dg.DisplayInfo();
            dg.Download();
        }
        else if (item is PhysicalGame)
        {
            PhysicalGame pg = (PhysicalGame)item;
            pg.DisplayInfo();
            pg.Ship("Address");
        }
        else if (item is MobileGame)
        {
            MobileGame mg = (MobileGame)item;
            mg.DisplayInfo();
            mg.InstallFromStore();
        }
        // Lisää tyyppi → Lisää koodia KAIKKIALLE!
    }
}

// Jos lisäät VRGame:n, pitää muuttaa:
// - ProcessGames()
// - ShowAllGames()
// - CalculateTotalValue()
// - ... 20 muuta metodia!
```

**Ongelma 2: Erillisiä listoja jokaiselle tyypille**
```csharp
// ❌ Ei voi käsitellä yhtenäisesti
private List<DigitalGame> digitalGames;
private List<PhysicalGame> physicalGames;
private List<MobileGame> mobileGames;

// Sama operaatio pitää tehdä kolmesti:
public void ShowAllGames()
{
    foreach (var g in digitalGames) g.DisplayInfo();
    foreach (var g in physicalGames) g.DisplayInfo();
    foreach (var g in mobileGames) g.DisplayInfo();
    // Kopioi-liitä inferno!
}
```

**Ratkaisu: Polymorfismi!**
```csharp
// ✅ Yhtenäinen käsittely
public void ProcessGames(List<Game> games)
{
    foreach (Game game in games)  // Polymorfismi toimii!
    {
        game.DisplayInfo(); // Kutsuu oikeaa versiota automaattisesti
        
        // Tarkista rajapinnat tarvittaessa:
        if (game is IDownloadable downloadable)
            downloadable.Download();
            
        if (game is IShippable shippable)
            shippable.Ship("Address");
    }
}

// ✅ Yksi lista kaikille tyypeille
private List<Game> games; // DigitalGame, PhysicalGame, MobileGame, VRGame...

// Lisää VRGame? Ei tarvitse muuttaa ProcessGames()-metodia!
// Polymorfismi hoitaa automaattisesti!
```

**Polymorfismin 5 suurta voimaa:**

**1. Yhtenäinen käsittely** - Yksi koodi, monet tyypit
```csharp
// Sama koodi toimii KAIKILLE Game-tyypeille
foreach (Game game in games)
{
    game.DisplayInfo(); // Automaattisesti oikea versio!
}
```

**2. Skaalautuvuus** - Lisää tyyppejä ilman muutoksia
```csharp
// Lisää uusi tyyppi:
public class VRGame : Game, IPlayable { ... }

// Kaikki olemassa olevat metodit toimivat heti:
library.AddGame(new VRGame(...)); // ✅ Toimii!
library.DisplayAllGames();         // ✅ Toimii!
library.PlayAllGames();            // ✅ Toimii!
// Ei yhtään muutosta vanhoihin metodeihin!
```

**3. Selkeys** - Ei tyyppitarkistuksia kaikkialla
```csharp
// ❌ Ilman polymorfismia
if (game is DigitalGame) { ... }
else if (game is PhysicalGame) { ... }

// ✅ Polymorfismilla
game.DisplayInfo(); // Selkeää ja yksinkertaista!
```

**4. Joustavuus** - Vaihdettavat toteutukset
```csharp
// Voit vaihtaa objektia ajonaikana
Game game = new DigitalGame(...);
// Myöhemmin:
game = new PhysicalGame(...);
// Sama rajapinta, eri toteutus!
```

**5. Testattavuus** - Mock-objektit helposti
```csharp
// Testi: Käytä mock-objektia
public class MockGame : Game
{
    public override void DisplayInfo()
    {
        Console.WriteLine("Mock - ei oikeaa dataa");
    }
}

// Testissä:
List<Game> games = new List<Game> { new MockGame() };
ProcessGames(games); // Toimii!
```

**Tärkeää:** Polymorfismi on **kaikki aiemmat konseptit yhdessä**:
- **Encapsulation** → Piilotetaan toteutusyksityiskohdat
- **Inheritance** → Yhteinen yläluokka (Game)
- **Interfaces** → Yhteiset rajapinnat (IPlayable, IDownloadable)
- **Polymorfismi** → Käsittele kaikkia yhtenäisesti

**Todellinen voima:** Open/Closed Principle
```
"Avoin laajennuksille, suljettu muutoksilta"
```
- ✅ Voit lisätä uusia tyyppejä (auki laajennuksille)
- ✅ Ei tarvitse muuttaa vanhaa koodia (suljettu muutoksilta)

---

## Vaatimukset

Projektirakenne

**VALMIS KOKONAISUUS** - Kaikki tehtävät yhdessä:

```
GameLibrarySystem/
│
├── Program.cs              # Pääohjelma - testaa polymorfismia
│
├── Interfaces/             # Rajapinnat ("can-do")
│   ├── IDownloadable.cs   
│   ├── IShippable.cs      
│   ├── IPlayable.cs       
│   └── IMultiplayer.cs    
│
└── Models/                 # Tietomallit
    ├── Game.cs            # Yläluokka (virtual metodit)
    ├── DigitalGame.cs     # Aliluokka + rajapinnat
    ├── PhysicalGame.cs    # Aliluokka + rajapinnat
    │
    ├── Developer.cs       # Komponentti (composition)
    ├── Review.cs          # Komponentti (composition)
    │
    └── GameLibrary.cs     # Pääluokka - Polymorfismi täällä!
```

**Mikä muuttuu Tehtävä 4:stä?**
- `GameLibrary.cs` - Laajennettu monilla metodeilla
- Kaikki muu on valmista jo Tehtävä 4:stä

### Osa 1: Täydellinen GameLibrary

**Miksi tämä on polymorfismin huipentuma?**

Tässä näet miten **kaikki** aiemmat konseptit toimivat yhdessä:
- **Encapsulation:** Private `games` lista, public metodit
- **Inheritance:** `List<Game>` voi sisältää DigitalGame, PhysicalGame...
- **Composition:** GameLibrary OMISTAA List<Game>
- **Interfaces:** Tarkistamme IPlayable, IDownloadable jne.
- **Polymorfismi:** Sama koodi toimii kaikille Game-tyypeille!

**Käytännön voima:**
```csharp
// Yksi lista, monet tyypit - TÄMÄ ON POLYMORFISMIA!
private List<Game> games; 

// Voit lisätä mitä vain Game-tyyppisiä:
games.Add(new DigitalGame(...));  // ✅
games.Add(new PhysicalGame(...)); // ✅
games.Add(new VRGame(...));       // ✅ (jos luot sellaisen)

// Käsittely yhtenäistä:
foreach (Game game in games)
{
    game.DisplayInfo(); // Kutsuu OIKEAA versiota automaattisesti!
}
```

Laajenna `GameLibrary` -luokkaa:

```csharp
public class GameLibrary
{
    // ═══════════════════════════════════════════════════════
    // ENCAPSULATION - Suojataan data
    // ═══════════════════════════════════════════════════════
    private string ownerName;
    private List<Game> games; // POLYMORFISMI: Yksi lista, monet tyypit!
    
    public GameLibrary(string ownerName)
    {
        this.ownerName = ownerName;
        games = new List<Game>();
    }
    
    // ═══════════════════════════════════════════════════════
    // POLYMORFISMI - Parametri on Game, toimii kaikille aliluokille!
    // ═══════════════════════════════════════════════════════
    public void AddGame(Game game)
    {
        // Voi olla: DigitalGame, PhysicalGame, MobileGame, VRGame...
        // Kaikki hyväksytään koska ne OVAT Game!
        games.Add(game);
        Console.WriteLine($"'{game.Title}' lisätty kirjastoon!");
    }
    
    // ═══════════════════════════════════════════════════════
    // POLYMORFISMI + INTERFACE - Pattern matching
    // ═══════════════════════════════════════════════════════
    public void PlayAllGames()
    {
        Console.WriteLine($"\n=== Pelataan kaikki pelit ===\n");
        
        //  POLYMORFISMI: games sisältää eri tyyppisiä objekteja
        foreach (Game game in games)
        {
            // PATTERN MATCHING: Tarkista tukeeko IPlayable-rajapintaa
            // Jos tukee, muunna "playable" muuttujaksi
            if (game is IPlayable playable)
            {
                playable.Play(); // Kutsuu oikeaa toteutusta!
                // DigitalGame → Steam-versio
                // PhysicalGame → Levyversio
            }
        }
        
        // Miksi tämä on tehokasta?
        // - Ei tarvitse tietää tarkkaa tyyppiä
        // - Toimii kaikille jotka toteuttavat IPlayable:n
        // - Lisää uusi tyyppi? Toimii automaattisesti!
    }
    
    // ═══════════════════════════════════════════════════════
    // POLYMORFISMI + INTERFACE - Suodata rajapinnan mukaan
    // ═══════════════════════════════════════════════════════
    public void DownloadAllDigitalGames()
    {
        Console.WriteLine("\n=== Ladataan digitaaliset pelit ===\n");
        
        foreach (Game game in games)
        {
            // Vain ne jotka VOIVAT ladata (IDownloadable)
            if (game is IDownloadable downloadable)
            {
                downloadable.Download();
                // DigitalGame → Toimii 
                // PhysicalGame → Ei toteutettu, ei kutsuta 
            }
        }
        
        // Sama lista, eri käyttäytyminen - polymorfismin voima!
    }
    
    // Lähetä kaikki fyysiset pelit
    public void ShipAllPhysicalGames(string address)
    {
        Console.WriteLine($"\n=== Lähetetään fyysiset pelit: {address} ===\n");
        
        decimal totalCost = 0;
        int gamesShipped = 0;
        
        foreach (Game game in games)
        {
            if (game is IShippable shippable)
            {
                shippable.Ship(address);
                totalCost += shippable.GetShippingCost();
                gamesShipped++;
                Console.WriteLine();
            }
        }
        
        if (gamesShipped > 0)
        {
            Console.WriteLine($"Yhteensä {gamesShipped} peliä lähetetty");
            Console.WriteLine($"Kokonaistoimituskulu: {totalCost:C}");
        }
    }
    
    // Listaa moninpelit
    public void DisplayMultiplayerGames()
    {
        Console.WriteLine("\n=== Moninpelit ===\n");
        
        foreach (Game game in games)
        {
            if (game is IMultiplayer multiplayer && multiplayer.GetMaxPlayers() > 1)
            {
                Console.WriteLine($"{game.Title}:");
                Console.WriteLine($"  Pelaajia: {multiplayer.GetMaxPlayers()}");
                Console.WriteLine($"  Verkko: {(multiplayer.SupportsOnlinePlay() ? "Kyllä" : "Ei")}");
                Console.WriteLine($"  Paikallinen co-op: {(multiplayer.SupportsLocalCoop() ? "Kyllä" : "Ei")}");
                Console.WriteLine();
            }
        }
    }
    
    // ═══════════════════════════════════════════════════════
    // TYPE CHECKING - Tarkista konkreettinen tyyppi
    // ═══════════════════════════════════════════════════════
    public void DisplayGamesByType()
    {
        int digitalCount = 0;
        int physicalCount = 0;
        double totalDigitalSize = 0;
        
        //  POLYMORFISMI: Käy läpi kaikki Game-tyyppiset
        foreach (Game game in games)
        {
            // TYPE CHECKING: Tarkista konkreettinen tyyppi
            if (game is DigitalGame digital)
            {
                // Pattern matching: "digital" muuttuja nyt DigitalGame-tyyppiä
                digitalCount++;
                totalDigitalSize += digital.FileSizeGB; // Voi käyttää erikoisominaisuuksia!
            }
            else if (game is PhysicalGame)
            {
                physicalCount++;
            }
        }
        
        Console.WriteLine("\n=== Tilastot tyypeittäin ===");
        Console.WriteLine($"Digitaalisia pelejä: {digitalCount} ({totalDigitalSize:F1} GB)");
        Console.WriteLine($"Fyysisiä pelejä: {physicalCount}");
        
        // Huom! Type checking käytetään vain kun TODELLA tarvitaan
        // Yleensä rajapinnat (IDownloadable) ovat parempi valinta
    }
    
    // Hae pelit kehittäjän mukaan
    public List<Game> GetGamesByDeveloper(string developerName)
    {
        List<Game> result = new List<Game>();
        
        foreach (Game game in games)
        {
            if (game.Developer != null && game.Developer.Name == developerName)
            {
                result.Add(game);
            }
        }
        
        return result;
    }
    
    // ═══════════════════════════════════════════════════════
    // POLYMORFISMI - Virtual/Override mekanismi
    // ═══════════════════════════════════════════════════════
    public void DisplayAllGamesDetailed()
    {
        Console.WriteLine($"\n=== {ownerName}:n pelikirjasto - Yksityiskohdat ===\n");
        
        foreach (Game game in games)
        {
            //  POLYMORFISMIN YDIN: game.DisplayInfo()
            // - Game-muuttuja, mutta oikea toteutus kutsutaan!
            // - DigitalGame → Näyttää digitaalisen pelin tiedot
            // - PhysicalGame → Näyttää fyysisen pelin tiedot
            // - Automaattisesti oikea versio (virtual/override)
            game.DisplayInfo(); 
            
            Console.WriteLine(new string('-', 50));
        }
        
        // Tämä on polymorfismin kauneus:
        // - Kirjoitat koodin kerran
        // - Toimii kaikille tyypeille
        // - Lisää uusi tyyppi → toimii heti!
    }
}

//  YHTEENVETO - Mitä GameLibrary demonstroi? 
//
// 1. POLYMORFISMI: List<Game> sisältää eri tyyppejä
// 2. ENCAPSULATION: private games, public metodit
// 3. COMPOSITION: GameLibrary OMISTAA List<Game>
// 4. INTERFACES: Käytämme IPlayable, IDownloadable...
// 5. INHERITANCE: Game on yläluokka, DigitalGame/PhysicalGame aliluokkia
//
// Kaikki OOP-konseptit yhdessä!
```

---

### Osa 2: GameManager luokka

Luo `GameManager` joka hallinnoi useita kirjastoja:

```csharp
public class GameManager
{
    private List<GameLibrary> libraries;
    
    public GameManager()
    {
        libraries = new List<GameLibrary>();
    }
    
    public void AddLibrary(GameLibrary library)
    {
        libraries.Add(library);
    }
    
    public void DisplayAllLibraries()
    {
        foreach (GameLibrary library in libraries)
        {
            library.DisplayAllGamesDetailed();
        }
    }
    
    // Hae suosituimmat pelit kaikista kirjastoista
    public List<Game> GetTopRatedGamesAcrossLibraries(int count)
    {
        List<Game> allGames = new List<Game>();
        
        foreach (GameLibrary library in libraries)
        {
            // Tässä tarvittaisiin pääsy games-listaan
            // Yksinkertaistettu versio
        }
        
        return allGames;
    }
}
```

---



**Koko projektin arkkitehtuuri:**
```
┌─────────────────────────────────────────────────────────────┐
│  POLYMORPHISM (Tehtävä 5) - Käytä kaikkea yhtenäisesti      │
│  ═══════════════════════════════════════════════════════    │
│  GameLibrary sisältää List<Game>                            │
│  Metodit käsittelevät kaikki Game-tyypit polymorfismilla    │
└─────────────────────────────────────────────────────────────┘
                          ↓ käyttää
┌─────────────────────────────────────────────────────────────┐
│  INTERFACES (Tehtävä 4) - Kykyjä                            │
│  ═══════════════════════════                                │
│  IDownloadable, IShippable, IPlayable, IMultiplayer         │
└─────────────────────────────────────────────────────────────┘
                          ↓ toteuttavat
┌─────────────────────────────────────────────────────────────┐
│  COMPOSITION (Tehtävä 3) - "Has-a"                          │
│  ═════════════════════════════════                          │
│  Game sisältää Developer ja List<Review>                    │
└─────────────────────────────────────────────────────────────┘
                          ↓ käyttää
┌─────────────────────────────────────────────────────────────┐
│  INHERITANCE (Tehtävä 2) - "Is-a"                           │
│  ══════════════════════════════════                         │
│  DigitalGame ja PhysicalGame perivät Game:n                 │
└─────────────────────────────────────────────────────────────┘
                          ↓ rakentuu
┌─────────────────────────────────────────────────────────────┐
│  ENCAPSULATION (Tehtävä 1) - Suojaus                        │
│  ═══════════════════════════════════════                    │
│  Kaikki luokat: private kentät, public propertyt            │
└─────────────────────────────────────────────────────────────┘
```

**Namespace-viittaukset:**
```csharp
// GameLibrary.cs - MUOKATAAN
using GameLibrarySystem.Interfaces; // Tarkista rajapinnat

namespace GameLibrarySystem.Models
{
    public class GameLibrary
    {
        private List<Game> games; // ⭐ POLYMORFISMI - Yksi lista, monet tyypit!
        
        public void AddGame(Game game) 
        { 
            // Voi olla DigitalGame, PhysicalGame, MobileGame...
            games.Add(game); 
        }
        
        public void PlayAllGames()
        {
            foreach (Game game in games) // POLYMORFISMI!
            {
                if (game is IPlayable playable)
                {
                    playable.Play(); // INTERFACE + POLYMORFISMI!
                }
            }
        }
        
        // ... Lisää polymorfisia metodeja (ks. Osa 1)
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
            // Testaa KAIKKEA polymorfismilla!
        }
    }
}
```

**Lopullinen kokonaisuus:**
- **8 luokka-tiedostoa** (Game, DigitalGame, PhysicalGame, Developer, Review, GameLibrary + 2 rajapintaa)
- **4 rajapintatiedostoa** (IDownloadable, IShippable, IPlayable, IMultiplayer)
- **1 pääohjelma** (Program.cs)
- **2 kansiota** (Models, Interfaces)

**Tämä on täydellinen OOP-esimerkki joka yhdistää:**
1. ✅ Encapsulation - Private/public oikein
2. ✅ Inheritance - Game → DigitalGame/PhysicalGame
3. ✅ Composition - Game omistaa Developer & Reviews
4. ✅ Interfaces - Useita rajapintoja per luokka
5. ✅ Polymorphism - List<Game> käsittelee kaikkia yhtenäisesti

---

## Testaus - Kokonaisuus

```csharp
class Program
{
    static void Main(string[] args)
    {
        Console.WriteLine("=== TEHTÄVÄ 5: Polymorphism - Yhdistävä tehtävä ===\n");

        // Luo kehittäjiä (Composition)
        Developer cdpr = new Developer("CD Projekt Red", "Puola", 1994);
        Developer nintendo = new Developer("Nintendo", "Japani", 1889);
        Developer fromSoft = new Developer("FromSoftware", "Japani", 1986);

        // Luo kirjasto
        GameLibrary myLibrary = new GameLibrary("Matti Meikäläinen");

        // Lisää eri tyyppisiä pelejä (Polymorfismi!)
        DigitalGame game1 = new DigitalGame(
            "Cyberpunk 2077", 59.99m, 2020, cdpr, 70, "Steam"
        );
        game1.MaxPlayers = 1;
        game1.AddReview(new Review("IGN", 8.5, "Great game!"));
        game1.AddReview(new Review("GameSpot", 7.0, "Good but buggy"));

        DigitalGame game2 = new DigitalGame(
            "Elden Ring", 59.99m, 2022, fromSoft, 60, "Steam"
        );
        game2.MaxPlayers = 4;
        game2.OnlinePlay = true;
        game2.AddReview(new Review("IGN", 10.0, "Masterpiece"));

        PhysicalGame game3 = new PhysicalGame(
            "Zelda: BOTW", 49.99m, 2017, nintendo, "Cartridge", true
        );
        game3.AddReview(new Review("IGN", 10.0, "Perfect"));
        game3.AddReview(new Review("GameSpot", 10.0, "Flawless"));

        // Lisää kirjastoon (Polymorfismi - Game yläluokka)
        myLibrary.AddGame(game1);
        myLibrary.AddGame(game2);
        myLibrary.AddGame(game3);
        Console.WriteLine();

        // Näytä yksityiskohdat (Polymorfismi)
        myLibrary.DisplayAllGamesDetailed();

        // Pelaa kaikkia (Polymorfismi + Interfaces)
        myLibrary.PlayAllGames();

        // Lataa digitaaliset (Polymorfismi + Interfaces)
        myLibrary.DownloadAllDigitalGames();

        // Lähetä fyysiset (Polymorfismi + Interfaces)
        myLibrary.ShipAllPhysicalGames("Metsätie 5, 12345 Metsäkylä");

        // Moninpelit (Polymorfismi + Interfaces)
        myLibrary.DisplayMultiplayerGames();

        // Tilastot
        myLibrary.DisplayGamesByType();

        // Kehittäjän pelit
        Console.WriteLine("\n=== CD Projekt Red:n pelit ===");
        List<Game> cdprGames = myLibrary.GetGamesByDeveloper("CD Projekt Red");
        foreach (Game game in cdprGames)
        {
            Console.WriteLine($"- {game.Title} ({game.Rating:F1}/10)");
        }

        Console.WriteLine("\n\nPaina Enter lopettaaksesi...");
        Console.ReadLine();
    }
}
```

---

## Jatko-osat

Kun perus polymorfismi toimii, lisätään käytännön toiminnallisuutta:

### Osa 3: Suodatus ja järjestäminen

**Miksi:** Oikeat sovellukset tarvitsevat hakua, suodatusta ja järjestämistä. Polymorfismi tekee tästä helppoa.

Lisää `GameLibrary` -luokkaan:

```csharp
// Suodatukset
public List<Game> GetExpensiveGames(decimal priceLimit = 50m)
{
    List<Game> expensive = new List<Game>();
    foreach (Game game in games)
    {
        if (game.Price > priceLimit)
            expensive.Add(game);
    }
    return expensive;
}

public List<Game> GetNewGames(int maxYearsOld = 2)
{
    List<Game> newGames = new List<Game>();
    foreach (Game game in games)
    {
        if (game.IsNew())
            newGames.Add(game);
    }
    return newGames;
}

public List<Game> GetTopRated(int count)
{
    // Järjestä rating:in mukaan
    List<Game> sortedGames = new List<Game>(games);
    sortedGames.Sort((g1, g2) => g2.Rating.CompareTo(g1.Rating));
    
    // Palauta top N
    List<Game> topGames = new List<Game>();
    for (int i = 0; i < count && i < sortedGames.Count; i++)
    {
        topGames.Add(sortedGames[i]);
    }
    return topGames;
}

// Järjestäminen
public void SortByPrice()
{
    games.Sort((g1, g2) => g1.Price.CompareTo(g2.Price));
}

public void SortByRating()
{
    games.Sort((g1, g2) => g2.Rating.CompareTo(g1.Rating)); // Korkein ensin
}

public void SortByYear()
{
    games.Sort((g1, g2) => g2.ReleaseYear.CompareTo(g1.ReleaseYear)); // Uusin ensin
}

// Haku
public List<Game> SearchGames(string keyword)
{
    List<Game> results = new List<Game>();
    keyword = keyword.ToLower();
    
    foreach (Game game in games)
    {
        // Hae nimestä tai kehittäjästä
        if (game.Title.ToLower().Contains(keyword) ||
            (game.Developer != null && game.Developer.Name.ToLower().Contains(keyword)))
        {
            results.Add(game);
        }
    }
    
    return results;
}
```

---

## Vinkit

### 1. Polymorfismin perustyypit

**Runtime Polymorfismi (Virtual/Override):**
```csharp
// Yläluokka
public class Game
{
    public virtual void DisplayInfo() 
    { 
        Console.WriteLine("Perus peli"); 
    }
}

// Aliluokka
public class DigitalGame : Game
{
    public override void DisplayInfo()
    {
        Console.WriteLine("Digitaalinen peli");
    }
}

// Käyttö - POLYMORFISMI!
Game game = new DigitalGame();
game.DisplayInfo(); // Tulostaa: "Digitaalinen peli"
// Muuttuja on Game, mutta käyttäytyy kuin DigitalGame!
```

**Interface Polymorfismi:**
```csharp
IPlayable playable = new DigitalGame(...);
playable.Play(); // Kutsuu DigitalGame:n toteutusta

IPlayable playable2 = new PhysicalGame(...);
playable2.Play(); // Kutsuu PhysicalGame:n toteutusta

// Sama rajapinta, eri toteutus!
```

### 2. Pattern Matching - `is` operaattori

**Perus tarkistus:**
```csharp
if (game is DigitalGame)
{
    // game on DigitalGame
}
```

**Tarkistus + muunnos (Pattern matching):**
```csharp
if (game is DigitalGame digital)
{
    // digital on nyt DigitalGame-tyyppinen
    Console.WriteLine(digital.FileSizeGB); // Voi käyttää heti!
}
```

**Rajapintatarkistus:**
```csharp
if (game is IDownloadable downloadable)
{
    downloadable.Download(); // Voi kutsua heti!
}
```

### 3. Milloin käyttää Type Checking vs Interface?

**❌ Vältä type checking:ia jos mahdollista:**
```csharp
// Huono - liikaa type checking:ia
foreach (Game game in games)
{
    if (game is DigitalGame)
        ((DigitalGame)game).Download();
    else if (game is PhysicalGame)
        ((PhysicalGame)game).Ship("Address");
}
```

**✅ Käytä rajapintoja:**
```csharp
// Hyvä - rajapinnat
foreach (Game game in games)
{
    if (game is IDownloadable downloadable)
        downloadable.Download();
        
    if (game is IShippable shippable)
        shippable.Ship("Address");
}
```

**Milloin type checking ON ok:**
- Tilastot (laske tyyppejä)
- Tyyppikohtainen logiikka (esim. FileSizeGB vain DigitalGame:lla)
- Debug/logging

### 4. List<Base> polymorfismin voima

```csharp
//  Polymorfinen lista
List<Game> games = new List<Game>
{
    new DigitalGame(...),    // Aliluokka 1
    new PhysicalGame(...),   // Aliluokka 2
    new MobileGame(...),     // Aliluokka 3
    new VRGame(...)          // Aliluokka 4
};

// Yksi loop, kaikki tyypit
foreach (Game game in games)
{
    game.DisplayInfo(); // Polymorfismi - oikea versio jokaiselle!
}

// Lisää uusi tyyppi CloudGame?
// - Lisää listaan: games.Add(new CloudGame(...))
// - Loop toimii automaattisesti!
// - Ei muutoksia olemassa olevaan koodiin!
```

### 5. Yleiset virheet ja korjaukset

**Virhe 1: Unohdat virtual/override**
```csharp
// ❌ VÄÄRIN - ei virtual
public class Game
{
    public void DisplayInfo() { } // Ei virtual!
}

public class DigitalGame : Game
{
    public new void DisplayInfo() { } // new piilottaa, ei ylikirjoita!
}

// Ongelma:
Game game = new DigitalGame();
game.DisplayInfo(); // Kutsuu Game:n versiota! ❌

// ✅ OIKEIN
public class Game
{
    public virtual void DisplayInfo() { }
}

public class DigitalGame : Game
{
    public override void DisplayInfo() { }
}

Game game = new DigitalGame();
game.DisplayInfo(); // Kutsuu DigitalGame:n versiota! ✅
```

**Virhe 2: Käytät väärää tyyppiä listassa**
```csharp
// ❌ VÄÄRIN - liian spesifinen
List<DigitalGame> games = new List<DigitalGame>();
games.Add(new PhysicalGame(...)); // ❌ Ei toimi!

// ✅ OIKEIN - yläluokka
List<Game> games = new List<Game>();
games.Add(new DigitalGame(...));  // ✅ Toimii
games.Add(new PhysicalGame(...)); // ✅ Toimii
```

**Virhe 3: Castet ilman tarkistusta**
```csharp
// ❌ VÄÄRIN - voi kaatua
DigitalGame digital = (DigitalGame)game; // Entä jos PhysicalGame?
digital.Download(); // Runtime error!

// ✅ OIKEIN - tarkista ensin
if (game is DigitalGame digital)
{
    digital.Download(); // Turvallista!
}
```

**Virhe 4: Liikaa type checking:ia**
```csharp
// ❌ VÄÄRIN - liikaa if:ejä
if (game is DigitalGame)
{
    // 50 riviä koodia...
}
else if (game is PhysicalGame)
{
    // 50 riviä koodia...
}
else if (game is MobileGame)
{
    // 50 riviä koodia...
}
// Tämä on merkki että polymorfismi ei toimi!

// ✅ OIKEIN - yksi rivi
game.DisplayInfo(); // Polymorfismi hoitaa!
```

### 6. Polymorfismi vs Switch/If-lauseet

**Kysymys:** Milloin käyttää polymorfismia vs if/switch?

**Käytä Polymorfismia kun:**
```csharp
// ✅ Sama operaatio, eri toteutukset
game.Play(); // Jokaisella tyypillä oma Play()

// ✅ Laajennettavuus tärkeää
// Lisää uusi tyyppi → ei muutoksia
```

**Käytä If/Switch kun:**
```csharp
// ✅ Eri operaatiot eri tapauksille
switch (userChoice)
{
    case "load": LoadGame(); break;
    case "save": SaveGame(); break;
    case "quit": Quit(); break;
}

// ✅ Yksinkertainen logiikka
if (price > 100)
    ApplyDiscount();
```

---

## Mitä opimme?

### Kaikki OOP-konseptit yhdessä - Täydellinen yhteenveto

Tässä näet miten **kaikki 5 tehtävää** yhdistyvät yhdeksi toimivaksi järjestelmäksi:

```
┌─────────────────────────────────────────────────────────────┐
│  TEHTÄVÄ 1: ENCAPSULATION                                   │
│  ═══════════════════════════                                │
│  Suojaa ja validoi data                                     │
└─────────────────────────────────────────────────────────────┘
                          ↓
                    Käytetään kaikissa luokissa
                          ↓
┌─────────────────────────────────────────────────────────────┐
│  TEHTÄVÄ 2: INHERITANCE                                     │
│  ════════════════════════                                   │
│  DigitalGame ja PhysicalGame perivät Game:n                 │
└─────────────────────────────────────────────────────────────┘
                          ↓
            Jaa yhteinen koodi, erikoista tarvittaessa
                          ↓
┌─────────────────────────────────────────────────────────────┐
│  TEHTÄVÄ 3: COMPOSITION                                     │
│  ════════════════════════                                   │
│  Game OMISTAA Developer ja Reviews                          │
│  GameLibrary OMISTAA List<Game>                             │
└─────────────────────────────────────────────────────────────┘
                          ↓
              Rakenna monimutkaisia objekteja osista
                          ↓
┌─────────────────────────────────────────────────────────────┐
│  TEHTÄVÄ 4: INTERFACES                                      │
│  ═══════════════════════                                    │
│  IPlayable, IDownloadable, IShippable...                    │
│  Luokat toteuttavat useita rajapintoja                      │
└─────────────────────────────────────────────────────────────┘
                          ↓
                Määrittele kykyjä, ei hierarkiaa
                          ↓
┌─────────────────────────────────────────────────────────────┐
│  TEHTÄVÄ 5: POLYMORPHISM  KRUUNAA KAIKEN               │
│  ═══════════════════════════════════════════                │
│  Käsittele kaikkia yhtenäisesti                             │
│  List<Game> - yksi lista, monet tyypit                      │
└─────────────────────────────────────────────────────────────┘
```

### 1. ENCAPSULATION - Perusta kaikelle

```csharp
// TEHTÄVÄ 1: Kaikki data suojattu ja validoitu
public class Game
{
    private string title;
    public string Title 
    { 
        get { return title; }
        set 
        {
            if (string.IsNullOrWhiteSpace(value))
                throw new ArgumentException("Nimi ei voi olla tyhjä");
            title = value;
        }
    }
    
    private decimal price;
    public decimal Price 
    { 
        get { return price; }
        set 
        {
            if (value < 0)
                throw new ArgumentOutOfRangeException("Hinta ei voi olla negatiivinen");
            price = value;
        }
    }
}

// Käytetään: KAIKISSA luokissa (Game, DigitalGame, PhysicalGame...)
```

### 2. INHERITANCE - Jaa yhteinen koodi

```csharp
// TEHTÄVÄ 2: Yhteinen koodi yläluokassa
public class Game
{
    public string Title { get; set; }
    public decimal Price { get; set; }
    
    public virtual void DisplayInfo() // ← virtual = voi ylikirjoittaa
    {
        Console.WriteLine($"Peli: {Title}");
        Console.WriteLine($"Hinta: {Price:C}");
    }
}

// Aliluokat erikoistuvat
public class DigitalGame : Game
{
    public double FileSizeGB { get; set; }
    
    public override void DisplayInfo() // ← override = ylikirjoita
    {
        base.DisplayInfo(); // Kutsu yläluokan versiota
        Console.WriteLine($"Koko: {FileSizeGB:F1} GB"); // Lisää omat tiedot
    }
}

public class PhysicalGame : Game
{
    public string Format { get; set; }
    
    public override void DisplayInfo()
    {
        base.DisplayInfo();
        Console.WriteLine($"Formaatti: {Format}");
    }
}

// Käytetään: Polymorfismissa - Game muuttuja, mutta oikea DisplayInfo() kutsutaan!
```

### 3. COMPOSITION - Rakenna osista

```csharp
// TEHTÄVÄ 3: Objektit koostuvat muista objekteista
public class Game
{
    // Game OMISTAA Developer:in (composition)
    public Developer Developer { get; set; }
    
    // Game OMISTAA Review-listan (composition)
    private List<Review> reviews = new List<Review>();
    
    public void AddReview(Review review)
    {
        reviews.Add(review);
    }
}

public class GameLibrary
{
    // GameLibrary OMISTAA Game-listan (composition)
    private List<Game> games = new List<Game>();
    
    public void AddGame(Game game)
    {
        games.Add(game); // Voi olla DigitalGame, PhysicalGame...
    }
}

// Käytetään: Developer voi olla useassa Game:ssa (uudelleenkäyttö)
```

### 4. INTERFACES - Määrittele kykyjä

```csharp
//TEHTÄVÄ 4: Rajapinnat kuvaavat mitä objekti VOI tehdä
public interface IPlayable
{
    void Play();
    void Pause();
    void Stop();
}

public interface IDownloadable
{
    void Download();
    double GetDownloadSizeGB();
}

// Luokat toteuttavat useita rajapintoja
public class DigitalGame : Game, IPlayable, IDownloadable
{
    // TÄYTYY toteuttaa molemmat rajapinnat
    public void Play() { Console.WriteLine("Digitaalinen peli käynnistyy"); }
    public void Pause() { Console.WriteLine("Pysäytetty"); }
    public void Stop() { Console.WriteLine("Suljettu"); }
    
    public void Download() { Console.WriteLine("Ladataan..."); }
    public double GetDownloadSizeGB() { return 70.5; }
}

// Käytetään: Polymorfismissa rajapintojen kautta
```

### 5. POLYMORPHISM -  Yhdistää kaiken 

```csharp
// TEHTÄVÄ 5: POLYMORFISMI - Kaikki konseptit yhdessä!

// ═══════════════════════════════════════════════════════
// ENCAPSULATION toimii - data suojattua
// ═══════════════════════════════════════════════════════
private List<Game> games = new List<Game>();

// ═══════════════════════════════════════════════════════
// INHERITANCE + POLYMORPHISM - Yksi lista, monet tyypit
// ═══════════════════════════════════════════════════════
games.Add(new DigitalGame(...));  // DigitalGame ON Game ✅
games.Add(new PhysicalGame(...)); // PhysicalGame ON Game ✅
games.Add(new MobileGame(...));   // MobileGame ON Game ✅

// ═══════════════════════════════════════════════════════
// POLYMORPHISM - Käsittele yhtenäisesti
// ═══════════════════════════════════════════════════════
foreach (Game game in games) // Muuttuja on Game...
{
    // VIRTUAL/OVERRIDE - Oikea versio kutsutaan automaattisesti!
    game.DisplayInfo(); 
    // DigitalGame → Näyttää digitaalipelin tiedot
    // PhysicalGame → Näyttää fyysisen pelin tiedot
    // Ei if/else tarvita!
    
    // ═══════════════════════════════════════════════════
    // INTERFACES + POLYMORPHISM - Suodata rajapinnoilla
    // ═══════════════════════════════════════════════════
    if (game is IPlayable playable)
    {
        playable.Play(); // Vain jos toteuttaa IPlayable:n
    }
    
    if (game is IDownloadable downloadable)
    {
        downloadable.Download(); // Vain jos toteuttaa IDownloadable:n
    }
}

// ═══════════════════════════════════════════════════════
// COMPOSITION - GameLibrary OMISTAA games-listan
// ═══════════════════════════════════════════════════════
// Koko rakenne:
// GameLibrary
//   └─ List<Game>
//       ├─ DigitalGame
//       │    └─ Developer (composition)
//       │    └─ List<Review> (composition)
//       └─ PhysicalGame
//            └─ Developer (composition)
//            └─ List<Review> (composition)
```

### Käytännön esimerkki - Kaikki yhdessä

```csharp
// ═══════════════════════════════════════════════════════
// KOKONAINEN ESIMERKKI - Kaikki konseptit
// ═══════════════════════════════════════════════════════

// 1. COMPOSITION - Luo kehittäjä
Developer cdpr = new Developer("CD Projekt Red", "Puola", 1994);

// 2. INHERITANCE - Luo aliluokka-objekti
DigitalGame game = new DigitalGame("Cyberpunk", 60m, 2020, cdpr, 70, "Steam");

// 3. ENCAPSULATION - Validointi toimii
// game.Price = -10; // ❌ Heittää exceptionin!

// 4. COMPOSITION - Lisää arvostelu
game.AddReview(new Review("IGN", 8.5, "Good game"));

// 5. INTERFACES - Toteuttaa useita rajapintoja
IPlayable playable = game;    // ✅ Toimii
IDownloadable down = game;    // ✅ Toimii
// IShippable ship = game;    // ❌ Ei toteutettu

// 6. POLYMORPHISM - Käsittele Game:na
List<Game> games = new List<Game> { game };
foreach (Game g in games)
{
    g.DisplayInfo(); // Polymorfismi - kutsuu DigitalGame:n versiota!
}

//  KAIKKI KONSEPTIT TOIMIVAT YHDESSÄ! 
```

### Miksi tämä on tehokasta?

**1. Yhtenäinen käsittely** - Yksi koodi, monet tyypit
```csharp
// Sama metodi toimii KAIKILLE Game-tyypeille
public void ProcessGames(List<Game> games)
{
    foreach (Game game in games)
    {
        game.DisplayInfo(); // Polymorfismi!
    }
}

// Lisää uusi VRGame? Toimii heti!
ProcessGames(new List<Game> { new VRGame(...) });
```

**2. Laajennettavuus** - Lisää tyyppejä ilman muutoksia
```csharp
// Vanha koodi:
List<Game> games = new List<Game>
{
    new DigitalGame(...),
    new PhysicalGame(...)
};

// Lisää uusi tyyppi - EI MUUTOKSIA vanhaan koodiin!
games.Add(new CloudGame(...)); // ✅ Toimii heti
games.Add(new VRGame(...));    // ✅ Toimii heti

// Kaikki metodit toimivat automaattisesti:
// - DisplayAllGames() ✅
// - PlayAllGames() ✅
// - GetTopRated() ✅
```

**3. Ylläpidettävyys** - Muutokset paikallisia
```csharp
// Muuta DigitalGame:n DisplayInfo()-metodia
public override void DisplayInfo()
{
    base.DisplayInfo();
    Console.WriteLine($"Platform: {Platform}"); // Uusi rivi
}

// Vaikutus: Vain DigitalGame muuttuu
// Kaikki muut pelit toimivat kuten ennenkin
// Polymorfismi hoitaa oikean version kutsumisen
```

**4. Testattavuus** - Mock-objektit helposti
```csharp
// Testi: Käytä mock-objektia
public class MockGame : Game
{
    public override void DisplayInfo()
    {
        Console.WriteLine("Mock - testidataa");
    }
}

// Testissä:
List<Game> testGames = new List<Game> { new MockGame() };
ProcessGames(testGames); // ✅ Toimii polymorfismin ansiosta!
```

### Open/Closed Principle - Polymorfismin suurin anti

```
"Software entities should be OPEN for extension, 
 but CLOSED for modification"
```

**Esimerkki:**
```csharp
// CLOSED for modification - Ei muutoksia
public void DisplayAllGames(List<Game> games)
{
    foreach (Game game in games)
    {
        game.DisplayInfo(); // Polymorfismi!
    }
}

// OPEN for extension - Lisää uusia tyyppejä
public class StreamingGame : Game, IPlayable
{
    public override void DisplayInfo() { ... }
    public void Play() { ... }
}

// DisplayAllGames() toimii heti StreamingGame:lle!
// Ei muutoksia tarvittu - polymorfismi hoiti!
```

---


### Olet suorittanut koko OOP Fundamentals -tehtäväsarjan

**Mitä osaat nyt:**

```
✅ TEHTÄVÄ 1: ENCAPSULATION
   → Suojaat ja validoit datan
   → Ymmärrät access modifierit
   → Osaat käyttää properties oikein

✅ TEHTÄVÄ 2: INHERITANCE  
   → Jaat yhteistä koodia
   → Osaat virtual/override mekanismin
   → Ymmärrät "is-a" suhteen

✅ TEHTÄVÄ 3: COMPOSITION
   → Rakennat monimutkaisia objekteja
   → Ymmärrät "has-a" suhteen
   → Tiedät milloin käyttää composition vs inheritance

✅ TEHTÄVÄ 4: INTERFACES
   → Määrittelet kykyjä
   → Toteutat useita rajapintoja
   → Ymmärrät "can-do" suhteen

✅ TEHTÄVÄ 5: POLYMORPHISM 
   → Yhdistät kaikki konseptit
   → Käsittelet eri tyyppejä yhtenäisesti
   → Osaat rakentaa laajennettavia järjestelmiä
```

### Sinulla on nyt vahva perusta olio-ohjelmointiin

**Ymmärrät:**
- Miten rakentaa ylläpidettäviä ohjelmia
- Miten välttää koodin toistoa (DRY)
- Miten tehdä koodista joustavaa ja laajennettavaa
- Miten käyttää polymorfismia tehokkaasti

**Olet valmis:**
- Rakentamaan oikeita sovelluksia
- Ymmärtämään design patterns:eja
- Oppimaan SOLID-periaatteita
- Siirtymään edistyneempiin aiheisiin

