Auction & Labor Stats 1.11.5 (formerly Auction Income) - ArcheAge Classic addon
=============================================================================
Авторы / Authors: Ako/Defou1t

[RU] Считает доход с продажи на аукционе ТОЛЬКО тех предметов, которые вы
выбрали (например, Weapon/Armor/Accessory Regrade Scroll), и расходы на
покупку выбранных предметов (например, Blank Regrade Scroll). Остальные
деньги на балансе в статистику не попадают.

УСТАНОВКА
1. Распакуйте архив в папку аддонов:
   Документы\AAClassic\Addon\
   Должно получиться: Документы\AAClassic\Addon\AuctionIncome\main.lua
   (папка AuctionIncome должна лежать рядом с addons.txt и другими аддонами;
   если "Документы" синхронизируются с OneDrive - это OneDrive\Documents).
2. В игре откройте окно Addons и включите "Auction Income"
   (или допишите строку AuctionIncome в Addon\addons.txt и перезапустите игру).
3. На экране появится кнопка "Auction $" (Shift + перетаскивание - сдвинуть).
   Если клиент даёт аддонам доступ к окну почты, такая же кнопка будет
   в почте, справа от трёх кнопок внизу.

КАК ПОЛЬЗОВАТЬСЯ
- Selling / Buying - два отдельных списка: что вы продаёте и что покупаете.
- Перетащите предмет из сумки на пустую ячейку (или возьмите его на курсор и
  кликните по ячейке). Правый клик по ячейке - убрать предмет из списка
  (история остаётся).
- Кнопка On/Off в строке предмета: Off - предмет не входит в итоги, но остаётся
  в списке и его продажи/покупки продолжают записываться; On - вернуть в итоги.
- Кнопки "-" и "+" рядом с "Slots" меняют число ячеек (1-24). "-" убирает
  только пустую последнюю ячейку. Если ячейки кончились, при добавлении
  предмета новая ячейка появится сама.
- Таблица сверху (сегодня, 7 дней, 30 дней, весь текущий период):
    Received  - получено из почты за проданные предметы;
    In mail   - продано, но деньги ещё не забраны;
    Spent     - потрачено на покупки;
    Lost fees - залоги непроданных лотов;
    Net       - Received минус Spent минус Lost fees.
- "Item IDs / Debug": положите предмет в ячейку - покажет его ID; "Scan bag"
  выводит ID всего в сумке, "+" добавляет предмет в открытый список.
- Ручной ввод внизу: продажа/покупка, которую аддон не увидел. Если покупка на
  ту же сумму ждёт в очереди "auction buys still in mail", она оттуда уходит
  и запись получает дату покупки.
- "New period" (нажать два раза в течение 5 секунд) - закрыть текущий период
  в архив и начать подсчёт заново. Списки предметов, лоты на аукционе и
  деньги, ещё лежащие в почте, переходят в новый период. "Archives" - список
  прошлых периодов с итогами (записи каждого периода - в файле
  Addon\auction_income_archive_*.lua). В окне Archives: X - удалить период,
  Clear all - удалить все (оба - двойным нажатием в течение 5 секунд).

КАЛЬКУЛЯТОР ОЧКОВ РАБОТЫ (кнопка "Labor" в главном окне)
- Ничего нажимать не нужно: аддон пишет всю игру и сам делит её на записи
  по занятию = профессия + вид добычи. Например: "Logging (bundle)" (пеньки),
  "Alchemy" (сбор жеод), "Alchemy (craft)" (шарды в поинты), "Mining (loot)",
  "Fishing" (у рыбалки на червя профессии нет - узнаётся по улову).
  Сменили занятие - прошлая запись сохраняется, начинается новая.
- В запись идут: ОР, время, предметы, полученные в течение 8 секунд после
  траты ОР (+), и израсходованные на это действие (-: материалы крафта, черви).
  Лут с мобов, награды заданий и купленное у торговца не считаются.
- Подожжённые под жеодой пеньки ждут следующего сбора жеод (Alchemy), вода
  (Auroria Mineral Water Pack), вылитая на акхиумное дерево, - следующего
  сбора деревьев (Gathering); там они входят в затраты (строка над итогом
  показывает, что ждёт). Пак на спине - не расход и не добыча.
- Оплата паков по почте (золото - его получение стоит 1 ОР Commerce,
  Charcoal Stabilizer, Dragon Essence Stabilizer) сама дописывается в
  последнюю запись с паками (Commerce) и не прерывает текущее занятие.
- Предметы, потраченные без ОР (поинты на заточку, монеты фестиваля),
  ни в какую запись не попадают.
- Трата ОР без профессии и без добычи (например спортивная рыбалка, -18)
  начинает свою запись "Labor (18 LP)" - переименуйте её в Name.
- Время: от первой траты ОР; дорога к следующему занятию относится к нему;
  через 10 минут без трат ОР время не идёт (АФК).
- Все поля можно править: имя записи, LP, Gold +/- (например оплата паков),
  а у каждой строки - количество (0 = убрать строку) и цена 1 штуки в золоте.
  Поменяйте нужное и нажмите Save. Цена запоминается для всех записей.
  Цену и золото можно писать так: 0.04 или 0,04 или 4s или 1g 20s или -47.
  Пустая цена + Save - убрать свою цену.
- Рыночные цены: дважды кликните update-prices.cmd в папке аддона (игра может
  быть запущена) - скачаются средние цены аукциона за 7 дней с sermeatball.com
  в Addon\auction_income_market.lua; в окне нажмите Market. Порядок цен:
  своя (set) -> рынок (market) -> ваши покупки/продажи на аукционе.
- Золото, выпавшее сразу с тратой ОР (открытие кошельков, Larceny),
  добавляется в Gold +/- записи.
- Don't track - больше не записывать занятие выбранной записи (мусорные
  действия); текущая запись при этом выбрасывается (2 клика). Track again -
  вернуть. Список отключённых виден над итогом.
- Счётчик действий (1.11.1): в строке записи и над полями видно, сколько
  действий в ней: "Commerce  22 packs" (сдано паков, с названиями паков -
  "22 packs: Rokhala Aged Cheese x22"), "Alchemy  140 geodes" (жеоды),
  "Logging  35 trees" (деревья), "Logging (bundle)  12 stumps", "Larceny (open)
  8 opened", "Alchemy (use)  40 uses", "Fishing  15 fish", "... crafts".
  В View: by activity - сумма по всем записям занятия.
  Старые записи "(task 39)/(task 40)" называются "(use)", "(task 41)" - "(open)".
- В View: by activity кнопка Items показывает все предметы занятия: сколько
  в среднем за одно действие и за 100 ОР (например шарды и поинты с жеоды).
- Edit у сохранённой записи - открыть её для правки (Done - назад к текущей).
  Так дописывается оплата паков через 6-8 часов (Gold +/-).
- View: лучшие по цене 1 ОР / новые сверху / по занятиям (сумма записей с
  одинаковым именем - что выгоднее за 1 ОР). "<" ">" - страницы.
- Tracking: ON/OFF - пауза. Split: auto / manual - в manual одна запись идёт,
  пока не нажмёте New record. New record - закрыть текущую запись сейчас.
  Discard - выбросить текущую (2 клика), X - удалить сохранённую (2 клика).

FISH TRACKER (кнопка "Fish: On/Off" в главном окне; до 1.10.0 был в Raid & Fish
Tools, основан на Fish Track Reborn v2.2 by Wagasez, inspired by Usb)
- Возьмите рыбу в цель (Marlin, Tuna, Sailfish, Sturgeon, Sunfish, Carp, Eel,
  Arowana, ...) - под ней иконка её действия с таймером и Strength Contest.
  Вторая такая же панель (W) - под наблюдаемой целью (watch target).
- Рыбы с номером 1-9 (sign) после смерти получают таймер 150 с по центру
  экрана; Owner's Mark на вашей лодке - свой таймер там же.
- Нагрузка минимальная: каждый кадр двигается только позиция показанной
  панели (и только если сместилась на пиксель), баффы и таймеры - 10 раз в
  секунду, номера рыб - 2 раза в секунду; без рыбы в цели - почти ничего.
  "Fish: Off" - не делает вообще ничего. Ошибка внутри трекера выключает
  только его до перезапуска, остальной аддон работает.

ПАНЕЛЬ РЕГРЕЙДА (1.11.0; кнопка "Regrade: On/Off" внизу главного окна)
- Откройте окно улучшения (вкладка регрейда) - справа от него панель с
  ценами того, что лежит в слотах: предмет, свиток, талисман (charm). Ниже:
  золото за попытку, сумма предмет + свиток + талисман и цена одной попытки
  (свиток + талисман + золото).
- Цены: своя -> последняя цена на аукционе -> средняя за 7 дней (обе с
  sermeatball.com: update-prices.cmd в папке аддона, затем перезагрузка аддона
  или кнопка Market в окне Labor). У снаряжения на sermeatball одна цена на
  все грейды - впишите свою цену в поле и нажмите "Save prices" (пустое поле -
  вернуть рыночную). Свои цены общие с калькулятором ОР.
- Таблица попыток, пока окно открыто: номер, грейд было -> стало, результат
  (Success, Great success, Fail, Downgrade, Break) и цена попытки; сверху -
  итог по результатам и сколько потрачено. Закрыли окно - таблица очищается.

КАК ЭТО РАБОТАЕТ
- Выставление лота: аддон запоминает предмет, количество и залог (1% цены).
- Продажа: игра присылает событие о проданном лоте (имя и цена), количество
  берётся из выставленного лота. Когда вы забираете деньги из почты, аддон
  сопоставляет пришедшую сумму с этой продажей (цена минус комиссия аукциона
  плюс возврат залога) и записывает точную сумму и время получения.
- Непроданный лот: когда предмет возвращается по почте, его залог
  записывается в Lost fees.
- Покупка на аукционе: деньги списались и сразу пришло письмо - это покупка;
  когда предмет из списка забирается из почты, ему присваивается эта сумма
  (с датой покупки). Покупка у торговца: деньги списались и предмет сразу
  появился в сумке.

ОГРАНИЧЕНИЯ
- Продажи, случившиеся пока вы не в игре, аддон не видит (аддонам недоступно
  содержимое почты). Добавьте их вручную.
- Количество известно только для лотов, выставленных при включённом аддоне;
  более старые лоты записываются как x1 (сумма при этом верная).
- Перезагрузка аддона через окно Addons оставляет в памяти старую копию; с
  версии 1.5.0 она отключается сама. После обновления с версии ниже 1.5.0
  один раз перезапустите игру.

ОБНОВЛЕНИЕ
Дважды кликните update-addons.cmd в папке аддона: скачает последние версии
Auction Income и Raid Tools (только установленные), сначала сохранив
копию в Addon\_backups\<дата>. Записи хранятся вне папки аддона и не
затираются. Можно и вручную: распаковать новую версию поверх.

ДАННЫЕ
Статистика хранится в Документы\AAClassic\Addon\auction_income_data.lua:
записи аукциона пишутся сразу, калькулятор ОР - раз в 15 секунд. Она переживает перезапуск игры и
обновление аддона (файл лежит вне папки аддона). Чтобы начать с нуля -
удалите этот файл при выключенной игре.


[EN] Counts auction income ONLY for the items you pick (e.g. Regrade
Scrolls) and spending on the items you buy (e.g. Blank Regrade Scroll);
the rest of your gold is ignored.

Install: unzip into Documents\AAClassic\Addon\ (you should get
Addon\AuctionIncome\main.lua next to addons.txt), enable "Auction Income" in
the in-game Addons window, click the "Auction $" button (Shift-drag moves it);
if the client lets addons reach the mailbox, the same button sits next to its
bottom buttons.

Fish Tracker: "Fish: On/Off" in the main window. Target a fish to see its
action and Strength Contest buffs with timers under it (W = watch target),
150 s countdowns for dead marked fish and your boat's Owner's Mark. Only the
overlay position is updated every frame; buffs 10 times a second.

1.11.2: right-click on a slot removes the item again; the 1c-a-piece fee
for taking a mail attachment is no longer recorded as a shop purchase (the
auction purchase waiting for that mail gets the item); a new archive never
reuses the file of a kept one.

Labor action counts (1.11.1): every labor record and its row show how many
actions it holds - "Commerce  22 packs: Rokhala Aged Cheese x22" (packs turned
in, with their names), "Alchemy  140 geodes", "Logging  35 trees", "Larceny
(open)  8 opened", "Alchemy (use)  40 uses", "Fishing  15 fish"; View: by
activity sums them. Records named "(task 39)/(task 40)" become "(use)",
"(task 41)" becomes "(open)". "Sold an item.[pack]" is no auction sale.

Regrade panel (1.11.0): "Regrade: On/Off" in the main window. Beside the
Enchant window (regrade tab): auction prices of the item, scroll and charm in
its slots, gold per try, item + scroll + charm, and the cost of one try.
Prices: your own -> latest auction price -> 7-day average (sermeatball.com,
update-prices.cmd). Gear has one market price for all grades: type your own
and press "Save prices" (an empty box goes back to the market price). A table
of the tries made while the window is open (grade before -> after, result,
cost) is cleared when it closes.

Use: Selling / Buying switch the list. "New period" (click twice within 5 s) archives the current statistics and starts over; "Archives" lists past periods. Drag a bag item onto a slot to track
it, right-click a slot to stop. "-" / "+" change the number of slots
(1-24; "-" only removes an empty last slot). "Item IDs / Debug" shows item IDs.
Totals: Received, In mail, Spent, Lost fees (deposits of unsold lots), Net.

Detection: listing records item, count and deposit (1% of the price); a sale
comes from the client's auction-sold event, takes its count from the lot and
is matched to the money taken from mail; an unsold lot returned by mail adds
its deposit to Lost fees. Auction purchases are a spend followed by a new
mail, paired with the tracked item when it is taken from the mail.
Limits: sales made while you are offline are not seen (add them manually).
After updating from a version below 1.5.0, restart the game once.

Data: Documents\AAClassic\Addon\auction_income_data.lua (auction records
saved at once, the labor calculator every 15 s); it survives game restarts and addon updates. Delete it (game closed)
to reset.
