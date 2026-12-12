# BrainLab: beamer-шаблон для лекций

Шаблон лекционной презентации на `beamer` для курсов и семинаров: формат 4:3,
панель разделов сверху, теоремы и алгоритмы, оформление под площадку
(`venue=fpmi|cu|yargu`). Компилируется `pdflatex` (на Overleaf — компилятор pdfLaTeX по умолчанию).
[Шаблон в Overleaf](https://www.overleaf.com/read/btpqwqvvzvmd#f07248)

> **TeX Live 2026** (минимум 2025). На Overleaf: Menu → Settings → TeX Live version →
> **2026**. Старые версии, особенно 2020 (Legacy), не поддерживаются: часть команд
> стилевика там не определена, и сборка падает или печатает мусор на первой странице.

Для докладов и публичных выступлений (16:9, декор, XeLaTeX) есть отдельный шаблон —
[`Presentation_BrainLab`](../Presentation_BrainLab/README.md).

> **Скилл для Claude:** [`brainlab-lecture-pres`](../skills/brainlab-lecture-pres/SKILL.md)
> ([скачать `.skill`](../skills/brainlab-lecture-pres.skill)) — верстает или
> переоформляет лекцию в этом стилевике из чужого beamer-`.tex` с любой темой,
> PDF или `.pptx` слайдов, конспекта, markdown или просто текста и формул. Как
> установить — в [корневом README](../README.md#скиллы-для-claude).

## Быстрый старт

1. Скопируйте папку `Presentation_Lecture/` целиком.
2. В `main.tex` выберите площадку и язык: `\usepackage[venue=fpmi,lang=ru]{pres}`.
3. Замените `\title`, `\subtitle`, `\author`, `\date`, разбейте лекцию на `\section`
   — из них строится панель навигации.
4. Соберите (два прохода, см. ниже):

   ```bash
   latexmk -pdf main.tex
   ```

> **Нужно минимум два прохода компиляции.** Верхняя панель разделов (`miniframes`) строится
> по файлу `.nav`, при одном проходе она пустая. `latexmk` и Overleaf делают это сами;
> голый `pdflatex` запускайте дважды.

```bash
pdflatex main.tex && pdflatex main.tex
```

## Файлы

| Файл | Что это |
|---|---|
| `main.tex` | Пример презентации, он же точка входа. Отсюда и начинайте |
| `pres.sty` | Оформление: опции, цвета venue, теоремы, алгоритмы, макросы |
| `shortcuts.sty` | Математические сокращения |
| `logos/` | Логотипы в PNG, обычные и квадратные версии |

## Опции пакета

Передаются в `\usepackage[...]{pres}`:

```latex
\usepackage[venue=fpmi,lang=ru,navsymbols=hide]{pres}
```

| Опция | Значения | По умолчанию | Что делает |
|---|---|---|---|
| `venue` | `fpmi`, `cu`, `yargu` | `fpmi` | Логотип и название организации |
| `lang` | `ru`, `en` | `ru` | Названия теорем, алгоритмов, подписей |
| `navsymbols` | `show`, `hide` | `show` | Кнопки навигации внизу справа |
| `braces` | `smart`, `physics` | `smart` | `smart` — «умные» скобки у `\qty`, `\norm`, `\scalar` (см. ниже); `physics` — как в пакете `physics` |
| `plots` | `on`, `off` | `on` | `pgfplots` и `tikz-3dplot`; `off` ускоряет сборку, если графиков нет |
| `braket` | `on`, `off` | `on` | Пакет `braket` (`\bra`, `\ket`, `\braket`, `\set`, `\Set`) поверх `physics` |

Фолбэков нет намеренно: любая другая опция или другое значение — ошибка компиляции с подсказкой,
что допустимо.

## Совместимость

Эта версия не совместима с презентациями под прежний стилевик (v3.1): убраны `venue=innopolis|isp`,
обратная совместимость `\braket`/`\qty`/`\norm` с `physics`, условное объявление
`prop`/`\AlgInput`/`\AlgOutput`, а из `shortcuts.sty` — старые макросы (`\dotprod`, `\set`,
`\cbraces`, `\sbraces`, `\EE`, `\VV`, `\ED`, `\PP`, `\e`, матрицы `\mA`–`\mZ`, векторы `\vc`–`\vz`).
Старую лекцию переводите на новые обозначения или оставляйте с её прежними `.sty`.

## Venue

| `venue` | Организация | Логотипы на титуле |
|---|---|---|
| `fpmi` | Московский физико-технический институт | `logos/fpmi.png` |
| `cu` | Центральный университет | `logos/cu.png` |
| `yargu` | Ярославский государственный университет им. П. Г. Демидова | `logos/yargu.png`, `fpmi.png`, `iii.png`, `brainlab.png` |

Все площадки оформлены одинаково, в палитре курса: плашки под блоками и теоремами,
абрикосовая подложка под названием на титуле, бордовая полоска под верхним колонтитулом
(только на титульном слайде), фон Floral White. Различаются только организация и логотипы.

### Палитра

| Роль | Цвет | Где видно |
|---|---|---|
| `primary` | `#8D4865` Vintage Berry | плашка заголовка слайда, шапки блоков, колонтитул, маркеры списков |
| `secondary` | `#F7C57C` Apricot Cream | панель разделов, подложка названия на титуле, example-блоки |
| `surface` | `#FBEDD6` Papaya Whip | тело блоков и теорем, `tcolorbox` |
| `background` | `#FBF8F1` Floral White | фон слайда, фон легенд pgfplots |
| `accent` | `#8A5A12` | ссылки, `\alert`, alert-блоки |
| `ink` | `#3A2233` | основной текст |

В своих слайдах используйте роли (`\color{primary}`), а не сырые имена палитры
(`berry`, `apricot`): так рисунки следуют за палитрой, если она поменяется.

## Что доступно в документе

**Цвета:** `primary`, `secondary`, `accent`, `surface`, `background`, `ink`, `onPrimary`,
`onSecondary`, а также `statusOk` / `statusBad` для галочек и предупреждений.

**Готовые стили:**

```latex
\begin{tcolorbox}[title=Заголовок] ... \end{tcolorbox}   % стиль presbox применён по умолчанию
\node[presnode] (a) {узел};                              % tikz: узел в цветах venue
\draw[presedge] (a) -- (b);                              % tikz: стрелка
\node[dot] at (0,0) {};                                  % tikz: точка
```

Подключены TikZ-библиотеки `positioning, calc, automata, arrows.meta, intersections,
decorations.markings, patterns, patterns.meta`; при `plots=on` — `pgfplots`
(`compat=1.17`) с библиотекой `fillbetween` и `tikz-3dplot`.

**Логотипы на титуле.** По умолчанию — логотип площадки. Добавить ещё (в преамбуле, после
`\usepackage{pres}`):

```latex
\AddLogo{logos/brainlab.png}
\AddLogo[height=1.1cm]{logos/other.pdf}   % своя высота или width=...
\ClearLogos                               % убрать все, включая логотип площадки
```

Размеры: `\LogoHeight` (0.8cm), `\LogoSep` (1.2em), `\LogoMaxWidth` (0.9\paperwidth — шире ряд
ужимается целиком).

**Теоремы** — без нумерации, названия по опции `lang`:

```latex
\begin{thm} ... \end{thm}      % Теорема / Theorem
\begin{lem} ... \end{lem}      % Лемма / Lemma
\begin{defn} ... \end{defn}    % Определение / Definition
\begin{prop} ... \end{prop}    % Утверждение / Proposition
\begin{proof} ... \end{proof}  % Доказательство / Proof, с квадратиком в конце
```

Длинное доказательство можно разорвать между кадрами: `\proofhead` (или `\proofhead[Набросок]`)
в начале на одном слайде, `\proofqed` в конце на другом.

**Алгоритмы** — подпись без номера, `\Require` / `\Ensure` переведены по `lang`:

```latex
\begin{algorithm}[H]
  \caption{Субградиентный метод}
  \begin{algorithmic}[1]
    \Require шаг $\gamma > 0$        % "Вход:" / "Input:"
    \State $w^{k+1} = w^k - \gamma g^k$
    \Ensure $w^K$                    % "Выход:" / "Output:"
  \end{algorithmic}
\end{algorithm}
```

`\AlgInput{...}` / `\AlgOutput{...}` — то же, что `\Require` / `\Ensure`, но строкой без номера.

**Рисунки и таблицы** — нумерация подписей включена, `\ref` работает:

```latex
\begin{figure}
  \includegraphics[width=0.5\linewidth]{plot.pdf}
  \caption{Подпись}\label{fig:plot}
\end{figure}
См. рис.~\ref{fig:plot}.   % -> "Рис. 1: Подпись"
```

**Макросы:**

```latex
\pdflink{Ссылка}{https://example.com/}  % ссылка с бейджем PDF (в fpmi — бордовым)
\cmark  \xmark                          % зелёная галочка / красный крестик
\oldstuff{текст}  \redstuff{текст}      % мелкие цветные пометки
\blfootnote{сноска без номера}
\Exp  \eqdef  \ve{a}{b}  \<a,b>         % E, "=" с def, скалярное произведение
```

## Сокращения из `shortcuts.sty`

Множества `\R \N \Z \Q \Ss \Rd`, каллиграфические `\cA`–`\cZ`, `\eps` = `\varepsilon`.

```latex
\scalar{a, b}           % <a, b>
\norm{x} \abs{x}        % из physics, со «умными» скобками
\Exp  \expect{X}  \expect_{\xi}{X | Y}   % E, E[X], условное E_xi[X | Y]
\prob(A)  \ind  \variance               % P, индикатор I, дисперсия D
\f^2_i(x)               % f^2_i(x) с масштабируемыми скобками; также \g и \h
\trans(A)  \trans*(A)   % (A)^T и A^T
\map{f}{X}{Y}  \hence  \nas  \such  \sumione{n}  \bslash
\argmin \argmax \softmax \dom \conv \dist \diam \Var \sign \diag
\MSE \MAE \KL \Cov \Corr \Bias \IG \acc \errrate \logloss \median \mean
\Bernoulli \Laplace  _{\MLE}  _{\MAP}
```

`\f`, `\g`, `\h` занимают короткие имена. Если подключите пакет, который их использует,
переименуйте вызовы `\newfuncmacro` в `shortcuts.sty`.

**Умные скобки** (`braces=smart`): `\qty(...)`, `\qty[...]`, `\qty{...}`, `\qty|...|`, `\norm{...}`,
`\scalar{...}` измеряют содержимое. Если оно не выше `x^{k+1+f}_f`, ставятся `\bigl`/`\bigr`,
иначе `\left`/`\right`. 

**`braket`** (`braket=on`) переопределяет `\bra`, `\ket`, `\set` и добавляет `\Set`, `\Braket`.
`\set{x | x > 0}` — множество с вертикальной чертой; `\braket{a|b}` — синтаксис пакета `braket`.

## Известные особенности

- **Кириллица требует шрифтов `cm-super` и `lh`.** Без них `pdflatex` сыплет
  `Font T2A/cmss/... not loadable` и выдаёт пустые страницы — текст молча теряется.
  На Overleaf всё уже стоит, локально: `sudo tlmgr install cm-super lh`.
- **Главный язык babel — русский, независимо от опции `lang`.** `lang` меняет только названия
  теорем, алгоритмов и подписей. Для англоязычной презентации переносы будут по русским
  правилам; если это важно, добавьте `\selectlanguage{english}` в начало документа.
- **`amsxtra` намеренно не подключён.** Он переопределяет `\nobreakspace` как
  `\unskip\nobreak\ \ignorespaces`, и `\unskip` съедает пробел перед `~` — заметно на `\pdflink`.
- **`pstricks` закомментирован** в списке пакетов: он несовместим с `pdflatex`. Если нужен,
  раскомментируйте и собирайте через `latex` + `dvips` или `xelatex`.
- **`svg`** подключён, но `\includesvg` требует `--shell-escape` и установленного inkscape.
- **Подписи алгоритмов без номеров** — это задумано (`\thealgorithm` пустой). Рисунки и таблицы
  при этом нумеруются.
- **`pgfplots` замедляет сборку.** Если в лекции нет графиков — `plots=off`.
