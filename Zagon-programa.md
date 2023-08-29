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


**Delujoc program:**

<img width="1475" alt="Screenshot 2023-08-29 at 14 58 09" src="https://github.com/blopAI/Project/assets/116192633/76a5c9f3-d259-4e8b-aa48-bd17f75e572f">


