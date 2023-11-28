Als nächstes sollte die Software von GitHub runtergeladen werden.
Falls ihr einen Github Account habt, macht das am besten über [SSH](https://kinsta.com/de/blog/erzeugen-ssh-key/).
Ansonsten könnt ihr auch einfach das Projekt in einer [.zip Datei](https://github.com/RT-CUSTOMZ/Spotify-Controller/archive/refs/heads/main.zip) runterladen und in einen Ordner eurer Wahl entpacken.
Danach öffnet ihr PlatformIO in VSCode über das Alien Icon links in der Leiste, klickt im Quick Access auf Open Project und öffnet den SW Ordner innerhalb des Projektordners.

# Kompilieren
Um das Projekt zu komplieren , wähle Build in der Project Tasks Leiste aus. 

# Auf den Microcontroller laden
Um es auf den Microcontroller zu laden, muss zunächst herausgefunden werden, an welchem COM Port das Board hängt. Dafür muss das Board an den PC angeschlossen werden.
Am einfachsten ist es, ganz unten in VSCode in der blauen Leiste auf das Stecker Symbol zu klicken wo üblicherweise Auto neben steht. Dort sollte mindestens ein COM Port auftauchen, wo "Serielles USB-Gerät" dran steht.
Wichtig: lasst hier Auto ausgewählt.

Öffnet die Datei platformio.ini und ändert den upload_port auf einen der Ports den ihr angezeigt bekommt und klickt auf upload. Wenn der Port nicht funktioniert, probiert den nächsten, bis es klappt.
***
The next step should be to download the Software from Github.
If you already have a Github Account, please download it via [SSH](https://docs.github.com/en/authentication/connecting-to-github-with-ssh). Otherwise you can simply download the Project via [zip archive](https://github.com/RT-CUSTOMZ/Spotify-Controller/archive/refs/heads/main.zip) and unzip it in a folder of your choice.
Afterwards open PlatformIO  in VSCode by clicking on the Alien Icon on the left panel,go to the Quick Access panel, choose "Open/Open Project" and select the SW folder of this Project. 

# Compile
In order to compile the project choose build in the project tasks panel. 

# Load it onto the microcontroller
In order to upload it to the board, the correct COM Port of the board has to be found. For that the board has to be connected to the PC.
It is easiest, to click on the lowest blue panel on the plug icon with the text Auto next to it. There, at least one COM Port should be listed, that is named "Serial USB Device". 
Important Note: keep Auto selected.
Open the file platformio.ini and change the upload_port to one of the Ports that were listed before and click on upload. If the Port is not working, select the next until uploading worked.