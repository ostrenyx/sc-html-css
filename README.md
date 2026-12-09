# Шпаргалка HTML + CSS: усі 20 уроків

Усе, що ми пройшли, по уроках: шаблон коду, що означає кожна частина, і де помилялися.
CSS (уроки 13–19) розписаний найдетальніше, з перекладом польських формулювань із завдань.

## Зміст

**HTML**
- [1. Каркас сторінки](#1-каркас-сторінки)
- [2. Текст](#2-текст)
- [3. Посилання](#3-посилання)
- [4. Списки](#4-списки)
- [5. Проста таблиця](#5-проста-таблиця)
- [6. Colspan і rowspan](#6-colspan-і-rowspan)
- [7. Таблиця в таблиці](#7-таблиця-в-таблиці)
- [8. Форма і текстові поля](#8-форма-і-текстові-поля)
- [9. Radio і checkbox](#9-radio-і-checkbox)
- [10. Select](#10-select)
- [11. Textarea readonly disabled файл кнопки fieldset](#11-textarea-readonly-disabled-файл-кнопки-fieldset)
- [12. Турнір структура](#12-турнір-структура)

**CSS**
- [13. Підключення CSS і селектори](#13-підключення-css-і-селектори)
- [14. Шрифти й текст](#14-шрифти-й-текст)
- [15. Фон картинка градієнт](#15-фон-картинка-градієнт)
- [16. Margin padding border](#16-margin-padding-border)
- [17. Посилання і списки в CSS](#17-посилання-і-списки-в-css)
- [18. Семантичні теги і viewport](#18-семантичні-теги-і-viewport)
- [19. Grid і media готовий шаблон](#19-grid-і-media-готовий-шаблон)
- [20. Чекліст і всі помилки](#20-чекліст-і-всі-помилки)

---

## 1. Каркас сторінки

У новому файлі `.html` набери `!` і натисни Tab, VS Code вставить усе сам.

```html
<!DOCTYPE html>
<html lang="pl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Nazwa karty</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

</body>
</html>
```

| Рядок | Що робить |
| --- | --- |
| `<!DOCTYPE html>` | «це HTML», завжди перший рядок |
| `<html lang="pl">` | уся сторінка, мова польська |
| `<head>` | службова частина, на сторінці не видно |
| `<meta charset="UTF-8">` | щоб працювали ą ę ł ś |
| `<meta name="viewport" ...>` | щоб телефон не зменшував сторінку |
| `<title>` | текст на вкладці браузера |
| `<link rel="stylesheet" href="style.css">` | підключення CSS |
| `<body>` | усе, що видно на сторінці |

- Тег відкривається `<p>` і закривається `</p>` (зі скісною рискою).
- Не закриваються: `<br>`, `<input>`, `<img>`, `<meta>`, `<link>`.
- Закривати у зворотному порядку: `<p><b>tekst</b></p>`, а не `<p><b>tekst</p></b>`.
- Атрибут пишеться у відкривальному тезі: `назва="значення"`, наприклад `href="..."`, `class="..."`.

---

## 2. Текст

```html
<h1>Największy nagłówek</h1>
<h2>Mniejszy nagłówek</h2>
<p>Akapit z <b>pogrubionym</b> i <i>pochylonym</i> słowem.</p>
<p>Pierwsza linia<br>Druga linia</p>
```

| Тег | Що робить |
| --- | --- |
| `p` | абзац: з нового рядка, з проміжком |
| `br` | перенос рядка всередині абзацу, без проміжку; не закривається |
| `b` | жирний (pogrubiony) |
| `i` | курсив (pochylony) |
| `h1`–`h6` | заголовки від найбільшого до найменшого; `h1` один на сторінку |

- `h1` і `h2` **не кладуться** в `p`.
- Браузер ігнорує Enter у коді: для нового рядка потрібен `br` або новий `p`.
- `<br><br>` дає новий рядок плюс порожній рядок.

---

## 3. Посилання

```html
<a href="https://www.ur.edu.pl" target="_blank">Uniwersytet Rzeszowski</a>
<a href="strona2.html">Plik w tym samym folderze</a>
<a href="../index.html">Plik w folderze wyżej</a>
```

- `href` вказує, куди веде посилання. Текст між тегами людина бачить і клікає.
- `target="_blank"` відкриває в новій вкладці.
- `../` означає «вийди з папки на рівень вище».

---

## 4. Списки

```html
<h2>Moje zainteresowania</h2>
<ol>
    <li>Siłownia</li>
    <li>Ulubione produkty
        <ul>
            <li>Kaki</li>
            <li>Mandarynki</li>
        </ul>
    </li>
    <li>Fizjoterapia</li>
</ol>
```

- `ol` нумерований (1. 2. 3.), `ul` з крапками, `li` один пункт.
- В `ol` і `ul` можуть лежати **тільки** `li`. Усе інше кладеться всередину `li`.
- Вкладений список стоїть усередині пункту, а `</li>` закривається **після** `</ul>`.
- Назва списку пишеться як `h2` **над** списком, не всередині `ol`.

---

## 5. Проста таблиця

```html
<table border="1">
    <tr>
        <th>Dzień</th>
        <th>Partia</th>
    </tr>
    <tr>
        <td>Wtorek</td>
        <td>Pośladki</td>
    </tr>
</table>
```

| Тег | Від слова | Що це |
| --- | --- | --- |
| `table` | table | уся таблиця |
| `tr` | table row | рядок, «полиця» для клітинок |
| `td` | table data | звичайна клітинка |
| `th` | table header | клітинка-заголовок: жирна, по центру |

- Текст тільки в `td` або `th`, ніколи прямо в `tr`.
- `td` і `th` тільки всередині `tr`.
- Колонок окремо не пишуть: вони складаються з клітинок у рядку.
- `border="1"` вмикає лінії.

---

## 6. Colspan і rowspan

```html
<table border="1">
    <tr>
        <th colspan="3">Mój plan treningowy</th>
    </tr>
    <tr>
        <td rowspan="2">Poniedziałek</td>
        <td rowspan="2">Plecy</td>
        <td>Wiosłowanie</td>
    </tr>
    <tr>
        <!-- перші 2 місця заброньовані згори, їх НЕ пишемо -->
        <td>Podciąganie</td>
    </tr>
</table>
```

- `colspan` і `rowspan` стоять **тільки** на `td` або `th`, ніколи на `tr`.
- `colspan="N"`: клітинка займає N колонок вшир.
- `rowspan="N"`: клітинка займає N рядків вниз; у наступних рядках це місце пропускаєш.

**Алгоритм для будь-якої складної таблиці:**

1. Порахуй колонки по найдрібнішому рядку (де найбільше клітинок).
2. Пиши рядки зверху вниз, кожен рядок = один `tr`.
3. У рядку йди зліва направо й пиши клітинку, яка **починається** в цьому рядку.
4. Широка клітинка отримує `colspan` (під скількома колонками стоїть), висока `rowspan` (на скільки рядків спускається).
5. Місця, заброньовані `rowspan` згори, пропускай.
6. Перевірка: у кожному рядку сума колонок однакова.

Приклад Wzór 4, 6 колонок:

```html
<table border="1">
    <tr><th colspan="6">PROJEKT ZESPOŁOWY — HARMONOGRAM</th></tr>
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

---

## 7. Таблиця в таблиці

```html
<tr>
    <td>Laptop X</td>
    <td>
        <table border="1">
            <tr><td>Procesor</td><td>Core i5</td></tr>
            <tr><td>RAM</td><td>16 GB</td></tr>
        </table>
    </td>
</tr>
```

Нова таблиця пишеться **всередині** `td`. Для великої таблиці вона просто вміст однієї клітинки.

---

## 8. Форма і текстові поля

```html
<form action="#" method="post" enctype="multipart/form-data">
    <label for="imie">Imię:</label>
    <input type="text" id="imie" name="imie">
</form>
```

| Частина | Значення |
| --- | --- |
| `action="#"` | куди відправити; `#` = нікуди (для вправи) |
| `method="post"` | дані йдуть приховано; `get` дописує їх до адреси |
| `enctype="multipart/form-data"` | обов'язково, якщо у формі є файл |
| `label for="x"` | підпис; `for` = `id` поля, буква в букву |
| `id` | для зв'язку з label і для CSS |
| `name` | під цією назвою дані йдуть на сервер |

- Клік по тексту `label` ставить курсор у поле або галочку. Звичайний `<p>` цього не робить.
- `id`, `name`, `for` без пробілів і польських літер (`haslo`, не `hasło`). У тексті label польські літери можна.

| `type=` | Поле |
| --- | --- |
| `text` | текст |
| `email` | e-mail, браузер перевіряє «@» |
| `password` | пароль, крапки замість літер |
| `tel` | телефон |
| `url` | адреса сайту |
| `number` | число |
| `date` | календар |

| Атрибут | Що робить |
| --- | --- |
| `value="..."` | текст уже стоїть у полі (domyślna wartość) |
| `maxlength="15"` | не більше 15 символів |
| `placeholder="..."` | сіра підказка, зникає при писанні |
| `required` | обов'язкове поле (*) |
| `size="30"` | ширина поля в символах |

---

## 9. Radio і checkbox

```html
<!-- RADIO: однаковий name = одна група, вибір одного -->
<input type="radio" id="zawodnik" name="udzial" value="zawodnik" checked>
<label for="zawodnik">Zawodnik</label>
<input type="radio" id="widz" name="udzial" value="widz">
<label for="widz">Widz</label>

<!-- CHECKBOX: можна кілька -->
<input type="checkbox" id="warsztaty" name="aktywnosci" value="warsztaty" checked>
<label for="warsztaty">Warsztaty</label>
<input type="checkbox" id="spotkanie" name="aktywnosci" value="spotkanie" disabled>
<label for="spotkanie">Spotkanie — brak miejsc</label>
```

- Radio: **однаковий `name`** у всій групі, **різні `id`**, різні `value`. Різні `name` = можна вибрати всі (помилка).
- `value` йде на сервер, людина бачить текст label.
- `checked` = вибрано одразу (domyślnie zaznaczona). Пишеться словом, без `=`.
- `disabled` на checkbox = не можна вибрати («brak miejsc»).

---

## 10. Select

```html
<label for="gra">Gra:</label>
<select id="gra" name="gra">
    <optgroup label="Gry zespołowe">
        <option value="cs2">Counter-Strike 2</option>
        <option value="lol" selected>League of Legends</option>
    </optgroup>
    <optgroup label="Gry indywidualne">
        <option value="szachy">Szachy</option>
    </optgroup>
</select>

<label for="termin">Termin:</label>
<select id="termin" name="termin" size="3">
    <option value="pt">Piątek 15:00</option>
    <option value="sb">Sobota 10:00</option>
    <option value="nd">Niedziela 10:00</option>
</select>
```

- `optgroup label="..."` = жирний підпис групи, вибрати його не можна.
- Без `size` список випадний, з `size="3"` розгорнутий (видно 3 рядки).
- `multiple` = можна вибрати кілька (з Ctrl).
- **`selected` для `option`, `checked` для radio і checkbox.** Плутати не можна.

---

## 11. Textarea readonly disabled файл кнопки fieldset

```html
<fieldset>
    <legend>6. Informacje dodatkowe</legend>

    <label for="opis">Opis:</label><br>
    <textarea id="opis" name="opis" rows="6" cols="50"></textarea>

    <label for="wydarzenie">Wydarzenie:</label>
    <input type="text" id="wydarzenie" name="wydarzenie" value="LEVEL UP" readonly>

    <label for="stanowisko">Numer stanowiska:</label>
    <input type="text" id="stanowisko" name="stanowisko" value="Przydziela organizator" disabled>

    <label for="awatar">Awatar (JPEG lub GIF):</label>
    <input type="file" id="awatar" name="awatar" accept="image/jpeg, image/gif">

    <input type="submit" value="Wyślij">
    <input type="reset" value="Wyczyść">
</fieldset>
```

| | `readonly` | `disabled` |
| --- | --- | --- |
| Вигляд | як звичайне поле | сіре |
| Змінити | ні | ні |
| Клікнути, виділити | так | ні |
| **Відправляється** | **так** | **ні** |

- `fieldset` малює рамку, `legend` ставить назву на рамку. `<legend align="right">` = назва справа.
- `textarea` закривається. Початковий текст пишеться між тегами: перший рядок одразу після `>`, наступні без відступу. `rows` = висота в рядках, `cols` = ширина в символах.
- `accept` через скісну риску: `image/jpeg`, не `image.jpeg`; `gif`, не `gift`.
- `reset` повертає **початковий** стан (`value`, `checked`, `selected`), а не чистить усе.
- `value` кнопки = напис на ній.

---

## 12. Турнір структура

| `legend` | Вміст |
| --- | --- |
| 1. Dane uczestnika | imię i nazwisko, e-mail, pseudonim з `maxlength="15"`, uczelnia з `value="Uniwersytet Rzeszowski"` |
| 2. Wybór rozgrywek | `select` з 2 `optgroup`, щонайменше 6 ігор |
| 3. Forma udziału | radio Zawodnik (`checked`), Rezerwowy, Widz, один `name` |
| 4. Dodatkowe aktywności | checkbox: Warsztaty (`checked`), Konkurs, Testowanie, Spotkanie (`disabled`, «brak miejsc») |
| 5. Informacje organizacyjne | `select` з `size="3"`, Wydarzenie `readonly`, Numer stanowiska `disabled` |
| 6. Informacje dodatkowe | `textarea` з `rows="6" cols="50"`, файл з `accept` |
| 7. Regulamin i zgłoszenie | `textarea readonly` з правилами, checkbox «Akceptuję», submit, reset |

У `form`: `action="#" method="post" enctype="multipart/form-data"`. Над формою `h1` з назвою турніру.

---

## 13. Підключення CSS і селектори

HTML каже, **що** є на сторінці, CSS каже, **як** воно виглядає. Кожне CSS-завдання: спочатку **що змінити** (селектор), потім **як** (властивості).

### Як підключити

| Спосіб | Код | Коли |
| --- | --- | --- |
| **Окремий файл** (головний) | у `head`: `<link rel="stylesheet" href="style.css">` | у всіх завданнях з «arkusz stylów», «plik style.css» |
| Тег style | у `head`: `<style> p { color: red; } </style>` | швидко, все в одному файлі |
| Атрибут style | `<p style="color: red;">` | один елемент; найсильніший, але не радять |

- У файлі `.css` **немає жодних тегів**, тільки правила.
- Назва в `href` = назва файлу, буква в букву: `style.css` ≠ `styles.css` ≠ `style1.css`.
- Обидва файли в одній папці. Зберігати **обидва** (Ctrl+S). Відкривати в браузері `.html`.
- Сторінка без стилів (чорний Times на білому) = перевір `href` і чи збережений CSS.

### Будова правила

```css
selektor {
    właściwość: wartość;
    właściwość: wartość;
}
/* komentarz */
```

- Після властивості `:`, після значення `;`.
- Пропущена `;` або `}` ламає наступне правило.
- Число й одиниця разом: `20px`, не `20 px`.

### Селектори

| Селектор | У HTML | Кого вибирає |
| --- | --- | --- |
| `p` | `<p>` | усі абзаци |
| `.karta` | `class="karta"` (без крапки) | усі елементи з цим класом |
| `#tytul` | `id="tytul"` (без решітки) | один елемент з цим id |
| `h1, h2` | — | і h1, і h2 (кома = «і») |
| `.karta h2` | `h2` всередині `.karta` | лише `h2`, що лежать **всередині** картки (пробіл = «всередині») |
| `.karta.zajeta` | `class="karta zajeta"` | елемент з **обома** класами (без пробілу) |
| `a.maly` | `<a class="maly">` | посилання з класом maly |
| `p[type]` | `<p type="...">` | абзаци з атрибутом type |
| `p[type="b"]` | `<p type="b">` | абзаци з type="b" |
| `a:hover` | — | посилання під мишкою |
| `p::first-letter` | — | перша літера абзацу |
| `*` | — | усі елементи |

Як підібрати селектор:

1. Усе одного виду (усі абзаци, усі клітинки) → тег: `p`, `td`.
2. Кілька конкретних (усі картки, другий абзац) → дай у HTML `class="..."`, у CSS `.klasa`.
3. Один унікальний → `id="..."` і `#id`.
4. Щось усередині чогось → `.karta h2`, `.dom td`. Спершу перевір у HTML, що елемент справді лежить усередині.

### Хто перемагає

1. `style="..."` в HTML.
2. `#id`.
3. `.klasa`, `[атрибут]`, `:hover`.
4. Тег: `p`, `td`.
5. При рівній силі перемагає те, що **нижче** у файлі.

```css
p      { color: navy; }   /* усі абзаци сині */
.wazne { color: red; }    /* class="wazne" червоні: клас сильніший */
#tytul { color: green; }  /* id ще сильніший */
```

### Успадкування

Шрифт і колір з `body` переходять на весь текст. Загальне пишемо в `body`, окремим елементам міняємо лише відмінне. Рамки, фон і відступи **не** успадковуються.

### div і span

| | `div` | `span` |
| --- | --- | --- |
| Тип | блоковий: на всю ширину, з нового рядка | рядковий: всередині тексту |
| Навіщо | згрупувати кілька елементів (картка) | виділити кілька слів |
| Приклад | `<div class="karta">...</div>` | `<p>Dziś <span class="rozowy">pośladki</span></p>` |

Самі по собі нічого не показують, вигляд дає CSS через клас.

---

## 14. Шрифти й текст

| У завданні | CSS | Значення |
| --- | --- | --- |
| czcionka, krój pisma | `font-family` | `Verdana`, `Arial`, `"Times New Roman"` (кілька слів = лапки) |
| rozmiar | `font-size` | `12px`, `20pt`, `1.5em` |
| kolor | `color` | `red`, `navy`, `#333` |
| pogrubienie | `font-weight` | `bold` / `normal` |
| kursywa, pochylony | `font-style` | `italic` / `normal` |
| kapitaliki | `font-variant` | `small-caps` |
| wielkie / małe litery | `text-transform` | `uppercase` / `lowercase` / `capitalize` |
| podkreślenie / brak podkreślenia | `text-decoration` | `underline` / `none` |
| wyrównanie | `text-align` | `left` / `center` / `right` / `justify` |
| wcięcie pierwszego wiersza | `text-indent` | `30px` |
| odstęp między literami | `letter-spacing` | `5px` |
| odstęp między słowami | `word-spacing` | `20px` |
| interlinia | `line-height` | `1.6` |
| cień tekstu | `text-shadow` | `2px 2px 4px gray` |

| Польською | CSS |
| --- | --- |
| czerwony | `red` |
| niebieski | `blue` |
| granatowy | `navy` |
| zielony | `green` |
| żółty | `yellow` |
| czarny / biały | `black` / `white` |
| szary | `gray` |
| różowy | `pink`, `hotpink` |
| pomarańczowy | `orange` |
| fioletowy | `purple` |

```css
body {
    font-family: Verdana;
    font-size: 12px;
    color: navy;
}

h1 {
    text-align: center;
    text-transform: uppercase;
    letter-spacing: 5px;
    text-shadow: 2px 2px 4px gray;
}

.pierwszy {
    font-family: Arial;
    font-size: 20px;
    color: black;
}

.drugi {
    font-family: "Times New Roman";
    font-size: 200px;
}

p::first-letter {
    font-size: 40px;
    color: blue;
}

.rozowy {
    color: hotpink;
    font-weight: bold;
}
```

- `text-shadow: 2px 2px 4px gray` = вправо, вниз, розмиття, колір.
- `text-indent` зсуває лише **перший** рядок.
- Якщо `body` синій, а один абзац має бути чорним, дай йому клас з `color: black`.

---

## 15. Фон картинка градієнт

| У завданні | CSS | Значення |
| --- | --- | --- |
| tło, kolor tła | `background-color` | `pink`, `#fde4ec` |
| tło: obrazek | `background-image` | `url("tlo.jpg")` |
| bez powtarzania | `background-repeat` | `no-repeat` |
| na środku | `background-position` | `center` |
| zablokowany | `background-attachment` | `fixed` |
| na cały ekran | `background-size` | `cover` |
| gradient | `background` | `linear-gradient(...)` |

```css
body {
    background-image: url("tlo.jpg");
    background-repeat: no-repeat;
    background-position: center;
    background-attachment: fixed;
}
```

- `tlo.jpg` лежить **у тій самій папці**. `.jpg` ≠ `.png`.
- Без `no-repeat` картинка повторюється плиткою.
- `fixed` = гортаєш сторінку, картинка стоїть.

```css
/* зверху вниз (кнопки formularze_zadanie_1) */
background: linear-gradient(white, black);

/* зліва направо */
background: linear-gradient(to right, pink, hotpink);

/* під кутом */
background: linear-gradient(45deg, pink, purple);

/* круглий: біла пляма 25% зліва, 70% зверху */
background: radial-gradient(circle at 25% 70%, white, gray);
```

- Для градієнта `background`, **не** `background-color`.
- Темний фон = світлий `color` тексту, і навпаки.

---

## 16. Margin padding border

```text
+-------- margin (зовнішній, від сусідів) --------+
|  +--------- border (рамка) ---------------+     |
|  |  +--- padding (внутрішній) ---+        |     |
|  |  |          текст              |        |     |
|  |  +----------------------------+        |     |
|  +----------------------------------------+     |
+-------------------------------------------------+
```

| У завданні | CSS | Приклад |
| --- | --- | --- |
| oddalony od lewego / górnego marginesu | `margin-left`, `margin-top` | `margin-left: 10px;` |
| odstęp między elementami | `margin` | `margin: 20px;` |
| tekst nie przylega do krawędzi | `padding` | `padding: 15px;` |
| obramowanie | `border` | `border: 2px solid black;` |
| lewe obramowanie | `border-left` | `border-left: 5px solid green;` |
| kolor lewego obramowania | `border-left-color` | `border-left-color: orange;` |
| zaokrąglone rogi | `border-radius` | `border-radius: 10px;` |
| szerokość / wysokość | `width` / `height` | `width: 80px;` |
| cień ramki | `box-shadow` | `box-shadow: 0 2px 6px gray;` |

`border: 4px dashed black;` = товщина, тип, колір.

| Тип | Вигляд |
| --- | --- |
| `solid` | суцільна |
| `dashed` | пунктир рисками |
| `dotted` | крапки |
| `double` | подвійна |
| `none` | без рамки |

| Запис | Значення |
| --- | --- |
| `padding: 10px;` | з усіх 4 боків |
| `padding: 10px 20px;` | верх і низ 10, ліво і право 20 |
| `margin: 0 0 5px 0;` | верх, право, низ, ліво (за годинниковою) |
| `margin: auto;` | по центру |

```css
body {
    margin: 0;
}

.karta {
    background-color: white;
    border: 1px solid #c2cbd4;
    border-left: 5px solid green;
    padding: 16px;
}

.karta h2 {
    margin: 0 0 8px 0;
}

.zajeta {
    background-color: #fff3e7;
    border-left-color: #a24c21;
}

table {
    border-collapse: collapse;
}

td, th {
    border: 1px solid black;
    padding: 6px;
}

.okno {
    margin: auto;
}
```

- `border-left` пишеться **після** `border`, щоб перебити ліву сторону.
- `border-collapse: collapse` склеює подвійні рамки таблиці.
- `padding` = місце **всередині** рамки (фон росте), `margin` = відстань **від сусідів**.

---

## 17. Посилання і списки в CSS

| У завданні | CSS | Коли діє |
| --- | --- | --- |
| przed najechaniem | `a:link` | ще не клікали |
| po najechaniu, link kliknięty | `a:visited` | вже відкривали |
| w trakcie najechania | `a:hover` | мишка над посиланням |
| podczas kliknięcia | `a:active` | у момент натискання |

```css
a:link    { color: navy; }
a:visited { color: gray; text-decoration: none; }
a:hover   { color: hotpink; text-decoration: none; }
a:active  { color: red; }
```

- Порядок завжди **L-V-H-A**: `:link`, `:visited`, `:hover`, `:active`.
- `text-decoration: none` = brak podkreślenia.
- У `:visited` браузер застосовує лише колір (захист приватності).

```html
<a href="https://www.google.com" class="link1">Link pierwszy</a>
<a href="https://www.wikipedia.org" class="link2">Link drugi</a>
```

```css
.link1:link    { font-family: Verdana; font-size: 20px; color: red; }
.link1:visited { font-family: Verdana; font-size: 20px; color: gray; text-decoration: none; }
.link1:hover   { font-family: Verdana; font-size: 100px; color: blue; }

.link2:link    { font-family: Verdana; font-size: 100px; color: blue; }
.link2:visited { font-family: Verdana; font-size: 20px; color: gray; text-decoration: none; }
.link2:hover   { font-family: Arial; font-size: 20px; color: green; }
```

`:hover` працює на будь-якому елементі: `.karta:hover { background-color: #ffe0ec; }`.

```css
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
```

| `list-style-type` | Значок |
| --- | --- |
| `disc` | заповнена крапка |
| `circle` | кружечок |
| `square` | квадратик |
| `decimal` | 1, 2, 3 |
| `lower-alpha` / `upper-roman` | a, b, c / I, II, III |
| `none` | без значків |

```css
nav ul      { list-style-type: none; }
nav ul li   { display: inline; margin-right: 20px; }
nav ul li a { color: white; text-decoration: none; }
```

`display: inline` ставить пункти в один рядок.

---

## 18. Семантичні теги і viewport

| Тег | Що це | Старий аналог |
| --- | --- | --- |
| `header` | шапка | `div id="NAGLOWEK"` |
| `nav` | меню | `div id="MENU"` |
| `main` | головний вміст (один на сторінку) | `div id="TRESC"` |
| `section` | тематичний розділ | — |
| `article` | самостійний шматок, картка | — |
| `aside` | додаткова інформація збоку | `div id="INFORMACJE"` |
| `footer` | низ: автор, © | `div id="STOPKA"` |

Навіщо: код зрозуміліший людині, пошуковикам і програмам для незрячих.

```html
<meta name="viewport" content="width=device-width, initial-scale=1">
```

Без нього телефон показує сторінку зменшеною, і `@media` не працює як треба.

**Теорія RWD з лекції:**

- RWD = одна сторінка сама підлаштовується під ширину екрана. Автор поняття: Ethan Marcotte.
- 3 техніки: CSS3 Media Queries, еластичні розміри (`%`, `em`), JavaScript (Modernizr).
- Breakpoints = ширини, на яких змінюється розкладка (480, 700, 1024px).
- Плюси: одна версія й одна адреса для всіх пристроїв, гнучкість. Google рекомендує RWD.
- Мінуси: більше даних на телефоні, старі браузери без CSS3, довге тестування.

---

## 19. Grid і media готовий шаблон

Перевірено: при 375 і 699px картки одна під одною, з 700px три в рядок.

**index.html**

```html
<!DOCTYPE html>
<html lang="pl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>Trener – dostępność sal</title>
    <link rel="stylesheet" href="style.css">
</head>
<body>

    <header>
        <h1>Trener</h1>
        <p>Dostępność sal treningowych</p>
    </header>

    <main class="sale">
        <article class="karta">
            <h2>Cardio</h2>
            <p>Bieżnie, rowery</p>
            <p class="status">Wolna</p>
        </article>
        <article class="karta">
            <h2>Wolne ciężary</h2>
            <p>Sztangi, hantle</p>
            <p class="status">Wolna</p>
        </article>
        <article class="karta zajeta">
            <h2>Strefa Glute</h2>
            <p>Hip thrust, odwodzenie</p>
            <p class="status">Trwają zajęcia</p>
        </article>
    </main>

    <footer>
        <p>&copy; 2026 Trener</p>
    </footer>

</body>
</html>
```

**style.css**

```css
body {
    margin: 0;
    font-family: Arial, sans-serif;
    background-color: #fde4ec;
    color: #4a2b3a;
}

header {
    background-color: #c2185b;
    color: white;
    padding: 20px;
}

header h1 {
    margin: 0;
}

/* ТЕЛЕФОН: 1 колонка */
.sale {
    display: grid;
    grid-template-columns: 1fr;
    gap: 15px;
    padding: 20px;
}

.karta {
    background-color: white;
    border: 1px solid #f4b6c9;
    border-left: 6px solid hotpink;
    border-radius: 8px;
    padding: 15px;
}

.karta h2 { margin: 0 0 8px 0; }
.karta p  { margin: 4px 0; }

.status {
    font-weight: bold;
    color: green;
}

.zajeta {
    background-color: #fff1e6;
    border-left-color: #c0581a;
}

.zajeta .status {
    color: #c0581a;
}

footer {
    text-align: center;
    padding: 10px;
}

/* КОМП'ЮТЕР: від 700px 3 колонки. @media завжди в кінці файлу */
@media (min-width: 700px) {
    .sale {
        grid-template-columns: repeat(3, 1fr);
    }
}
```

| Властивість | Значення |
| --- | --- |
| `display: grid` | робить елемент сіткою; ставиться на **контейнер** (`.sale`, `.pracownie`), не на картки |
| `grid-template-columns: 1fr` | одна колонка на всю ширину |
| `grid-template-columns: repeat(3, 1fr)` | 3 однакові колонки |
| `grid-template-columns: 200px 1fr` | вузька 200px + широка на решту |
| `fr` | частка вільного місця: `1fr 2fr` = друга вдвічі ширша |
| `gap: 15px` | проміжок між клітинками (równe odstępy) |
| `grid-column: 1 / 3` | займає 2 колонки, як `colspan` |
| `grid-column: span 2` | те саме коротше |

| Запис | Коли діє |
| --- | --- |
| `@media (min-width: 700px)` | 700px і ширше (комп'ютер) |
| `@media (max-width: 600px)` | 600px і вужче (телефон) |
| `@media (min-width: 480px) and (max-width: 1024px)` | обидві умови разом |
| `@media (max-width: 480px), (min-width: 1200px)` | кома = «або» |
| `@media (orientation: landscape)` | телефон горизонтально |

- Mobile first: спочатку стилі для телефона, у `@media (min-width: ...)` зміни для великого екрана.
- `@media` у **кінці** CSS.
- У `@media` повторюєш селектор: `@media (...) { .sale { ... } }`. Фігурних дужок дві пари.

Три розміри:

```css
.sale { display: grid; grid-template-columns: 1fr; gap: 15px; }

@media (min-width: 600px) {
    .sale { grid-template-columns: repeat(2, 1fr); }
}

@media (min-width: 1000px) {
    .sale { grid-template-columns: repeat(3, 1fr); }
}
```

Двоколонковий шаблон з лекції:

```css
#top { display: grid; gap: 10px; }

@media (min-width: 800px) {
    #top { grid-template-columns: 200px 1fr; }
    #NAGLOWEK, #STOPKA { grid-column: 1 / 3; }
}
```

**Перевірка:** F12, потім Ctrl+Shift+M, впиши ширину 375, 699, 700. Ще раз Ctrl+Shift+M повертає звичайний вигляд.

---

## 20. Чекліст і всі помилки

### Генеральна репетиція: сторінка Trener з нуля

- [ ] `index.html` і `style.css` в одній папці, CSS через `link`.
- [ ] У `head` є `charset` і `viewport`.
- [ ] `header`: темний фон, світлий текст.
- [ ] `nav` зі списку посилань: без крапок, в один рядок, `:hover`.
- [ ] `main class="sale"` з 6 картками: Rehabilitacja, Wolne ciężary, Maszyny, Cardio, Zajęcia grupowe (`karta zajeta`), Strefa Glute (`karta glute`).
- [ ] Картки: білий фон, рамка, ліва смужка, `padding`, `border-radius`.
- [ ] На телефоні одна колонка, від 700px три (`grid`, `gap`, `@media`).
- [ ] Таблиця з `colspan` і `rowspan`, `border-collapse: collapse`.
- [ ] Форма у `fieldset`: ім'я, e-mail, `select` з `optgroup`, radio, checkbox, `textarea`, submit, reset, усе з `label`.
- [ ] `footer` з `&copy; 2026`.

### Коли щось не працює

1. Ctrl+S у всіх файлах, потім F5.
2. Стилів немає зовсім → `href` не збігається з файлом.
3. Не спрацювало одне правило → одрук у селекторі, забута крапка перед класом, клас не доданий у HTML, пропущена `;` або `}` вище.
4. Правило є, але не діє → сильніше правило (`#id` > `.klasa` > тег) або стоїть нижче.
5. Клік по підпису не працює → `for` ≠ `id` або в поля немає `id`.
6. Таблиця з'їжджає → порахуй колонки в кожному рядку, перевір `rowspan`.

### Усі помилки з наших занять

| Помилка | Правильно |
| --- | --- |
| `<legent>` | `<legend>` |
| `type="test"` | `type="text"` |
| `encrype` | `enctype` |
| `h1` всередині `p` | заголовок окремо |
| назва списку всередині `ol` | `h2` над списком |
| `</li>` до вкладеного `ul` | `</li>` після `</ul>` |
| `<tr colspan="3">` | `<tr><th colspan="3">...</th></tr>` |
| `colspan` для високої клітинки | `rowspan` |
| текст прямо в `head` | `<title>` усередині `head` |
| `for="Uczelnia"` без `id` у поля | `for="uczelnia"` і `id="uczelnia"` |
| `<p>` замість `<label>` | `<label for="...">` |
| різні `name` у radio | однаковий `name` |
| `checked` на `option` | `selected` |
| `selected` на checkbox | `checked` |
| `image.jpeg`, `image/gift` | `image/jpeg`, `image/gif` |
| HTML-теги у файлі `.css` | у `.css` лише правила |
| `href` не збігається з файлом | буква в букву |
| `.karta h1` для h1 поза карткою | `h1` або `#tytul` |
| числа не з умови (10px замість 20px) | читай числа з завдання |

### VS Code: набери і натисни Tab

| Скорочення | Результат |
| --- | --- |
| `!` | увесь каркас |
| `link:css` | `<link rel="stylesheet" href="style.css">` |
| `table>tr*3>td*4` | таблиця 3 на 4 |
| `ul>li*5` | список з 5 пунктів |
| `article.karta` | `<article class="karta"></article>` |
| `input:radio` | `<input type="radio" name="" id="">` |

Go Live (внизу справа) відкриває сторінку з автооновленням. Alt+Shift+F вирівнює відступи. Ctrl+/ коментує рядок.
