# Changelog — OPD Lab 6 (Godot 4.8 Platformer 2D)

## [Unreleased]
- **Сеньор (`ortom-io`, ветка `feat/senior-visuals-and-decor`)**:
  - Добавлено атмосферное тёплое освещение уровня (`SeniorVisuals/AtmosphereLighting`, `CanvasModulate`).
  - Добавлены декорации с ветровым шейдером `wind_sway.tres` (`T_Senior1`, `T_Senior2`, `B_Senior1`, `R_Senior1`) и интерактивная бонусная дуга монет (`SeniorVisuals/CoinsSeniorBonus`).
  - Скорректировано положение и цветовая подсветка общего узла `Platforms/PlatformStatic` (`position = Vector2(611, 120)`, `modulate = Color(1, 0.92, 0.78, 1)`).

## [0.1.0] — Initial Prototype
- **Сеньор (`ortom-io`)**: инициализирован репозиторий на базе официального шаблона **2D Platformer Demo** (Godot Asset Library #2727), выполнен импорт и проверка совместимости в **Godot Engine 4.8-stable** (`gl_compatibility`), добавлены `.gitignore`, `README.md` и `docs/changelog.md`.
