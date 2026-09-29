## **Добавлен новый объёмный свет - Peak Volumetric shader by @LVutner**

* Оптимальные настройки для любых источников света: `volumetric_intensity 0.20 - 0.25`, `volumetric_distance 1`.
* Для аномалий, у которых включен `idle_light`, можно прописать волюметрик в конфиги. Пример для ТЧ:
```ini
idle_light_volumetric_enable    = true
idle_light_volumetric_intensity = 0.25
idle_light_volumetric_distance  = 1
```
Пример для ЗП: Просто добавить это в `zone_base.ltx`, и волюметрик активируется для всех аномалий, у которых `idle_light_shadow = true`:
```ini
[zone_base]
...
idle_light_volumetric = true
idle_light_volumetric_intensity = 0.25
idle_light_volumetric_distance  = 1
```
* Для фонариков НПС можно включить волюметрик `configs\models\objects\light_night.ltx` и в других конфигах фонариков (если они есть)
```ini
[torch_definition]
...
volumetric_enabled   = true
volumetric_for_actor = false ;Чтобы для актора объёмный свет можно было отключить, т.к. он только у НПС красиво выглядит.
volumetric_intensity = 0.20
volumetric_distance  = 1.0
```
