
## Code-Dokumentation

In dieser Dokumentation handelt es sich nur um Stich wörtliche Referenzen der einzelnen Methoden

### `AppInputMenuController`

#### `public static T ShowInputField<T>()`

Diese Methode zeigt ein Eingabefeld in der Konsole an und gibt die vom Benutzer eingegebene Daten zurück.

    public static T ShowInputField<T>()
    {
        Console.CursorVisible = true;
    
        string input;
        bool isValidInput;
        T convertedValue = default;
    
        do
        {
            RenderInputField();
            input = HandleInputField();
            isValidInput = TryConvertInput<T>(input, out convertedValue);
    
            if (!isValidInput)
            {
                Console.WriteLine("Ungültige Eingabe. Bitte erneut versuchen.");
            }
    
        } while (!isValidInput);
    
        // Cursor ausblenden
        Console.CursorVisible = false;
    
        // Rückgabe des konvertierten Eingabewerts
        return convertedValue;
    }



### `AppSwitchMenuController`

#### `public static void ShowMenu(List<MenuOption> options)`

Diese Methode zeigt ein Menü in der Konsole an und verarbeitet die Benutzereingabe basierend auf den verfügbaren Menüoptionen.



    public static void ShowMenu(List<MenuOption> options)
    {
        // Cursor ausblenden
        Console.CursorVisible = false;
    
        RenderMenu(options);
    
        while (true)
        {
            ConsoleKeyInfo keyPress = Console.ReadKey(true);
    
            // Überprüfen, ob der gedrückte Schlüssel einer der Menüoptionen entspricht
            var matchedOption = options.FirstOrDefault(option => option.Key == keyPress.Key);
    
            if (matchedOption != null)
            {
                Console.Clear();
                matchedOption.Action();
    
                // Menü neu rendern nach Ausführung einer Aktion
                RenderMenu(options);
            }
        }
    }


### `ConfigController`

#### `public static void CheckConfig()`

Diese Methode überprüft, ob die Konfigurationsdatei vorhanden ist und erstellt sie gegebenenfalls.


    public static void CheckConfig()
    {
        try
        {
            if (!File.Exists(ConfigFilePath))
            {
                CreateConfigFile();
            }
            else
            {
                string pathValue = ReadConfig("path");
                if (!IsValidPath(pathValue))
                {
                    string defaultPath = CreateDefaultPath();
                    WriteConfig("path", defaultPath);
                }
            }
        }
        catch (Exception ex)
        {
            Console.WriteLine("Fehler beim Lesen der Konfigurationsdatei: " + ex.Message);
            CreateConfigFile();
        }
    }



### `InputValidationController`

#### `public static bool IsValidEmail(string email)`

Diese Methode überprüft, ob die übergebene Zeichenfolge eine gültige E-Mail-Adresse ist.


    public static bool IsValidEmail(string email)
    {
        return Regex.IsMatch(email, @"^[^@\s]+@[^@\s]+\.[^@\s]+$");
    }



### `VCFController`

#### `public static List<Contact> ReadContacts()`

Diese Methode liest alle vorhandenen Kontakte aus den VCF-Dateien und gibt eine Liste von Kontaktobjekten zurück.


    public static List<Contact> ReadContacts()
    {
        var contacts = new List<Contact>();
        string path = ConfigController.ReadConfig("path");
    
        if (!ConfigController.IsValidPath(path))
        {
            Console.WriteLine("The path to the contacts is not valid or not set.");
            return contacts;
        }
    
        foreach (var file in Directory.GetFiles(path, "*.vcf"))
        {
            var contact = ParseVCF(file);
            contacts.Add(contact);
        }
    
        return contacts.OrderBy(c => c.LastName).ThenBy(c => c.FirstName).ToList();
    }
