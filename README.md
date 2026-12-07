# exDesktop Windows CI

Автоматическая сборка Windows x64 (`Release`, Portable) клиента [metawka/exDesktop](https://github.com/metawka/exDesktop) через GitHub Actions.

## Как запускать новую версию

1. Сначала проверь дифф нового тега/коммита `metawka/exDesktop` локально (аудит безопасности).
2. Открой вкладку **Actions -> Windows Release Build -> Run workflow**.
3. Укажи проверенный тег или SHA коммита в поле `ref` (например, `v7.4.7.1`) и нажми **Run workflow**.
4. По завершении готовый архив `exDesktop-<version>-Update-Portable.zip` (без `tdata`) появится в артефактах запуска и в разделе **Releases**.
