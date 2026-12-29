## 0.1.1

- Fixed missing refraction on Android when Impeller is disabled. The bar and
  draggable lens now use the same shaders on Skia and Impeller.
- On Skia, the glass samples the Flutter content behind it on each frame so
  the effect follows scrolling even when the bar stays still.
- Added pixel tests for refraction, lens magnification and background updates
  on both renderers.

No changes to the public API or the Impeller rendering path.

## 0.1.0

Initial release.

- `FlutterLiquidGlassNavigationBar`, a floating liquid glass bottom navigation
  bar for Android and iOS, drawn in Dart and fragment shaders with no platform
  code.
- Same `items`, `currentIndex` and `onTap` as `BottomNavigationBar`. Colors,
  label styles and label visibility follow `BottomNavigationBarThemeData`.
- Refractive lens that can be tapped or dragged between items. It magnifies the
  icons and labels inside it and bends the page at its edges.
- Spring motion that stretches and squashes the lens, and a touch light that
  adapts to the color of the glass.
- `backgroundColor`, `backgroundBlur` and `highlightBlur` to adjust the glass.
- Light and dark themes, right-to-left layouts, screen reader semantics and
  reduced motion.
- Blur and tint in place of refraction where Impeller is not available.
