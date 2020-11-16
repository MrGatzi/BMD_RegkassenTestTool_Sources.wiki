Welcome to the BMD_RegkassenTestTool_Sources wiki!

Parameter für den Aufruf über die Commandline:

`java -jar BMD_RegKassenTestTool.jar DEP-EXPORT-FILE CRYPTOGRAPHIC-MATERIAL-FILE OUTPUT-FILE -a -r -adv`

Wobei
* der Parameter **DEP-EXPORT-FILE** der im Muster-Code erstellten dep-export.json Datei entspricht (RKSV-DEP Exportformat laut RKSV). 
* der Parameter **CRYPTOGRAPHIC-MATERIAL-FILE** den Pfad zur Datei angibt, die die notwendigen Daten (öffentliche Schlüssel, Zertifikate und AES-Schlüssel) für die Prüfung des exportieren RKSV-DEP enthält. 
* der Parameter **OUTPUT-FILE** den Pfad + Dateiname für den output beinhaltet. 
* der optionale Parameter **-a** angibt, das der Ouput an das OUTPUT-FILE angehängt werden soll.
* der optionale Parameter **-r** angibt, der Startbeleg nicht enthalten ist. 
* der optionale Parameter **-adv** angibt, das der advanced Modus ausgeführt werden soll. 

Wenn keine Parameter angegeben werden wird das Programm mit der GUI geöffnet. 