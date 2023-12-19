
## Code-Dokumentation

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
