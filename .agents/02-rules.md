02 — Правила
Исторически извлечено из AGENTS.md; актуальный источник — этот файл.

1. Текущие задачи, поставленные агентам, в 03-tasks.md.

2. Текущие планы в 04-plans.md; агенты работают по нему. Ведёт архитектор.

3. Текущие проблемы агентов в 05-issues.md.

4. Текущие заметки агента в .agents/logs/$(date +'%Y%m%d%H%M%S')-notes.md.

5. Отчёты агента в .agents/logs/$(date +'%Y%m%d%H%M%S')-reports.md.

6. Результаты и проблемы, выявленные при отладке владельцем, в 06-debug.md.

7. Не выполнять самостоятельно и не автоматизировать запуски workflows, прописать, но закомментировать.

8. Документация, README.md и INSTALL.md — на двух языках, русский и английский, с переключением, по умолчанию русский.
   Русские файлы: README.md, INSTALL.md. Английские: README_en.md, INSTALL_en.md. Для docs/*.md — тот же суффикс _en.

9. Версия модуля WIREGUARD_TOOLS_VERSION хранится в .github/version-state/amneziawg-tools.txt и является единственным источником истины.
   .github/version-state/amneziawg-tools.txt хранит версию upstream без суффикса, например 3.1.20260812.
   На выходе в src/amneziawg-tools/src/version.h и .github/version-state/amneziactl.txt всегда добавляется "-vds", например 3.1.20260812-vds.
   Пример version.h:

```code
#ifndef WIREGUARD_TOOLS_VERSION
#define WIREGUARD_TOOLS_VERSION "3.1.20260812"
#endif
```
10. Конечная версия тега awgctl: "[WIREGUARD_VERSION из предыдущего пункта]", например 3.1.20260812-vds.

11. Порядок перезаписи файлов при замене ветки master на новую версию из протестированной после слияния в merge.yml:
    - Очищаем ветку master от папок src/amneziawg-tools/.
    - Записываем в ветку master, папку "src/amneziawg-tools/" из временного, успешно протестированного образа, все папки и файлы обновлённого upstream.
    - Папку internal/amneziawg-tools/ удаляем и копируем на её место все изменённые файлы из src/amneziawg-tools, для последующего сравнения с upstream.
    - Папки .github, .agents, docs и scripts не трогаем, с ними работаем только внутри ветки master.
    - В файл .github/version-state/amneziactl.txt записываем новую текущую версию awgctl, в .github/version-state/amneziawg-tools.txt, записываем имя ветки,
      или тег из upstream.
    - Файлы в корне ветки master тоже не трогаем, с ними работаем только внутри ветки master, при условии,
      что в upstream ничего критичного не появилось/изменилось, в противном случае присылаем уведомление в telegram боте
      с подробным описанием изменений.

12. Уведомления Telegram управляются единым `notify_mode` (`none|inherit|changes|always`,
    default `none`) и глобальным kill-switch `vars.TELEGRAM_NOTIFY`. `none` и `inherit`
    означают «действует `vars.NOTIFY_MODE`» (при пустом значении — `changes`), `changes`
    и `always` переопределяют env. Один прогон — не более одного сообщения. Автозапуск
    `merge.yml` управляется отдельным `auto_merge`, а не флагом уведомлений. Имена инпутов —
    lowercase snake_case, резолвнутые значения — UPPERCASE `env`.
