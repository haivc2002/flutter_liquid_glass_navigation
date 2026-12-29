# flutter_liquid_glass_navigation

An iOS-style liquid glass bottom navigation bar for Flutter that runs on **both
Android and iOS**, and is used just like Flutter's own `BottomNavigationBar`.

A refractive lens lifts under the finger, magnifies the icons it passes over,
bends the page at its edges, and stretches like liquid as it moves.

## Demo

<p align="center">
  <img src="https://raw.githubusercontent.com/haivc2002/flutter_liquid_glass_navigation/main/demo/GhiManhinh2026-12-29luc16.05.13-ezgif.com-video-to-gif-converter.gif"
       alt="Tapping and dragging the liquid glass lens between four navigation items on Android"
       width="658"
       style="border-radius:12px;" />
  <br>
  <b>Tap an item, or drag the lens across the bar. Recorded on Android.</b>
</p>

## Highlights

- **Works on Android and iOS.** The glass is not Apple's native component. It
  is drawn by this package in Dart and fragment shaders, so the same code gives
  the same look on both platforms, with no platform channels and no minimum iOS
  version of its own.
- **Familiar API.** Same `items`, `currentIndex` and `onTap` as
  `BottomNavigationBar`, and it follows your `BottomNavigationBarThemeData`.
- **Real refraction.** The lens bends and magnifies live content, with a light
  color fringe at the edge.
- **Fluid motion.** Tap or drag; the lens stretches, squashes and settles on
  springs, and the bar lights up under the finger.
- **Adjustable glass.** Tint, bar blur and highlight blur.
- **Ready for real apps.** Light and dark themes, right-to-left layouts, screen
  reader semantics and the system's reduced motion setting.

## Platform support

| Android | iOS |
| :---: | :---: |
| ✅ | ✅ |

- Flutter **3.47.1+**, Dart **3.10.0+**.
- The bar selects the rendering path automatically. **Impeller** uses a live
  shader backdrop filter. **Skia** runs the same shaders on cropped images of
  the Flutter content behind the bar and the lifted lens. This adds rendering
  work on Skia. Native platform views may be missing from those images.

## Install

```sh
flutter pub add flutter_liquid_glass_navigation
```

```dart
import 'package:flutter_liquid_glass_navigation/flutter_liquid_glass_navigation.dart';
```

## Coming from BottomNavigationBar

Change the widget name and let the page extend behind the bar. Your items and
state stay as they are.

```diff
 Scaffold(
+  extendBody: true,
   body: pages[_index],
-  bottomNavigationBar: BottomNavigationBar(
+  bottomNavigationBar: FlutterLiquidGlassNavigationBar(
     currentIndex: _index,
     onTap: (index) => setState(() => _index = index),
     items: const [
       BottomNavigationBarItem(icon: Icon(Icons.home), label: 'Home'),
       BottomNavigationBarItem(icon: Icon(Icons.search), label: 'Search'),
     ],
   ),
 )
```

`extendBody: true` lets the page scroll beneath the glass. Without it there is
nothing behind the bar to refract.

Parameters that do not apply to a floating glass bar are left out: `type`,
`elevation`, `fixedColor`, `selectedIconTheme`, `unselectedIconTheme`,
`landscapeLayout`, `mouseCursor` and `enableFeedback`. Remove them if your code
sets them.

## Full example

```dart
import 'package:flutter/material.dart';
import 'package:flutter_liquid_glass_navigation/flutter_liquid_glass_navigation.dart';

void main() => runApp(const MaterialApp(home: Home()));

class Home extends StatefulWidget {
  const Home({super.key});

  @override
  State<Home> createState() => _HomeState();
}

class _HomeState extends State<Home> {
  int _index = 0;

  @override
  Widget build(BuildContext context) {
    return Scaffold(
      extendBody: true,
      body: ListView.builder(
        itemBuilder: (_, i) => ListTile(title: Text('Row $i')),
      ),
      bottomNavigationBar: FlutterLiquidGlassNavigationBar(
        currentIndex: _index,
        onTap: (index) => setState(() => _index = index),
        items: const [
          BottomNavigationBarItem(
            icon: Icon(Icons.home_outlined),
            activeIcon: Icon(Icons.home),
            label: 'Home',
          ),
          BottomNavigationBarItem(icon: Icon(Icons.search), label: 'Search'),
          BottomNavigationBarItem(
            icon: Icon(Icons.person_outline),
            activeIcon: Icon(Icons.person),
            label: 'Profile',
          ),
        ],
      ),
    );
  }
}
```

A runnable app is in [`example/`](https://github.com/haivc2002/flutter_liquid_glass_navigation/tree/main/example).

## Styles

The snippets below show only what changes; `items`, `currentIndex` and `onTap`
stay the same. Each picture shows the bar while the lens is being dragged.

### Default

<p align="center">
  <img src="https://raw.githubusercontent.com/haivc2002/flutter_liquid_glass_navigation/main/demo/styles/default.png" alt="Default light glass" width="560" />
</p>

No extra parameters. The glass takes its color from the theme.

### Dark

<p align="center">
  <img src="https://raw.githubusercontent.com/haivc2002/flutter_liquid_glass_navigation/main/demo/styles/dark.png" alt="Dark glass" width="560" />
</p>

Also automatic: the bar follows the brightness of the current theme.

### Clear

<p align="center">
  <img src="https://raw.githubusercontent.com/haivc2002/flutter_liquid_glass_navigation/main/demo/styles/clear.png" alt="Clear glass with the page sharply refracted" width="560" />
</p>

```dart
FlutterLiquidGlassNavigationBar(
  backgroundColor: Colors.white.withValues(alpha: 0.15),
  backgroundBlur: 0,
  // ...
)
```

### Frosted

<p align="center">
  <img src="https://raw.githubusercontent.com/haivc2002/flutter_liquid_glass_navigation/main/demo/styles/frosted.png" alt="Frosted glass with a strong blur" width="560" />
</p>

```dart
FlutterLiquidGlassNavigationBar(
  backgroundBlur: 12,
  // ...
)
```

Add `highlightBlur` to frost the resting highlight as well. It clears as soon as
the lens is touched.

### Tinted

<p align="center">
  <img src="https://raw.githubusercontent.com/haivc2002/flutter_liquid_glass_navigation/main/demo/styles/tinted.png" alt="Indigo tinted glass with white icons" width="560" />
</p>

```dart
FlutterLiquidGlassNavigationBar(
  backgroundColor: Colors.indigo.withValues(alpha: 0.6),
  backgroundBlur: 6,
  selectedItemColor: Colors.white,
  unselectedItemColor: Colors.white70,
  // ...
)
```

### Icons only

<p align="center">
  <img src="https://raw.githubusercontent.com/haivc2002/flutter_liquid_glass_navigation/main/demo/styles/icons.png" alt="Glass bar with icons and no labels" width="560" />
</p>

```dart
FlutterLiquidGlassNavigationBar(
  showSelectedLabels: false,
  showUnselectedLabels: false,
  // ...
)
```

## Parameters

Only `items` is required. "Theme" means `BottomNavigationBarThemeData`.

| Parameter | Default | Description |
| --- | --- | --- |
| `items` | required | Destinations shown in the bar. |
| `currentIndex` | `0` | Selected item, owned by the parent. |
| `onTap` | `null` | Called on tap or at the end of a drag. The bar ignores touch when null. |
| `backgroundColor` | slightly darkened `surface` at 60% (light), faint grey (dark) | Tint over the glass. Lower opacity shows more of the page. |
| `backgroundBlur` | `1` | Blur of the page behind the bar. `0` is clear glass. |
| `highlightBlur` | `0` | Blur behind the resting highlight; icons and labels stay sharp. Fades out as the highlight is touched, so the lifted lens is clear. |
| `selectedItemColor` | theme, then `primary` | Color of the selected icon and label. |
| `unselectedItemColor` | theme, then `onSurfaceVariant` | Color of the other icons and labels. |
| `showSelectedLabels` | theme, then `true` | Show the label of the selected item. |
| `showUnselectedLabels` | theme, then `true` | Show the labels of the other items. |
| `iconSize` | `24` | Icon size. |
| `selectedFontSize` | `14` | Used when `selectedLabelStyle` has no font size. |
| `unselectedFontSize` | `12` | Used when `unselectedLabelStyle` has no font size. |
| `selectedLabelStyle` | theme | Style of the selected label. |
| `unselectedLabelStyle` | theme | Style of the other labels. |

## Contributing

Bug reports, ideas and pull requests are welcome on
[GitHub](https://github.com/haivc2002/flutter_liquid_glass_navigation):

- Found a bug or want a feature?
  [Open an issue](https://github.com/haivc2002/flutter_liquid_glass_navigation/issues).
  For rendering problems, please include the device, OS version and Flutter
  version.
- Want to change the code? Fork the repository and open a
  [pull request](https://github.com/haivc2002/flutter_liquid_glass_navigation/pulls).
  Run `flutter analyze` and `flutter test --enable-impeller` first.

If the package is useful to you, a star on GitHub helps others find it.

## License

MIT. Parts of the refraction shaders are adapted from
[liquid_glass_easy](https://github.com/AhmeedGamil/liquid_glass_easy) by Ahmed
Gamil, also MIT; see
[THIRD_PARTY_NOTICES.md](https://github.com/haivc2002/flutter_liquid_glass_navigation/blob/main/THIRD_PARTY_NOTICES.md).
