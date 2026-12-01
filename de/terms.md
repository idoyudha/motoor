---
layout: page
title: Allgemeine Geschäftsbedingungen
permalink: /de/terms/
ref: /terms/
lang: de
updated: 2026-12-01
lede: "Die Regeln für die Nutzung von Motoor, was Premium umfasst und wofür wir verantwortlich sind und wofür nicht."
description: "Die Regeln für die Nutzung von Motoor, was Premium umfasst und wofür wir verantwortlich sind und wofür nicht."
---
{% assign p = site.privacy %}
{% assign dev = site.developer %}
{% assign t = site.data.i18n[page.lang] %}
{% assign lp = '' %}{% if page.lang != 'en' %}{% assign lp = '/' | append: page.lang %}{% endif %}

<p class="mt-doc__meta">Dies ist eine Übersetzung. Weicht sie von der <a href="{{ '/terms/' | relative_url }}">englischen Fassung</a> ab, gilt die englische Fassung.</p>

<div class="mt-note"><strong>Kurz gesagt.</strong> Motoor ist ein Fahrtenbuch für Ihre Fahrzeuge. Ihre Einträge gehören Ihnen, und Sie können jederzeit eine Kopie davon bei uns anfordern, in jedem Tarif. Premium wird über Google Play oder den App Store abgerechnet, und Sie können es dort jederzeit kündigen. Erinnerungen sind eine Orientierung: Prüfen Sie immer den offiziellen Wartungsplan Ihres Fahrzeugs.</div>

## Zustimmung zu diesen Bedingungen

Diese Bedingungen sind eine Vereinbarung zwischen Ihnen und **{{ dev.name }}** („wir“, „uns“), der Motoor entwickelt und veröffentlicht. Sie gelten für die Motoor-App unter Android und iOS, für die von Motoor erstellten Freigabeseiten und für diese Website. Mit der Nutzung von Motoor stimmen Sie ihnen zu. Wenn Sie nicht zustimmen, nutzen Sie die App bitte nicht.

Wie wir mit Ihren personenbezogenen Daten umgehen, erklärt die [Datenschutzerklärung]({{ lp | append: '/privacy/' | relative_url }}), die Teil dieser Bedingungen ist.

## Wer Motoor nutzen darf

Sie müssen mindestens {{ p.min_age }} Jahre alt sein, um Motoor zu nutzen. Wenn Sie nach dem Recht Ihres Wohnorts noch nicht volljährig sind, brauchen Sie die Erlaubnis eines Elternteils oder Erziehungsberechtigten. Sie müssen Motoor im Einklang mit den für Sie geltenden Gesetzen nutzen.

## Ihr Konto

Sie melden sich mit Google an, unter iOS auch mit Apple, oder mit Ihrer E-Mail-Adresse und einem Passwort. Ein Konto ist nötig, um Fahrzeuge anzulegen. Schützen Sie Ihr Passwort und Ihr Google- oder Apple-Konto: Wer sich damit anmelden kann, kann Ihr Fahrtenbuch öffnen. Schreiben Sie uns an [{{ dev.email }}](mailto:{{ dev.email }}), wenn Sie glauben, dass jemand anderes Ihr Konto benutzt hat.

## Free und Premium

**Free** bietet Ihnen ein vollständiges Fahrtenbuch für ein aktives Fahrzeug: Tanken und Laden, Wartungen, Kosten, Wartungs- und Verlängerungserinnerungen sowie Verlauf.

**Premium** hebt die Fahrzeuggrenze auf und bietet zusätzliche Funktionen wie eigene Wartungs- und sonstige Erinnerungen, das Scannen von Belegen, das Teilen des Fahrzeugverlaufs und die Übertragung eines Fahrzeugs. Es kostet **1,30 US$ pro Monat** oder **10,80 US$ pro Jahr**. Die Preise sind in US-Dollar festgelegt; der Store kann sie in Ihrer Landeswährung anzeigen und lokale Steuern hinzufügen.

**Dateilimits.** Free umfasst 1 Foto und 1 Dokument pro Fahrzeug sowie 1 Anhang pro Eintrag oder Erinnerung. Premium umfasst 10 Fotos und 10 Dokumente pro Fahrzeug sowie 5 Anhänge pro Eintrag oder Erinnerung. Jede Datei darf bis zu 10 MB groß sein.

- Premium wird über **Google Play** oder den **App Store** abgerechnet und verlängert sich nach deren Bedingungen automatisch, bis Sie kündigen.
- Sie können jederzeit im Store kündigen. Premium bleibt bis zum Ende des bezahlten Zeitraums aktiv.
- Wenn Premium endet, gelten wieder die Free-Grenzen, aber **nichts wird gelöscht**. Ihr erstes Fahrzeug bleibt aktiv, alle anderen sind schreibgeschützt, bis Sie erneut abonnieren.
- Erstattungen übernimmt der Store, in dem Sie gekauft haben, nach seinen eigenen Regeln. Siehe die [Support-Seite]({{ lp | append: '/support/' | relative_url }}).

Wenn wir den Preis ändern, informiert Sie der Store, bevor der neue Preis für Ihr Abo gilt.

## Ihr Fahrtenbuch gehört Ihnen

Alles, was Sie in Motoor eingeben (Fahrzeuge, Einträge, Fotos, Belege und Notizen), sind Ihre Inhalte, und sie gehören Ihnen. Sie erteilen uns eine beschränkte Lizenz, Ihre Inhalte zu speichern, zu sichern und zu synchronisieren und sie Ihnen sowie den Personen anzuzeigen, mit denen Sie sie teilen. Für nichts anderes verwenden wir sie.

Sie können jederzeit per E-Mail an [{{ dev.email }}](mailto:{{ dev.email }}) eine Kopie Ihres Fahrtenbuchs, einschließlich der Belege, anfordern, in Free und Premium.

Sie sind für Ihre Inhalte verantwortlich. Laden Sie nichts hoch, wozu Ihnen die Rechte fehlen.

## Fahrzeug teilen und übertragen

Beide Funktionen gehören zu Premium.

- **Verlauf teilen** erstellt einen schreibgeschützten Link zum Verlauf eines Fahrzeugs. Der Link läuft nach 24 Stunden ab, und Sie können ihn früher widerrufen. Bis dahin kann ihn jeder öffnen, der ihn hat.
- **Eigentum übertragen** erstellt einen Einmalcode, der nach 24 Stunden abläuft. Der Empfänger muss Premium haben. Sobald der Code eingelöst ist, ist die Übertragung **endgültig**: Das Fahrzeug mit Verlauf und Belegen geht an den Empfänger über, und Ihre Kopie wird schreibgeschützt.

Sie sind dafür verantwortlich, an wen Sie Links und Codes weitergeben. Eine eingelöste Übertragung können wir nicht rückgängig machen.

## Belege scannen

Das Scannen von Belegen gehört zu Premium. Motoor liest Beträge, Datum und Ort aus einem Beleg und trägt sie für Sie ein. Das sind Vorschläge: Sie prüfen und bestätigen jedes Feld, bevor etwas gespeichert wird, und Sie sind für das Gespeicherte verantwortlich. Der Kilometerstand wird nie aus einem Beleg gelesen.

## Erinnerungen sind eine Orientierung

Motoor schlägt Wartungsintervalle aus dem Serviceheft des Herstellers, aus üblicher Werkstattpraxis oder aus Ihren eigenen Angaben vor, und jedes Intervall zeigt seine Herkunft. Erinnerungen hängen von den Kilometerständen und Daten ab, die Sie eingeben.

Erinnerungen sind eine Orientierung, keine fachliche Beratung. Prüfen Sie immer den offiziellen Wartungsplan Ihres Fahrzeugs und folgen Sie dem Rat einer qualifizierten Werkstatt. Motoor ist nicht verantwortlich für versäumte, verspätete oder fehlerhafte Wartung oder daraus entstehende Schäden.

Verlängerungserinnerungen für Kfz-Steuer, Versicherung, Hauptuntersuchung und Führerschein verwenden die Fälligkeitsdaten, die Sie eingeben. Gleichen Sie sie mit Ihren Unterlagen und der ausstellenden Behörde oder Versicherung ab. Motoor ist nicht verantwortlich für Bußgelder, erloschenen Versicherungsschutz oder andere Nachteile durch eine versäumte oder verspätete Verlängerung.

## Zulässige Nutzung

Bei der Nutzung von Motoor dürfen Sie nicht:

- gegen Gesetze oder Rechte anderer verstoßen
- Inhalte hochladen, die rechtswidrig oder schädlich sind oder die Sie nicht teilen dürfen
- versuchen, auf Konten, Daten oder Systeme zuzugreifen, die nicht Ihnen gehören
- die App oder unsere Server kopieren, zurückentwickeln, weiterverkaufen oder stören, außer soweit das Gesetz es erlaubt
- Motoor zum Versand von Spam oder Schadcode verwenden

Wir können ein Konto sperren oder schließen, das gegen diese Regeln verstößt. Wo möglich, informieren wir Sie vorher und nennen den Grund.

## Verfügbarkeit

Motoor funktioniert offline, und Ihr Fahrtenbuch bleibt auf Ihrem Telefon. Anmeldung, Sicherung, Belegscan, Teilen und Übertragungen brauchen eine Verbindung und unsere Server.

Wir bemühen uns, Motoor am Laufen zu halten, können aber nicht versprechen, dass es immer verfügbar oder fehlerfrei ist. Wir können Funktionen ändern, hinzufügen oder einstellen. Wenn wir eine Funktion, auf die Sie sich verlassen, oder Motoor insgesamt einstellen, kündigen wir das, wo möglich, in der App an, damit Sie Zeit haben, eine Kopie Ihres Fahrtenbuchs anzufordern.

## Konto löschen

Sie können Motoor jederzeit nicht mehr nutzen. Um Ihr Konto zu löschen, öffnen Sie **Einstellungen → Profil → Konto löschen** und bestätigen.

Ihr Konto wird sofort gesperrt. {{ p.deletion_grace_days }} Tage lang können Sie es durch erneutes Anmelden wiederherstellen; danach werden Konto und Fahrtenbuch endgültig gelöscht. Das Löschen des Kontos kündigt Ihr Abo nicht: Kündigen Sie es im Store. Wenn Sie die App nicht mehr haben, siehe die [Support-Seite]({{ lp | append: '/support/#delete-your-data' | relative_url }}). Die [Datenschutzerklärung]({{ lp | append: '/privacy/' | relative_url }}) erklärt, was wann gelöscht wird.

## Haftungsausschlüsse

Motoor wird „wie besehen“ und „wie verfügbar“ bereitgestellt. Soweit gesetzlich zulässig, geben wir keine Zusagen über diese Bedingungen hinaus, auch nicht, dass die App jeden Bedarf erfüllt oder dass jede Berechnung, etwa von Verbrauch, Kosten oder Wechselkursen, exakt ist. Prüfen Sie wichtige Zahlen selbst.

## Haftungsbeschränkung

Soweit gesetzlich zulässig, haften wir nicht für indirekte Schäden oder Folgeschäden, etwa entgangenen Gewinn, Datenverlust oder Schäden am Fahrzeug, die aus Ihrer Nutzung von Motoor entstehen. Unsere Gesamthaftung Ihnen gegenüber ist auf den Betrag begrenzt, den Sie in den 12 Monaten vor dem Anspruch für Premium bezahlt haben. Nichts in diesen Bedingungen beschränkt eine Haftung, die gesetzlich nicht beschränkt werden kann, oder nimmt Ihnen Rechte als Verbraucher.

## Anwendbares Recht

Diese Bedingungen unterliegen dem Recht der **Republik Indonesien**. Bei Streitigkeiten wenden Sie sich bitte zuerst an uns; wir bemühen uns um eine Lösung. Zwingende Verbraucherschutzrechte an Ihrem Wohnort bleiben unberührt.

## Änderungen dieser Bedingungen

Wenn wir diese Bedingungen ändern, aktualisieren wir das Datum oben auf dieser Seite. Ist eine Änderung für Ihre Nutzung von Motoor wichtig, informieren wir Sie außerdem in der App, bevor sie wirksam wird. Wenn Sie Motoor danach weiter nutzen, akzeptieren Sie die neuen Bedingungen.

## Kontakt

Fragen zu diesen Bedingungen richten Sie an **{{ dev.name }}** unter [{{ dev.email }}](mailto:{{ dev.email }}). Wir antworten {{ t.ui.response_time }}.
