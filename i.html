# Первая установка SUDAOPT на чистую Windows. Запуск в PowerShell:
#   irm sudaopt.github.io/i | iex
# Скрипт скачивает установщик с GitHub, проверяет подпись и SHA-256, ставит программу
# в %LOCALAPPDATA%\Programs\SUDAOPT и добавляет команду sudaopt. Права администратора не нужны.
& {
    $ErrorActionPreference = 'Stop'
    $ProgressPreference = 'SilentlyContinue'
    [Net.ServicePointManager]::SecurityProtocol = [Net.SecurityProtocolType]::Tls12

    $Repo     = 'sudaopt/sudaopt'
    $Modulus  = 'qEMeHNcO2b5eElJUYe8cSIKGMPGN9J6+j5d5AdmRLM4o432OC5LJR0KUnAVv8vyzRwe6pjfH2amBQ9llrjnZeoch095fI55jXzAb1FapALKflqpXPPmiy4CmmMGcK5I3qMXmIwd2kCQWD6zvHm8hEDtbTiA+K54en/wy7ITvoXHVY432jM0LugCxWAqv6LTyaEEU/F0fL4kRanAHnMGbvr9nEfEYUZKCPxDUXi05CxIhw00Hu1s2Ku4jdt0ECKd/Mmm1OASy0rIs8JGZpypVN9J1+I8nxbhhnXRKeVQyXDoNg6/p3XA6xtFzTNjRBs/o6KuspSa7vYkjCuoqqZb+JBijLuzCnknaTQ0ZoRV9HFmQB1j903JqQ/lx54MDAtxefyCH5mSlgETOQRM5FB6lFa8UWstVOJjXqeAClqh9ANn3fia0a/0EXcD/rvlH7xaerWjOpRqJD2ZqhoDyd4T3u8jExKa2CD3SeF/RdCsFJze1TPbzCYJ3o9eO1x6/lmtZ'
    $Exponent = 'AQAB'

    function Step([string]$t) { Write-Host '  › ' -ForegroundColor Magenta -NoNewline; Write-Host $t.PadRight(38, '.') -NoNewline -ForegroundColor Gray }
    function Done([string]$t = 'OK') { Write-Host " $t" -ForegroundColor Green }
    function Stop-Install([string]$t) { Write-Host " ошибка" -ForegroundColor Red; Write-Host "  $t" -ForegroundColor Red; throw $t }

    function Get-Bytes([string]$url) {
        $wc = New-Object Net.WebClient
        $wc.Headers.Add('User-Agent', 'SUDAOPT-install')
        # Без кэша Windows (WinINet), иначе новая версия может долго не замечаться
        $wc.CachePolicy = New-Object Net.Cache.RequestCachePolicy([Net.Cache.RequestCacheLevel]::NoCacheNoStore)
        try { return $wc.DownloadData($url) } finally { $wc.Dispose() }
    }

    function Get-ReleaseBase {
        # Номер последней версии берём из GitHub API: ссылка releases/latest у GitHub
        # кэшируется и какое-то время после выпуска может вести на прошлую версию.
        try {
            $api = [Text.Encoding]::UTF8.GetString((Get-Bytes "https://api.github.com/repos/$Repo/releases/latest"))
            $tag = ($api | ConvertFrom-Json).tag_name
            if ($tag) { return "https://github.com/$Repo/releases/download/$tag" }
        } catch {}
        return "https://github.com/$Repo/releases/latest/download"
    }

    Write-Host ''
    Write-Host '  SUDAOPT' -ForegroundColor Magenta -NoNewline
    Write-Host '  ·  установка' -ForegroundColor DarkGray
    Write-Host '  ──────────────────────────────────────────────' -ForegroundColor DarkGray

    Step 'Подключаюсь к GitHub'
    try {
        $base = Get-ReleaseBase
        $raw = Get-Bytes "$base/manifest.json"
        $sig = [Convert]::FromBase64String([Text.Encoding]::ASCII.GetString((Get-Bytes "$base/manifest.json.sig")).Trim())
    } catch { Stop-Install "GitHub недоступен: $($_.Exception.Message)" }
    Done

    Step 'Проверяю подпись выпуска'
    $rsa = New-Object Security.Cryptography.RSACryptoServiceProvider
    $p = New-Object Security.Cryptography.RSAParameters
    $p.Modulus = [Convert]::FromBase64String($Modulus)
    $p.Exponent = [Convert]::FromBase64String($Exponent)
    $rsa.ImportParameters($p)
    if (-not $rsa.VerifyData($raw, 'SHA256', $sig)) { Stop-Install 'Подпись не совпадает, установка отменена.' }
    Done
    $m = [Text.Encoding]::UTF8.GetString($raw).TrimStart([char]0xFEFF) | ConvertFrom-Json
    $info = $m.files.'SUDAOPT-Setup.exe'

    # Скачивание с процентами и скоростью: на медленном интернете видно, что всё идёт
    function Save-WithProgress([string]$url, [string]$path, [string]$label, [long]$expected) {
        $req = [Net.HttpWebRequest]::Create($url)
        $req.UserAgent = 'SUDAOPT-install'
        $req.CachePolicy = New-Object Net.Cache.RequestCachePolicy([Net.Cache.RequestCacheLevel]::NoCacheNoStore)
        $req.ReadWriteTimeout = 60000  # минута без единого байта — обрыв, а не вечное ожидание
        $resp = $req.GetResponse()
        $total = if ($resp.ContentLength -gt 0) { $resp.ContentLength } else { $expected }
        $in = $resp.GetResponseStream()
        $out = [IO.File]::Create($path)
        $buf = New-Object byte[] 262144
        $done = 0L
        $clock = [Diagnostics.Stopwatch]::StartNew()
        $last = -1000
        try {
            while (($n = $in.Read($buf, 0, $buf.Length)) -gt 0) {
                $out.Write($buf, 0, $n)
                $done += $n
                if ($clock.ElapsedMilliseconds - $last -ge 250) {
                    $last = $clock.ElapsedMilliseconds
                    $speed = $done / [Math]::Max($clock.Elapsed.TotalSeconds, 0.001) / 1MB
                    $text = if ($total -gt 0) {
                        ' {0:N1} / {1:N1} МБ  {2,3}%  {3:N1} МБ/с' -f ($done / 1MB), ($total / 1MB), [int](100 * $done / $total), $speed
                    } else { ' {0:N1} МБ  {1:N1} МБ/с' -f ($done / 1MB), $speed }
                    Write-Host "`r" -NoNewline
                    Step $label
                    Write-Host $text.PadRight(34) -NoNewline -ForegroundColor Gray
                }
            }
        } finally { $out.Dispose(); $in.Dispose(); $resp.Dispose() }
        Write-Host "`r" -NoNewline
        Step $label
    }

    $label = "Скачиваю SUDAOPT $($m.version)"
    Step $label
    $tmp = Join-Path $env:TEMP "SUDAOPT-Setup-$([guid]::NewGuid().ToString('N')).exe"
    try {
        Save-WithProgress "https://github.com/$Repo/releases/download/v$($m.version)/SUDAOPT-Setup.exe" $tmp $label ([long]$info.size)
    } catch { Stop-Install "Не удалось скачать: $($_.Exception.Message)" }
    Done (('{0:N1} МБ' -f ((Get-Item $tmp).Length / 1MB)).PadRight(34))

    Step 'Проверяю SHA-256'
    if ((Get-FileHash $tmp -Algorithm SHA256).Hash.ToLower() -ne ([string]$info.sha256).ToLower()) {
        Remove-Item $tmp -Force
        Stop-Install 'Файл повреждён или подменён, установка отменена.'
    }
    Done

    Step 'Устанавливаю'
    $proc = Start-Process -FilePath $tmp -ArgumentList '/S' -Wait -PassThru -WindowStyle Hidden
    Remove-Item $tmp -Force -ErrorAction SilentlyContinue
    if ($proc.ExitCode -ne 0) { Stop-Install "Установщик завершился с кодом $($proc.ExitCode)." }
    Done

    $dir = Join-Path $env:LOCALAPPDATA 'Programs\SUDAOPT'
    if (($env:Path -split ';') -notcontains $dir) { $env:Path = "$env:Path;$dir" }
    Write-Host ''
    Write-Host '  Готово. SUDAOPT есть в меню «Пуск». Или введите в CMD или PowerShell: ' -ForegroundColor Gray -NoNewline
    Write-Host 'sudaopt' -ForegroundColor Magenta
    Write-Host ''
}
