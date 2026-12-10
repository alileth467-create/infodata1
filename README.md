[index.html](https://github.com/user-attachments/files/36163714/index.html)

<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>InfoData — учебный сайт-портфолио</title>
<style>
:root{
  --bg:#f6f7fa; --surface:#ffffff; --ink:#142038; --muted:#4d5a73;
  --line:#d3dae7; --accent:#1f4fd8; --accent-ink:#ffffff; --cell:#e8eefc;
}
@media (prefers-color-scheme:dark){
  :root{--bg:#0f1624; --surface:#172033; --ink:#e8edf7; --muted:#a3afc6; --line:#2d3a55; --accent:#7ea1ff; --accent-ink:#0f1624; --cell:#1c2a4a;}
}
*{box-sizing:border-box}
html{scroll-behavior:smooth}
body{margin:0;background:var(--bg);color:var(--ink);font:17px/1.65 "Segoe UI",system-ui,-apple-system,Roboto,Arial,sans-serif}
a{color:var(--accent)}
a:focus-visible,button:focus-visible{outline:3px solid var(--accent);outline-offset:2px}
header{background:var(--surface);border-bottom:1px solid var(--line)}
.bar{max-width:980px;margin:0 auto;padding:14px 20px;display:flex;justify-content:space-between;align-items:center;gap:16px;flex-wrap:wrap}
.logo{font-weight:700;font-size:20px;text-decoration:none;color:var(--ink);letter-spacing:.2px}
.logo span{color:var(--accent)}
nav a{margin-left:20px;text-decoration:none;color:var(--muted);font-weight:600;padding:4px 0;border-bottom:2px solid transparent}
nav a.on{color:var(--ink);border-color:var(--accent)}
main{max-width:980px;margin:0 auto;padding:32px 20px 56px}
.page{display:none}
.page.on{display:block}
h1{font-family:Georgia,"Times New Roman",serif;font-size:clamp(30px,5vw,46px);line-height:1.15;margin:0 0 12px}
h2{font-family:Georgia,"Times New Roman",serif;font-size:24px;margin:34px 0 10px}
p,li{max-width:70ch}
.hero{border:1px solid var(--line);background:var(--surface);padding:36px 28px;
  background-image:linear-gradient(var(--line) 1px,transparent 1px),linear-gradient(90deg,var(--line) 1px,transparent 1px);
  background-size:64px 40px;background-position:-1px -1px;margin-bottom:28px}
.hero .cap{display:inline-block;background:var(--surface);padding:6px 10px;border:1px solid var(--line)}
.hero h1{background:var(--surface);display:inline;padding:2px 10px;box-decoration-break:clone;-webkit-box-decoration-break:clone}
.hero .slogan{margin:18px 0 0;font-size:19px;color:var(--ink)}
.hero .slogan span{background:var(--surface);padding:2px 10px;box-decoration-break:clone;-webkit-box-decoration-break:clone}
.task{color:var(--muted);margin:0 0 28px}
.cards{display:grid;grid-template-columns:repeat(auto-fit,minmax(210px,1fr));gap:16px;padding:0;list-style:none;margin:0}
.cards li{max-width:none}
.cards a{display:block;height:100%;padding:18px;background:var(--surface);border:1px solid var(--line);border-left:5px solid var(--accent);text-decoration:none;color:var(--ink)}
.cards a:hover{background:var(--cell)}
.cards b{display:block;font-size:18px;margin-bottom:6px}
.cards small{color:var(--muted);font-size:15px;line-height:1.45;display:block}
.back{display:inline-block;margin-bottom:18px;font-weight:600}
.lead{font-size:19px}
.box{background:var(--surface);border:1px solid var(--line);padding:16px 20px;margin:14px 0}
table{border-collapse:collapse;width:100%;background:var(--surface);display:block;overflow-x:auto}
th,td{border:1px solid var(--line);padding:9px 12px;text-align:left;vertical-align:top;min-width:120px}
th{background:var(--cell)}
.src{margin-top:30px;padding-top:14px;border-top:1px solid var(--line);font-size:15px;color:var(--muted)}
.src ul{padding-left:20px}
.src a{word-break:break-all}
footer{border-top:1px solid var(--line);color:var(--muted);font-size:14px;text-align:center;padding:20px}
@media (max-width:560px){nav a{margin:0 16px 0 0}.hero{padding:22px 14px}}
</style>
</head>
<body>
<header>
  <div class="bar">
    <a class="logo" href="#home">Info<span>Data</span></a>
    <nav aria-label="Основное меню">
      <a href="#home" data-nav="home">Главная</a>
      <a href="#contacts" data-nav="contacts">Контакты и автор</a>
    </nav>
  </div>
</header>

<main>

<!-- ГЛАВНАЯ -->
<section class="page" id="home">
  <div class="hero">
    <h1>InfoData</h1>
    <p class="slogan"><span>Данные, таблицы, системы: от ячейки до информационной системы</span></p>
  </div>
  <p class="task">Творческое задание «Сайт-портфолио». Учебный сайт студента гр. ДМЕ 261 Януш Артур Юрьевич</p>
  <ul class="cards">
    <li><a href="#tables"><b>Электронные таблицы</b><small>Что это и какие программы существуют</small></a></li>
    <li><a href="#storage"><b>Хранение и обработка данных</b><small>Базы данных и хранилища данных</small></a></li>
    <li><a href="#dbtypes"><b>Типы баз данных</b><small>Классификация и примеры реляционных БД</small></a></li>
    <li><a href="#is"><b>Информационные системы</b><small>Общая характеристика ИС</small></a></li>
  </ul>
</section>

<!-- 1. ТАБЛИЦЫ -->
<section class="page" id="tables">
  <a class="back" href="#home">← На главную</a>
  <h1>Работа с электронными таблицами</h1>
  <p class="lead">Электронная таблица — программа для хранения и обработки данных в виде таблицы из строк и столбцов.</p>
  <p>В ячейки вводят числа, текст и формулы. Если изменить исходные данные, результаты пересчитываются автоматически. Таблицы применяют для расчётов, анализа данных, построения диаграмм и сводных отчётов.</p>
  <h2>Примеры программных продуктов</h2>
  <table>
    <tr><th>Программа</th><th>Тип</th><th>Особенности</th></tr>
    <tr><td>Microsoft Excel</td><td>Платная (Microsoft 365)</td><td>Сводные таблицы, макросы, большое число функций</td></tr>
    <tr><td>Google Таблицы</td><td>Бесплатная, онлайн</td><td>Совместная работа в реальном времени, доступ из браузера</td></tr>
    <tr><td>LibreOffice Calc</td><td>Бесплатная, открытый код</td><td>Windows, Linux, macOS</td></tr>
    <tr><td>Apache OpenOffice Calc</td><td>Бесплатная, открытый код</td><td>Часть свободного офисного пакета</td></tr>
    <tr><td>МойОфис Таблица, Р7-Офис</td><td>Российские офисные пакеты</td><td>Работа с таблицами в отечественных пакетах</td></tr>
  </table>
  <div class="src"><b>Источники</b>
    <ul>
      <li><a href="https://ru.wikipedia.org/wiki/Электронная_таблица">ru.wikipedia.org — Электронная таблица</a></li>
      <li><a href="https://www.microsoft.com/ru-ru/microsoft-365/excel">microsoft.com — Excel</a></li>
      <li><a href="https://workspace.google.com/products/sheets/">workspace.google.com — Google Таблицы</a></li>
      <li><a href="https://www.libreoffice.org/discover/calc/">libreoffice.org — Calc</a></li>
    </ul>
  </div>
</section>

<!-- 2. ХРАНЕНИЕ -->
<section class="page" id="storage">
  <a class="back" href="#home">← На главную</a>
  <h1>Хранение и обработка данных</h1>
  <p class="lead">База данных (БД) — организованная совокупность взаимосвязанных данных, которые хранятся и обрабатываются по общим правилам.</p>
  <h2>Понятия</h2>
  <p><b>СУБД</b> (система управления базами данных) — программа для создания БД, доступа к данным и их защиты. Примеры: MySQL, PostgreSQL, Microsoft Access.</p>
  <p><b>Хранилище данных</b> (Data Warehouse) — предметно-ориентированная база, в которую собираются данные из разных источников. Её задача — анализ и отчётность, а не повседневная работа.</p>
  <h2>Основные операции с данными</h2>
  <p>Ввод, хранение, поиск, сортировка, изменение, удаление, анализ.</p>
  <h2>База данных и хранилище данных</h2>
  <table>
    <tr><th></th><th>База данных</th><th>Хранилище данных</th></tr>
    <tr><td>Назначение</td><td>Текущие операции: оформить заказ, оплатить</td><td>Аналитика и принятие решений</td></tr>
    <tr><td>Данные</td><td>Часто меняются</td><td>Накапливаются исторические данные</td></tr>
    <tr><td>Источники</td><td>Обычно одна система</td><td>Много систем</td></tr>
  </table>
  <div class="src"><b>Источники</b>
    <ul>
      <li><a href="https://ru.wikipedia.org/wiki/База_данных">ru.wikipedia.org — База данных</a></li>
      <li><a href="https://ru.wikipedia.org/wiki/Хранилище_данных">ru.wikipedia.org — Хранилище данных</a></li>
      <li><a href="https://ru.wikipedia.org/wiki/Система_управления_базами_данных">ru.wikipedia.org — СУБД</a></li>
    </ul>
  </div>
</section>

<!-- 3. ТИПЫ БД -->
<section class="page" id="dbtypes">
  <a class="back" href="#home">← На главную</a>
  <h1>Типы баз данных</h1>
  <h2>Классификация по модели данных</h2>
  <table>
    <tr><th>Тип</th><th>Как устроены данные</th></tr>
    <tr><td>Реляционные</td><td>Таблицы, связанные ключами; язык запросов SQL</td></tr>
    <tr><td>Иерархические</td><td>Древовидная структура «родитель — потомок»</td></tr>
    <tr><td>Сетевые</td><td>Записи связаны произвольными связями</td></tr>
    <tr><td>Объектно-ориентированные</td><td>Данные хранятся как объекты</td></tr>
    <tr><td>NoSQL</td><td>Документные, «ключ — значение», графовые; для больших объёмов и гибкой структуры (MongoDB, Redis)</td></tr>
  </table>
  <p>Есть и другие признаки: по расположению (локальные и распределённые), по числу пользователей (одно- и многопользовательские), по содержимому (фактографические и документальные).</p>
  <h2>Реляционные БД</h2>
  <p>Данные хранятся в таблицах. Строка — это запись, столбец — поле. Связь между таблицами задают первичный и внешний ключи.</p>
  <table>
    <tr><th>СУБД</th><th>Кратко</th></tr>
    <tr><td>MySQL</td><td>Популярная бесплатная СУБД, часто используется на сайтах</td></tr>
    <tr><td>PostgreSQL</td><td>Мощная свободная СУБД</td></tr>
    <tr><td>Oracle Database</td><td>Коммерческая, для крупных корпораций</td></tr>
    <tr><td>Microsoft SQL Server</td><td>Решение Microsoft для предприятий</td></tr>
    <tr><td>Microsoft Access</td><td>Настольная СУБД для небольших задач</td></tr>
    <tr><td>SQLite</td><td>Компактная встраиваемая БД, например в мобильных приложениях</td></tr>
  </table>
  <div class="src"><b>Источники</b>
    <ul>
      <li><a href="https://ru.wikipedia.org/wiki/Реляционная_СУБД">ru.wikipedia.org — Реляционная СУБД</a></li>
      <li><a href="https://www.postgresql.org/about/">postgresql.org — About</a></li>
      <li><a href="https://www.mysql.com/">mysql.com</a></li>
      <li><a href="https://www.oracle.com/database/what-is-database/">oracle.com — What is a database</a></li>
    </ul>
  </div>
</section>

<!-- 4. ИС -->
<section class="page" id="is">
  <a class="back" href="#home">← На главную</a>
  <h1>Информационные системы</h1>
  <p class="lead">Информационная система (ИС) — организационно упорядоченная совокупность информации, технических средств, программ и персонала для сбора, хранения, обработки и выдачи информации.</p>
  <h2>Состав ИС</h2>
  <ul>
    <li>технические средства;</li>
    <li>программное обеспечение;</li>
    <li>информационное обеспечение (данные, БД);</li>
    <li>организационное и правовое обеспечение;</li>
    <li>персонал.</li>
  </ul>
  <h2>Основные свойства</h2>
  <ul>
    <li>работает с большими объёмами данных;</li>
    <li>имеет структуру и подсистемы;</li>
    <li>может изменяться и развиваться;</li>
    <li>ориентирована на конечного пользователя;</li>
    <li>защищена от несанкционированного доступа.</li>
  </ul>
  <h2>Классификация</h2>
  <table>
    <tr><th>Признак</th><th>Виды</th></tr>
    <tr><td>Масштаб</td><td>Одиночные, групповые, корпоративные</td></tr>
    <tr><td>Сфера применения</td><td>Экономические, медицинские, образовательные, геоинформационные</td></tr>
    <tr><td>Архитектура</td><td>Настольные, клиент-сервер, веб-системы</td></tr>
  </table>
  <h2>Примеры</h2>
  <p>Система бронирования билетов, банковская система, электронный дневник и СДО, библиотечный каталог, ERP-системы (например, 1С:Предприятие), справочно-правовые системы (например, КонсультантПлюс).</p>
  <div class="src"><b>Источники</b>
    <ul>
      <li><a href="https://ru.wikipedia.org/wiki/Информационная_система">ru.wikipedia.org — Информационная система</a></li>
      <li><a href="https://www.consultant.ru/">consultant.ru — справочно-правовая система</a></li>
      <li><a href="https://v8.1c.ru/">v8.1c.ru — 1С:Предприятие</a></li>
    </ul>
  </div>
</section>

<!-- КОНТАКТЫ -->
<section class="page" id="contacts">
  <h1>Контакты и автор</h1>
  <div class="box">
    <p><b>Автор:</b> Януш Артур Юрьевич (Януш А.Ю.)</p>
    <p><b>Группа:</b> ДМЕ 261</p>
    <p><b>E-mail:</b> <a href="mailto:alileth467@gmail.com">alileth467@gmail.com</a></p>
    <p><b>Дата обновления сайта:</b> 10.12.2026</p>
  </div>
  
</section>

</main>
<footer>InfoData · учебный сайт студента гр. ДМЕ 261 Януш А.Ю. · обновлено 10.12.2026</footer>

<script>
(function(){
  var pages=document.querySelectorAll('.page'), links=document.querySelectorAll('nav a');
  function show(){
    var id=(location.hash||'#home').slice(1);
    if(!document.getElementById(id)) id='home';
    pages.forEach(function(p){p.classList.toggle('on',p.id===id)});
    links.forEach(function(a){a.classList.toggle('on',a.dataset.nav===id)});
    window.scrollTo(0,0);
  }
  window.addEventListener('hashchange',show);
  show();
})();
</script>
</body>
</html>
