**Ob prenosu programa, se navigirajte v mapo projekt. Ko ste v mapi projekt sledite naslednjim instrukcijam.**

# Ustvaritev virtualnega okolja:

Dobra praksa je vzpostaviti virtualno okolje. Če gre kaj narobe to nebo podrlo strukture ostalih programov, ki morda niso navezujoči na ta del:

**Ustvari virtualno okolje:**

`$ python3 -m venv .venv`

**Aktiviraj virtualno okolje:**

`$ source .venv/bin/activate`

**Namesti potrebne knjižnice:**
- bo javilo v terminalo.

# Vzpostavitev Redisa:


**Zaženi sliko podatkovne baze Redis v novem kontejnerju:**

`$ sudo docker run -d --rm --name redis -p 6379:6379 redis:7.0`


**Preveri status kontejnerja:**

`$ sudo docker container list`

vidimo ce se je kontejenr pravilno zagnal, Če vam ne kaže, kdaj ste ga zagnali je nekaj narobe.

<img width="769" alt="Screenshot 2023-08-29 at 15 09 26" src="https://github.com/blopAI/Project/assets/116192633/c8fd2b2a-2c59-4ee1-a7c0-d1bcb0c3be33">

**Ustavi kontejner:**

`$ sudo docker container stop redis`


# gRPC:


**Generiraj osnovno kodo strežnika in odjemalca za posamezno storitev:**

`$ make -B`


# Posamezne storitve:


**Zaženi posamezno storitev v svojem terminalu:**

`$ python src/ply_srv.py`<br>
`$ python src/pds_dtc_srv.py`<br>
`$ python src/usr_vsl_srv.py`<br>


**Pošlji posamezni storitvi ukaz za začetek izvajanja:**

`$ python src/mng_srv.py ply_srv --start`<br>
`$ python src/mng_srv.py pds_dtc_srv --start`<br>
`$ python src/mng_srv.py usr_vsl_srv --start`<br>

Pošlji posamezni storitvi ukaz za konec izvajanja:

`$ python src/mng_srv.py usr_vsl_srv --stop`<br>
`$ python src/mng_srv.py pds_dtc_srv --stop`<br>
`$ python src/mng_srv.py ply_srv --stop`<br>

**Ustavi posamezno storitev:**

`$ python src/mng_srv.py usr_vsl_srv --shutdown`<br>
`$ python src/mng_srv.py pds_dtc_srv --shutdown`<br>
`$ python src/mng_srv.py ply_srv --shutdown`<br>
