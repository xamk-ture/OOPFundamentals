# OOP Perusteet - Tehtäväsarja

## Yleiskuvaus

Tämä tehtäväsarja käsittelee olio-ohjelmoinnin peruskonsepteja käytännön esimerkkien avulla. Tehtävät rakentuvat yhtenäisen teeman ympärille: **Pelinhallintajärjestelmä** (Game Library System).

## Oppimistavoitteet

Näiden tehtävien jälkeen osaat:
- Käyttää access modifiereitä oikein (private, public, protected, internal)
- Toteuttaa kapselointia (encapsulation) ja validointia
- Hyödyntää perintää (inheritance) oikein
- Ymmärtää "is-a" ja "has-a" suhteet
- Käyttää yhdistämistä (composition)
- Toteuttaa ja käyttää rajapintoja (interfaces)
- Soveltaa polymorfismia käytännössä

## Tehtävät

### Ssuoritusjärjestys

Muista katsoa tehtävistä aina projektirakenne, jotta luot tiedostot oikeisiin paikkoihin oikeisiin kansioihin

1. **[Tehtävä 1: Encapsulation ja Access Modifiers](Exercise-1-Encapsulation.md)**
   - Opitaan kapselointi ja access modifierit
   - Luodaan `Game` luokka oikeilla suojaustasoilla
   - **Miksi:** Opimme suojaamaan datan ja varmistamaan sen validiteetin
   - **Teoria:** [Encapsulation](https://github.com/xamk-mire/Xamk-wiki/blob/main/C%23/fin/02-OOP-Concepts/Encapsulation.md)

2. **[Tehtävä 2: Inheritance (Perintä)](Exercise-2-Inheritance.md)**
   - Opitaan perintä ja virtual/override
   - Luodaan erikoistuneet pelityypit (Digital, Physical)
   - **Miksi:** Opimme jakamaan yhteistä koodia ilman toistoa
   - **Teoria:** [Inheritance](https://github.com/xamk-mire/Xamk-wiki/blob/main/C%23/fin/02-OOP-Concepts/Inheritance.md)

3. **[Tehtävä 3: Composition (Yhdistäminen)](Exercise-3-Composition.md)**
   - Opitaan "has-a" suhde ja composition
   - Rakennetaan peli komponenteista (Developer, Reviews)
   - **Miksi:** Opimme milloin perintä EI ole paras ratkaisu
   - **Teoria:** [Composition](https://github.com/xamk-mire/Xamk-wiki/blob/main/C%23/fin/02-OOP-Concepts/Composition.md)

4. **[Tehtävä 4: Interfaces (Rajapinnat)](Exercise-4-Interfaces.md)**
   - Opitaan rajapinnat ja niiden käyttö
   - Toteutetaan eri kykyjä peleille (downloadable, shippable)
   - **Miksi:** Opimme miten yksi luokka voi toteuttaa useita kykyjä
   - **Teoria:** [Interfaces](https://github.com/xamk-mire/Xamk-wiki/blob/main/C%23/fin/02-OOP-Concepts/Interfaces.md)

5. **[Tehtävä 5: Polymorphism (Polymorfismi)](Exercise-5-Polymorphism.md)**
   - Yhdistetään kaikki aiemmat konseptit
   - Luodaan toimiva pelinhallintajärjestelmä
   - **Miksi:** Opimme käsittelemään eri objekteja yhtenäisesti
   - **Teoria:** [Polymorphism](https://github.com/xamk-mire/Xamk-wiki/blob/main/C%23/fin/02-OOP-Concepts/Polymorphism.md)

## Tehtävien rakenne

Jokainen tehtävä sisältää:
- **Tavoite** - Mitä opitaan tässä tehtävässä
- **📚 Teoria-aineisto** - Linkit teoriamateriaaleihin (lue ennen aloittamista!)
- **Kuvaus** - Mitä tehdään ja **MIKSI** (ymmärrä ongelma ja ratkaisu)
- **Vaatimukset** - Mitä pitää toteuttaa (useita osia, progressiivinen oppiminen)
- **Projektirakenteen** - Mitä tiedostoja/kansioita luoda ja miksi
- **Testaus** - Konkreettinen testikoodi että näet toimiiko
- **Odotettu tulos** - Miltä ohjelman tulostuksen pitäisi näyttää
- **Jatko-osat** - Lisää ominaisuuksia kun perusosiot toimivat
- **Vinkit** - Käytännön apua yleisimpiin ongelmiin (6 kategoriaa!)
- **Mitä opimme?** - Syvällinen yhteenveto konseptista

**Lisämateriaalit:**
- **[Questions.md](Questions.md)** - Teoriakysymykset kaikista konsepteista (palautettavaksi)
- Malliratkaisut löytyvät `Solutions/`-kansiosta kun ne on julkaistu

**Huom:** Tehtävät rakentuvat toistensa päälle - suorita järjestyksessä!

## Ennen aloittamista

### Tarvittavat esitiedot

Sinun tulisi osata:
- C# perusteet (muuttujat, metodit, if/else, silmukat)
- Luokkien ja objektien perusteet
- Listojen käyttö (`List<T>`)

### 📚 Suositeltua teoriamateria alia

Jokaisen tehtävän alussa on linkit vastaavaan teoriaan, mutta voit myös tutustua etukäteen:

1. **Aloita tästä:** [Mitä on OOP?](https://github.com/xamk-mire/Xamk-wiki/blob/main/C%23/fin/02-OOP-Concepts/What-is-OOP.md)
2. **Yleiskatsaus:** [OOP Techniques Overview](https://github.com/xamk-mire/Xamk-wiki/blob/main/C%23/fin/02-OOP-Concepts/OOP-Techniques-Overview.md)
3. **Yksityiskohtaiset oppaat:**
   - [Kapselointi (Encapsulation)](https://github.com/xamk-mire/Xamk-wiki/blob/main/C%23/fin/02-OOP-Concepts/Encapsulation.md)
   - [Perintä (Inheritance)](https://github.com/xamk-mire/Xamk-wiki/blob/main/C%23/fin/02-OOP-Concepts/Inheritance.md)
   - [Yhdistäminen (Composition)](https://github.com/xamk-mire/Xamk-wiki/blob/main/C%23/fin/02-OOP-Concepts/Composition.md)
   - [Rajapinnat (Interfaces)](https://github.com/xamk-mire/Xamk-wiki/blob/main/C%23/fin/02-OOP-Concepts/Interfaces.md)
   - [Polymorfismi (Polymorphism)](https://github.com/xamk-mire/Xamk-wiki/blob/main/C%23/fin/02-OOP-Concepts/Polymorphism.md)

**Vinkki:** Älä lue kaikkea kerralla! Lue teoria juuri ennen vastaavaa tehtävää.

## Ohjeet

### Projektin luominen

1. Luo uusi Console Application:
```bash
dotnet new console -n GameLibrarySystem
cd GameLibrarySystem
```

2. Luo tarvittavat tiedostot tehtävän mukaan

3. Aja ohjelma:
```bash
dotnet run
```

### Työskentely

- **Lue virheilmoitukset huolellisesti** - ne kertovat mitä on vikana
- **Testaa usein** - älä kirjoita kaikkea kerralla
- **Käytä vinkkejä** jos jumitat yli 15 minuuttia
- **Vertaa ratkaisuasi malliratkaisuun** kun olet valmis

### Vinkkejä onnistumiseen

1. **Aloita pienestä** - Rakenna luokka kerrallaan
2. **Testaa jatkuvasti** - Lisää `Console.WriteLine` nähdäksesi mitä tapahtuu
3. **Kysy apua** - Jos jumitat yli 30 min, kysy opettajalta
4. **Ymmärrä, älä kopioi** - Vaikka katsoisit ratkaisua, kirjoita koodi itse



## Yleisimmät virheet ja ratkaisut

### "Miksi minun koodini ei käänny?"
- Tarkista että kaikki luokat ovat oikeissa namespacessa
- Varmista että käytät using-lauseita
- Lue virheilmoitus - se kertoo missä ongelma on

### "En ymmärrä mikä ero on inherit vs composition"
- **Inheritance (is-a)**: Koira ON eläin → `class Dog : Animal`
- **Composition (has-a)**: Auto OMISTAA moottorin → `class Car { private Engine engine; }`

### "Milloin käyttää interface vs abstract class?"
- **Interface**: "Can-do" suhde, useita voi toteuttaa → `IFlyable`, `ISwimmable`
- **Abstract class**: "Is-a" suhde, jaettu koodi → `Animal`, `Vehicle`

## Tuki ja kysymykset

Jos tarvitset apua:
1. Lue tehtävänanto uudelleen huolellisesti
2. Tarkista vinkit-osio
3. Lue vastaava teoria-materiaali
4. Kysy opettajalta tai luokkatovereilta

## Teorian testaaminen

Kun olet suorittanut kaikki tehtävät, vastaa teoriakysymyksiin:
- **[Questions.md](Questions.md)** - Kysymyksiä kaikista konsepteista
- Vastaa kysymyksiin samaan tiedostoon
- Palauta opettajalle

**Miksi?** Tehtävät opettavat käytännön taidot, kysymykset varmistavat että ymmärrät teorian.

---

**Valmis aloittamaan?** Siirry [Tehtävä 1: Encapsulation](Exercise-1-Encapsulation.md) ja aloita
