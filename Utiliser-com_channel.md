# jakopter_com_channel, com_master
Structure atomique (un seul accès à la fois) permettant la communication entre différents modules de Jakopter.

## Comment utiliser un com_channel en C:
* Inclure com_master.h
* Dans com_master.h, il y a une énumération des noms de canaux utilisés dans jakopter. Ça permet d’avoir un n° unique pour chaque canal. Si besoin d’un nouveau canal, simplement rajouter son nom dans l’énumération, entre la 1e et la dernière place.
* Dans la source : créer le canal avec jakopter_com_add_channel(n° ajouté, nb d’octets dont on a besoin)
* Utiliser les fonctions jakopter_read_... et jakopter_write_... pour communiquer.
* Quand on n’a plus besoin du canal : jakopter_com_remove_channel(n°)

Com_master utilise com_channel internement. **Les fonctions create_channel et destroy_channel de com_channel ne devraient pas être utilisées.** Elles permettent de créer et libérer de nouveaux channels, mais ces channels n'auront aucun lien avec le master et ne seront donc pas accessibles avec get_channel (ce qui veut dire qu'ils seront inaccessibles depuis Lua).

## Comment obtenir et utiliser un com_channel en Lua
* Appeler la fonction get_cc(n° de channel), en lui passant le n° du channel désiré (celui qu'on a spécifié au moment d'appeler add_channel dans le C). Elle retourne un com_channel, il faut donc récupérer sa valeur de retour.  
**Exemple** : mon_channel = get_cc(2)
* Lire et écrire dans le channel avec les fonctions read_... et write_... .  
Les fonctions read prennent 2 paramètres : le channel (retourné par get_cc), et la position en octets où lire dans le channel.  
**Exemple** : mon_float = read_float(mon_channel, 4) --lit un float à la position 4 dans mon_channel.  
Les fonctions write prennent 3 paramètres : le channel, la position où écrire une valeur, et la valeur à écrire.  
**Exemple** : write_int(mon_channel, 0, 154) --écrit l'entier 154 à la position 0 dans mon_channel  
* Pas besoin de libérer le channel.  
Notez qu'il y a des fonctions create_cc et destroy_cc dans les bindings, ces fonctions sont les équivalents Lua de create_channel et destroy_channel, elles permettent de créer (et de détruire) des nouveaux channels (qui ne seront donc pas liés au code C), a priori elles ne sont pas très utiles, normalement il n'y a pas besoin de les utiliser.