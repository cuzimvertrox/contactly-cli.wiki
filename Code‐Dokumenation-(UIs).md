
## Code-Dokumentation für UI-Klassen

### `AdressbookUI`

#### `public static void ShowAddressBookScreen()`

Diese Methode zeigt das Adressbuch in der Konsole an und ermöglicht dem Benutzer, auf verschiedene Funktionen zuzugreifen.

    public static void ShowAddressBookScreen()
    {
        // Löscht die Konsole und zeigt das Adressbuch-Logo an
        Console.Clear();
        PrintLines(addressBookLogoLines);
    
        // Zeigt die Liste der Kontakte und Menüoptionen an
        DisplayContacts();
        ShowMenu();
    }`

### `CreateContactUI`

#### `public static void ShowCreateContactScreen()`

Diese Methode zeigt das Formular zum Erstellen eines neuen Kontakts in der Konsole an und führt den Benutzer durch den Prozess.


    public static void ShowCreateContactScreen()
    {
        // Erstellt einen neuen Kontakt
        var contact = new Contact();
        RenderContactScreen(contact);
    
        // Fordert den Benutzer auf, die Kontaktinformationen einzugeben
        contact.FirstName = GetInputFromUser("Vorname ", ref contact);
        contact.LastName = GetInputFromUser("Nachname ", ref contact);
        // ...
    
        // Zeigt Menüoptionen zum Speichern oder Abbrechen an
        ShowSaveOrCancelMenu(contact);
    }
    
### `SettingsUI`

#### `public static void ShowSettingsScreen()`

Diese Methode zeigt die Einstellungen in der Konsole an und ermöglicht dem Benutzer, Einstellungen zu ändern.


    public static void ShowSettingsScreen()
    {
        // Löscht die Konsole und zeigt das Einstellungen-Logo an
        Console.Clear();
        PrintLines(settingsLogoLines);
    
        // Zeigt die Einstellungen und Menüoptionen an
        DisplaySettings();
        ShowMenu();
    }

### `OpenContactUI`

#### `public static void ShowContactDetails(Contact contact)`

Diese Methode zeigt die Details eines ausgewählten Kontakts in der Konsole an.


    public static void ShowContactDetails(Contact contact)
    {
        // Löscht die Konsole und zeigt das Kontakt-Logo an
        Console.Clear();
        PrintLines(contactLogoLines);
    
        // Zeigt die Details des ausgewählten Kontakts an
        DisplayContactDetails(contact);
    
        // Zeigt Menüoptionen zum Bearbeiten oder Löschen des Kontakts an
        ShowOptions(contact);
    }

  
Verstanden! Hier sind die ausführlichen Dokumentationen für die letzten beiden Methoden in den UI-Klassen:

### `DeleteContactUI`

#### `public static void ShowDeleteContactScreen(Contact contact)`

Diese Methode zeigt das Formular zum Löschen eines Kontakts in der Konsole an und führt den Benutzer durch den Löschprozess.


    public static void ShowDeleteContactScreen(Contact contact)
    {
        // Löscht die Konsole und zeigt das Löschlogo an
        Console.Clear();
        PrintLines(deleteContactLogo);
        Console.WriteLine($"\n\tSind Sie sicher, dass Sie den Kontakt {contact.FirstName} {contact.LastName} löschen möchten? (J/N)");
    
        // Zeigt eine Eingabeaufforderung und wartet auf Benutzereingabe
        Console.SetCursorPosition(0, Console.WindowHeight - 3);
        Console.Write("Bestätigung (J/N): ");
        var input = AppInputMenuController.ShowInputField<string>();
    
        if (input.Equals("J", StringComparison.OrdinalIgnoreCase) || input.Equals("Y", StringComparison.OrdinalIgnoreCase))
        {
            // Löscht den Kontakt und zeigt eine Erfolgsmeldung an
            VCFController.DeleteContact(contact.FileName);
            Console.Clear();
            PrintLines(deleteContactLogo);
            Console.WriteLine($"\n\tKontakt {contact.FirstName} {contact.LastName} wurde erfolgreich gelöscht.");
            ShowOptions();
        }
        else
        {
            // Zeigt eine Abbruchmeldung und kehrt zum Hauptmenü zurück
            Console.Clear();
            PrintLines(deleteContactLogo);
            Console.WriteLine("\nLöschvorgang abgebrochen.");
            ShowOptions();
        }
    
        // Wartet auf Benutzereingabe und kehrt zum Hauptmenü zurück
        Console.WriteLine("Drücken Sie eine beliebige Taste, um zurückzukehren.");
        Console.ReadKey();
        HomeUI.ShowHomeScreen();
    }

### `EditContactUI`

#### `public static void ShowEditContactScreen(Contact contact)`

Diese Methode zeigt das Formular zum Bearbeiten eines vorhandenen Kontakts in der Konsole an und ermöglicht dem Benutzer, die Kontaktdaten zu ändern.


    public static void ShowEditContactScreen(Contact contact)
    {
        // Löscht die Konsole und zeigt das Bearbeitungslogo an
        Console.Clear();
        PrintLines(editContactLogo);
        Console.WriteLine("\tBearbeiten Sie die Kontaktdaten:\n");
    
        // Zeigt die aktuellen Kontaktdaten an und ermöglicht deren Bearbeitung
        contact.FirstName = GetInputFromUser("Vorname ", ref contact);
        contact.LastName = GetInputFromUser("Nachname ", ref contact);
        contact.Company = GetInputFromUser("Firma ", ref contact);
        contact.Email = GetInputFromUser("E-Mail (ex. name@mail.tld)", ref contact);
        contact.Phone = GetInputFromUser("Telefon (ex. 072354628553)", ref contact);
        contact.Address = GetInputFromUser("Adresse ", ref contact);
        contact.Birthday = GetInputFromUser("Geburtstag (ex. 16.03.2001)", ref contact);
    
        // Zeigt die aktualisierten Kontaktdaten an
        RenderContactScreen(contact);
    
        // Zeigt Menüoptionen zum Speichern oder Abbrechen an
        ShowSaveOrCancelMenu(contact);
    }
