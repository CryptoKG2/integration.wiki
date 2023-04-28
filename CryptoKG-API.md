
<h2>Регистрация лида</h2>
<ol>
  <li>Предоставьте IP адреса серверов с которых будут отправляться лиды для добавления в вайтлист</li>
  <li>Придумайте юзернейм для своего аффилейта[ов] в формате Источник_Команда_Язык, например: Google_DreamTeam_EN</li>
  <li>Запросите токен доступа</li>
  <li>Отправьте POST запрос на эндпоинт <code>https://crm.cryptokg.org/api/v2/clients/create</code> в формате JSON, как показано ниже</li>
</ol>
<div>
<pre class="notranslate"><code>
{
  "email": "", 
  "password": "",
  "first_name": "",
  "last_name": "",
  "phone": "",
  "country_code": "",
  "token": "",
  "offer": "",
  "comment": "",
  "click_id": "",
  "postback_url": ""
}
</code></pre>
</div>
<p>В поле <code>token</code> указываем значение которое выдал представитель техотдела заказчика. В поле <code>offer</code> - юзернейм аффилейта. <code>country_code</code> - Двухбуквенный индекс страны, например US.</p>
<p>В поле <code>comment</code> пишем все дополнительные, не стандартизированные параметры, можно в формате HTML</p>
<p>Поля <code>click_id</code> и <code>postback_url</code> не обязательны, их заполняем если хотим получать оповещение о депозите. Так в поле <code>click_id</code> пишем id лида в трекере, а в <code>postback_url</code> адрес на который следует отправить запрос</p>
<p>Поле <code>password</code> хардкодим или генерируем. Этот пароль будет отправлен лиду на email и с ним он сможет выполнить вход в систему</p>

<h3>Пример реализации на PHP:</h3>
<div>
<pre><code>
/** If the site sends data in JSON format */
<p>// $data = file_get_contents('php://input');
// $payload = json_decode($data, true);
//
// $payload['password'] = "sTronGP@ssword99";
// $payload['country_code'] = "CA";
// $payload['token'] = "abcoz5egy8kmjtrslb67a5";
// $payload['offer'] = "Google_DreamTeam_EN";
// $payload['comment'] = $_SERVER['HTTP_HOST'];
// $payload['click_id'] = "ervmc635b0a9c0005b67f";
// $payload['pstback_url'] = "<a href="https://123.27.193.198/be28ad5/postback" rel="nofollow">https://123.27.193.198/be28ad5/postback</a>";</p>
<p>/** Else */</p>
<p>$payload = [
&nbsp; 'email' =&gt; $_POST['email'],
&nbsp; 'password' =&gt; "sTronGP@ssword99",
&nbsp; 'first_name' =&gt; $_POST['first_name'],
&nbsp; 'last_name' =&gt; $_POST['last_name'],
&nbsp; 'phone' =&gt; $_POST['phone'],
&nbsp; 'country_code' =&gt; 'CA',
&nbsp; 'token' =&gt; "abcoz5egy8kmjtrslb67a5",
&nbsp; 'offer' =&gt; "Google_DreamTeam_EN",
&nbsp; 'comment' =&gt; $_SERVER['HTTP_HOST'],
&nbsp; 'click_id' =&gt; "ervmc635b0a9c0005b67f",
&nbsp; 'postback_url' =&gt; "https://123.27.193.198/be28ad5/postback"
];</p>
<p>$curl = curl_init();</p>
<p>try {
&nbsp; $curl = curl_init();</p>
<p>&nbsp; curl_setopt_array($curl, [
&nbsp; &nbsp; CURLOPT_URL =&gt; "https://crm.cryptokg.org/api/v2/clients/create",
&nbsp; &nbsp; CURLOPT_RETURNTRANSFER =&gt; true,
&nbsp; &nbsp; CURLOPT_ENCODING =&gt; '',
&nbsp; &nbsp; CURLOPT_MAXREDIRS =&gt; 10,
&nbsp; &nbsp; CURLOPT_TIMEOUT =&gt; 0,
&nbsp; &nbsp; CURLOPT_FOLLOWLOCATION =&gt; true,
&nbsp; &nbsp; CURLOPT_HTTP_VERSION =&gt; CURL_HTTP_VERSION_1_1,
&nbsp; &nbsp; CURLOPT_CUSTOMREQUEST =&gt; 'POST',
&nbsp; &nbsp; CURLOPT_POSTFIELDS =&gt; json_encode($payload),
&nbsp; &nbsp; CURLOPT_HTTPHEADER =&gt; [
&nbsp; &nbsp; &nbsp; "Content-Type: application/json",
&nbsp; &nbsp; ],
&nbsp; ));</p>
<p>&nbsp; $response = curl_exec($curl);
&nbsp; curl_close($curl);</p>
<p>&nbsp; if (empty($response)) {
&nbsp; &nbsp; throw new \ErrorException("Can't make request");
&nbsp; }</p>
<p>&nbsp; print_r($response);
} catch (\ErrorException $exc) {
&nbsp; http_response_code(400);
}</p>
<p>?&gt;
</p></code></pre>
</div>

<h3>Пример ответа</h3>
<pre><code>
{
    "id": 145222,
    "email": "jack@Sparrow.io",
    "url": "https://trade.cryptokg.org/trade?token=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJodHRwczpcL1wvYXBpLmFscmVtLnh5elwvYXBpXC9hdXRoXC9sb2dpbiIsImlhdCI6MTY4MjY3NTA0MSwiZXhwIjoxNjgyODkxMDQxLCJuYmYiOjE2ODI2NzUwNDEsImp0aSI6IkZKWW4wdW5Wb2drUlhLMFUiLCJzdWIiOjg4OTUzLCJwcnYiOiI4N2UwYWYxZWY5ZmQxNTgxMmZkZWM5NzE1M2ExNGUwYjA0NzU0NmFhIn0.9IdIV4ZZMx9nL04UWMQ2Ky0-v2Lje4vie9UvN46xxxs&id=88953&client_id=145222&type=auto",
    "status": "new",
    "success": true
}
</code></pre>
<p>
После успешной регистрации система возвращает JSON строку, содержащую в том числе ссылку для автологина. Необходимо выполнить редирект лида по этой ссылке!
</p>


<h3>Запрос статусов лидов</h3>
<p>Отправьте GET запрос на эндпоинт <code>https://crm.cryptokg.org/api/v2/leads</code> с параметрами: <code>token</code>, <code>from</code>, <code>to</code>. Также можно указать количество клиентов на страницу с помощью параметра <code>per_page</code> и номер страницы - параметр <code>page</code> Если параметр <code>to</code> не указан, то в результате будут все записи до текущего момента</p>
<h4><a id="user-content-пример" class="anchor" aria-hidden="true" href="#пример"></a>Пример:</h4>
<code>https://crm.cryptokg.org/api/v2/leads?token=abcoz5egy8kmjtrslb67a5&amp;from=2022-10-01&amp;to=2022-11-01&amp;per_page=50&amp;page=1</code>
<p>Ответ будет содержать имена и статусы клиентов, был ли депозит и дата депозита</p>


<h4>Пример ответа:</h4>
<div>
<pre class="notranslate"><code>
{
  "status": "success",
  "total": 2,
  "data": [
    {
      "id": 100500,
      "email": "blanka@gmail.com",
      "status": "wrong_number",
      "offer": "Google_DreamTeam_EN",
      "name": "Gallina Blanka",
      "is_ftd": "no",
      "created_at": "2022.11.09 11:15:55"
    },
    {
      "id": 100555,
      "email": "obi@kenobi.com",
      "status": "deposit",
      "offer": "Google_DreamTeam_EN",
      "name": "Obi-Wan Kenobi",
      "is_ftd": "yes",
      "ftd_date": "2022.11.09 11:30:15",
      "created_at": "2022.11.09 11:15:55"
    },
  ]
}
</code></pre></div>

              