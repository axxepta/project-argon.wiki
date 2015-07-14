# Notwendige Programme
* IntelliJ Community Edition (Java IDE) https://www.jetbrains.com/idea/download/
* Gradle (Build Tools) https://gradle.org/
* BaseX (DB > v8.0) http://basex.org/
* Oxygen Editor 16.1
* Oxygen SDK wird über Buildtool geholt
* Java JDK verwenden ab 1.7

## Einstellungen
* Git: "develop" Branch auschecken
* Systemsteuerung (Path Variablen): 
 * GRADLE_HOME auf bin Verzeichnis von Gradle setzen und in Path einfügen
 * JAVA_HOME auf JDK installation setzen und in Path einfügen
* Kommandozeile: "gradle build" im project-argon-Dir ausführen -> "project-argon\build\" wir erzeugt
* Symlinks setzen, damit Plugin bei Oxygen geladen werden kann
 * c:\Program Files\Oxygen XML Editor 16\plugins\Argon>mklink /D libs d:\Projekte\axxepta\project-argon\build\libs\
symbolische Verknüpfung erstellt für libs <<===>> d:\Projekte\axxepta\project-argon\build\libs\

 * c:\Program Files\Oxygen XML Editor 16\plugins\Argon>mklink /D resources d:\Projekte\axxepta\project-argon\build\resources\
symbolische Verknüpfung erstellt für resources <<===>> d:\Projekte\axxepta\project-argon\build\resources\

 * c:\Program Files\Oxygen XML Editor 16\plugins\Argon>mklink plugin.xml d:\Projekte\axxepta\project-argon\plugin.xml
symbolische Verknüpfung erstellt für plugin.xml <<===>> d:\Projekte\axxepta\project-argon\plugin.xml


* ("project-argon" als Projektordner in IntelliJ auswählen
 allen Meldungen und Fehlern folgen ...)
* (Build Projekt ind IDE ausführen) ->  

* Basex starten "bin/basexhttp.bat" -> muss unter "http://127.0.0.1:8984/rest" erreichbar sein (admin:admin)
* Oxygen neu starten und Fenster/Ansicht zeigen/Basex bd connection auswählen