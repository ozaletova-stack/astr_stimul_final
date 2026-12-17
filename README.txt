Кейс СТИМУЛ — Астраханский онкодиспансер.

index.html — автономная версия страницы; в HEAD уже установлен meta robots noindex, nofollow.
embed.html — фрагмент для вставки в CMS; он предназначен для размещения внутри контейнера страницы.
assets — локальные изображения, CSS и JS.

ВАЖНО ДЛЯ ПУБЛИКАЦИИ: при интеграции embed.html обязательно добавить содержимое файла noindex-head.html в HEAD страницы CMS:
<meta name="robots" content="noindex, nofollow">
Без этого метатега noindex автономного index.html не переносится на страницу сайта.
