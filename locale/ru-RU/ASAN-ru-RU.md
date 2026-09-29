## Для разработчиков: **Настроен [AddressSanitizer](https://learn.microsoft.com/ru-ru/cpp/sanitizers/asan) для Debug конфигурации**.
* AddressSanitizer - это инструмент динамического анализа кода, который находит ошибки работы с памятью во время работы программы
* Для включения активировать `EnableASAN` в `OgsrBuildProps.props` и полностью пересобрать двиг. Запускать двиг примерно так (пути к папке компилятора свои вписать конечно же):
```cmd
set ASAN_OPTIONS=halt_on_error=0:continue_on_error=1:abort_on_error=0
set COE_LOG_FILE=ogsr_asan.log

set PATH=C:\Program Files\Microsoft Visual Studio\18\Community\VC\Tools\MSVC\14.50.35717\bin\HostX64\x64;%PATH%
set ASAN_SYMBOLIZER_PATH=C:\Program Files\Microsoft Visual Studio\18\Community\VC\Tools\MSVC\14.50.35717\bin\HostX64\x64\llvm-symbolizer.exe

start bin_x64_DBG_ASAN\xrEngine.exe
```
Так репорт запишется в `ogsr_asan.log` в папке с игрой.
