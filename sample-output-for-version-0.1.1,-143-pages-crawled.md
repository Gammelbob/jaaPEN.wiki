	# loading previous results from db
	# started crawling for scanID 1
	# found an external link: http://xxx.xxx.xx
	# found an external link: http://www.bigbrotherbot.com
	# found an external link: http://xlrstatshelp.xlr8or.com
	# found a weird link: xfire:join?game=utq3&amp;server=xxx.xxx.xxx.xxx:27960
	# found a weird link: qtracker://xxx.xxx.xxx.xxx:27960/?game=UrbanTerror&action=join
	# found a weird link: gsc://joinGame:game=urbanterror&ip=xxx.xxx.xxx.xxx&port=27960
	# found a weird link: hlsw://xxx.xxx.xxx.xxx:27960
	# found an external link: http://www.xlr8or.com
	# found an external link: http://xxx.xxx.xx
	# found an external link: http://www.xlr8or.com/
	# we got an error while requesting "http://localhost/worldmap/"
	http://localhost/worldmap/
	http://localhost/index.php
		COOKIE
			plus_unique
				set
			XLR_playerid[0]
				6
				3
				2
				9
				8
				20
				21
				24
				25
				26
				31
				7
				19
				14
				16
				11
				13
				12
				10
				22
				27
				28
				5
				32
				30
				4
				1
				18
				15
		GET
			func
				show
				player
				medal
				saveme
				weapon
				map
			page
				2
				3
				4
				5
				1
			playerid
				28
				27
				9
				1
				12
				13
				18
				6
				5
				20
				25
				11
				32
				21
				4
				19
				31
				10
				26
				30
				22
				16
				14
				8
				24
				
				3
				2
				7
				15
			config
				0
			pagenumber
				2
				1
			fname
				pro_medal_serial_killer
				pro_medal_nothing_better_to_do
				pro_medal_pistol_killer
				pro_medal_action_hero
				pro_medal_sniper_killer
				shame_medal_most_teamdeaths
				shame_medal_most_teamkills
				shame_medal_careless
				shame_medal_def_knifes
				shame_medal_target_no_one
				pro_medal_most_kills
				pro_medal_head_hunter
				pro_medal_best_ratio
				shame_medal_need_some_practice
				shame_medal_nade_magneto
				pro_medal_nade_killer
				shame_medal_sniped
				pro_medal_highest_skill
				pro_medal_cold_weapon_killer
			weaponid
				11
				10
				4
				13
				3
				7
				14
				1
				12
				6
				8
				9
				2
				5
			mapid
				1
				2
	http://localhost/rss.php
		GET
			config
				0
			sortby
				skill
				kills
				ratio
	http://localhost/reset.php
		COOKIE
			XLR_langfile
				deleted
			XLR_origlangfile
				deleted
			XLR_playerid
				deleted
			XLR_playerid[0]
				deleted
		GET
			config
				0
	http://localhost/?func=search
		POST
			input_name
				not/set
			not/set
				Search
			aliases
				true
			clansearch
				true
	http://localhost/
		COOKIE
			plus_unique
				set
		GET
			func
				player
			playerid
				6
				3
				2
				9
				8
				20
				21
				24
				25
				26
				31
				7
				19
				14
				16
				11
				13
				12
				10
				22
				27
				28
				5
				32
				30
				4
				1
				18
				15
			config
				0
	http://localhost/sig/build.php
		POST
			id
				12
				20
				9
				8
				3
				6
				2
				31
				26
				25
				21
				11
				24
				19
				7
				5
				30
				22
				14
				16
				13
				32
				10
				4
				15
				18
				28
				1
				27
			submit
				Generate Signature
	#
	# trying to determine var types
	# deleting old keyCast results
	
	bool or int
		100.00% (1/1)		[http://localhost/index.php][GET][config]
		100.00% (1/1)		[http://localhost/rss.php][GET][config]
		100.00% (1/1)		[http://localhost/reset.php][GET][config]
		100.00% (1/1)		[http://localhost/][GET][config]
	
	boolean
		100.00% (1/1)		[http://localhost/?func=search][POST][aliases]
		100.00% (1/1)		[http://localhost/?func=search][POST][clansearch]
	
	could be integer
		 96.67% (29/30)		[http://localhost/index.php][GET][playerid]
						=> could not cast "" to could be integer
	
	integer
		100.00% (29/29)		[http://localhost/index.php][COOKIE][XLR_playerid[0]]
		100.00% (5/5)		[http://localhost/index.php][GET][page]
		100.00% (2/2)		[http://localhost/index.php][GET][pagenumber]
		100.00% (14/14)		[http://localhost/index.php][GET][weaponid]
		100.00% (2/2)		[http://localhost/index.php][GET][mapid]
		100.00% (29/29)		[http://localhost/][GET][playerid]
		100.00% (29/29)		[http://localhost/sig/build.php][POST][id]
	
	string
		checked: 1		[http://localhost/index.php][COOKIE][plus_unique]
		checked: 6		[http://localhost/index.php][GET][func]
		checked: 19		[http://localhost/index.php][GET][fname]
		checked: 3		[http://localhost/rss.php][GET][sortby]
		checked: 1		[http://localhost/reset.php][COOKIE][XLR_langfile]
		checked: 1		[http://localhost/reset.php][COOKIE][XLR_origlangfile]
		checked: 1		[http://localhost/reset.php][COOKIE][XLR_playerid]
		checked: 1		[http://localhost/reset.php][COOKIE][XLR_playerid[0]]
		checked: 1		[http://localhost/?func=search][POST][input_name]
		checked: 1		[http://localhost/?func=search][POST][not/set]
		checked: 1		[http://localhost/][COOKIE][plus_unique]
		checked: 1		[http://localhost/][GET][func]
		checked: 1		[http://localhost/sig/build.php][POST][submit]
	######
	#  crawled pages	143 in ~4 seconds
	#  which means		29.586197 pages/s
	#  blacklisted links	5
	#  external links	6
	#  found baselinks	7
	#  found get-keys	14
	#  found get-values	115
	#  found post-keys	6
	#  found post-values	34
	#  found cookie-keys	7
	#  found cookie-values	35
	######