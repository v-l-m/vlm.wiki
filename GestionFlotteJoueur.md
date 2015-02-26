
L'accès à la liste des bateaux d'un joueur à lieu via le ws playerinfo/fleet.php.

Ce service renvoie la flotte du joueur loggé sous la forme

`	{"fleet":`
	    `{"10555":`
	          `{"idu":10555,"boatpseudo":"test_pho","boatname":"kiekeboe","engaged":20100905},`
	     `"10576":`
	          `{"idu":10576,"boatpseudo":"Chinook","boatname":"Chinook","engaged":0}`
	    `}`
	`,"success":true}`
	

Par défaut, le service renvoie la liste des bateaux du joueur loggé, mais en ajoutant un paramètre ?idp=xxx on récupère la liste des bateaux dudit joueur.

L'accès à la liste des bateaux incluant ceux en boatsit est via fleet_private.php

	
	{"fleet":
	    {"10548":
	        {"idu":10548,"boatpseudo":"pzia","boatname":"boat","engaged":20100905},"10577":{"idu":10577,"boatpseudo":"pzianew","boatname":"Pzia New Testing Boat","engaged":0},
	     "10579":
	        {"idu":10579,"boatpseudo":"pzia2","boatname":"pzia second new boat","engaged":0}
	    },
	 "fleet_boatsit":
	    {"9336":
	        {"idu":9336,"boatpseudo":"stephtest01","boatname":"boat","engaged":20100905},
	     "9338":
	        {"idu":9338,"boatpseudo":"stephtest02","boatname":"boat","engaged":20100616},
	     "10575":
	        {"idu":10575,"boatpseudo":"tstspf","boatname":"Test Boat","engaged":0},
	     "10576":
	        {"idu":10576,"boatpseudo":"Chinook","boatname":"Chinook","engaged":0}
	    },
	    "success":true
	}
	
