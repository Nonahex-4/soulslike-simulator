# ⚔️ Soulslike Simulator

Gra 2D w stylu soulslike/metroidvania inspirowana samouczkami z popularnych gier w tym klimacie. Wybierasz jedną z 9 klas, idziesz w lewo, przebijasz się przez szkielety i walczysz z Wielkim Szkieletem.

**https://nonahex-4.github.io/soulslike-simulator-prototype/** – otwiera się od razu w przeglądarce, nic nie instalujesz.

<img width="622" height="306" alt="image" src="https://github.com/user-attachments/assets/d2bd41af-e1f4-438e-9552-ab04a2f41146" />

## O co chodzi

Na starcie wybierasz klasę (klawisze `1`–`9` albo kliknięcie w kartę). Potem trafiasz do samouczka, który uczy Cię podstaw ("Idź w lewo. Tak, w lewo."). Po przejściu przez bramę przebijasz się przez szkielety i trafiasz na arenę z bossem – **Wielkim Szkieletem (1000 HP)**.

Walka z bossem ma trzy fazy:
- **Faza 1:** Uderzasz w czaszkę opadającą na ziemię.
- **Tryb Piekielny (< 600 HP):** Boss odrzuca Cię i zrzuca z góry posiłki z mieczami oraz łukami.
- **Hiperpiekło (< 100 HP):** Scena dostaje szału, a boss wpada w panikę i zalewa arenę tsunami kości.

Grafika rysowana na `canvas` z kolorowych kropek/cząsteczek, z możliwością przełączania trybów wyświetlania w locie.

## Klasy

| # | Klasa | HP | Atak (`R`) | Specjał (`E`) | Cecha |
|---|---|---|---|---|---|
| 1 | **Rycerz umarłych** | 200 | Cięcie mieczem (50) | Kula ognia (30) | Klasyka – nic dodać, nic ująć |
| 2 | **Rycerz cienia** | 200 | Uderzenie w ziemię (100), w powietrzu nurkuje w dół | Rzut nożem (50) | Szybuje na pelerynie, gdy trzymasz skok. Czerwone oczy, maska z kolczugą, ataki w fioletowo-czerwonych barwach |
| 3 | **Przeklęty** | 150 | Losowa broń cienia (100) | Kula cienia (30) | Klątwa zabiera 1 HP co 5 s. Spalona kolczasta zbroja, kratowy hełm, łańcuchy i wielki miecz |
| 4 | **Półbóg** | 500 | Ogniste łańcuchy w kilku wrogów naraz (200) | Miotacz ognia (50 many) | Wielki i wytrzymały. Ognisty humanoid z lawy i błyskawic |
| 5 | **Goblin** | 50 | Zatruty sztylet (20) | Zatruty nóż (30) | Trucizna + 20% szans na **ROZDARCIE** (x3 obrażeń) |
| 6 | **Dziki kot** | 150 | Uderzenie w ziemię (100) | Laser z oczu (100) | Lata |
| 7 | **Rekinolud** | 400 | Ugryzienie "CHAPS!" (100) | Rzut głazem (100) | Ma zęby. Dużo zębów |
| 8 | **Księżniczka** | 200 | Bicz z łańcuchów (100) | Wbicie się we wroga + automatyczny odskok (150) | Najbardziej mobilna: potrójny skok, szybki unik, **50% szans na UNIK!** |
| 9 | **Żaba** | 30 | Liźnięcie językiem (20) | Wystrzelony język (50) | Mała żabka. Ma kogoś, kto się o nią troszczy |

## Kilka wskazówek

- Przełącz **Tryb** w prawym górnym rogu (`PUNKTY` / `ASCII` / `GRIM` – zielono-czarna, cmentarna aura z nagrobkami i gęstą mgłą).
- Masz tylko 3 mikstury leczące na całe podejście.
- W ostatniej fazie nie stój w miejscu – arena jest szeroka nie bez powodu.
- Ktoś obserwuje walkę. Nie lubi, gdy ktoś lata mu nad głową.
- Śmierć Żaby przy bossie to… nie zawsze koniec.

## Sterowanie

| Akcja | Klawiatura | Ekran (mobile) |
|---|---|---|
| Wybór klasy | `1`–`9` | Dotknięcie karty |
| Ruch lewo / prawo | `A` / `D` lub `←` / `→` | Wirtualny joystick |
| Skok / podwójny skok | `Spacja` | `Skok` |
| Lot w górę / w dół (Dziki kot) | `W` / `S` lub `↑` / `↓` | Joystick góra / dół |
| Unik | `F` | — |
| Atak | `R` | `Atak` |
| Specjał klasy (zużywa manę) | `E` | `Magia` |
| Mikstura zdrowia (3x) | `Q` | `Mikstura` |
| Tryb grafiki | `G` | Przycisk `Tryb` |

*(Po śmierci gra restartuje się sama. Po wygranej klawisz `R` / dotknięcie ekranu wraca do wyboru klasy).*

## Uruchomienie

Pobierz `index.html` i otwórz w dowolnej przeglądarce.

## Licencja

MIT. Szczegóły w pliku `LICENSE`.
