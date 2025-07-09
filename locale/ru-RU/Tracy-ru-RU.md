# Tracy

Tracy - это профилировщик кадров и сэпмлов для игр и других приложений с точностью до наносекунд и удалённой телеметрией.

Tracy поддерживает профилирование CPU, GPU, выделения памяти, локов, смены контекстов, автоматическое приписывание скриншотов к захваченным кадрам и многое другое.

> Более подробно в [репозитории Tracy](https://github.com/wolfpld/tracy).

![Tracy](https://github.com/user-attachments/assets/5d4de174-9892-4c83-a792-5e304afc6701)

## Инструкция по использованию
   1. Возьмите движок из последнего релиза с конфигурацией `ReleaseTracyProfiler` ИЛИ соберите самостоятельно, раскомментировав препроцессоры Tracy в файлах `Engine_properties.props` и `Engine_lib_properties.props`.
   2. Скачайте Tracy Profiler по данной [ссылке](https://github.com/OGSR/OGSR-Engine/releases/download/3.431/tracy-profiler-AVX.exe).
   3. Запустите движок и tracy-profiler.exe.
   4. В tracy-profiler.exe подсветится процесс движка, ожидаем и вскоре запустится профайлер.

> Профайлер можно перезапускать и снова подключаться в любой момент.

# Tracy в Lua
Для расставления зон в скриптах Lua:
```lua
function some_function()
    tracy.ZoneBegin()

    -- что-то делаем

    tracy.ZoneEnd()
end
```
или
```lua
function some_function()
    tracy.ZoneBeginN("Zone name")

    -- что-то делаем

    tracy.ZoneEnd()
end
```
Также можно добавить данный код в `_G`, чтобы игра не вылетала при отсутствии экспортов Tracy в Lua (на Release конфигурации движка например):
```lua
if not tracy then
    tracy = {}
    tracy.ZoneBegin = function() end
    tracy.ZoneBeginN = function() end
    tracy.ZoneEnd = function() end
end
```