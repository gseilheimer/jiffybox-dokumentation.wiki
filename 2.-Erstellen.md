
### SSH

**Was ist SSH und wozu wird es benötigt?**

Mittels Secure Shell (SSH) können Sie eine sichere Verbindung zwischen Ihrem PC und dem Rechner, auf dem Ihre Webseite liegt, herstellen. Webmaster können so auf die Shell des Webservers zugreifen und dort Kommandos ausführen. Neben der Übermittlung von Benutzerdaten erfolgt dabei auch die Datenübertragung verschlüsselt. 

**Einige Anwendungsbeispiele für SSH:**
* Aufbau einer sicheren Verbindung zum Server und sichere Übertragung von Dateien
* Editieren von Dateien direkt auf dem Server
* Datensicherung z.B. Erstellen und Einspielen von Datenbankdumps
* Zugriff auf Ihre MySQL-Datenbank bei DomainFactory über ein externes Datenbanktool
* Setzen von Dateirechten

#### Generieren eines SSH-Schlüssel (Windows mit Putty)

Um einen SSH-Schlüssel mit PuTTYgen erzeugen, gehen Sie folgendermaßen vor:

1. Öffnen Sie das Programm PuTTYgen.
2. Für Art der Schlüssel zu erzeugen , wählen Sie SSH-2 RSA .
3. Klicken Sie auf die Generieren Schaltfläche.
4. Bewegen Sie die Maus in den Bereich unterhalb der Fortschrittsbalken. Wenn der Fortschrittsbalken voll ist, erzeugt PuTTYgen Ihr Schlüsselpaar.
5. Geben Sie ein Passwort im Schlüssel Passwort - Feld. Geben Sie das gleiche Passwort in das Passphrase bestätigen Feld. Sie können einen Schlüssel ohne Passwort verwenden, aber dies wird nicht empfohlen.
6. Klicken Sie auf den Speichern privaten Schlüssel , um den privaten Schlüssel zu speichern. Warnung!Sie müssen den privaten Schlüssel speichern. Sie werden es brauchen , um Ihre Maschine zu verbinden.
7. Ein Rechtsklick auf das Textfeld mit der Bezeichnung Public - Key für das Einfügen in OpenSSH authorized_keys - Datei und wählen Sie Alles auswählen .
8. Rechtsklicken Sie wieder in demselben Textfeld und wählen Sie Kopieren .

#### Generieren eines SSH-Schlüssel (MacOS - Terminal)

Ein SSH - Schlüssel besteht aus einem Paar von Dateien. Eine davon ist der private Schlüssel, die Sie nie jemandem geben sollte. Der andere ist der öffentliche Schlüssel. Sie werden einen öffentlichen Schlüssel müssen in VMs und Smartmachines Sie Bereitstellung loggt sein . Wenn Sie Ihren Schlüssel generieren, werden Sie verwenden ssh-keygen zu speichern die Schlüssel an einem sicheren Ort , so dass Sie die Anmeldeaufforderung umgehen kann , wenn sie Ihre smartmachine verbinden.

**Um SSH-Schlüssel in Mac OS X zu erzeugen, gehen Sie folgendermaßen vor:**

1. Geben Sie den folgenden Befehl in das Terminal-Fenster. 
`ssh-keygen -t rsa`
Dadurch wird der Schlüsselerstellung. Wenn Sie diesen Befehl ausführen, das ssh-keygen Programm dazu auffordert, wo , um anzuzeigen , den Schlüssel zu speichern.
2. Drücken Sie die Eingabetaste , um das Standardverzeichnis zu akzeptieren. Der ssh-keygen Programm dazu auffordert, für ein Passwort.
Geben Sie ein Passwort aus. Sie können auch die Eingabetaste drücken, um den Standardwert (kein Passwort) zu akzeptieren. Dies wird jedoch nicht empfohlen.
Warnung! Sie müssen das Passwort ein zweites Mal einzugeben, um fortzufahren.
3. Nachdem Sie das Passwort bestätigen, erzeugt das System das Schlüsselpaar.