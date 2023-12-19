# Projektaufbau

Dieses Projekt besteht aus verschiedenen Dateien und Verzeichnissen, die für die Funktionalität und die Benutzeroberfläche verantwortlich sind. Hier ist die Hierarchie der Dateien und Verzeichnisse:

- **root/**
  - **Main**: Die Hauptanwendungsdatei, die das Programm startet.
- **Controller/**
  - **AppInputMenuController.cs**: Verwaltet die Benutzereingabe und validiert sie.
  - **AppSwitchMenuController.cs**: Verwaltet das Hauptmenü und steuert die Navigation.
  - **ConfigController.cs**: Behandelt die Konfigurationsdatei und den Pfad zum Speichern von Kontakten.
  - **InputValidationController.cs**: Validiert Benutzereingaben, z. B. E-Mail-Adressen, Telefonnummern und Geburtstage.
  - **VCFController.cs**: Steuert das Lesen, Speichern, Aktualisieren und Löschen von Kontakten in VCF-Dateien.
- **UI/**
  - **AdressbookUI.cs**: Zeigt das Adressbuch mit den gespeicherten Kontakten an und ermöglicht die Navigation.
  - **CreateContactUI.cs**: Ermöglicht das Erstellen eines neuen Kontakts und die Eingabe von Kontaktinformationen.
  - **SettingsUI.cs**: Zeigt die Einstellungen an und ermöglicht das Ändern des Pfads zum Speichern von Kontakten.
  - **OpenContactUI.cs**: Ermöglicht das Öffnen und Anzeigen eines vorhandenen Kontakts.
  - **HomeUI.cs**: Das Hauptmenü der Anwendung, von dem aus verschiedene Funktionen ausgewählt werden können.
  - **DeleteContactUI.cs**: Ermöglicht das Löschen eines vorhandenen Kontakts nach Bestätigung.
  - **EditContactUI.cs**: Ermöglicht das Bearbeiten und Aktualisieren eines vorhandenen Kontakts.

Diese Dateien und Verzeichnisse sind für die Funktionalität und die Benutzeroberfläche des Projekts verantwortlich und tragen zu einer strukturierten Codebasis bei.
