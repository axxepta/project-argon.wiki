# Notwendige Programme
* IntelliJ (Java IDE) https://www.jetbrains.com/idea/download/
* Gradle (Build Tools) https://gradle.org/ Path aus bin-Dir setzen
* BaseX (DB > v8.0) http://basex.org/
* Oxygen Editor
* Oxygen SDK wird über Buildtool geholt
* JDK

## Einstellungen
* Git-Develop-Branch auschecken
* Gradle Win-Path auf bin-Dir setzen
* JAVA-HOME auf JDK installations setzen
* "gradle build" im project-argon-Dir ausführen -> "project-argon\build\" wir erzeugt
* Symlinks setzen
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