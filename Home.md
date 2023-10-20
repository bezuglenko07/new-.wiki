
<p><ac:structured-macro ac:name="toc" ac:schema-version="1" ac:macro-id="0245a5e6-3bda-47a3-9a60-74ab063da54b"><ac:parameter ac:name="maxLevel">2</ac:parameter></ac:structured-macro></p>
<h1>Общие сведения</h1>
<p>В данном документе представлено описание информационного обмена между сервисами СММ и ИС 2P оператора.</p>
<h2>Протоколы передачи</h2>
<ul>
<li>API СММ<span>&nbsp;</span><span style="color: rgb(23,43,77);">реализовано по протоколу HTTP 1.1.</span></li>
<li><span style="color: rgb(23,43,77);">Передача файлов в рамках документооборота в СММ осуществляется по протоколу SFTP.</span></li></ul>
<h2>Формат данных</h2>
<p>Для взаимодействия c сервисом СММ по <span style="color: rgb(23,43,77);">HTTP</span> API тип данных запроса и ответа &mdash; JSON. В этом случае при наличии тела запроса в заголовке<span>&nbsp;</span><em>Content-Type</em><span>&nbsp;</span>необходимо указывать значение&nbsp;<em>application/json</em>.<span><br /></span></p>
<p>Для взаимодействия по SFTP формат передаваемых файлов &mdash; PDF.</p>
<h2>Аутентификация и авторизация</h2>
<p><strong>Обращение к сервису СММ</strong></p><ac:structured-macro ac:name="note" ac:schema-version="1" ac:macro-id="44f1018d-2f57-42b1-85da-71c01b2ee066"><ac:rich-text-body>
<p><span style="color: rgb(33,33,33);"><span>&nbsp;</span>Доступ <span style="color: rgb(0,0,0);">к сервису СММ ограничивается по ip-адресам</span>. Перед началом работы <span style="color: rgb(0,0,0);">2P оператору необходимо предоставить список ip-адресов, с которых планируется отправка запросов (для добавления в whitelist)..</span></span></p></ac:rich-text-body></ac:structured-macro>
<p><span style="color: rgb(0,0,0);">Для обращения к сервису СММ используется тип авторизации <span style="color: rgb(51,51,51);">Basic Auth.</span></span></p><ac:structured-macro ac:name="info" ac:schema-version="1" ac:macro-id="8eefb9bf-aecb-4ca0-bd4d-3eb11a9ea556"><ac:rich-text-body>
<p>2P оператор получает свои персональные <span style="color: rgb(51,51,51);">username и password</span> после регистрации.&nbsp; В дальнейшем для обращения к сервису СММ необходимо передавать <span style="color: rgb(0,0,0);">в заголовке запроса Authorization </span>пару <span style="color: rgb(51,51,51);">username:password.</span></p></ac:rich-text-body></ac:structured-macro>
<p class="auto-cursor-target"><br /></p>
<p><u><em><span style="color: rgb(0,0,0);"><span class="auto-cursor-target" style="color: rgb(51,51,51);">Хосты сервисов СММ</span></span></em></u></p>
<table class="wrapped"><colgroup><col /><col /></colgroup>
<tbody>
<tr>
<th scope="col">Контур</th>
<th scope="col">Хост</th></tr>
<tr>
<td>Прод</td>
<td><span style="color: rgb(219,222,225);"> </span><a title="http://apint.megamarket.tech/" style="text-decoration: underline;text-align: left;" href="http://apint.megamarket.tech/"><span>http://apint.megamarket.tech/</span></a></td></tr>
<tr>
<td>Тест</td>
<td><a href="http://apint-test.megamarket.tech/" style="text-decoration: underline;text-align: left;" title="http://apint-test.megamarket.tech/"><span>http://apint-test.megamarket.tech/</span></a></td></tr></tbody></table>
<p><br /></p>
<p><strong>Обращение к сервису 2P оператора</strong></p><ac:structured-macro ac:name="note" ac:schema-version="1" ac:macro-id="b5a3cb4f-8e25-44d5-bbb8-b371e634cf99"><ac:rich-text-body>
<p><span style="color: rgb(33,33,33);"><span>&nbsp;<span style="color: rgb(0,0,0);">Для обращения к сервису 2P оператора аутентификация должна проходить по схеме OAuth2.0 с grant_type равным client_credentials.</span></span></span></p>
<p><span style="color: rgb(33,33,33);"><span><span style="color: rgb(0,0,0);">Для авторизации запросов <span style="color: rgb(33,33,33);"><span style="color: rgb(0,0,0);">в заголовке Authorization </span></span>необходимо передавать токен доступа c типом Bearer (время жизни токена =300 сек).</span></span></span></p></ac:rich-text-body></ac:structured-macro>
<h2>Ошибки обработки запросов</h2>
<p><span style="color: rgb(23,43,77);">В случае ошибки при обработке запроса к методу API в теле ответа возвращается объект<span>&nbsp;Error.</span></span></p>
<h1>&nbsp;Аутентификация и авторизация</h1>
<h2>Получение Access Token для обращения к API 2P оператора</h2>
<p><span><ac:structured-macro ac:name="include" ac:schema-version="1" ac:macro-id="026824ce-fd29-4fe6-a785-e8ee7e3e734b"><ac:parameter ac:name=""><ac:link><ri:page ri:content-title="Получение Access Token для обращения к API&nbsp;2P оператора" /></ac:link></ac:parameter></ac:structured-macro></span></p>
<h1>1.&nbsp;Подключение мерчанта к ФФ</h1>
<h2>1.1. Создание контрагента<span>&nbsp;</span></h2>
<p><span><ac:structured-macro ac:name="include" ac:schema-version="1" ac:macro-id="0d6b5fdb-9736-4f0f-8827-e43f6f5ab77e"><ac:parameter ac:name=""><ac:link><ri:page ri:content-title="Создание контрагента" /></ac:link></ac:parameter></ac:structured-macro></span></p>
<h1>2. Поставка товаров на склад</h1>
<h2>2.1. Создание новой поставки товаров на склад</h2>
<p><span><ac:structured-macro ac:name="include" ac:schema-version="1" ac:macro-id="b3d3afda-721d-4f6a-b0cb-896b1800ae5c"><ac:parameter ac:name=""><ac:link><ri:page ri:content-title="Создание новой поставки товаров на склад" /></ac:link></ac:parameter></ac:structured-macro></span></p>
<h2>2.2. Создание товара<span>&nbsp;</span></h2>
<p><span><ac:structured-macro ac:name="include" ac:schema-version="1" ac:macro-id="2a9b293e-8ff7-4105-9bfa-a7c4736833bb"><ac:parameter ac:name=""><ac:link><ri:page ri:content-title="Создание товара" /></ac:link></ac:parameter></ac:structured-macro></span></p>
<h2>2.3. Обновление заявки на поставку товаров на склад<span>&nbsp;</span></h2>
<p><span><ac:structured-macro ac:name="include" ac:schema-version="1" ac:macro-id="5b836da7-4116-4991-ae26-140f28510a2a"><ac:parameter ac:name=""><ac:link><ri:page ri:content-title="Обновление заявки на поставку товаров на склад" /></ac:link></ac:parameter></ac:structured-macro></span></p>
<h2>2.4. Обновление товара<span>&nbsp;</span></h2>
<p><span><ac:structured-macro ac:name="include" ac:schema-version="1" ac:macro-id="baaa4448-458b-4b2c-b8f2-e78225d51207"><ac:parameter ac:name=""><ac:link><ri:page ri:content-title="Обновление товара" /></ac:link></ac:parameter></ac:structured-macro></span></p>
<h2>2.5. Отмена заявки на поставку товаров на склад<span>&nbsp;</span></h2>
<p><span><ac:structured-macro ac:name="include" ac:schema-version="1" ac:macro-id="55e0dc89-4f63-4896-8956-e5122224b86a"><ac:parameter ac:name=""><ac:link><ri:page ri:content-title="Отмена заявки на поставку товаров на склад" /></ac:link></ac:parameter></ac:structured-macro></span></p>
<h2>2.6. Получение данных о ГМ (этикетки)<span>&nbsp;</span></h2>
<p><span><ac:structured-macro ac:name="include" ac:schema-version="1" ac:macro-id="5ea1bdc6-98bc-4d75-8cf4-8452826ea2fa"><ac:parameter ac:name=""><ac:link><ri:page ri:content-title="Формирование информации о ГМ на стороне оператора" /></ac:link></ac:parameter></ac:structured-macro></span></p>
<h2>2.7. Получение событий по поставкам<span>&nbsp;</span></h2>
<p><span><ac:structured-macro ac:name="include" ac:schema-version="1" ac:macro-id="090b92e0-1d7d-4f04-bdbe-73e463b64fdb"><ac:parameter ac:name=""><ac:link><ri:page ri:content-title="Получение событий по поставкам" /></ac:link></ac:parameter></ac:structured-macro></span></p>
<h2>2.8. Получение событий по товарам</h2>
<p><span><ac:structured-macro ac:name="include" ac:schema-version="1" ac:macro-id="a9016754-97dc-44e1-ba51-b458ec49dffe"><ac:parameter ac:name=""><ac:link><ri:page ri:content-title="Получение событий по товарам" /></ac:link></ac:parameter></ac:structured-macro></span></p>
<h2>2.9. Создание пропуска на водителя к заявке на ввоз<span>&nbsp;</span></h2>
<p><span><ac:structured-macro ac:name="include" ac:schema-version="1" ac:macro-id="16b25c2a-037a-48fd-98c9-ede074b69af9"><ac:parameter ac:name=""><ac:link><ri:page ri:content-title="Создание пропуска на водителя к заявке на ввоз" /></ac:link></ac:parameter></ac:structured-macro></span></p>
<h1>3. Вывоз товаров со склада</h1>
<h2>3.1. Создание заявки на отгрузку товаров со склада<span>&nbsp;</span></h2>
<p><span><ac:structured-macro ac:name="include" ac:schema-version="1" ac:macro-id="7d54176f-68f0-420f-8abe-c0fd4c4f2848"><ac:parameter ac:name=""><ac:link><ri:page ri:content-title="Создание заявки на отгрузку товаров со склада" /></ac:link></ac:parameter></ac:structured-macro></span></p>
<h2>3.2. Обновление заявки на вывоз товара со склада</h2>
<p><span><ac:structured-macro ac:name="include" ac:schema-version="1" ac:macro-id="5285f83a-adbd-4ed4-aa06-abdbb1a7af90"><ac:parameter ac:name=""><ac:link><ri:page ri:content-title="Обновление заявки на вывоз товара со склада" /></ac:link></ac:parameter></ac:structured-macro></span></p>
<h2>3.3. Отмена заявки на вывоз товаров со склада<span>&nbsp;</span></h2>
<p><span><ac:structured-macro ac:name="include" ac:schema-version="1" ac:macro-id="ff78d266-088d-4c91-ac46-c933f7d333ec"><ac:parameter ac:name=""><ac:link><ri:page ri:content-title="Отмена заявки на вывоз товаров со склада" /></ac:link></ac:parameter></ac:structured-macro></span></p>
<h2>3.4. Получение событий по отгрузкам<span>&nbsp;</span><span>&nbsp;</span></h2>
<p><span><ac:structured-macro ac:name="include" ac:schema-version="1" ac:macro-id="53a23dbd-b1d6-4d71-ac6c-937273016361"><ac:parameter ac:name=""><ac:link><ri:page ri:content-title="Получение событий по отгрузкам" /></ac:link></ac:parameter></ac:structured-macro></span></p>
<h2>3.5. Создание пропуска на водителя к заявке на вывоз<span>&nbsp;</span></h2>
<p><span><ac:structured-macro ac:name="include" ac:schema-version="1" ac:macro-id="f7377811-024f-4ba0-9fe1-c3619bd8f09d"><ac:parameter ac:name=""><ac:link><ri:page ri:content-title="Создание пропуска на водителя к заявке на вывоз" /></ac:link></ac:parameter></ac:structured-macro></span></p>
<h1>4. Работа с возвратными поставками</h1>
<h2>4.1. Создание возвратной входящей поставки</h2>
<p><span><ac:structured-macro ac:name="include" ac:schema-version="1" ac:macro-id="7ebed10a-ddf5-4027-81b3-8000df26820e"><ac:parameter ac:name=""><ac:link><ri:page ri:content-title="Создание возвратной входящей поставки" /></ac:link></ac:parameter></ac:structured-macro></span></p>
<h2>4.2. Передача результата возвратной поставки</h2>
<p><span><ac:structured-macro ac:name="include" ac:schema-version="1" ac:macro-id="f5a63d27-75c6-468c-903d-db6739d9edd6"><ac:parameter ac:name=""><ac:link><ri:page ri:content-title="Создание пропуска на водителя к заявке на вывоз" /></ac:link></ac:parameter></ac:structured-macro></span></p>
<h1><span>5. Процессинг заказов</span></h1>
<h2><span>5.1. Создание заказа клиента</span></h2>
<p><span><ac:structured-macro ac:name="include" ac:schema-version="1" ac:macro-id="89db0a1c-df7a-43e0-ac12-66bb1d4d6fae"><ac:parameter ac:name=""><ac:link><ri:page ri:content-title="Создание заказа клиента" /></ac:link></ac:parameter></ac:structured-macro></span></p>
<h2>5.2. Подтверждение резерва товара по заказу</h2>
<p><span><ac:structured-macro ac:name="include" ac:schema-version="1" ac:macro-id="00485a0c-0386-4640-a006-22a75b8e6955"><ac:parameter ac:name=""><ac:link><ri:page ri:content-title="Подтверждение резерва товара по заказу" /></ac:link></ac:parameter></ac:structured-macro></span></p>
<h2>5.3. Подтверждение комплектации заказа</h2>
<p><span><ac:structured-macro ac:name="include" ac:schema-version="1" ac:macro-id="eb276969-0477-4d3f-9af8-e587e6e4e357"><ac:parameter ac:name=""><ac:link><ri:page ri:content-title="Подтверждение комплектации заказа" /></ac:link></ac:parameter></ac:structured-macro></span></p>
<h2>5.4. Подтверждение отгрузки заказа</h2>
<p><span><ac:structured-macro ac:name="include" ac:schema-version="1" ac:macro-id="1c237fff-0e9d-4bd9-a9dd-2df7ec4dca28"><ac:parameter ac:name=""><ac:link><ri:page ri:content-title="Подтверждение отгрузки заказа" /></ac:link></ac:parameter></ac:structured-macro></span></p>
<h2>5.5. Отмена заказа со стороны СММ</h2>
<p><span><ac:structured-macro ac:name="include" ac:schema-version="1" ac:macro-id="daf5a179-3af3-4202-85fc-82d13552a9f5"><ac:parameter ac:name=""><ac:link><ri:page ri:content-title="Отмена заказа со стороны СММ" /></ac:link></ac:parameter></ac:structured-macro></span></p>
<h2>5.6. Отмена заказа со стороны оператора&nbsp;</h2>
<p><span><ac:structured-macro ac:name="include" ac:schema-version="1" ac:macro-id="84203c8a-e13d-4d51-bf1c-1d34df88c18c"><ac:parameter ac:name=""><ac:link><ri:page ri:content-title="Отмена заказа со стороны оператора" /></ac:link></ac:parameter></ac:structured-macro></span></p>
<h1>6. Процессинг остатков</h1>
<h2>6.1. Запрос на выгрузку полных товарных остатков мерчанта на складе 2P оператора</h2>
<p><span><ac:structured-macro ac:name="include" ac:schema-version="1" ac:macro-id="1fe88fb2-5cd6-45ac-a68f-3157c189db0d"><ac:parameter ac:name=""><ac:link><ri:page ri:content-title="Запрос на выгрузку полных товарных остатков мерчанта на складе 2P оператора" /></ac:link></ac:parameter></ac:structured-macro></span></p>
<h2>6.2. Передача информации по товарным остаткам</h2>
<p><span><ac:structured-macro ac:name="include" ac:schema-version="1" ac:macro-id="b87aa124-fe96-477c-97c8-0633bc17e6f3"><ac:parameter ac:name=""><ac:link><ri:page ri:content-title="Передача информации по товарным остаткам" /></ac:link></ac:parameter></ac:structured-macro></span></p>
<h1>7. Тарификация</h1>
<h2>7.1. Передача начислений по услугам за хранение товаров</h2>
<p><span><ac:structured-macro ac:name="include" ac:schema-version="1" ac:macro-id="dc665266-0fcf-4431-bd8a-ddcd818e98fd"><ac:parameter ac:name=""><ac:link><ri:page ri:content-title="Передача начислений по услугам за хранение товаров" /></ac:link></ac:parameter></ac:structured-macro></span></p>
<h2>7.2. Передача начислений по услугам обработки заказов<span>&nbsp;</span></h2>
<p><span><ac:structured-macro ac:name="include" ac:schema-version="1" ac:macro-id="d9731e46-26b0-4da2-9767-c2a940337095"><ac:parameter ac:name=""><ac:link><ri:page ri:content-title="Передача начислений по услугам за хранение товаров" /></ac:link></ac:parameter></ac:structured-macro></span></p>
<h2>7.3. Передача начислений по услугам упаковки</h2>
<p><span><ac:structured-macro ac:name="include" ac:schema-version="1" ac:macro-id="ee0e9384-f23a-4ac9-9027-5a88fab6ef84"><ac:parameter ac:name=""><ac:link><ri:page ri:content-title="Передача начислений по услугам упаковки" /></ac:link></ac:parameter></ac:structured-macro></span></p>
<h1><span>8.&nbsp;</span>Документооборот</h1>
<h2>8.1. Отправка MX-1 (акт приёма-передачи)</h2>
<p><span><ac:structured-macro ac:name="include" ac:schema-version="1" ac:macro-id="70f2405e-3c03-427d-9302-901c605dff4b"><ac:parameter ac:name=""><ac:link><ri:page ri:content-title="Отправка MX-1 (акт приёма-передачи)" /></ac:link></ac:parameter></ac:structured-macro></span></p>
<h2>8.2. Отправка MX-3 (акт возврата)</h2>
<p><span><ac:structured-macro ac:name="include" ac:schema-version="1" ac:macro-id="f602c2eb-193a-4457-b712-18cedc8e8698"><ac:parameter ac:name=""><ac:link><ri:page ri:content-title="Отправка MX-3 (акт возврата)" /></ac:link></ac:parameter></ac:structured-macro></span></p>
<h2>8.3. Отправка ТОРГ-2 (акт о расхождениях)</h2>
<p><span><ac:structured-macro ac:name="include" ac:schema-version="1" ac:macro-id="fa54012a-7d42-4cf1-b446-a9b88765b885"><ac:parameter ac:name=""><ac:link><ri:page ri:content-title="Отправка ТОРГ-2 (акт о расхождениях)" /></ac:link></ac:parameter></ac:structured-macro></span></p>
<h2><span>&nbsp;</span></h2>