# Vize

Responsive Flutter UIs that match your Figma designs: percentage sizing, Figma scaling, breakpoints and adaptive helpers, with no dependencies beyond Flutter.

[![Pub Points](https://img.shields.io/pub/points/vize)](https://pub.dev/packages/vize/score)
[![Build Status](https://github.com/dilo-studios/vize/actions/workflows/flutter_ci.yml/badge.svg)](https://github.com/dilo-studios/vize/actions)
[![pub package](https://img.shields.io/pub/v/vize.svg)](https://pub.dev/packages/vize)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## Install

```yaml
dependencies:
  vize: ^1.0.5
```

## Quick start

Initialize inside `MaterialApp.builder`, so Vize picks up rotation, window resizes and preference changes. `MediaQuery` isn't available above `MaterialApp`.

```dart
import 'package:material_ui/material_ui.dart'; // flutter pub add material_ui
import 'package:vize/vize.dart';

MaterialApp(
  builder: (context, child) {
    Vize.init(context, figmaWidth: 390, figmaHeight: 844);
    return child!;
  },
  home: const HomePage(),
);
```

```dart
Container(
  width: 50.w,   // 50% of screen width, same as w(50)
  height: 30.h,  // 30% of screen height
  padding: 16.pa,
  child: Text('Hello', style: TextStyle(fontSize: 18.ts)),
)
```

Use percentages for layout and Figma values for components.

## API

| Function | Extension | Result |
| --- | --- | --- |
| `w(n)`, `h(n)` | `.w`, `.h` | % of screen width / height |
| `ws(n)`, `hs(n)` | `.ws`, `.hs` | Spacer, % of screen |
| `fw(n)`, `fh(n)` | `.fw`, `.fh` | Figma-scaled width / height |
| `fws(n)`, `fhs(n)` | `.fws`, `.fhs` | Figma-scaled spacer |
| `ts(n)` | `.ts` | Text size (clamped) × `textScalar` |
| `r(n)` | `.r` | Radius (within ±20%) |
| `pa(n)` | `.pa` | Padding, all sides |
| `ps(h:, v:)`, `po(l:, t:, r:, b:)` | | Symmetric / per-side padding |
| `sp([step])` | | Figma-scaled 8px grid step |

### `Vize.init` options

| Parameter | Default | Purpose |
| --- | --- | --- |
| `figmaWidth`, `figmaHeight` | `390`, `844` | Artboard size |
| `breakpoints` | `VizeBreakpoints(mobile: 600, tablet: 1024)` | Mobile below 600, desktop from 1024 |
| `textScalar` | `1.0` | User font-size preference |

## Adaptive layouts

```dart
if (isMobile) return const MobileLayout(); // also isTablet, isDesktop

final columns = adaptiveColumns(mobile: 2, tablet: 4, desktop: 6);
final size = adaptiveValue<double>(mobile: 14, tablet: 16, desktop: 18);

VizeBuilder(
  mobile: (context) => const MobileLayout(),
  tablet: (context) => const TabletLayout(),
  desktop: (context) => const DesktopLayout(),
)
```

## Local constraints

`VizeLayout` reports a widget's own size without changing the global config. Inside a `Column` or `Row`, give it bounded constraints with `SizedBox` or `Expanded`.

```dart
VizeLayout(
  builder: (context, info) => Text('${info.device}: ${info.vizeWidget}'),
)
```

Descendants can read the same `VizeInfo` with `VizeScope.of(context)` or `VizeScope.maybeOf(context)`. `VizeInfo` provides `device`, `orientation`, `vizeScreen`, `vizeWidget` and flags such as `isPortrait` and `isMobile`.

`VizeBuilder` always reads the global `Vize.I`, not a `VizeScope` override.

## Contributing

Run `./check.ps1` (Windows) or `./check.sh` (macOS/Linux), then open a PR. Report bugs in [GitHub Issues](https://github.com/dilo-studios/vize/issues).

## License

MIT. See [LICENSE](LICENSE).