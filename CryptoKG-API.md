
<h2><a id="user-content-регистрация-лида" class="anchor" aria-hidden="true" href="#регистрация-лида"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a>Регистрация лида</h2>
<ol>
  <li>Предоставьте IP адреса серверов с которых будут отправляться лиды для добавления в вайтлист</li>
  <li>Придумайте юзернейм для своего аффилейта[ов] в формате Источник_Команда_Язык, например: Google_DreamTeam_EN</li>
  <li>Запросите токен доступа</li>
  <li>Отправьте POST запрос на эндпоинт <code>https://crm.cryptokg.org/api/v2/clients/create</code> в формате JSON, как показано ниже</li>
</ol>
<div class="snippet-clipboard-content notranslate position-relative overflow-auto"><pre class="notranslate"><code>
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
</code></pre><div class="zeroclipboard-container position-absolute right-0 top-0">
    <clipboard-copy aria-label="Copy" class="ClipboardButton btn js-clipboard-copy m-2 p-0 tooltipped-no-delay" data-copy-feedback="Copied!" data-tooltip-direction="w" value="
{
  &quot;email&quot;: &quot;&quot;, 
  &quot;password&quot;: &quot;&quot;,
  &quot;first_name&quot;: &quot;&quot;,
  &quot;last_name&quot;: &quot;&quot;,
  &quot;phone&quot;: &quot;&quot;,
  &quot;country_code&quot;: &quot;&quot;,
  &quot;token&quot;: &quot;&quot;,
  &quot;offer&quot;: &quot;&quot;,
  &quot;comment&quot;: &quot;&quot;,
  &quot;click_id&quot;: &quot;&quot;,
  &quot;postback_url&quot;: &quot;&quot;
}" tabindex="0" role="button">
      <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-copy js-clipboard-copy-icon m-2">
    <path d="M0 6.75C0 5.784.784 5 1.75 5h1.5a.75.75 0 0 1 0 1.5h-1.5a.25.25 0 0 0-.25.25v7.5c0 .138.112.25.25.25h7.5a.25.25 0 0 0 .25-.25v-1.5a.75.75 0 0 1 1.5 0v1.5A1.75 1.75 0 0 1 9.25 16h-7.5A1.75 1.75 0 0 1 0 14.25Z"></path><path d="M5 1.75C5 .784 5.784 0 6.75 0h7.5C15.216 0 16 .784 16 1.75v7.5A1.75 1.75 0 0 1 14.25 11h-7.5A1.75 1.75 0 0 1 5 9.25Zm1.75-.25a.25.25 0 0 0-.25.25v7.5c0 .138.112.25.25.25h7.5a.25.25 0 0 0 .25-.25v-7.5a.25.25 0 0 0-.25-.25Z"></path>
</svg>
      <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-check js-clipboard-check-icon color-fg-success d-none m-2">
    <path d="M13.78 4.22a.75.75 0 0 1 0 1.06l-7.25 7.25a.75.75 0 0 1-1.06 0L2.22 9.28a.751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018L6 10.94l6.72-6.72a.75.75 0 0 1 1.06 0Z"></path>
</svg>
    </clipboard-copy>
  </div></div>
<p>В поле <code>token</code> указываем значение которое выдал представитель техотдела заказчика. В поле <code>offer</code> - юзернейм аффилейта. <code>country_code</code> - Двухбуквенный индекс страны, например US.</p>
<p>В поле <code>comment</code> пишем все дополнительные, не стандартизированные параметры, можно в формате HTML</p>
<p>Поля <code>click_id</code> и <code>postback_url</code> не обязательны, их заполняем если хотим получать оповещение о депозите. Так в поле <code>click_id</code> пишем id лида в трекере, а в <code>postback_url</code> адрес на который следует отправить запрос</p>
<p>Поле <code>password</code> хардкодим или генерируем. Этот пароль будет отправлен лиду на email и с ним он сможет выполнить вход в систему</p>
<h3><a id="user-content-пример-реализации-на-php" class="anchor" aria-hidden="true" href="#пример-реализации-на-php"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a>Пример реализации на PHP:</h3>
<div class="snippet-clipboard-content notranslate position-relative overflow-auto"><pre class="notranslate"><code>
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
</p></code></pre><div class="zeroclipboard-container position-absolute right-0 top-0">
    <clipboard-copy aria-label="Copy" class="ClipboardButton btn js-clipboard-copy m-2 p-0 tooltipped-no-delay" data-copy-feedback="Copied!" data-tooltip-direction="w" value="
/** If the site sends data in JSON format */
// $data = file_get_contents('php://input');
// $payload = json_decode($data, true);
//
// $payload['password'] = &quot;sTronGP@ssword99&quot;;
// $payload['country_code'] = &quot;CA&quot;;
// $payload['token'] = &quot;abcoz5egy8kmjtrslb67a5&quot;;
// $payload['offer'] = &quot;Google_DreamTeam_EN&quot;;
// $payload['comment'] = $_SERVER['HTTP_HOST'];
// $payload['click_id'] = &quot;ervmc635b0a9c0005b67f&quot;;
// $payload['pstback_url'] = &quot;https://123.27.193.198/be28ad5/postback&quot;;
/** Else */
$payload = [
&nbsp; 'email' => $_POST['email'],
&nbsp; 'password' => &quot;sTronGP@ssword99&quot;,
&nbsp; 'first_name' => $_POST['first_name'],
&nbsp; 'last_name' => $_POST['last_name'],
&nbsp; 'phone' => $_POST['phone'],
&nbsp; 'country_code' => 'CA',
&nbsp; 'token' => &quot;abcoz5egy8kmjtrslb67a5&quot;,
&nbsp; 'offer' => &quot;Google_DreamTeam_EN&quot;,
&nbsp; 'comment' => $_SERVER['HTTP_HOST'],
&nbsp; 'click_id' => &quot;ervmc635b0a9c0005b67f&quot;,
&nbsp; 'postback_url' => &quot;https://123.27.193.198/be28ad5/postback&quot;
];
$curl = curl_init();
try {
&nbsp; $curl = curl_init();
&nbsp; curl_setopt_array($curl, [
&nbsp; &nbsp; CURLOPT_URL => &quot;https://crm.cryptokg.org/api/v2/clients/create&quot;,
&nbsp; &nbsp; CURLOPT_RETURNTRANSFER => true,
&nbsp; &nbsp; CURLOPT_ENCODING => '',
&nbsp; &nbsp; CURLOPT_MAXREDIRS => 10,
&nbsp; &nbsp; CURLOPT_TIMEOUT => 0,
&nbsp; &nbsp; CURLOPT_FOLLOWLOCATION => true,
&nbsp; &nbsp; CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
&nbsp; &nbsp; CURLOPT_CUSTOMREQUEST => 'POST',
&nbsp; &nbsp; CURLOPT_POSTFIELDS => json_encode($payload),
&nbsp; &nbsp; CURLOPT_HTTPHEADER => [
&nbsp; &nbsp; &nbsp; &quot;Content-Type: application/json&quot;,
&nbsp; &nbsp; ],
&nbsp; ));
&nbsp; $response = curl_exec($curl);
&nbsp; curl_close($curl);
&nbsp; if (empty($response)) {
&nbsp; &nbsp; throw new \ErrorException(&quot;Can't make request&quot;);
&nbsp; }
&nbsp; print_r($response);
} catch (\ErrorException $exc) {
&nbsp; http_response_code(400);
}
?>" tabindex="0" role="button">
      <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-copy js-clipboard-copy-icon m-2">
    <path d="M0 6.75C0 5.784.784 5 1.75 5h1.5a.75.75 0 0 1 0 1.5h-1.5a.25.25 0 0 0-.25.25v7.5c0 .138.112.25.25.25h7.5a.25.25 0 0 0 .25-.25v-1.5a.75.75 0 0 1 1.5 0v1.5A1.75 1.75 0 0 1 9.25 16h-7.5A1.75 1.75 0 0 1 0 14.25Z"></path><path d="M5 1.75C5 .784 5.784 0 6.75 0h7.5C15.216 0 16 .784 16 1.75v7.5A1.75 1.75 0 0 1 14.25 11h-7.5A1.75 1.75 0 0 1 5 9.25Zm1.75-.25a.25.25 0 0 0-.25.25v7.5c0 .138.112.25.25.25h7.5a.25.25 0 0 0 .25-.25v-7.5a.25.25 0 0 0-.25-.25Z"></path>
</svg>
      <svg aria-hidden="true" height="16" viewBox="0 0 16 16" version="1.1" width="16" data-view-component="true" class="octicon octicon-check js-clipboard-check-icon color-fg-success d-none m-2">
    <path d="M13.78 4.22a.75.75 0 0 1 0 1.06l-7.25 7.25a.75.75 0 0 1-1.06 0L2.22 9.28a.751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018L6 10.94l6.72-6.72a.75.75 0 0 1 1.06 0Z"></path>
</svg>
    </clipboard-copy>
  </div></div>
<h3><a id="user-content-запрос-статусов-лидов" class="anchor" aria-hidden="true" href="#запрос-статусов-лидов"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a>Запрос статусов лидов</h3>
<p>Отправьте GET запрос на эндпоинт <code>https://crm.cryptokg.org/api/v2/leads</code> с параметрами: <code>token</code>, <code>from</code>, <code>to</code>. Также можно указать количество клиентов на страницу с помощью параметра <code>per_page</code> и номер страницы - параметр <code>page</code> Если параметр <code>to</code> не указан, то в результате будут все записи до текущего момента</p>
<h4><a id="user-content-пример" class="anchor" aria-hidden="true" href="#пример"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a>Пример:</h4>
<code>https://crm.cryptokg.org/api/v2/leads?token=abcoz5egy8kmjtrslb67a5&amp;from=2022-10-01&amp;to=2022-11-01&amp;per_page=50&amp;page=1</code>
<p>Ответ будет содержать имена и статусы клиентов, был ли депозит и дата депозита</p>
<h4><a id="user-content-пример-ответа" class="anchor" aria-hidden="true" href="#пример-ответа"><svg class="octicon octicon-link" viewBox="0 0 16 16" version="1.1" width="16" height="16" aria-hidden="true"><path d="m7.775 3.275 1.25-1.25a3.5 3.5 0 1 1 4.95 4.95l-2.5 2.5a3.5 3.5 0 0 1-4.95 0 .751.751 0 0 1 .018-1.042.751.751 0 0 1 1.042-.018 1.998 1.998 0 0 0 2.83 0l2.5-2.5a2.002 2.002 0 0 0-2.83-2.83l-1.25 1.25a.751.751 0 0 1-1.042-.018.751.751 0 0 1-.018-1.042Zm-4.69 9.64a1.998 1.998 0 0 0 2.83 0l1.25-1.25a.751.751 0 0 1 1.042.018.751.751 0 0 1 .018 1.042l-1.25 1.25a3.5 3.5 0 1 1-4.95-4.95l2.5-2.5a3.5 3.5 0 0 1 4.95 0 .751.751 0 0 1-.018 1.042.751.751 0 0 1-1.042.018 1.998 1.998 0 0 0-2.83 0l-2.5 2.5a1.998 1.998 0 0 0 0 2.83Z"></path></svg></a>Пример ответа:</h4>
<div class="snippet-clipboard-content notranslate position-relative overflow-auto"><pre class="notranslate"><code>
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

              