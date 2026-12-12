# Changelog

## 1.0.6

- Adds .NET 11. Multi-target libraries keep their existing frameworks and add net11. Single-target libraries are net11.


## 1.0.5

- Document Android and iOS host permissions required for the plugin to work.

## 1.0.4

- Align the README pack path with the shipped package version.

## 1.0.0

- Screen orientation control for .NET MAUI on iOS and Android
- `Orientation.Lock(...)`, `Unlock()`, `SetAsync(...)`, `Changed`
- Nested lock stack and per-page `Orientation.Preferred` / `Bind`
- Optional `UseDeviceOrientationPlus` host registration
- Sample (video landscape, scanner portrait) and unit tests
