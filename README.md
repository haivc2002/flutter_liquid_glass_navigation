# flutter_liquid_glass_navigation

A floating liquid glass bottom navigation bar for Flutter. A refractive lens
glides between items, stretches and squashes like liquid, and can be dragged
across the bar.

- Takes standard `BottomNavigationBarItem`s, including `activeIcon`.
- Reads colors, label styles and label visibility from
  `BottomNavigationBarThemeData`.
- Supports light and dark themes, right-to-left layouts and the system's
  reduced motion setting.
- Written in Dart and fragment shaders, with no platform code.

## Requirements

- Flutter **3.47.1+**, Dart **3.10.0+**.
- **Impeller** for refraction. On other renderers the bar still works, with
  blur and tint in place of refraction.

## Install

```sh
flutter pub add flutter_liquid_glass_navigation
```

## Usage

```dart
import 'package:flutter/material.dart';
import 'package:flutter_liquid_glass_navigation/flutter_liquid_glass_navigation.dart';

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
      extendBody: true, // Lets the page scroll beneath the glass.
      body: ListView.builder(
        itemBuilder: (_, i) => ListTile(title: Text('Row $i')),
      ),
      bottomNavigationBar: FlutterLiquidGlassNavigationBar(
        currentIndex: _index,
        onTap: (index) => setState(() => _index = index),
        items: const [
          BottomNavigationBarItem(icon: Icon(Icons.home), label: 'Home'),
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

`extendBody: true` matters: without it there is nothing behind the bar to
refract.

## Customizing the glass

```dart
FlutterLiquidGlassNavigationBar(
  backgroundColor: Colors.indigo.withValues(alpha: 0.3),
  backgroundBlur: 6,
  highlightBlur: 6,
  // ...
)
```

## Parameters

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

## Credits

The glass optics are adapted from
[liquid_glass_easy](https://github.com/AhmeedGamil/liquid_glass_easy) by Ahmed
Gamil, MIT License. See `THIRD_PARTY_NOTICES.md`.
