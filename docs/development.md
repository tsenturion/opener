# Запуск, сборка и выпуск File Opener

Выполняйте команды из корня репозитория в PowerShell. При выпуске в GitHub Actions используется Python 3.13.

## Запуск из исходников

```powershell
python -m pip install -r requirements.txt
python main.py
```

## Сборка EXE

```powershell
powershell -ExecutionPolicy Bypass -File .\build.ps1
```

Готовый файл появится в `dist\FileOpener.exe`. Скрипт также копирует его в корень репозитория.

## Публикация выпуска

Задача [Release](../.github/workflows/release.yml) собирает EXE для Windows x64 и прикрепляет его к выпуску на GitHub. Чтобы запустить её, отправьте тег новой версии, где `vX.Y.Z` нужно заменить на номер выпуска.

```powershell
git tag -a vX.Y.Z -m "Выпуск vX.Y.Z"
git push origin vX.Y.Z
```

Для ручного запуска откройте **Actions → Release → Run workflow** и укажите тег выпуска.
