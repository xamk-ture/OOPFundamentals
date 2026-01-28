# Tehtävä 3: Composition (Yhdistäminen)

## Tavoite

Tämän tehtävän jälkeen osaat:
- Käyttää compositionia (yhdistämistä) oikein
- Ymmärtää "has-a" suhteen
- Erottaa composition ja inheritance toisistaan
- Rakentaa monimutkaisia objekteja yksinkertaisista osista

## 📚 Teoria-aineisto

Ennen tehtävän aloittamista, tutustu:
- [Composition (Yhdistäminen)](https://github.com/xamk-mire/Xamk-wiki/blob/main/C%23/fin/02-OOP-Concepts/Composition.md)
- [Composition vs Inheritance](https://github.com/xamk-mire/Xamk-wiki/blob/main/C%23/fin/02-OOP-Concepts/Composition.md#composition-vs-inheritance)
- [What is OOP?](https://github.com/xamk-mire/Xamk-wiki/blob/main/C%23/fin/02-OOP-Concepts/What-is-OOP.md#5-yhdistäminen-composition)

---

## Kuvaus

Laajennat pelinhallintajärjestelmää luomalla `Game` -luokalle **komponentteja**: kehittäjä (Developer), arvostelut (Review) ja pelikirjasto (GameLibrary). Käytät **composition**ia - eli rakennat monimutkaiset objektit yksinkertaisista osista.

### Miksi composition?

**Ongelma perinnän kanssa:**
```csharp
// ❌ Yritetään ratkaista kaikki perinnällä
public class Game { }
public class GameWithDeveloper : Game { }
public class GameWithReviews : Game { }
public class GameWithDeveloperAndReviews : GameWithDeveloper { } // ??

// Mitä jos tarvitaan myös Publisher? Ja DLC? 
// Perintähierarkia räjähtää käsiin!
```

**Ratkaisu compositionilla:**
```csharp
// ✅ Rakenna osista
public class Game
{
    public Developer Developer { get; set; }      // Game HAS-A Developer
    private List<Review> reviews;                 // Game HAS-A Reviews
    private List<DLC> dlcs;                       // Game HAS-A DLCs
    // Lisää osia tarpeen mukaan - ei perintäongelmaa!
}
```

**Hyödyt:**
- ✅ Joustavuus - lisää tai poista osia helposti
- ✅ Ei moniperintäongelmaa
- ✅ Osat uudelleenkäytettävissä (Developer voi olla useassa Game:ssa)
- ✅ Selkeämpi - "Game OMISTAA Developer:in" on ymmärrettävää

**Tärkeää:** "Composition over Inheritance" - suosi yhdistämistä perinnän sijaan aina kun mahdollista!

**Huom:** Tässä tehtävässä opimme "has-a" suhteen - Game **OMISTAA** Developer:in, Game **OMISTAA** Review-listan.

---

## Vaatimukset

## Projektirakenne

Luo seuraava rakenne projektiisi (jatko Tehtävä 2:stä). Riittää vaan uudet tyhjät luokat, myöhemmin ohjeet mitä minne:

```
GameLibrarySystem/
│
├── Program.cs              # Pääohjelma - testaa compositionia
│
└── Models/
    ├── Game.cs            # Muokattu: Lisätty Developer ja Reviews
    ├── DigitalGame.cs     # Sama kuin ennen
    ├── PhysicalGame.cs    # Sama kuin ennen
    │
    ├── Developer.cs       # UUSI - Komponentti (composition)
    ├── Review.cs          # UUSI - Komponentti (composition)
    └── GameLibrary.cs     # UUSI - Koostuu Game-objekteista
```

**Mitä muuttuu Tehtävä 2:stä?**
- `Game.cs` - Lisätty Developer-property ja List<Review>
- `Developer.cs` - **UUSI** - Itsenäinen luokka
- `Review.cs` - **UUSI** - Itsenäinen luokka
- `GameLibrary.cs` - **UUSI** - Sisältää List<Game>

**Composition visualisointi:**
```
GameLibrary
  └─ List<Game>
       ├─ Game (tai DigitalGame/PhysicalGame)
       │    ├─ Developer (composition)
       │    └─ List<Review> (composition)
       │
       └─ Game
            ├─ Developer
            └─ List<Review>
```


**Namespace-rakenne:**
```csharp
// Developer.cs - UUSI
namespace GameLibrarySystem.Models
{
    public class Developer
    {
        public string Name { get; set; }
        // ... muut propertyt
    }
}

// Review.cs - UUSI
namespace GameLibrarySystem.Models
{
    public class Review
    {
        public string ReviewerName { get; set; }
        // ... muut propertyt
    }
}

// Game.cs - MUOKATAAN
namespace GameLibrarySystem.Models
{
    public class Game
    {
        public Developer Developer { get; set; }  // LISÄÄ composition!
        private List<Review> reviews;             // LISÄÄ composition!
        
        public void AddReview(Review review) { ... }
    }
}

// GameLibrary.cs - UUSI
namespace GameLibrarySystem.Models
{
    public class GameLibrary
    {
        private List<Game> games; // Composition - OMISTAA pelit!
        
        public void AddGame(Game game) { ... }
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
            // Testaa compositionia
        }
    }
}
```

---


### Osa 1: Developer luokka

Luo `Developer` luokka (kehittäjä):

```csharp
public class Developer
{
    public string Name { get; set; }
    public string Country { get; set; }
    public int Founded { get; set; }
    
    public Developer(string name, string country, int founded)
    {
        Name = name;
        Country = country;
        Founded = founded;
    }
    
    public int GetYearsActive()
    {
        return DateTime.Now.Year - Founded;
    }
    
    public void DisplayInfo()
    {
        Console.WriteLine($"Kehittäjä: {Name}");
        Console.WriteLine($"Maa: {Country}");
        Console.WriteLine($"Perustettu: {Founded} ({GetYearsActive()} vuotta sitten)");
    }
}
```

---

### Osa 2: Review luokka

Luo `Review` luokka (arvostelu):

```csharp
public class Review
{
    public string ReviewerName { get; set; }
    public double Score { get; set; } // 0-10
    public string Comment { get; set; }
    public DateTime Date { get; set; }
    
    public Review(string reviewerName, double score, string comment)
    {
        ReviewerName = reviewerName;
        Score = score < 0 ? 0 : score > 10 ? 10 : score; // Validoi
        Comment = comment;
        Date = DateTime.Now;
    }
    
    public void DisplayReview()
    {
        Console.WriteLine($"  Arvostelija: {ReviewerName}");
        Console.WriteLine($"  Pisteet: {Score:F1}/10");
        Console.WriteLine($"  Kommentti: \"{Comment}\"");
        Console.WriteLine($"  Päiväys: {Date:dd.MM.yyyy}");
    }
    
    public bool IsPositive()
    {
        return Score >= 7;
    }
}
```

---

### Osa 3: Muokkaa Game luokkaa (Composition)

Lisää `Game` luokkaan **composition** - Game OMISTAA Developer ja Reviews:

**Miksi composition eikä inheritance?** 

```csharp
// ❌ VÄÄRÄ tapa - periä Developer
public class Game : Developer  // Game ON Developer? EI!
{
    // Ei järkevää - peli ei ole kehittäjä
}

// ✅ OIKEA tapa - omistaa Developer
public class Game
{
    public Developer Developer { get; set; } // Game OMISTAA Developer:in
    // Järkevää - pelillä ON kehittäjä
}
```

**Hyödyt:**
- Game **EI OLE** Developer (inheritance ei toimi)
- Game **OMISTAA** Developer:in (composition toimii!)
- Sama Developer voi olla monessa pelissä (uudelleenkäyttö)
- Voit vaihtaa Developer:ia ajonaikana

```csharp
public class Game
{
    // ... Aiemmat kentät ...
    
    // COMPOSITION - Game "has-a" Developer
    public Developer Developer { get; set; } // Public - kehittäjän voi vaihtaa
    
    // COMPOSITION - Game "has-a" list of Reviews
    private List<Review> reviews; // Private - suojataan listaa
    
    // ⚠️ HUOM! Miksi reviews on PRIVATE?
    // Jos olisi public, joku voisi tehdä:
    //   game.reviews = null;  // ❌ Rikkoo pelin!
    //   game.reviews.Clear(); // ❌ Poistaa kaikki ilman lupaa!
    // Private pakottaa käyttämään AddReview() → voimme kontrolloida!
    
    // Konstruktori
    public Game(string title, decimal price, int releaseYear, Developer developer)
    {
        Title = title;
        Price = price;
        ReleaseYear = releaseYear;
        Developer = developer; // ⭐ Game omistaa Developer:in
        reviews = new List<Review>(); // ⭐ Luo tyhjä lista
        Rating = 0;
    }
    
    // Lisää arvostelu
    public void AddReview(Review review)
    {
        reviews.Add(review);
        UpdateAverageRating(); // Päivitä keskiarvo automaattisesti
    }
    
    // Laske keskiarvo arvosteluista
    private void UpdateAverageRating() // Private - sisäinen logiikka
    {
        // Miksi private?
        // - Ulkopuolisten ei tarvitse kutsua tätä
        // - Päivittyy automaattisesti kun AddReview() kutsutaan
        // - Sisäinen toteutus, voidaan muuttaa myöhemmin
        
        if (reviews.Count == 0)
        {
            Rating = 0;
            return;
        }
        
        double sum = 0;
        foreach (Review review in reviews)
        {
            sum += review.Score;
        }
        Rating = sum / reviews.Count;
    }
    
    // Näytä kaikki arvostelut
    public void DisplayReviews()
    {
        if (reviews.Count == 0)
        {
            Console.WriteLine("Ei arvosteluja");
            return;
        }
        
        Console.WriteLine($"Arvostelut ({reviews.Count} kpl):");
        foreach (Review review in reviews)
        {
            review.DisplayReview();
            Console.WriteLine();
        }
    }
    
    // Palauta positiivisten arvostelujen määrä
    public int GetPositiveReviewCount()
    {
        int count = 0;
        foreach (Review review in reviews)
        {
            if (review.IsPositive())
                count++;
        }
        return count;
    }
    
    public override void DisplayInfo()
    {
        Console.WriteLine($"Peli: {Title}");
        Console.WriteLine($"Hinta: {Price:C}");
        Console.WriteLine($"Julkaisuvuosi: {ReleaseYear}");
        Console.WriteLine($"Arvosana: {Rating:F1}/10 ({reviews.Count} arvostelua)");
        Console.WriteLine();
        
        if (Developer != null)
        {
            Developer.DisplayInfo();
        }
    }
}
```

---

### Osa 4: GameLibrary luokka

Luo `GameLibrary` joka koostuu `Game`-objekteista:

```csharp
public class GameLibrary
{
    private string ownerName;
    private List<Game> games;
    
    public GameLibrary(string ownerName)
    {
        this.ownerName = ownerName;
        games = new List<Game>();
    }
    
    public void AddGame(Game game)
    {
        games.Add(game);
        Console.WriteLine($"'{game.Title}' lisätty kirjastoon!");
    }
    
    public void RemoveGame(string title)
    {
        Game gameToRemove = null;
        foreach (Game game in games)
        {
            if (game.Title == title)
            {
                gameToRemove = game;
                break;
            }
        }
        
        if (gameToRemove != null)
        {
            games.Remove(gameToRemove);
            Console.WriteLine($"'{title}' poistettu kirjastosta!");
        }
        else
        {
            Console.WriteLine($"Peliä '{title}' ei löytynyt!");
        }
    }
    
    public void DisplayAllGames()
    {
        Console.WriteLine($"=== {ownerName}:n pelikirjasto ===");
        Console.WriteLine($"Pelejä yhteensä: {games.Count}\n");
        
        foreach (Game game in games)
        {
            Console.WriteLine($"- {game.Title} ({game.ReleaseYear}) - {game.Rating:F1}/10");
        }
        Console.WriteLine();
    }
    
    public void DisplayStatistics()
    {
        if (games.Count == 0)
        {
            Console.WriteLine("Kirjasto on tyhjä!");
            return;
        }
        
        decimal totalValue = 0;
        double averageRating = 0;
        int newGamesCount = 0;
        
        foreach (Game game in games)
        {
            totalValue += game.Price;
            averageRating += game.Rating;
            if (game.IsNew())
                newGamesCount++;
        }
        
        averageRating /= games.Count;
        
        Console.WriteLine($"=== Kirjaston tilastot ===");
        Console.WriteLine($"Pelejä: {games.Count} kpl");
        Console.WriteLine($"Kokonaisarvo: {totalValue:C}");
        Console.WriteLine($"Keskiarvosana: {averageRating:F1}/10");
        Console.WriteLine($"Uusia pelejä: {newGamesCount} kpl");
    }
    
    public List<Game> GetTopRatedGames(int count)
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
}
```

---


## Testaus

```csharp
class Program
{
    static void Main(string[] args)
    {
        Console.WriteLine("=== TEHTÄVÄ 3: Composition ===\n");

        // Luo kehittäjiä
        Developer cdpr = new Developer("CD Projekt Red", "Puola", 1994);
        Developer nintendo = new Developer("Nintendo", "Japani", 1889);
        Developer fromSoftware = new Developer("FromSoftware", "Japani", 1986);

        // Luo pelejä kehittäjineen
        Game game1 = new Game("The Witcher 3", 29.99m, 2015, cdpr);
        Game game2 = new Game("Elden Ring", 59.99m, 2022, fromSoftware);
        Game game3 = new Game("Zelda: BOTW", 49.99m, 2017, nintendo);

        // Lisää arvosteluja
        game1.AddReview(new Review("IGN", 9.3, "Masterpiece of RPG gaming"));
        game1.AddReview(new Review("GameSpot", 10.0, "Nearly perfect"));
        game1.AddReview(new Review("PCGamer", 9.2, "Incredible world"));

        game2.AddReview(new Review("IGN", 10.0, "A must-play"));
        game2.AddReview(new Review("Kotaku", 9.5, "Brutally beautiful"));

        // Näytä tiedot
        Console.WriteLine("--- Peli 1: Arvostelut ---");
        game1.DisplayInfo();
        Console.WriteLine($"Positiivisia arvosteluja: {game1.GetPositiveReviewCount()}\n");
        game1.DisplayReviews();

        // Luo kirjasto
        Console.WriteLine("\n--- GameLibrary ---");
        GameLibrary myLibrary = new GameLibrary("Matti");
        
        myLibrary.AddGame(game1);
        myLibrary.AddGame(game2);
        myLibrary.AddGame(game3);
        Console.WriteLine();
        
        myLibrary.DisplayAllGames();
        myLibrary.DisplayStatistics();
        
        Console.WriteLine("\n--- Top 2 peliä ---");
        List<Game> topGames = myLibrary.GetTopRatedGames(2);
        foreach (Game game in topGames)
        {
            Console.WriteLine($"{game.Title} - {game.Rating:F1}/10");
        }

        Console.WriteLine("\nPaina Enter lopettaaksesi...");
        Console.ReadLine();
    }
}
```

---

## Jatko-osat

Kun perus composition toimii, laajennetaan järjestelmää:

### Osa 5: Genret ja lisäosat (DLC)

**Miksi:** Peleillä on usein useita genrejä ja lisäsisältöjä. Tämä näyttää miten composition skaalautuu - voit lisätä rajattomasti komponentteja ilman perintäongelmia!

**Miksi composition eikä inheritance?**
```csharp
// ❌ Inheritance-helvetti
public class RPGGame : Game { }
public class ActionRPGGame : RPGGame { }
public class OpenWorldActionRPGGame : ActionRPGGame { }
// Mitä jos peli on myös FPS? Ei toimi!

// ✅ Composition - helppo!
public class Game
{
    public List<Genre> Genres { get; set; } // Voi olla RPG + Action + FPS
}
```

Luo `Genre` ja `DLC` luokat:
```csharp
public class Genre
{
    public string Name { get; set; }
    public string Description { get; set; }
    
    public Genre(string name, string description = "")
    {
        Name = name;
        Description = description;
    }
    
    public override string ToString()
    {
        return Name;
    }
}

public class DLC
{
    public string Name { get; set; }
    public decimal Price { get; set; }
    public DateTime ReleaseDate { get; set; }
    
    public DLC(string name, decimal price, DateTime releaseDate)
    {
        Name = name;
        Price = price;
        ReleaseDate = releaseDate;
    }
    
    public bool IsReleased()
    {
        return ReleaseDate <= DateTime.Now;
    }
}
```

Lisää `Game` -luokkaan:
```csharp
public List<Genre> Genres { get; set; } = new List<Genre>();
public List<DLC> DLCs { get; set; } = new List<DLC>();

public void AddGenre(Genre genre)
{
    Genres.Add(genre);
}

public void AddDLC(DLC dlc)
{
    DLCs.Add(dlc);
}

public decimal GetTotalPriceWithDLCs()
{
    decimal total = Price;
    foreach (DLC dlc in DLCs)
    {
        total += dlc.Price;
    }
    return total;
}

public void DisplayGenres()
{
    if (Genres.Count == 0)
    {
        Console.WriteLine("Ei genrejä määritelty");
        return;
    }
    
    Console.WriteLine($"Genret: {string.Join(", ", Genres)}");
}
```

**Testaus:**
```csharp
Game witcher = new Game("The Witcher 3", 29.99m, 2015, cdpr);

// Lisää useita genrejä - composition tekee tämän helpoksi!
witcher.AddGenre(new Genre("RPG", "Role-playing game"));
witcher.AddGenre(new Genre("Open World", "Explore freely"));
witcher.AddGenre(new Genre("Action", "Combat-focused"));

// Lisää DLC:itä
witcher.AddDLC(new DLC("Hearts of Stone", 9.99m, new DateTime(2015, 10, 13)));
witcher.AddDLC(new DLC("Blood and Wine", 19.99m, new DateTime(2016, 5, 31)));

witcher.DisplayGenres();
Console.WriteLine($"Hinta DLC:iden kanssa: {witcher.GetTotalPriceWithDLCs():C}");
```

---

## Vinkit

### 1. Composition vs Inheritance - Perusero

```csharp
// INHERITANCE (is-a) - "ON"
public class Dog : Animal { } // Koira ON Eläin ✅

// COMPOSITION (has-a) - "OMISTAA"
public class Car
{
    private Engine engine; // Auto OMISTAA Moottorin ✅
}
```

**Muista kysyä:**
- Onko X **Y**? → Inheritance
- Omistaako X **Y**:n? → Composition

### 2. Milloin käyttää mitäkin?

**Käytä Composition kun:**
- ✅ "Has-a" suhde (Game **OMISTAA** Developer)
- ✅ Haluat joustavuutta (voit vaihtaa osia)
- ✅ Ei luonnollinen hierarkia
- ✅ Moniperintäongelma (C# ei salli useampaa yläluokkaa)
- ✅ Epävarma → **Käytä composition!**

**Esimerkki:**
```csharp
// Game voisi tarvita: Developer, Publisher, Reviews, DLC, Achievements...
// Perinnällä: Game : Developer : Publisher : ... ❌ Ei toimi!
// Compositionilla: Game omistaa kaikki ✅ Toimii!
```

**Käytä Inheritance kun:**
- ✅ "Is-a" suhte (DigitalGame **ON** Game)
- ✅ Haluat polymorfismia
- ✅ Luonnollinen hierarkia
- ✅ Jaettu käyttäytyminen

### 3. Private vs Public komponentit

```csharp
public class Game
{
    // Public - ulkopuolelta voi vaihtaa
    public Developer Developer { get; set; }
    // Käyttö: game.Developer = newDeveloper;
    
    // Private - suojattu, hallittu rajapinta
    private List<Review> reviews;
    // Käyttö: game.AddReview(review); // Kontrolloidusti
}
```

**Milloin mikäkin?**
- **Public** → Yksittäinen komponentti, jonka voi vaihtaa (Developer, Publisher)
- **Private** → Kokoelma, jota pitää suojata (List<Review>, List<DLC>)

**Miksi suojata lista?**
```csharp
// ❌ Jos olisi public
public List<Review> Reviews { get; set; }

// Joku voisi tehdä:
game.Reviews = null; // Rikkoo pelin!
game.Reviews.Clear(); // Poistaa kaikki!
game.Reviews = hakkeriLista; // Korvaa koko listan!

// ✅ Private + metodit
private List<Review> reviews;
public void AddReview(Review review) 
{
    // Voit validoida, päivittää keskiarvoja, jne.
}
```

### 4. List<T> käyttö

```csharp
// Luonti
private List<Review> reviews = new List<Review>();

// Lisääminen
reviews.Add(new Review(...));

// Poistaminen
reviews.Remove(review);

// Määrä
int count = reviews.Count;

// Iterointi
foreach (Review review in reviews)
{
    Console.WriteLine(review.Score);
}

// Tyhjennys
reviews.Clear();
```

### 5. Composition:n skaalautuvuus

**Näin composition skaalautuu:**
```csharp
// Vaihe 1: Yksinkertainen
public class Game
{
    public string Title { get; set; }
}

// Vaihe 2: Lisää komponentti
public class Game
{
    public string Title { get; set; }
    public Developer Developer { get; set; } // ✅ Helppo lisätä
}

// Vaihe 3: Lisää toinen
public class Game
{
    public string Title { get; set; }
    public Developer Developer { get; set; }
    private List<Review> reviews; // ✅ Helppo lisätä
}

// Vaihe 4: Lisää kolmas...
// ✅ Ei vaikuta olemassa olevaan koodiin!
// ✅ Ei moniperintäongelmaa!
// ✅ Joustavaa ja ylläpidettävää!
```

### 6. Yleiset virheet

**Virhe 1: Yrität periä komponenttia**
```csharp
// ❌ VÄÄRIN
public class Game : Developer
{
    // Game ei ole Developer!
}

// ✅ OIKEIN
public class Game
{
    public Developer Developer { get; set; }
    // Game omistaa Developer:in!
}
```

**Virhe 2: Public lista**
```csharp
// ❌ VÄÄRIN - suojaamaton lista
public List<Review> Reviews { get; set; }

// ✅ OIKEIN - suojattu + hallittu rajapinta
private List<Review> reviews;
public void AddReview(Review review) { ... }
public void DisplayReviews() { ... }
```

**Virhe 3: Unohdat alustaa listan**
```csharp
// ❌ VÄÄRIN
private List<Review> reviews;
public void AddReview(Review r)
{
    reviews.Add(r); // NullReferenceException!
}

// ✅ OIKEIN
private List<Review> reviews = new List<Review>(); // Alusta heti!
// TAI konstruktorissa:
public Game(...)
{
    reviews = new List<Review>();
}
```

---

## Mitä opimme?

### 1. Composition vs Inheritance - Milloin käyttää mitäkin?

| Tilanne | Suhde | Käytä | Miksi? |
|---------|-------|-------|--------|
| Dog **ON** Animal | "is-a" | ✅ Inheritance | Luonnollinen hierarkia |
| Car **OMISTAA** Engine | "has-a" | ✅ Composition | Auto ei ole moottori |
| Game **OMISTAA** Developer | "has-a" | ✅ Composition | Peli ei ole kehittäjä |
| DigitalGame **ON** Game | "is-a" | ✅ Inheritance | Digitaalipeli on peli |
| Game **OMISTAA** Reviews | "has-a" | ✅ Composition | Peli ei ole arvostelu |

**Nyrkkisääntö:** Jos epäröit, käytä **composition**! Se on joustavampi ja turvallisempi.

### 2. Composition:n suuret hyödyt

**1. Joustavuus - Vaihdettavat osat**
```csharp
Game game = new Game("Cyberpunk", 60m, 2020, cdpr);
game.Developer = newDeveloper; // ✅ Voit vaihtaa ajonaikana!

// Inheritance: Et voisi vaihtaa yläluokkaa
DigitalGame game = new DigitalGame(...);
// game = new PhysicalGame(...); ❌ Ei voi muuttaa tyyppiä!
```

**2. Uudelleenkäyttö - Sama komponentti monessa paikassa**
```csharp
Developer cdpr = new Developer("CD Projekt Red", "Puola", 1994);

Game witcher1 = new Game("The Witcher", 10m, 2007, cdpr);
Game witcher2 = new Game("The Witcher 2", 15m, 2011, cdpr);
Game witcher3 = new Game("The Witcher 3", 30m, 2015, cdpr);
Game cyberpunk = new Game("Cyberpunk 2077", 60m, 2020, cdpr);

// Sama Developer-olio kaikissa! Muutos yhdessä paikassa päivittää kaikkiin.
```

**3. Ei moniperintäongelmaa - Lisää rajattomasti**
```csharp
// C# ei salli:
public class Game : Developer, Publisher, Studio // ❌ Ei toimi!

// Composition sallii:
public class Game
{
    public Developer Developer { get; set; }     // ✅
    public Publisher Publisher { get; set; }     // ✅
    public Studio Studio { get; set; }           // ✅
    private List<Review> reviews;                // ✅
    private List<DLC> dlcs;                      // ✅
    private List<Achievement> achievements;      // ✅
    // Lisää niin monta kuin tarvitset!
}
```

**4. Modulaarisuus - Itsenäiset osat**
```csharp
// Developer toimii itsenäisesti
Developer dev = new Developer("Valve", "USA", 1996);
dev.DisplayInfo(); // ✅ Ei tarvitse Game:a

// Review toimii itsenäisesti
Review review = new Review("IGN", 9.5, "Amazing!");
review.DisplayReview(); // ✅ Ei tarvitse Game:a

// Voit testata ja kehittää osia erikseen!
```

### 3. "Composition over Inheritance" - Suunnitteluperiaate

**Ongelma - Liian syvä hierarkia:**
```csharp
// ❌ Perintähierarkia räjähtää käsiin
public class Game { }
public class DigitalGame : Game { }
public class SteamGame : DigitalGame { }
public class SteamGameWithAchievements : SteamGame { }
public class SteamGameWithAchievementsAndCards : SteamGameWithAchievements { }
// Muutokset vaikeavat, joustamatonta, monimutkaista!
```

**Ratkaisu - Composition:**
```csharp
// ✅ Yksinkertainen ja joustava
public class Game
{
    public Platform Platform { get; set; }              // Steam, Epic, GOG...
    private List<Achievement> achievements;             // Jos tarvitaan
    private List<TradingCard> tradingCards;            // Jos tarvitaan
    // Lisää vain tarvittavat osat!
}

// Kaikki pelit käyttävät samaa luokkaa:
Game steamGame = new Game { Platform = new Platform("Steam") };
steamGame.AddAchievement(...); // Vain jos tarvitaan

Game epicGame = new Game { Platform = new Platform("Epic") };
// Ei achievements:ia tarvita? Ei ongelmaa!
```

### 4. Käytännön esimerkki - Miksi composition voittaa

**Skenaario:** Haluat lisätä peliin Publisher-tiedon.

**Inheritance-tapa:**
```csharp
// ❌ Joudut muuttamaan hierarkiaa
public class Game { }
public class GameWithPublisher : Game 
{
    public Publisher Publisher { get; set; }
}
// Kaikki olemassa olevat pelit pitää muuttaa!
// DigitalGame : Game → DigitalGame : GameWithPublisher
```

**Composition-tapa:**
```csharp
// ✅ Lisää vain yksi rivi
public class Game
{
    public Developer Developer { get; set; }
    public Publisher Publisher { get; set; } // ← Tämä!
}
// Valmis! Ei muita muutoksia tarvita.
```

### 5. Yhteenveto - Kolme tapaa yhdistää luokkia

```
┌─────────────────────────────────────────────────────────────┐
│  INHERITANCE (Perintä)                                      │
│  ═══════════════════════                                    │
│  Suhde: "is-a" (ON)                                         │
│  Esim: DigitalGame IS-A Game                                │
│                                                              │
│     Game                                                     │
│       ↑                                                      │
│       │ (perii)                                              │
│       │                                                      │
│  DigitalGame                                                 │
│                                                              │
│  ✅ Käytä: Luonnollinen hierarkia, polymorfismi             │
│  ❌ Vältä: Koodin uudelleenkäyttö vain, ei "is-a"          │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│  COMPOSITION (Yhdistäminen)                                 │
│  ════════════════════════                                   │
│  Suhde: "has-a" (OMISTAA)                                   │
│  Esim: Game HAS-A Developer                                 │
│                                                              │
│     Game ─────────────> Developer                           │
│          (omistaa)                                           │
│                                                              │
│  ✅ Käytä: Joustavuus, ei hierarkiaa, moniperintä          │
│  ✅ SUOSITTU: "Composition over Inheritance"                │
└─────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────┐
│  INTERFACE (Rajapinta) - Seuraava tehtävä!                 │
│  ═════════════════════════════════════                      │
│  Suhde: "can-do" (OSAA TEHDÄ)                               │
│  Esim: Game CAN-DO Save, Load                               │
│                                                              │
│     ISaveable ←──── Game (implements)                       │
│                                                              │
│  ✅ Käytä: Sopimus, yhteinen toiminnallisuus                │
└─────────────────────────────────────────────────────────────┘
```

**Suunnittelupäätös - Flowchart:**
```
Onko X luonnostaan Y?
       │
   ┌───┴───┐
   │       │
  Kyllä   Ei
   │       │
   ↓       ↓
Inheritance   Omistaako X Y:n?
               │
           ┌───┴───┐
           │       │
          Kyllä   Ei
           │       │
           ↓       ↓
      Composition  Osaako X tehdä Y:tä?
                   │
               ┌───┴───┐
               │       │
              Kyllä   Ei
               │       │
               ↓       ↓
           Interface  Ei suhdetta
```

**Seuraavaksi:** [Tehtävä 4: Interfaces](Exercise-4-Interfaces.md) - Opimme kuvaamaan "can-do" suhteita!

---

