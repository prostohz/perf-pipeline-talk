---
theme: default
title: Ускоряем интерфейс с кодинг-агентом
lang: ru
colorSchema: light
aspectRatio: 16/9
fonts:
  provider: none
favicon: false
defaults:
  layout: deck
class: title-slide
---

# Ускоряем интерфейс <span>с кодинг-агентом</span>

::content::

<img src="/cover-convergence.svg" alt="Разные траектории колеблются всё меньше и в конце сходятся в одну прямую." />

---
class: about-slide
title: Обо мне
---

::content::

<div>
  <h2>Святослав Подмогаев</h2>
  <p class="about-role">Indie developer</p>
  <p class="about-experience">15 лет в разработке</p>
</div>
<img class="about-photo" src="/portrait.png" alt="Святослав с собакой в парке" />

---
class: search-slide
---

## Как мы обычно ускоряем интерфейс?

::content::

<p class="lead">Находим узкое место в профилировщике.<br>Сравниваем время сценария <span class="accent">до и после правки</span></p>

<OptimizationLoop stage="manual" />

---
class: search-slide
---

## Что ограничивает число экспериментов?

::content::

<p class="lead">Тесты и замеры можно автоматизировать.<br>Каждая новая гипотеза требует <span class="accent">времени разработчика</span></p>

<OptimizationLoop stage="automated" />

---
class: search-slide
---

## Что, если поручить поиск агенту?

::content::

<p class="lead">Определяем, что хотим ускорить.<br><span class="accent">Агент сам проводит серию экспериментов</span></p>

<OptimizationLoop stage="agent" />

---

## Как сделать работу агента предсказуемой?

::content::

<ul class="rules">
  <li>Агент меняет <strong>только реализацию</strong>.<br>Тесты и сценарии остаются прежними</li>
  <li>Принимаем правку, если <strong>прошли все проверки</strong><br>и <strong>улучшение достигло порога</strong></li>
  <li>Останавливаем поиск, когда исчерпан<br><strong>лимит времени или попыток</strong></li>
</ul>

<p class="callout">За соблюдением правил следит <strong>пайплайн</strong></p>

---

## Как устроен пайплайн?

::content::

<AgentCycle />

---

## Что считать улучшением?

::content::

<p class="lead">Правка может замедлить отдельные сценарии.<br>Принимаем её, если <strong>общее улучшение</strong> достигло порога</p>

<ScenarioTimes />

---

## Как оценить общее улучшение?

::content::

<p class="lead">Исходное время каждого сценария принимаем за единицу</p>

<div class="objective-formula" role="math" aria-label="Для каждого сценария делим время после правки на время до правки. Целевая функция — средневзвешенное этих отношений по сценариям.">
  <span class="term"><strong>Целевая функция</strong> =</span>
  <span>средневзвешенное<br>по сценариям</span>
  <span class="ratio">
    <svg viewBox="0 0 20 98" aria-hidden="true"><path d="M17 3A84 84 0 0 0 17 95" /></svg>
    <span>время после правки</span>
    <span>время до правки</span>
    <svg viewBox="0 0 20 98" aria-hidden="true"><path d="M3 3A84 84 0 0 1 3 95" /></svg>
  </span>
</div>

---

## Жадная оптимизация

::content::

<p class="lead">Принимаем правку, только если <strong>улучшение сразу достигает порога</strong></p>

<HillClimbing />

---

## Эксперимент с SVGEdit

::content::

<p class="lead"><a href="https://github.com/SVG-Edit/svgedit" target="_blank" rel="noopener noreferrer">SVGEdit</a> — браузерный редактор векторной графики</p>

<EditorActions />

<p class="statement">Сможет ли агент ускорить работу с <strong>500 фигурами</strong>?</p>

---
class: table-slide
---

## 10 сценариев работы с редактором

::content::

<MeasurementTable baseline-only />

---
class: measurement-settings
---

## Условия эксперимента

::content::

<div class="closing">
  <p>Каждый замер выполняем в новом контексте Chromium без прогрева</p>
  <p>Вызываем <code>performance.now()</code> перед командой и сразу после неё</p>
</div>

<dl>
  <dt>Сценариев</dt>
  <dd>10</dd>
  <dt>Замеров на сценарий</dt>
  <dd>100</dd>
  <dt><a href="https://developer.chrome.com/blog/cross-origin-isolated-hr-timers">Шаг таймера</a></dt>
  <dd>5 мкс</dd>
  <dt>Итераций</dt>
  <dd>20</dd>
  <dt>Порог улучшения</dt>
  <dd>1%</dd>
</dl>

---

## Итерация 1. Как ускорить выделение фигур?

::content::

<p class="lead">Для каждой фигуры редактор читает её границы<br>и сразу добавляет рамку</p>

<SelectionFrame />

---
class: code-slide
---

## Какую гипотезу выдвинул агент?

::content::

<p class="lead"><em>«Сначала определяем границы всех фигур, затем добавляем рамки.<br>Это может сократить число пересчётов геометрии в браузере»</em></p>

<pre><code><span class="code-added">+ const bboxes = new Map()</span>
<span class="code-added">+ for (let i = elemsToAdd.length - 1; i &gt;= 0; i--) {</span>
    ⋮
<span class="code-added">+   bboxes.set(elem, getBBox(elem))</span>
    ⋮
<span class="code-added">+ }</span>
  ⋮
<span class="code-removed">- const sel = svgCanvas.selectorManager.requestSelector(elem)</span>
<span class="code-added">+ const sel = svgCanvas.selectorManager.requestSelector(elem,
    bboxes.get(elem))</span></code></pre>

---

## Все сценарии ускорились

::content::

<CommandDeltas />

---

## Пайплайн принял правку

::content::

<div class="acceptance">
  <div class="result-summary">
    <p>Целевая функция</p>
    <p class="result-delta positive">−17,3%</p>
    <p>1,000 → 0,827</p>
  </div>
  <ul>
    <li>Все проверки прошли</li>
    <li>Улучшение превысило порог</li>
  </ul>
</div>

---

## История гипотез

::content::

<VersionChain />

---
class: chart-slide
---

## Что получилось за 20 итераций?

::content::

<CostChart />

<div class="run-metrics">
  <p>Целевая функция</p>
  <p class="result-delta positive">−55,6%</p>
  <p>Принято <b>13 из 20</b> правок за <b>1 ч 31 мин</b></p>
</div>

---
class: table-slide
---

## Результат по каждому сценарию

::content::

<MeasurementTable />

---

## Ограничения эксперимента

::content::

<Limitations :count="1" />

---

## Ограничения эксперимента

::content::

<Limitations :count="2" />

---

## Ограничения эксперимента

::content::

<Limitations :count="3" />

---

## Ограничения эксперимента

::content::

<Limitations :count="4" />

---

## Где ещё применим подход?

::content::

<SearchExamples />

---
class: conclusion-slide
---

## Главный вывод

::content::

<p class="statement closing">Автоматизация проверки результата<br>позволяет <span class="accent">автоматизировать и поиск решения</span></p>

---
class: materials-slide
title: Материалы в Telegram
---

<script setup>
import { QrcodeSvg } from 'qrcode.vue'

const telegramPost = 't.me/partderiv/20'
const telegramUrl = `https://${telegramPost}`
</script>

::content::

<div>
  <h2>Материалы в Telegram</h2>
  <a :href="telegramUrl">{{ telegramPost }}</a>
</div>
<a :href="telegramUrl" aria-label="Открыть материалы доклада в Telegram">
  <QrcodeSvg :value="telegramUrl" :size="350" :margin="4" level="M" foreground="var(--heading)" background="var(--paper)" />
</a>
