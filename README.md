<div align="center">

# 🎄 Новый год в терминале

**Зимняя ночь прямо в окне терминала: снег, ёлка с гирляндой, домик с огоньком в окне и салют по пробелу. Внизу тикает отсчёт до Нового года.**

![Python 3](https://img.shields.io/badge/Python-3-3776AB?style=flat-square&logo=python&logoColor=white)
![macOS](https://img.shields.io/badge/macOS-000000?style=flat-square&logo=apple&logoColor=white)
![Windows](https://img.shields.io/badge/Windows-0078D6?style=flat-square&logo=windows&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black)
![No dependencies](https://img.shields.io/badge/зависимости-0-2ea44f?style=flat-square)
![License: MIT](https://img.shields.io/badge/license-MIT-ff4d2e?style=flat-square)

<img src="screenshots/newyear.gif" width="720" alt="Новый год в терминале: ёлка, снег, домик, салют">

[English below](#english)

</div>

---

## Что внутри

- 🎄 **Ёлка** со снегом на лапах и звездой на макушке.
- 💡 **Гирлянда в четырёх режимах:** мигает, бегущий огонь, радуга и тёплый свет.
- 🎆 **Салют.** Нажми пробел, и в небо полетит ракета. Бывают шары, кольца, золотая «ива» и двойные.
- ⏳ **Отсчёт до Нового года** с точностью до секунды. В полночь 1 января салют запускается сам, и весь день небо празднует.
- ❄️ **Снег** трёх уровней: от лёгкого до метели с ветром.
- 🏠 **Домик:** в окне горит тёплый свет, из трубы идёт дым.
- 🌙 Луна, мерцающие звёзды, ели на холмах и год, который светится в небе.
- 📦 **Один файл, ноль библиотек.** Нужен только Python 3.

<p>
<img src="screenshots/party.png" width="49%" alt="Салют над ёлкой">
<img src="screenshots/rainbow.png" width="49%" alt="Гирлянда в режиме радуги">
</p>

---

## Запуск

### macOS / Linux

```bash
curl -LO https://raw.githubusercontent.com/donki-dev/new-year-terminal/main/newyear.py
python3 newyear.py
```

### Windows

1. Поставь Python 3 с [python.org](https://www.python.org/downloads/) (отметь «Add to PATH»).
2. Скачай [`newyear.py`](newyear.py) и открой **Windows Terminal** в этой папке.
3. Запусти:

```powershell
py newyear.py
```

> Версия для Windows новая. Если что-то работает не так, открой [issue](https://github.com/donki-dev/new-year-terminal/issues).

> 💡 Разверни окно на весь экран: чем больше окно, тем больше картинка.
> Хочешь праздник прямо сейчас — запусти `python3 newyear.py --party`.
> Если цвета выглядят странно, добавь флаг `--256`.

---

## Управление

| Клавиша | Действие |
|---|---|
| `пробел` | запустить салют |
| `g` | сменить режим гирлянды |
| `s` | сила снегопада |
| `q` / `Esc` | выход |

---

## Как это сделано

Каждый символ терминала — это `▀` (верхняя половина блока). Цвет текста красит верхний пиксель, цвет фона — нижний, и один символ превращается в два пикселя.

Каждый кадр программа заново рисует небо, луну, холмы, домик, ёлку, снежинки и искры салюта в буфер пикселей. Искры летят по физике: разлетаются, тормозят о воздух и падают под гравитацией. Время до Нового года берётся из часов компьютера.

---

<a name="english"></a>

## English

**A cozy New Year's night in your terminal.** Snow falls, the Christmas tree garland blinks in four modes, a cabin window glows and smoke rises from the chimney. Press **space** to launch fireworks. A live countdown to New Year runs at the bottom, and at midnight on January 1st the fireworks start on their own.

Single file, zero dependencies, works on macOS, Linux and Windows.

```bash
python3 newyear.py       # Windows: py newyear.py
```

Keys: `space` fireworks · `g` garland mode · `s` snow strength · `q` quit.
Flags: `--party` fireworks show right now · `--256` for terminals without true colour.

---

<div align="center">

Сделал **[donki](https://donki-dev.github.io/donki/)** · Telegram [@donki_dev](https://t.me/donki_dev) · лицензия [MIT](LICENSE)

С наступающим! Понравилось — поставь ⭐

</div>
