database.yml


    DATABASE:  
	HOST:  locahost  
	PORT:  '3306'  
	USER:  username  
	PASSWORD:  password  
	DATABASE:  database  

  
messages.yml


	MESSAGE:  
	STATS:  
	PREFIX: '&8[&7StatsAPI&8]'  
	NOSTATS: '%PREFIX% &cNo Stats available'  
	NOPLAYER: '%PREFIX% &cNo Player with this Minecraftname exists'  
	ONKOWNCOMMAND: '%PREFIX% &cuse: &e/stats [player]'  
	COMMAND:  
	- '&7-=-=] &eStats %PLAYERNAME% &7[=-=-'  
	- ' &7Games: &e%GAMES%'  
	- ' &7Wins: &e%WINS%'  
	- ' &7Kills: &e%KILLS%'  
	- ' &7Deaths: &e%DEATHS%'  
	- ' &7K/D: &e%KD%'  
	- '&7-=-=-=-=-=-=-=-=-=-=-=-'  

  
Config.yml

	CONFIG:  
		COMMAND:  
			STATS:  true