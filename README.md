# FenceCAD — Ornament Builder

Редактор кованых ограждений: сборка секций, декоративных элементов и створок,
импорт моделей (GLB, FBX, OBJ, STL) и экспорт сцены в GLB.

Приложение полностью статическое: весь HTML/CSS/JS находится в `index.html`,
все библиотеки и 3D-модели лежат локально. Обращений к CDN и внешним серверам нет.

## Запуск на Windows 11

Открывать `index.html` двойным щелчком (`file://`) нельзя: браузер блокирует
ES-модули и загрузку моделей из-за CORS. Нужен любой локальный HTTP-сервер.

Из корня проекта:

```powershell
python -m http.server 8000 --bind 127.0.0.1
```

Затем откройте <http://127.0.0.1:8000/>.

Подойдёт и любой другой статический сервер (IIS, nginx, расширение Live Server).
Публикация на GitHub Pages также работает: все пути относительные (`./...`).

## Локальные зависимости

Three.js зафиксирован на версии **0.160.0 (r160)** и лежит в `vendor/three/`:

```text
vendor/three/
├─ LICENSE
├─ VERSION.txt                 # версия и SHA-256 манифест файлов
├─ build/three.module.js
└─ examples/jsm/
   ├─ controls/OrbitControls.js
   ├─ exporters/GLTFExporter.js
   ├─ loaders/FBXLoader.js
   ├─ loaders/GLTFLoader.js
   ├─ loaders/OBJLoader.js
   ├─ loaders/STLLoader.js
   ├─ utils/TextureUtils.js
   ├─ utils/BufferGeometryUtils.js
   ├─ libs/fflate.module.js
   └─ curves/NURBSCurve.js, NURBSUtils.js
```

Подключение — через `importmap` в `index.html`:

```json
{
  "imports": {
    "three": "./vendor/three/build/three.module.js",
    "three/addons/": "./vendor/three/examples/jsm/"
  }
}
```

## Файлы проекта

- `index.html` — всё приложение (разметка, стили, логика).
- `vendor/three/` — локальная копия Three.js r160 и необходимых аддонов.
- `Baliasiny/`, `Kartushi/`, `Rozetki/` — модели FBX.
- `Other/`, `detail/` — модели GLB.

## Проверка автономности

1. Запустите локальный сервер и откройте приложение.
2. DevTools → Network → включите блокировку `*cdn.jsdelivr.net*` (или отключите сеть).
3. Перезагрузите страницу: приложение должно работать, внешних запросов быть не должно.

В консоли браузера можно выполнить:

```js
performance.getEntriesByType('resource')
  .map(e => e.name)
  .filter(u => !u.startsWith(location.origin) && !/^(data|blob):/.test(u));
```

Ожидаемый результат — пустой массив.

## Обновление Three.js

Копируйте файлы только из одного артефакта одной версии (например, официального
npm-пакета `three`). Не смешивайте core и аддоны разных версий: приложение
сериализует сцену через `ObjectLoader`, и версия должна совпадать.
После обновления пересчитайте SHA-256 и обновите `vendor/three/VERSION.txt`.

## Ограничения

- `file://` не поддерживается — нужен HTTP-сервер.
- `.gltf` с отдельными `.bin`/текстурами не поддерживается; используйте самодостаточный `.glb`.
- В `Baliasiny/barrier.FBX` внешние ссылки на текстуры нейтрализованы: загрузчик
  создаёт placeholder-текстуры вместо запросов к отсутствующим JPEG. Геометрия не затронута.
