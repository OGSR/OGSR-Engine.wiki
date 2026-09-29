## [**Добавлен внутриигровой редактор на базе  **ImGui** - включается в игре по двойному нажатию <kbd>Shift</kbd> + <kbd>F10</kbd>**](https://github.com/OGSR/OGSR-Engine/wiki/ImGui-ru-RU).
* Переосмыслен UI редактора с использованием **Docking**:

<img width="3440" height="1440" alt="ss_admin_2026-05-26_18-00-21-(l06_rostok)" src="https://github.com/user-attachments/assets/621ff1d1-eba4-4aab-8685-e922ae80baa7" />
<img width="3440" height="1440" alt="ss_admin_2026-05-26_18-02-38-(l06_rostok)" src="https://github.com/user-attachments/assets/29097b1c-f7d2-4be9-b4c4-3bbee2e5b9f9" />

* Добавлен редактор позиций солнца из **`sun_positions.ltx`** с сохранением и сбросом.
* Убраны неиспользуемые настройки из редактора погоды; сделаны адекватные пределы регулирования `far_plane`, `fog_distance` - `1000` им более чем достаточно.
* Добавлен **RT Debug**
* Реализован выбор тем в окне **`ImSettings`**
* Заменен шрифт на тот что используется в **OGSR:GA**
