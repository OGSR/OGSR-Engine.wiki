# RenderDoc

RenderDoc - это графический отладчик, основанный на захвате кадров.

> Более подробно в [репозитории RenderDoc](https://github.com/baldurk/renderdoc).

![RenderDoc](https://github.com/user-attachments/assets/8ff36946-d9ee-4425-930b-03fdd8a46fdf)

# Инструкция по использованию
   1. Возьмите движок из последнего релиза с конфигурацией `ReleaseTracyProfiler` ИЛИ соберите самостоятельно, раскомментировав препроцессоры Tracy в файлах `Engine_properties.props` и `Engine_lib_properties.props` (они также отвечают и за работу RenderDoc).
   2. Скачайте RenderDoc с [официального сайта](https://renderdoc.org/) и установите.
   3. Из корневой папки RenderDoc возьмите файл `RenderDoc.dll` и поместите его в папку с движком.
   4. Запустите движок, должен появиться оверлей RenderDoc в левом верхнем углу.
   5. Нажмите на клавишу `Home` для захвата кадра.
   6. Откройте захваченный кадр в программе RenderDoc.