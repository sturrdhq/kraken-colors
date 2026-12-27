# kraken-colors

A small library for colors in [Kraken](https://kraken.thesunset.live) programs. It has no dependencies.

```
import "colors"

fn main() {
    let coral = colors.rgb(255, 91, 58)
    print(coral.hex())                 // #ff5b3a
    print(coral.darker(0.4).hex())     // #993723
    print(coral.paint("Hello"))        // in color, in a terminal
}
```

| Function | What it does |
|---|---|
| `colors.rgb(255, 91, 58)` | Makes a color from red, green and blue |
| `color.hex()` | The color as text, such as `#ff5b3a` |
| `color.mix(&other, 0.5)` | A color between two others |
| `color.lighter(0.2)`, `color.darker(0.2)` | More white or more black |
| `color.is_dark()` | Is white text easier to read on it than black text? |
| `color.paint("Hello")` | Text in this color, for a terminal |

Libraries from git need a version of Kraken that isn't released yet. Then this adds it to a project:

```
kraken add github.com/sturrdhq/kraken-colors
```

To see some colors, run `kraken run examples/palette.kr` in this folder.
