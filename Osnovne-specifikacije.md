**ParkGuard pro** je skupek večih različnih programo, ki so preverjeni in delujejo v naslednjih okoljih:
-	ParkGuard Pro je testiran in deluje zanesljivo na M1 virtualki z Ubuntu preko Parallels za Mac.
-	Testirali smo ga tudi na virtualizaciji VMware na računalniku z i7 6700K procesorjem.
-	Prav tako smo ga stestirali na procesorju Ryzen 7 4700u z nativnim sistemom Linux Ubuntu in potrdili da deluje vredu.

To so preizkušene konfiguracije nad katerimi delujejo. Naj omenimo da Yolo ni podprt na novejših m1 procesorjih in smo zaradi tega trening izvedli na sistemu z zgoraj navedenimi Intelovimi in AMDjevimi procesorji. Program ni specifičen na zgoraj navedene procesorje in zagotovo deluje tudi na ostalih sistemih kot so **(i7 2700k, ryzen 7 1600x …)** nemoremo pa potrditi, da deluje na kakšnih arm procesorji. Prav tako je pogoj za delovanje programa uporaba operacijskega sistema Linux z ustreznimi knjižnicami. Te knjižnice so: Pytorch, numpy, Kafka, Redis … . 

**SmartGuard pro je dokaj procesorkso zahteven program saj pretvarja 3D modele v točke, zato priporočamo, uporabe vsaj 4 jedernega procesorja.**


**Arhitektura**

<img width="610" alt="Screenshot 2023-08-29 at 14 43 09" src="https://github.com/blopAI/Project/assets/116192633/1332aff5-9395-482f-b026-bd95749b31f8">






