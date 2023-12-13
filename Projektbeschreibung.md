## Projektbeschreibung 

Das Ziel dieses Projekts ist die Entwicklung einer WPF-Anwendung für einen Kleider-Shop. Die Anwendung soll es Benutzern ermöglichen, Kleidungsstücke zu durchsuchen, Details zu einzelnen Produkten anzuzeigen, Artikel in den Warenkorb zu legen und den Bestellvorgang abzuschließen. Die Benutzeroberfläche wird intuitiv gestaltet, um ein angenehmes Einkaufserlebnis zu gewährleisten.

## Hauptmerkmale

1. **Produktliste und Detailansicht:** Die Anwendung bietet eine übersichtliche Liste von Kleidungsstücken, die nach verschiedenen Kategorien gefiltert werden können. Durch Klicken auf ein Produkt können detaillierte Informationen angezeigt werden, einschließlich Preis, Größe, Farboptionen und Produktbewertungen.

2. **Warenkorb-Management:** Benutzer können Artikel in den Warenkorb legen, diesen bearbeiten, Produkte entfernen oder die Anzahl der Artikel anpassen. Der Warenkorb ermöglicht es den Benutzern, ihre ausgewählten Produkte vor dem Kauf zu überprüfen.

3. **Such- und Filtersystem:** Die Anwendung enthält eine effiziente Such- und Filterschnittstelle, die es Benutzern ermöglicht, gezielt nach bestimmten Kleidungsstücken zu suchen. Filteroptionen können nach Kategorie, Preisbereich, Marke und anderen Kriterien angepasst werden.

4. **Checkout-Prozess:** Ein nahtloser und benutzerfreundlicher Checkout-Prozess ermöglicht es den Kunden, ihre Bestellung einfach abzuschließen. Dies umfasst die Eingabe von Versandinformationen, Auswahl der Zahlungsmethode und Bestätigung der Bestellung.

## Entwicklungsansatz:

Das Projekt wird in C# unter Verwendung der Windows Presentation Foundation (WPF) entwickelt. Der Einsatz von XAML wird genutzt, um die Benutzeroberfläche zu gestalten, und die Funktionalität wird in C#-Code implementiert. Die Anwendung wird in verschiedene Module unterteilt, um eine klare Struktur und Wartbarkeit zu gewährleisten.

1. **Datenbankintegration:** Zur Verwaltung von Produktdaten wird eine Datenbank verwendet. Der Einsatz von Entity Framework ermöglicht eine effiziente Datenzugriffschicht.

2. **MVVM-Architektur:** Das Model-View-ViewModel (MVVM)-Muster wird verwendet, um die Anwendung zu strukturieren. Dies ermöglicht eine klare Trennung von Benutzeroberfläche, Logik und Daten.

3. **Testgetriebene Entwicklung (TDD):** Durch die Implementierung von Tests während der Entwicklung wird die Qualität und Robustheit der Anwendung sichergestellt. Unit-Tests werden für wichtige Funktionen und Module erstellt.

4. **Responsives Design:** Die Benutzeroberfläche wird so gestaltet, dass sie auf verschiedene Bildschirmgrößen reagiert, um eine optimale Benutzererfahrung auf verschiedenen Geräten zu gewährleisten.

5. **Versionskontrolle:** Git wird für die Versionskontrolle eingesetzt, um Änderungen nachverfolgen zu können und eine kollaborative Entwicklung zu ermöglichen.