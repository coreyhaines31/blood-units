# blood-units

Blood library and CLI that converts and formats length, mass, volume, temperature, and data sizes.

`blood-units` converts a value between units of the same dimension using exact fractions, so 1 mi is exactly 1.609344 km and 98.6 °F is exactly 37 °C. It accepts common names and aliases, refuses to mix dimensions, and formats a value with a chosen number of decimals, optionally picking a readable unit (1536 MiB shows as 1.5 GiB). It is an embeddable library for other Blood code plus a small `units` command. It makes no network calls, needs no account, and collects nothing.

> **Blood is pre-alpha.** [Blood](https://github.com/anomalyco/blood) is Anomaly's systems language and has no compatibility promises before 1.0. Expect this library to change when Blood does.

## Supported units

| Dimension | Units (ids) |
|---|---|
| length | `mm`, `cm`, `m`, `km`, `in`, `ft`, `yd`, `mi`, `nmi` |
| mass | `mg`, `g`, `kg`, `t`, `oz`, `lb`, `st` |
| volume | `ml`, `l`, `m3`, `us-tsp`, `us-tbsp`, `us-fl-oz`, `us-cup`, `us-pt`, `us-qt`, `us-gal`, `imp-fl-oz`, `imp-cup`, `imp-pt`, `imp-qt`, `imp-gal` |
| temperature | `C`, `F`, `K` |
| data | `bit`, `kbit`, `Mbit`, `Gbit`, `Tbit`, `B`, `kB`, `MB`, `GB`, `TB` (powers of 1000), `KiB`, `MiB`, `GiB`, `TiB` (powers of 1024) |

`units list` prints every unit with its symbol, name and exact definition, and `units info <unit>` prints every spelling one unit accepts.

### How spellings match

- Names and aliases ignore case: `km`, `KM`, `kilometers`, `Kilometres` all mean the kilometre. Spaces, underscores and hyphens are interchangeable and dots are ignored, so `us fl oz`, `us_fl_oz` and `US fl. oz.` are the same.
- Data-size symbols keep their case, so bits and bytes stay distinct: `MB` is a megabyte, `Mb` a megabit, `b` a bit and `B` a byte. `mb` is refused as ambiguous. Names such as `megabytes` and `megabits` still ignore case.
- Bare `gal`, `qt`, `pt`, `cup` and `fl oz` are refused because US customary and imperial units differ. Write `us-gal` or `imp-gal`, and so on. `tsp` and `tbsp` mean the US units.
- Converting between dimensions, such as `kg` to `m`, fails with `DimensionMismatch`.

### Numbers

Values are exact rational numbers (big-integer numerator and denominator, from Blood's `rational` package), never floating point. Every factor is stored as an exact fraction of its dimension's base unit (m, kg, m³, K, bit), and temperatures add an exact offset. A conversion multiplies and divides fractions, so results carry no rounding error until you format them, and a round trip returns the starting value exactly.

Input numbers may be integers (`-40`), decimals (`98.6`, `.5`), scientific notation (`1.5e3`, exponent at most 30) or fractions (`1/3`), up to 64 characters. Spaces, digit separators, `nan` and `inf` are refused with `InvalidNumber`. Formatting rounds halves away from zero.

## Build

Install Blood 0.0.24 and Clang 16 or newer (`blood build` needs Clang), then build from the repository root:

```sh
curl -fsSLO https://raw.githubusercontent.com/anomalyco/blood/v0.0.24/tools/install/install.sh
sh install.sh --version 0.0.24
export PATH="$HOME/.blood/bin:$PATH"

blood pkg fetch
blood check
blood test
blood build units_cli.main -o ./build/units
```

`workspace.blood` pins the toolchain to `0.0.24`, the version this was built and tested with. The workspace has two members: `units/` (the library) and `cli/` (the command).

## CLI

```text
$ ./build/units convert 10 km mi
6.213712 mi
$ ./build/units convert 98.6 F C
37 °C
$ ./build/units convert 1 imp-gal l
4.54609 L
$ ./build/units convert 1 us-gal l
3.785411784 L
$ ./build/units convert 1536 MiB GiB
1.5 GiB
$ ./build/units convert 1536 MiB          # no target: pick a readable unit
1.5 GiB
$ ./build/units convert 1 m ft --decimals 3
3.281 ft
$ ./build/units convert 10 km mi --json
{"value":"10","from":"km","to":"mi","dimension":"length","result":6.213712,"text":"6.213712 mi","exact":"78125/12573"}
$ ./build/units convert 1 kg m
units: cannot convert kg (mass) to m (length)
$ ./build/units list length
length (base unit: m)
  mm        mm         millimetre            1 mm = 0.001 m
  ...
```

- `units convert <value> <from> [<to> | auto]` converts. Without `--decimals`, results round to at most 6 digits with trailing zeros removed; `--decimals N` (0 to 30) prints exactly N digits. With `--json`, `exact` holds the exact result as a decimal, or as a fraction when the decimal repeats.
- `units list [dimension]` and `units info <unit>` describe units; both take `--json`.
- `--help` prints usage and `--version` the version.
- The exit status is 0 on success, 1 for bad input (an invalid number, an unknown or ambiguous unit, or mismatched dimensions) and 2 for a usage error. With `--json`, errors are printed on standard output as `{"error":{"code":"...","message":"..."}}`.

## Library

Add the package to another Blood project, for example from a Git tag or a local checkout:

```blood
Dep { name: "units", source: .Git { url: "https://github.com/coreyhaines31/blood-units.git", branch: "main", path: "units" } }
```

The package also needs `rational` (`Dep { name: "rational", source: .Blood }`) if your code builds or reads the `rational.Rational` values it passes in and gets back.

```blood
// Convert text input and format the result.
let c = units.convert_text("98.6", "F", "C")?          // exactly 37
let shown = units.format_trimmed(c, units.lookup("C")?, 2) // "37 °C"

// Convert an exact value between two spellings.
let km = units.parse_value("10")?
let mi = units.convert(km, "kilometres", "mi")?         // exactly 78125/12573
let text = units.format(mi, units.lookup("mi")?, 3)     // "6.214 mi"

// Pick a readable unit for display.
let mib = units.lookup("MiB")?
units.format_best(units.parse_value("1536")?, mib, 2)   // "1.5 GiB"

// Handle errors.
units.convert_text("1", "kg", "m") catch {
    units.DimensionMismatch { .. } => ...,               // kg is mass, m is length
    _ => ?,
}
```

Main functions (all in namespace `units`):

| Function | What it does |
|---|---|
| `lookup(s) -> Unit` | finds a unit by id, symbol, name or alias; fails `UnknownUnit` or `AmbiguousUnit` |
| `parse_value(s) -> rational.Rational` | parses a number exactly; fails `InvalidNumber` |
| `convert_units(v, from, to)`, `convert(v, "from", "to")`, `convert_text("v", "from", "to")` | convert exactly; fail `DimensionMismatch` (and the lookup and number errors) |
| `format(v, unit, decimals)`, `format_trimmed(v, unit, max_decimals)`, `format_number(v, decimals)` | format with a fixed or maximum number of decimals |
| `best_unit(v, unit)`, `format_best(v, unit, max_decimals)` | pick the largest unit on the same ladder in which the value is at least 1 |
| `all()`, `list(dimension)`, `dimensions()`, `Dimension.parse(s)` | enumerate units and dimensions |

Every error type has a `.message()` with a one-line English description. `Unit.factor()` and `Unit.offset()` return the exact definition: a value `v` in a unit equals `v × factor + offset` in the base unit.

## Limits of v1

- Only the five dimensions and the units above. No speed, area, pressure, energy, time or compound units (such as km/h), and no unit arithmetic.
- No US survey foot or mile, US dry measures, troy or apothecary weights, US short or long tons (a bare `ton` is refused; `t` is the metric tonne), or Rankine.
- `best_unit` walks one ladder: metric, imperial length, avoirdupois, US volume, imperial volume, decimal bytes, binary bytes or bits. It never switches systems, and a plain `B` uses the binary ladder.
- English names only, and numbers use `.` as the decimal point. Formatting does not add digit grouping or localize symbols.
- Blood itself is pre-alpha and needs Linux x86-64-v3, Linux arm64 or macOS 15+ arm64.

## Data source and license

No third-party dataset is bundled. The conversion factors are encoded from standard definitions: SI and its prefixes, the international yard and pound agreement of 1959 (1 yd = 0.9144 m, 1 lb = 0.45359237 kg), US customary volume (1 US gal = 231 in³), imperial volume (1 imp gal = 4.54609 L, UK Weights and Measures Act 1985), the Fahrenheit scale, and the binary prefixes named in IEC 80000-13. No standards text is copied. [NOTICE](NOTICE) lists each definition.

blood-units is MIT licensed ([LICENSE](LICENSE), Copyright (c) 2026 Corey Haines). It depends on Blood's `rational` package (MIT, Copyright (c) 2026 Anomaly), which `blood pkg fetch` downloads at build time.

## Related

[Calculators for Life](https://calculatorsforlife.com) is a collection of free online calculators and cost estimators.

## Other Blood base libraries

- [blood-currency](https://github.com/coreyhaines31/blood-currency): looks up ISO 4217 currencies and their minor units, and rounds and formats an amount for a locale
- [blood-countries](https://github.com/coreyhaines31/blood-countries): normalizes country names and codes to ISO 3166 codes and lists states and provinces
- [blood-language-tags](https://github.com/coreyhaines31/blood-language-tags): parses and canonicalizes BCP 47 language tags and reports the language and script
- [blood-holidays](https://github.com/coreyhaines31/blood-holidays): checks public holidays and business days for a country and adds a number of business days
- [blood-recurrence](https://github.com/coreyhaines31/blood-recurrence): parses an iCalendar RRULE and lists the dates it produces
- [blood-file-types](https://github.com/coreyhaines31/blood-file-types): identifies a file from its leading bytes and extension and returns the MIME type
- [blood-slugs](https://github.com/coreyhaines31/blood-slugs): turns a title into a URL slug, including accents and non-Latin scripts
- [blood-cron](https://github.com/coreyhaines31/blood-cron): parses a cron expression and returns the next run times
- [blood-test-data](https://github.com/coreyhaines31/blood-test-data): generates fake names, emails, addresses, and dates from a seed
