# Start.exe launcher says «Подключение к сервису отсутсвует» — real cause is in ErrorStart.txt (e.g. expired TLS cert)

Found 2026-11-30 in CWATIS (deployed `D:\executable\mars\CWATIS`), runtime, on app launch. Same launcher in front of
Bookkeep2, Personnel, SubdivFinances, CWATIS on mars / fobos / saturn.

## Symptom
Launching the app through its shortcut / `Start.exe` shows the window «Сравнение версии программы <App>» («Внимание! Идет
поиск обновлений…», «Попытка подключения…») and then a message box, verbatim:

> Подключение к сервису отсутсвует.

The same app started from Visual Studio works fine. Nothing in Grafana.

## Root cause
The dialog comes from the **update launcher** `Start.exe` (namespace `StartBK`; its source isn't in any repo under
`projects/`), not from the app. Before starting the app it calls `IStartService.PingService()` over WCF at the
endpoints in `Start.exe.config` (`net.tcp://<server>:9101/UpdateHost`, `https://<server>:9110/StartService.svc`;
`DefaultService = AUTO`). Any failure of that call ends in the generic message above; the real exception is written to
`ErrorStart.txt` next to `Start.exe` (UTF-8, newest at the end, entries headed `<date> PingService <exception>`).

In the 2026-11-30 case the log said:

> System.ServiceModel.Security.SecurityNegotiationException: Не удалось установить доверительные отношения для
> защищенного канала SSL/TLS с полномочиями "mars.micros.uz:9110" … AuthenticationException: Удаленный сертификат
> недействителен согласно результатам проверки подлинности.

The wildcard certificate `CN=*.micros.uz` (Sectigo DV) served on `mars.micros.uz:9110`, `mars.micros.uz:9102` and
`fobos.micros.uz:9110` had expired (`NotAfter` 2026-11-29 04:59 local; chain status `NotTimeValid`). Verified by an
`SslStream` handshake from PowerShell (below). VS launches were unaffected because the app's own gRPC endpoint
(`enpoint_address` in `Settings.config`) is plain `http://<server>:9090`, so no TLS is involved.

Earlier entries in the same log show other causes behind the same symptom (inferred to show the same dialog, since they
are `PingService` failures too): `EndpointNotFoundException` — service on 9101/9110 down or not listening.

## Fix
- Expired certificate: the server admins renew `*.micros.uz` and rebind it on every HTTPS port (9110 launcher service,
  9102 products-sync, …) on each server. Don't turn off certificate validation in the launcher.
- Service down: restart the update/StartService host on that server.
- Workaround meanwhile: run the app exe directly from its subfolder (e.g. `D:\executable\mars\CWATIS\CWATIS\CWATIS.exe`);
  this skips the update check, so the copy may be outdated.

Check a server's certificate (prints subject, expiry, chain errors):

```powershell
$tcp = New-Object Net.Sockets.TcpClient("mars.micros.uz", 9110)
$err = New-Object Collections.ArrayList
$cb = [Net.Security.RemoteCertificateValidationCallback]{ param($s,$c,$ch,$e) [void]$err.Add($e); foreach($el in $ch.ChainElements){ [void]$err.Add($el.Certificate.Subject + ' ' + (($el.ChainElementStatus | % { $_.Status }) -join ',')) }; $true }
$ssl = New-Object Net.Security.SslStream($tcp.GetStream(), $false, $cb); $ssl.AuthenticateAsClient("mars.micros.uz")
$c = New-Object Security.Cryptography.X509Certificates.X509Certificate2($ssl.RemoteCertificate); "$($c.Subject) notAfter=$($c.NotAfter)"; $err
```

## How to recognise / avoid
- «Подключение к сервису отсутсвует» / «Сравнение версии программы …» = the launcher, not the app → read the tail of
  `ErrorStart.txt` next to `Start.exe` before anything else.
- `SecurityNegotiationException` / «доверительные отношения для защищенного канала SSL/TLS» → check the cert expiry
  as above; if it is the shared wildcard, every app's launcher on every server breaks at once (production included).
- `EndpointNotFoundException` → the service isn't listening on that port.
- App fine from VS but not from the deploy folder → suspect the launcher first.
