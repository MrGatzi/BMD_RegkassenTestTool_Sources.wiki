Welcome to the BMD_RegkassenTestTool_Sources wiki!

Parameter für den Aufruf über die Commandline:

`java -jar BMD_RegKassenTestTool.jar DEP-EXPORT-FILE CRYPTOGRAPHIC-MATERIAL-FILE OUTPUT-FILE -a -r -adv -fn filenames`

Wobei
* der Parameter **DEP-EXPORT-FILE** der im Muster-Code erstellten dep-export.json Datei entspricht (RKSV-DEP Exportformat laut RKSV). 
* der Parameter **CRYPTOGRAPHIC-MATERIAL-FILE** den Pfad zur Datei angibt, die die notwendigen Daten (öffentliche Schlüssel, Zertifikate und AES-Schlüssel) für die Prüfung des exportieren RKSV-DEP enthält. 
* der Parameter **OUTPUT-FILE** den Pfad + Dateiname für den output beinhaltet. 
* der optionale Parameter **-a** angibt, dass der Ouput an das OUTPUT-FILE angehängt werden soll.
* der optionale Parameter **-r** angibt, der Startbeleg nicht enthalten ist. 
* der optionale Parameter **-adv** angibt, dass der advanced Modus ausgeführt werden soll. 
* der optionale Parameter **-fn** angibt, dass die output files nach dem **filenames** parameter benannt werden sollen.                      
 (e.g: 2depFiles filenames: xxx --> xxxdep1.json, xxxdep1.txt, xxxdep2.json, xxxdep2.txt). **Achtung:** funktioniert nur in Verbindung mit **-Adv**.

Wenn keine Parameter angegeben werden wird das Programm mit der GUI geöffnet. 