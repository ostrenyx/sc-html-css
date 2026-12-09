# Каркаси HTML + CSS

## Зміст

**HTML**
[Сторінка](#сторінка) ·
[Текст](#текст) ·
[Посилання](#посилання) ·
[Список вкладений](#список-вкладений) ·
[Таблиця проста](#таблиця-проста) ·
[Таблиця colspan rowspan](#таблиця-colspan-rowspan) ·
[Таблиця в таблиці](#таблиця-в-таблиці) ·
[Семантичні теги](#семантичні-теги)

**Форма**
[Form](#form) ·
[Text email password](#text-email-password) ·
[Maxlength value placeholder required](#maxlength-value-placeholder-required) ·
[Radio](#radio) ·
[Checkbox](#checkbox) ·
[Select випадний optgroup](#select-випадний-optgroup) ·
[Select розгорнутий](#select-розгорнутий) ·
[Textarea](#textarea) ·
[Readonly disabled](#readonly-disabled) ·
[Файл](#файл) ·
[Кнопки](#кнопки) ·
[Fieldset legend](#fieldset-legend) ·
[Форма в таблиці](#форма-в-таблиці)

**CSS**
[Підключення](#підключення) ·
[Селектори](#селектори) ·
[Текст і шрифт](#текст-і-шрифт) ·
[Фон і картинка](#фон-і-картинка) ·
[Градієнт](#градієнт) ·
[Рамки й відступи](#рамки-й-відступи) ·
[Картка](#картка) ·
[Таблиця CSS](#таблиця-css) ·
[Посилання CSS](#посилання-css) ·
[Списки CSS](#списки-css) ·
[Меню](#меню) ·
[Перша літера тінь атрибут](#перша-літера-тінь-атрибут) ·
[Grid і media](#grid-і-media)

**Готові завдання**
[Tabele wzór 1](#tabele-wzór-1) ·
[Tabele wzór 2](#tabele-wzór-2) ·
[Tabele wzór 3](#tabele-wzór-3) ·
[Tabele wzór 4](#tabele-wzór-4) ·
[Formularz przykład](#formularz-przykład) ·
[Formularze zadanie 1](#formularze-zadanie-1) ·
[Formularz zadanie 2](#formularz-zadanie-2) ·
[Turniej gier](#turniej-gier) ·
[CSS ćwiczenia 1](#css-ćwiczenia-1) ·
[CSS ćwiczenia 2](#css-ćwiczenia-2) ·
[Pracownie](#pracownie) ·
[Szablon responsywny](#szablon-responsywny)

---

# HTML

## Сторінка

```html
<!DOCTYPE html>
<html lang="pl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Tytuł</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

</body>
</html>
```

## Текст

```html
<h1>Nagłówek 1</h1>
<h2>Nagłówek 2</h2>
<p>Akapit z <b>pogrubionym</b> i <i>pochylonym</i> słowem.</p>
<p>Pierwsza linia<br>Druga linia</p>
<p>Tekst z <span class="wyroznienie">wyróżnionym</span> słowem.</p>
<hr>
<p>&copy; 2026</p>
```

## Посилання

```html
<a href="https://www.ur.edu.pl">Link</a>
<a href="https://www.ur.edu.pl" target="_blank">Link w nowej karcie</a>
<a href="strona2.html">Plik w tym samym folderze</a>
<a href="../index.html">Plik folder wyżej</a>
<a href="#kontakt">Do elementu z id="kontakt"</a>
<a href="mailto:adres@ur.edu.pl">E-mail</a>
```

## Список вкладений

```html
<ol>
    <li>Pierwsza pozycja</li>
    <li>Druga pozycja
        <ul>
            <li>Pierwsza pozycja</li>
            <li>Druga pozycja</li>
        </ul>
    </li>
    <li>Trzecia pozycja</li>
</ol>
```

## Таблиця проста

```html
<table border="1">
    <tr>
        <th>Nagłówek 1</th>
        <th>Nagłówek 2</th>
        <th>Nagłówek 3</th>
    </tr>
    <tr>
        <td>Komórka</td>
        <td>Komórka</td>
        <td>Komórka</td>
    </tr>
</table>
```

## Таблиця colspan rowspan

```html
<table border="1">
    <tr>
        <th colspan="3">Tytuł na 3 kolumny</th>
    </tr>
    <tr>
        <td rowspan="2">Na 2 wiersze</td>
        <td>B</td>
        <td>C</td>
    </tr>
    <tr>
        <!-- pierwsze miejsce zajęte przez rowspan z góry -->
        <td>B</td>
        <td>C</td>
    </tr>
    <tr>
        <td colspan="2">Na 2 kolumny</td>
        <td>C</td>
    </tr>
</table>
```

## Таблиця в таблиці

```html
<table border="1">
    <tr>
        <td>Laptop X</td>
        <td>
            <table border="1">
                <tr><td>Procesor</td><td>Core i5</td></tr>
                <tr><td>RAM</td><td>16 GB</td></tr>
            </table>
        </td>
    </tr>
</table>
```

## Семантичні теги

```html
<header>
    <h1>Nazwa strony</h1>
    <nav>
        <ul>
            <li><a href="#">Strona główna</a></li>
            <li><a href="#">O nas</a></li>
            <li><a href="#">Kontakt</a></li>
        </ul>
    </nav>
</header>

<main>
    <section>
        <h2>Sekcja</h2>
        <article>
            <h3>Artykuł</h3>
            <p>Treść.</p>
        </article>
    </section>
    <aside>Dodatkowe informacje</aside>
</main>

<footer>
    <p>&copy; 2026</p>
</footer>
```

Старий варіант з лекції:

```html
<div id="top">
    <header id="NAGLOWEK">Nagłówek</header>
    <nav id="MENU">Menu nawigacyjne</nav>
    <aside id="INFORMACJE">Dodatkowe informacje</aside>
    <article id="TRESC">Treść strony</article>
    <footer id="STOPKA">Stopka serwisu</footer>
</div>
```

---

# Форма

## Form

```html
<form action="#" method="post" enctype="multipart/form-data">

</form>
```

## Text email password

```html
<label for="imie">Imię i nazwisko:</label>
<input type="text" id="imie" name="imie"><br>

<label for="email">E-mail:</label>
<input type="email" id="email" name="email"><br>

<label for="haslo">Hasło:</label>
<input type="password" id="haslo" name="haslo"><br>

<label for="telefon">Telefon:</label>
<input type="tel" id="telefon" name="telefon"><br>

<label for="www">WWW:</label>
<input type="url" id="www" name="www"><br>

<label for="wiek">Wiek:</label>
<input type="number" id="wiek" name="wiek"><br>

<label for="data">Data:</label>
<input type="date" id="data" name="data">
```

## Maxlength value placeholder required

```html
<label for="pseudonim">Pseudonim (maks. 15 znaków):</label>
<input type="text" id="pseudonim" name="pseudonim" maxlength="15"><br>

<label for="uczelnia">Uczelnia:</label>
<input type="text" id="uczelnia" name="uczelnia" value="Uniwersytet Rzeszowski"><br>

<label for="miasto">Miasto:</label>
<input type="text" id="miasto" name="miasto" placeholder="np. Rzeszów"><br>

<label for="firma">Firma*:</label>
<input type="text" id="firma" name="firma" required size="30">
```

## Radio

```html
<input type="radio" id="zawodnik" name="udzial" value="zawodnik" checked>
<label for="zawodnik">Zawodnik</label>

<input type="radio" id="rezerwowy" name="udzial" value="rezerwowy">
<label for="rezerwowy">Rezerwowy</label>

<input type="radio" id="widz" name="udzial" value="widz">
<label for="widz">Widz</label>
```

## Checkbox

```html
<input type="checkbox" id="warsztaty" name="aktywnosci" value="warsztaty" checked>
<label for="warsztaty">Warsztaty</label><br>

<input type="checkbox" id="konkurs" name="aktywnosci" value="konkurs">
<label for="konkurs">Konkurs wiedzy</label><br>

<input type="checkbox" id="spotkanie" name="aktywnosci" value="spotkanie" disabled>
<label for="spotkanie">Spotkanie — brak miejsc</label>
```

## Select випадний optgroup

```html
<label for="gra">Gra:</label>
<select id="gra" name="gra">
    <optgroup label="Gry zespołowe">
        <option value="cs2">Counter-Strike 2</option>
        <option value="lol">League of Legends</option>
        <option value="valorant">Valorant</option>
    </optgroup>
    <optgroup label="Gry indywidualne">
        <option value="tetris">Tetris</option>
        <option value="szachy" selected>Szachy</option>
        <option value="minecraft">Minecraft</option>
    </optgroup>
</select>
```

## Select розгорнутий

```html
<label for="termin">Termin:</label>
<select id="termin" name="termin" size="3">
    <option value="pt">Piątek 15:00</option>
    <option value="sb">Sobota 10:00</option>
    <option value="nd">Niedziela 10:00</option>
</select>

<label for="kraj">Kraj*:</label>
<select id="kraj" name="kraj" required>
    <option value="">wybierz</option>
    <option value="pl">Polska</option>
    <option value="ua">Ukraina</option>
</select>
```

## Textarea

```html
<label for="opis">Opis:</label><br>
<textarea id="opis" name="opis" rows="6" cols="50"></textarea><br>

<label for="regulamin">Regulamin:</label><br>
<textarea id="regulamin" name="regulamin" rows="4" cols="60" readonly>1. Zasada pierwsza.
2. Zasada druga.
3. Zasada trzecia.</textarea>
```

## Readonly disabled

```html
<label for="wydarzenie">Wydarzenie:</label>
<input type="text" id="wydarzenie" name="wydarzenie" value="LEVEL UP" readonly><br>

<label for="stanowisko">Numer stanowiska:</label>
<input type="text" id="stanowisko" name="stanowisko" value="Przydziela organizator" disabled>
```

## Файл

```html
<label for="awatar">Awatar (JPEG lub GIF):</label>
<input type="file" id="awatar" name="awatar" accept="image/jpeg, image/gif">
```

## Кнопки

```html
<input type="submit" value="Wyślij">
<input type="reset" value="Wyczyść">
<input type="button" value="Przycisk">
```

## Fieldset legend

```html
<fieldset>
    <legend>1. Dane uczestnika</legend>

</fieldset>

<fieldset>
    <legend align="right">Imię i nazwisko</legend>

</fieldset>
```

## Форма в таблиці

```html
<form action="#" method="post">
    <table>
        <tr>
            <th colspan="2">dane</th>
        </tr>
        <tr>
            <td class="opis"><label for="firma">Firma*</label></td>
            <td><input type="text" id="firma" name="firma" required></td>
        </tr>
        <tr>
            <td colspan="2">
                <input type="submit" value="Wyślij">
                <input type="reset" value="Wyczyść">
            </td>
        </tr>
    </table>
</form>
```

---

# CSS

## Підключення

```html
<!-- у head: окремий файл -->
<link rel="stylesheet" href="style.css">

<!-- у head: тег style -->
<style>
    p { color: red; }
</style>

<!-- атрибут style на елементі -->
<p style="color: red;">Tekst</p>
```

## Селектори

```css
p { }                 /* усі <p> */
.karta { }            /* усі з class="karta" */
#tytul { }            /* один з id="tytul" */
h1, h2 { }            /* і h1, і h2 */
.karta h2 { }         /* h2 ВСЕРЕДИНІ .karta (пробіл) */
.karta.zajeta { }     /* елемент з ОБОМА класами (без пробілу) */
a.maly { }            /* <a class="maly"> */
p[type] { }           /* <p> з атрибутом type */
p[type="b"] { }       /* <p type="b"> */
a:hover { }           /* під мишкою */
p::first-letter { }   /* перша літера */
* { }                 /* усі елементи */

/* сила: style="" > #id > .klasa > тег; при рівній силі перемагає нижчий у файлі */
```

## Текст і шрифт

```css
body {
    font-family: Verdana;           /* czcionka; кілька слів: "Times New Roman" */
    font-size: 12px;                /* rozmiar */
    color: navy;                    /* kolor; granatowy = navy */
}

.akapit {
    font-weight: bold;              /* pogrubienie; normal = звичайний */
    font-style: italic;             /* kursywa / pochylony */
    font-variant: small-caps;       /* kapitaliki */
    text-transform: uppercase;      /* WIELKIE litery; lowercase / capitalize */
    text-decoration: none;          /* brak podkreślenia; underline */
    text-align: center;             /* wyrównanie: left / center / right / justify */
    text-indent: 30px;              /* wcięcie pierwszego wiersza */
    letter-spacing: 5px;            /* odstęp między literami */
    word-spacing: 20px;             /* odstęp między słowami */
    line-height: 1.6;               /* interlinia */
    text-shadow: 2px 2px 4px gray;  /* cień: вправо, вниз, розмиття, колір */
}
```

## Фон і картинка

```css
body {
    background-color: #fde4ec;          /* kolor tła */
    background-image: url("tlo.jpg");   /* obrazek; файл у тій самій папці */
    background-repeat: no-repeat;       /* bez powtarzania */
    background-position: center;        /* na środku */
    background-attachment: fixed;       /* zablokowany, не їде при прокрутці */
    background-size: cover;             /* на весь екран */
}
```

## Градієнт

```css
.a { background: linear-gradient(white, black); }                    /* зверху вниз */
.b { background: linear-gradient(to right, pink, hotpink); }         /* зліва направо */
.c { background: linear-gradient(45deg, pink, purple); }             /* під кутом */
.d { background: radial-gradient(circle at 25% 70%, white, gray); }  /* круглий, центр 25% зліва 70% зверху */
```

## Рамки й відступи

```css
.element {
    border: 2px solid black;        /* obramowanie: товщина, тип, колір */
    border: 4px dashed black;       /* пунктир рисками */
    border: 3px dotted black;       /* крапками */
    border-left: 5px solid green;   /* лише ліва сторона */
    border-left-color: orange;      /* лише колір лівої */
    border-radius: 10px;            /* zaokrąglone rogi */

    padding: 15px;                  /* odstęp WEWNĄTRZ: tekst nie przylega do krawędzi */
    padding: 10px 20px;             /* верх/низ 10, ліво/право 20 */

    margin: 20px;                   /* odstęp NA ZEWNĄTRZ, od sąsiadów */
    margin-left: 10px;              /* oddalony od lewego marginesu */
    margin-top: 10px;               /* oddalony od górnego marginesu */
    margin: 0 0 5px 0;              /* верх, право, низ, ліво */
    margin: auto;                   /* по центру */

    width: 80px;                    /* szerokość */
    height: 90px;                   /* wysokość */
    box-shadow: 0 2px 6px gray;     /* cień ramki */
}

body { margin: 0; }                 /* без білої рамки навколо сторінки */
```

## Картка

```css
.karta {
    background-color: white;
    border: 1px solid #c2cbd4;
    border-left: 5px solid green;   /* після border, щоб перебити ліву сторону */
    border-radius: 8px;
    padding: 16px;
}

.karta h2 { margin: 0 0 8px 0; }
.karta p  { margin: 4px 0; }

.status {
    font-weight: bold;
    color: green;
}

.zajeta {                           /* <article class="karta zajeta"> */
    background-color: #fff3e7;
    border-left-color: #a24c21;
}

.zajeta .status {                   /* статус усередині зайнятої картки */
    color: #a24c21;
}

.karta:hover {                      /* підсвітка при наведенні */
    background-color: #ffe0ec;
}
```

## Таблиця CSS

```css
table {
    border-collapse: collapse;      /* склеїти подвійні рамки */
}

td, th {
    border: 1px solid black;
    padding: 6px 10px;
    text-align: center;
}

th {
    background-color: #a9cbeb;
}

td {
    vertical-align: top;            /* текст угорі клітинки */
}

.dom td {                           /* клітинки таблиці class="dom" */
    background-color: red;
    border: 4px dashed black;
    width: 80px;
    height: 90px;
}

.okno {                             /* мала таблиця по центру клітинки */
    margin: auto;
}

.okno td {                          /* стоїть нижче, тому перебиває .dom td */
    background-color: yellow;
    border: 3px solid black;
}
```

## Посилання CSS

```css
/* порядок завжди: link, visited, hover, active */
a:link    { color: navy; }                           /* przed najechaniem */
a:visited { color: gray; text-decoration: none; }    /* po najechaniu / kliknięty */
a:hover   { color: red; text-decoration: none; }     /* w trakcie najechania */
a:active  { color: orange; }                         /* podczas kliknięcia */

/* окреме посилання через клас: <a class="link1"> */
.link1:link  { font-size: 20px; color: red; }
.link1:hover { font-size: 100px; color: blue; }
```

## Списки CSS

```css
.lista li {                         /* усі пункти, і вкладені теж */
    color: red;
    font-weight: bold;
}

.lista ul li {                      /* лише вкладені */
    color: blue;
    font-weight: normal;
    font-style: italic;
    list-style-type: disc;          /* disc • / circle ○ / square ■ / decimal 1 / none */
}
```

## Меню

```css
nav ul {
    list-style-type: none;          /* без крапок */
    margin: 0;
    padding: 0;
}

nav ul li {
    display: inline;                /* пункти в один рядок */
    margin-right: 20px;
}

nav ul li a {
    color: white;
    text-decoration: none;
}
```

## Перша літера тінь атрибут

```css
p::first-letter {                   /* перша літера абзацу */
    font-size: 40px;
    color: blue;
}

p[type] {                           /* <p type="..."> */
    color: red;
}

p[type="b"] {                       /* <p type="b"> */
    color: yellow;
}

div span {                          /* span усередині div */
    color: white;
}
```

## Grid і media

```css
/* ТЕЛЕФОН: 1 колонка */
.pracownie {                        /* grid ставиться на КОНТЕЙНЕР, не на картки */
    display: grid;
    grid-template-columns: 1fr;     /* одна колонка */
    gap: 14px;                      /* równe odstępy */
    padding: 24px 4%;
}

/* КОМП'ЮТЕР: від 700px 3 колонки. @media завжди в кінці файлу */
@media (min-width: 700px) {
    .pracownie {
        grid-template-columns: repeat(3, 1fr);   /* 3 однакові колонки */
    }
}
```

```css
/* інші варіанти колонок */
.a { grid-template-columns: repeat(2, 1fr); }   /* 2 однакові */
.b { grid-template-columns: 200px 1fr; }        /* вузька 200px + широка */
.c { grid-template-columns: 1fr 2fr; }          /* друга вдвічі ширша */
.d { grid-column: 1 / 3; }                      /* елемент на 2 колонки, як colspan */

/* інші умови */
@media (max-width: 600px) { }                           /* 600px і вужче */
@media (min-width: 480px) and (max-width: 1024px) { }   /* обидві умови */
@media (orientation: landscape) { }                     /* горизонтально */
```

```css
/* шаблон з лекції: меню | treść, шапка і стопка на всю ширину */
#top { display: grid; gap: 10px; }

@media (min-width: 800px) {
    #top { grid-template-columns: 200px 1fr; }
    #NAGLOWEK, #STOPKA { grid-column: 1 / 3; }
}
```

---

# Готові завдання

## Tabele wzór 1

```html
<table>
    <tr>
        <th colspan="6" class="tytul">PLAN ZAJĘĆ — INFORMATYKA, ROK II</th>
    </tr>
    <tr>
        <th rowspan="2">Godzina</th>
        <th colspan="3">ZAJĘCIA W TYGODNIU</th>
        <th colspan="2" class="weekend">ZAJĘCIA WEEKENDOWE</th>
    </tr>
    <tr>
        <th>Poniedziałek</th>
        <th>Wtorek</th>
        <th>Środa</th>
        <th>Sobota</th>
        <th>Niedziela</th>
    </tr>
    <tr>
        <td>8:00–9:30</td>
        <td rowspan="2">Programowanie<br>sala 201</td>
        <td>Bazy danych</td>
        <td>Sieci komputerowe</td>
        <td rowspan="2">Projekt<br>grupa A</td>
        <td rowspan="2">Projekt<br>grupa B</td>
    </tr>
    <tr>
        <td>9:45–11:15</td>
        <td>Bazy danych</td>
        <td>Grafika komputerowa</td>
    </tr>
    <tr>
        <td>11:30–13:00</td>
        <td>Matematyka</td>
        <td colspan="2" class="wspolny">Wykład wspólny: systemy operacyjne</td>
        <td colspan="2" rowspan="2" class="konsultacje">Konsultacje dla obu grup</td>
    </tr>
    <tr>
        <td>13:15–14:45</td>
        <td>Matematyka</td>
        <td>Język angielski</td>
        <td>Projekt zespołowy</td>
    </tr>
    <tr>
        <td colspan="6" class="przerwa">Przerwa obiadowa: 13:00–13:15</td>
    </tr>
</table>
```

CSS для всіх 4 взорів:

```css
table { border-collapse: collapse; margin-bottom: 30px; font-family: Arial; font-size: 13px; }
td, th { border: 1px solid #333; padding: 6px 10px; text-align: center; }
.tytul { background-color: #a9cbeb; }
.weekend { background-color: #b8dcc6; }
.wspolny { background-color: #dbe8cc; }
.konsultacje { background-color: #e6dcf1; }
.przerwa { background-color: #fff0c4; }
```

## Tabele wzór 2

```html
<table>
    <tr>
        <th colspan="7">WYNIKI ZALICZEŃ — SEMESTR ZIMOWY</th>
    </tr>
    <tr>
        <th rowspan="2">Lp.</th>
        <th rowspan="2">Student</th>
        <th colspan="2">PROGRAMOWANIE</th>
        <th colspan="2">BAZY DANYCH</th>
        <th rowspan="2">Średnia</th>
    </tr>
    <tr>
        <th>Test</th><th>Projekt</th>
        <th>Test</th><th>Projekt</th>
    </tr>
    <tr><td>1</td><td>Anna Nowak</td><td>4</td><td>5</td><td>4</td><td>5</td><td>4,5</td></tr>
    <tr><td>2</td><td>Jan Kowalski</td><td>3</td><td>4</td><td>5</td><td>4</td><td>4,0</td></tr>
    <tr><td>3</td><td>Maria Lis</td><td>5</td><td>5</td><td>5</td><td>4</td><td>4,75</td></tr>
    <tr><td>4</td><td>Piotr Wójcik</td><td>4</td><td>3</td><td>4</td><td>4</td><td>3,75</td></tr>
    <tr>
        <th colspan="2">Wynik grupy</th>
        <td colspan="2">Najwyższa ocena: 5</td>
        <td colspan="2">Najwyższa ocena: 5</td>
        <th>4,25</th>
    </tr>
</table>
```

## Tabele wzór 3

```html
<table>
    <tr>
        <th colspan="5">SKLEP KOMPUTEROWY — OFERTA</th>
    </tr>
    <tr>
        <th>Kategoria</th><th>Produkt</th><th>Zdjęcie</th><th>Specyfikacja</th><th>Cena</th>
    </tr>
    <tr>
        <th rowspan="2">Komputery</th>
        <td>Laptop X</td>
        <td><img src="laptop.png" alt="Laptop X" width="80"></td>
        <td>
            <table>
                <tr><td>Procesor</td><td>Core i5</td></tr>
                <tr><td>RAM</td><td>16 GB</td></tr>
                <tr><td>Dysk</td><td>512 GB</td></tr>
            </table>
        </td>
        <th>2 800 zł</th>
    </tr>
    <tr>
        <td>Komputer Y</td>
        <td><img src="komputer.png" alt="Komputer Y" width="80"></td>
        <td>
            <table>
                <tr><td>Procesor</td><td>Ryzen 5</td></tr>
                <tr><td>RAM</td><td>32 GB</td></tr>
                <tr><td>Dysk</td><td>1 TB</td></tr>
            </table>
        </td>
        <th>3 600 zł</th>
    </tr>
    <tr>
        <th>Akcesoria</th>
        <td>Myszka M</td>
        <td><img src="myszka.png" alt="Myszka M" width="60"></td>
        <td>
            <table>
                <tr><td>Łączność</td><td>bezprzewodowa</td></tr>
                <tr><td>Kolor</td><td>czarny</td></tr>
            </table>
        </td>
        <th>90 zł</th>
    </tr>
    <tr>
        <th colspan="5">Dostawa gratis przy zamówieniu powyżej 3 000 zł</th>
    </tr>
</table>
```

## Tabele wzór 4

```html
<table>
    <tr>
        <th colspan="6">PROJEKT ZESPOŁOWY — HARMONOGRAM</th>
    </tr>
    <tr>
        <th rowspan="2">Etap</th>
        <th colspan="4">TERMINY REALIZACJI</th>
        <th rowspan="2">Odpowiedzialni</th>
    </tr>
    <tr>
        <th>Tydzień 1</th><th>Tydzień 2</th><th>Tydzień 3</th><th>Tydzień 4</th>
    </tr>
    <tr>
        <td>Analiza</td>
        <td colspan="2">Zbieranie wymagań</td>
        <td colspan="2">Dokumentacja</td>
        <td>Anna i Jan</td>
    </tr>
    <tr>
        <td>Wykonanie</td>
        <td>Projekt</td>
        <td colspan="3">Programowanie</td>
        <td rowspan="2">Cały zespół</td>
    </tr>
    <tr>
        <td>Testowanie</td>
        <td colspan="3">Przygotowanie testów</td>
        <td>Testy</td>
    </tr>
</table>
```

## Formularz przykład

```html
<HTML>
<HEAD>

</HEAD>
<BODY>
<form enctype="text/plain" action="mailto:kgarwol@ur.edu.pl?subject=Moj pierwszy formularz" method="POST">
<input type="text" name="recipient" value="DANE OSOBOWE">
<table>
<tr>
<td>Imię: </td>
<td><input type="text" name="imie"></td>
</tr>
<tr>
<td>Płeć:</td>
<td>
<select name="plec">
<option>….Określ płeć…
<option>Kobieta
<option>Mężczyzna
</select>
</td>
</tr>
<tr>
<td>Wiek:</td>
<td>
Do 20<input type="radio" value="mniej_20" name="wiek">
Ponad 20<input type="radio" value="wiecej_20" name="wiek">
</td>
</tr>
<tr>
<td colspan="2">
<textarea NAME= "tresc"></textarea>
</td>
</tr>
<tr><td colspan="2">
<input type="submit" value="Prześlij"><input type="reset" value="Resetuj">
</td>
</tr>
</table>
</form>

</BODY>
</HTML>
```

## Formularze zadanie 1

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>Formularze</title>
    <style>
        body     { font-family: Arial; }
        fieldset { border: 4px solid black; width: 800px; }
        legend   { font-size: 22px; font-weight: bold; }
        b        { color: red; }
        td       { vertical-align: top; padding: 10px 30px; }
        .btn     { width: 200px; height: 45px; font-size: 20px; font-weight: bold;
                   background: linear-gradient(white, black); }
    </style>
</head>
<body>

<form>
<fieldset>
    <legend align="right">Imię i nazwisko</legend>

    <table>
        <tr>
            <!-- LEWA STRONA -->
            <td>
                <b>Wybierz kierunek na którym studiujesz:</b><br>
                <select size="9">
                    <optgroup label="Politechnika Rzeszowska">
                        <option>Informatyka</option>
                        <option>Lotnictwo</option>
                    </optgroup>
                    <optgroup label="Uniwersytet Rzeszowski">
                        <option>Socjologia</option>
                        <option selected>Informatyka</option>
                    </optgroup>
                    <optgroup label="Wyższa Szkoła Informatyki i Zarządzania">
                        <option>Dziennikarstwo</option>
                        <option>Marketing internetowy</option>
                    </optgroup>
                </select>
                <br><br>

                <b>Czym się interesujesz:</b><br>
                <input type="checkbox"> Sztuka<br>
                <input type="checkbox"> Informatyka<br>
                <input type="checkbox"> Sport<br><br>

                <b>Płeć:</b><br>
                <input type="radio" name="plec"> Kobieta<br><br>
                <input type="radio" name="plec"> Mężczyzna
            </td>

            <!-- PRAWA STRONA -->
            <td>
                <b>Napisz coś o sobie:</b><br>
                <textarea rows="6" cols="45" readonly>Chciałbyś coś napisać ale nie możesz ;)</textarea>
                <br><br>

                <b>Wpisz hasło:</b><br>
                <input type="password" disabled>
                <br><br><br>

                <input type="reset" value="Wyczyść" class="btn"><br><br>
                <input type="submit" value="Wyślij" class="btn">
            </td>
        </tr>
    </table>

</fieldset>
</form>

</body>
</html>
```

## Formularz zadanie 2

```html
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>Formularz 2</title>
    <style>
        body     { font-family: Verdana; font-size: 13px; color: #333; }
        fieldset { border: 3px solid black; width: 850px; }
        legend   { font-size: 16px; font-weight: bold; }
        th       { color: navy; text-align: left; border-bottom: 1px solid #ccc; padding-top: 20px; }
        .opis    { text-align: right; vertical-align: top; }
        td       { padding: 3px 5px; }
    </style>
</head>
<body>

<p>Pola zaznaczone gwiazdką (*) są obowiązkowe.</p>

<form>
<fieldset>
    <legend align="right">FORMULARZ</legend>

    <table>
        <!-- ===== 1. DANE IDENTYFIKACYJNE  |  OSOBA KONTAKTOWA ===== -->
        <tr>
            <th colspan="2">dane identyfikacyjne</th>
            <th colspan="2">osoba kontaktowa</th>
        </tr>
        <tr>
            <td class="opis">Firma*</td>     <td><input type="text" required></td>
            <td class="opis">Nazwisko*</td>  <td><input type="text" size="30" required></td>
        </tr>
        <tr>
            <td class="opis">Ulica</td>      <td><input type="text"></td>
            <td class="opis">Imię*</td>      <td><input type="text" size="30" required></td>
        </tr>
        <tr>
            <td class="opis">Miejscowość</td><td><input type="text"></td>
            <td class="opis">Telefon*</td>   <td><input type="tel" required></td>
        </tr>
        <tr>
            <td class="opis">Kod pocztowy</td><td><input type="text" size="15"></td>
            <td class="opis">Kraj*</td>
            <td>
                <select required>
                    <option value="">wybierz</option>
                    <option>Polska</option>
                    <option>Ukraina</option>
                    <option>Niemcy</option>
                    <option>Czechy</option>
                </select>
            </td>
        </tr>
        <tr>
            <td class="opis">NIP</td>        <td><input type="text" size="15"></td>
            <td class="opis">Telefon kom.</td><td><input type="tel"></td>
        </tr>
        <tr>
            <td class="opis">WWW</td>        <td><input type="url"></td>
            <td class="opis">Faks</td>       <td><input type="tel"></td>
        </tr>
        <tr>
            <td></td><td></td>
            <td class="opis">E-mail*</td>    <td><input type="email" size="30" required></td>
        </tr>

        <!-- ===== 2. INFORMACJE DODATKOWE  |  MOJA GŁÓWNA BRANŻA ===== -->
        <tr>
            <th colspan="2">informacje dodatkowe</th>
            <th colspan="2">moja główna branża to</th>
        </tr>
        <tr>
            <td class="opis">Zakupy</td>
            <td>
                <input type="radio" name="zakupy" checked> detaliczne<br>
                <input type="radio" name="zakupy"> hurtowe
            </td>
            <td></td>
            <td rowspan="2" style="vertical-align: top;">
                <input type="radio" name="branza" checked> GSM<br>
                <input type="radio" name="branza"> RTV<br>
                <input type="radio" name="branza"> komputerowa<br>
                <input type="radio" name="branza"> materiały eksploatacyjne do drukarek<br>
                <input type="radio" name="branza"> inna <input type="text">
            </td>
        </tr>
        <tr>
            <td class="opis">Prowadzę</td>
            <td>
                <input type="checkbox"> hurtownię<br>
                <input type="checkbox"> salon<br>
                <input type="checkbox"> sklep<br>
                <input type="checkbox"> punkt z akcesoriami GSM<br>
                <input type="checkbox"> inny <input type="text">
            </td>
            <td></td>
        </tr>

        <!-- ===== 3. DANE KONFIGURACYJNE ===== -->
        <tr>
            <th colspan="2">dane konfiguracyjne</th>
        </tr>
        <tr>
            <td class="opis">Login*</td>         <td><input type="text" size="30" required></td>
        </tr>
        <tr>
            <td class="opis">Hasło*</td>         <td><input type="password" size="30" required></td>
        </tr>
        <tr>
            <td class="opis">Powtórz Hasło*</td> <td><input type="password" size="30" required></td>
        </tr>
    </table>

</fieldset>
</form>

</body>
</html>
```

## Turniej gier

```html
<!DOCTYPE html>
<html lang="pl">
<head>
    <meta charset="UTF-8">
    <title>Turniej LEVEL UP</title>
</head>
<body>

<h1>Studencki Turniej Gier „LEVEL UP”</h1>
<p>Formularz zgłoszeniowy.</p>

<form action="#" method="post" enctype="multipart/form-data">

    <fieldset>
        <legend>1. Dane uczestnika</legend>
        <label for="imie_nazwisko">Imię i nazwisko:</label>
        <input type="text" id="imie_nazwisko" name="imie_nazwisko"><br>

        <label for="email">Adres e-mail:</label>
        <input type="email" id="email" name="email"><br>

        <label for="pseudonim">Pseudonim gracza (maks. 15 znaków):</label>
        <input type="text" id="pseudonim" name="pseudonim" maxlength="15"><br>

        <label for="uczelnia">Uczelnia:</label>
        <input type="text" id="uczelnia" name="uczelnia" value="Uniwersytet Rzeszowski">
    </fieldset>

    <fieldset>
        <legend>2. Wybór rozgrywek</legend>
        <label for="gra">Gra:</label>
        <select id="gra" name="gra">
            <optgroup label="Gry zespołowe">
                <option value="cs2">Counter-Strike 2</option>
                <option value="lol">League of Legends</option>
                <option value="valorant">Valorant</option>
            </optgroup>
            <optgroup label="Gry indywidualne">
                <option value="tetris">Tetris</option>
                <option value="fifa">EA FC</option>
                <option value="szachy">Szachy</option>
            </optgroup>
        </select>
    </fieldset>

    <fieldset>
        <legend>3. Forma udziału</legend>
        <input type="radio" id="zawodnik" name="udzial" value="zawodnik" checked>
        <label for="zawodnik">Zawodnik</label>
        <input type="radio" id="rezerwowy" name="udzial" value="rezerwowy">
        <label for="rezerwowy">Rezerwowy</label>
        <input type="radio" id="widz" name="udzial" value="widz">
        <label for="widz">Widz</label>
    </fieldset>

    <fieldset>
        <legend>4. Dodatkowe aktywności</legend>
        <input type="checkbox" id="warsztaty" name="aktywnosci" value="warsztaty" checked>
        <label for="warsztaty">Warsztaty tworzenia gier</label><br>
        <input type="checkbox" id="konkurs" name="aktywnosci" value="konkurs">
        <label for="konkurs">Konkurs wiedzy</label><br>
        <input type="checkbox" id="testowanie" name="aktywnosci" value="testowanie">
        <label for="testowanie">Testowanie sprzętu</label><br>
        <input type="checkbox" id="spotkanie" name="aktywnosci" value="spotkanie" disabled>
        <label for="spotkanie">Spotkanie z twórcą gier — brak miejsc</label>
    </fieldset>

    <fieldset>
        <legend>5. Informacje organizacyjne</legend>
        <label for="termin">Dostępne terminy:</label><br>
        <select id="termin" name="termin" size="3">
            <option value="pt15">Piątek godz. 15:00</option>
            <option value="sb10">Sobota godz. 10:00</option>
            <option value="nd10">Niedziela godz. 10:00</option>
        </select><br>

        <label for="wydarzenie">Wydarzenie:</label>
        <input type="text" id="wydarzenie" name="wydarzenie" value="LEVEL UP" readonly><br>

        <label for="stanowisko">Numer stanowiska:</label>
        <input type="text" id="stanowisko" name="stanowisko" value="Przydziela organizator" disabled>
    </fieldset>

    <fieldset>
        <legend>6. Informacje dodatkowe</legend>
        <label for="doswiadczenie">Opisz swoje doświadczenie w grach:</label><br>
        <textarea id="doswiadczenie" name="doswiadczenie" rows="6" cols="50"></textarea><br>

        <label for="awatar">Awatar (JPEG lub GIF):</label>
        <input type="file" id="awatar" name="awatar" accept="image/jpeg, image/gif">
    </fieldset>

    <fieldset>
        <legend>7. Regulamin i zgłoszenie</legend>
        <label for="regulamin">Regulamin:</label><br>
        <textarea id="regulamin" name="regulamin" rows="4" cols="60" readonly>1. Graj fair play i szanuj innych uczestników.
2. Każdy uczestnik może zgłosić tylko jeden pseudonim gracza.
3. Staw się na miejscu rozgrywek co najmniej 15 minut przed rozpoczęciem.</textarea><br>

        <input type="checkbox" id="akceptuje" name="akceptuje" value="tak">
        <label for="akceptuje">Akceptuję regulamin.</label><br>

        <input type="submit" value="Wyślij zgłoszenie">
        <input type="reset" value="Przywróć ustawienia początkowe">
    </fieldset>

</form>

</body>
</html>
```

## CSS ćwiczenia 1

cwiczenie.html

```html
<!DOCTYPE html>
<html lang="pl">
<head>
    <meta charset="UTF-8">
    <title>CSS ćwiczenia</title>
    <link rel="stylesheet" href="cwiczenie.css">
</head>
<body>

    <p class="pierwszy">To jest akapit pierwszy.</p>
    <p class="drugi">Akapit drugi</p>

    <table class="dom">
        <tr>
            <td colspan="2"></td>
            <td></td>
        </tr>
        <tr>
            <td></td>
            <td>
                <table class="okno">
                    <tr><td></td><td></td></tr>
                    <tr><td></td><td></td></tr>
                </table>
            </td>
            <td rowspan="2"></td>
        </tr>
        <tr>
            <td></td>
            <td></td>
        </tr>
    </table>

    <ol class="lista">
        <li>Pierwsza pozycja</li>
        <li>Druga pozycja
            <ul>
                <li>Pierwsza pozycja</li>
                <li>Druga pozycja</li>
            </ul>
        </li>
        <li>Trzecia pozycja</li>
    </ol>

    <p>Link pierwszy:</p>
    <a href="https://www.google.com" class="link1">Link pierwszy</a>

    <p>Link drugi:</p>
    <a href="https://www.wikipedia.org" class="link2">Link drugi</a>

</body>
</html>
```

cwiczenie.css

```css
body {
    background-image: url("tlo.jpg");
    background-repeat: no-repeat;
    background-position: center;
    background-attachment: fixed;
    font-family: Verdana;
    font-size: 12px;
    color: navy;
}

.pierwszy {
    font-family: Arial;
    font-size: 20px;
    color: black;
    margin-left: 10px;
    margin-top: 10px;
}

.drugi {
    font-family: "Times New Roman";
    font-size: 200px;
    margin-left: 0px;
    margin-top: 0px;
}

.dom {
    border: 5px dashed black;
    border-collapse: collapse;
}

.dom td {
    background-color: red;
    border: 4px dashed black;
    width: 80px;
    height: 90px;
}

.okno {
    margin: auto;
}

.okno td {
    background-color: yellow;
    border: 3px solid black;
    width: 25px;
    height: 35px;
}

.lista li {
    color: red;
    font-weight: bold;
}

.lista ul li {
    color: blue;
    font-weight: normal;
    font-style: italic;
    list-style-type: disc;
}

.link1:link    { font-family: Verdana; font-size: 20px; color: red; }
.link1:visited { font-family: Verdana; font-size: 20px; color: gray; text-decoration: none; }
.link1:hover   { font-family: Verdana; font-size: 100px; color: blue; }

.link2:link    { font-family: Verdana; font-size: 100px; color: blue; }
.link2:visited { font-family: Verdana; font-size: 20px; color: gray; text-decoration: none; }
.link2:hover   { font-family: Arial; font-size: 20px; color: green; }
```

## CSS ćwiczenia 2

index.html

```html
<!DOCTYPE html>
<html lang="pl">
<head>
    <meta charset="UTF-8">
    <title>CSS ćwiczenia 2</title>
    <link rel="stylesheet" href="styl.css">
</head>
<body>

<i>Tekst pochyły</i>, Zwykły tekst

<div>
    <span>Tekst w ramach DIV i SPAN</span> Tekst w ramach tylko DIV
    <p><span class="poczatek">Początek</span> Element blokowy w DIV <span class="koniec">Koniec</span></p>
</div>

<p><span class="poczatek">Początek</span> akapit bez type <span class="koniec">Koniec</span></p>
<p type="a"><span class="poczatek">Początek</span> Akapit z type <span class="koniec">Koniec</span></p>
<p type="b"><span class="poczatek">Początek</span> Akapit z type <span class="koniec">Koniec</span></p>
<p type="b"><span class="poczatek">Początek</span> Akapit z type <span class="koniec">Koniec</span></p>
<p><span class="poczatek">Początek</span> Tekst pierwszej lini<br>Tekst drugiej lini <span class="koniec">Koniec</span></p>

</body>
</html>
```

styl.css

```css
html {
    background-color: #444;
}

body {
    background: radial-gradient(circle at 25% 70%, white, gray);
    color: blue;
    min-height: 500px;
}

div {
    background-color: blue;
    color: black;
}

div span {
    color: white;
}

p {
    color: black;
    font-variant: small-caps;
    letter-spacing: 6px;
    word-spacing: 50px;
    text-indent: 330px;
    text-shadow: 4px 6px 6px gray;
}

p::first-letter {
    font-size: 40px;
    color: blue;
}

.poczatek {
    color: red;
    text-transform: uppercase;
}

.koniec {
    color: pink;
    text-transform: uppercase;
}

div .koniec {
    color: white;
}

p[type] {
    color: red;
}

p[type="b"] {
    color: yellow;
}
```

## Pracownie

index.html

```html
<!doctype html>
<html lang="pl">
<head>
  <meta charset="utf-8">
  <!-- Dzięki temu szerokość układu na telefonie odpowiada szerokości jego ekranu. -->
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>Dostępność pracowni komputerowych</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>
  <header>
    <h1>Dostępność pracowni</h1>
    <p>Stan na godz. 10.00</p>
  </header>

  <!-- Element pracownie odpowiada za układ kart. Każdy article opisuje jedną salę. -->
  <main class="pracownie">
    <article class="karta">
      <h2>Sala B12</h2>
      <p>Programowanie</p>
      <p class="stanowiska">Liczba stanowisk: 18</p>
      <p class="status">Wolna</p>
    </article>

    <!-- Dwie klasy oddzielone spacją: wspólna dla kart i dodatkowa dla zajętej sali. -->
    <article class="karta zajeta">
      <h2>Sala B14</h2>
      <p>Grafika komputerowa</p>
      <p class="stanowiska">Liczba stanowisk: 12</p>
      <p class="status">Trwają zajęcia</p>
    </article>

    <article class="karta">
      <h2>Sala C03</h2>
      <p>Sieci komputerowe</p>
      <p class="stanowiska">Liczba stanowisk: 16</p>
      <p class="status">Wolna</p>
    </article>
  </main>
</body>
</html>
```

style.css

```css
body {
  margin: 0;
  font-family: Arial, sans-serif;
  line-height: 1.4;
  color: #1e3049;
  background-color: #eef2f6;
}

header {
  padding: 24px 4%;
  color: white;
  background-color: #203759;
}

h1 {
  margin: 0;
  font-size: 28px;
}

header p {
  margin: 10px 0 0;
  color: #dde8f5;
}

/* Podstawowy układ: jedna kolumna. Właściwość gap określa odstęp między kartami. */
.pracownie {
  display: grid;
  grid-template-columns: 1fr;
  gap: 14px;
  padding: 24px 4%;
}

/* Klasa karta określa wspólny wygląd wszystkich trzech sal. */
.karta {
  padding: 16px;
  background-color: white;
  border: 1px solid #c2cbd4;
  border-left: 5px solid #21634f;
}

.karta h2 {
  margin: 0 0 8px;
  font-size: 24px;
}

.karta p {
  margin: 4px 0 0;
}

.stanowiska {
  color: #405067;
}

.karta .status {
  margin-top: 12px;
  font-weight: bold;
  color: #21634f;
}

/* Karta z dodatkową klasą zajeta zachowuje wspólny układ, ale zmienia kolory. */
.zajeta {
  background-color: #fff3e7;
  border-left-color: #a24c21;
}

.zajeta .status {
  color: #a24c21;
}

/* Od 700 px te same trzy karty zajmują trzy równe kolumny. */
@media (min-width: 700px) {
  .pracownie {
    grid-template-columns: repeat(3, 1fr);
  }

  h1 {
    font-size: 36px;
  }
}
```

## Szablon responsywny

szablon_responsywny.html

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Moja Strona</title>
    <meta name="description" content="Opis Mojej Strony">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <link rel="stylesheet" href="styles.css"> <!-- Łączenie z plikiem CSS -->
</head>
<body>

    <header>
        <h1>Logo / Nagłówek</h1>
        <nav>
            <ul>
                <li><a href="#">Strona Główna</a></li>
                <li><a href="#">O Nas</a></li>
                <li><a href="#">Usługi</a></li>
                <li><a href="#">Kontakt</a></li>
            </ul>
        </nav>
    </header>

    <main>
        <section>
            <h2>Sekcja 1</h2>
            <p>Tu umieść tekst, obrazy lub inne elementy.</p>
        </section>

        <section>
            <h2>Sekcja 2</h2>
            <p>Inna sekcja na stronie.</p>
        </section>
    </main>

    <footer>
        <p>&copy; 2023 Szablon strony resposywnej.</p>
    </footer>

</body>
</html>
```

styles.css

```css
/* Resetowanie domyślnych styli */
body, h1, h2, h3, h4, h5, h6, p, ul {
    margin: 0;
    padding: 0;
}

/* Podstawowe style dla całej strony */
body {
    font-family: Arial, sans-serif;
    line-height: 1.6;
}

header {
    background-color: #333;
    color: #fff;
    padding: 20px;
}

header h1 {
    margin: 0;
}

nav ul {
    list-style-type: none;
}

nav ul li {
    display: inline;
    margin-right: 20px;
}

nav ul li a {
    color: #fff;
    text-decoration: none;
}

main {
    padding: 20px;
}

section {
    margin-bottom: 20px;
}

footer {
    background-color: #333;
    color: #fff;
    text-align: center;
    padding: 10px;
}
```
