# QuickNote — приложение для заметок и органайзер

> **Индивидуальная работа «Планирование создания приложения» · Вариант 4**  
> CEITI · группа P-2524R · Заболотный Денис · преподаватель: Gairunova Natalia

**QuickNote** — учебный проект настольного органайзера заметок. Пользователь может создавать и редактировать заметки, распределять их по папкам («Учёба», «Работа», «Личное»), быстро находить записи через поиск, защищать доступ к личным заметкам паролем и делиться ими по электронной почте.

В репозитории собраны все материалы этапа планирования: итоговый отчёт со спецификацией требований SRS (в форматах PDF и DOCX), диаграммы UML и интерактивный прототип в Figma.

---

## Материалы и файлы проекта

| Раздел работы | Файл / ссылка | Формат |
|---|---|---|
| Итоговый отчёт и спецификация SRS (для просмотра) | [QuickNote_Specification.pdf](specification/QuickNote_Specification.pdf) | PDF |
| Итоговый отчёт и спецификация SRS (редактируемый) | [QuickNote_Specification.docx](specification/QuickNote_Specification.docx) | DOCX |
| Диаграмма вариантов использования (Use Case) | [изображение](uml-diagrams/quicknote_create_share_usecase.png) · [исходник PlantUML](uml-diagrams/quicknote_create_share_usecase.puml) | PNG / PUML |
| Диаграмма активностей (Activity — синхронизация) | [изображение](uml-diagrams/quicknote_cloud_sync_activity.png) · [исходник PlantUML](uml-diagrams/quicknote_cloud_sync_activity.puml) | PNG / PUML |
| Макет и скриншоты прототипа | [quicknote_ui_prototype.svg](figma-prototype/quicknote_ui_prototype.svg) · [обзор экранов](figma-prototype/quicknote_ui_prototype_preview.png) · [папка экранов](figma-prototype/screens/) | SVG / PNG |
| Прототип в Figma | [запустить интерактивный прототип (режим Play)](https://www.figma.com/proto/TnoFyHoQA0S9r3a0RwlZ5I/QuickNote---%D0%9F%D1%80%D0%BE%D1%82%D0%BE%D1%82%D0%B8%D0%BF--%D0%92%D0%B0%D1%80%D0%B8%D0%B0%D0%BD%D1%82-4-?node-id=9-30&p=f&t=JOTGv6hldFrpjtu5-1&scaling=min-zoom&content-scaling=fixed&page-id=0%3A1&starting-point-node-id=9%3A30&show-proto-sidebar=1) · [открыть макет в Figma](https://www.figma.com/design/TnoFyHoQA0S9r3a0RwlZ5I) | Figma |

---

## Кратко об устройстве системы

* **Роли:** владелец заметки (создаёт, редактирует, раскладывает по папкам, защищает и делится заметками) и получатель/соавтор (принимает приглашение, читает или редактирует общую заметку в пределах выданных прав).
* **Основные модули:** вход и профиль · редактор заметок · папки и корзина · поиск · шифрование данных · совместный доступ · облачная синхронизация · экспорт заметок в PDF и TXT.
* **Что работает в интерактивном прототипе Figma ([открыть в режиме Play](https://www.figma.com/proto/TnoFyHoQA0S9r3a0RwlZ5I/QuickNote---%D0%9F%D1%80%D0%BE%D1%82%D0%BE%D1%82%D0%B8%D0%BF--%D0%92%D0%B0%D1%80%D0%B8%D0%B0%D0%BD%D1%82-4-?node-id=9-30&p=f&t=JOTGv6hldFrpjtu5-1&scaling=min-zoom&content-scaling=fixed&page-id=0%3A1&starting-point-node-id=9%3A30&show-proto-sidebar=1)):**
  * постоянный статус **«Шифрование включено»** в редакторе: при нажатии **«Сохранить»** заметка шифруется автоматически на устройстве до локальной записи и отправки в облако (FR-22, NFR-SEC-01);
  * переключение папок («Все заметки», «Учёба», «Работа», «Личное») с плавной анимацией и фильтрацией списка;
  * работающий поиск по заметкам с кнопкой сброса;
  * отдельный экран редактирования со своим текстом для каждой из трёх заметок + экран новой заметки;
  * отдельные сценарии для кнопки **«Поделиться»** (приглашение, выбор прав и отзыв доступа), меню **«⋮»** (вложение файла, экспорт в PDF/TXT, перемещение и удаление) и экрана с прикреплённым файлом;
  * связанный сценарий FR-17: установка напоминания, состояние после сохранения и локальное уведомление;
  * состояния FR-18 (автоблокировка после 5 минут бездействия) и FR-19 (закреплённая заметка).

---

## Обзор экранов прототипа

![Прототип QuickNote](figma-prototype/quicknote_ui_prototype_preview.png)

---

## Команды Git для инициализации и загрузки на GitHub

```bash
git config --global user.name "Denis Zabolotnii"
git config --global user.email "den4imar@gmail.com"

cd QuickNote
git init
git status

git add README.md .gitignore
git commit -m "Initial commit: описание и структура проекта QuickNote"

git add uml-diagrams/
git commit -m "Добавлены диаграммы Use Case и Activity"

git add figma-prototype/
git commit -m "Добавлен интерактивный прототип интерфейса Figma"

git add specification/
git commit -m "Добавлен итоговый отчёт и спецификация SRS (PDF и DOCX)"

git branch -M main
git remote add origin https://github.com/ezzduel/QuickNote.git
git push -u origin main
```
