<p align="center">
  <a href="https://github.com/Nictec93/molesto-updates/releases/latest"><img src="bilder/kopf.svg" width="100%" alt="molesto. Dein Browser für Windows 11"></a>
</p>

<p align="center">
  Molesto stellt deine Tabs an die Seite, hält Popups auf und zeigt Nachrichten nur aus Quellen, die du selbst aussuchst.<br>
  Webseiten laufen in Microsoft Edge WebView2, das Microsoft laufend mit Sicherheitsupdates versorgt.
</p>

<p align="center">
  <a href="https://github.com/Nictec93/molesto-updates/releases/latest"><img src="bilder/download.svg" height="52" alt="Für Windows herunterladen"></a>
  &nbsp;
  <a href="https://github.com/Nictec93/molesto-updates/releases"><img src="bilder/neu.svg" height="52" alt="Was ist neu?"></a>
</p>

<p align="center"><sub>Windows 11 &nbsp;·&nbsp; 64 Bit &nbsp;·&nbsp; deutsche Oberfläche &nbsp;·&nbsp; ohne Administratorrechte</sub></p>

<br>

<p align="center">
  <img src="bilder/fenster.webp" width="100%" alt="Das Browserfenster: links die senkrechten Tabs, rechts die Startseite mit Uhr, Suche und Kacheln">
</p>

## Was Molesto kann

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="bilder/tabs.webp" width="100%" alt="Seitenleiste mit Tabs und geöffnetem Menü der Tab-Gruppen Privat, Arbeit und Urlaub">
      <h3>Tabs mit Platz</h3>
      <p>Tabs stehen untereinander statt gequetscht in einer Zeile. Gruppen wie „Privat“ und „Arbeit“ trennen, was nicht zusammengehört.</p>
    </td>
    <td width="50%" valign="top">
      <img src="bilder/popups.webp" width="100%" alt="Menü des Popup-Blockers mit zwei blockierten Fenstern">
      <h3>Popups bleiben zu</h3>
      <p>Webseiten öffnen keine Fenster mehr von selbst. Der Knopf neben der Adresse zeigt, was blockiert wurde, und öffnet es auf Wunsch doch. Anmeldefenster gehen weiter auf.</p>
    </td>
  </tr>
  <tr>
    <td valign="top">
      <img src="bilder/schutz.webp" width="100%" alt="Hauptmenü mit Werbefilter, Popup-Blocker, AdAway-Liste und DNS-Auswahl">
      <h3>Weniger Werbung</h3>
      <p>Die AdAway-Liste mit 6.540 gesperrten Adressen lädst du mit einem Klick. Dazu wählst du einen DNS-Anbieter, der Werbung, Tracker oder Schadseiten sperrt, oder trägst deinen eigenen ein.</p>
    </td>
    <td valign="top">
      <img src="bilder/erweiterungen.webp" width="100%" alt="Menü der Erweiterungen mit Bitwarden und Dark Reader">
      <h3>Deine Erweiterungen</h3>
      <p>Bitwarden, Dark Reader und andere kommen direkt aus dem Chrome Web Store. Was du oft brauchst, heftest du neben die Adressleiste.</p>
    </td>
  </tr>
  <tr>
    <td valign="top">
      <img src="bilder/nachrichten.webp" width="100%" alt="Auswahl der Nachrichtenquellen, von tagesschau bis kicker">
      <h3>Nachrichten nach deiner Wahl</h3>
      <p>Zehn Redaktionen stehen zur Auswahl. Molesto holt ihre Schlagzeilen direkt aus den offenen Feeds, und erst nachdem du dich für eine entschieden hast.</p>
    </td>
    <td valign="top">
      <img src="bilder/downloads.webp" width="100%" alt="Download-Menü mit Geschwindigkeit, Fortschritt und fertiger Datei">
      <h3>Downloads im Blick</h3>
      <p>Tempo und Restzeit auf einen Blick, mit Pause und Fortsetzen. Dateien bis 64 MB prüft der Virenschutz von Windows schon vor dem Speichern.</p>
    </td>
  </tr>
</table>

**Außerdem dabei:** private Fenster, gespeicherte Sitzungen, Webseiten als eigene App, Passwörter speichern, Lesezeichen aus Chrome, Edge, Brave oder einer HTML-Datei übernehmen, eigener Aufgaben-Manager, QR-Code für jede Adresse und sechs Suchmaschinen zur Auswahl.

## Installieren

1. **[Setup herunterladen](https://github.com/Nictec93/molesto-updates/releases/latest)**, das ist die Datei `Molesto-Setup-…-x64.exe`.
2. Setup starten. Windows zeigt einmal „Der Computer wurde durch Windows geschützt“, weil das Setup keine Signatur hat. Mit **Weitere Informationen** und **Trotzdem ausführen** geht es weiter.
3. Auf **Installieren** klicken. Molesto steht danach im Startmenü.

> [!TIP]
> So prüfst du, ob die Datei unverändert angekommen ist: PowerShell im Ordner „Downloads“ öffnen und `Get-FileHash Molesto-Setup-*-x64.exe` eingeben. Der Wert muss mit dem SHA-256 im [Text der Version](https://github.com/Nictec93/molesto-updates/releases/latest) übereinstimmen.

**Updates** findet Molesto danach selbst. Unter **Einstellungen > Updates** legst du fest, ob sie automatisch installiert werden und ob du auch Testversionen bekommst.

## Datenschutz

Verlauf, Lesezeichen und Einstellungen liegen auf deinem PC in deinem Windows-Konto. Diese Stellen fragt Molesto zusätzlich zu den Webseiten, die du öffnest:

| Wofür | Wer wird gefragt | Wann |
| --- | --- | --- |
| Updates | GitHub | regelmäßig, der Abstand ist einstellbar |
| Symbole der Webseiten | die Webseite selbst, sonst DuckDuckGo mit dem Namen der Webseite | wenn ein Symbol fehlt |
| Nachrichten | die Redaktionen, die du ausgewählt hast | erst nach deiner Auswahl |
| Werbeliste | GitHub | nur wenn du sie lädst |
| DNS | dein Windows oder der Anbieter, den du einträgst | beim Öffnen von Webseiten |
| Anonymes Mitzählen | Google Firebase | nur nach deinem „Ja“ |

Beim Mitzählen sendet Molesto alle fünf Minuten „einer mehr“ und die Version, ohne Namen, Kennung oder besuchte Seiten. Google sieht dabei wie bei jedem Abruf die IP-Adresse, der Zähler speichert sie nicht. Für WebView2, das die Webseiten anzeigt, gelten die [Datenschutzhinweise von Microsoft](https://privacy.microsoft.com/de-de/privacystatement).

## Für Administratoren

<details>
<summary><b>Stille Installation, Ordner und Richtlinien</b></summary>

<br>

| Thema | So geht es |
| --- | --- |
| Still installieren | `Molesto-Setup-<Version>-x64.exe --quiet` im Konto des Benutzers starten, ohne erhöhte Rechte |
| Still entfernen | `"%LOCALAPPDATA%\Programs\Molesto Browser\Molesto-Setup-x64.exe" --uninstall --quiet` |
| Programm | `%LOCALAPPDATA%\Programs\Molesto Browser` |
| Daten | `%LOCALAPPDATA%\Molesto\Browser`, sie bleiben beim Aktualisieren und Entfernen erhalten |
| Voraussetzung | Microsoft Edge WebView2 Runtime. Bei Windows 11 ist sie dabei, auf einem Server vorher installieren. |
| Mitzählen festlegen | `HKLM\Software\Policies\Molesto\Browser`, DWORD `UsageCount`: `1` zählt, `0` zählt nie. Molesto fragt dann nicht mehr. |

Jede Version wird vor der Veröffentlichung automatisch auf Windows Server 2022 geprüft: Update von älteren Versionen, neue Installation, Start und ein Rundgang mit echter Maus durch die Oberfläche.

</details>

## Gut zu wissen

- Das Setup ist nicht signiert und installiert auch kein Zertifikat. Deshalb der Hinweis von Windows beim ersten Start.
- Downloads von unverschlüsselten `http`-Seiten lehnt Molesto ab.
- Hier liegen die fertigen Setups. Der Quellcode ist nicht öffentlich.

<br>

<p align="center"><sub>Schriften Inter und Inter Tight unter der SIL Open Font License. Microsoft Edge WebView2 ist ein Produkt von Microsoft. Genannte Namen gehören ihren Inhabern.</sub></p>
