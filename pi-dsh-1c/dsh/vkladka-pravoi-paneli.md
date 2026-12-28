# Вкладка правой панели из внешнего плагина

Этот пакет добавляет в правую панель DSH Desktop пункт «Заметки проекта». При выборе открывается вкладка с текстом «Вкладка подключена». Пример для веб-интерфейса DSH 0.2.2-rc.5. В терминальном интерфейсе этой панели нет.

## Файлы пакета

Создайте папку `dsh-example-notes` и сохраните в ней четыре файла. Сборка JavaScript для этого примера не нужна.

**`package.json`**

```json
{
  "name": "dsh-example-notes",
  "version": "1.0.0",
  "type": "module",
  "exports": {
    ".": "./host.js",
    "./client": "./client.js",
    "./package.json": "./package.json"
  },
  "dsh": {
    "bundle": { "patch": "./cordis.patch.yml" },
    "client": {
      "platform": "web",
      "inject": [
        "@deepseek-ai/dsh-client-ui-slots",
        "@deepseek-ai/dsh-client-ui-sidebar-right"
      ],
      "external": ["react"]
    }
  }
}
```

**`cordis.patch.yml`**

```yaml
- insert:
    - id: dsh-example-notes
      name: dsh-example-notes
```

**`host.js`**

```js
export function apply() {}
```

**`client.js`**

```js
window.__ModuleLoader__.load({
  id: "dsh-example-notes",
  factory(require) {
    const React = require("react")
    const id = "dsh-example-notes/notes"
    const kind = "dsh-example-notes"
    const slot = "sidebar.right.pane.tab"
    const title = () => "Заметки проекта"

    function NotesPanel() {
      return React.createElement("p", null, "Вкладка подключена")
    }

    return {
      inject: ["slots"],
      apply(ctx) {
        ctx.inject(["sidebarRight", "sidebarRightTabs"], ready => {
          ready.effect(() => ready.get("sidebarRightTabs").register({
            id, kind, title,
            guide: [{ id: "notes", order: 50, title }]
          }))
          ready.effect(() => ready.slots.inject(slot, () =>
            ready.slots.register({ name: slot, key: id }, NotesPanel)
          ))
        })
      }
    }
  }
})
```

## Установка и проверка

1. Откройте **Плагины → Добавить плагин** и введите полный путь к папке `dsh-example-notes` на компьютере, где запущен DSH. Подтвердите установку и убедитесь, что пакет включён. Если DSH предлагает перезапуск, выполните его.
2. Откройте чат проекта и разверните правую боковую панель. Нажмите **+** («Новая вкладка») и выберите **«Заметки проекта»**. Если панель уже показывает список вкладок, выберите пункт сразу.
3. На вкладке «Заметки проекта» должен появиться текст **«Вкладка подключена»**. Пункт в списке подтверждает регистрацию типа, а текст после нажатия — подключение компонента.

## Чем это отличается от «Памяти»

«Память» входит в уже подключённый `dsh-1c-bundle`. У внешнего пакета своя запись Cordis. Менеджер плагинов читает `dsh.bundle.patch`, хост загружает `host.js`, а веб-клиент получает `./client`. Имя пакета в `package.json`, поле `name` в YAML и `id` в `__ModuleLoader__.load` должны совпадать для этого примера. В `dsh.client.inject` указываются имена клиентских **пакетов**, в `ctx.inject` — имена **сервисов**. Код вкладки выполняется в браузере.

Обе вкладки используют один API. Когда сервисы готовы, `sidebarRightTabs.register` регистрирует тип. Поле `guide` добавляет пункт в список новых вкладок. Вызов `slots.inject` ждёт объявления слота, затем `slots.register` привязывает компонент по ключу. Обратные вызовы в `effect` возвращают функции, которые снимают обе регистрации при отключении плагина.

Для своей вкладки выберите свободные `id` и `kind`. Ключ компонента `key` должен совпадать с **`id` типа**. Чтобы открыть вкладку из собственной кнопки, вызовите `ready.get("sidebarRight").openTab(kind)` в обработчике нажатия. У встроенной «Памяти» для открытия есть событие `dsh1c-open-memory`, привязанное к её собственному `kind`.

## Если вкладка не появилась

- **Ваша кнопка в шапке работает, но пункта «Заметки проекта» нет.** Кнопка подтверждает загрузку клиентского кода. Проверьте, включён ли в профиле пакет `@deepseek-ai/dsh-client-ui-sidebar-right`, и есть ли у типа вкладки запись `guide`. При ошибке `tab type id … is already registered` задайте своему типу уникальный `id`.
- **Пункт есть, вкладка пустая.** Сравните `key` в регистрации компонента с `id` типа и проверьте имя слота `sidebar.right.pane.tab`.
- **При запуске кода появляется ошибка `dynamic ctx does not expose "inject"`.** Такой код исполняет динамический Cordis Runner. Там зависимости объявляют в поле `inject` возвращаемого объекта. Чтобы выполнить пример выше без изменений, установите папку пакета через «Плагины».
