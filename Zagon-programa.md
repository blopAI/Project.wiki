**Odprite 3 terminale.** 

V vseh terminalihprvem v datoteko Kafka, ki ste jo prenesli (vsak terminal predstavlja enega od treh vodilnih programov(producer,visualization, Neural net)) :

Sedaj pa v vsakem od terminalu zazenite naslednje ukaze:

# Terminal 1:
Zagnali boste producerja.

**python pro_video.py**

Zažene data stream podatkov.

python 

# Terminal 2:
Zagnali boste nevronsko mrezo.

**python con_pro_detection.py**

Nevronska mreza ki išče ovire nad prejetimi podatki.

# Terminal 3:
Zagnali boste predvajalnik videa.

**python con_visualization.py**

Izris, javljanje opozoril, da je zaznan nevaren objekt.

**Podrobne funkcionalnosti so objavljene v dokumentaciji!**

