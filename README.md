# Трекер активности

Программа для Windows, которая считает, сколько времени ты проводишь в каждом приложении.

## Скачать
Готовый exe: вкладка **Releases** → `HabitTracker.exe`. Python не нужен.

## Запуск из исходников
    python tracker.py

## Сборка exe
    pip install pyinstaller pillow
    python make_icon.py
    python -m PyInstaller --noconfirm --clean --onefile --windowed --name HabitTracker --icon icon.ico --add-data "icon.ico;." TRACKER.py

## Приватность
Программа хранит только названия приложений и время в них, всё локально в
`%APPDATA%\habit-tracker\data\usage.db`. Ничего не отправляется в интернет.
