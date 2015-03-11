# jakopter_com_channel, com_master
Structure atomique (un seul accès à la fois) permettant la communication entre différents modules de Jakopter.

## Comment utiliser un com_channel en C:
* Inclure com_master.h
* Dans com_master.h, il y a une énumération des noms de canaux utilisés dans jakopter. Ça permet d’avoir un n° unique pour chaque canal. Si besoin d’un nouveau canal, simplement rajouter son nom dans l’énumération, entre la 1e et la dernière place.
* Dans la source : créer le canal avec jakopter_com_add_channel(n° ajouté, nb d’octets dont on a besoin)
* Utiliser les fonctions jakopter_read_... et jakopter_write_... pour communiquer.
* Quand on n’a plus besoin du canal : jakopter_com_remove_channel(n°)

Com_master utilise com_channel internement. **Les fonctions create_channel et destroy_channel de com_channel ne devraient pas être utilisées.** Elles permettent de créer et libérer de nouveaux channels, mais ces channels n'auront aucun lien avec le master et ne seront donc pas accessibles avec get_channel (ce qui veut dire qu'ils seront inaccessibles depuis Lua).

## Comment utiliser un com_channel en Lua
On peut maintenant utiliser directement les fonctions de lecture/écriture sans demander le channel auparavant avec get_cc. Pour cela, on passe l'id du channel (spécifié dans le code C) à chaque fois en paramètre. Le préfixe cc_ a été rajouté aux fonctions, pour plus de clarté.  
* Lire et écrire dans le channel avec les fonctions cc_read_... et cc_write_... .  
Les fonctions read prennent 2 paramètres : l'id du channel, et la position en octets où lire dans le channel.  
**Exemple** : mon_float = cc_read_float(2, 4) --lit un float à la position 4 dans le channel 2.  
Les fonctions write prennent 3 paramètres : l'id du channel, la position où écrire une valeur, et la valeur à écrire.  
**Exemple** : cc_write_int(2, 0, 154) --écrit l'entier 154 à la position 0 dans le channel 2  
* Pas besoin de "libérer" le channel.  
* Obtenir le timestamp d'un channel (date de dernière écriture dans le channel, en millisecondes) :  
fonction cc_get_timestamp(id). Utile pour savoir si le channel a des nouvelles infos à lire.  

Notez qu'il y a des fonctions create_cc et destroy_cc dans les bindings, ces fonctions sont les équivalents Lua de create_channel et destroy_channel, elles permettent de créer (et de détruire) des nouveaux channels (qui ne seront donc pas liés au code C), a priori elles ne sont pas très utiles, normalement il n'y a pas besoin de les utiliser.