# MTAdmin

> Инструмент удалённого администрирования Windows и Linux рабочих станций.

## Возможности

- 🖥 **Windows Dashboard** — системная информация, мониторы, RAM, SMART, RustDesk, Naumen, GLPI
- 🐧 **Linux Dashboard** — ОС, CPU, температура, мониторы, сеть, процессы
- 🔧 **Удалённые действия** — перезапуск аудио, управление службами
- 🔄 **Автообновление** — проверка новых версий через GitHub Releases

## Установка

Скачайте последний релиз из [Releases](https://github.com/ArthurPierce23/MTAdmin-Release/releases).

### v4.0.1 (Hotfix)
- Исправлена работа Ping в скомпилированном EXE (переход на shell=True)
- Улучшено логирование загрузки цветовых тем

## Технологии

- Python 3.10+
- CustomTkinter (UI)
- Paramiko (SSH)
- WinRM (Windows remote)

## Лицензия

Proprietary. Internal use only.
