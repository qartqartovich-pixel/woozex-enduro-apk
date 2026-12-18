WOOZEX ENDURO — ANDROID APK PROJECT

Эта папка содержит исходники игры и отдельный workflow только для сборки Android APK.
Windows/EXE файлы и workflow в эту папку не включены.

Как запустить сборку через GitHub:
1. Загрузите содержимое этой папки в корень репозитория GitHub (не саму папку как вложенную директорию).
2. Сохраните структуру .github/workflows/android-apk.yml без переименования.
3. Откройте репозиторий → Actions → Build Woozex Enduro APK.
4. Нажмите Run workflow.
5. После завершения откройте запуск workflow и скачайте Artifact с именем Woozex-Enduro-APK.
6. Внутри архива artifact будет app-debug.apk.

Важно: в этой папке пока исходный проект, а не готовый устанавливаемый APK.
