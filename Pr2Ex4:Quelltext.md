Praktikum 2, Aufgabe 4 // Source Code für ein gegebenes Klassendiagramm

Assignee: Nikoliai // Reviewer: Uhrig // [zum Issue](https://github.com/sweIhm-ws2018-19/skillproject-di-3/issues/1)

Abgelegt unter: [Git Repository](https://github.com/sweIhm-ws2018-19/skillproject-di-3/tree/master/UML/pr2Ex4)

```
public class Konto {
    private String bezeichnung;
    
    public Geldbetrag saldo();
    public Geldbetrag (Geldbetrag betrag);
    private Kunde [] zeichnungsberechtigter;
}

public abstract class Kunde {
    private Konto [] konto;
}

public class Privatkunde extends Kunde {
    private String vorname;
    private String nachname;
    private Adresse postAdresse;
}

public class Geschaeftskunde extends Kunde {
    private String firmenname;
    private Adresse domizilAdresse;
}

public class Adresse {
    private String strasse;
    private int hausnummer;
    private String plz;
    private String ort;

    Privatkunde[] privatkunde;
    Geschaeftskunde[] geschaeftskunde;  
}
```