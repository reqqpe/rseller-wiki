---
icon: message
---

# Список действий в менюшках



<table><thead><tr><th>Действие</th><th>Описание</th><th>Где можно использовать</th></tr></thead><tbody><tr><td><pre><code>[console]
</code></pre></td><td>Выполняет действие от имени консоли</td><td>Во всех менюшках</td></tr><tr><td><pre><code>[player]
</code></pre></td><td>Выполняет действие от имени игрока</td><td>Во всех менюшках</td></tr><tr><td><pre><code>[text]
</code></pre></td><td>Отправляет текст игроку</td><td>Во всех менюшках</td></tr><tr><td><pre><code>[opengui]
</code></pre></td><td>Открывает, то или иное меню<br>(Это ни как не связанно с deluxemenus, это собственная система)<br>Список возможных меню:<br>1. autoSellGUI<br>2. mainGUI</td><td>Во всех менюшках</td></tr><tr><td><pre><code>[close]
</code></pre></td><td>Закрыть меню</td><td>Во всех менюшках</td></tr><tr><td><pre><code>[sell]
</code></pre></td><td>Вызывает метод скупки инвентаря</td><td>Только в mainGUI</td></tr><tr><td><pre><code>[next_page]
</code></pre></td><td>Следующая страница</td><td>Только в autoSellGUI</td></tr><tr><td><pre><code>[prev_page]
</code></pre></td><td>Предыдущая страница</td><td>Только в autoSellGUI</td></tr><tr><td><pre><code>[switch_category]
</code></pre></td><td>Сменить категорию<br>Пример:<br>следующия категория [switch_category] +1<br>предыдущая категория<br>[switch_category] -1<br><br>и т.п.</td><td>Только в autoSellGUI</td></tr><tr><td><pre><code>[set_category]
</code></pre></td><td>Установить категорию<br>[set_category] example<br>у станавливает категорию example</td><td>Только в autoSellGUI</td></tr><tr><td></td><td></td><td></td></tr></tbody></table>

