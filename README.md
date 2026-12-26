# zst — transpilator Z#

**Wersja 0.1.0** (numeracja: `Z-Sharp/docs/VERSIONING.md`).

`zst --to <cel> [-o plik] [--no-bundle] [--run] [--check] prog.zsharp [-- argumenty]`

| cel | wynik | wymaga do uruchomienia |
|---|---|---|
| `js` | jeden plik JS (runtime wklejony) | Node >= 16 |
| `php` | jeden plik PHP | PHP >= 8.1 |
| `cpp` | jeden plik C++17 (nagłówkowy runtime) | `c++ -std=c++17 -O2 plik.cpp` |
| `rust` | jeden plik Rust, bez zależności | `rustc -O --edition 2021 plik.rs` |
| `php-src` | starsze tłumaczenie składniowe tokenów | PHP (bez gwarancji semantyki) |

Wszystkie cele (poza `php-src`) przechodzą przez ten sam front: linker modułów (klasy, domknięcia, `import`) → IR.
Cele `js/php/cpp/rust` mają własne runtimes w `runtime/` (`zs_runtime.{js,php,hpp,rs}`) z semantyką zgodną z `zs_rt.c`:
int64 z błędem przepełnienia, napisy bajtowe UTF-8, tablice z kopiowaniem przy zapisie, wyjątki, moduły `Math/System/File/Directory/Process`.
Cele `cpp` i `rust` korzystają ze wspólnego emitera spłaszczającego (`src/flat.zsharp`).

Przykłady: `zst --to js prog.zsharp --run` · `zst --to rust prog.zsharp -o prog.rs && rustc -O --edition 2021 prog.rs`.
Runtime znajdowany jest przez `ZST_HOME/runtime`, `<bin>/../runtime`, `<bin>/../share/z-sharp/zst/runtime`.

Weryfikacja: `tests/run.sh` (konformancja każdego celu) oraz samohosting — `zsc` przetranspilowany przez każdy cel
kompiluje samego siebie do identycznego LLVM IR.
Ograniczenia: `Socket.*` niedostępne w żadnym celu (do C: `zzc`/`zsc`); w js int64 powyżej 2^53 jest reprezentowany przez BigInt (wolniej); kompilacja dużych
programów w rust/cpp jest wolna. Kody wyjścia: 0 ok · 1 błąd · 2 użycie · 3 konstrukcja nieobsługiwana w celu.

Od tej wersji: `extern` w celach cpp, rust (js/php: jawny błąd), `using`, `await`, zagnieżdżone `func`.

**Runtime wlinkowany w binarkę.** Wybór runtime przez wspólne `rtroot.resolve` (Z-Sharp): `ZS_HOME` → `share/z-sharp` obok binarki → kopia wkompilowana w binarkę → `Workspace`; każdy kandydat jest walidowany, więc błędny `ZS_HOME` nie psuje budowy.

**Cel `c` usunięty.** Natywne C zapewniają `zzc` (Z# → C → gcc) i `zsc` (LLVM); `zst` zostaje transpilatorem do języków docelowych (js, php, cpp, rust).
