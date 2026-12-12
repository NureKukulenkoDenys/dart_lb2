# Попередній запуск

`run.txt` — вивід, наданий студентом у чаті до заміни коду. Він підтверджує демонстраційний запуск попередньої версії, а не перевірку виправленого архіву.

Інші попередні перевірки: `dart analyze` повідомив `43 issues found.` (усі — `public_member_api_docs`); `dart test --reporter expanded` не стартував, оскільки `.dart_tool/package_config.json did not contain its own root package`. Успішний вивід цих двох команд відсутній. Нові результати мають зберігатися окремо в `docs/verification/`.
