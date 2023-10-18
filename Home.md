<p class="auto-cursor-target"><br /></p>
<table class="wrapped"><colgroup><col /><col /></colgroup>
<tbody>
<tr>
<th>Описание</th>
<td>
<p><span style="color: rgb(0,0,0);text-decoration: none;">Ошибка связана работой метода<strong> </strong><span style="color: rgb(0,0,0);"><strong>reject_to_mis</strong>&nbsp;</span>(передача информации по отмене нескомплектованного товара из клиентского заказа)</span><span style="color: rgb(0,0,0);text-decoration: none;">&nbsp;</span></p>
<p><span style="color: rgb(0,0,0);text-decoration: none;"><a href="https://space.samokat.ru/pages/viewpage.action?pageId=3856903000#id-%D0%9C%D0%BE%D0%BD%D0%B8%D1%82%D0%BE%D1%80%D0%B8%D0%BD%D0%B3%D1%81%D0%B5%D1%80%D0%B2%D0%B8%D1%81%D0%BE%D0%B2mcssorder(mcssorderreceiver,mcssorderprocessor,mcssordersender)%E2%80%94%D0%9A%D0%9C%E2%84%962864.-14">см.пример алерта</a></span></p></td></tr></tbody></table>
<h3><span style="color: rgb(0,0,0);text-decoration: none;">Последовательность действий</span></h3>
<p><span style="color: rgb(0,0,0);text-decoration: none;"><em><strong>Шаг_1.</strong></em><span>&nbsp;</span>Перейти в логи<span>&nbsp;</span><a class="external-link" rel="nofollow" href="https://kibana.goodsteam.tech/s/mcss-core/app/discover#/?_g=(filters:!(),refreshInterval:(pause:!t,value:0),time:(from:now%2Fd,to:now%2Fd))&amp;_a=(columns:!(message.jobName,message.requestID,message.shipmentID,message.msg,message.error,message.errorCode),filters:!((%27$state%27:(store:appState),meta:(alias:!n,disabled:!f,index:mcss-core,key:pod,negate:!f,params:(query:mcss-order-sender),type:phrase),query:(match_phrase:(pod:mcss-order-sender))),(%27$state%27:(store:appState),meta:(alias:!n,disabled:!f,index:mcss-core,key:message.level,negate:!f,params:(query:error),type:phrase),query:(match_phrase:(message.level:error))),(%27$state%27:(store:appState),meta:(alias:!n,disabled:!f,index:mcss-core,key:message.jobName,negate:!f,params:(query:order_sender_reject_to_mis),type:phrase),query:(match_phrase:(message.jobName:order_sender_reject_to_mis)))),index:mcss-core,interval:auto,query:(language:kuery,query:%27%27),sort:!(!(%27@timestamp%27,desc)))">по ссылке<span>&nbsp;</span></a>и проверить наличие проблемы.</span></p>
<p><span class="confluence-embedded-file-wrapper confluence-embedded-manual-size"><ac:image ac:width="800"><ri:attachment ri:filename="image2023-10-6_12-20-7-.png" /></ac:image></span></p>
<p><em><span style="color: rgb(0,0,0);text-decoration: none;">Пример графика получения ошибок</span></em></p>
<p><span style="color: rgb(0,0,0);text-decoration: none;"><em><strong>Шаг_2.</strong></em><span>&nbsp;</span>При наличии проблемы определить тип ошибки. Возможны следующие варианты ошибок:</span></p>
<ol>
<li><span style="color: rgb(0,0,0);text-decoration: none;">MCS-521 - Внешняя ошибка сервиса MIS:</span><br />
<ol>
<li><em><span style="color: rgb(52,55,65);">calling MIS order reject API: calling MIS API: calling <a href="http://api-http.prod.goods.local/api/market/v1/orderService/order/reject">http://api-http.prod.goods.local/api/market/v1/orderService/order/reject</a>: got 502 HTTP code (body: &lt;html&gt; &lt;head&gt;&lt;title&gt;502 Bad Gateway&lt;/title&gt;&lt;/head&gt; &lt;body&gt; &lt;center&gt;&lt;h1&gt;502 Bad Gateway&lt;/h1&gt;&lt;/center&gt; &lt;hr&gt;&lt;center&gt;nginx&lt;/center&gt; &lt;/body&gt; &lt;/html&gt; )</span></em></li>
<li><em>calling MIS order reject API: calling MIS API: calling<span>&nbsp;</span><a class="external-link" href="http://api-http.prod.goods.local/api/market/v1/orderService/order/reject" rel="nofollow">http://api-http.prod.goods.local/api/market/v1/orderService/order/reject</a>: got 500 HTTP code (body: {&quot;meta&quot;:{},&quot;success&quot;:0,&quot;error&quot;</em></li>
<li><em>calling MIS order reject API: unmarshalling response: parse error: expected [ near offset *** of 'error'</em></li></ol></li>
<li><span style="color: rgb(23,43,77);">MCS-401 - Внутренняя ошибка</span>
<ol>
<li><em>got 0 not retryable sends</em></li></ol></li>
<li><span class="globalFilterLabel__value" style="color: rgb(52,55,65);">Неопределенная ошибка:</span><br />
<ol>
<li><em><span style="color: rgb(52,55,65);">making raw call: Post &quot;<a href="http://api-http.prod.goods.local/api/market/v1/orderService/order/reject">http://api-http.prod.goods.local/api/market/v1/orderService/order/reject</a>&quot;: read tcp ***: read: connection reset by peer</span></em></li></ol></li></ol>
<p><em><span style="color: rgb(0,0,0);text-decoration: none;"><strong>Шаг_3.<span>&nbsp;</span></strong></span><span style="color: rgb(0,0,0);text-decoration: none;">В зависимости от типа ошибки, обратитесь в соответсвующую команду поддержки/разработки.</span></em></p>
<table class="fixed-width wrapped"><colgroup><col style="width: 37.0px;" /><col style="width: 254.0px;" /><col style="width: 203.0px;" /><col style="width: 930.0px;" /><col style="width: 125.0px;" /></colgroup>
<thead>
<tr>
<th style="text-align: left;">
<p>№</p></th>
<th style="text-align: left;">
<p>Тип ошибки</p></th>
<th style="text-align: left;">
<p>Команда</p></th>
<th style="text-align: left;">
<p><span style="color: rgb(23,43,77);">Каналы связи</span></p></th>
<th style="text-align: left;">
<p><span style="color: rgb(23,43,77);">Контактные лица</span></p></th></tr></thead>
<tbody>
<tr>
<td style="text-align: left;">1</td>
<td style="text-align: left;"><span style="color: rgb(0,0,0);text-decoration: none;">MCS-521 - Внешняя ошибка сервиса MIS</span></td>
<td style="text-align: left;"><span style="color: rgb(23,43,77);">Поддержка MIS</span></td>
<td style="text-align: left;">
<ol>
<li><span style="color: rgb(255,102,0);">Обращение к Контактному лицу</span>
<ol>
<li><span style="color: rgb(255,102,0);">Напишите сообщение в Telegram/RoketChat &lt;Контактному лицу&gt; с кратким описанием проблемы</span></li></ol></li></ol></td>
<td style="text-align: left;"><br /></td></tr>
<tr>
<td style="text-align: left;">2</td>
<td style="text-align: left;">MCS-401 - Внутренняя ошибка</td>
<td style="text-align: left;"><span style="color: rgb(23,43,77);">Поддержка MIS</span></td>
<td style="text-align: left;">
<ol style="text-align: left;">
<li><span style="color: rgb(255,102,0);">Обращение к Контактному лицу</span>
<ol>
<li><span style="color: rgb(255,102,0);">Напишите сообщение в Telegram/RoketChat &lt;Контактному лицу&gt; с кратким описанием проблемы</span></li></ol></li></ol></td>
<td style="text-align: left;"><span style="color: rgb(0,0,0);"><br /></span></td></tr>
<tr>
<td style="text-align: left;">3</td>
<td style="text-align: left;"><span class="globalFilterLabel__value" style="color: rgb(52,55,65);">Неопределенная ошибка</span></td>
<td style="text-align: left;"><span style="color: rgb(23,43,77);">Поддержка MIS</span></td>
<td style="text-align: left;">
<ol style="text-align: left;">
<li><span style="color: rgb(255,102,0);">Обращение к Контактному лицу</span>
<ol>
<li><span style="color: rgb(255,102,0);">Напишите сообщение в Telegram/RoketChat &lt;Контактному лицу&gt; с кратким описанием проблемы</span></li></ol></li></ol></td>
<td style="text-align: left;"><span style="color: rgb(0,0,0);"><br /></span></td></tr></tbody></table>
<p class="auto-cursor-target"><br /></p>