# Zahlungssystem
Da das Geschäftsmodell der Batta eG finanzielle Transaktionen vorsieht, stellte sich früh die Frage, ob wir diese selbst leisten oder einen externen Zahlungsdienstleister nutzen. Da das Auftreten als Zahlungsdienstleister mit viel [rechtlichen Schritten und Lizenzkosten](https://github.com/Amythethird/Batta/wiki/Rechtlicher-Rahmen---Zahlung#zahlungsdiensteaufsichtsgesetz-zag) verbunden ist und wir was diese Thematik angeht, auf bewährte Lösungen setzen wollen, entschieden wir uns dazu deinen externen Zahlungsdienstleister zu nutzen.

# Die Voraussetzungen
Das Geschäftsmodell der Batta eG schränkte die Auswahl der Zahlungsdienstleister ein. Wir wollen einen Zahlungsdienstleister, der möglichst *White Label* ist. Dadurch nutzen wir zwar einen Zahlungsdienstleister, die Händler, die sie bei uns registrieren, bekommen davon jedoch nichts mit. Auch auf etwaigen Rechnungen, welche der Händler von uns bekommt, ist der Zahlungsdienstleister nicht ersichtlich.
 Die zweite Schwierigkeit war es, einen Zahlungsdienstleister zu finden, der lizenziert ist, Geld treuhänderisch zu verwalten. Die treuhänderische Verwaltung ist notwendig, da unser Geschäftsmodell auf Servicegebühren basiert, die wir von jedem Verkauf bekommen. Aus diesem Grund muss das Geld an einer Stelle durch unser System laufen bzw. unser System muss über den Geldfluss informiert werden und muss diesen beeinflussen können.
Basierend auf diesen Anforderungen erstellten wir einen Transaktionsfluss.
![Rudimentärer Payment Flow](https://github.com/Amythethird/Batta/blob/acvm007-Zahlungsbilder/Images/Payment%20Flow.png "Payment Flow")
Basierend auf diesem Transaktionsfluss begann unsere Suche nach einem geeigneten Zahlungsdienstleister.

# Die Kandidaten
Unser Project Owner Jan Kus schlug als Zahlungsweg die EBICS-Box vor. Diese ist kein Zahlungsdienstleister per se, sondern setzt auf das EBICS Protokoll der Banken. Dies hätte aber sehr viel manuellen Aufwand für uns bedeutet und erfordert, dass wir das Treuhandkonto selber führen. Dasselbe gilt für das FinTS Verfahren, welches ebenfalls von deutschen Banken genutzt wird, um die Kommunikation zwischen Bank und Bankkonto zu automatisieren. Diese beiden Ansätze waren unserem Zwecke nicht dienlich, weshalb wir uns auf drei bekannte Zahlungsdienstleister festlegten, die wir vergleichen wollten.
- [GoCardless](https://gocardless.com/)
- [Stripe](https://stripe.com/en-de)
- [MangoPay](https://mangopay.com/

# Die Entscheidung
Für jeden dieser Kandidaten wurde ein Proof Of Concept erstellt, um deren API und Onboarding Prozess zu testen. Alle drei dieser Dienstleister sind sehr gut dokumentiert, weshalb die Entwicklung der POCs problemlos möglich war. Für jeden Zahlungsdienstleister musste sich Batta jeweils registrieren, um Zugang zur API zu erhalten. Nachdem dieser Schritt einmalig manuell ausgeführt wurde, wurde getestet, ob Händler auf der Plattform registriert werden können. Dabei stellte sich bei den ersten beiden Zahlungsdienstleistern GoCardless und Stripe heraus, dass beide eine Legitimation des Kunden verlangen. Diese Legitimierung muss der Kunde selbst vornehmen, was extra Aufwand für die Händler bedeutet hätte. Dies wollten wir möglichst vermeiden. Bei MangoPay erfolgt diese Legitimation In-House. Da MangoPay selbst eine Banklizenz hat, kann diese Legitimation mit einem Dokumentenupload über unsere Plattform direkt mit angestoßen werden. Dieser Fakt und das MangoPay komplett White Label ist haben uns dazu veranlasst. MangoPay als zukünftigen Zahlungsdienstleister zu verwenden.
Als E-Wallet Lösung übernimmt MangoPay die treuhänderische Verwaltung der Gelder und auch die Auszahlung. Die [Zahlungsmöglichkeiten](https://support.mangopay.com/s/article/which-payment-methods-does-mangopay-support?language=de) bei MangoPay sind sehr umfangreich und reichen von SEPA über Klarna und Paypal bis hin zu Kreditkartenzahlungen. Also auch internationale Zahlungen sind hiermit möglich, was uns schnelleres Wachstum erlaubt.
Auch die erwähnten Schwierigkeiten im vorherigen Abschnitt zum [ZAG](https://github.com/Amythethird/Batta/wiki/Rechtlicher-Rahmen---Zahlung#zahlungsdiensteaufsichtsgesetz-zag) sind durch die Banklizenz von MangoPay nichtig.
![MangoPay Zahlungsverkehr](https://docs.mangopay.com/uploads/medias/marketplace-workflow-4.png)
Mit MangoPay können wir als Platform die Händler anlegen. Wallets werden automatisch für diese erstellt, sobald der Händler eine Zahlung erhält. Batta kann diesen Zahlungsfluss überwachen und direkt Gebühren einstreichen.
VIDEO
