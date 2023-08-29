# Vzpostavitev Kafke, Zookeperja:

**V paketu je vse pripravljeno zato sledite naslednjim korakom**
Zamenjajte pot (Desktop z vaso potjo do datoteke).
Odprite dva terminala. (Eden za Kafko, Drug za Zookeeperja)

## ZOOKEPER terminal
	
1.	`cd ~/Desktop/Kafka/kafka_2.13-3.4.0`
	

2.	`bin/zookeeper-server-start.sh config/zookeeper.properties`
	
##  Kafka terminal

3.	`cd ~/Desktop/Kafka/kafka_2.13-3.4.0`


4.	bin/kafka-server-start.sh config/server.properties



### V primeru nedelovanja Kafke oziroma če program javlja napako je potrebno v 

