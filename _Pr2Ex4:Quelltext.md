# Praktikum 2, Aufgabe 4
## Source Code für ein gegebenes Klassendiagramm 
Abgelegt unter: [Git Repository](https://github.com/sweIhm-ws2018-19/skillproject-di-3/tree/master/UML/praktikum2/pr2Ex4)

Assignee: nikoliai // Reviewer: carnesirone

[zum Issue](https://github.com/sweIhm-ws2018-19/skillproject-di-3/issues/1)
```
public class Konto {
    private String bezeichnung;
    public Geldbetrag saldo();
    public Geldbetrag (Geldbetrag betrag);
    private Kunde[] zeichnungsberechtigter;

    public Konto(Kunde[] zeichnungsberechtigter) {
        if (zeichnungsberechtigter.length <= 0) {
            System.out.println("Es muss mindestens ein Zeichungsberechtigter existieren.");
            System.exit(0);
        }
        this.zeichnungsberechtigter = zeichnungsberechtigter;
    }
}

public abstract class Kunde {
    private Konto[] konto;

    public Kunde(Konto[] konto) {
        if (konto.length <= 0) {
            System.out.println("Es muss mindestens ein Konto existieren.");
            System.exit(0);
        }
        this.konto = konto;
    }
}

public class Privatkunde extends Kunde {
    private String vorname;
    private String nachname;
    private Adresse postAdresse;

    public Privatkunde(Konto[] konto, String vorname, String nachname, Adresse postAdresse) {
        super(konto);
        this.vorname = vorname;
        this.nachname = nachname;
        this.postAdresse = postAdresse;
    }
}

public class Geschaeftskunde extends Kunde {
    private String firmenname;
    private Adresse domizilAdresse;

    public Geschaeftskunde(Konto[] konto, String firmenname, Adresse domizilAdresse) {
        super(konto);
        this.firmenname = firmenname;
        this.domizilAdresse = domizilAdresse;
    }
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