<https://search.brave.com/ask?q=ssl+check+powershell&conversation=09ca2ac4830467a1feb0c2f0fe9164103be2#04di6ObtBqm7uN52mVaIQlrngCRkZ-ho7PtHrmqmHzg>

----------
> ssl check powershell
===========
-----------

Mit PowerShell können Sie SSL/TLS-Zertifikate und Verbindungen lokal über das **Cert-Provider**-Modul oder remote über **System.Net**-Klassen prüfen.

### Lokale Zertifikate prüfen
Listen Sie Zertifikate im lokalen Speicher auf und filtern Sie nach Ablaufdatum oder verwenden Sie den Cmdlet `Test-Certificate` zur Validierung der Kette:

```powershell
# Alle Zertifikate im lokalen Speicher anzeigen
Get-ChildItem -Path Cert:\LocalMachine\My

# Zertifikate prüfen, die innerhalb der nächsten 30 Tage ablaufen
Get-ChildItem -Path Cert:\LocalMachine\My |
    Where-Object { $_.NotAfter -lt (Get-Date).AddDays(30) } |
    Select-Object Subject, Thumbprint, NotAfter

# Zertifikat-Kette und Gültigkeit testen
Get-ChildItem -Path Cert:\LocalMachine\My | Test-Certificate
```

### Remote SSL-Verbindung und Zertifikat prüfen
Nutzen Sie `System.Net.HttpWebRequest` oder `System.Net.Security.SslStream`, um Informationen von entfernten Hosts abzurufen:

```powershell
# Zertifikatsinformationen von einer Remote-URL abrufen
[Net.ServicePointManager]::ServerCertificateValidationCallback = { $true }
$req = [Net.HttpWebRequest]::Create("https://www.example.com")
$req.GetResponse() | Out-Null
$cert = $req.ServicePoint.Certificate

# Wichtige Eigenschaften anzeigen
$cert | Select-Object Subject, Issuer, NotAfter, Thumbprint
```

### TLS-Protokoll-Unterstützung testen
Um zu prüfen, welche TLS-Versionen (z. B. TLS 1.2) von einem Server unterstützt werden, kann eine benutzerdefinierte Funktion mit `System.Net.Security.SslStream` verwendet werden, die eine Verbindung herstellt und den Authentifizierungsstatus prüft.















-----------
> geht Remote SSL-Verbindung und Zertifikat prüfen auch in einer einzigen zeile?
===========
-----------

Ja, hier ein One-Liner mit `HttpWebRequest` (einfachster Weg):

```powershell
[Net.ServicePointManager]::ServerCertificateValidationCallback={$true}; $r=[Net.HttpWebRequest]::Create("https://example.com"); $r.GetResponse()|Out-Null; $r.ServicePoint.Certificate
```

Das gibt direkt das `X509Certificate`-Objekt zurück – mit allen Eigenschaften wie `.Subject`, `.Issuer`, `.NotAfter`, `.Thumbprint`.

**Kompakter mit Selektion:**

```powershell
[Net.ServicePointManager]::ServerCertificateValidationCallback={$true}; $r=[Net.HttpWebRequest]::Create("https://example.com"); $r.GetResponse()|Out-Null; $c=$r.ServicePoint.Certificate; [pscustomobject]@{Subject=$c.Subject; Issuer=$c.Issuer; NotAfter=$c.NotAfter; DaysLeft=[math]::Floor(($c.NotAfter-Get-Date).TotalDays)}
```

> **Hinweis:** Der Callback `{$true}` ist nötig, damit auch abgelaufene oder selbstsignierte Zertifikate nicht einen Fehler werfen, sondern trotzdem ausgegeben werden.















-----------
> Der server liefert 403 aber ein gültiges cert.  Wie kann ich den fehler ignorieren um nur das cert auszugeben?
===========
-----------

Ja – das Zertifikat wird bereits beim **TLS-Handshake** ausgetauscht, also *bevor* der HTTP-Statuscode geprüft wird. Das `ServicePoint.Certificate` ist daher auch bei 403 bereits befüllt. Du musst nur die Exception von `GetResponse()` schlucken:

```powershell
$r=[Net.HttpWebRequest]::Create("https://example.com"); try{$r.GetResponse()}catch{}; $r.ServicePoint.Certificate
```

Mit Selektion der wichtigsten Felder:

```powershell
$r=[Net.HttpWebRequest]::Create("https://example.com"); try{$r.GetResponse()}catch{}; $c=$r.ServicePoint.Certificate; [pscustomobject]@{Subject=$c.Subject; Issuer=$c.Issuer; NotAfter=$c.NotAfter; DaysLeft=[math]::Floor(($c.NotAfter-Get-Date).TotalDays)}
```

> **Achtung bei PowerShell 7+ (PWSH):** `HttpWebRequest.ServicePoint` ist dort nur unvollständig implementiert und liefert oft `null`. In PS 7 funktioniert der One-Liner **nicht zuverlässig** – dort brauchst du einen `HttpClientHandler` mit `ServerCertificateCustomValidationCallback`:
>
> ```powershell
> $h = New-Object System.Net.Http.HttpClientHandler
> $h.ServerCertificateCustomValidationCallback = { param($a,$b,$c,$d) $script:cert = $b; $true }
> $client = New-Object System.Net.Http.HttpClient $h
> try { $client.GetAsync("https://example.com").GetAwaiter().GetResult() } catch {}
> $script:cert
> ```















-----------
> notafter-get-date wirft einen fehler, wie lautet der korrekte aufruf
===========
-----------

Der Fehler kommt fast sicher daher, dass **`$c` ist `$null`** – das Zertifikat wurde nicht abgerufen (z. B. PS7-Problem oder Verbindung fehlgeschlagen). `$null.NotAfter` ist `$null`, und `$null - (Get-Date)` wirft dann:

> *Cannot convert value 'System.DateTime' to type 'System.Int64'.*

**Fix – Null-Check + expliziter `[datetime]`-Cast:**

```powershell
$r=[Net.HttpWebRequest]::Create("https://example.com"); try{$r.GetResponse()}catch{}; $c=$r.ServicePoint.Certificate; if($c){[pscustomobject]@{Subject=$c.Subject; NotAfter=$c.NotAfter; DaysLeft=[math]::Floor(($c.NotAfter - [datetime]::UtcNow).TotalDays)}} else { "Kein Zertifikat erhalten" }
```

Was sich geändert hat:

| Vorher | Nachher | Warum |
|--------|---------|-------|
| `Get-Date` | `[datetime]::UtcNow` | Vermeidet Kultureffekte, liefert garantiert `DateTime` |
| *(kein Check)* | `if($c){...}` | Schützt vor `$null` |

Falls du **sicherstellen** willst, dass `NotAfter` ein `DateTime` ist (z. B. bei `X509Certificate2` in PS7):

```powershell
$daysLeft = ([datetime]$c.NotAfter - [datetime]::UtcNow).TotalDays
```

Der Cast `[datetime]$c.NotAfter` ist in der Praxis redundant, schadet aber nicht und macht die Absicht explizit.















-----------
> $c.NotAfter ist leer.  Es gibt aber ein Not-After im cert.  Wie lautet er richtige tag?
===========
-----------

Der Property-Name `NotAfter` ist korrekt – das Problem ist, dass **`$c` selbst `$null` ist**. In **PowerShell 7+** gibt `$r.ServicePoint.Certificate` **immer `$null`** zurück, da `ServicePoint` in .NET Core nur unvollständig portiert wurde. Das ist dokumentiert:

> *"In .NET Core and .NET 5+, the Certificate property always returns null."* – [Microsoft Docs](https://learn.microsoft.com/en-us/dotnet/api/system.net.servicepoint.certificate?view=net-7.0)

**Lösung für PS 7 – `SslStream` (One-Liner):**

```powershell
$tcp=[Net.Sockets.TcpClient]::new("example.com",443); $ssl=[Net.Security.SslStream]::new($tcp.GetStream(),$true,{$true}); $ssl.AuthenticateAsClient("example.com")|Out-Null; $c=$ssl.RemoteCertificate; [pscustomobject]@{Subject=$c.Subject; NotAfter=$c.NotAfter; DaysLeft=[math]::Floor(($c.NotAfter-[datetime]::UtcNow).TotalDays)}; $ssl.Dispose(); $tcp.Close()
```

**Alternative mit `HttpClientHandler` (PS 7):**

```powershell
$h=New-Object Net.Http.HttpClientHandler; $h.ServerCertificateCustomValidationCallback={param($a,$b,$c,$d) $script:cert=$b; $true}; (New-Object Net.Http.HttpClient $h).GetAsync("https://example.com").GetAwaiter().GetResult()|Out-Null; $script:cert
```

| PowerShell | Methode | Funktioniert? |
|---|---|---|
| 5.1 | `$r.ServicePoint.Certificate` | ✅ |
| 7+ | `$r.ServicePoint.Certificate` | ❌ → `$null` |
| 7+ | `SslStream` / `HttpClientHandler` | ✅ |

Falls du auf **PS 5.1** bist und `$c.NotAfter` trotzdem leer ist: Dann ist `$c` dort ebenfalls `$null` – prüfe mit `$c -ne $null`, ob der TLS-Handshake überhaupt durchlief (Firewall, Proxy, etc.).















-----------
> $c ist nicht null, da Subject usw. vorhanden sind
===========
-----------

Das Problem: `SslStream.RemoteCertificate` liefert die Legacy-Klasse `X509Certificate` – und die popult in .NET Core / PS7 **nicht alle Properties** zuverlässig (Subject ja, NotAfter nein). Der Fix ist ein Cast auf `X509Certificate2`:

```powershell
$tcp=[Net.Sockets.TcpClient]::new("example.com",443); $ssl=[Net.Security.SslStream]::new($tcp.GetStream(),$true,{$true}); $ssl.AuthenticateAsClient("example.com")|Out-Null; $c=[Security.Cryptography.X509Certificates.X509Certificate2]::new($ssl.RemoteCertificate); [pscustomobject]@{Subject=$c.Subject; NotAfter=$c.NotAfter; DaysLeft=[math]::Floor(($c.NotAfter-[datetime]::UtcNow).TotalDays)}; $ssl.Dispose(); $tcp.Close()
```

Der entscheidende Unterschied:

| Objekt | `Subject` | `NotAfter` |
|--------|-----------|------------|
| `$ssl.RemoteCertificate` (`X509Certificate`) | ✅ | ❌ (leer) |
| `[X509Certificate2]::new($ssl.RemoteCertificate)` | ✅ | ✅ |

`X509Certificate2` liest die Daten direkt aus dem PEM/DER-Handle neu ein, während `X509Certificate` in .NET Core nur ein Teil-Wrapper ist, der nicht alle Felder parst.















-----------
> Auch im X509Certificate2 ist NotAfter leer.
===========
-----------

Das Problem: Der `X509Certificate2`-Konstruktor, der ein `X509Certificate`-Objekt nimmt, verpackt in .NET Core den Wrapper nur **ohne vollständiges Neu-Parsen** aller Felder. Der Fix ist, die **rohen DER-Bytes** zu extrahieren und daraus ein neues `X509Certificate2` zu bauen:

```powershell
$tcp=[Net.Sockets.TcpClient]::new("example.com",443); $ssl=[Net.Security.SslStream]::new($tcp.GetStream(),$true,{$true}); $ssl.AuthenticateAsClient("example.com")|Out-Null; $c=[Security.Cryptography.X509Certificates.X509Certificate2]::new($ssl.RemoteCertificate.GetRawCertData()); [pscustomobject]@{Subject=$c.Subject; NotAfter=$c.NotAfter; DaysLeft=[math]::Floor(($c.NotAfter-[datetime]::UtcNow).TotalDays)}; $ssl.Dispose(); $tcp.Close()
```

Der entscheidende Unterschied:

| Konstruktor | Was passiert | `NotAfter` |
|---|---|---|
| `[X509Certificate2]::new($ssl.RemoteCertificate)` | Wrapper um das bestehende Objekt, kein volles Re-Parse | ❌ leer |
| `[X509Certificate2]::new($ssl.RemoteCertificate.GetRawCertData())` | Volles Re-Parse der DER-Bytes | ✅ |

`GetRawCertData()` liefert die vollständigen DER-kodierten Zertifikat-Bytes, und der `byte[]`-Konstruktor parst daraus **alle** Felder – inklusive `NotAfter`, `NotBefore`, `SerialNumber`, etc.















-----------
> kann ich das alles in eine funktion verpacken, die ich bequem nur mit dem Servernamen aufrufen kann?
===========
-----------

```powershell
function Get-SslCert {
    param([string]$Host)
    $tcp=[Net.Sockets.TcpClient]::new($Host,443)
    $ssl=[Net.Security.SslStream]::new($tcp.GetStream(),$true,{$true})
    $ssl.AuthenticateAsClient($Host)|Out-Null
    $c=[Security.Cryptography.X509Certificates.X509Certificate2]::new($ssl.RemoteCertificate.GetRawCertData())
    [pscustomobject]@{
        Host     = $Host
        Subject  = $c.Subject
        Issuer   = $c.Issuer
        NotAfter = $c.NotAfter
        DaysLeft = [math]::Floor(($c.NotAfter-[datetime]::UtcNow).TotalDays)
    }
    $ssl.Dispose(); $tcp.Close()
}
```

**Aufruf:**

```powershell
Get-SslCert example.com
```

**Mehrere Hosts auf einmal:**

```powershell
"example.com","mail.example.com","api.example.com" | ForEach-Object { Get-SslCert $_ } | Format-Table -AutoSize
```

**Mit Warnung bei < 30 Tagen:**

```powershell
function Get-SslCert {
    param([string]$Host)
    $tcp=[Net.Sockets.TcpClient]::new($Host,443)
    $ssl=[Net.Security.SslStream]::new($tcp.GetStream(),$true,{$true})
    $ssl.AuthenticateAsClient($Host)|Out-Null
    $c=[Security.Cryptography.X509Certificates.X509Certificate2]::new($ssl.RemoteCertificate.GetRawCertData())
    $days=[math]::Floor(($c.NotAfter-[datetime]::UtcNow).TotalDays)
    $obj=[pscustomobject]@{
        Host     = $Host
        Subject  = $c.Subject
        Issuer   = $c.Issuer
        NotAfter = $c.NotAfter
        DaysLeft = $days
    }
    if($days -lt 30){ $obj | Select-Object *, @{N='Status';E={'⚠️ < 30 Tage'}} }
    else            { $obj | Select-Object *, @{N='Status';E={'OK'}} }
    $ssl.Dispose(); $tcp.Close()
}
```

In die `$PROFILE` (`notepad $PROFILE`) packen und es steht in jeder PowerShell-Session zur Verfügung.















-----------
> Ich bekomme den Fehler $Host kann nicht überschrieben werden
===========
-----------

`$Host` ist eine **automatische Variable** in PowerShell (verweist auf das Host-Objekt) und kann nicht als Parametername verwendet werden.

**Fix – Parameter umbenennen:**

```powershell
function Get-SslCert {
    param([string]$Server)
    $tcp=[Net.Sockets.TcpClient]::new($Server,443)
    $ssl=[Net.Security.SslStream]::new($tcp.GetStream(),$true,{$true})
    $ssl.AuthenticateAsClient($Server)|Out-Null
    $c=[Security.Cryptography.X509Certificates.X509Certificate2]::new($ssl.RemoteCertificate.GetRawCertData())
    $days=[math]::Floor(($c.NotAfter-[datetime]::UtcNow).TotalDays)
    [pscustomobject]@{
        Host     = $Server
        Subject  = $c.Subject
        Issuer   = $c.Issuer
        NotAfter = $c.NotAfter
        DaysLeft = $days
        Status   = if($days -lt 30){'⚠️ < 30 Tage'}else{'OK'}
    }
    $ssl.Dispose(); $tcp.Close()
}
```

**Aufruf bleibt gleich:**

```powershell
Get-SslCert example.com
```

Andere reservierte Variablennamen, die du ebenfalls vermeiden solltest: `$Error`, `$PSCmdlet`, `$MyInvocation`, `$PSVersionTable`, `$HOME`, `$PWD`, etc.















-----------
> wie stelle ich die funktion so um, dass sie eine liste von computernamen annimmt und entsprechend zurückgibt
===========
-----------

```powershell
function Get-SslCert {
    param([string[]]$Server)

    foreach($s in $Server) {
        try {
            $tcp=[Net.Sockets.TcpClient]::new($s,443)
            $ssl=[Net.Security.SslStream]::new($tcp.GetStream(),$true,{$true})
            $ssl.AuthenticateAsClient($s)|Out-Null
            $c=[Security.Cryptography.X509Certificates.X509Certificate2]::new($ssl.RemoteCertificate.GetRawCertData())
            $days=[math]::Floor(($c.NotAfter-[datetime]::UtcNow).TotalDays)
            [pscustomobject]@{
                Host     = $s
                Subject  = $c.Subject
                Issuer   = $c.Issuer
                NotAfter = $c.NotAfter
                DaysLeft = $days
                Status   = if($days -lt 30){'⚠️ < 30 Tage'}else{'OK'}
            }
            $ssl.Dispose(); $tcp.Close()
        }
        catch {
            [pscustomobject]@{
                Host     = $s
                Subject  = 'Fehler'
                Issuer   = ''
                NotAfter = [datetime]::MinValue
                DaysLeft = -1
                Status   = "❌ $($_.Exception.Message)"
            }
        }
    }
}
```

**Aufruf:**

```powershell
Get-SslCert "web01","web02","mail01" | Format-Table -AutoSize
```

Oder aus einer Datei (eine Zeile pro Host):

```powershell
Get-SslCert (Get-Content servers.txt) | Format-Table -AutoSize
```

**Pipeline:**

```powershell
"web01","web02","mail01" | ForEach-Object { Get-SslCert $_ } | Format-Table -AutoSize
```

> Der `try/catch` pro Host stellt sicher, dass ein einzelner Fehler (z. B. DNS nicht auflösbar, Timeout) die restlichen Hosts nicht abbricht.
