## Page Index
- [Narrative Structure](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/wiki/Design#narrative-structure)
- [Analysis of each Level](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/wiki/Design#analysis-of-each-level)
	- [Colision Boxes](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/wiki/Design#collision-boxes)
- [Gameplay](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/wiki/Design#gameplay)
	- [Controls](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/wiki/Design#controls)
		- [User interaction](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/wiki/Design#user-interaction)
		- [Special Moves](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/wiki/Design#super-motions--special-moves)
		- [Gameplay](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/wiki/Design#gameplay-1) 
		- [General gameplay](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/wiki/Design#the-principles-of-street-fighter-ii) 

<br /><br />

## Narrative structure

The story continues after the first World Fighting Championship, which Ryu won after defeating Sagat. That much is clear. However, the timeline is convoluted and non-canon: at the release of the game, it was supposed to be a second edition of the World Fighting Championship, but as years passed, later games adapted chronologically earlier events. In any case, most of the narrative of "Street Fighter II: The World Warrior" is centred around the different unique own stories of each character, which you can discover after beating the last boss, Dictator. [[11.|https://streetfighter.fandom.com/wiki/Street_Fighter_series]] ,[[13|https://es.wikipedia.org/wiki/Street_Fighter_II:_The_World_Warrior]]

Ryu's ending explains that he only came at the tournament to get stronger and put himself to test, and so, he leaves the award ceremony, for it means nothing to him, in search of a bigger obstacle to overcome. As for Ken, a woman comes at him when the tournament ends, supposedly her partner, and as they are both free to do as they please, they get married. Chun-Li entered the tournament seeking vengance against Dictator (Bison, as known in the non-japanese release) for killig his father, although it is not specified it he murdered him directly or it was the drugs that Bison sold / used on him that did the job. A similar story is shown for Guile, who tries claiming Bison's live for his dead comrade Charlie, but is stopped by his lover and daughter, who convince him to leave such a tough life to go back home. Dhalsim is shown going back to his family and living a happy, quiet, humble life with, at least, on of his children. Similarly, Honda goes back to his dojo to get stronger and keep disciplining his students. With Blanka, his motives are not shown, but at the end, his mother recognizes him after being lost in the Brazil jungles for years, and they have a happy reunion. Finally, Zangief... Well, he just dances. The President of Russia comes, congratulates him and propose to have a party while dancing in the most russian fashion possible. [[11|https://streetfighter.fandom.com/wiki/Street_Fighter_series]], [[13|https://es.wikipedia.org/wiki/Street_Fighter_II:_The_World_Warrior]]

## Analysis of each level

Before begining the analysis of each level, we think worthy pointing out the fact that there are no power-ups nor items to be used in any stage, since they are fully centred on 1 vs 1 skill based matches [[21|http://wiki.shoryuken.com/Street_Fighter_2:_The_World_Warrior]] (although there are bonus stages, they do not influence nor affect the development of each match [[11|https://streetfighter.fandom.com/wiki/Street_Fighter_series]], [[13|https://es.wikipedia.org/wiki/Street_Fighter_II:_The_World_Warrior]]. On another note, is also worth mentioning that the difficulty of each level varies obviously depending on the skill of the player, but also depending on the character they are using (a grappler, shoto, charger...), how the AI is programmed to react to it and the fact that by inserting more coins you got the chance to retry from where you got stuck [[12|https://sf2platinum.wordpress.com/2017/01/20/the-ai-engine/]], so technically the game is beatable in the first run if you have enough cash on you.

However, its interesting the fact that the AI is oversimplified, consisting of basic instructions (walk, attack or respond to an attack) with subdivisions in each case, and because of that, there are times in which the machine shouldn't be able to do specific things, but because the code says that it has to do it, the order is executed. Long story short, sometimes the machine cheats [[12|https://sf2platinum.wordpress.com/2017/01/20/the-ai-engine/]].

The first seven levels consist on battle against the playable characters, excluding the one the player is using. The order in which those happen is completely irrelevant, since at the end of the day, they must all be fought. When defeating all playable characters consecutively, the game throws at the player the four NPC bosses in consecutive, separate battles, as the other ones were. Interestingly enough, the AI has scripted how to react to each type of move independently to the enemy they are fighting against, and every enemy you fight against has the same AI, so the difficulty (apart from the approach the player takes to each fighter, depending on the kind of fighter they chose) doesn't change from the first to the last opponent [[11|https://streetfighter.fandom.com/wiki/Street_Fighter_series]], [[12|https://sf2platinum.wordpress.com/2017/01/20/the-ai-engine/]].

### Frame Tables 
Frame information corresponding to each move in Collision Boxes <br/>
Ryu<br/><br/>
Standing LP:<br/>
Damage	6<br/>	
Stun	1~7<br/>
Stun Timer	40<br/>
Chain Cancel	Yes<br/>
Special Cancel	Yes<br/>
Frame Advantage	+6<br/>
Frame Count	2	4	4	1<br/>
Simplified	1+2	4	5<br/>

Standing MP:<br/>
Damage	16<br/>	
Stun	5~11<br/>
Stun Timer	60<br/>
Chain Cancel	No<br/>
Special Cancel	Yes<br/>
Frame Advantage	+10<br/>
Frame Count	1	2	4	3	3	1<br/>
Simplified	1+3	4	<br/>

Standing HP:<br/>
Damage	26	S<br/>
Stun	11~17<br/>
Stun Timer	80<br/>
Chain Cancel	No<br/>
Special Cancel	No<br/>
Frame Advantage	-6<br/>
Frame Count	3	2	6	10	12	1<br/>
Simplified	1+5	6	23<br/>

Standing LK:<br/>
Damage	8<br/>	
Stun	1~7<br/>
Stun Timer	40<br/>
Chain Cancel	Yes<br/>
Special Cancel	No<br/>
Frame Advantage	+3<br/>
Frame Count	3	3	8	4	1<br/>
Simplified	1+6	8	5<br/>

Standing MK:<br/>
Damage	16	<br/>
Stun	5~11<br/>
Stun Timer	60<br/>
Chain Cancel	No<br/>
Special Cancel	Yes<br/>
Frame Advantage	+1<br/>
Frame Count	5	6	12	6	1<br/>
Simplified	1+11	12	7<br/>

Standing HK:<br/>
Damage	22<br/>	
Stun	11~17<br/>
Stun Timer	80<br/>
Chain Cancel	No<br/>
Special Cancel	No<br/>
Frame Advantage	-2<br/>
Frame Count	2	4	8	10	7<br/>
Simplified	2+1	12	17<br/>
Close Standing Normals<br/>

Close Standing LP:<br/>
Damage	6	<br/>
Stun	1~7<br/>
Stun Timer	40<br/>
Chain Cancel	Yes<br/>
Special Cancel	Yes<br/>
Frame Advantage	+6<br/>
Frame Count	1+2	4	5<br/>

Close Standing MP:<br/>
Damage	16	<br/>
Stun	5~11<br/>
Stun Timer	60<br/>
Chain Cancel	No<br/>
Special Cancel	Yes<br/>
Frame Advantage	+2<br/>
Frame Count	1	2	2	6	4	3	4<br/>
Simplified	1+3	2	17<br/>

Close Standing HP:<br/>
Damage	22	<br/>
Stun	11~17<br/>
Stun Timer	80<br/>
Chain Cancel	No<br/>
Special Cancel	Yes<br/>
Frame Advantage	-8<br/>
Frame Count	3	2	6	10	13<br/>
Simplified	1+3	8	23<br/>

Close Standing LK:<br/>
Damage	8<br/>	
Stun	1~7<br/>
Stun Timer	40<br/>
Chain Cancel	Yes<br/>
Special Cancel	Yes<br/>
Frame Advantage	+5<br/>
Frame Count	2	3	6	3	1<br/>
Simplified	1+5	6	4<br/>

Close Standing MK:<br/>
Damage	16<br/>	
Stun	5~11<br/>
Stun Timer	60<br/>
Chain Cancel	No<br/>
Special Cancel	Yes<br/>
Frame Advantage	+6<br/>
Frame Count	2	1	6	4	4	1<br/>
Simplified	1+3	6	9<br/>

Close Standing HK:<br/>
Damage	24,6	<br/>
Stun	11~17<br/>
Stun Timer	80<br/>
Chain Cancel	No<br/>
Special Cancel	No<br/>
Frame Advantage	+8<br/>
Frame Count	3	4	8	4	10	1<br/>
Simplified	1+7	12	11<br/>

Crouching LP:<br/>
Damage	6<br/>	
Stun	1~7<br/>
Stun Timer	40<br/>
Chain Cancel	Yes<br/>
Special Cancel	Yes<br/>
Frame Advantage	+6<br/>
Frame Count	2	4	4	1<br/>
Simplified	1+2	4	5<br/>

Crouching MP:<br/>
Damage	14<br/>	
Stun	5~11<br/>
Stun Timer	60<br/>
Chain Cancel	No<br/>
Special Cancel	Yes<br/>
Frame Advantage	+10<br/>
Frame Count	1	2	4	3	3	1<br/>
Simplified	1+3	4	7<br/>

Crouching HP:<br/>
Damage	22	<br/>
Stun	11~17<br/>
Stun Timer	80<br/>
Chain Cancel	No<br/>
Special Cancel	Yes<br/>
Frame Advantage	-11<br/>
Frame Count	3	3	8	10	12	1<br/>
Simplified	1+3	11	23<br/>

Crouching LK:<br/>
Damage	6<br/>	
Stun	1~7<br/>
Stun Timer	40<br/>
Chain Cancel	Yes<br/>
Special Cancel	Yes<br/>
Frame Advantage	+6<br/>
Frame Count	2	4	4	1<br/>
Simplified	1+2	4	5<br/>

Crouching MK:<br/>
Damage	14	<br/>
Stun	5~11<br/>
Stun Timer	60<br/>
Chain Cancel	No<br/>
Special Cancel	Yes<br/>
Frame Advantage	+6<br/>
Frame Count	1	2	6	4	4	1<br/>
Simplified	1+3	6	9<br/>

Crouching HK:<br/>
Damage	22<br/>	
Stun	11~17<br/>
Stun Timer	80<br/>
Chain Cancel	No<br/>
Special Cancel	Yes<br/>
Frame Advantage	+2<br/>
Frame Count	3	6	6	8	11<br/>
Simplified	1+3	6	25<br/>

Neutral Jumping LP:<br/>
Damage	10	<br/>
Stun	1~7<br/>
Stun Timer	40<br/>
Frame Count	2	∞<br/>

Diagonal Jumping LP:<br/>
Damage	8	<br/>
Stun	1~7<br/>
Stun Timer	40<br/>
Frame Count	2	∞<br/>

Neutral/Diagonal Jumping MP:<br/>
Damage	16<br/>	
Stun	5~11<br/>
Stun Timer	50<br/>
Frame Count	2	2	20	4	4	4	∞<br/>
Simplified	4	20	∞<br/>

Neutral Jumping HP:<br/>
Damage	24	<br/>
Stun	11~17<br/>
Stun Timer	60<br/>
Frame Count	2	2	20	4	4	4	∞<br/>
Simplified	4	20	∞<br/>
Diagonal Jumping HP:<br/>
Damage	22	<br/>
Stun	11~17<br/>
Stun Timer	60<br/>
Frame Count	2	2	8	4	4	4	∞<br/>
Simplified	4	8	∞<br/>

Neutral Jumping LK:<br/>
Damage	10	<br/>
Stun	1~7<br/>
Stun Timer	40<br/>
Frame Count	3	40	∞<br/>

Diagonal Jumping LK:<br/>
Damage	8	<br/>
Stun	1~7<br/>
Stun Timer	40<br/>
Frame Count	2	3	∞<br/>
Simplified	5	∞<br/>

Neutral Jumping MK:<br/>
Damage	16	<br/>
Stun	5~11<br/>
Stun Timer	50<br/>
Frame Count	5	13	6	6	∞<br/>
Simplified	5	13	∞<br/>

Diagonal Jumping MK:<br/>
Damage	16	<br/>
Stun	5~11<br/>
Stun Timer	50<br/>
Frame Count	2	3	13	3	3	3	∞<br/>
Simplified	5	13	∞<br/>

Neutral Jumping HK:<br/>
Damage	24	<br/>
Stun	11~17<br/>
Stun Timer	60<br/>
Frame Count	2	4	4	3	3	3	∞<br/>
Simplified	2	8	∞<br/>

Diagonal Jumping HK:<br/>
Damage	22<br/>	
Stun	11~17<br/>
Stun Timer	60<br/>
Frame Count	2	3	7	3	3	3	∞<br/>
Simplified	5	7	∞<br/>

Seoi Nage: (←/→ + HP) and Tomoe Nage: (←/→ + HK)<br/>
Damage	32	<br/>
Duration	130<br/>
Stun	7~13<br/>
Stun Timer	100<br/>
Range (from axis)	48<br/>
Range advantage	19<br/>
Special <br/>
Hadoken: (↓↘→ + P)<br/>
Startup:<br/>
Frame Count	2	6	1	1<br/>
Active:<br/>
LP version:<br/>
Damage	12	<br/>
Stun	13~19<br/>
Stun Timer	120<br/>
Frame Advantage	-<br/>
Frame Count	1	1	2	2..<br/>
Simplified	40<br/>
MP version:<br/>
Damage	14	<br/>
Stun	13~19<br/>
Stun Timer	120<br/>
Frame Advantage	-<br/>
Frame Count	1	1	2	2..<br/>
Simplified	40<br/>
HP version:<br/>
Damage	16	<br/>
Stun	13~19<br/>
Stun Timer	120<br/>
Frame Advantage	-<br/>
Frame Count	1	1	2	2..<br/>
Simplified	40<br/>

Shoryuken: →↓↘ + Punch<br/>
Startup:<br/>
Damage	32	<br/>
Stun	13~19<br/>
Stun Timer	120<br/>
Frame Advantage	-18/-26/-40<br/>
Jab	4	4	14	6	11	5<br/>
Strong	4	4	22	6	14	5<br/>
Fierce	4	4	26	6	21	5<br/>

Tatsumaki Senpuu Kyaku: ↓↙← + Kick<br/>
Startup:<br/>
Damage	22	<br/>
Stun	13~19<br/>
Stun Timer	120<br/>
Frame Advantage	-1<br/>
Frame Count	4	4	3<br/>
Active:<br/>
Frame Count	3	3	3	3<br/>
Short: 1 Time<br/>
Foward: 2 Times<br/>
Rounhouse: 3 Times <br/>
Recovery:<br/>
Frame Count	4	4	4	0<br/>

#### E. Honda 
Standing Normals
Standing LP:
Damage	16	
Stun	1~7
Stun Timer	40
Chain Cancel	No
Special Cancel	Yes
Frame Advantage	+7
Frame Count	2	2	4	2	1
Frame Count	1+4	4	3
Standing MP:
Damage	20	
Stun	5~11
Stun Timer	60
Chain Cancel	No
Special Cancel	No
Frame Advantage	+10
Frame Count	2	2	2	4	2	2	1
Frame Count	1+6	4	5
Standing HP:
Damage	26	
Stun	11~17
Stun Timer	80
Chain Cancel	No
Special Cancel	No
Frame Advantage	-2
Frame Count	3	3	3	4	7	5	3	2	1
Frame Count	1+6	4	18

Standing LK:
Damage	14	
Stun	1~7
Stun Timer	40
Chain Cancel	No
Special Cancel	No
Frame Advantage	+4
Frame Count	3	3	3	4	3	3	1
Frame Count	1+9	4	7
Standing MK:
Damage	18	
Stun	5~11
Stun Timer	60
Chain Cancel	No
Special Cancel	No
Frame Advantage	+4
Frame Count	3	3	3	4	5	6	1
Frame Count	1+9	4	12
Standing HK:
Damage	24	
Stun	11~17
Stun Timer	80
Chain Cancel	No
Special Cancel	No
Frame Advantage	-1
Frame Count	3	3	3	6	8	10	1
Frame Count	1+9	6	19
Close Standing Normals
Close LK:
Damage	16	
Stun	1~7
Stun Timer	40
Chain Cancel	No
Special Cancel	No
Frame Advantage	+7
Frame Count	3	3	3	3	1
Frame Count	1+6	3	4
Close MK:
Damage	20	
Stun	5~11
Stun Timer	60
Chain Cancel	No
Special Cancel	No
Frame Advantage	+6
Frame Count	3	3	5	7	1
Frame Count	1+6	5	8
Close HK:
Damage	26,18	
Stun	11~17
Stun Timer	80
Chain Cancel	No
Special Cancel	No
Frame Advantage	+1
Frame Count	2	2	3	3	5	8	6	3	1
Frame Count	1+7	8	18
Crouching Normals
Crouching LP:
Damage	14	
Stun	1~7
Stun Timer	40
Chain Cancel	No
Special Cancel	No
Frame Advantage	+3
Frame Count	2	2	8	2	1
Frame Count	1+4	8	3
Crouching MP:
Damage	18	
Stun	5~11
Stun Timer	60
Chain Cancel	No
Special Cancel	No
Frame Advantage	+0
Frame Count	2	2	2	8	6	4	1
Frame Count	1+6	8	11
Crouching HP:
Damage	24	
Stun	11~17
Stun Timer	80
Chain Cancel	No
Special Cancel	No
Frame Advantage	-8
Frame Count	2	3	4	6	8	6	4	3	1
Frame Count	1+5	4	28
Crouching LK:
Damage	14	
Stun	1~7
Stun Timer	40
Chain Cancel	No
Special Cancel	No
Frame Advantage	+4
Frame Count	3	3	3	3	3	3	1
Frame Count	1+9	3	7
Crouching MK:
Damage	18,18	
Stun	5~11
Stun Timer	60
Chain Cancel	No
Special Cancel	No
Frame Advantage	+2
Frame Count	3	3	3	6	5	4	1
Frame Count	1+6	9	10
Crouching HK:
Damage	24	
Stun	11~17
Stun Timer	80
Chain Cancel	No
Special Cancel	No
Frame Advantage	-1
Frame Count	3	4	6	4	8	6	1
Frame Count	1+7	18	7
Aerial Normals
Neutral Jumping LP:
Damage	18	
Stun	1~7
Stun Timer	40
Frame Count	3	4	4	30	∞
Simplified	11	30	∞
Neutral Jumping MP:
Damage	22	
Stun	5~11
Stun Timer	50
Frame Count	3	4	4	12	8	4	4	∞
Simplified	7	16	∞
Neutral Jumping HP:
Damage	28	
Stun	11~17
Stun Timer	60
Frame Count	3	4	6	8	4	4	∞
Simplified	7	6	∞
Neutral Jumping LK:
Damage	18	
Stun	1~7
Stun Timer	40
Frame Count	3	4	30	4	∞
Simplified	7	30	∞
Neutral Jumping MK:
Damage	22	
Stun	5~11
Stun Timer	50
Frame Count	3	4	12	4	4	4	4	4	∞
Simplified	7	12	∞
Neutral Jumping HK:
Damage	28	
Stun	11~17
Stun Timer	60
Frame Count	2	4	6	4	4	4	4	4	∞
Frame Count	7	6	∞
Diagonal Jumping LP:
Damage	18	
Stun	1~7
Stun Timer	40
Frame Count	3	4	4	30	∞
Simplified	11	30	∞
Diagonal Jumping MP:
Damage	22	
Stun	5~11
Stun Timer	50
Frame Count	3	4	4	12	8	4	4	∞
Simplified	7	16	∞
Diagonal Jumping HP:
Damage	28	
Stun	11~17
Stun Timer	60
Frame Count	3	4	6	8	4	4	∞
Simplified	7	6	∞
Diagonal Jumping LK:
Damage	18	
Stun	1~7
Stun Timer	40
Frame Count	3	4	∞
Simplified	7	∞
Diagonal Jumping MK:
Damage	22	
Stun	5~11
Stun Timer	50
Frame Count	3	4	∞
Simplified	7	∞
Diagonal Jumping HK:
Damage	28	
Stun	11~17
Stun Timer	60
Frame Count	3	4	12	4	4	4	4	4	∞
Simplified	7	12	∞
Unique Normals
Hiza Geri aka Double Knee:
Damage	22,22	
Stun	5~11,8
Stun Timer	60,60
Chain Cancel	No
Special Cancel	No
Frame Advantage	+8
Frame Count	3	3	3	3	3	2	2	2	1
Simplified	1+9	6	7
Throw
Tawara Nage: (←/→ + Strong) , Saba Ori: (←/→ + Fierce) and Sekkan Kyaku: (←/→ + Roundhouse)

Throw	Hold	
Damage	32	Damage	22+(4*n)
Duration	-	Duration	300
Stun	7~13	Stun	7~13
Stun Timer	100	Stun Timer	-
Range (from axis)	64	Range (from axis)	64
Range advantage	36	Range advantage	36
Special Moves
Sumo Headbutt: (Charge ←, →, P) [charge time: 59f]
Damage	18/26/28	
Stun	13~19
Stun Timer	120
Frame Advantage	-11/-14,KD/-4
Jab	3	4	6	3	3	22
Jab Simplified	13	28
Strong	1	3	4	2	2	53
Strong Simplified	9	55
Fierce		1	4	1	1	63
Fierce Simplified	5	65
Jab	4	4	4	8	2	2	1
25
Strong	4	4	4	8	2	2	1
25
Fierce	4	4	4	8	2	2	1
25
One Hundred Slaps: Press Punch Repeatedly
Startup:
Jab	4	4
Strong	4	4
Fierce	4	4
Active:

Damage	
Stun	13~19
Stun Timer	120
Frame Advantage	 ?
Jab	4	4	4	4	4	4
Strong	2	2	2	2	2	2
Fierce	1	1	1	1	1	1
Recovery
Jab	1	1
Strong	3	1
Fierce	5	1
<br/><br/>
####Blanka
Standing Normals
Standing LP:
Damage	14	
Stun	1~7
Stun Timer	40
Chain Cancel	No
Special Cancel	No
Frame Advantage	+0
Frame Count	2	3	4	3	3	1
Simplified	3+2	3	11*
Standing MP:
Damage	18	
Stun	5~11
Stun Timer	60
Chain Cancel	No
Special Cancel	No
Frame Advantage	+10
Frame Count	2	2	3	3	1
Simplified	4+2	2	7*
Standing HP:
Damage	22	
Stun	11~17
Stun Timer	80
Chain Cancel	No
Special Cancel	No
Frame Advantage	-5
Frame Count	3	4	6	10	7	1
Frame Count	3+3	10	18*
Standing LK:
Damage	14	
Stun	1~7
Stun Timer	40
Chain Cancel	No
Special Cancel	No
Frame Advantage	+3
Frame Count	2	2	4	3	3	1
Simplified	3+4	4	7*
Standing MK:
Damage	18	
Stun	5~11
Stun Timer	60
Chain Cancel	No
Special Cancel	No
Frame Advantage	+1
Frame Count	2	2	4	3	3	1
Simplified	3+4	4	7*
Standing HK:
Damage	22	
Stun	11~17
Stun Timer	80
Chain Cancel	No
Special Cancel	No
Frame Advantage	-9
Frame Count	3	6	5	5	5	5	5	1
Simplified	4+3	11	21*
Close Standing Normals
Close Standing LP:
Damage	16	
Stun	1~7
Stun Timer	40
Chain Cancel	No
Special Cancel	No
Frame Advantage	+6
Frame Count	3	2	2	2	4	2	1
Simplified	1+5	2	9*
Close Standing MP:
Damage	16	
Stun	8~14
Stun Timer	40
Chain Cancel	No
Special Cancel	Yes
Frame Advantage	+6
Frame Count	2	4	2	1
Simplified	1+2	4	3*
Close Standing HP:
Damage	20,20	
Stun	11~17
Stun Timer	80,80
Chain Cancel	No
Special Cancel	No
Frame Advantage	+8
Frame Count	5	4	6	2	2	1	7	3	4	3	2	2	6	3	5	4	6
Simplified	1+20	7	14	6	18
Close Standing LK:
Damage	16	
Stun	1~7
Stun Timer	40
Chain Cancel	No
Special Cancel	No
Frame Advantage	+6
Frame Count	3	3	3	2	2	4	3	3	3	3	1
Simplified	1+13	4	13*
Close Standing MK:
Damage	20,20	
Stun	8~14
Stun Timer	40
Chain Cancel	No
Special Cancel	No
Frame Advantage	+8
Frame Count	3	3	3	2	2	4	3	3	3	3	1
Simplified	1+11	6	13*
Close Standing HK:
Damage	20,20	
Stun	11~17
Stun Timer	80
Chain Cancel	No
Special Cancel	No
Frame Advantage	KD
Frame Count	2	3	4	10	7	1
Simplified	1+5	4	18
Crouching Normals
Crouching LP:
Damage	14	
Stun	1~7
Stun Timer	40
Chain Cancel	No
Special Cancel	Yes
Frame Advantage	+4
Frame Count	2	4	3	3	3	1
Simplified	3+6	3	7*

Crouching MP:
Damage	18	
Stun	5~11
Stun Timer	60
Chain Cancel	No
Special Cancel	No
Frame Advantage	-1
Frame Count	3	3	3	7	3	3	3	1
Simplified	1+6	3	17*
Crouching HP:
Damage	22	
Stun	11~17
Stun Timer	80
Chain Cancel	No
Special Cancel	No
Frame Advantage	-1
Frame Count	3	4	6	10	7	1
Simplified	1+7	6	18*
Crouching LK:
Damage	14	
Stun	1~7
Stun Timer	40
Chain Cancel	No
Special Cancel	No
Frame Advantage	+3
Frame Count	2	2	4	3	3	1
Simplified	1+4	4	7*
Crouching MK:
Damage	18	
Stun	5~11
Stun Timer	60
Chain Cancel	No
Special Cancel	No
Frame Advantage	+8
Frame Count	2	2	4	3	3	1
Simplified	1+4	4	7*
Crouching HK:
Damage	22	
Stun	11~17
Stun Timer	80
Chain Cancel	No
Special Cancel	No
Frame Advantage	+1
Frame Count	2	3	4	10	7	1
Simplified	1+7	4	18*
Aerial Normals
Neutral/Diagonal Jumping LP:
Damage	16	
Stun	1~7
Stun Timer	40
Frame Count	2	3	20	3	∞
Simplified	5	20	∞

Neutral/Diagonal Jumping MP:
Damage	20	
Stun	5~11
Stun Timer	50
Frame Count	2	3	12	3	∞
Simplified	5	12	∞

Neutral Jumping HP:
Damage	24	
Stun	11~17
Stun Timer	60
Frame Count	1	3	3	6	3	3	∞
Simplified	1*	3*	∞
Diagonal Jumping HP:
Damage	22	
Stun	11~17
Stun Timer	60
Frame Count	2	3	6	∞
Simplified	5	6	∞

Neutral Jumping LK:
Damage	16	
Stun	1~7
Stun Timer	40
Frame Count	2	3	20	3	∞
Simplified	5	20	∞
Diagonal Jumping LK:
Damage	14	
Stun	1~7
Stun Timer	40
Frame Count	2	3	20	3	∞
Simplified	5	20	∞

Neutral Jumping MK:
Damage	20	
Stun	5~11
Stun Timer	50
Frame Count	2	3	12	3	∞
Simplified	5	12	∞
Diagonal Jumping MK:
Damage	18	
Stun	5~11
Stun Timer	50
Frame Count	2	3	12	3	∞
Simplified	5	12	∞
Neutral Jumping HK:
Damage	24	
Stun	11~17
Stun Timer	60
Frame Count	2	3	6	3	∞
Simplified	5	6	∞
Diagonal Jumping HK:
Damage	22	
Stun	11~17
Stun Timer	60
Frame Count	2	3	6	3	∞
Simplified	5	6	∞

Unique Moves
Rock Crush a.k.a. Headbutt: (On ground and close, ←/→ + MP)
Damage	18,18	
Stun	5~11
Stun Timer	60
Chain Cancel	No
Special Cancel	No
Frame Advantage	+3/+4
Frame Count	5	4	4	3	2	5	4	3	1
Simplified	9	7	2	13
Throws
Wild Fang a.k.a. Bite: (←/→ + HP)
Damage	20+(4*n)	
Duration	130
Stun	-
Stun Timer	-
Range (from axis)	64
Range advantage	35
Special Moves
Electric Thunder: press any single Punch repeatedly
LP version:

Damage	28	
Stun	13~19
Stun Timer	120
Frame Advantage	-23
Frame Count	8	52+
MP version:

Damage	32	
Stun	13~19
Stun Timer	120
Frame Advantage	KD/-4
Frame Count	8	34+
HP version:

Damage	36	
Stun	13~19
Stun Timer	120
Frame Advantage	+9
Frame Count	8	25+
+9 on block if is blocked 3 times (point blank). +4 for 2 blocks.


Rolling Attack: charge ←, → + Punch (charge 60f)
LP/MP versions (whiff):

Damage	22/24	
Stun	13~19
Stun Timer	120
Frame Advantage	-17
Frame Count	25
HP version (whiff):

Damage	26	
Stun	13~19
Stun Timer	120
Frame Advantage	-17
Frame Count	∞
<br/><br/>

####Guile
Standing Normals
Standing LP:
Damage	6	
Stun	1~7
Stun Timer	40
Chain Cancel	Yes
Special Cancel	Yes
Frame Advantage	+6
Frame Count	3	4	2	3	3
Simplified	3	4	2	3	3
Standing MP:
Damage	16	
Stun	5~11
Stun Timer	60
Chain Cancel	No
Special Cancel	Yes
Frame Advantage	+6
Frame Count	2	2	4	3	3	3
Simplified	1+2	2	13
Standing HP:
Damage	22	
Stun	11~17
Stun Timer	80
Chain Cancel	No
Special Cancel	No
Frame Advantage	+1
Frame Count	2	3	4	5	10	8
Simplified	1+9	5	18

Standing LK:
Damage	6	
Stun	1~7
Stun Timer	40
Chain Cancel	Yes
Special Cancel	Yes
Frame Advantage	+5
Frame Count	2	2	4	3	3
Simplified	1+4	4	6
Standing MK:
Damage	16	
Stun	5~11
Stun Timer	60
Chain Cancel	No
Special Cancel	No
Frame Advantage	+2
Frame Count	2	2	2	3	5	4	3	2	2	2
Simplified	1+9	5	13
Standing HK:
Damage	22	
Stun	11~17
Stun Timer	80
Chain Cancel	No
Special Cancel	No
Frame Advantage	-5
Frame Count	4	4	5	6	8	9	1
Simplified	1+8	5	24
Close Standing Normals
Close Standing LP:
Damage	6	
Stun	1~7
Stun Timer	40
Chain Cancel	Yes
Special Cancel	Yes
Frame Advantage	+6
Frame Count	3	4	2	3
Simplified	3	4	2	3

Close Standing MP:
Damage	16	
Stun	5~11
Stun Timer	60
Chain Cancel	No
Special Cancel	Yes
Frame Advantage	+5
Frame Count	3	3	3	3	3	3
Simplified	1+3	3	12
Close Standing HP:
Damage	22	
Stun	11~17
Stun Timer	80
Chain Cancel	No
Special Cancel	Yes
Frame Advantage	-8
Frame Count	3	3	8	10	6	5
Simplified	1+3	3	29

Close Standing MK:
Damage	16	
Stun	5~11
Stun Timer	60
Chain Cancel	No
Special Cancel	No
Frame Advantage	+10
Frame Count	3	3	4	3	3
Simplified	1+3	4	6
Close Standing HK:
Damage	22	
Stun	11~17
Stun Timer	80
Chain Cancel	No
Special Cancel	No
Frame Advantage	+11
Frame Count	3	4	4	9
Simplified	1+7	4	9
Crouching Normals
Crouching LP:
Damage	6	
Stun	1~7
Stun Timer	40
Chain Cancel	Yes
Special Cancel	Yes
Frame Advantage	+6
Frame Count	1+3	4	5
Crouching MP:
Damage	16	
Stun	5~11
Stun Timer	60
Chain Cancel	No
Special Cancel	Yes
Frame Advantage	+8
Frame Count	3	4	4	4
Simplified	1+3	4	8

Crouching HP:
Damage	22	
Stun	11~17
Stun Timer	80
Chain Cancel	No
Special Cancel	No
Frame Advantage	-2
Frame Count	2	3	4	12	9	1
Simplified	1+5	16	10

Crouching LK:
Damage	6	
Stun	1~7
Stun Timer	40
Chain Cancel	Yes
Special Cancel	No
Frame Advantage	+5
Frame Count	3	3	4	3	3
Simplified	1+7	4	6
Crouching MK:
Damage	16	
Stun	5~11
Stun Timer	60
Chain Cancel	No
Special Cancel	No
Frame Advantage	+8
Frame Count	3	4	5	4	4
Simplified	1+7	4	8
Crouching HK:
Damage	22	
Stun	11~17
Stun Timer	80
Chain Cancel	No
Special Cancel	No
Frame Advantage	KD/+7,-24
Frame Count	3	4	5	4	6	8	6	4	5	4	6
Simplified	1+7	5	28	5	10
Aerial Normals
Neutral Jumping LP:
Damage	10	
Stun	1~7
Stun Timer	40
Frame Count	3	4	∞
Simplified	7	∞
Diagonal Jumping LP:
Damage	16	
Stun	5~11
Stun Timer	50
Frame Count	3	4	∞
Simplified	7	∞
Neutral Jumping MP:
Damage	16	
Stun	5~11
Stun Timer	50
Frame Count	3	4	20	4	∞
Simplified	7	20	∞
Diagonal Jumping MP:
Damage	16	
Stun	5~11
Stun Timer	50
Frame Count	3	4	20	4	∞
Simplified	7	20	∞
Neutral Jumping HP:
Damage	22	
Stun	11~17
Stun Timer	60
Frame Count	3	4	8	4	∞
Simplified	7	8	∞
Diagonal Jumping HP:
Damage	22	
Stun	11~17
Stun Timer	60
Frame Count	3	4	8	4	∞
Simplified	7	8	∞
Neutral Jumping LK:
Damage	10	
Stun	1~7
Stun Timer	40
Frame Count	3	4	∞
Simplified	7	∞
Diagonal Jumping LK:
Damage	10	
Stun	1~7
Stun Timer	40
Frame Count	3	4	∞
Simplified	7	∞
Neutral Jumping MK:
Damage	16	
Stun	5~11
Stun Timer	50
Frame Count	3	4	∞
Simplified	7	∞
Diagonal Jumping MK:
Damage	16	
Stun	5~11
Stun Timer	50
Frame Count	3	4	20	4	∞
Simplified	7	20	∞
Neutral/Diagonal Jumping HK:
Damage	22	
Stun	11~17
Stun Timer	60
Frame Count	2	4	5	4	4	∞
Simplified	6	5	∞
Unique Moves
Reverse Spin Kick: (On ground and close, ←/→ + HK)
Damage	22	
Stun	11~17
Stun Timer	80
Chain Cancel	No
Special Cancel	No
Frame Advantage	 ?
Frame Count	3	3	2	3	4	6	4	3	3	3	3
Simplified	1+15	4	16
Throws
Judo Throw: (←/→ + Strong) and Dragon Suplex: (←/→ + Fierce)
Damage	32	
Duration	130
Stun	7~13
Stun Timer	100
Range (from axis)	48
Range advantage	18
Flying Mare: (Guile and opponent in air, ↖/↙/←/→/↘/↗ + Strong/Fierce)
Damage	40	
Duration	130
Stun	7~13
Stun Timer	100
Range (from axis)	54
Range advantage	24
Flying Buster Drop:(Guile and opponent in air, ↖/↙/←/→/↘/↗ + Forward/Roundhouse)
Damage	40	
Duration	130
Stun	7~13
Stun Timer	100
Range (from axis)	54
Range advantage	24
Special Moves
Sonic Boom: charge ←, → + Punch (charge 60f)
Startup


Frame Count	2	2	2	2
Simplified	8
LP version:

Damage	12	
Stun	13~19
Stun Timer	120
Frame Advantage	-
Frame Count	1	1	1	1	1
Simplified	25
MP version:

Damage	12	
Stun	13~19
Stun Timer	120
Frame Advantage	-
Frame Count	1	1	1	1	1
Simplified	25
HP version:

Damage	12	
Stun	13~19
Stun Timer	120
Frame Advantage	-
Frame Count	1	1	1	1	1
Simplified	25

Sommersault Kick: charge ↓, ↑ + Kick (charge 60f)
Startup:

Damage	24/26/16,14	
Stun	13~19
Stun Timer	120
Frame Advantage	-24/-24/-33
Short	1	2	2
Foward	1	2	1
Roundhouse	3	1	2
Active:


Short	4	2	2	4
Foward	3	2	2	5
Roundhouse	2	2	2	6
Recovery:

Short	2	2	22	3
Foward	4	4	25	4
Roundhouse	2	5	28	6
<br/><br/>

#### Dhalsim
Standing Normals
Standing LP:
Damage	6	
Stun	1~7
Stun Timer	40
Chain Cancel	No
Special Cancel	No
Frame Advantage	+4
Frame Count	2	3	6	5
Simplified	5+1	6	4
Standing MP:
Damage	10	
Stun	5~11
Stun Timer	60
Chain Cancel	No
Special Cancel	No
Frame Advantage	0
Frame Count	3	4	4	6	4	4	1
Simplified	1+7	10	9
Standing HP:
Damage	16	
Stun	11~17
Stun Timer	80
Chain Cancel	No
Special Cancel	No
Frame Advantage	-2
Frame Count	3	4	4	6	10	8	1
Simplified	1+7	10	19
Standing LK:
Damage	8	
Stun Timer	40
Chain Cancel	No
Special Cancel	No
Frame Advantage	-3
Frame Count	2	3	8	4	4	1
Simplified	1+5	8	9
Standing MK:
Damage	10	
Stun	5~11
Stun Timer	60
Chain Cancel	No
Special Cancel	No
Frame Advantage	+4
Frame Count	2	3	8	4	5
Simplified	1+5	8	9
Standing HK:
Damage	14	
Stun	11~17
Stun Timer	80
Chain Cancel	No
Special Cancel	No
Frame Advantage	-2
Frame Count	1	2	3	4	6	10	8	1
Simplified	1+10	6	19
Close Standing Normals
Close Standing LP:
Damage	6	
Stun	1~7
Stun Timer	40
Chain Cancel	No
Special Cancel	No
Frame Advantage	+2
Frame Count	2	3	6	5
Simplified	1+2	9	5
Close Standing MP:
Damage	10	
Stun	5~11
Stun Timer	60
Chain Cancel	No
Special Cancel	Yes
Frame Advantage	+6
Frame Count	2	3	6	4	1
Simplified	1+2	9	5
Close Standing HP:
Damage	16,16	
Stun	11~17
Stun Timer	80
Chain Cancel	No
Special Cancel	No
Frame Advantage	-1
Frame Count	2	3	3	8	10	7
Simplified	1+5	11	17
Close Standing LK:
Damage	6	
Stun	1~7
Stun Timer	40
Chain Cancel	No
Special Cancel	No
Frame Advantage	+2
Frame Count	3	8	5
Close Standing MK:
Damage	10	
Stun	5~11
Stun Timer	60
Chain Cancel	No
Special Cancel	No
Frame Advantage	+7
Frame Count	3	8	5

Close Standing HK:
Damage	16	
Stun	11~17
Stun Timer	80
Chain Cancel	No
Special Cancel	No
Frame Advantage	+9
Frame Count	3	3	2	8	3	4	1
Simplified	1+8	8	8
Crouching Normals
Crouching LP:
Damage	6	
Stun	1~7
Stun Timer	40
Chain Cancel	No
Special Cancel	No
Frame Advantage	-1
Frame Count	2	3	3	6	4	5
Simplified	1+8	6	9
Crouching MP:
Damage	10	
Stun	5~11
Stun Timer	60
Chain Cancel	No
Special Cancel	No
Frame Advantage	+5
Frame Count	2	3	3	6	4	5
Simplified	1+8	6	9
Crouching HP:
Damage	14	
Stun	11~17
Stun Timer	80
Chain Cancel	No
Special Cancel	No
Frame Advantage	-1
Frame Count	3	4	4	6	10	9
Simplified	1+11	6	19

Crouching LK:
Damage	8	
Stun	1~7
Stun Timer	40
Chain Cancel	No
Special Cancel	No
Frame Advantage	-1
Frame Count	1	1	14	5
Simplified	1+2	14	5
Crouching MK:
Damage	12	
Stun	5~11
Stun Timer	60
Chain Cancel	No
Special Cancel	No
Frame Advantage	+3
Frame Count	3	4	16	5
Simplified	1+7	16	5
Crouching HK:
Damage	16	
Stun Timer	130
Chain Cancel	No
Special Cancel	No
Frame Advantage	-27
Frame Count	3	4	18	20	1
Simplified	1+7	18	21
Close Crouching Normals
Close Crouching LP:
Damage	8	
Stun	1~7
Stun Timer	40
Chain Cancel	No
Special Cancel	No
Frame Advantage	+6
Frame Count	2	4	5

Close Crouching MP:
Damage	12	
Stun	5~11
Stun Timer	60
Chain Cancel	No
Special Cancel	No
Frame Advantage	+8
Frame Count	3	5	7
Close Crouching LK:
Damage	8	
Stun	1~7
Stun Timer	40
Chain Cancel	No
Special Cancel	No
Frame Advantage	
Frame Count	4	8	5

Close Crouching MK:
Damage	12	
Stun	5~11
Stun Timer	60
Chain Cancel	No
Special Cancel	Yes
Frame Advantage	+8
Frame Count	1	8	5
Aerial Normals
Neutral/Diagonal Jumping LP:
Damage	8	
Stun	1~7
Stun Timer	40
Frame Count	3	4	16	 ?	∞
Simplified	7	16	∞
Neutral/Diagonal Jumping MP:
Damage	12	
Stun	5~11
Stun Timer	50
Frame Count	3	4	10	 ?	∞
Simplified	7	10	∞
Neutral/Diagonal Jumping HP:
Damage	16	
Stun	11~17
Stun Timer	60
Frame Count	3	4	4	 ?	∞
Simplified	7	4	∞
Neutral/Diagonal Jumping LK:
Damage	8	
Stun	1~7
Stun Timer	40
Frame Count	4	6	18	4	∞
Simplified	10	18	∞
Neutral/Diagonal Jumping MK:
Damage	12	
Stun	5~11
Stun Timer	50
Frame Count	4	6	12	4	∞
Simplified	10	12	∞
Neutral/Diagonal Jumping HK:
Damage	16	
Stun	11~17
Stun Timer	60
Frame Count	1	2	3	4	6	4	3	∞
Simplified	10	6	∞
Unique Moves
Yoga Drill: At the top of the jump HK
Damage	12	
Stun	11~17
Stun Timer	80
Frame Count	5	∞
Simplified	4	∞

Yoga Mummy: At the top of the jump H
Damage	12	
Stun	11~17
Stun Timer	80
Frame Count	5	∞
Simplified	4	∞
Throws
Yoga Smash: (←/→ + MP) and
Yoga Throw: (←/→ + HP)
Throw	Hold	
Damage	30	Damage	20+(4*n)
Duration	-	Duration	300
Stun	7~13	Stun	-
Stun Timer	100	Stun Timer	-
Range (from axis)	64	Range (from axis)	64
Range advantage	29	Range advantage	29
Special Moves
Yoga Fire: ↓↘→ + Punch
Start up:

2	2	7	1

LP version:

Damage	12	
Stun	13~19
Stun Timer	120
Frame Advantage	-
Frame Count	1	1	3	6	9...
MP version:

Damage	14	
Stun	13~19
Stun Timer	120
Frame Advantage	-
Frame Count	1	1	3	6	9...
HP version :

Damage	16	
Stun	13~19
Stun Timer	120
Frame Advantage	-
Frame Count	1	1	3	6	9...

Yoga Flame: ←↙↓↘→ + Punch

Start up:

Damage	32	
Stun	13~19
Stun Timer	120
Frame Advantage	-
Jab	2	2	3	2	2	1	1	1	2	1	3	1
Strong	2	2	3	2	3	1	1	1	2	1	3	1
Fierce	2	2	4	2	4	1	1	1	2	1	3	1
Precycle:

Frame Count	3	1	3	1	3	1	3	1

Cycle:
Frame Count	3	1	3	1	3	1	3	1
Jab: 1 time 
Strong: 2 times 
Fierce: 3 times 
Recovery:

Jab	0	3	1	3	1	3	1	3	1	1	2
Strong	0	3	1	3	1	3	1	3	1	1	2
Fierce	1	3	1	3	1	3	1	3	1	1	2
<br/><br/>

####Zangief
tanding Normals
Standing LP:
Damage	12	
Stun	1~7
Stun Timer	40
Chain Cancel	No
Special Cancel	No
Frame Advantage	+6
Frame Count	2	4	5
Simplified	2	4	5
Standing MP:
Damage	18	
Stun	5~11
Stun Timer	60
Chain Cancel	No
Special Cancel	No
Frame Advantage	+12
Frame Count	2	2	3	5
Simplified	1+4	3	5
Standing HP:
Damage	 ?	
Stun	11~17
Stun Timer	80
Chain Cancel	No
Special Cancel	No
Frame Advantage	-11
Frame Count	3	3	6	10	8	6	5
Simplified	1+6	4	29
Standing LK:
Damage	12	
Stun	1~7
Stun Timer	40
Chain Cancel	No
Special Cancel	Yes
Frame Advantage	+10
Frame Count	2	2	5
Simplified	1+4	5
Standing MK:
Damage	18	
Stun	5~11
Stun Timer	60
Chain Cancel	No
Special Cancel	No
Frame Advantage	+7
Frame Count	3	3	4	4	5
Simplified	1+6	4	9
Standing HK:
Damage	22	
Stun	11~17
Stun Timer	80
Chain Cancel	No
Special Cancel	No
Frame Advantage	+5
Frame Count	4	8	11
Close Standing Normals
Close Standing LP:
Damage	 ?	
Stun	1~7
Stun Timer	40
Chain Cancel	No
Special Cancel	No
Frame Advantage	+3
Frame Count	2	2	2	2	4	4	5
Simplified	1+2	4	15
Close Standing LK:
Damage	12	
Stun	1~7
Stun Timer	40
Chain Cancel	No
Special Cancel	No
Frame Advantage	+2
Frame Count	3	2	2	8	4	1
Simplified	1+7	8	5
Close Standing MK:
Damage	18	
Stun	5~11
Stun Timer	60
Chain Cancel	No
Special Cancel	No
Frame Advantage	+2
Frame Count	3	3	4	4	5
Simplified	1+6	4	9
Close Standing HK:
Damage	22+6	
Stun	10~16+1~7
Stun Timer	80+70
Chain Cancel	No
Special Cancel	No
Frame Advantage	-17
Frame Count	2	2	2	3	6	8	8	10	8	5
Simplified	1+9	14	31
Crouching Normals
Crouching LP:
Damage	6	
Stun	1~7
Stun Timer	40
Chain Cancel	Yes
Special Cancel	Yes
Frame Advantage	-4
Frame Count	3	5

Crouching MP:
Damage	18	
Stun	5~11
Stun Timer	60
Chain Cancel	No
Special Cancel	No
Frame Advantage	+12
Frame Count	3	3	8	4	5
Simplified	1+6	8	9
Crouching HP:
Damage	22	
Stun	11~17
Stun Timer	80
Chain Cancel	No
Special Cancel	No
Frame Advantage	-11
Frame Count	3	3	8	10	13
Simplified	1+6	8	23
Crouching LK:
Damage	12	
Stun	1~7
Stun Timer	40
Chain Cancel	No
Special Cancel	Yes
Frame Advantage	+3
Frame Count	3	4	7
Crouching MK:
Damage	18	
Stun	5~11
Stun Timer	60
Chain Cancel	No
Special Cancel	Yes
Frame Advantage	+5
Frame Count	3	6	9
Crouching HK:
Damage	22	
Stun	11~17
Stun Timer	80
Chain Cancel	No
Special Cancel	No
Frame Advantage	+1
Frame Count	4	8	13
Aerial Normals
Neutral/Diagonal Jumping LP:
Damage	14	
Stun	1~7
Stun Timer	40
Frame Count	2	3	8	∞
Simplified	2	11	∞
Diagonal Jumping LP:
Damage	16	
Stun	1~7
Stun Timer	40
Frame Count	2	3	8	∞
Simplified	2	11	∞
Neutral Jumping MP:
Damage	20	
Stun	5~11
Stun Timer	50
Frame Count	2	3	8	∞
Simplified	2	11	∞
Diagonal Jumping MP:
Damage	20	
Stun	5~11
Stun Timer	50
Frame Count	2	3	8	∞
Simplified	2	11	∞
Neutral Jumping HP:
Damage	24	
Stun	11~17
Stun Timer	60
Frame Count	2	3	8	∞
Simplified	2	11	∞
Diagonal Jumping HP:
Damage	22	
Stun	11~17
Stun Timer	60
Frame Count	1	3	3	7	3	3	∞
Simplified	1+7	4	∞
Neutral Jumping LK:
Damage	14	
Stun	1~7
Stun Timer	40
Frame Count	3	∞
Diagonal Jumping LK:
Damage	16	
Stun	1~7
Stun Timer	40
Frame Count	3	∞
Simplified	3	∞
Neutral Jumping MK:
Damage	20	
Stun	5~11
Stun Timer	50
Frame Count	3	16	8	6	4	∞
Simplified	3	16	∞
Diagonal Jumping MK:
Damage	20	
Stun	5~11
Stun Timer	50
Frame Count	3	16	8	6	4	∞
Simplified	3	16	∞
Neutral Jumping HK:
Damage	24	
Stun	11~17
Stun Timer	60
Frame Count	3	8	8	6	4	∞
Simplified	3	8	∞
Diagonal Jumping HK:
Damage	22	
Stun	11~17
Stun Timer	60
Frame Count	3	8	8	6	4	∞
Simplified	3	8	∞
Unique Moves
Headbutt: (Jump straight up, ↖/↑/↗ + Strong/Fierce)
Strong

Damage	14	
Stun	5~11
Stun Timer	50
Frame Count	3	8	∞
Fierce

Damage	14	
Stun	11~17
Stun Timer	60
Frame Count	3	6	∞
Flying Body Attack a.k.a. Chest Splash: (Jump diagonally, ↙/↓/↘ + Fierce)

Damage	14	
Stun	5~11
Stun Timer	60
Frame Count	5	∞
Throws
Standing Normal Grabs Throwboxes:

Throw	Hold	
Damage	32	Damage	16+(4*n)
Duration	-	Duration	300
Stun	7~13	Stun	-
Stun Timer	100	Stun Timer	-
Range (from axis)	69	Range (from axis)	69
Range advantage	24	Range advantage	24
Pile Driver (←/→ + Strong): 32

Iron Claw (←/→ + Fierce): 16,4*n

Brain Buster (←/→ + Forward): 32

Kamitsuki a.k.a. Bite (←/→ + Roundhouse): 16,4*n

Crouch Grabs Throwboxes:

Throw	Hold	
Damage	28	Damage	16+(4*n)
Duration	-	Duration	300
Stun	5~11	Stun	5~11
Stun Timer	100	Stun Timer	-
Range (from axis)	69	Range (from axis)	69
Range advantage	24	Range advantage	24
Stomach Claw (↙/↓/↘ + Strong/Fierce): 16,4*n

Deadly Driver (↙/↓/↘ + Strong): 28

Leg Throw (↙/↓/↘ + Fierce): 28

Special Moves
Double Lariat: Press all Punch Buttons
Damage	22	
Stun	13~19
Stun Timer	120
Frame Advantage	-25
Frame Count	11	5	5	5	5	5	5	5	5	5	5	3


Spinning Piledriver: (360 + P)
Damage	44	
Duration	130
Stun	5~11
Stun Timer	60
Range (from axis)	64
Range advantage	35
<br/><br/>

#### Chun li
Standing Normals
Standing LP:
Damage	4	
Stun	1~7
Stun Timer	40
Chain Cancel	No
Special Cancel	Yes
Frame Advantage	+7
Frame Count	2	2	4	3	1
Simplified	1+4	4	4
Standing MP:
Damage	12	
Stun	5~11
Stun Timer	60
Chain Cancel	No
Special Cancel	No
Frame Advantage	+11
Frame Count	2	2	4	3	1
Simplified	1+4	4	4
Standing HP:
Damage	16	
Stun	11~17
Stun Timer	80
Chain Cancel	No
Special Cancel	No
Frame Advantage	-1
Frame Count	2	3	6	10	7	1
Simplified	1+5	6	18
Standing LK:
Damage	8	
Stun	1~7
Stun Timer	40
Chain Cancel	No
Special Cancel	Yes
Frame Advantage	+5
Frame Count	3	3	5	4	1
Simplified	1+6	5	5
Standing MK:
Damage	12	
Stun	5~11
Stun Timer	60
Chain Cancel	No
Special Cancel	No
Frame Advantage	+7
Frame Count	3	3	5	4	4
Simplified	1+6	5	8
Standing HK:
Damage	16	
Stun	11~17
Stun Timer	80
Chain Cancel	No
Special Cancel	No
Frame Advantage	+3
Frame Count	3	3	4	8	7	7
Simplified	1+10	8	14
Close Standing Normals
Close Standing LP:
Damage	8	
Stun	1~7
Stun Timer	40
Chain Cancel	Yes
Special Cancel	Yes
Frame Advantage	+7
Frame Count	3	2	3	4	3
Simplified	1+2	3	7
Close Standing MP:
Damage	12	
Stun	5~11
Stun Timer	60
Chain Cancel	No
Special Cancel	No
Frame Advantage	+13
Frame Count	2	2	4	3	1
Simplified	1+4	4	4
Close Standing HP:
Damage	16	
Stun	11~17
Stun Timer	80
Chain Cancel	No
Special Cancel	Yes
Frame Advantage	-8
Frame Count	3	20	11
Close Standing LK:
Damage	8	
Stun	1~7
Stun Timer	40
Chain Cancel	No
Special Cancel	No
Frame Advantage	+5
Frame Count	3	3	5	4	1
Simplified	1+6	4	5
Close Standing MK:
Damage	12	
Stun	5~11
Stun Timer	60
Chain Cancel	No
Special Cancel	No
Frame Advantage	+6
Frame Count	3	3	3	6	3	4	1
Simplified	1+6	9	8
Close Standing HK:
Damage	16	
Stun	11~17
Stun Timer	80
Chain Cancel	No
Special Cancel	No
Frame Advantage	-2
Frame Count	3	3	6	8	11
Simplified	1+6	6	19
Crouching Normals
Crouching LP:
Damage	6	
Stun	1~7
Stun Timer	40
Chain Cancel	No
Special Cancel	No
Frame Advantage	+6
Frame Count	2	2	4	4	1
Simplified	1+4	4	5
Crouching MP:
Damage	10	
Stun	5~11
Stun Timer	60
Chain Cancel	No
Special Cancel	No
Frame Advantage	+11
Frame Count	2	2	4	4	1
Simplified	1+4	4	5
Crouching HP:
Damage	16	
Stun	11~17
Stun Timer	80
Chain Cancel	No
Special Cancel	No
Frame Advantage	-2/-1
Frame Count	3	3	6	8	11
Simplified	1+6	6	19
Crouching LK:
Damage	8	
Stun	1~7
Stun Timer	40
Chain Cancel	No
Special Cancel	No
Frame Advantage	+7
Frame Count	3	3	4	4	1
Simplified	6	4	5
Crouching MK:
Damage	10	
Stun	5~11
Stun Timer	60
Chain Cancel	No
Special Cancel	Yes
Frame Advantage	+12
Frame Count	1+4	5	4
Crouching HK:
Damage	14	
Stun	5~11
Stun Timer	130
Chain Cancel	No
Special Cancel	No
Frame Advantage	-2
Frame Count	3	3	6	8	11
Simplified	1+6	6	19
Aerial Normals
Neutral Jumping LP:
Damage	10	
Stun	1~7
Stun Timer	40
Frame Count	3	3	2	∞
Simplified	8	∞
Diagonal Jumping LP:
Damage	10	
Stun	1~7
Stun Timer	40
Frame Count	3	3	∞
Simplified	6	∞
Neutral Jumping MP:
Damage	14	
Stun	5~11
Stun Timer	50
Frame Count	3	3	2	16	2	3	4	∞
Simplified	8	16	∞
Diagonal Jumping MP:
Damage	14	
Stun	5~11
Stun Timer	50
Frame Count	3	3	8	3	4	∞
Simplified	6	8	∞
Neutral Jumping HP:
Damage	16	
Stun	11~17
Stun Timer	60
Frame Count	3	3	2	8	2	3	4	∞
Simplified	8	8	∞
Diagonal Jumping HP:
Damage	16	
Stun	11~17
Stun Timer	60
Frame Count	3	3	8	3	4	∞
Simplified	6	8	∞

Neutral Jumping LK:
Damage	10	
Stun	1~7
Stun Timer	40
Frame Count	3	3	∞
5	6	∞
Diagonal Jumping LK:
Damage	10	
Stun	1~7
Stun Timer	40
Frame Count	3	3	∞
5	6	∞
Neutral Jumping MK:
Damage	12	
Stun	5~11
Stun Timer	50
Frame Count	3	3	16	3	∞
Simplified	6	16	∞
Diagonal Jumping MK:
Damage	12	
Stun	5~11
Stun Timer	50
Frame Count	3	3	16	3	∞
Simplified	6	16	∞
Neutral Jumping HK:
Damage	16	
Stun	11~17
Stun Timer	60
Frame Count	1	2	5	4	4	4	6	∞
Simplified	3	13	∞
Diagonal Jumping HK:
Damage	16	
Stun	11~17
Stun Timer	60
Frame Count	3	3	6	4	6	6	∞
Simplified	6	6	4	6	∞
Unique Moves
Head Stomp: (On air, ↙/↓/↘ + Mk)
Damage	 ?	
Stun	5~11
Stun Timer	40
Chain Cancel	No
Special Cancel	 ?
Frame Advantage	 ?
Frame Count	1	2	∞
Simplified	3	∞
Throws
Koshuu Tou: (←/→ + MP or HP)
Damage	20+(4*n)	
Duration	130
Stun	5~11
Stun Timer	100
Range (from axis)	48
Range advantage	23
Ryuusei Raku: (On Air ←/→ + MP or HP)
Damage	20+(4*n)	
Duration	130
Stun	7~13
Stun Timer	100
Range (from axis)	58
Range advantage	33
Special Moves
Hyakurretsu Kyaku: press any single Kick repeatedly
Startup:
Short	7	8
Foward	7	8
Roundhouse	7	8
Cycle:

Damage	22/24/26	
Stun	13~19
Stun Timer	120
Frame Advantage	-7/-5/-6
Short	4	4	4	4	4	4	4	4
Foward	2	2	2	2	2	2	2	2
Roundhouse	1	1	1	1	1	1	1	1
Recovery:
Short	2	2
Foward	4	4
Roundhouse	6	6
+9 on block if is blocked 3 times (point blank). +4 for 2 blocks.


Spinning Bird Kick: charge ↓, ↑ + Kick (charge 60f)
Startup:

Damage	24	
Stun	13~19
Stun Timer	120
Frame Advantage	-6/-9/-11
Frame Count	1	4	3	2	3	4	6
Active:

LK version :


4	3	2	1	1	1	1	1

2	1	2	2	3	4	4	2
MK version :


4	4	3	3	2	2	1	1

1	1	1	1	1	1	1	1

2	1	1	2	2	3	3	4

2
HK version :


5	4	4	3	3	2	2	2

1	1	1	1	1	1	1	1

1	1	1	1	1	1	1	1

1	1	1	1	1	2	1	1

2	2	3	3	3	3

Recovery:

Short:


2	3	2	2	3	3	1
Foward:


2	3	2	2	3	3	1
Roundhouse:


2	3	2	2	3	3	1
<br/><br/>
### Collision boxes:
[[21|http://wiki.shoryuken.com/Street_Fighter_2:_The_World_Warrior]]

#### Blanka

Close standing hk

![Blanka: Close standing hk 1](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Close%20standing%20hk/cs%20hk%201.png) ![Blanka: Close standing hk 2](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Close%20standing%20hk/cs%20hk%202.png) ![Blanka: Close standing hk 3](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Close%20standing%20hk/cs%20hk%203.png) ![Blanka: Close standing hk 4](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Close%20standing%20hk/cs%20hk%204.png) ![Blanka: Close standing hk 5](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Close%20standing%20hk/cs%20hk%205.png) ![Blanka: Close standing hk 6](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Close%20standing%20hk/cs%20hk%206.png)

Close standing hp

![Blanka: Close standing hp](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Close%20standing%20hp/cs%20hp%201.png) ![Blanka: Close standing hp](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Close%20standing%20hp/cs%20hp%202.png) ![Blanka: Close standing hp](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Close%20standing%20hp/cs%20hp%203.png) ![Blanka: Close standing hp](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Close%20standing%20hp/cs%20hp%204.png) ![Blanka: Close standing hp](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Close%20standing%20hp/cs%20hp%205.png) ![Blanka: Close standing hp](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Close%20standing%20hp/cs%20hp%206.png) ![Blanka: Close standing hp](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Close%20standing%20hp/cs%20hp%207.png) ![Blanka: Close standing hp](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Close%20standing%20hp/cs%20hp%208.png) ![Blanka: Close standing hp](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Close%20standing%20hp/cs%20hp%209.png) ![Blanka: Close standing hp](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Close%20standing%20hp/cs%20hp%2010.png) ![Blanka: Close standing hp](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Close%20standing%20hp/cs%20hp%2011.png) ![Blanka: Close standing hp](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Close%20standing%20hp/cs%20hp%2012.png) ![Blanka: Close standing hp](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Close%20standing%20hp/cs%20hp%2013.png) ![Blanka: Close standing hp](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Close%20standing%20hp/cs%20hp%2014.png) ![Blanka: Close standing hp](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Close%20standing%20hp/cs%20hp%2015.png) ![Blanka: Close standing hp](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Close%20standing%20hp/cs%20hp%2016.png) ![Blanka: Close standing hp](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Close%20standing%20hp/cs%20hp%2017.png)

Close standing lk

![Blanka: Close standing lk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Close%20standing%20lk/cs%20lk%201.png) ![Blanka: Close standing lk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Close%20standing%20lk/cs%20lk%202.png) ![Blanka: Close standing lk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Close%20standing%20lk/cs%20lk%203.png) ![Blanka: Close standing lk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Close%20standing%20lk/cs%20lk%204.png) ![Blanka: Close standing lk 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Close%20standing%20lk/cs%20lk%205.png) ![Blanka: Close standing lk 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Close%20standing%20lk/cs%20lk%206.png) ![Blanka: Close standing lk 7]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Close%20standing%20lk/cs%20lk%207.png) ![Blanka: Close standing lk 8]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Close%20standing%20lk/cs%20lk%208.png) ![Blanka: Close standing lk 9]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Close%20standing%20lk/cs%20lk%209.png) ![Blanka: Close standing lk 10]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Close%20standing%20lk/cs%20lk%2010.png) ![Blanka: Close standing lk 11]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Close%20standing%20lk/cs%20lk%2011.png)

Close standing lp

![Blanka: Close standing lp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Close%20standing%20lp/cs%20lp%201.png) ![Blanka: Close standing lp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Close%20standing%20lp/cs%20lp%202.png) ![Blanka: Close standing lp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Close%20standing%20lp/cs%20lp%203.png) ![Blanka: Close standing lp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Close%20standing%20lp/cs%20lp%204.png) ![Blanka: Close standing lp 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Close%20standing%20lp/cs%20lp%205.png) ![Blanka: Close standing lp 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Close%20standing%20lp/cs%20lp%206.png) ![Blanka: Close standing lp 7]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Close%20standing%20lp/cs%20lp%207.png) 

Close standing mk:

![Blanka: Close standing mk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Close%20standing%20mk/cs%20mk%201.png ) ![Blanka: Close standing mk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Close%20standing%20mk/cs%20mk%202.png ) ![Blanka: Close standing mk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Close%20standing%20mk/cs%20mk%203.png ) ![Blanka: Close standing mk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Close%20standing%20mk/cs%20mk%204.png ) ![Blanka: Close standing mk 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Close%20standing%20mk/cs%20mk%205.png ) ![Blanka: Close standing mk 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Close%20standing%20mk/cs%20mk%206.png ) ![Blanka: Close standing mk 7]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Close%20standing%20mk/cs%20mk%207.png ) ![Blanka: Close standing mk 8]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Close%20standing%20mk/cs%20mk%208.png ) ![Blanka: Close standing mk 9]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Close%20standing%20mk/cs%20mk%209.png ) ![Blanka: Close standing mk 10]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Close%20standing%20mk/cs%20mk%2010.png ) ![Blanka: Close standing mk 11]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Close%20standing%20mk/cs%20mk%2011.png ) 

Close standing mp

![Blanka: Close standing mp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Close%20standing%20mp/cs%20mp%201.png ) ![Blanka: Close standing mp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Close%20standing%20mp/cs%20mp%202.png ) ![Blanka: Close standing mp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Close%20standing%20mp/cs%20mp%203.png ) ![Blanka: Close standing mp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Close%20standing%20mp/cs%20mp%204.png ) 

Crouching hk

![Blanka: Crouching hk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Crouching%20hk/c%20hk%201.png ) ![Blanka: Crouching hk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Crouching%20hk/c%20hk%202.png ) ![Blanka: Crouching hk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Crouching%20hk/c%20hk%203.png ) ![Blanka: Crouching hk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Crouching%20hk/c%20hk%204.png ) ![Blanka: Crouching hk 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Crouching%20hk/c%20hk%205.png ) ![Blanka: Crouching hk 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Crouching%20hk/c%20hk%206.png )

Crouching hp

![Blanka: Crouching hp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Crouching%20hp/c%20hp%201.png ) ![Blanka: Crouching hp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Crouching%20hp/c%20hp%202.png ) ![Blanka: Crouching hp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Crouching%20hp/c%20hp%203.png ) ![Blanka: Crouching hp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Crouching%20hp/c%20hp%204.png ) ![Blanka: Crouching hp 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Crouching%20hp/c%20hp%205.png ) ![Blanka: Crouching hp 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Crouching%20hp/c%20hp%206.png )

Crouching lk

![Blanka: Crouching lk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Crouching%20lk/c%20lk%201.png ) ![Blanka: Crouching lk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Crouching%20lk/c%20lk%202.png ) ![Blanka: Crouching lk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Crouching%20lk/c%20lk%203.png ) ![Blanka: Crouching lk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Crouching%20lk/c%20lk%204.png ) ![Blanka: Crouching lk 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Crouching%20lk/c%20lk%205.png ) ![Blanka: Crouching lk 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Crouching%20lk/c%20lk%206.png )

Crouching lp

![Blanka: Crouching lp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Crouching%20lp/c%20lp%201.png ) ![Blanka: Crouching lp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Crouching%20lp/c%20lp%202.png ) ![Blanka: Crouching lp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Crouching%20lp/c%20lp%203.png ) ![Blanka: Crouching lp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Crouching%20lp/c%20lp%204.png ) ![Blanka: Crouching lp 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Crouching%20lp/c%20lp%205.png ) ![Blanka: Crouching lp 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Crouching%20lp/c%20lp%206.png )

Crouching mk

![Blanka: Crouching mk 1](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Crouching%20mk/c%20mk%201.png ) ![Blanka: Crouching mk 2](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Crouching%20mk/c%20mk%202.png ) ![Blanka: Crouching mk 3](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Crouching%20mk/c%20mk%203.png ) ![Blanka: Crouching mk 4](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Crouching%20mk/c%20mk%204.png ) ![Blanka: Crouching mk 5](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Crouching%20mk/c%20mk%205.png ) ![Blanka: Crouching mk 6](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Crouching%20mk/c%20mk%206.png )

Crouching mp

![Blanka: Crouching mp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Crouching%20mp/c%20mp%201.png ) ![Blanka: Crouching mp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Crouching%20mp/c%20mp%202.png ) ![Blanka: Crouching mp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Crouching%20mp/c%20mp%203.png ) ![Blanka: Crouching mp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Crouching%20mp/c%20mp%204.png ) ![Blanka: Crouching mp 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Crouching%20mp/c%20mp%205.png ) ![Blanka: Crouching mp 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Crouching%20mp/c%20mp%206.png ) ![Blanka: Crouching mp 7]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Crouching%20mp/c%20mp%207.png ) ![Blanka: Crouching mp 8]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Crouching%20mp/c%20mp%208.png )

Diagonal jumping hp

![Blanka: Diagonal jumping hp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Diagonal%20Jumping%20hp/d%20j%20hp%201.png ) ![Blanka: Diagonal jumping hp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Diagonal%20Jumping%20hp/d%20j%20hp%202.png ) ![Blanka: Diagonal jumping hp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Diagonal%20Jumping%20hp/d%20j%20hp%203.png ) ![Blanka: Diagonal jumping hp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Diagonal%20Jumping%20hp/d%20j%20hp%204.png )

Diagonal jumping hk

![Blanka: Diagonal jumping hk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Diagonal%20jumping%20hk/d%20j%20hk%201.png ) ![Blanka: Diagonal jumping hk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Diagonal%20jumping%20hk/d%20j%20hk%202.png ) ![Blanka: Diagonal jumping hk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Diagonal%20jumping%20hk/d%20j%20hk%203.png ) ![Blanka: Diagonal jumping hk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Diagonal%20jumping%20hk/d%20j%20hk%204.png ) ![Blanka: Diagonal jumping hk 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Diagonal%20jumping%20hk/d%20j%20hk%205.png )

Diagonal jumping lk

![Blanka: Diagonal jumping lk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Diagonal%20jumping%20lk/d%20j%20lk%201.png ) ![Blanka: Diagonal jumping lk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Diagonal%20jumping%20lk/d%20j%20lk%202.png ) ![Blanka: Diagonal jumping lk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Diagonal%20jumping%20lk/d%20j%20lk%203.png ) ![Blanka: Diagonal jumping lk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Diagonal%20jumping%20lk/d%20j%20lk%204.png ) ![Blanka: Diagonal jumping lk 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Diagonal%20jumping%20lk/d%20j%20lk%205.png )

Diagonal jumping mk

![Blanka: Diagonal jumping mk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Diagonal%20jumping%20mk/d%20j%20mk%201.png ) ![Blanka: Diagonal jumping mk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Diagonal%20jumping%20mk/d%20j%20mk%202.png ) ![Blanka: Diagonal jumping mk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Diagonal%20jumping%20mk/d%20j%20mk%203.png ) ![Blanka: Diagonal jumping mk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Diagonal%20jumping%20mk/d%20j%20mk%204.png ) ![Blanka: Diagonal jumping mk 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Diagonal%20jumping%20mk/d%20j%20mk%205.png )

Miscelanious animations: Crouching reel

![Blanka: Crouching reel 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Misc%20animations/Crouching%20reel/cr1.png ) ![Blanka: Crouching reel 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Misc%20animations/Crouching%20reel/cr2.png ) ![Blanka: Crouching reel 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Misc%20animations/Crouching%20reel/cr3.png )

Miscelanious animation: Standing gut reel

![Blanka: Standing gut reel 1](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Misc%20animations/Standing%20gut%20reel/sgr1.png ) ![Blanka: Standing gut reel 2](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Misc%20animations/Standing%20gut%20reel/sgr2.png ) ![Blanka: Standing gut reel 3](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Misc%20animations/Standing%20gut%20reel/sgr3.png ) ![Blanka: Standing gut reel 4](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Misc%20animations/Standing%20gut%20reel/sgr4.png )

Miscelanious animation: Standing reel

![Blanka: Standing reel 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Misc%20animations/Standing%20reel/sr1.png ) ![Blanka: Standing reel 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Misc%20animations/Standing%20reel/sr2.png ) ![Blanka: Standing reel 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Misc%20animations/Standing%20reel/sr3.png ) ![Blanka: Standing reel 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Misc%20animations/Standing%20reel/sr4.png )

Miscelanious animations: Dizzy

![Blanka: Dizzy 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Misc%20animations/Dizzy/d1.png ) ![Blanka: Dizzy 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Misc%20animations/Dizzy/d2.png ) ![Blanka: Dizzy 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Misc%20animations/Dizzy/d3.png ) ![Blanka: Dizzy 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Misc%20animations/Dizzy/d4.png ) ![Blanka: Dizzy 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Misc%20animations/Dizzy/d5.png ) 

Miscelanious animations: Walking

![Blanka: Walking Forward]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Misc%20animations/Walk/Forward.png ) ![Blanka: Walking Neutral]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Misc%20animations/Walk/Neutral.png ) ![Blanka: Walking Backwards]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Misc%20animations/Walk/Back.png ) ![Blanka: Walking Crouch]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Misc%20animations/Walk/Crouch.png )

Neutral diagonal jumping lp

![Blanka: Neutral diagonal jumping lp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Neutral%20Diagonal%20Jumping%20lp/nd%20j%20lp%201.png ) ![Blanka: Neutral diagonal jumping lp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Neutral%20Diagonal%20Jumping%20lp/nd%20j%20lp%202.png ) ![Blanka: Neutral diagonal jumping lp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Neutral%20Diagonal%20Jumping%20lp/nd%20j%20lp%203.png ) ![Blanka: Neutral diagonal jumping lp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Neutral%20Diagonal%20Jumping%20lp/nd%20j%20lp%204.png ) ![Blanka: Neutral diagonal jumping lp 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Neutral%20Diagonal%20Jumping%20lp/nd%20j%20lp%205.png )

Neutral diagonal jumping mp

![Blanka: Neutral diagonal jumping mp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Neutral%20Diagonal%20Jumping%20mp/nd%20j%20mp%201.png ) ![Blanka: Neutral diagonal jumping mp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Neutral%20Diagonal%20Jumping%20mp/nd%20j%20mp%202.png ) ![Blanka: Neutral diagonal jumping mp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Neutral%20Diagonal%20Jumping%20mp/nd%20j%20mp%203.png ) ![Blanka: Neutral diagonal jumping mp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Neutral%20Diagonal%20Jumping%20mp/nd%20j%20mp%204.png ) ![Blanka: Neutral diagonal jumping mp 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Neutral%20Diagonal%20Jumping%20mp/nd%20j%20mp%205.png )

Neutral jumping lk

![Blanka: Neutral jumping lk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Neutral%20Jumping%20lk/n%20j%20lk%201.png ) ![Blanka: Neutral jumping lk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Neutral%20Jumping%20lk/n%20j%20lk%202.png ) ![Blanka: Neutral jumping lk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Neutral%20Jumping%20lk/n%20j%20lk%203.png ) ![Blanka: Neutral jumping lk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Neutral%20Jumping%20lk/n%20j%20lk%204.png ) ![Blanka: Neutral jumping lk 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Neutral%20Jumping%20lk/n%20j%20lk%205.png )

Neutral jumping hk

![Blanka: Neutral jumping hk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Neutral%20jumping%20hk/n%20j%20hk%201.png ) ![Blanka: Neutral jumping hk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Neutral%20jumping%20hk/n%20j%20hk%202.png ) ![Blanka: Neutral jumping hk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Neutral%20jumping%20hk/n%20j%20hk%203.png ) ![Blanka: Neutral jumping hk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Neutral%20jumping%20hk/n%20j%20hk%204.png ) ![Blanka: Neutral jumping hk 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Neutral%20jumping%20hk/n%20j%20hk%205.png )

Neutral jumping hp

![Blanka: Neutral jumping hp 1](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Neutral%20jumping%20hp/n%20j%20hp%201.png ) ![Blanka: Neutral jumping hp 2](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Neutral%20jumping%20hp/n%20j%20hp%202.png ) ![Blanka: Neutral jumping hp 3](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Neutral%20jumping%20hp/n%20j%20hp%203.png ) ![Blanka: Neutral jumping hp 4](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Neutral%20jumping%20hp/n%20j%20hp%204.png ) ![Blanka: Neutral jumping hp 5](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Neutral%20jumping%20hp/n%20j%20hp%205.png ) ![Blanka: Neutral jumping hp 6](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Neutral%20jumping%20hp/n%20j%20hp%206.png ) ![Blanka: Neutral jumping hp 7](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Neutral%20jumping%20hp/n%20j%20hp%207.png )

Neutral jumping mk

![Blanka: Neutral jumping mk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Neutral%20jumping%20mk/n%20j%20mk%201.png ) ![Blanka: Neutral jumping mk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Neutral%20jumping%20mk/n%20j%20mk%202.png ) ![Blanka: Neutral jumping mk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Neutral%20jumping%20mk/n%20j%20mk%203.png ) ![Blanka: Neutral jumping mk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Neutral%20jumping%20mk/n%20j%20mk%204.png ) ![Blanka: Neutral jumping mk 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Neutral%20jumping%20mk/n%20j%20mk%205.png )

Standing hk

![Blanka: Standing hk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Standing%20hk/hk%201.png ) ![Blanka: Standing hk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Standing%20hk/hk%202.png ) ![Blanka: Standing hk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Standing%20hk/hk%203.png ) ![Blanka: Standing hk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Standing%20hk/hk%204.png ) ![Blanka: Standing hk 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Standing%20hk/hk%205.png ) ![Blanka: Standing hk 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Standing%20hk/hk%206.png ) ![Blanka: Standing hk 7]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Standing%20hk/hk%207.png ) ![Blanka: Standing hk 8]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Standing%20hk/hk%208.png )

Standing hp

![Blanka: Standing hp 1](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Standing%20hp/hp%201.png ) ![Blanka: Standing hp 2](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Standing%20hp/hp%202.png ) ![Blanka: Standing hp 3](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Standing%20hp/hp%203.png ) ![Blanka: Standing hp 4](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Standing%20hp/hp%204.png ) ![Blanka: Standing hp 5](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Standing%20hp/hp%205.png ) ![Blanka: Standing hp 6](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Standing%20hp/hp%206.png )

Standing lk

![Blanka: Standing lk 1](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Standing%20lk/lk%201.png ) ![Blanka: Standing lk 2](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Standing%20lk/lk%202.png ) ![Blanka: Standing lk 3](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Standing%20lk/lk%203.png ) ![Blanka: Standing lk 4](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Standing%20lk/lk%204.png ) ![Blanka: Standing lk 5](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Standing%20lk/lk%205.png ) ![Blanka: Standing lk 6](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Standing%20lk/lk%206.png ) 

Standing lp

![Blanka: Standing lp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Standing%20lp/lp%201.png ) ![Blanka: Standing lp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Standing%20lp/lp%202.png ) ![Blanka: Standing lp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Standing%20lp/lp%203.png ) ![Blanka: Standing lp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Standing%20lp/lp%204.png ) ![Blanka: Standing lp 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Standing%20lp/lp%205.png ) ![Blanka: Standing lp 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Standing%20lp/lp%206.png )

Standing mk

![Blanka: Standing mk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Standing%20mk/mk%201.png ) ![Blanka: Standing mk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Standing%20mk/mk%202.png ) ![Blanka: Standing mk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Standing%20mk/mk%203.png ) ![Blanka: Standing mk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Standing%20mk/mk%204.png ) ![Blanka: Standing mk 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Standing%20mk/mk%205.png ) ![Blanka: Standing mk 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Standing%20mk/mk%206.png )

Standing mp

![Blanka: Standing mp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Standing%20mp/mp%201.png ) ![Blanka: Standing mp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Standing%20mp/mp%202.png ) ![Blanka: Standing mp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Standing%20mp/mp%203.png ) ![Blanka: Standing mp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Standing%20mp/mp%204.png ) ![Blanka: Standing mp 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Standing%20mp/mp%205.png ) 

Unique moves: electric hp

![Blanka: Electic hp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Unique%20moves/Electric%20hp/e%20hp1.png ) ![Blanka: Electic hp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Unique%20moves/Electric%20hp/e%20hp2.png )

Unique moves: electric hk

![Blanka: Electic lp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Unique%20moves/Electric%20lp/e%20lp1.png ) ![Blanka: Electic lp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Unique%20moves/Electric%20lp/e%20lp2.png )

Unique moves: electric mp

![Blanka: Electic mp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Unique%20moves/Electric%20mp/e%20mp%201.png ) ![Blanka: Electic mp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Unique%20moves/Electric%20mp/e%20mp%202.png )

Unique moves: headbutt rock crush

![Blanka: Headbutt rock crush 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Unique%20moves/Headbutt%20Rock%20Crush/h1.png ) ![Blanka: Headbutt rock crush 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Unique%20moves/Headbutt%20Rock%20Crush/h2.png ) ![Blanka: Headbutt rock crush 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Unique%20moves/Headbutt%20Rock%20Crush/h3.png ) ![Blanka: Headbutt rock crush 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Unique%20moves/Headbutt%20Rock%20Crush/h4.png ) ![Blanka: Headbutt rock crush 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Unique%20moves/Headbutt%20Rock%20Crush/h5.png ) ![Blanka: Headbutt rock crush 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Unique%20moves/Headbutt%20Rock%20Crush/h6.png ) ![Blanka: Headbutt rock crush 7]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Unique%20moves/Headbutt%20Rock%20Crush/h7.png ) ![Blanka: Headbutt rock crush 8]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Unique%20moves/Headbutt%20Rock%20Crush/h8.png ) ![Blanka: Headbutt rock crush 9]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Unique%20moves/Headbutt%20Rock%20Crush/h9.png )

Unique moves: Rolling hp

![Blanka: Rolling hp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Unique%20moves/Rolling%20hp/r%20hp1.png )

Unique moves: Rolling lp / mp

![Blanka: Rolling lp / mp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Unique%20moves/Rolling%20lp%20mp/r%20lpmp1.png )

Throw

![Blanka: Throw 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Blanka/Unique%20moves/Throw/t1.png )

#### Chun-Li

Close standing hk

![Chun-Li: Close standing hk 1](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Close%20standing%20hk/cs%20hk1.png ) ![Chun-Li: Close standing hk 2](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Close%20standing%20hk/cs%20hk2.png ) ![Chun-Li: Close standing hk 3](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Close%20standing%20hk/cs%20hk3.png ) ![Chun-Li: Close standing hk 4](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Close%20standing%20hk/cs%20hk4.png ) ![Chun-Li: Close standing hk 5](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Close%20standing%20hk/cs%20hk5.png )

Close standing hp

![Chun-Li: Close standing hp 1](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Close%20standing%20hp/cs%20hp1.png ) ![Chun-Li: Close standing hp 2](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Close%20standing%20hp/cs%20hp2.png ) ![Chun-Li: Close standing hp 3](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Close%20standing%20hp/cs%20hp3.png )

Close standing lk

![Chun-Li: Close standing lk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Close%20standing%20lk/cs%20lk1.png ) ![Chun-Li: Close standing lk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Close%20standing%20lk/cs%20lk2.png ) ![Chun-Li: Close standing lk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Close%20standing%20lk/cs%20lk3.png ) ![Chun-Li: Close standing lk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Close%20standing%20lk/cs%20lk4.png ) ![Chun-Li: Close standing lk 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Close%20standing%20lk/cs%20lk5.png )

Close standing lp

![Chun-Li: Close standing lp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Close%20standing%20lp/cs%20lp1.png ) ![Chun-Li: Close standing lp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Close%20standing%20lp/cs%20lp2.png ) ![Chun-Li: Close standing lp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Close%20standing%20lp/cs%20lp3.png ) ![Chun-Li: Close standing lp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Close%20standing%20lp/cs%20lp4.png ) ![Chun-Li: Close standing lp 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Close%20standing%20lp/cs%20lp5.png )

Close standing mk

![Chun-Li: Close standing mk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Close%20standing%20mk/cs%20mk1.png ) ![Chun-Li: Close standing mk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Close%20standing%20mk/cs%20mk2.png ) ![Chun-Li: Close standing mk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Close%20standing%20mk/cs%20mk3.png ) ![Chun-Li: Close standing mk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Close%20standing%20mk/cs%20mk4.png ) ![Chun-Li: Close standing mk 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Close%20standing%20mk/cs%20mk5.png ) ![Chun-Li: Close standing mk 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Close%20standing%20mk/cs%20mk6.png ) ![Chun-Li: Close standing mk 7]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Close%20standing%20mk/cs%20mk7.png )

Close standing mp

![Chun-Li: Close standing mp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Close%20standing%20mp/cs%20mp1.png ) ![Chun-Li: Close standing mp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Close%20standing%20mp/cs%20mp2.png ) ![Chun-Li: Close standing mp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Close%20standing%20mp/cs%20mp3.png ) ![Chun-Li: Close standing mp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Close%20standing%20mp/cs%20mp4.png ) ![Chun-Li: Close standing mp 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Close%20standing%20mp/cs%20mp5.png )

Crouching hk

![Chun-Li: Crouching hk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Crouching%20hk/c%20hk1.png ) ![Chun-Li: Crouching hk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Crouching%20hk/c%20hk2.png ) ![Chun-Li: Crouching hk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Crouching%20hk/c%20hk3.png ) ![Chun-Li: Crouching hk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Crouching%20hk/c%20hk4.png ) ![Chun-Li: Crouching hk 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Crouching%20hk/c%20hk5.png )

Crouching hp

![Chun-Li: Crouching hp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Crouching%20hp/c%20hp1.png ) ![Chun-Li: Crouching hp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Crouching%20hp/c%20hp2.png ) ![Chun-Li: Crouching hp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Crouching%20hp/c%20hp3.png ) ![Chun-Li: Crouching hp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Crouching%20hp/c%20hp4.png ) ![Chun-Li: Crouching hp 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Crouching%20hp/c%20hp5.png )

Crouching lk

![Chun-Li: Crouching lk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Crouching%20lk/c%20lk1.png ) ![Chun-Li: Crouching lk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Crouching%20lk/c%20lk2.png ) ![Chun-Li: Crouching lk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Crouching%20lk/c%20lk3.png ) ![Chun-Li: Crouching lk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Crouching%20lk/c%20lk4.png ) ![Chun-Li: Crouching lk 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Crouching%20lk/c%20lk5.png )

Crouching lp

![Chun-Li: Crouching lp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Crouching%20lp/c%20lp1.png ) ![Chun-Li: Crouching lp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Crouching%20lp/c%20lp2.png ) ![Chun-Li: Crouching lp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Crouching%20lp/c%20lp3.png ) ![Chun-Li: Crouching lp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Crouching%20lp/c%20lp4.png ) ![Chun-Li: Crouching lp 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Crouching%20lp/c%20lp5.png )

Crouching mk

![Chun-Li: Crouching lp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Crouching%20mk/c%20mk1.png ) ![Chun-Li: Crouching lp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Crouching%20mk/c%20mk2.png ) ![Chun-Li: Crouching lp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Crouching%20mk/c%20mk3.png )

Crouching mp

![Chun-Li: Crouching lp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Crouching%20mp/c%20mp1.png ) ![Chun-Li: Crouching lp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Crouching%20mp/c%20mp2.png ) ![Chun-Li: Crouching lp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Crouching%20mp/c%20mp3.png ) ![Chun-Li: Crouching lp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Crouching%20mp/c%20mp4.png ) ![Chun-Li: Crouching lp 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Crouching%20mp/c%20mp5.png )

Diagonal Jumping hp

![Chun-Li: Diagonal Jumping hp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Diagonal%20Jumping%20hp/d%20j%20hp1.png ) ![Chun-Li: Diagonal Jumping hp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Diagonal%20Jumping%20hp/d%20j%20hp2.png ) ![Chun-Li: Diagonal Jumping hp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Diagonal%20Jumping%20hp/d%20j%20hp3.png ) ![Chun-Li: Diagonal Jumping hp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Diagonal%20Jumping%20hp/d%20j%20hp4.png ) ![Chun-Li: Diagonal Jumping hp 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Diagonal%20Jumping%20hp/d%20j%20hp5.png ) ![Chun-Li: Diagonal Jumping hp 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Diagonal%20Jumping%20hp/d%20j%20hp6.png )

Diagonal jumping hk

![Chun-Li: Diagonal Jumping hk 1](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Diagonal%20jumping%20hk/d%20j%20hk1.png) ![Chun-Li: Diagonal Jumping hk 2](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Diagonal%20jumping%20hk/d%20j%20hk2.png) ![Chun-Li: Diagonal Jumping hk 3](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Diagonal%20jumping%20hk/d%20j%20hk3.png) ![Chun-Li: Diagonal Jumping hk 4](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Diagonal%20jumping%20hk/d%20j%20hk4.png) ![Chun-Li: Diagonal Jumping hk 5](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Diagonal%20jumping%20hk/d%20j%20hk5.png) ![Chun-Li: Diagonal Jumping hk 6](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Diagonal%20jumping%20hk/d%20j%20hk6.png) ![Chun-Li: Diagonal Jumping hk 7](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Diagonal%20jumping%20hk/d%20j%20hk7.png)

Diagonal jumpin lk

![Chun-Li: Diagonal Jumping lk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Diagonal%20jumping%20lk/d%20j%20lk1.png ) ![Chun-Li: Diagonal Jumping lk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Diagonal%20jumping%20lk/d%20j%20lk2.png ) ![Chun-Li: Diagonal Jumping lk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Diagonal%20jumping%20lk/d%20j%20lk3.png )

Diagonal jumping lp

![Chun-Li: Diagonal Jumping lp 1](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Diagonal%20jumping%20lp/d%20j%20lp1.png ) ![Chun-Li: Diagonal Jumping lp 2](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Diagonal%20jumping%20lp/d%20j%20lp2.png ) ![Chun-Li: Diagonal Jumping lp 3](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Diagonal%20jumping%20lp/d%20j%20lp3.png )

Diagonal jumping mk

![Chun-Li: Diagonal Jumping mk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Diagonal%20jumping%20mk/d%20j%20mk1.png ) ![Chun-Li: Diagonal Jumping mk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Diagonal%20jumping%20mk/d%20j%20mk2.png ) ![Chun-Li: Diagonal Jumping mk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Diagonal%20jumping%20mk/d%20j%20mk3.png ) ![Chun-Li: Diagonal Jumping mk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Diagonal%20jumping%20mk/d%20j%20mk4.png ) ![Chun-Li: Diagonal Jumping mk 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Diagonal%20jumping%20mk/d%20j%20mk5.png )

Diagonal jumping mp

![Chun-Li: Diagonal Jumping mp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Diagonal%20jumping%20mp/d%20j%20mp1.png ) ![Chun-Li: Diagonal Jumping mp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Diagonal%20jumping%20mp/d%20j%20mp2.png ) ![Chun-Li: Diagonal Jumping mp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Diagonal%20jumping%20mp/d%20j%20mp3.png ) ![Chun-Li: Diagonal Jumping mp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Diagonal%20jumping%20mp/d%20j%20mp4.png ) ![Chun-Li: Diagonal Jumping mp 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Diagonal%20jumping%20mp/d%20j%20mp5.png ) ![Chun-Li: Diagonal Jumping mp 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Diagonal%20jumping%20mp/d%20j%20mp6.png )

Miscelanious animations: Crouching reel

![Chun-Li: Crouching reel 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Misc%20animations/Crouching%20reel/cr1.png ) ![Chun-Li: Crouching reel 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Misc%20animations/Crouching%20reel/cr2.png ) ![Chun-Li: Crouching reel 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Misc%20animations/Crouching%20reel/cr3.png ) ![Chun-Li: Crouching reel 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Misc%20animations/Crouching%20reel/cr4.png )

Miscelanious animations: Dizzy

![Chun-Li: Dizzy 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Misc%20animations/Dizzy/d1.png ) ![Chun-Li: Dizzy 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Misc%20animations/Dizzy/d2.png ) ![Chun-Li: Dizzy 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Misc%20animations/Dizzy/d3.png ) ![Chun-Li: Dizzy 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Misc%20animations/Dizzy/d4.png )

Miscelanious animations: Standing gut reel

![Chun-Li: Standing Gut Reel 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Misc%20animations/Standing%20gut%20reel/sgr1.png ) ![Chun-Li: Standing Gut Reel 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Misc%20animations/Standing%20gut%20reel/sgr2.png ) ![Chun-Li: Standing Gut Reel 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Misc%20animations/Standing%20gut%20reel/sgr3.png ) ![Chun-Li: Standing Gut Reel 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Misc%20animations/Standing%20gut%20reel/sgr4.png )

Miscelanious animation: Standing reel

![Chun-Li: Standing reel 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Misc%20animations/Standing%20reel/sr1.png ) ![Chun-Li: Standing reel 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Misc%20animations/Standing%20reel/sr2.png ) ![Chun-Li: Standing reel 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Misc%20animations/Standing%20reel/sr3.png ) ![Chun-Li: Standing reel 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Misc%20animations/Standing%20reel/sr4.png )

Miscelanious animations: walk

![Chun-Li: Walking backwards]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Misc%20animations/Walk/back.png ) ![Chun-Li: Crouching]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Misc%20animations/Walk/crouch.png ) ![Chun-Li: Neutral]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Misc%20animations/Walk/neutral.png ) ![Chun-Li: Walking forwards]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Misc%20animations/Walk/walk.png )

Neutral jumping lk

![Chun-Li: Neutral jumping lk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Neutral%20Jumping%20lk/n%20j%20lk1.png ) ![Chun-Li: Neutral jumping lk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Neutral%20Jumping%20lk/n%20j%20lk2.png ) ![Chun-Li: Neutral jumping lk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Neutral%20Jumping%20lk/n%20j%20lk3.png )

Neutral jumping lp

![Chun-Li: Neutral Jumping lp 1](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Neutral%20Jumping%20lp/n%20j%20lp1.png ) ![Chun-Li: Neutral Jumping lp 2](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Neutral%20Jumping%20lp/n%20j%20lp2.png ) ![Chun-Li: Neutral Jumping lp 3](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Neutral%20Jumping%20lp/n%20j%20lp3.png ) ![Chun-Li: Neutral Jumping lp 4](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Neutral%20Jumping%20lp/n%20j%20lp4.png )

Neutral Jumping mk

![Chun-Li: Neutral Jumping mk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Neutral%20jumping%20mk/n%20j%20mk1.png ) ![Chun-Li: Neutral Jumping mk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Neutral%20jumping%20mk/n%20j%20mk2.png ) ![Chun-Li: Neutral Jumping mk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Neutral%20jumping%20mk/n%20j%20mk3.png ) ![Chun-Li: Neutral Jumping mk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Neutral%20jumping%20mk/n%20j%20mk4.png ) ![Chun-Li: Neutral Jumping mk 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Neutral%20jumping%20mk/n%20j%20mk5.png )

Neutral Jumping mp:

![Chun-Li: Neutral Jumping mp 1](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Neutral%20Jumping%20mp/n%20j%20mp1.png ) ![Chun-Li: Neutral Jumping mp 2](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Neutral%20Jumping%20mp/n%20j%20mp2.png ) ![Chun-Li: Neutral Jumping mp 3](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Neutral%20Jumping%20mp/n%20j%20mp3.png ) ![Chun-Li: Neutral Jumping mp 4](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Neutral%20Jumping%20mp/n%20j%20mp4.png ) ![Chun-Li: Neutral Jumping mp 5](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Neutral%20Jumping%20mp/n%20j%20mp5.png ) ![Chun-Li: Neutral Jumping mp 6](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Neutral%20Jumping%20mp/n%20j%20mp6.png ) ![Chun-Li: Neutral Jumping mp 7](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Neutral%20Jumping%20mp/n%20j%20mp7.png ) ![Chun-Li: Neutral Jumping mp 8](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Neutral%20Jumping%20mp/n%20j%20mp8.png )

Neutral Jumping hk

![Chun-Li: Neutral Jumping hk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Neutral%20jumping%20hk/n%20j%20hk2.png ) ![Chun-Li: Neutral Jumping hk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Neutral%20jumping%20hk/n%20j%20hk2.png ) ![Chun-Li: Neutral Jumping hk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Neutral%20jumping%20hk/n%20j%20hk3.png ) ![Chun-Li: Neutral Jumping hk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Neutral%20jumping%20hk/n%20j%20hk4.png ) ![Chun-Li: Neutral Jumping hk 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Neutral%20jumping%20hk/n%20j%20hk5.png ) ![Chun-Li: Neutral Jumping hk 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Neutral%20jumping%20hk/n%20j%20hk6.png ) ![Chun-Li: Neutral Jumping hk 7]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Neutral%20jumping%20hk/n%20j%20hk7.png ) ![Chun-Li: Neutral Jumping hk 8]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Neutral%20jumping%20hk/n%20j%20hk8.png )

Neutral jumping hp

![Chun-Li: Neutral Jumping hp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Neutral%20jumping%20hp/n%20j%20hp1.png ) ![Chun-Li: Neutral Jumping hp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Neutral%20jumping%20hp/n%20j%20hp2.png ) ![Chun-Li: Neutral Jumping hp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Neutral%20jumping%20hp/n%20j%20hp3.png ) ![Chun-Li: Neutral Jumping hp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Neutral%20jumping%20hp/n%20j%20hp4.png ) ![Chun-Li: Neutral Jumping hp 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Neutral%20jumping%20hp/n%20j%20hp5.png ) ![Chun-Li: Neutral Jumping hp 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Neutral%20jumping%20hp/n%20j%20hp6.png ) ![Chun-Li: Neutral Jumping hp 7]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Neutral%20jumping%20hp/n%20j%20hp7.png ) ![Chun-Li: Neutral Jumping hp 8]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Neutral%20jumping%20hp/n%20j%20hp8.png )

Standing hk

![Chun-Li: Standing hk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Standing%20hk/hk1.png ) ![Chun-Li: Standing hk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Standing%20hk/hk2.png ) ![Chun-Li: Standing hk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Standing%20hk/hk3.png ) ![Chun-Li: Standing hk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Standing%20hk/hk4.png ) ![Chun-Li: Standing hk 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Standing%20hk/hk5.png ) ![Chun-Li: Standing hk 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Standing%20hk/hk6.png )

Standing hp

![Chun-Li: Standing hp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Standing%20hp/hp1.png ) ![Chun-Li: Standing hp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Standing%20hp/hp2.png ) ![Chun-Li: Standing hp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Standing%20hp/hp3.png ) ![Chun-Li: Standing hp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Standing%20hp/hp4.png ) ![Chun-Li: Standing hp 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Standing%20hp/hp5.png ) ![Chun-Li: Standing hp 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Standing%20hp/hp6.png )

Standing lk

![Chun-Li: Standing lk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Standing%20lk/lk1.png ) ![Chun-Li: Standing lk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Standing%20lk/lk2.png ) ![Chun-Li: Standing lk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Standing%20lk/lk3.png ) ![Chun-Li: Standing lk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Standing%20lk/lk4.png ) ![Chun-Li: Standing lk 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Standing%20lk/lk5.png )

Standing lp

![Chun-Li: Standing lp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Standing%20lp/lp1.png ) ![Chun-Li: Standing lp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Standing%20lp/lp2.png ) ![Chun-Li: Standing lp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Standing%20lp/lp3.png ) ![Chun-Li: Standing lp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Standing%20lp/lp4.png ) ![Chun-Li: Standing lp 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Standing%20lp/lp5.png )

Standing mk

![Chun-Li: Standing mk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Standing%20mk/mk1.png ) ![Chun-Li: Standing mk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Standing%20mk/mk2.png ) ![Chun-Li: Standing mk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Standing%20mk/mk3.png ) ![Chun-Li: Standing mk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Standing%20mk/mk4.png ) ![Chun-Li: Standing mk 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Standing%20mk/mk5.png )

Standing mp

![Chun-Li: Standing mp1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Standing%20mp/mp1.png ) ![Chun-Li: Standing mp2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Standing%20mp/mp2.png ) ![Chun-Li: Standing mp3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Standing%20mp/mp3.png ) ![Chun-Li: Standing mp4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Standing%20mp/mp4.png ) ![Chun-Li: Standing mp5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Standing%20mp/mp5.png )

Unique moves: head stomp

![Chun-Li: Head Stomp 1](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Head%20stomp/hs1.png ) ![Chun-Li: Head Stomp 2](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Head%20stomp/hs2.png ) ![Chun-Li: Head Stomp 3](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Head%20stomp/hs3.png )

Hyakurrestu Kyaku cycle

![Chun-Li: Hyakurretsu Kyaku Cycle 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Hyakurretsu%20Kyaku%20cycle/hkc1.png ) ![Chun-Li: Hyakurretsu Kyaku Cycle 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Hyakurretsu%20Kyaku%20cycle/hkc2.png ) ![Chun-Li: Hyakurretsu Kyaku Cycle 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Hyakurretsu%20Kyaku%20cycle/hkc3.png ) ![Chun-Li: Hyakurretsu Kyaku Cycle 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Hyakurretsu%20Kyaku%20cycle/hkc4.png ) ![Chun-Li: Hyakurretsu Kyaku Cycle 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Hyakurretsu%20Kyaku%20cycle/hkc5.png ) ![Chun-Li: Hyakurretsu Kyaku Cycle 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Hyakurretsu%20Kyaku%20cycle/hkc6.png ) ![Chun-Li: Hyakurretsu Kyaku Cycle 7]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Hyakurretsu%20Kyaku%20cycle/hkc7.png ) ![Chun-Li: Hyakurretsu Kyaku Cycle 8]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Hyakurretsu%20Kyaku%20cycle/hkc8.png )

Hyakurretsu Cycle Recovery

![Chun-Li: Hyakurretsu Kyaku Recovery 1](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Hyakurretsu%20Kyaku%20recovery/hkr1.png ) ![Chun-Li: Hyakurretsu Kyaku Recovery 2](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Hyakurretsu%20Kyaku%20recovery/hkr2.png )

Hyakurrestu Kyaku Startup

![Chun-Li: Hyakurretsu Kyaku Startup 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Hyakurretsu%20Kyaku%20startup/shk1.png ) ![Chun-Li: Hyakurretsu Kyaku Startup 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Hyakurretsu%20Kyaku%20startup/shk2.png )

Spinning Bird Kick recovery forward

![Chun-Li: Spinning Brid Kick recovery forward 1](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Spinning%20Bird%20Kick%20recovery%20forward/sbkrf1.png ) ![Chun-Li: Spinning Bird Kick recovery forward 2](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Spinning%20Bird%20Kick%20recovery%20forward/sbkrf2.png ) ![Chun-Li: Spinning Bird Kick recovery forward 3](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Spinning%20Bird%20Kick%20recovery%20forward/sbkrf3.png ) ![Chun-Li: Spinning Bird Kick recovery forward 4](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Spinning%20Bird%20Kick%20recovery%20forward/sbkrf4.png ) ![Chun-Li: Spinning Bird Kick recovery forward 5](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Spinning%20Bird%20Kick%20recovery%20forward/sbkrf5.png ) ![Chun-Li: Spinning Bird Kick recovery forward 6](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Spinning%20Bird%20Kick%20recovery%20forward/sbkrf6.png ) ![Chun-Li: Spinning Bird Kick recovery forward 7](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Spinning%20Bird%20Kick%20recovery%20forward/sbkrf7.png )

Spinning Bird Kick recovery roundhouse

![Chun-Li: Spinning Bird Kick recovery roundhouse 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Spinning%20Bird%20Kick%20recovery%20roundhouse/sbkrr1.png ) ![Chun-Li: Spinning Bird Kick recovery roundhouse 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Spinning%20Bird%20Kick%20recovery%20roundhouse/sbkrr2.png ) ![Chun-Li: Spinning Bird Kick recovery roundhouse 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Spinning%20Bird%20Kick%20recovery%20roundhouse/sbkrr3.png ) ![Chun-Li: Spinning Bird Kick recovery roundhouse 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Spinning%20Bird%20Kick%20recovery%20roundhouse/sbkrr4.png ) ![Chun-Li: Spinning Bird Kick recovery roundhouse 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Spinning%20Bird%20Kick%20recovery%20roundhouse/sbkrr5.png ) ![Chun-Li: Spinning Bird Kick recovery roundhouse 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Spinning%20Bird%20Kick%20recovery%20roundhouse/sbkrr6.png ) ![Chun-Li: Spinning Bird Kick recovery roundhouse 7]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Spinning%20Bird%20Kick%20recovery%20roundhouse/sbkrr7.png )

Spinning Bird Kick Recovery Short

![Chun-Li: Spinning Bird Kick recovery short 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Spinning%20Bird%20Kick%20recovery%20short/sbkrs1.png ) ![Chun-Li: Spinning Bird Kick recovery short 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Spinning%20Bird%20Kick%20recovery%20short/sbkrs2.png ) ![Chun-Li: Spinning Bird Kick recovery short 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Spinning%20Bird%20Kick%20recovery%20short/sbkrs3.png ) ![Chun-Li: Spinning Bird Kick recovery short 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Spinning%20Bird%20Kick%20recovery%20short/sbkrs4.png ) ![Chun-Li: Spinning Bird Kick recovery short 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Spinning%20Bird%20Kick%20recovery%20short/sbkrs5.png ) ![Chun-Li: Spinning Bird Kick recovery short 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Spinning%20Bird%20Kick%20recovery%20short/sbkrs6.png ) ![Chun-Li: Spinning Bird Kick recovery short 7]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Spinning%20Bird%20Kick%20recovery%20short/sbkrs7.png )

Spinning Bird Kick active hk

![Chun-Li: Spinning Bird Kick active hk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Spinning%20Brid%20Kick%20active%20hk/sbka%20hk1.png ) ![Chun-Li: Spinning Bird Kick active hk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Spinning%20Brid%20Kick%20active%20hk/sbka%20hk2.png ) ![Chun-Li: Spinning Bird Kick active hk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Spinning%20Brid%20Kick%20active%20hk/sbka%20hk3.png ) ![Chun-Li: Spinning Bird Kick active hk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Spinning%20Brid%20Kick%20active%20hk/sbka%20hk4.png ) ![Chun-Li: Spinning Bird Kick active hk 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Spinning%20Brid%20Kick%20active%20hk/sbka%20hk5.png ) ![Chun-Li: Spinning Bird Kick active hk 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Spinning%20Brid%20Kick%20active%20hk/sbka%20hk6.png ) ![Chun-Li: Spinning Bird Kick active hk 7]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Spinning%20Brid%20Kick%20active%20hk/sbka%20hk7.png ) ![Chun-Li: Spinning Bird Kick active hk 8]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Spinning%20Brid%20Kick%20active%20hk/sbka%20hk8.png ) ![Chun-Li: Spinning Bird Kick active hk 9]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Spinning%20Brid%20Kick%20active%20hk/sbka%20hk9.png ) ![Chun-Li: Spinning Bird Kick active hk 10]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Spinning%20Brid%20Kick%20active%20hk/sbka%20hk10.png ) ![Chun-Li: Spinning Bird Kick active hk 11]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Spinning%20Brid%20Kick%20active%20hk/sbka%20hk11.png ) ![Chun-Li: Spinning Bird Kick active hk 12]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Spinning%20Brid%20Kick%20active%20hk/sbka%20hk12.png ) ![Chun-Li: Spinning Bird Kick active hk 13]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Spinning%20Brid%20Kick%20active%20hk/sbka%20hk13.png ) ![Chun-Li: Spinning Bird Kick active hk 14]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Spinning%20Brid%20Kick%20active%20hk/sbka%20hk14.png ) ![Chun-Li: Spinning Bird Kick active hk 15]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Spinning%20Brid%20Kick%20active%20hk/sbka%20hk15.png ) ![Chun-Li: Spinning Bird Kick active hk 16]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Spinning%20Brid%20Kick%20active%20hk/sbka%20hk16.png )

Spinning Bird Kick active lk

![Chun-Li: Spinning Bird Kick active lk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Spinning%20Brid%20Kick%20active%20lk/sbka%20lk1.png ) ![Chun-Li: Spinning Bird Kick active lk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Spinning%20Brid%20Kick%20active%20lk/sbka%20lk2.png ) ![Chun-Li: Spinning Bird Kick active lk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Spinning%20Brid%20Kick%20active%20lk/sbka%20lk3.png ) ![Chun-Li: Spinning Bird Kick active lk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Spinning%20Brid%20Kick%20active%20lk/sbka%20lk4.png ) ![Chun-Li: Spinning Bird Kick active lk 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Spinning%20Brid%20Kick%20active%20lk/sbka%20lk5.png ) ![Chun-Li: Spinning Bird Kick active lk 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Spinning%20Brid%20Kick%20active%20lk/sbka%20lk6.png ) ![Chun-Li: Spinning Bird Kick active lk 7]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Spinning%20Brid%20Kick%20active%20lk/sbka%20lk7.png ) ![Chun-Li: Spinning Bird Kick active lk 8]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Spinning%20Brid%20Kick%20active%20lk/sbka%20lk8.png ) ![Chun-Li: Spinning Bird Kick active lk 9]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Spinning%20Brid%20Kick%20active%20lk/sbka%20lk9.png ) ![Chun-Li: Spinning Bird Kick active lk 10]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Spinning%20Brid%20Kick%20active%20lk/sbka%20lk10.png ) ![Chun-Li: Spinning Bird Kick active lk 11]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Spinning%20Brid%20Kick%20active%20lk/sbka%20lk11.png ) ![Chun-Li: Spinning Bird Kick active lk 12]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Spinning%20Brid%20Kick%20active%20lk/sbka%20lk12.png ) ![Chun-Li: Spinning Bird Kick active lk 13]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Spinning%20Brid%20Kick%20active%20lk/sbka%20lk13.png ) ![Chun-Li: Spinning Bird Kick active lk 14]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Spinning%20Brid%20Kick%20active%20lk/sbka%20lk14.png ) ![Chun-Li: Spinning Bird Kick active lk 15]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Spinning%20Brid%20Kick%20active%20lk/sbka%20lk15.png ) ![Chun-Li: Spinning Bird Kick active lk 16]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Spinning%20Brid%20Kick%20active%20lk/sbka%20lk16.png )

Spinning Bird Kick active mk

![Chun-Li: Spinning Bird Kick active mk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Spinning%20Brid%20Kick%20active%20mk/sbka%20mk1.png ) ![Chun-Li: Spinning Bird Kick active mk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Spinning%20Brid%20Kick%20active%20mk/sbka%20mk2.png ) ![Chun-Li: Spinning Bird Kick active mk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Spinning%20Brid%20Kick%20active%20mk/sbka%20mk3.png ) ![Chun-Li: Spinning Bird Kick active mk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Spinning%20Brid%20Kick%20active%20mk/sbka%20mk4.png ) ![Chun-Li: Spinning Bird Kick active mk 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Spinning%20Brid%20Kick%20active%20mk/sbka%20mk5.png ) ![Chun-Li: Spinning Bird Kick active mk 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Spinning%20Brid%20Kick%20active%20mk/sbka%20mk6.png ) ![Chun-Li: Spinning Bird Kick active mk 7]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Spinning%20Brid%20Kick%20active%20mk/sbka%20mk7.png ) ![Chun-Li: Spinning Bird Kick active mk 8]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Spinning%20Brid%20Kick%20active%20mk/sbka%20mk8.png ) ![Chun-Li: Spinning Bird Kick active mk 9]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Spinning%20Brid%20Kick%20active%20mk/sbka%20mk9.png ) ![Chun-Li: Spinning Bird Kick active mk 10]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Spinning%20Brid%20Kick%20active%20mk/sbka%20mk10.png ) ![Chun-Li: Spinning Bird Kick active mk 11]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Spinning%20Brid%20Kick%20active%20mk/sbka%20mk11.png ) ![Chun-Li: Spinning Bird Kick active mk 12]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Spinning%20Brid%20Kick%20active%20mk/sbka%20mk12.png ) ![Chun-Li: Spinning Bird Kick active mk 13]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Spinning%20Brid%20Kick%20active%20mk/sbka%20mk13.png ) ![Chun-Li: Spinning Bird Kick active mk 14]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Spinning%20Brid%20Kick%20active%20mk/sbka%20mk14.png ) ![Chun-Li: Spinning Bird Kick active mk 15]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Spinning%20Brid%20Kick%20active%20mk/sbka%20mk15.png ) ![Chun-Li: Spinning Bird Kick active mk 16]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Spinning%20Brid%20Kick%20active%20mk/sbka%20mk16.png )

Spinning Bird Kick startup

![Chun-Li: Spinning Bird Kick startup 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Spinning%20Brid%20Kick%20startup/sbks1.png ) ![Chun-Li: Spinning Bird Kick startup 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Spinning%20Brid%20Kick%20startup/sbks2.png ) ![Chun-Li: Spinning Bird Kick startup 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Spinning%20Brid%20Kick%20startup/sbks3.png ) ![Chun-Li: Spinning Bird Kick startup 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Spinning%20Brid%20Kick%20startup/sbks4.png ) ![Chun-Li: Spinning Bird Kick startup 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Spinning%20Brid%20Kick%20startup/sbks5.png ) ![Chun-Li: Spinning Bird Kick startup 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Spinning%20Brid%20Kick%20startup/sbks6.png ) ![Chun-Li: Spinning Bird Kick startup 7]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Spinning%20Brid%20Kick%20startup/sbks7.png )

Throw:

![Chun-Li: Throw 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Throw/throw%20koshuu%20tou.png ) ![Chun-Li: Throw 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Chun-Li/Unique%20moves/Throw/throw%20ryuusei%20raku.png )

#### Dhalsim

Close crouching lk

![Dhalsim: Close crouching lk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Close%20crouching%20lk/cc%20lk1.png ) ![Dhalsim: Close crouching lk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Close%20crouching%20lk/cc%20lk2.png ) ![Dhalsim: Close crouching lk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Close%20crouching%20lk/cc%20lk3.png )

Close crouching lp

![Dhalsim: Close crouching lp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Close%20crouching%20lp/cc%20lp1.png ) ![Dhalsim: Close crouching lp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Close%20crouching%20lp/cc%20lp2.png ) ![Dhalsim: Close crouching lp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Close%20crouching%20lp/cc%20lp3.png )

Close crouching mk

![Dhalsim: Close crouching mk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Close%20crouching%20mk/cc%20mk1.png ) ![Dhalsim: Close crouching mk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Close%20crouching%20mk/cc%20mk2.png ) ![Dhalsim: Close crouching mk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Close%20crouching%20mk/cc%20mk3.png )



Close crouching mp

![Dhalsim: Close crouching mp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Close%20crouching%20mp/cc%20mp1.png ) ![Dhalsim: Close crouching mp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Close%20crouching%20mp/cc%20mp2.png ) ![Dhalsim: Close crouching mp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Close%20crouching%20mp/cc%20mp3.png )

Close standing hk

![Dhalsim: Close standing hk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Close%20standing%20hk/cs%20hk1.png ) ![Dhalsim: Close standing hk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Close%20standing%20hk/cs%20hk2.png ) ![Dhalsim: Close standing hk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Close%20standing%20hk/cs%20hk3.png ) ![Dhalsim: Close standing hk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Close%20standing%20hk/cs%20hk4.png ) ![Dhalsim: Close standing hk 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Close%20standing%20hk/cs%20hk5.png ) ![Dhalsim: Close standing hk 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Close%20standing%20hk/cs%20hk6.png ) ![Dhalsim: Close standing hk 7]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Close%20standing%20hk/cs%20hk7.png )

Close standing hp

![Dhalsim: Close standing hp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Close%20standing%20hp/cs%20hp1.png ) ![Dhalsim: Close standing hp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Close%20standing%20hp/cs%20hp2.png ) ![Dhalsim: Close standing hp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Close%20standing%20hp/cs%20hp3.png ) ![Dhalsim: Close standing hp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Close%20standing%20hp/cs%20hp4.png ) ![Dhalsim: Close standing hp 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Close%20standing%20hp/cs%20hp5.png ) ![Dhalsim: Close standing hp 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Close%20standing%20hp/cs%20hp6.png )

Close standing lk

![Dhalsim: Close standing lk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Close%20standing%20lk/cs%20lk1.png ) ![Dhalsim: Close standing lk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Close%20standing%20lk/cs%20lk2.png ) ![Dhalsim: Close standing lk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Close%20standing%20lk/cs%20lk3.png )

Close standing lp

![Dhalsim: Close standing lp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Close%20standing%20lp/cs%20lp1.png ) ![Dhalsim: Close standing lp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Close%20standing%20lp/cs%20lp2.png ) ![Dhalsim: Close standing lp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Close%20standing%20lp/cs%20lp3.png ) ![Dhalsim: Close standing lp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Close%20standing%20lp/cs%20lp4.png )

Close standing mk

![Dhalsim: Close standing mk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Close%20standing%20mk/cs%20mk1.png ) ![Dhalsim: Close standing mk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Close%20standing%20mk/cs%20mk2.png ) ![Dhalsim: Close standing mk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Close%20standing%20mk/cs%20mk3.png )

Close standing mp

![Dhalsim: Close standing mp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Close%20standing%20mp/cs%20mp1.png ) ![Dhalsim: Close standing mp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Close%20standing%20mp/cs%20mp2.png ) ![Dhalsim: Close standing mp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Close%20standing%20mp/cs%20mp3.png ) ![Dhalsim: Close standing mp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Close%20standing%20mp/cs%20mp4.png ) ![Dhalsim: Close standing mp 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Close%20standing%20mp/cs%20mp5.png )

Crouching hk

![Dhalsim: Crouching hk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Crouching%20hk/c%20hk1.png ) ![Dhalsim: Crouching hk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Crouching%20hk/c%20hk2.png ) ![Dhalsim: Crouching hk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Crouching%20hk/c%20hk3.png ) ![Dhalsim: Crouching hk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Crouching%20hk/c%20hk4.png ) ![Dhalsim: Crouching hk 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Crouching%20hk/c%20hk5.png )

Crouching hp

![Dhalsim: Crouching hp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Crouching%20hp/c%20hp1.png ) ![Dhalsim: Crouching hp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Crouching%20hp/c%20hp2.png ) ![Dhalsim: Crouching hp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Crouching%20hp/c%20hp3.png ) ![Dhalsim: Crouching hp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Crouching%20hp/c%20hp4.png ) ![Dhalsim: Crouching hp 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Crouching%20hp/c%20hp5.png ) ![Dhalsim: Crouching hp 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Crouching%20hp/c%20hp6.png )

Crouching lk

![Dhalsim: Crouching lk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Crouching%20lk/c%20lk1.png ) ![Dhalsim: Crouching lk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Crouching%20lk/c%20lk2.png ) ![Dhalsim: Crouching lk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Crouching%20lk/c%20lk3.png ) ![Dhalsim: Crouching lk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Crouching%20lk/c%20lk4.png )

Crouching lp

![Dhalsim: Crouching lp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Crouching%20lp/c%20lp1.png ) ![Dhalsim: Crouching lp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Crouching%20lp/c%20lp2.png ) ![Dhalsim: Crouching lp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Crouching%20lp/c%20lp3.png ) ![Dhalsim: Crouching lp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Crouching%20lp/c%20lp4.png ) ![Dhalsim: Crouching lp 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Crouching%20lp/c%20lp5.png ) ![Dhalsim: Crouching lp 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Crouching%20lp/c%20lp6.png )

Crouching mk

![Dhalsim: Crouching mk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Crouching%20mk/c%20mk1.png ) ![Dhalsim: Crouching mk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Crouching%20mk/c%20mk2.png ) ![Dhalsim: Crouching mk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Crouching%20mk/c%20mk3.png ) ![Dhalsim: Crouching mk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Crouching%20mk/c%20mk4.png )

Crouching mp

![Dhalsim: Crouching mp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Crouching%20mp/c%20mp1.png ) ![Dhalsim: Crouching mp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Crouching%20mp/c%20mp2.png ) ![Dhalsim: Crouching mp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Crouching%20mp/c%20mp3.png ) ![Dhalsim: Crouching mp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Crouching%20mp/c%20mp4.png ) ![Dhalsim: Crouching mp 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Crouching%20mp/c%20mp5.png ) ![Dhalsim: Crouching mp 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Crouching%20mp/c%20mp6.png )

Miscelanious animations: Crouching reel

![Dhalsim: Crouching reel 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Misc%20animations/Crouching%20reel/cr1.png ) ![Dhalsim: Crouching reel 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Misc%20animations/Crouching%20reel/cr2.png )

Miscelanious animations: Dizzy

![Dhalsim: Dizzy 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Misc%20animations/Dizzy/d1.png ) ![Dhalsim: Dizzy 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Misc%20animations/Dizzy/d2.png ) ![Dhalsim: Dizzy 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Misc%20animations/Dizzy/d3.png )

Miscelanious animations: Standing gut reel

![Dhalsim: Standing gut reel 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Misc%20animations/Standing%20gut%20reel/sgr1.png ) ![Dhalsim: Standing gut reel 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Misc%20animations/Standing%20gut%20reel/sgr2.png ) ![Dhalsim: Standing gut reel 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Misc%20animations/Standing%20gut%20reel/sgr3.png ) ![Dhalsim: Standing gut reel 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Misc%20animations/Standing%20gut%20reel/sgr4.png )

Miscelanious animations: Standing reel

![Dhalsim: Standing reel 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Misc%20animations/Standing%20reel/sr1.png ) ![Dhalsim: Standing reel 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Misc%20animations/Standing%20reel/sr2.png ) ![Dhalsim: Standing reel 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Misc%20animations/Standing%20reel/sr3.png ) ![Dhalsim: Standing reel 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Misc%20animations/Standing%20reel/sr4.png )

Miscelanious animations: Walk

![Dhalsim: Walk Backwards]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Misc%20animations/Walk/back.png ) ![Dhalsim: Neutral]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Misc%20animations/Walk/neutral.png ) ![Dhalsim: Walk Forwards]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Misc%20animations/Walk/forward.png ) ![Dhalsim: Crouch]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Misc%20animations/Walk/crouch.png )

Neutral Diagonal Jumping lk

![Dhalsim: Neutral Diagonal Jumping lk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Neutral%20Diagonal%20Jumping%20lk/nd%20j%20lk1.png ) ![Dhalsim: Neutral Diagonal Jumping lk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Neutral%20Diagonal%20Jumping%20lk/nd%20j%20lk2.png ) ![Dhalsim: Neutral Diagonal Jumping lk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Neutral%20Diagonal%20Jumping%20lk/nd%20j%20lk3.png ) ![Dhalsim: Neutral Diagonal Jumping lk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Neutral%20Diagonal%20Jumping%20lk/nd%20j%20lk4.png ) ![Dhalsim: Neutral Diagonal Jumping lk 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Neutral%20Diagonal%20Jumping%20lk/nd%20j%20lk5.png )

Neutral Diagonal Jumping lp

![Dhalsim: Neutral Diagonal Jumping lp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Neutral%20Diagonal%20Jumping%20lp/nd%20j%20lp1.png ) ![Dhalsim: Neutral Diagonal Jumping lp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Neutral%20Diagonal%20Jumping%20lp/nd%20j%20lp2.png ) ![Dhalsim: Neutral Diagonal Jumping lp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Neutral%20Diagonal%20Jumping%20lp/nd%20j%20lp3.png ) ![Dhalsim: Neutral Diagonal Jumping lp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Neutral%20Diagonal%20Jumping%20lp/nd%20j%20lp4.png ) ![Dhalsim: Neutral Diagonal Jumping lp 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Neutral%20Diagonal%20Jumping%20lp/nd%20j%20lp5.png )

Neutral Diagonal Jumping mp

![Dhalsim: Neutral Diagonal Jumping mp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Neutral%20Diagonal%20Jumping%20mp/nd%20j%20mp1.png ) ![Dhalsim: Neutral Diagonal Jumping mp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Neutral%20Diagonal%20Jumping%20mp/nd%20j%20mp2.png ) ![Dhalsim: Neutral Diagonal Jumping mp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Neutral%20Diagonal%20Jumping%20mp/nd%20j%20mp3.png ) ![Dhalsim: Neutral Diagonal Jumping mp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Neutral%20Diagonal%20Jumping%20mp/nd%20j%20mp4.png ) ![Dhalsim: Neutral Diagonal Jumping mp 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Neutral%20Diagonal%20Jumping%20mp/nd%20j%20mp5.png )

Neutral Diagonal Jumping hk

![Dhalsim: Neutral Diagonal Jumping hk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Neutral%20diagonal%20jumping%20hk/nd%20j%20hk2.png ) ![Dhalsim: Neutral Diagonal Jumping hk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Neutral%20diagonal%20jumping%20hk/nd%20j%20hk3.png ) ![Dhalsim: Neutral Diagonal Jumping hk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Neutral%20diagonal%20jumping%20hk/nd%20j%20hk4.png ) ![Dhalsim: Neutral Diagonal Jumping hk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Neutral%20diagonal%20jumping%20hk/nd%20j%20hk5.png ) ![Dhalsim: Neutral Diagonal Jumping hk 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Neutral%20diagonal%20jumping%20hk/nd%20j%20hk6.png ) ![Dhalsim: Neutral Diagonal Jumping hk 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Neutral%20diagonal%20jumping%20hk/nd%20j%20hk7.png ) ![Dhalsim: Neutral Diagonal Jumping hk 7]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Neutral%20diagonal%20jumping%20hk/nd%20j%20hk7.png ) ![Dhalsim: Neutral Diagonal Jumping hk 8]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Neutral%20diagonal%20jumping%20hk/nd%20j%20hk8.png )

Neutral Diagonal Jumping hp

![Dhalsim: Neutral Diagonal Jumping hp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Neutral%20diagonal%20jumping%20hp/nd%20j%20hp1.png ) ![Dhalsim: Neutral Diagonal Jumping hp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Neutral%20diagonal%20jumping%20hp/nd%20j%20hp2.png ) ![Dhalsim: Neutral Diagonal Jumping hp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Neutral%20diagonal%20jumping%20hp/nd%20j%20hp3.png ) ![Dhalsim: Neutral Diagonal Jumping hp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Neutral%20diagonal%20jumping%20hp/nd%20j%20hp4.png ) ![Dhalsim: Neutral Diagonal Jumping hp 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Neutral%20diagonal%20jumping%20hp/nd%20j%20hp5.png )

Neutral Diagonal Jumping mk

![Dhalsim: Neutral Diagonal Jumping mk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Neutral%20diagonal%20jumping%20mk/nd%20j%20mk1.png ) ![Dhalsim: Neutral Diagonal Jumping mk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Neutral%20diagonal%20jumping%20mk/nd%20j%20mk2.png ) ![Dhalsim: Neutral Diagonal Jumping mk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Neutral%20diagonal%20jumping%20mk/nd%20j%20mk3.png ) ![Dhalsim: Neutral Diagonal Jumping mk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Neutral%20diagonal%20jumping%20mk/nd%20j%20mk4.png ) ![Dhalsim: Neutral Diagonal Jumping mk 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Neutral%20diagonal%20jumping%20mk/nd%20j%20mk5.png )

Standing hk

![Dhalsim: Standing hk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Standing%20hk/hk1.png ) ![Dhalsim: Standing hk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Standing%20hk/hk2.png ) ![Dhalsim: Standing hk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Standing%20hk/hk3.png ) ![Dhalsim: Standing hk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Standing%20hk/hk4.png ) ![Dhalsim: Standing hk 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Standing%20hk/hk5.png ) ![Dhalsim: Standing hk 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Standing%20hk/hk6.png ) ![Dhalsim: Standing hk 7]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Standing%20hk/hk7.png ) ![Dhalsim: Standing hk 8]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Standing%20hk/hk8.png )

Standing hp

![Dhalsim: Standing hp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Standing%20hp/hp1.png ) ![Dhalsim: Standing hp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Standing%20hp/hp2.png ) ![Dhalsim: Standing hp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Standing%20hp/hp3.png ) ![Dhalsim: Standing hp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Standing%20hp/hp4.png ) ![Dhalsim: Standing hp 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Standing%20hp/hp5.png ) ![Dhalsim: Standing hp 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Standing%20hp/hp6.png ) ![Dhalsim: Standing hp 7]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Standing%20hp/hp7.png )

Standing lk

![Dhalsim: Standing lk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Standing%20lk/lk1.png ) ![Dhalsim: Standing lk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Standing%20lk/lk2.png ) ![Dhalsim: Standing lk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Standing%20lk/lk3.png ) ![Dhalsim: Standing lk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Standing%20lk/lk4.png ) ![Dhalsim: Standing lk 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Standing%20lk/lk5.png ) ![Dhalsim: Standing lk 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Standing%20lk/lk6.png )

Standing lp

![Dhalsim: Standing lp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Standing%20lp/lp1.png ) ![Dhalsim: Standing lp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Standing%20lp/lp2.png ) ![Dhalsim: Standing lp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Standing%20lp/lp3.png ) ![Dhalsim: Standing lp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Standing%20lp/lp4.png )

Standing mk

![Dhalsim: Standing mk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Standing%20mk/mk1.png ) ![Dhalsim: Standing mk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Standing%20mk/mk2.png ) ![Dhalsim: Standing mk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Standing%20mk/mk3.png ) ![Dhalsim: Standing mk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Standing%20mk/mk4.png ) ![Dhalsim: Standing mk 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Standing%20mk/mk5.png )

Standing mp

![Dhalsim: Standing mp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Standing%20mp/mp1.png ) ![Dhalsim: Standing mp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Standing%20mp/mp2.png ) ![Dhalsim: Standing mp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Standing%20mp/mp3.png ) ![Dhalsim: Standing mp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Standing%20mp/mp4.png ) ![Dhalsim: Standing mp 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Standing%20mp/mp5.png ) ![Dhalsim: Standing mp 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Standing%20mp/mp6.png ) ![Dhalsim: Standing mp 7]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Standing%20mp/mp7.png )

Unique moves: Throw

![Dhalsim: Throw 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Unique%20moves/Throw/throw.png )

Unique moves: Yoga Drill

![Dhalsim: Yoga Drill 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Unique%20moves/Yoga%20drill/yd1.png ) ![Dhalsim: Yoga Drill 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Unique%20moves/Yoga%20drill/yd2.png )


Unique moves: Yoga Fire hp

![Dhalsim: Yoga Fire hp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Unique%20moves/Yoga%20fire%20hp/yfhp1.png ) ![Dhalsim: Yoga Fire hp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Unique%20moves/Yoga%20fire%20hp/yfhp2.png ) ![Dhalsim: Yoga Fire hp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Unique%20moves/Yoga%20fire%20hp/yfhp3.png ) ![Dhalsim: Yoga Fire hp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Unique%20moves/Yoga%20fire%20hp/yfhp4.png ) ![Dhalsim: Yoga Fire hp 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Unique%20moves/Yoga%20fire%20hp/yfhp5.png )

Unique moves: Yoga Fire lp

![Dhalsim: Yoga Fire lp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Unique%20moves/Yoga%20fire%20lp/yflp1.png ) ![Dhalsim: Yoga Fire lp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Unique%20moves/Yoga%20fire%20lp/yflp2.png ) ![Dhalsim: Yoga Fire lp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Unique%20moves/Yoga%20fire%20lp/yflp3.png ) ![Dhalsim: Yoga Fire lp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Unique%20moves/Yoga%20fire%20lp/yflp4.png ) ![Dhalsim: Yoga Fire lp 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Unique%20moves/Yoga%20fire%20lp/yflp5.png )

Unique moves: Yoga Fire mp

![Dhalsim: Yoga Fire mp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Unique%20moves/Yoga%20fire%20mp/yfmp1.png ) ![Dhalsim: Yoga Fire mp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Unique%20moves/Yoga%20fire%20mp/yfmp2.png ) ![Dhalsim: Yoga Fire mp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Unique%20moves/Yoga%20fire%20mp/yfmp3.png ) ![Dhalsim: Yoga Fire mp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Unique%20moves/Yoga%20fire%20mp/yfmp4.png ) ![Dhalsim: Yoga Fire mp 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Unique%20moves/Yoga%20fire%20mp/yfmp5.png )

Unique moves: Yoga Fire Startup

![Dhalsim: Yoga Fire Startup 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Unique%20moves/Yoga%20fire%20startup/yfs1.png ) ![Dhalsim: Yoga Fire Startup 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Unique%20moves/Yoga%20fire%20startup/yfs2.png ) ![Dhalsim: Yoga Fire Startup 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Unique%20moves/Yoga%20fire%20startup/yfs3.png ) ![Dhalsim: Yoga Fire Startup 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Unique%20moves/Yoga%20fire%20startup/yfs4.png )

Unique moves: Yoga Flame Precycle

![Dhalsim: Yoga Flame Precycle 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Unique%20moves/Yoga%20flame%20precycle/yfp1.png ) ![Dhalsim: Yoga Flame Precycle 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Unique%20moves/Yoga%20flame%20precycle/yfp2.png ) ![Dhalsim: Yoga Flame Precycle 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Unique%20moves/Yoga%20flame%20precycle/yfp3.png ) ![Dhalsim: Yoga Flame Precycle 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Unique%20moves/Yoga%20flame%20precycle/yfp4.png ) ![Dhalsim: Yoga Flame Precycle 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Unique%20moves/Yoga%20flame%20precycle/yfp5.png ) ![Dhalsim: Yoga Flame Precycle 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Unique%20moves/Yoga%20flame%20precycle/yfp6.png ) ![Dhalsim: Yoga Flame Precycle 7]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Unique%20moves/Yoga%20flame%20precycle/yfp7.png ) ![Dhalsim: Yoga Flame Precycle 8]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Unique%20moves/Yoga%20flame%20precycle/yfp8.png )

Unique moves: Yoga Flame Cycle

![Dhalsim: Yoga Flame Cycle 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Unique%20moves/Yoga%20flame%20cycle/yfc1.png ) ![Dhalsim: Yoga Flame Cycle 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Unique%20moves/Yoga%20flame%20cycle/yfc2.png ) ![Dhalsim: Yoga Flame Cycle 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Unique%20moves/Yoga%20flame%20cycle/yfc3.png ) ![Dhalsim: Yoga Flame Cycle 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Unique%20moves/Yoga%20flame%20cycle/yfc4.png ) ![Dhalsim: Yoga Flame Cycle 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Unique%20moves/Yoga%20flame%20cycle/yfc5.png ) ![Dhalsim: Yoga Flame Cycle 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Unique%20moves/Yoga%20flame%20cycle/yfc6.png ) ![Dhalsim: Yoga Flame Cycle 7]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Unique%20moves/Yoga%20flame%20cycle/yfc7.png ) ![Dhalsim: Yoga Flame Cycle 8]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Unique%20moves/Yoga%20flame%20cycle/yfc8.png )

Unique moves: Yoga Flame Recovery

![Dhalsim: Yoga Flame Recovery 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Unique%20moves/Yoga%20flame%20recovery/yfr1.png ) ![Dhalsim: Yoga Flame Recovery 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Unique%20moves/Yoga%20flame%20recovery/yfr2.png ) ![Dhalsim: Yoga Flame Recovery 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Unique%20moves/Yoga%20flame%20recovery/yfr3.png ) ![Dhalsim: Yoga Flame Recovery 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Unique%20moves/Yoga%20flame%20recovery/yfr4.png ) ![Dhalsim: Yoga Flame Recovery 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Unique%20moves/Yoga%20flame%20recovery/yfr5.png ) ![Dhalsim: Yoga Flame Recovery 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Unique%20moves/Yoga%20flame%20recovery/yfr6.png ) ![Dhalsim: Yoga Flame Recovery 7]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Unique%20moves/Yoga%20flame%20recovery/yfr7.png ) ![Dhalsim: Yoga Flame Recovery 8]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Unique%20moves/Yoga%20flame%20recovery/yfr8.png ) ![Dhalsim: Yoga Flame Recovery 9]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Unique%20moves/Yoga%20flame%20recovery/yfr9.png ) ![Dhalsim: Yoga Flame Recovery 10]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Unique%20moves/Yoga%20flame%20recovery/yfr10.png ) ![Dhalsim: Yoga Flame Recovery 11]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Unique%20moves/Yoga%20flame%20recovery/yfr11.png )

Unique moves: Yoga Flame Startup

![Dhalsim: Yoga Flame Startup 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Unique%20moves/Yoga%20flame%20startup/yfs1.png ) ![Dhalsim: Yoga Flame Startup 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Unique%20moves/Yoga%20flame%20startup/yfs2.png ) ![Dhalsim: Yoga Flame Startup 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Unique%20moves/Yoga%20flame%20startup/yfs3.png ) ![Dhalsim: Yoga Flame Startup 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Unique%20moves/Yoga%20flame%20startup/yfs4.png ) ![Dhalsim: Yoga Flame Startup 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Unique%20moves/Yoga%20flame%20startup/yfs5.png ) ![Dhalsim: Yoga Flame Startup 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Unique%20moves/Yoga%20flame%20startup/yfs6.png ) ![Dhalsim: Yoga Flame Startup 7]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Unique%20moves/Yoga%20flame%20startup/yfs7.png ) ![Dhalsim: Yoga Flame Startup 8]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Unique%20moves/Yoga%20flame%20startup/yfs8.png ) ![Dhalsim: Yoga Flame Startup 9]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Unique%20moves/Yoga%20flame%20startup/yfs9.png ) ![Dhalsim: Yoga Flame Startup 10]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Unique%20moves/Yoga%20flame%20startup/yfs10.png ) ![Dhalsim: Yoga Flame Startup 11]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Unique%20moves/Yoga%20flame%20startup/yfs11.png ) ![Dhalsim: Yoga Flame Startup 12]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Unique%20moves/Yoga%20flame%20startup/yfs12.png )

Unique moves: Yoga Mummy

![Dhalsim: Yoga Mummy 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Unique%20moves/Yoga%20mummy/ym1.png ) ![Dhalsim: Yoga Mummy 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Dhalsim/Unique%20moves/Yoga%20mummy/ym2.png )

#### E. Honda

Close standing hk

![E. Honda: Close standing hk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Close%20standing%20hk/cs%20hk1.png ) ![E. Honda: Close standing hk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Close%20standing%20hk/cs%20hk2.png ) ![E. Honda: Close standing hk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Close%20standing%20hk/cs%20hk3.png ) ![E. Honda: Close standing hk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Close%20standing%20hk/cs%20hk4.png ) ![E. Honda: Close standing hk 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Close%20standing%20hk/cs%20hk5.png ) ![E. Honda: Close standing hk 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Close%20standing%20hk/cs%20hk6.png ) ![E. Honda: Close standing hk 7]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Close%20standing%20hk/cs%20hk7.png ) ![E. Honda: Close standing hk 8]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Close%20standing%20hk/cs%20hk8.png ) ![E. Honda: Close standing hk 9]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Close%20standing%20hk/cs%20hk9.png )

Close standing lk

![E. Honda: Close standing lk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Close%20standing%20lk/cs%20lk1.png ) ![E. Honda: Close standing lk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Close%20standing%20lk/cs%20lk2.png ) ![E. Honda: Close standing lk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Close%20standing%20lk/cs%20lk3.png ) ![E. Honda: Close standing lk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Close%20standing%20lk/cs%20lk4.png ) ![E. Honda: Close standing lk 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Close%20standing%20lk/cs%20lk5.png )

Close standing mk

![E. Honda: Close standing mk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Close%20standing%20mk/cs%20mk1.png ) ![E. Honda: Close standing mk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Close%20standing%20mk/cs%20mk2.png ) ![E. Honda: Close standing mk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Close%20standing%20mk/cs%20mk3.png ) ![E. Honda: Close standing mk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Close%20standing%20mk/cs%20mk4.png ) ![E. Honda: Close standing mk 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Close%20standing%20mk/cs%20mk5.png )

Crouching hk

![E. Honda: Crouching hk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Crouching%20hk/c%20hk1.png ) ![E. Honda: Crouching hk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Crouching%20hk/c%20hk2.png ) ![E. Honda: Crouching hk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Crouching%20hk/c%20hk3.png ) ![E. Honda: Crouching hk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Crouching%20hk/c%20hk4.png ) ![E. Honda: Crouching hk 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Crouching%20hk/c%20hk5.png ) ![E. Honda: Crouching hk 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Crouching%20hk/c%20hk6.png ) ![E. Honda: Crouching hk 7]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Crouching%20hk/c%20hk7.png )

Crouching hp

![E. Honda: Crouching hp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Crouching%20hp/c%20hp1.png ) ![E. Honda: Crouching hp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Crouching%20hp/c%20hp2.png ) ![E. Honda: Crouching hp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Crouching%20hp/c%20hp3.png ) ![E. Honda: Crouching hp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Crouching%20hp/c%20hp4.png ) ![E. Honda: Crouching hp 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Crouching%20hp/c%20hp5.png ) ![E. Honda: Crouching hp 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Crouching%20hp/c%20hp6.png ) ![E. Honda: Crouching hp 7]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Crouching%20hp/c%20hp%207.png ) ![E. Honda: Crouching hp 8]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Crouching%20hp/c%20hp8.png )

Crouching lk

![E. Honda: Crouching lk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Crouching%20lk/c%20lk1.png ) ![E. Honda: Crouching lk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Crouching%20lk/c%20lk2.png ) ![E. Honda: Crouching lk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Crouching%20lk/c%20lk3.png ) ![E. Honda: Crouching lk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Crouching%20lk/c%20lk4.png ) ![E. Honda: Crouching lk 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Crouching%20lk/c%20lk5.png ) ![E. Honda: Crouching lk 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Crouching%20lk/c%20lk6.png ) ![E. Honda: Crouching lk 7]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Crouching%20lk/c%20lk7.png )

Crouching lp

![E. Honda: Crouching lp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Crouching%20lp/c%20lp1.png ) ![E. Honda: Crouching lp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Crouching%20lp/c%20lp2.png ) ![E. Honda: Crouching lp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Crouching%20lp/c%20lp3.png ) ![E. Honda: Crouching lp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Crouching%20lp/c%20lp4.png ) ![E. Honda: Crouching lp 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Crouching%20lp/c%20lp5.png )

Crouching mk

![E. Honda: Crouching mk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Crouching%20mk/c%20mk1.png ) ![E. Honda: Crouching mk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Crouching%20mk/c%20mk2.png ) ![E. Honda: Crouching mk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Crouching%20mk/c%20mk3.png ) ![E. Honda: Crouching mk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Crouching%20mk/c%20mk4.png ) ![E. Honda: Crouching mk 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Crouching%20mk/c%20mk5.png ) ![E. Honda: Crouching mk 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Crouching%20mk/c%20mk6.png ) ![E. Honda: Crouching mk 7]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Crouching%20mk/c%20mk7.png )

Crouching mp

![E. Honda: Crouching mp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Crouching%20mp/c%20mp1.png ) ![E. Honda: Crouching mp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Crouching%20mp/c%20mp2.png ) ![E. Honda: Crouching mp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Crouching%20mp/c%20mp3.png ) ![E. Honda: Crouching mp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Crouching%20mp/c%20mp4.png ) ![E. Honda: Crouching mp 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Crouching%20mp/c%20mp5.png ) ![E. Honda: Crouching mp 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Crouching%20mp/c%20mp6.png ) ![E. Honda: Crouching mp 7]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Crouching%20mp/c%20mp7.png )

Diagonal Jumping hp

![E. Honda: Diagonal Jumping hp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Diagonal%20Jumping%20hp/d%20j%20hp1.png ) ![E. Honda: Diagonal Jumping hp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Diagonal%20Jumping%20hp/d%20j%20hp2.png ) ![E. Honda: Diagonal Jumping hp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Diagonal%20Jumping%20hp/d%20j%20hp3.png ) ![E. Honda: Diagonal Jumping hp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Diagonal%20Jumping%20hp/d%20j%20hp4.png ) ![E. Honda: Diagonal Jumping hp 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Diagonal%20Jumping%20hp/d%20j%20hp5.png ) ![E. Honda: Diagonal Jumping hp 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Diagonal%20Jumping%20hp/d%20j%20hp6.png ) ![E. Honda: Diagonal Jumping hp 7]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Diagonal%20Jumping%20hp/d%20j%20hp7.png )

Diagonal Jumping hk

![E. Honda: Diagonal Jumping hk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Diagonal%20jumping%20hk/d%20j%20hk1.png ) ![E. Honda: Diagonal Jumping hk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Diagonal%20jumping%20hk/d%20j%20hk2.png ) ![E. Honda: Diagonal Jumping hk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Diagonal%20jumping%20hk/d%20j%20hk3.png ) ![E. Honda: Diagonal Jumping hk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Diagonal%20jumping%20hk/d%20j%20hk4.png ) ![E. Honda: Diagonal Jumping hk 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Diagonal%20jumping%20hk/d%20j%20hk5.png ) ![E. Honda: Diagonal Jumping hk 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Diagonal%20jumping%20hk/d%20j%20hk6.png ) ![E. Honda: Diagonal Jumping hk 7]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Diagonal%20jumping%20hk/d%20j%20hk7.png ) ![E. Honda: Diagonal Jumping hk 8]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Diagonal%20jumping%20hk/d%20j%20hk8.png ) ![E. Honda: Diagonal Jumping hk 9]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Diagonal%20jumping%20hk/d%20j%20hk9.png )

Diagonal Jumping lp

![E. Honda: Diagonal Jumping lp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Diagonal%20jumping%20lp/d%20j%20lp1.png ) ![E. Honda: Diagonal Jumping lp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Diagonal%20jumping%20lp/d%20j%20lp2.png ) ![E. Honda: Diagonal Jumping lp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Diagonal%20jumping%20lp/d%20j%20lp3.png ) ![E. Honda: Diagonal Jumping lp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Diagonal%20jumping%20lp/d%20j%20lp4.png ) ![E. Honda: Diagonal Jumping lp 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Diagonal%20jumping%20lp/d%20j%20lp5.png )

Diagonal Jumping lk

![E. Honda: Diagonal Jumping lk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Diagonal%20jumping%20lk/d%20j%20lk1.png ) ![E. Honda: Diagonal Jumping lk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Diagonal%20jumping%20lk/d%20j%20lk2.png ) ![E. Honda: Diagonal Jumping lk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Diagonal%20jumping%20lk/d%20j%20lk3.png )

Diagonal Jumping mp

![E. Honda: Diagonal Jumping mp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Diagonal%20jumping%20mp/d%20j%20mp1.png ) ![E. Honda: Diagonal Jumping mp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Diagonal%20jumping%20mp/d%20j%20mp2.png ) ![E. Honda: Diagonal Jumping mp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Diagonal%20jumping%20mp/d%20j%20mp3.png ) ![E. Honda: Diagonal Jumping mp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Diagonal%20jumping%20mp/d%20j%20mp4.png ) ![E. Honda: Diagonal Jumping mp 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Diagonal%20jumping%20mp/d%20j%20mp5.png ) ![E. Honda: Diagonal Jumping mp 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Diagonal%20jumping%20mp/d%20j%20mp6.png ) ![E. Honda: Diagonal Jumping mp 7]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Diagonal%20jumping%20mp/d%20j%20mp7.png ) ![E. Honda: Diagonal Jumping mp 8]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Diagonal%20jumping%20mp/d%20j%20mp8.png )

Diagonal Jumping mk

![E. Honda: Diagonal Jumping mk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Diagonal%20jumping%20mk/d%20j%20mk1.png ) ![E. Honda: Diagonal Jumping mk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Diagonal%20jumping%20mk/d%20j%20mk2.png ) ![E. Honda: Diagonal Jumping mk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Diagonal%20jumping%20mk/d%20j%20mk3.png )

Miscelanious animations: Crouching reel

![E. Honda: Crouching reel 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Misc%20animations/Crouching%20reel/cr1.png ) ![E. Honda: Crouching reel 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Misc%20animations/Crouching%20reel/cr2.png )

Miscelanious animations: Dizzy

![E. Honda: Dizzy 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Misc%20animations/Dizzy/d1.png ) ![E. Honda: Dizzy 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Misc%20animations/Dizzy/d2.png ) ![E. Honda: Dizzy 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Misc%20animations/Dizzy/d3.png )

Miscelanious animations: Standing gut reel

![E. Honda: Standing gut reel 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Misc%20animations/Standing%20gut%20reel/sgr1.png ) ![E. Honda: Standing gut reel 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Misc%20animations/Standing%20gut%20reel/sgr2.png ) ![E. Honda: Standing gut reel 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Misc%20animations/Standing%20gut%20reel/sgr3.png )

Miscelanious animations: Standing reel

![E. Honda: Standing reel 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Misc%20animations/Standing%20reel/sr1.png ) ![E. Honda: Standing reel 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Misc%20animations/Standing%20reel/sr2.png ) ![E. Honda: Standing reel 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Misc%20animations/Standing%20reel/sr3.png )

Miscelanious animations: Walk

![E. Honda: Walk Backwards]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Misc%20animations/Walk/back.png ) ![E. Honda: Neutral]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Misc%20animations/Walk/neutral.png ) ![E. Honda: Walk Forwards]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Misc%20animations/Walk/forward.png ) ![E. Honda: Crouch]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Misc%20animations/Walk/crouch.png )

Neutral Jumping lk

![E. Honda: Neutral Jumping lk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Neutral%20Jumping%20lk/n%20j%20lk1.png ) ![E. Honda: Neutral Jumping lk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Neutral%20Jumping%20lk/n%20j%20lk2.png ) ![E. Honda: Neutral Jumping lk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Neutral%20Jumping%20lk/n%20j%20lk3.png ) ![E. Honda: Neutral Jumping lk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Neutral%20Jumping%20lk/n%20j%20lk4.png ) ![E. Honda: Neutral Jumping lk 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Neutral%20Jumping%20lk/n%20j%20lk5.png )

Neutral Jumping lp

![E. Honda: Neutral Jumping lp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Neutral%20Jumping%20lp/n%20j%20lp1.png ) ![E. Honda: Neutral Jumping lp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Neutral%20Jumping%20lp/n%20j%20lp2.png ) ![E. Honda: Neutral Jumping lp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Neutral%20Jumping%20lp/n%20j%20lp3.png ) ![E. Honda: Neutral Jumping lp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Neutral%20Jumping%20lp/n%20j%20lp4.png ) ![E. Honda: Neutral Jumping lp 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Neutral%20Jumping%20lp/n%20j%20lp5.png )

Neutral Jumping mp

![E. Honda: Neutral Jumping mp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Neutral%20Jumping%20mp/n%20j%20mp1.png ) ![E. Honda: Neutral Jumping mp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Neutral%20Jumping%20mp/n%20j%20mp2.png ) ![E. Honda: Neutral Jumping mp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Neutral%20Jumping%20mp/n%20j%20mp3.png ) ![E. Honda: Neutral Jumping mp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Neutral%20Jumping%20mp/n%20j%20mp4.png ) ![E. Honda: Neutral Jumping mp 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Neutral%20Jumping%20mp/n%20j%20mp5.png ) ![E. Honda: Neutral Jumping mp 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Neutral%20Jumping%20mp/n%20j%20mp6.png ) ![E. Honda: Neutral Jumping mp 7]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Neutral%20Jumping%20mp/n%20j%20mp7.png ) ![E. Honda: Neutral Jumping mp 8]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Neutral%20Jumping%20mp/n%20j%20mp8.png )

Neutral Jumping hk

![E. Honda: Neutral Jumping hk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Neutral%20jumping%20hk/n%20j%20hk1.png ) ![E. Honda: Neutral Jumping hk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Neutral%20jumping%20hk/n%20j%20hk2.png ) ![E. Honda: Neutral Jumping hk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Neutral%20jumping%20hk/n%20j%20hk3.png ) ![E. Honda: Neutral Jumping hk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Neutral%20jumping%20hk/n%20j%20hk4.png ) ![E. Honda: Neutral Jumping hk 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Neutral%20jumping%20hk/n%20j%20hk5.png ) ![E. Honda: Neutral Jumping hk 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Neutral%20jumping%20hk/n%20j%20hk6.png ) ![E. Honda: Neutral Jumping hk 7]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Neutral%20jumping%20hk/n%20j%20hk7.png ) ![E. Honda: Neutral Jumping hk 8]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Neutral%20jumping%20hk/n%20j%20hk8.png ) ![E. Honda: Neutral Jumping hk 9]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Neutral%20jumping%20hk/n%20j%20hk9.png )

Neutral Jumping hp

![E. Honda: Neutral Jumping hp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Neutral%20jumping%20hp/n%20j%20hp1.png ) ![E. Honda: Neutral Jumping hp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Neutral%20jumping%20hp/n%20j%20mp2.png ) ![E. Honda: Neutral Jumping hp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Neutral%20jumping%20hp/n%20j%20mp3.png ) ![E. Honda: Neutral Jumping hp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Neutral%20jumping%20hp/n%20j%20mp4.png ) ![E. Honda: Neutral Jumping hp 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Neutral%20jumping%20hp/n%20j%20mp5.png ) ![E. Honda: Neutral Jumping hp 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Neutral%20jumping%20hp/n%20j%20mp6.png ) ![E. Honda: Neutral Jumping hp 7]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Neutral%20jumping%20hp/n%20j%20mp7.png )

Neutral Jumping mk

![E. Honda: Neutral Jumping mk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Neutral%20jumping%20mk/n%20j%20mk1.png ) ![E. Honda: Neutral Jumping mk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Neutral%20jumping%20mk/n%20j%20mk2.png ) ![E. Honda: Neutral Jumping mk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Neutral%20jumping%20mk/n%20j%20mk3.png ) ![E. Honda: Neutral Jumping mk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Neutral%20jumping%20mk/n%20j%20mk4.png ) ![E. Honda: Neutral Jumping mk 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Neutral%20jumping%20mk/n%20j%20mk5.png ) ![E. Honda: Neutral Jumping mk 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Neutral%20jumping%20mk/n%20j%20mk6.png ) ![E. Honda: Neutral Jumping mk 7]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Neutral%20jumping%20mk/n%20j%20mk7.png ) ![E. Honda: Neutral Jumping mk 8]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Neutral%20jumping%20mk/n%20j%20mk8.png ) ![E. Honda: Neutral Jumping mk 9]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Neutral%20jumping%20mk/n%20j%20mk9.png )

Standing hk

![E. Honda: Standing hk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Standing%20hk/hk1.png ) ![E. Honda: Standing hk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Standing%20hk/hk2.png ) ![E. Honda: Standing hk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Standing%20hk/hk3.png ) ![E. Honda: Standing hk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Standing%20hk/hk4.png ) ![E. Honda: Standing hk 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Standing%20hk/hk5.png ) ![E. Honda: Standing hk 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Standing%20hk/hk6.png ) ![E. Honda: Standing hk 7]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Standing%20hk/hk7.png )

Standing hp

![E. Honda: Standing hp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Standing%20hp/hp1.png ) ![E. Honda: Standing hp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Standing%20hp/hp2.png ) ![E. Honda: Standing hp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Standing%20hp/hp3.png ) ![E. Honda: Standing hp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Standing%20hp/hp4.png ) ![E. Honda: Standing hp 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Standing%20hp/hp5.png ) ![E. Honda: Standing hp 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Standing%20hp/hp6.png ) ![E. Honda: Standing hp 7]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Standing%20hp/hp7.png ) ![E. Honda: Standing hp 8]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Standing%20hp/hp8.png ) ![E. Honda: Standing hp 9]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Standing%20hp/hp9.png )

Standing lk

![E. Honda: Standing lk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Standing%20lk/lk1.png ) ![E. Honda: Standing lk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Standing%20lk/lk2.png ) ![E. Honda: Standing lk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Standing%20lk/lk3.png ) ![E. Honda: Standing lk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Standing%20lk/lk4.png ) ![E. Honda: Standing lk 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Standing%20lk/lk5.png ) ![E. Honda: Standing lk 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Standing%20lk/lk6.png ) ![E. Honda: Standing lk 7]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Standing%20lk/lk7.png )

Standing lp

![E. Honda: Standing lp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Standing%20lp/lp1.png ) ![E. Honda: Standing lp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Standing%20lp/lp2.png ) ![E. Honda: Standing lp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Standing%20lp/lp3.png ) ![E. Honda: Standing lp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Standing%20lp/lp4.png ) ![E. Honda: Standing lp 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Standing%20lp/lp5.png )

Standing mk

![E. Honda: Standing mk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Standing%20mk/mk1.png ) ![E. Honda: Standing mk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Standing%20mk/mk2.png ) ![E. Honda: Standing mk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Standing%20mk/mk3.png ) ![E. Honda: Standing mk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Standing%20mk/mk4.png ) ![E. Honda: Standing mk 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Standing%20mk/mk5.png ) ![E. Honda: Standing mk 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Standing%20mk/mk6.png ) ![E. Honda: Standing mk 7]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Standing%20mk/mk7.png )

Standing mp

![E. Honda: Standing mp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Standing%20mp/mp1.png ) ![E. Honda: Standing mp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Standing%20mp/mp2.png ) ![E. Honda: Standing mp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Standing%20mp/mp3.png ) ![E. Honda: Standing mp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Standing%20mp/mp4.png ) ![E. Honda: Standing mp 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Standing%20mp/mp5.png ) ![E. Honda: Standing mp 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Standing%20mp/mp6.png ) ![E. Honda: Standing mp 7]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Standing%20mp/mp7.png )

Unique moves: Throw

![E. Honda: Throw 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Unique%20moves/Throw/throw.png )

Unique moves: Hiza Geri

![E. Honda: Hiza Geri 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Unique%20moves/Hiza%20Geri/hg1.png ) ![E. Honda: Hiza Geri 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Unique%20moves/Hiza%20Geri/hg2.png ) ![E. Honda: Hiza Geri 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Unique%20moves/Hiza%20Geri/hg3.png ) ![E. Honda: Hiza Geri 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Unique%20moves/Hiza%20Geri/hg4.png ) ![E. Honda: Hiza Geri 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Unique%20moves/Hiza%20Geri/hg5.png ) ![E. Honda: Hiza Geri 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Unique%20moves/Hiza%20Geri/hg6.png ) ![E. Honda: Hiza Geri 7]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Unique%20moves/Hiza%20Geri/hg7.png ) ![E. Honda: Hiza Geri 8]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Unique%20moves/Hiza%20Geri/hg8.png ) ![E. Honda: Hiza Geri 9]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Unique%20moves/Hiza%20Geri/hg9.png )

Unique moves: One Hundred Slaps Startup

![E. Honda: One Hundred Slaps Startup 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Unique%20moves/One%20hundred%20slaps%20startup/ohss1.png ) ![E. Honda: One Hundred Slaps Startup 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Unique%20moves/One%20hundred%20slaps%20startup/ohss2.png )

Unique moves: One Hundred Slaps Active

![E. Honda: One Hundred Slaps Active 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Unique%20moves/One%20hundred%20slaps%20active/ohsa1.png ) ![E. Honda: One Hundred Slaps Active 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Unique%20moves/One%20hundred%20slaps%20active/ohsa2.png ) ![E. Honda: One Hundred Slaps Active 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Unique%20moves/One%20hundred%20slaps%20active/ohsa3.png ) ![E. Honda: One Hundred Slaps Active 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Unique%20moves/One%20hundred%20slaps%20active/ohsa4.png ) ![E. Honda: One Hundred Slaps Active 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Unique%20moves/One%20hundred%20slaps%20active/ohsa5.png ) ![E. Honda: One Hundred Slaps Active 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Unique%20moves/One%20hundred%20slaps%20active/ohsa6.png )

Unique moves: One Hundred Slaps Recovery

![E. Honda: One Hundred Slaps Recovery 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Unique%20moves/One%20hundred%20slaps%20recovery/ohsr1.png ) ![E. Honda: One Hundred Slaps Recovery 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Unique%20moves/One%20hundred%20slaps%20recovery/ohsr2.png )

Unique moves: Sumo Headbutt

![E. Honda: Sumo Headbutt 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Unique%20moves/Sumo%20headbutt/sh1.png ) ![E. Honda: Sumo Headbutt 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Unique%20moves/Sumo%20headbutt/sh2.png ) ![E. Honda: Sumo Headbutt 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Unique%20moves/Sumo%20headbutt/sh3.png ) ![E. Honda: Sumo Headbutt 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Unique%20moves/Sumo%20headbutt/sh4.png ) ![E. Honda: Sumo Headbutt 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Unique%20moves/Sumo%20headbutt/sh5.png ) ![E. Honda: Sumo Headbutt 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Unique%20moves/Sumo%20headbutt/sh6.png ) ![E. Honda: Sumo Headbutt 7]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Unique%20moves/Sumo%20headbutt/sh7.png ) ![E. Honda: Sumo Headbutt 8]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Unique%20moves/Sumo%20headbutt/sh8.png ) ![E. Honda: Sumo Headbutt 9]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Unique%20moves/Sumo%20headbutt/sh9.png ) ![E. Honda: Sumo Headbutt 10]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Unique%20moves/Sumo%20headbutt/sh10.png ) ![E. Honda: Sumo Headbutt 11]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Unique%20moves/Sumo%20headbutt/sh11.png ) ![E. Honda: Sumo Headbutt 12]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Unique%20moves/Sumo%20headbutt/sh12.png ) ![E. Honda: Sumo Headbutt 13]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/E.%20Honda/Unique%20moves/Sumo%20headbutt/sh13.png )

#### Guile

Close standing hk

![Guile: Close standing hk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Close%20standing%20hk/cs%20hk1.png ) ![Guile: Close standing hk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Close%20standing%20hk/cs%20hk2.png ) ![Guile: Close standing hk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Close%20standing%20hk/cs%20hk3.png ) ![Guile: Close standing hk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Close%20standing%20hk/cs%20hk4.png )

Close standing hp

![Guile: Close standing hp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Close%20standing%20hp/cs%20hp1.png ) ![Guile: Close standing hp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Close%20standing%20hp/cs%20hp2.png ) ![Guile: Close standing hp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Close%20standing%20hp/cs%20hp3.png ) ![Guile: Close standing hp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Close%20standing%20hp/cs%20hp4.png ) ![Guile: Close standing hp 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Close%20standing%20hp/cs%20hp5.png ) ![Guile: Close standing hp 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Close%20standing%20hp/cs%20hp6.png )

Close standing lp

![Guile: Close standing lp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Close%20standing%20lp/cs%20lp1.png ) ![Guile: Close standing lp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Close%20standing%20lp/cs%20lp2.png ) ![Guile: Close standing lp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Close%20standing%20lp/cs%20lp3.png ) ![Guile: Close standing lp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Close%20standing%20lp/cs%20lp4.png )

Close standing mk

![Guile: Close standing mk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Close%20standing%20mk/cs%20mk1.png ) ![Guile: Close standing mk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Close%20standing%20mk/cs%20mk2.png ) ![Guile: Close standing mk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Close%20standing%20mk/cs%20mk3.png ) ![Guile: Close standing mk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Close%20standing%20mk/cs%20mk4.png ) ![Guile: Close standing mk 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Close%20standing%20mk/cs%20mk5.png )

Close standing mp

![Guile: Close standing mp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Close%20standing%20mp/cs%20mp1.png ) ![Guile: Close standing mp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Close%20standing%20mp/cs%20mp2.png ) ![Guile: Close standing mp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Close%20standing%20mp/cs%20mp3.png ) ![Guile: Close standing mp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Close%20standing%20mp/cs%20mp4.png ) ![Guile: Close standing mp 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Close%20standing%20mp/cs%20mp5.png ) ![Guile: Close standing mp 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Close%20standing%20mp/cs%20mp6.png )

Crouching hk

![Guile: Crouching hk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Crouching%20hk/c%20hk1.png ) ![Guile: Crouching hk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Crouching%20hk/c%20hk2.png ) ![Guile: Crouching hk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Crouching%20hk/c%20hk3.png ) ![Guile: Crouching hk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Crouching%20hk/c%20hk4.png ) ![Guile: Crouching hk 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Crouching%20hk/c%20hk5.png ) ![Guile: Crouching hk 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Crouching%20hk/c%20hk6.png ) ![Guile: Crouching hk 7]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Crouching%20hk/c%20hk7.png ) ![Guile: Crouching hk 8]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Crouching%20hk/c%20hk8.png ) ![Guile: Crouching hk 9]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Crouching%20hk/c%20hk9.png ) ![Guile: Crouching hk 10]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Crouching%20hk/c%20hk10.png ) ![Guile: Crouching hk 11]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Crouching%20hk/c%20hk11.png )

Crouching hp

![Guile: Crouching hp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Crouching%20hp/c%20hp1.png ) ![Guile: Crouching hp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Crouching%20hp/c%20hp2.png ) ![Guile: Crouching hp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Crouching%20hp/c%20hp3.png ) ![Guile: Crouching hp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Crouching%20hp/c%20hp4.png ) ![Guile: Crouching hp 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Crouching%20hp/c%20hp5.png ) ![Guile: Crouching hp 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Crouching%20hp/c%20hp6.png )

Crouching lk

![Guile: Crouching lk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Crouching%20lk/c%20lk1.png ) ![Guile: Crouching lk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Crouching%20lk/c%20lk2.png ) ![Guile: Crouching lk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Crouching%20lk/c%20lk3.png ) ![Guile: Crouching lk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Crouching%20lk/c%20lk4.png ) ![Guile: Crouching lk 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Crouching%20lk/c%20lk5.png )

Crouching lp

![Guile: Crouching lp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Crouching%20lp/c%20lp1.png ) ![Guile: Crouching lp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Crouching%20lp/c%20lp2.png ) ![Guile: Crouching lp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Crouching%20lp/c%20lp3.png )

Crouching mk

![Guile: Crouching mk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Crouching%20mk/c%20mk1.png ) ![Guile: Crouching mk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Crouching%20mk/c%20mk2.png ) ![Guile: Crouching mk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Crouching%20mk/c%20mk3.png ) ![Guile: Crouching mk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Crouching%20mk/c%20mk4.png ) ![Guile: Crouching mk 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Crouching%20mk/c%20mk5.png )

Crouching mp

![Guile: Crouching mp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Crouching%20mp/c%20mp1.png ) ![Guile: Crouching mp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Crouching%20mp/c%20mp2.png ) ![Guile: Crouching mp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Crouching%20mp/c%20mp3.png ) ![Guile: Crouching mp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Crouching%20mp/c%20mp4.png )

Diagonal Jumping hp

![Guile: Diagonal Jumping hp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Diagonal%20Jumping%20hp/d%20j%20hp1.png ) ![Guile: Diagonal Jumping hp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Diagonal%20Jumping%20hp/d%20j%20hp2.png ) ![Guile: Diagonal Jumping hp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Diagonal%20Jumping%20hp/d%20j%20hp3.png ) ![Guile: Diagonal Jumping hp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Diagonal%20Jumping%20hp/d%20j%20hp4.png ) ![Guile: Diagonal Jumping hp 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Diagonal%20Jumping%20hp/d%20j%20hp5.png )

Diagonal Jumping lk

![Guile: Diagonal Jumping lk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Diagonal%20jumping%20lk/d%20j%20lk1.png ) ![Guile: Diagonal Jumping lk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Diagonal%20jumping%20lk/d%20j%20lk2.png ) ![Guile: Diagonal Jumping lk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Diagonal%20jumping%20lk/d%20j%20lk3.png )

Diagonal Jumping lp

![Guile: Diagonal Jumping lp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Diagonal%20jumping%20lp/d%20j%20lp1.png ) ![Guile: Diagonal Jumping lp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Diagonal%20jumping%20lp/d%20j%20lp2.png ) ![Guile: Diagonal Jumping lp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Diagonal%20jumping%20lp/d%20j%20lp3.png )

Diagonal Jumping mk

![Guile: Diagonal Jumping mk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Diagonal%20jumping%20mk/d%20j%20mk1.png ) ![Guile: Diagonal Jumping mk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Diagonal%20jumping%20mk/d%20j%20mk2.png ) ![Guile: Diagonal Jumping mk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Diagonal%20jumping%20mk/d%20j%20mk3.png ) ![Guile: Diagonal Jumping mk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Diagonal%20jumping%20mk/d%20j%20mk4.png ) ![Guile: Diagonal Jumping mk 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Diagonal%20jumping%20mk/d%20mk5.png )

Diagonal Jumping mp

![Guile: Diagonal Jumping mp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Diagonal%20jumping%20mp/d%20j%20mp1.png ) ![Guile: Diagonal Jumping mp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Diagonal%20jumping%20mp/d%20j%20mp2.png ) ![Guile: Diagonal Jumping mp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Diagonal%20jumping%20mp/d%20j%20mp3.png ) ![Guile: Diagonal Jumping mp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Diagonal%20jumping%20mp/d%20j%20mp4.png ) ![Guile: Diagonal Jumping mp 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Diagonal%20jumping%20mp/d%20j%20mp5.png )

Miscelanious animations: Crouching reel

![Guile: Crouching reel 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Misc%20animations/Crouching%20reel/cr1.png ) ![Guile: Crouching reel 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Misc%20animations/Crouching%20reel/cr2.png )

Miscelanious animations: Dizzy

![Guile: Dizzy 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Misc%20animations/Dizzy/d1.png ) ![Guile: Dizzy 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Misc%20animations/Dizzy/d2.png ) ![Guile: Dizzy 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Misc%20animations/Dizzy/d3.png ) ![Guile: Dizzy 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Misc%20animations/Dizzy/d4.png ) ![Guile: Dizzy 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Misc%20animations/Dizzy/d5.png )

Miscelanious animations: Standing gut reel

![Guile: Standing gut reel 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Misc%20animations/Standing%20gut%20reel/sgr1.png ) ![Guile: Standing gut reel 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Misc%20animations/Standing%20gut%20reel/sgr2.png ) ![Guile: Standing gut reel 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Misc%20animations/Standing%20gut%20reel/sgr3.png ) ![Guile: Standing gut reel 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Misc%20animations/Standing%20gut%20reel/sgr4.png )

Miscelanious animations: Standing reel

![Guile: Standing reel 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Misc%20animations/Standing%20reel/sr1.png ) ![Guile: Standing reel 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Misc%20animations/Standing%20reel/sr2.png ) ![Guile: Standing reel 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Misc%20animations/Standing%20reel/sr3.png ) ![Guile: Standing reel 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Misc%20animations/Standing%20reel/sr4.png )

Miscelanious animations: Walk

![Guile: Walk Backwards]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Misc%20animations/Walk/backwards.png ) ![Guile: Neutral]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Misc%20animations/Walk/neutral.png ) ![Guile: Walk Forwards]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Misc%20animations/Walk/forward.png ) ![Guile: Crouch]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Misc%20animations/Walk/crouch.png )

Neutral Diagonal Jumping hk

![Guile: Neutral Diagonal Jumping hk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Neutral%20Diagonal%20jumping%20hk/nd%20j%20hk1.png ) ![Guile: Neutral Diagonal Jumping hk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Neutral%20Diagonal%20jumping%20hk/nd%20j%20hk2.png ) ![Guile: Neutral Diagonal Jumping hk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Neutral%20Diagonal%20jumping%20hk/nd%20j%20hk3.png ) ![Guile: Neutral Diagonal Jumping hk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Neutral%20Diagonal%20jumping%20hk/nd%20j%20hk4.png ) ![Guile: Neutral Diagonal Jumping hk 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Neutral%20Diagonal%20jumping%20hk/nd%20j%20hk5.png ) ![Guile: Neutral Diagonal Jumping hk 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Neutral%20Diagonal%20jumping%20hk/nd%20j%20hk6.png )

Neutral Jumping lk

![Guile: Neutral Jumping lk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Neutral%20Jumping%20lk/n%20j%20lk1.png ) ![Guile: Neutral Jumping lk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Neutral%20Jumping%20lk/n%20j%20lk2.png ) ![Guile: Neutral Jumping lk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Neutral%20Jumping%20lk/n%20j%20lk3.png )

Neutral Jumping lp

![Guile: Neutral Jumping lp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Neutral%20Jumping%20lp/n%20j%20lp1.png ) ![Guile: Neutral Jumping lp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Neutral%20Jumping%20lp/n%20j%20lp2.png ) ![Guile: Neutral Jumping lp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Neutral%20Jumping%20lp/n%20j%20lp3.png )

Neutral Jumping mp

![Guile: Neutral Jumping mp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Neutral%20Jumping%20mp/n%20j%20mp1.png ) ![Guile: Neutral Jumping mp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Neutral%20Jumping%20mp/n%20j%20mp2.png ) ![Guile: Neutral Jumping mp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Neutral%20Jumping%20mp/n%20j%20mp3.png ) ![Guile: Neutral Jumping mp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Neutral%20Jumping%20mp/n%20j%20mp4.png ) ![Guile: Neutral Jumping mp 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Neutral%20Jumping%20mp/n%20j%20mp5.png )

Neutral Jumping hp

![Guile: Neutral Jumping hp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Neutral%20jumping%20hp/n%20j%20hp1.png ) ![Guile: Neutral Jumping hp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Neutral%20jumping%20hp/n%20j%20hp2.png ) ![Guile: Neutral Jumping hp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Neutral%20jumping%20hp/n%20j%20hp3.png ) ![Guile: Neutral Jumping hp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Neutral%20jumping%20hp/n%20j%20hp4.png ) ![Guile: Neutral Jumping hp 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Neutral%20jumping%20hp/n%20j%20hp5.png )

Neutral Jumping mk

![Guile: Neutral Jumping mk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Neutral%20jumping%20mk/n%20j%20mk1.png ) ![Guile: Neutral Jumping mk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Neutral%20jumping%20mk/n%20j%20mk2.png ) ![Guile: Neutral Jumping mk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Neutral%20jumping%20mk/n%20j%20mk3.png )

Standing hk

![Guile: Standing hk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Standing%20hk/hk1.png ) ![Guile: Standing hk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Standing%20hk/hk2.png ) ![Guile: Standing hk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Standing%20hk/hk3.png ) ![Guile: Standing hk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Standing%20hk/hk4.png ) ![Guile: Standing hk 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Standing%20hk/hk5.png ) ![Guile: Standing hk 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Standing%20hk/hk6.png ) ![Guile: Standing hk 7]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Standing%20hk/hk7.png )

Standing hp

![Guile: Standing hp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Standing%20hp/hp1.png ) ![Guile: Standing hp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Standing%20hp/hp2.png ) ![Guile: Standing hp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Standing%20hp/hp3.png ) ![Guile: Standing hp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Standing%20hp/hp4.png ) ![Guile: Standing hp 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Standing%20hp/hp5.png ) ![Guile: Standing hp 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Standing%20hp/hp6.png )

Standing lk

![Guile: Standing lk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Standing%20lk/lk1.png ) ![Guile: Standing lk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Standing%20lk/lk2.png ) ![Guile: Standing lk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Standing%20lk/lk3.png ) ![Guile: Standing lk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Standing%20lk/lk4.png ) ![Guile: Standing lk 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Standing%20lk/lk5.png )

Standing lp

![Guile: Standing lp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Standing%20lp/lp1.png ) ![Guile: Standing lp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Standing%20lp/lp2.png ) ![Guile: Standing lp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Standing%20lp/lp3.png ) ![Guile: Standing lp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Standing%20lp/lp4.png ) ![Guile: Standing lp 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Standing%20lp/lp5.png )

Standing mk

![Guile: Standing mk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Standing%20mk/mk1.png ) ![Guile: Standing mk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Standing%20mk/mk2.png ) ![Guile: Standing mk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Standing%20mk/mk3.png ) ![Guile: Standing mk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Standing%20mk/mk4.png ) ![Guile: Standing mk 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Standing%20mk/mk5.png ) ![Guile: Standing mk 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Standing%20mk/mk6.png ) ![Guile: Standing mk 7]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Standing%20mk/mk7.png ) ![Guile: Standing mk 8]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Standing%20mk/mk8.png ) ![Guile: Standing mk 9]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Standing%20mk/mk9.png ) ![Guile: Standing mk 10]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Standing%20mk/mk10.png )

Standing mp

![Guile: Standing mp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Standing%20mp/mp1.png ) ![Guile: Standing mp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Standing%20mp/mp2.png ) ![Guile: Standing mp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Standing%20mp/mp3.png ) ![Guile: Standing mp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Standing%20mp/mp4.png ) ![Guile: Standing mp 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Standing%20mp/mp5.png ) ![Guile: Standing mp 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Standing%20mp/mp6.png )

Unique moves: Throw

![Guile: Throw 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Unique%20moves/Throw/flying%20buster%20drop.png ) ![Guile: Throw 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Unique%20moves/Throw/flying%20mare.png ) ![Guile: Throw 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Unique%20moves/Throw/judo%20throw.png )

Unique moves: Reverse Spin Kick

![Guile: Reverse Spin Kick 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Unique%20moves/Reverse%20Spin%20Kick/rsk1.png ) ![Guile: Reverse Spin Kick 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Unique%20moves/Reverse%20Spin%20Kick/rsk2.png ) ![Guile: Reverse Spin Kick 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Unique%20moves/Reverse%20Spin%20Kick/rsk3.png ) ![Guile: Reverse Spin Kick 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Unique%20moves/Reverse%20Spin%20Kick/rsk4.png ) ![Guile: Reverse Spin Kick 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Unique%20moves/Reverse%20Spin%20Kick/rsk5.png ) ![Guile: Reverse Spin Kick 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Unique%20moves/Reverse%20Spin%20Kick/rsk6.png ) ![Guile: Reverse Spin Kick 7]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Unique%20moves/Reverse%20Spin%20Kick/rsk7.png ) ![Guile: Reverse Spin Kick 8]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Unique%20moves/Reverse%20Spin%20Kick/rsk8.png ) ![Guile: Reverse Spin Kick 9]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Unique%20moves/Reverse%20Spin%20Kick/rsk9.png ) ![Guile: Reverse Spin Kick 10]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Unique%20moves/Reverse%20Spin%20Kick/rsk10.png ) ![Guile: Reverse Spin Kick 11]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Unique%20moves/Reverse%20Spin%20Kick/rsk11.png )

Unique moves: Sommersault Kick Startup

![Guile: Sommersault Kick Startup 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Unique%20moves/Sommersault%20Kick%20startup/sks1.png ) ![Guile: Sommersault Kick Startup 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Unique%20moves/Sommersault%20Kick%20startup/sks2.png ) ![Guile: Sommersault Kick Startup 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Unique%20moves/Sommersault%20Kick%20startup/sks3.png )

Unique moves: Sommersault Kick Active

![Guile: Sommersault Kick Active 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Unique%20moves/Sommersault%20Kick%20active/ska1.png ) ![Guile: Sommersault Kick Active 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Unique%20moves/Sommersault%20Kick%20active/ska2.png ) ![Guile: Sommersault Kick Active 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Unique%20moves/Sommersault%20Kick%20active/ska3.png ) ![Guile: Sommersault Kick Active 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Unique%20moves/Sommersault%20Kick%20active/ska4.png )

Unique moves: Sommersault Kick Recovery

![Guile: Sommersault Kick Recovery 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Unique%20moves/Sommersault%20Kick%20recovery/skr1.png ) ![Guile: Sommersault Kick Recovery 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Unique%20moves/Sommersault%20Kick%20recovery/skr2.png ) ![Guile: Sommersault Kick Recovery 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Unique%20moves/Sommersault%20Kick%20recovery/skr3.png ) ![Guile: Sommersault Kick Recovery 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Unique%20moves/Sommersault%20Kick%20recovery/skr4.png )

Unique moves: Sonic boom hp

![Guile: Sonic boom hp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Unique%20moves/Sonic%20boom%20hp/sbhp1.png ) ![Guile: Sonic boom hp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Unique%20moves/Sonic%20boom%20hp/sbhp2.png ) ![Guile: Sonic boom hp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Unique%20moves/Sonic%20boom%20hp/sbhp3.png ) ![Guile: Sonic boom hp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Unique%20moves/Sonic%20boom%20hp/sbhp4.png ) ![Guile: Sonic boom hp 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Unique%20moves/Sonic%20boom%20hp/sbhp5.png )

Unique moves: Sonic boom lp

![Guile: Sonic boom lp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Unique%20moves/Sonic%20boom%20lp/sblp1.png ) ![Guile: Sonic boom lp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Unique%20moves/Sonic%20boom%20lp/sblp2.png ) ![Guile: Sonic boom lp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Unique%20moves/Sonic%20boom%20lp/sblp3.png ) ![Guile: Sonic boom lp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Unique%20moves/Sonic%20boom%20lp/sblp4.png ) ![Guile: Sonic boom lp 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Unique%20moves/Sonic%20boom%20lp/sblp5.png )

Unique moves: Sonic boom mp

![Guile: Sonic boom mp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Unique%20moves/Sonic%20boom%20mp/sbmp1.png ) ![Guile: Sonic boom mp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Unique%20moves/Sonic%20boom%20mp/sbmp2.png ) ![Guile: Sonic boom mp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Unique%20moves/Sonic%20boom%20mp/sbmp3.png ) ![Guile: Sonic boom mp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Unique%20moves/Sonic%20boom%20mp/sbmp4.png ) ![Guile: Sonic boom mp 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Unique%20moves/Sonic%20boom%20mp/sbmp5.png )

Unique moves: Sonic boom Startup

![Guile: Sonic boom Startup 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Unique%20moves/Sonic%20boom%20startup/sbs1.png ) ![Guile: Sonic boom Startup 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Unique%20moves/Sonic%20boom%20startup/sbs2.png ) ![Guile: Sonic boom Startup 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Unique%20moves/Sonic%20boom%20startup/sbs3.png ) ![Guile: Sonic boom Startup 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Guile/Unique%20moves/Sonic%20boom%20startup/sbs4.png )

#### Ken

Close standing hk

![Ken: Close standing hk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Close%20standing%20hk/cs%20hk1.png ) ![Ken: Close standing hk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Close%20standing%20hk/cs%20hk2.png ) ![Ken: Close standing hk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Close%20standing%20hk/cs%20hk3.png ) ![Ken: Close standing hk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Close%20standing%20hk/cs%20hk4.png ) ![Ken: Close standing hk 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Close%20standing%20hk/cs%20hk5.png ) ![Ken: Close standing hk 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Close%20standing%20hk/cs%20hk6.png )

Close standing hp

![Ken: Close standing hp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Close%20standing%20hp/cs%20hp1.png ) ![Ken: Close standing hp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Close%20standing%20hp/cs%20hp2.png ) ![Ken: Close standing hp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Close%20standing%20hp/cs%20hp3.png ) ![Ken: Close standing hp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Close%20standing%20hp/cs%20hp4.png ) ![Ken: Close standing hp 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Close%20standing%20hp/cs%20hp5.png )

Close standing lk

![Ken: Close standing lk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Close%20standing%20lk/cs%20lk1.png ) ![Ken: Close standing lk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Close%20standing%20lk/cs%20lk2.png ) ![Ken: Close standing lk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Close%20standing%20lk/cs%20lk3.png ) ![Ken: Close standing lk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Close%20standing%20lk/cs%20lk4.png ) ![Ken: Close standing lk 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Close%20standing%20lk/cs%20lk5.png )

Close standing lp

![Ken: Close standing lp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Close%20standing%20lp/cs%20lp1.png ) ![Ken: Close standing lp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Close%20standing%20lp/cs%20lp2.png ) ![Ken: Close standing lp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Close%20standing%20lp/cs%20lp3.png )

Close standing mk

![Ken: Close standing mk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Close%20standing%20mk/cs%20mk1.png ) ![Ken: Close standing mk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Close%20standing%20mk/cs%20mk2.png ) ![Ken: Close standing mk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Close%20standing%20mk/cs%20mk3.png ) ![Ken: Close standing mk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Close%20standing%20mk/cs%20mk4.png ) ![Ken: Close standing mk 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Close%20standing%20mk/cs%20mk5.png ) ![Ken: Close standing mk 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Close%20standing%20mk/cs%20mk6.png )

Close standing mp

![Ken: Close standing mp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Close%20standing%20mp/cs%20mp1.png ) ![Ken: Close standing mp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Close%20standing%20mp/cs%20mp2.png ) ![Ken: Close standing mp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Close%20standing%20mp/cs%20mp3.png ) ![Ken: Close standing mp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Close%20standing%20mp/cs%20mp4.png ) ![Ken: Close standing mp 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Close%20standing%20mp/cs%20mp5.png ) ![Ken: Close standing mp 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Close%20standing%20mp/cs%20mp6.png ) ![Ken: Close standing mp 7]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Close%20standing%20mp/cs%20mp7.png )

Crouching hk

![Ken: Crouching hk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Crouching%20hk/c%20hk1.png ) ![Ken: Crouching hk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Crouching%20hk/c%20hk2.png ) ![Ken: Crouching hk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Crouching%20hk/c%20hk3.png ) ![Ken: Crouching hk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Crouching%20hk/c%20hk4.png ) ![Ken: Crouching hk 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Crouching%20hk/c%20hk5.png )

Crouching hp

![Ken: Crouching hp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Crouching%20hp/c%20hp1.png ) ![Ken: Crouching hp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Crouching%20hp/c%20hp2.png ) ![Ken: Crouching hp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Crouching%20hp/c%20hp3.png ) ![Ken: Crouching hp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Crouching%20hp/c%20hp4.png ) ![Ken: Crouching hp 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Crouching%20hp/c%20hp5.png ) ![Ken: Crouching hp 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Crouching%20hp/c%20hp6.png )

Crouching lk

![Ken: Crouching lk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Crouching%20lk/c%20lk1.png ) ![Ken: Crouching lk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Crouching%20lk/c%20lk2.png ) ![Ken: Crouching lk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Crouching%20lk/c%20lk3.png ) ![Ken: Crouching lk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Crouching%20lk/c%20lk4.png )

Crouching lp

![Ken: Crouching lp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Crouching%20lp/c%20lp1.png ) ![Ken: Crouching lp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Crouching%20lp/c%20lp2.png ) ![Ken: Crouching lp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Crouching%20lp/c%20lp3.png ) ![Ken: Crouching lp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Crouching%20lp/c%20lp4.png )

Crouching mk

![Ken: Crouching mk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Crouching%20mk/c%20mk1.png ) ![Ken: Crouching mk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Crouching%20mk/c%20mk2.png ) ![Ken: Crouching mk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Crouching%20mk/c%20mk3.png ) ![Ken: Crouching mk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Crouching%20mk/c%20mk4.png ) ![Ken: Crouching mk 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Crouching%20mk/c%20mk5.png ) ![Ken: Crouching mk 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Crouching%20mk/c%20mk6.png )

Crouching mp

![Ken: Crouching mp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Crouching%20mp/c%20mp1.png ) ![Ken: Crouching mp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Crouching%20mp/c%20mp2.png ) ![Ken: Crouching mp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Crouching%20mp/c%20mp3.png ) ![Ken: Crouching mp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Crouching%20mp/c%20mp4.png ) ![Ken: Crouching mp 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Crouching%20mp/c%20mp5.png ) ![Ken: Crouching mp 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Crouching%20mp/c%20mp6.png )

Diagonal Jumping hk

![Ken: Diagonal Jumping hk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Diagonal%20jumping%20hk/d%20j%20hk1.png ) ![Ken: Diagonal Jumping hk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Diagonal%20jumping%20hk/d%20j%20hk2.png ) ![Ken: Diagonal Jumping hk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Diagonal%20jumping%20hk/d%20j%20hk3.png ) ![Ken: Diagonal Jumping hk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Diagonal%20jumping%20hk/d%20j%20hk4.png ) ![Ken: Diagonal Jumping hk 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Diagonal%20jumping%20hk/d%20j%20hk5.png ) ![Ken: Diagonal Jumping hk 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Diagonal%20jumping%20hk/d%20j%20hk6.png ) ![Ken: Diagonal Jumping hk 7]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Diagonal%20jumping%20hk/d%20j%20hk7.png )

Diagonal Jumping hp

![Ken: Diagonal Jumping hp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Diagonal%20Jumping%20hp/d%20j%20hp1.png ) ![Ken: Diagonal Jumping hp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Diagonal%20Jumping%20hp/d%20j%20hp2.png ) ![Ken: Diagonal Jumping hp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Diagonal%20Jumping%20hp/d%20j%20hp3.png ) ![Ken: Diagonal Jumping hp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Diagonal%20Jumping%20hp/d%20j%20hp4.png ) ![Ken: Diagonal Jumping hp 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Diagonal%20Jumping%20hp/d%20j%20hp5.png ) ![Ken: Diagonal Jumping hp 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Diagonal%20Jumping%20hp/d%20j%20hp6.png ) ![Ken: Diagonal Jumping hp 7]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Diagonal%20Jumping%20hp/d%20j%20hp7.png )

Diagonal Jumping lk

![Ken: Diagonal Jumping lk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Diagonal%20jumping%20lk/d%20j%20lk1.png ) ![Ken: Diagonal Jumping lk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Diagonal%20jumping%20lk/d%20j%20lk2.png ) ![Ken: Diagonal Jumping lk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Diagonal%20jumping%20lk/d%20j%20lk3.png )

Diagonal Jumping lp

![Ken: Diagonal Jumping lp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Diagonal%20jumping%20lp/d%20j%20lp%201.png ) ![Ken: Diagonal Jumping lp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Diagonal%20jumping%20lp/d%20j%20lp2.png )

Diagonal Jumping mk

![Ken: Diagonal Jumping mk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Diagonal%20jumping%20mk/d%20j%20mk1.png ) ![Ken: Diagonal Jumping mk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Diagonal%20jumping%20mk/d%20j%20mk2.png ) ![Ken: Diagonal Jumping mk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Diagonal%20jumping%20mk/d%20j%20mk3.png ) ![Ken: Diagonal Jumping mk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Diagonal%20jumping%20mk/d%20j%20mk4.png ) ![Ken: Diagonal Jumping mk 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Diagonal%20jumping%20mk/d%20j%20mk5.png ) ![Ken: Diagonal Jumping mk 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Diagonal%20jumping%20mk/d%20j%20mk6.png ) ![Ken: Diagonal Jumping mk 7]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Diagonal%20jumping%20mk/d%20j%20mk7.png )

Miscelanious animations: Crouching reel

![Ken: Crouching reel 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Misc%20animations/Crouching%20reel/cr1.png ) ![Ken: Crouching reel 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Misc%20animations/Crouching%20reel/cr2.png ) ![Ken: Crouching reel 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Misc%20animations/Crouching%20reel/cr3.png )

Miscelanious animations: Dizzy

![Ken: Dizzy 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Misc%20animations/Dizzy/d1.png ) ![Ken: Dizzy 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Misc%20animations/Dizzy/d2.png ) ![Ken: Dizzy 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Misc%20animations/Dizzy/d3.png )

Miscelanious animations: Standing gut reel

![Ken: Standing gut reel 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Misc%20animations/Standing%20gut%20reel/sgr1.png ) ![Ken: Standing gut reel 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Misc%20animations/Standing%20gut%20reel/sgr2.png ) ![Ken: Standing gut reel 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Misc%20animations/Standing%20gut%20reel/sgr3.png ) ![Ken: Standing gut reel 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Misc%20animations/Standing%20gut%20reel/sgr4.png )

Miscelanious animations: Standing reel

![Ken: Standing reel 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Misc%20animations/Standing%20reel/sr1.png ) ![Ken: Standing reel 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Misc%20animations/Standing%20reel/sr2.png ) ![Ken: Standing reel 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Misc%20animations/Standing%20reel/sr3.png ) ![Ken: Standing reel 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Misc%20animations/Standing%20reel/sr4.png )

Miscelanious animations: Walk

![Ken: Walk Backwards]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Misc%20animations/Walk/backward.png ) ![Ken: Neutral]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Misc%20animations/Walk/neutral.png ) ![Ken: Walk Forwards]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Misc%20animations/Walk/forward.png ) ![Ken: Crouch]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Misc%20animations/Walk/crouch.png )

Neutral Diagonal Jumping mp

![Ken: Neutral Diagonal Jumping mp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Neutral%20Diagonal%20Jumping%20mp/nd%20j%20mp1.png ) ![Ken: Neutral Diagonal Jumping mp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Neutral%20Diagonal%20Jumping%20mp/nd%20j%20mp2.png ) ![Ken: Neutral Diagonal Jumping mp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Neutral%20Diagonal%20Jumping%20mp/nd%20j%20mp3.png ) ![Ken: Neutral Diagonal Jumping mp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Neutral%20Diagonal%20Jumping%20mp/nd%20j%20mp4.png ) ![Ken: Neutral Diagonal Jumping mp 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Neutral%20Diagonal%20Jumping%20mp/nd%20j%20mp5.png ) ![Ken: Neutral Diagonal Jumping mp 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Neutral%20Diagonal%20Jumping%20mp/nd%20j%20mp6.png ) ![Ken: Neutral Diagonal Jumping mp 7]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Neutral%20Diagonal%20Jumping%20mp/nd%20j%20mp7.png )

Neutral Jumping lp

![Ken: Neutral Jumping lp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Neutral%20Jumping%20lp/n%20j%20lp1.png ) ![Ken: Neutral Jumping lp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Neutral%20Jumping%20lp/n%20j%20lp2.png )

Neutral Jumping lk

![Ken: Neutral Jumping lk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Neutral%20Jumping%20lk/n%20j%20lk1.png ) ![Ken: Neutral Jumping lk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Neutral%20Jumping%20lk/n%20j%20lk2.png ) ![Ken: Neutral Jumping lk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Neutral%20Jumping%20lk/n%20j%20lk3.png )

Neutral Jumping hk

![Ken: Neutral Jumping hk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Neutral%20jumping%20hk/n%20j%20hk1.png ) ![Ken: Neutral Jumping hk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Neutral%20jumping%20hk/n%20j%20hk2.png ) ![Ken: Neutral Jumping hk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Neutral%20jumping%20hk/n%20j%20hk3.png ) ![Ken: Neutral Jumping hk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Neutral%20jumping%20hk/n%20j%20hk4.png ) ![Ken: Neutral Jumping hk 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Neutral%20jumping%20hk/n%20j%20hk5.png ) ![Ken: Neutral Jumping hk 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Neutral%20jumping%20hk/n%20j%20hk6.png ) ![Ken: Neutral Jumping hk 7]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Neutral%20jumping%20hk/n%20j%20hk7.png )

Neutral Jumping hp

![Ken: Neutral Jumping hp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Neutral%20jumping%20hp/n%20j%20hp1.png ) ![Ken: Neutral Jumping hp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Neutral%20jumping%20hp/n%20j%20hp2.png ) ![Ken: Neutral Jumping hp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Neutral%20jumping%20hp/n%20j%20hp3.png ) ![Ken: Neutral Jumping hp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Neutral%20jumping%20hp/n%20j%20hp4.png ) ![Ken: Neutral Jumping hp 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Neutral%20jumping%20hp/n%20j%20hp5.png ) ![Ken: Neutral Jumping hp 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Neutral%20jumping%20hp/n%20j%20hp6.png ) ![Ken: Neutral Jumping hp 7]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Neutral%20jumping%20hp/n%20j%20hp7.png )

Neutral Jumping mk

![Ken: Neutral Jumping mk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Neutral%20jumping%20mk/n%20j%20mk1.png ) ![Ken: Neutral Jumping mk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Neutral%20jumping%20mk/n%20j%20mk2.png ) ![Ken: Neutral Jumping mk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Neutral%20jumping%20mk/n%20j%20mk3.png ) ![Ken: Neutral Jumping mk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Neutral%20jumping%20mk/n%20j%20mk4.png ) ![Ken: Neutral Jumping mk 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Neutral%20jumping%20mk/n%20j%20mk5.png )

Standing hk

![Ken: Standing hk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Standing%20hk/hk1.png ) ![Ken: Standing hk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Standing%20hk/hk2.png ) ![Ken: Standing hk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Standing%20hk/hk3.png ) ![Ken: Standing hk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Standing%20hk/hk4.png ) ![Ken: Standing hk 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Standing%20hk/hk5.png )

Standing hp

![Ken: Standing hp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Standing%20hp/hp1.png ) ![Ken: Standing hp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Standing%20hp/hp2.png ) ![Ken: Standing hp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Standing%20hp/hp3.png ) ![Ken: Standing hp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Standing%20hp/hp4.png ) ![Ken: Standing hp 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Standing%20hp/hp5.png ) ![Ken: Standing hp 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Standing%20hp/hp6.png )

Standing lk

![Ken: Standing lk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Standing%20lk/lk1.png ) ![Ken: Standing lk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Standing%20lk/lk2.png ) ![Ken: Standing lk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Standing%20lk/lk3.png ) ![Ken: Standing lk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Standing%20lk/lk4.png ) ![Ken: Standing lk 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Standing%20lk/lk5.png )

Standing lp

![Ken: Standing lp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Standing%20lp/lp1.png ) ![Ken: Standing lp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Standing%20lp/lp2.png ) ![Ken: Standing lp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Standing%20lp/lp3.png ) ![Ken: Standing lp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Standing%20lp/lp4.png )

Standing mk

![Ken: Standing mk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Standing%20mk/mk1.png ) ![Ken: Standing mk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Standing%20mk/mk2.png ) ![Ken: Standing mk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Standing%20mk/mk3.png ) ![Ken: Standing mk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Standing%20mk/mk4.png ) ![Ken: Standing mk 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Standing%20mk/mk5.png )

Standing mp

![Ken: Standing mp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Standing%20mp/mp1.png ) ![Ken: Standing mp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Standing%20mp/mp2.png ) ![Ken: Standing mp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Standing%20mp/mp3.png ) ![Ken: Standing mp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Standing%20mp/mp4.png ) ![Ken: Standing mp 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Standing%20mp/mp5.png ) ![Ken: Standing mp 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Standing%20mp/mp6.png )

Unique moves: Throw

![Ken: Throw 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Unique%20moves/Throw/thow.png )

Unique moves: Hadoken Startup

![Ken: Hadoken Startup 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Unique%20moves/Hadoken%20startup/hs1.png ) ![Ken: Hadoken Startup 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Unique%20moves/Hadoken%20startup/hs2.png ) ![Ken: Hadoken Startup 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Unique%20moves/Hadoken%20startup/hs3.png ) ![Ken: Hadoken Startup 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Unique%20moves/Hadoken%20startup/hs4.png )

Unique moves: Hadoken active hp

![Ken: Hadoken active hp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Unique%20moves/Hadoken%20active%20hp/ha%20hp1.png ) ![Ken: Hadoken active hp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Unique%20moves/Hadoken%20active%20hp/ha%20hp2.png ) ![Ken: Hadoken active hp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Unique%20moves/Hadoken%20active%20hp/ha%20hp3.png ) ![Ken: Hadoken active hp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Unique%20moves/Hadoken%20active%20hp/ha%20hp4.png )

Unique moves: Hadoken Active lp

![Ken: Hadoken Active lp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Unique%20moves/Hadoken%20active%20lp/ha%20lp1.png ) ![Ken: Hadoken Active lp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Unique%20moves/Hadoken%20active%20lp/ha%20lp2.png ) ![Ken: Hadoken Active lp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Unique%20moves/Hadoken%20active%20lp/ha%20lp3.png ) ![Ken: Hadoken Active lp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Unique%20moves/Hadoken%20active%20lp/ha%20lp4.png )



Unique moves: Hadoken active mp

![Ken: Hadoken active mp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Unique%20moves/Hadoken%20active%20mp/ha%20mp1.png ) ![Ken: Hadoken active mp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Unique%20moves/Hadoken%20active%20mp/ha%20mp2.png ) ![Ken: Hadoken active mp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Unique%20moves/Hadoken%20active%20mp/ha%20mp3.png ) ![Ken: Hadoken active mp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Unique%20moves/Hadoken%20active%20mp/ha%20mp4.png )

Unique moves: Shoryuken

![Ken: Shoryuken 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Unique%20moves/Shoryuken/s1.png ) ![Ken: Shoryuken 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Unique%20moves/Shoryuken/s2.png ) ![Ken: Shoryuken 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Unique%20moves/Shoryuken/s3.png ) ![Ken: Shoryuken 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Unique%20moves/Shoryuken/s4.png ) ![Ken: Shoryuken 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Unique%20moves/Shoryuken/s5.png ) ![Ken: Shoryuken 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Unique%20moves/Shoryuken/s6.png )

Unique moves: Tatsumaki Starup

![Ken: Tatsumaki Startup 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Unique%20moves/Tatsumaki%20startup/ts1.png ) ![Ken: Tatsumaki Startup 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Unique%20moves/Tatsumaki%20startup/ts2.png ) ![Ken: Tatsumaki Startup 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Unique%20moves/Tatsumaki%20startup/ts3.png )

Unique moves: Tatsumaki Active

![Ken: Tatsumaki Active 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Unique%20moves/Tatsumaki%20active/ta1.png ) ![Ken: Tatsumaki Active 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Unique%20moves/Tatsumaki%20active/ta2.png ) ![Ken: Tatsumaki Active 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Unique%20moves/Tatsumaki%20active/ta3.png ) ![Ken: Tatsumaki Active 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Unique%20moves/Tatsumaki%20active/ta4.png )

Unique moves: Tatsumaki Recovery

![Ken: Tatsumaki Recovery 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Unique%20moves/Tatsumaki%20recovery/tr1.png ) ![Ken: Tatsumaki Recovery 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Unique%20moves/Tatsumaki%20recovery/tr2.png ) ![Ken: Tatsumaki Recovery 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Unique%20moves/Tatsumaki%20recovery/tr3.png ) ![Ken: Tatsumaki Recovery 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ken/Unique%20moves/Tatsumaki%20recovery/tr4.png )

#### Ryu

Close standing hk

![Ryu: Close standing hk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Close%20standing%20hk/cs%20hk%201.png ) ![Ryu: Close standing hk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Close%20standing%20hk/cs%20hk%202.png ) ![Ryu: Close standing hk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Close%20standing%20hk/cs%20hk%203.png ) ![Ryu: Close standing hk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Close%20standing%20hk/cs%20hk%204.png ) ![Ryu: Close standing hk 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Close%20standing%20hk/cs%20hk%205.png ) ![Ryu: Close standing hk 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Close%20standing%20hk/cs%20hk%206.png )

Close standing hp

![Ryu: Close standing hp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Close%20standing%20hp/cs%20hp%201.png ) ![Ryu: Close standing hp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Close%20standing%20hp/cs%20hp%202.png ) ![Ryu: Close standing hp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Close%20standing%20hp/cs%20hp%203.png ) ![Ryu: Close standing hp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Close%20standing%20hp/cs%20hp%204.png ) ![Ryu: Close standing hp 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Close%20standing%20hp/cs%20hp%205.png )

Close standing lk

![Ryu: Close standing lk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Close%20standing%20lk/cs%20lk%201.png ) ![Ryu: Close standing lk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Close%20standing%20lk/cs%20lk%202.png ) ![Ryu: Close standing lk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Close%20standing%20lk/cs%20lk%203.png ) ![Ryu: Close standing lk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Close%20standing%20lk/cs%20lk%204.png ) ![Ryu: Close standing lk 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Close%20standing%20lk/cs%20lk%205.png )

Close standing lp

![Ryu: Close standing lp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Close%20standing%20lp/cs%20lp1.png ) ![Ryu: Close standing lp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Close%20standing%20lp/cs%20lp2.png ) ![Ryu: Close standing lp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Close%20standing%20lp/cs%20lp%203.png )

Close standing mk

![Ryu: Close standing mk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Close%20standing%20mk/cs%20mk%201.png ) ![Ryu: Close standing mk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Close%20standing%20mk/cs%20mk%202.png ) ![Ryu: Close standing mk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Close%20standing%20mk/cs%20mk%203.png ) ![Ryu: Close standing mk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Close%20standing%20mk/cs%20mk%204.png ) ![Ryu: Close standing mk 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Close%20standing%20mk/cs%20mk%205.png ) ![Ryu: Close standing mk 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Close%20standing%20mk/cs%20mk%206.png )

Close standing mp

![Ryu: Close standing mp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Close%20standing%20mp/cs%20mp%201.png ) ![Ryu: Close standing mp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Close%20standing%20mp/cs%20mp%202.png ) ![Ryu: Close standing mp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Close%20standing%20mp/cs%20mp%203.png ) ![Ryu: Close standing mp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Close%20standing%20mp/cs%20mp%204.png ) ![Ryu: Close standing mp 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Close%20standing%20mp/cs%20mp%205.png ) ![Ryu: Close standing mp 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Close%20standing%20mp/cs%20mp%206.png ) ![Ryu: Close standing mp 7]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Close%20standing%20mp/cs%20mp%207.png )

Crouching hk

![Ryu: Crouching hk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Crouching%20hk/c%20hk%201.png ) ![Ryu: Crouching hk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Crouching%20hk/c%20hk%202.png ) ![Ryu: Crouching hk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Crouching%20hk/c%20hk%203.png ) ![Ryu: Crouching hk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Crouching%20hk/c%20hk%204.png ) ![Ryu: Crouching hk 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Crouching%20hk/c%20hk%205.png )

Crouching hp

![Ryu: Crouching hp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Crouching%20hp/c%20hp%201.png ) ![Ryu: Crouching hp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Crouching%20hp/c%20hp%202.png ) ![Ryu: Crouching hp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Crouching%20hp/c%20hp%203.png ) ![Ryu: Crouching hp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Crouching%20hp/c%20hp%204.png ) ![Ryu: Crouching hp 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Crouching%20hp/c%20hp%205.png ) ![Ryu: Crouching hp 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Crouching%20hp/c%20hp%206.png )

Crouching lk

![Ryu: Crouching lk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Crouching%20lk/c%20lk%201.png ) ![Ryu: Crouching lk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Crouching%20lk/c%20lk%202.png ) ![Ryu: Crouching lk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Crouching%20lk/c%20lk%203.png ) ![Ryu: Crouching lk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Crouching%20lk/c%20lk%204.png )

Crouching lp

![Ryu: Crouching lp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Crouching%20lp/c%20lp%201.png ) ![Ryu: Crouching lp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Crouching%20lp/c%20lp%202.png ) ![Ryu: Crouching lp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Crouching%20lp/c%20lp%203.png ) ![Ryu: Crouching lp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Crouching%20lp/c%20lp%204.png )

Crouching mk

![Ryu: Crouching mk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Crouching%20mk/c%20mk%201.png ) ![Ryu: Crouching mk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Crouching%20mk/c%20mk%202.png ) ![Ryu: Crouching mk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Crouching%20mk/c%20mk%203.png ) ![Ryu: Crouching mk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Crouching%20mk/c%20mk%204.png ) ![Ryu: Crouching mk 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Crouching%20mk/c%20mk%205.png ) ![Ryu: Crouching mk 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Crouching%20mk/c%20mk%206.png )

Crouching mp

![Ryu: Crouching mp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Crouching%20mp/c%20mp%201.png ) ![Ryu: Crouching mp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Crouching%20mp/c%20mp%202.png ) ![Ryu: Crouching mp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Crouching%20mp/c%20mp%203.png ) ![Ryu: Crouching mp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Crouching%20mp/c%20mp%204.png ) ![Ryu: Crouching mp 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Crouching%20mp/c%20mp%205.png ) ![Ryu: Crouching mp 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Crouching%20mp/c%20mp%206.png )

Diagonal Jumping hp

![Ryu: Diagonal Jumping hp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Diagonal%20Jumping%20hp/d%20j%20hp1.png ) ![Ryu: Diagonal Jumping hp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Diagonal%20Jumping%20hp/d%20j%20hp2.png ) ![Ryu: Diagonal Jumping hp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Diagonal%20Jumping%20hp/d%20j%20hp3.png ) ![Ryu: Diagonal Jumping hp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Diagonal%20Jumping%20hp/d%20j%20hp4.png ) ![Ryu: Diagonal Jumping hp 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Diagonal%20Jumping%20hp/d%20j%20hp5.png ) ![Ryu: Diagonal Jumping hp 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Diagonal%20Jumping%20hp/d%20j%20hp6.png ) ![Ryu: Diagonal Jumping hp 7]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Diagonal%20Jumping%20hp/d%20j%20hp%207.png )

Diagonal Jumping hk

![Ryu: Diagonal Jumping hk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Diagonal%20jumping%20hk/d%20j%20hk1.png ) ![Ryu: Diagonal Jumping hk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Diagonal%20jumping%20hk/d%20j%20hk2.png ) ![Ryu: Diagonal Jumping hk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Diagonal%20jumping%20hk/d%20j%20hk3.png ) ![Ryu: Diagonal Jumping hk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Diagonal%20jumping%20hk/d%20j%20hk4.png ) ![Ryu: Diagonal Jumping hk 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Diagonal%20jumping%20hk/d%20j%20hk5.png ) ![Ryu: Diagonal Jumping hk 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Diagonal%20jumping%20hk/d%20j%20hk6.png ) ![Ryu: Diagonal Jumping hk 7]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Diagonal%20jumping%20hk/d%20j%20hk7.png )

Diagonal Jumping lp

![Ryu: Diagonal Jumping lp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Diagonal%20Jumping%20lp/d%20j%20lp1.png ) ![Ryu: Diagonal Jumping lp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Diagonal%20Jumping%20lp/d%20j%20lp2.png )
 
Diagonal Jumping lk

![Ryu: Diagonal Jumping lk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Diagonal%20jumping%20lk/d%20j%20lk1.png ) ![Ryu: Diagonal Jumping lk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Diagonal%20jumping%20lk/d%20j%20lk2.png ) ![Ryu: Diagonal Jumping lk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Diagonal%20jumping%20lk/d%20j%20lk3.png )

Diagonal Jumping mk

![Ryu: Diagonal Jumping mk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Diagonal%20jumping%20mk/d%20j%20mk1.png ) ![Ryu: Diagonal Jumping mk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Diagonal%20jumping%20mk/d%20j%20mk2.png ) ![Ryu: Diagonal Jumping mk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Diagonal%20jumping%20mk/d%20j%20mk3.png ) ![Ryu: Diagonal Jumping mk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Diagonal%20jumping%20mk/d%20j%20mk4.png ) ![Ryu: Diagonal Jumping mk 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Diagonal%20jumping%20mk/d%20j%20mk5.png ) ![Ryu: Diagonal Jumping mk 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Diagonal%20jumping%20mk/d%20j%20mk6.png ) ![Ryu: Diagonal Jumping mk 7]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Diagonal%20jumping%20mk/d%20j%20mk7.png )

Miscelanious animations: Crouching reel

![Ryu: Crouching reel 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Misc%20animations/Crouching%20reel/cr1.png ) ![Ryu: Crouching reel 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Misc%20animations/Crouching%20reel/cr2.png ) ![Ryu: Crouching reel 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Misc%20animations/Crouching%20reel/cr3.png )

Miscelanious animations: Dizzy

![Ryu: Dizzy 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Misc%20animations/Dizzy/d1.png ) ![Ryu: Dizzy 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Misc%20animations/Dizzy/d2.png ) ![Ryu: Dizzy 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Misc%20animations/Dizzy/d3.png )

Miscelanious animations: Standing gut reel

![Ryu: Standing gut reel 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Misc%20animations/Standing%20gut%20reel/sgr1.png ) ![Ryu: Standing gut reel 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Misc%20animations/Standing%20gut%20reel/sgr2.png ) ![Ryu: Standing gut reel 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Misc%20animations/Standing%20gut%20reel/sgr3.png ) ![Ryu: Standing gut reel 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Misc%20animations/Standing%20gut%20reel/sgr4.png )

Miscelanious animations: Standing reel

![Ryu: Standing reel 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Misc%20animations/Standing%20reel/sr1.png ) ![Ryu: Standing reel 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Misc%20animations/Standing%20reel/sr2.png ) ![Ryu: Standing reel 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Misc%20animations/Standing%20reel/sr3.png ) ![Ryu: Standing reel 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Misc%20animations/Standing%20reel/sr4.png )

Miscelanious animations: Walk

![Ryu: Walk Backwards]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Misc%20animations/Walk/Back.png ) ![Ryu: Neutral]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Misc%20animations/Walk/Neutral.png ) ![Ryu: Walk Forwards]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Misc%20animations/Walk/Forward.png ) ![Ryu: Crouch]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Misc%20animations/Walk/Crouch.png )

Neutral Diagonal Jumping mp

![Ryu: Neutral Diagonal Jumping mp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Neutral%20Diagonal%20Jumping%20mp/nd%20j%20mp1.png ) ![Ryu: Neutral Diagonal Jumping mp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Neutral%20Diagonal%20Jumping%20mp/nd%20j%20mp2.png ) ![Ryu: Neutral Diagonal Jumping mp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Neutral%20Diagonal%20Jumping%20mp/nd%20j%20mp3.png ) ![Ryu: Neutral Diagonal Jumping mp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Neutral%20Diagonal%20Jumping%20mp/nd%20j%20mp4.png ) ![Ryu: Neutral Diagonal Jumping mp 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Neutral%20Diagonal%20Jumping%20mp/nd%20j%20mp5.png ) ![Ryu: Neutral Diagonal Jumping mp 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Neutral%20Diagonal%20Jumping%20mp/nd%20j%20mp6.png ) ![Ryu: Neutral Diagonal Jumping mp 7]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Neutral%20Diagonal%20Jumping%20mp/nd%20j%20mp7.png )

Neutral Jumping lk

![Ryu: Neutral Jumping lk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Neutral%20Jumping%20lk/n%20j%20lk1.png ) ![Ryu: Neutral Jumping lk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Neutral%20Jumping%20lk/n%20j%20lk3.png ) ![Ryu: Neutral Jumping lk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Neutral%20Jumping%20lk/n%20j%20lk3.png )

Neutral Jumping lp

![Ryu: Neutral Jumping lp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Neutral%20Jumping%20lp/n%20j%20lp1.png ) ![Ryu: Neutral Jumping lp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Neutral%20Jumping%20lp/n%20j%20lp2.png )

Neutral Jumping hk

![Ryu: Neutral Jumping hk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Neutral%20jumping%20hk/n%20j%20hk1.png ) ![Ryu: Neutral Jumping hk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Neutral%20jumping%20hk/n%20j%20hk2.png ) ![Ryu: Neutral Jumping hk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Neutral%20jumping%20hk/n%20j%20hk3.png ) ![Ryu: Neutral Jumping hk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Neutral%20jumping%20hk/n%20j%20hk4.png ) ![Ryu: Neutral Jumping hk 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Neutral%20jumping%20hk/n%20j%20hk5.png ) ![Ryu: Neutral Jumping hk 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Neutral%20jumping%20hk/n%20j%20hk6.png ) ![Ryu: Neutral Jumping hk 7]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Neutral%20jumping%20hk/n%20j%20hk7.png )

Neutral Jumping hp

![Ryu: Neutral Jumping hp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Neutral%20jumping%20hp/n%20j%20hp1.png ) ![Ryu: Neutral Jumping hp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Neutral%20jumping%20hp/n%20j%20hp2.png ) ![Ryu: Neutral Jumping hp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Neutral%20jumping%20hp/n%20j%20hp3.png ) ![Ryu: Neutral Jumping hp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Neutral%20jumping%20hp/n%20j%20hp4.png ) ![Ryu: Neutral Jumping hp 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Neutral%20jumping%20hp/n%20j%20hp5.png ) ![Ryu: Neutral Jumping hp 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Neutral%20jumping%20hp/n%20j%20hp6.png ) ![Ryu: Neutral Jumping hp 7]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Neutral%20jumping%20hp/n%20j%20hp7.png )

Neutral Jumping mk

![Ryu: Neutral Jumping mk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Neutral%20jumping%20mk/n%20j%20mk1.png ) ![Ryu: Neutral Jumping mk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Neutral%20jumping%20mk/n%20j%20mk2.png ) ![Ryu: Neutral Jumping mk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Neutral%20jumping%20mk/n%20j%20mk3.png ) ![Ryu: Neutral Jumping mk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Neutral%20jumping%20mk/n%20j%20mk4.png ) ![Ryu: Neutral Jumping mk 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Neutral%20jumping%20mk/n%20j%20mk5.png )

Standing hk

![Ryu: Standing hk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Standing%20hk/hk1.png ) ![Ryu: Standing hk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Standing%20hk/hk2.png ) ![Ryu: Standing hk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Standing%20hk/hk3.png ) ![Ryu: Standing hk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Standing%20hk/hk4.png ) ![Ryu: Standing hk 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Standing%20hk/hk5.png )

Standing hp

![Ryu: Standing hp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Standing%20hp/hp1.png ) ![Ryu: Standing hp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Standing%20hp/hp2.png ) ![Ryu: Standing hp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Standing%20hp/hp3.png ) ![Ryu: Standing hp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Standing%20hp/hp4.png ) ![Ryu: Standing hp 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Standing%20hp/hp5.png ) ![Ryu: Standing hp 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Standing%20hp/hp6.png )

Standing lk

![Ryu: Standing lk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Standing%20lk/lk1.png ) ![Ryu: Standing lk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Standing%20lk/lk2.png ) ![Ryu: Standing lk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Standing%20lk/lk3.png ) ![Ryu: Standing lk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Standing%20lk/lk4.png ) ![Ryu: Standing lk 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Standing%20lk/lk5.png )

Standing lp

![Ryu: Standing lp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Standing%20lp/lp1.png ) ![Ryu: Standing lp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Standing%20lp/lp2.png ) ![Ryu: Standing lp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Standing%20lp/lp3.png ) ![Ryu: Standing lp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Standing%20lp/lp4.png )

Standing mk

![Ryu: Standing mk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Standing%20mk/mk1.png ) ![Ryu: Standing mk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Standing%20mk/mk2.png ) ![Ryu: Standing mk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Standing%20mk/mk3.png ) ![Ryu: Standing mk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Standing%20mk/mk4.png ) ![Ryu: Standing mk 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Standing%20mk/mk5.png )

Standing mp

![Ryu: Standing mp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Standing%20mp/mp1.png ) ![Ryu: Standing mp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Standing%20mp/mp2.png ) ![Ryu: Standing mp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Standing%20mp/mp3.png ) ![Ryu: Standing mp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Standing%20mp/mp4.png ) ![Ryu: Standing mp 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Standing%20mp/mp5.png ) ![Ryu: Standing mp 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Standing%20mp/mp6.png )

Unique moves: Throw

![Ryu: Throw 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Unique%20moves/Throw/t1.png )

Unique moves: Hadoken startup

![Ryu: Hadoken Startup 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Unique%20moves/Hadoken%20startup/hs%201.png ) ![Ryu: Hadoken Startup 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Unique%20moves/Hadoken%20startup/hs%202.png ) ![Ryu: Hadoken Startup 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Unique%20moves/Hadoken%20startup/hs%203.png ) ![Ryu: Hadoken Startup 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Unique%20moves/Hadoken%20startup/hs%204.png )

Unique moves: Hadoken hp

![Ryu: Hadoken hp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Unique%20moves/Hadoken%20hp/hhp1.png ) ![Ryu: Hadoken hp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Unique%20moves/Hadoken%20hp/hhp2.png ) ![Ryu: Hadoken hp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Unique%20moves/Hadoken%20hp/hhp3.png ) ![Ryu: Hadoken hp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Unique%20moves/Hadoken%20hp/hhp4.png )

Unique moves: Hadoken lp

![Ryu: Hadoken lp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Unique%20moves/Hadoken%20lp/hlp1.png ) ![Ryu: Hadoken lp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Unique%20moves/Hadoken%20lp/hlp2.png ) ![Ryu: Hadoken lp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Unique%20moves/Hadoken%20lp/hlp3.png ) ![Ryu: Hadoken lp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Unique%20moves/Hadoken%20lp/hlp4.png )

Unique moves: Hadoken mp

![Ryu: Hadoken mp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Unique%20moves/Hadoken%20mp/hmp1.png ) ![Ryu: Hadoken mp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Unique%20moves/Hadoken%20mp/hmp2.png ) ![Ryu: Hadoken mp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Unique%20moves/Hadoken%20mp/hmp3.png ) ![Ryu: Hadoken mp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Unique%20moves/Hadoken%20mp/hmp4.png )

Unique moves: Shoryuken

![Ryu: Shoryuken 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Unique%20moves/Shoryuken/s1.png ) ![Ryu: Shoryuken 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Unique%20moves/Shoryuken/s2.png ) ![Ryu: Shoryuken 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Unique%20moves/Shoryuken/s3.png ) ![Ryu: Shoryuken 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Unique%20moves/Shoryuken/s4.png ) ![Ryu: Shoryuken 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Unique%20moves/Shoryuken/s5.png ) ![Ryu: Shoryuken 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Unique%20moves/Shoryuken/s6.png )

Unique moves: Tatsumaki Startup

![Ryu: Tatsumaki Startup 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Unique%20moves/Tatsumaki%20startup/ts1.png ) ![Ryu: Tatsumaki Startup 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Unique%20moves/Tatsumaki%20startup/ts2.png ) ![Ryu: Tatsumaki Startup 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Unique%20moves/Tatsumaki%20startup/ts3.png )

Unique moves: Tatsumaki Active

![Ryu: Tatsumaki Active 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Unique%20moves/Tatsukami%20active/ta1.png ) ![Ryu: Tatsumaki Active 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Unique%20moves/Tatsukami%20active/ta2.png ) ![Ryu: Tatsumaki Active 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Unique%20moves/Tatsukami%20active/ta3.png ) ![Ryu: Tatsumaki Active 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Unique%20moves/Tatsukami%20active/ta4.png )

Unique moves: Tatsumaki Recovery

![Ryu: Tatsumaki Recovery 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Unique%20moves/Tatsumaki%20recovery/tr1.png ) ![Ryu: Tatsumaki Recovery 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Unique%20moves/Tatsumaki%20recovery/tr2.png ) ![Ryu: Tatsumaki Recovery 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Unique%20moves/Tatsumaki%20recovery/tr3.png ) ![Ryu: Tatsumaki Recovery 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Ryu/Unique%20moves/Tatsumaki%20recovery/tr4.png )

#### Zangief

Close standing hk

![Zangief: Close standing hk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Close%20standing%20hk/cs%20hk1.png ) ![Zangief: Close standing hk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Close%20standing%20hk/cs%20hk2.png ) ![Zangief: Close standing hk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Close%20standing%20hk/cs%20hk3.png ) ![Zangief: Close standing hk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Close%20standing%20hk/cs%20hk4.png ) ![Zangief: Close standing hk 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Close%20standing%20hk/cs%20hk5.png ) ![Zangief: Close standing hk 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Close%20standing%20hk/cs%20hk6.png ) ![Zangief: Close standing hk 7]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Close%20standing%20hk/cs%20hk7.png ) ![Zangief: Close standing hk 8]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Close%20standing%20hk/cs%20hk8.png ) ![Zangief: Close standing hk 9]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Close%20standing%20hk/cs%20hk9.png ) ![Zangief: Close standing hk 10]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Close%20standing%20hk/cs%20hk10.png )

Close standing lk

![Zangief: Close standing lk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Close%20standing%20lk/cs%20lk1.png ) ![Zangief: Close standing lk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Close%20standing%20lk/cs%20lk2.png ) ![Zangief: Close standing lk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Close%20standing%20lk/cs%20lk3.png ) ![Zangief: Close standing lk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Close%20standing%20lk/cs%20lk4.png ) ![Zangief: Close standing lk 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Close%20standing%20lk/cs%20lk5.png ) ![Zangief: Close standing lk 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Close%20standing%20lk/cs%20lk6.png )

Close standing lp

![Zangief: Close standing lp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Close%20standing%20lp/cs%20lp1.png ) ![Zangief: Close standing lp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Close%20standing%20lp/cs%20lp2.png ) ![Zangief: Close standing lp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Close%20standing%20lp/cs%20lp3.png ) ![Zangief: Close standing lp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Close%20standing%20lp/cs%20lp4.png ) ![Zangief: Close standing lp 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Close%20standing%20lp/cs%20lp5.png ) ![Zangief: Close standing lp 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Close%20standing%20lp/cs%20lp6.png ) ![Zangief: Close standing lp 7]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Close%20standing%20lp/cs%20lp7.png )

Close standing mk

![Zangief: Close standing mk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Close%20standing%20mk/cs%20mk1.png ) ![Zangief: Close standing mk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Close%20standing%20mk/cs%20mk2.png ) ![Zangief: Close standing mk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Close%20standing%20mk/cs%20mk3.png ) ![Zangief: Close standing mk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Close%20standing%20mk/cs%20mk4.png ) ![Zangief: Close standing mk 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Close%20standing%20mk/cs%20mk5.png )

Crouching hk

![Zangief: Crouching hk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Crouching%20hk/c%20hk1.png ) ![Zangief: Crouching hk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Crouching%20hk/c%20hk2.png ) ![Zangief: Crouching hk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Crouching%20hk/c%20hk3.png )

Crouching hp

![Zangief: Crouching hp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Crouching%20hp/c%20hp1.png ) ![Zangief: Crouching hp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Crouching%20hp/c%20hp2.png ) ![Zangief: Crouching hp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Crouching%20hp/c%20hp3.png ) ![Zangief: Crouching hp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Crouching%20hp/c%20hp4.png ) ![Zangief: Crouching hp 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Crouching%20hp/c%20hp5.png )

Crouching lk

![Zangief: Crouching lk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Crouching%20lk/c%20lk1.png ) ![Zangief: Crouching lk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Crouching%20lk/c%20lk2.png ) ![Zangief: Crouching lk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Crouching%20lk/c%20lk3.png )

Crouching lp

![Zangief: Crouching lp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Crouching%20lp/c%20lp1.png ) ![Zangief: Crouching lp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Crouching%20lp/c%20lp2.png )

Crouching mk

![Zangief: Crouching mk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Crouching%20mk/c%20mk1.png ) ![Zangief: Crouching mk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Crouching%20mk/c%20mk2.png ) ![Zangief: Crouching mk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Crouching%20mk/c%20mk3.png )

Crouching mp

![Zangief: Crouching mp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Crouching%20mp/c%20mp1.png ) ![Zangief: Crouching mp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Crouching%20mp/c%20mp2.png ) ![Zangief: Crouching mp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Crouching%20mp/c%20mp3.png ) ![Zangief: Crouching mp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Crouching%20mp/c%20mp4.png ) ![Zangief: Crouching mp 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Crouching%20mp/c%20mp5.png ) 

Diagonal Jumping hp

![Zangief: Diagonal Jumping hp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Diagonal%20Jumping%20hp/d%20j%20hp1.png ) ![Zangief: Diagonal Jumping hp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Diagonal%20Jumping%20hp/d%20j%20hp2.png ) ![Zangief: Diagonal Jumping hp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Diagonal%20Jumping%20hp/d%20j%20hp3.png ) ![Zangief: Diagonal Jumping hp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Diagonal%20Jumping%20hp/d%20j%20hp4.png ) ![Zangief: Diagonal Jumping hp 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Diagonal%20Jumping%20hp/d%20j%20hp5.png ) ![Zangief: Diagonal Jumping hp 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Diagonal%20Jumping%20hp/d%20j%20hp6.png ) ![Zangief: Diagonal Jumping hp 7]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Diagonal%20Jumping%20hp/d%20j%20hp7.png )

Diagonal Jumping hk

![Zangief: Diagonal Jumping hk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Diagonal%20jumping%20hk/d%20j%20hk1.png ) ![Zangief: Diagonal Jumping hk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Diagonal%20jumping%20hk/d%20j%20hk2.png ) ![Zangief: Diagonal Jumping hk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Diagonal%20jumping%20hk/d%20j%20hk3.png ) ![Zangief: Diagonal Jumping hk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Diagonal%20jumping%20hk/d%20j%20hk4.png ) ![Zangief: Diagonal Jumping hk 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Diagonal%20jumping%20hk/d%20j%20hk5.png ) ![Zangief: Diagonal Jumping hk 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Diagonal%20jumping%20hk/d%20j%20hk6.png )

Diagonal Jumping lk

![Zangief: Diagonal Jumping lk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Diagonal%20jumping%20lk/d%20j%20lk1.png ) ![Zangief: Diagonal Jumping lk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Diagonal%20jumping%20lk/d%20j%20lk2.png )

Diagonal Jumping mk

![Zangief: Diagonal Jumping mk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Diagonal%20jumping%20mk/d%20j%20mk1.png ) ![Zangief: Diagonal Jumping mk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Diagonal%20jumping%20mk/d%20j%20mk2.png ) ![Zangief: Diagonal Jumping mk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Diagonal%20jumping%20mk/d%20j%20mk3.png ) ![Zangief: Diagonal Jumping mk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Diagonal%20jumping%20mk/d%20j%20mk4.png ) ![Zangief: Diagonal Jumping mk 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Diagonal%20jumping%20mk/d%20j%20mk5.png ) ![Zangief: Diagonal Jumping mk 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Diagonal%20jumping%20mk/d%20j%20mk6.png )

Miscelanious animations: Crouching reel

![Zangief: Crouching reel 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Misc%20animations/Crouching%20reel/cr1.png ) ![Zangief: Crouching reel 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Misc%20animations/Crouching%20reel/cr2.png )

Miscelanious animations: Dizzy

![Zangief: Dizzy 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Misc%20animations/Dizzy/d1.png ) ![Zangief: Dizzy 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Misc%20animations/Dizzy/d2.png ) ![Zangief: Dizzy 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Misc%20animations/Dizzy/d3.png ) ![Zangief: Dizzy 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Misc%20animations/Dizzy/d4.png )

Miscelanious animations: Standing gut reel

![Zangief: Standing gut reel 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Misc%20animations/Standing%20gut%20reel/sgr1.png ) ![Zangief: Standing gut reel 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Misc%20animations/Standing%20gut%20reel/sgr2.png ) ![Zangief: Standing gut reel 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Misc%20animations/Standing%20gut%20reel/sgr3.png ) ![Zangief: Standing gut reel 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Misc%20animations/Standing%20gut%20reel/sgr4.png )

Miscelanious animations: Standing reel

![Zangief: Standing reel 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Misc%20animations/Standing%20reel/sr1.png ) ![Zangief: Standing reel 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Misc%20animations/Standing%20reel/sr2.png ) ![Zangief: Standing reel 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Misc%20animations/Standing%20reel/sr3.png ) ![Zangief: Standing reel 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Misc%20animations/Standing%20reel/sr4.png ) ![Zangief: Standing reel 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Misc%20animations/Standing%20reel/sr5.png )

Miscelanious animations: Walk

![Zangief: Walk Backwards]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Misc%20animations/Walk/backwards.png ) ![Zangief: Neutral]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Misc%20animations/Walk/neutral.png ) ![Zangief: Walk Forwards]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Misc%20animations/Walk/forwards.png ) ![Zangief: Crouch]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Misc%20animations/Walk/crouch.png )

Neutral Diagonal Jumping lp

![Zangief: Neutral Diagonal Jumping lp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Neutral%20Diagonal%20Jumping%20lp/nd%20j%20lp1.png ) ![Zangief: Neutral Diagonal Jumping lp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Neutral%20Diagonal%20Jumping%20lp/nd%20j%20lp2.png ) ![Zangief: Neutral Diagonal Jumping lp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Neutral%20Diagonal%20Jumping%20lp/nd%20j%20lp3.png ) ![Zangief: Neutral Diagonal Jumping lp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Neutral%20Diagonal%20Jumping%20lp/nd%20j%20lp4.png )

Neutral Diagonal Jumping mp

![Zangief: Neutral Diagonal Jumping mp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Neutral%20Diagonal%20Jumping%20mp/nd%20j%20mp1.png ) ![Zangief: Neutral Diagonal Jumping mp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Neutral%20Diagonal%20Jumping%20mp/nd%20j%20mp2.png ) ![Zangief: Neutral Diagonal Jumping mp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Neutral%20Diagonal%20Jumping%20mp/nd%20j%20mp3.png ) ![Zangief: Neutral Diagonal Jumping mp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Neutral%20Diagonal%20Jumping%20mp/nd%20j%20mp4.png )

Neutral Jumping mk

![Zangief: Neutral Jumping mk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Neutral%20jumping%20mk/n%20j%20mk1.png ) ![Zangief: Neutral Jumping mk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Neutral%20jumping%20mk/n%20j%20mk2.png ) ![Zangief: Neutral Jumping mk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Neutral%20jumping%20mk/n%20j%20mk3.png ) ![Zangief: Neutral Jumping mk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Neutral%20jumping%20mk/n%20j%20mk4.png ) ![Zangief: Neutral Jumping mk 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Neutral%20jumping%20mk/n%20j%20mk5.png ) ![Zangief: Neutral Jumping mk 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Neutral%20jumping%20mk/n%20j%20mk6.png )

Neutral Jumping hk

![Zangief: Neutral Jumping hk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Neutral%20jumping%20hk/n%20j%20hk1.png ) ![Zangief: Neutral Jumping hk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Neutral%20jumping%20hk/n%20j%20hk2.png ) ![Zangief: Neutral Jumping hk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Neutral%20jumping%20hk/n%20j%20hk3.png ) ![Zangief: Neutral Jumping hk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Neutral%20jumping%20hk/n%20j%20hk4.png ) ![Zangief: Neutral Jumping hk 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Neutral%20jumping%20hk/n%20j%20hk5.png ) ![Zangief: Neutral Jumping hk 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Neutral%20jumping%20hk/n%20j%20hk6.png )

Neutral Jumping hp

![Zangief: Neutral Jumping hp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Neutral%20jumping%20hp/n%20j%20hp1.png ) ![Zangief: Neutral Jumping hp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Neutral%20jumping%20hp/n%20j%20hp2.png ) ![Zangief: Neutral Jumping hp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Neutral%20jumping%20hp/n%20j%20hp3.png ) ![Zangief: Neutral Jumping hp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Neutral%20jumping%20hp/n%20j%20hp4.png )

Neutral Jumping lk

![Zangief: Neutral Jumping lk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Neutral%20Jumping%20lk/n%20j%20lk1.png ) ![Zangief: Neutral Jumping lk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Neutral%20Jumping%20lk/n%20j%20lk2.png )

Standing hk

![Zangief: Standing hk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Standing%20hk/hk1.png ) ![Zangief: Standing hk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Standing%20hk/hk2.png ) ![Zangief: Standing hk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Standing%20hk/hk3.png )

Standing hp

![Zangief: Standing hp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Standing%20hp/hp1.png ) ![Zangief: Standing hp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Standing%20hp/hp2.png ) ![Zangief: Standing hp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Standing%20hp/hp3.png ) ![Zangief: Standing hp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Standing%20hp/hp4.png ) ![Zangief: Standing hp 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Standing%20hp/hp5.png ) ![Zangief: Standing hp 6]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Standing%20hp/hp6.png ) ![Zangief: Standing hp 7]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Standing%20hp/hp7.png )

Standing lk

![Zangief: Standing lk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Standing%20lk/lk1.png ) ![Zangief: Standing lk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Standing%20lk/lk2.png ) ![Zangief: Standing lk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Standing%20lk/lk3.png )

Standing lp

![Zangief: Standing lp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Standing%20lp/lp1.png ) ![Zangief: Standing lp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Standing%20lp/lp2.png ) ![Zangief: Standing lp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Standing%20lp/lp3.png )

Standing mk

![Zangief: Standing mk 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Standing%20mk/mk1.png ) ![Zangief: Standing mk 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Standing%20mk/mk2.png ) ![Zangief: Standing mk 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Standing%20mk/mk3.png ) ![Zangief: Standing mk 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Standing%20mk/mk4.png ) ![Zangief: Standing mk 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Standing%20mk/mk5.png )

Standing mp

![Zangief: Standing mp 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Standing%20mp/mp1.png ) ![Zangief: Standing mp 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Standing%20mp/mp2.png ) ![Zangief: Standing mp 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Standing%20mp/mp3.png ) ![Zangief: Standing mp 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Standing%20mp/mp4.png )

Unique moves: Throw

![Zangief: Throw 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Unique%20moves/Throw/crouch%20throw.png ) ![Zangief: Throw 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Unique%20moves/Throw/throw.png )

Unique moves: Double lariat

![Zangief: Double lariat 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Unique%20moves/Double%20lariat/dl1.png ) ![Zangief: Double lariat 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Unique%20moves/Double%20lariat/dl2.png ) ![Zangief: Double lariat 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Unique%20moves/Double%20lariat/dl3.png ) ![Zangief: Double lariat 4]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Unique%20moves/Double%20lariat/dl4.png ) ![Zangief: Double lariat 5]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Unique%20moves/Double%20lariat/dl5.png ) ![Zangief: Double lariat 61]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Unique%20moves/Double%20lariat/dl6.png ) ![Zangief: Double lariat 7]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Unique%20moves/Double%20lariat/dl7.png ) ![Zangief: Double lariat 8]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Unique%20moves/Double%20lariat/dl8.png ) ![Zangief: Double lariat 9]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Unique%20moves/Double%20lariat/dl9.png ) ![Zangief: Double lariat 10]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Unique%20moves/Double%20lariat/dl10.png ) ![Zangief: Double lariat 11]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Unique%20moves/Double%20lariat/dl11.png ) ![Zangief: Double lariat 12]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Unique%20moves/Double%20lariat/dl12.png )

Unique moves: Flying Body Attack

![Zangief: Flying Body Attack 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Unique%20moves/Flying%20body%20attack/fba1.png ) ![Zangief: Flying Body Attack 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Unique%20moves/Flying%20body%20attack/fba2.png )

Unique moves: Headbutt Fierce

![Zangief: Headbutt Fierce 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Unique%20moves/Headbutt%20fierce/hf1.png ) ![Zangief: Headbutt Fierce 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Unique%20moves/Headbutt%20fierce/hf2.png ) ![Zangief: Headbutt Fierce 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Unique%20moves/Headbutt%20fierce/hf3.png )

Unique moves: Headbutt Strong

![Zangief: Headbutt Strong 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Unique%20moves/Headbutt%20strong/hs1.png ) ![Zangief: Headbutt Strong 2]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Unique%20moves/Headbutt%20strong/hs2.png ) ![Zangief: Headbutt Strong 3]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Unique%20moves/Headbutt%20strong/hs3.png )

Unique moves: Spinning Piledriver

![Zangief: Spinning Piledriver 1]( /Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/collision_box/Zangief/Unique%20moves/Spinning%20piledriver/sp1.png )

## Gameplay

### Controls
<em>Street fighter 2: The World Warrior</em> first appeared back in 1991 [[1|]], serving as one of the cornerstones of the “fighting game” revolution than took arcades by storm in the late 80s, early 90s era. As a clear consequence of that, the device players used to play the game was an arcade stick, which was inserted itself on a arcade cabinet [[13|https://es.wikipedia.org/wiki/Street_Fighter_II:_The_World_Warrior]]. Later on 1992, an adaptation was released for Super Nintendo [[11|https://streetfighter.fandom.com/wiki/Street_Fighter_series]],[[14|https://en.wikipedia.org/wiki/Super_Nintendo_Entertainment_System]], slightly changing how the player interacted with he game. Further away from that period, the game has been re-mastered multiple times, hitting the latest instalment in 2017, with a Nintendo Switch adaptation [[11|https://streetfighter.fandom.com/wiki/Street_Fighter_series]]. In this explanation, we'll delve specifically into the arcade stick variant of the controls, since it's both the original and the intended way to experience the game.

#### General Layout
![6 buttons arcade stick layout](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/Stick_wiki.png) [[16|https://newwavetoys.com/products/street-fighter-2-x-replicade]]


First, we'll start with the basics of how an arcade stick is structured. Then, we'll discuss how that layout affects directly the playability of the game. 

We will use a street fighter 2 arcade stick for the sake of consistency, but the same holds true for any other 6-buttons arcade stick.
<ol>
	<li>Directional Stick</li>
	<li>Light punch, lp or Jab</li>
	<li>Medium punch, mp or strong</li>
	<li>Hard punch, hp or fierce</li>
	<li>Light kick, lk or short</li>
        <li>Medium kick, mk or forward</li>
        <li>Hard kick, hk or roundhouse</li>
</ol>
With the directional stick, players control their characters movement, while the 6 buttons on the right are used to input an array of different attacks [[21|http://wiki.shoryuken.com/Street_Fighter_2:_The_World_Warrior]]. As we're going to see in the next chapter, special moves might require a combination of both directional moves and button inputs to be executed.

#### User interaction
In a classic arcade stick, we see a classic motif shared between multiple gaming devices: one hand controls general directional movement while the other handles different actions.

So, how can the different aspects of the arcade stick impact gameplay? We'll go in order one by one:

Starting with the directional stick, there are 2 main properties that affect gameplay: the gate and the grip [[15|https://www.slagcoin.com/joystick/restrictors.html]], [[19|http://fighter101.net/main/2016/08/08/everything-you-ever-wanted-to-know-about-arcade-sticks/]]. The gate is the piece of plastic of metal that is located beneath the stick itself, serving a double purpose:  lock it into motion, preventing it from moving freely without the player's action and limiting the are in which the stick can be moved.  

![Average Arcade Gate ](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/gate_wiki.jpg) [[17|http://www.sanwa-d.co.jp/en/]]

Back in 1991, there were 2 types of gate: square gates (the originals, made in Japan) and the octagonal gates (found later in the USA/EU adaptation of the arcade game, following the typical occidental manufacture of arcades). [[15|https://www.slagcoin.com/joystick/restrictors.html]]

![The main two types of gates](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/gates_types_wiki.png)

Octagonal gate: an octagonal gate provides the user with a more sensitive response to diagonal direction. By limiting the area of the diagonal direction, the player seldom miss inputs a diagonal jump while trying to move forward or backwards (something extremely relevant if trying to input a special move, as we'll discuss later). As an added bonus, the hand position to input a crouching defence is quite different to a standing defence, since both positions don't share a vertex. 

However, octagonal gates come with two problems: first of all, the central part of the stick (known as “neutral”) is quite big. This is a liability to the user, since the stick needs to traverse the region to register any kind of input. Therefore, a bigger neutral area means that the player will need to move the stick for quite a while until the stick registers the motion. This might prove especially harmful while trying to input certain special moves, as Chun Li's Spinning bird kick or Guile's Flash kick (explained in the “Super Inputs” section). The other added inconvenience is that the distance from the neutral position to the furthest point of the main 4 cardinal points is quite large. As a consequence, a player trying to input a dash (tapping forward 2 times in a sequence) needs to move the stick all the way up to the right corner of the gate, back to neutral, and all the way right one more time. As speed is crucial in street fighter, this added distance creates quite the inconvenience to the player.

Square gate: the original Japanese type of gate presents the user with a perfectly balanced distribution all across. This has quite some great attributes attached: the neutral region is significantly smaller than the octagonal one, which means that less distance has to be travelled before the stick registers the input. The second benefit is that the distance from neutral to the furthest cardinal points is remarkably smaller than the octagonal gate. This allows the player to perform faster movements, thus giving more time to the player to react (since the input that needs to be done is faster, the player has a wider time window to react).

The square gate presents only one main disadvantage: it's equal distribution of area makes it quite easy to “slip” into an undesired region if the input is not accurate. Although an experienced player would not find that a problem, the average player does not have an extremely precise control of his hand motions, thus easily making input mistakes. This is terrible from a user experience point of view: the player thought to do something, did input something “close enough” (in their eyes, good enough) and the character did not perform the desired action. If we add that already frustrating experience to the fact that fighting games are designed so players can punish their opponents mistakes, we see how terrible of a problem this becomes. Not only the player is angry since he thinks “the stick did not respond correctly to my inputs”, but he has to see how his opponent further punishes him by having a “free” round of attack.


<em>Side note: Most professional players use a square gate, since the main disadvantage of that one is negated once the player has sharpened his skills enough. In fact, there is quite a famous anecdote regarding gates and 2 professional players: Daigo Umehara and Alex Valle. The first time Daigo leaved Japan to compete in America, he was quite afraid to face Valle, since he heard from fellow players all around the world speak highly of him. However, once the match started, he noticed Valle was going to use a octagonal American gate. From that moment, he says he was certain he could defeat him, since he regarded those type of gates (never seen in Japanese arcades) to be quite impractical and a sign of lack of finesse. [[18|https://www.youtube.com/watch?v=fxCAsKdvj0U]]</em>

<em>Side note: On modern times, some Korean arcade sticks manufacturers have started designing round gates, also known as “gateless”, since for a lack of a better name, no gate is used in the structure of the stick, allowing complete free movement. [[18|https://www.youtube.com/watch?v=fxCAsKdvj0U]]</em>

The second attribute of the directional stick is the grip. Here, we see again 2 distinct model, one present in Japan and another one for EU/USA. The Japanese grip is quite a bit shorter than it's counterpart, topped with a sphere. The American stick is a bit bigger, topped with a rubber bat that descends all the way down to the middle of the stick itself.[[15|https://www.slagcoin.com/joystick/restrictors.html]], [[19|http://fighter101.net/main/2016/08/08/everything-you-ever-wanted-to-know-about-arcade-sticks/]]

![The two main types of sticks](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/tops_wiki.jpg)

Bluntly put, the Japanese grip is commonly regarded as flat out better. It's smaller, thus needing less movement to input the same commands than it's American counterpart. In addition, the grip of the hand itself around the stick is noticeably smoother in the Japanese version. This is direct consequence of it's spherical form, that allows the player to grab it in quite a different plethora of ways. Here, I'll present the most common ways of grabbing the stick, and whether or not such grip is possible using each type of stick. [[19|http://fighter101.net/main/2016/08/08/everything-you-ever-wanted-to-know-about-arcade-sticks/]]

![Most usual grip positions](/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/blob/master/assets/images/wiki/Grip_types_Wiki.png) [[19|http://fighter101.net/main/2016/08/08/everything-you-ever-wanted-to-know-about-arcade-sticks/]]

However, if already used at one grip doable on an American stick, the difference is small enough so a player might prefer to stick to a familiar American stick rather than start getting used all the way up from zero with a Japanese stick. However, other than for “legacy purposes” or particular feel-driven opinion, there is no reason why anyone should use a American grip over a Japanese one.

Moving from the direction stick to the buttons, we find one major factor that defines them.

Addressing first the elephant in the room, the main characteristic that defines a button is its resistance. As a repeating trend, we find again two versions: the Japanese one, which presents buttons with almost zero resistance and the American one, which pack quite a punch. [[15|https://www.slagcoin.com/joystick/restrictors.html]]


Soft resistance buttons offer one major and obvious benefit: it's faster to press them. As an added bonus, they return faster to a neutral position, making them faster to press multiple times (something extremely beneficial in performing certain special moves, as Chun Li's Lightning legs). However, this advantage comes at a cost: their weak resistance makes it so they can be easily unintentionally pushed. As a consequence, when playing with this kind of buttons, the fingers can't be resting directly on the buttons, begin thus forced to be held ever so slightly above them. Keeping this “hovering finger” stance for a long period of time puts quite a strain on the hand, thus handicapping the player's action. In larger sessions of gaming (or in a tournament setting, where it is normal to face multiples best of threes in a row, topping at best of 5s or best of 7s finals) this can prove to be fatal.

On the other end of the spectrum, hard resistance buttons have one major downside and quite a few perks. Obviously, the more resistance they have, the harder they are to press, making the whole motion slower. So, what do they offer in return? Two main things: first, the whole hand can easily rest on the layout without miss-pressing any buttons. In that state, no restrain is put on the hand and the position is easily maintained for hours. As a secondary benefit, the buttons offer a characteristic distinct feel when they are pressed and when they are released. This distinction is crucial if the player tries to pull off some advanced moves using Negative Edge (further explained in gameplay, this technique allows players to input commands both at button press and button release).

<em>
Side note: The fact that the American buttons make sound once pressed is known to have caused some curious situations in tournament play. There, some players are known to react to the sound of the enemy buttons before the in game animation starts, thus giving them a slight edge (although almost negligible, it is known that humans react faster to sound than to images). As a countermeasure, some players were known to purposely press buttons at random times just to throw off their opponents. Such practice can be seen in the legendary Evo moment 37. While Daigo Umehara is trying to concentrate on the game, his adversary, Justin Wong, furiously presses the buttons on his arcade stick so the sound throws off Daigo's timing. The video can be found at [Evo Moment 37](https://www.youtube.com/watch?v=JzS96auqau0) and, focusing on Justin Wong at 0:30, one can see such practice begin used. [[20|https://www.youtube.com/watch?v=JzS96auqau0]]
</em>

#### Super Motions / Special Moves
While special moves will be addressed from a gameplay perspective it's important to understand why their use and attributes are directly in relation with how they are executed. To show such relations, we will address a few moves previously mentioned in this section, plus a few more, and explain the relation between the type of stick at use and the hand motion needed to execute them. Beware, the examples shown below are just a  representation, as similar instances happen multiple times in each character. [[21|http://wiki.shoryuken.com/Street_Fighter_2:_The_World_Warrior]]

<ul>
Chun Li's Spinning Bird Kick

<li>Input motion: Down, Up, Kick</li>

<li>Problem associated: If the motion from down to up is slow enough, the game will not register the input as a special move, thus making Chun Li crouch, followed by a jump and a jumping kick. This problem is aggravated on a octagonal gate, since the distance in neutral going from down to up is greater than in a square gate. As direct consequence, a faster motion is required so the game correctly interprets the motion as Spinning Bird Kick.</li>

<li>Similar moves: Guile's Flash Kick</li>
</ul>

<ul>
	Chun Li's Lightning Legs

<li>Input motion: Press a Kick button multiple times rapidly</li>

<li>Problem associated: Pressing the buttons slow enough will make Chun Li do 1-2 regular kicks before performing Lightning Legs. If pressed quickly enough, 3 inputs can be read before the charging animation of the first kick is done, causing a cancel. When that happens, Chun Li performs Lightning Legs without the need to throw a single kick before. Using hard resistance buttons make this move significantly harder, demanding from the player more speed and strength to be put in each press.</li>

<li>Similar moves: Honda's Hundred times Slap, Blanka's Electricity</li>
</ul>

<ul>
	Guile's Sonic Boom

<li>Input motion: Back, Forward, Punch</li>

<li>Problem associated: First, it's the whole Spinning Bird Kick situation all over again. In addition, there's a problem which cannot be solved, but it's a direct consequence of the infrastructure of the arcade stick. Since the motion starts with a Back input, Sonic Boom can't be performed while advancing to your opponent. Thus, it's a strictly defensive fireball, making it objectively worse than the hadouken which can be used both in offence and defence. If playing Street Fighter with a regular keyboard, one can click simultaneously back and forward (which is physically impossible on an arcade stick for obvious reasons), allowing oneself to move forward while pressing back and then releasing back and pressing punch, performing the Sonic Boom. For this reason alone, it's universally forbidden to enter any kind of Street Fighter tournament using a keyboard.</li>

<li>Similar moves: Honda's Sumo Headbutt, Blanka's Rolling Attack</li>
</ul>

<ul>
	Dhalsim's Yoga Flame

<li>Input motion: Back, Back-Down, Down, Down-Forward, Forward, Punch</li>

<li>Problem associated: Doing what it's essentially a half-circle motion can be quite difficult on a square gate in comparison to an octagonal one (trivial on a modern no-gate stick). The reason behind this is that the stick gives no distinct feeling when moving from a diagonal position to a cardinal one. For that reason alone, it can prove difficult to notice if we started the motion at Back or at Up/Down-Back AND it can be equally difficult to know when to stop (since Forward / Down-Forward / Up-Forward can be easily mistaken).</li>

<li>Similar moves: Zangief's Spinning Piledriver</li>
</ul>

So, as shown with this few examples, the nuances of each type of arcade stick can prove to be important to the user experience of each player, regardless of skill level or character choice.

### General gameplay

Street Fighter II: the World Warrior has quite a simple game overall structure, as almost every fighting game does (specially classic 2D fighting games) [[11|https://streetfighter.fandom.com/wiki/Street_Fighter_series]], [[21|http://wiki.shoryuken.com/Street_Fighter_2:_The_World_Warrior]]. In a 1v1 match in Street Fighter II, there are only 3 game elements interacting: the 2 characters controlled by the players and the scenario's boundaries. Even if playing solo on the arcade version, the game behaves the exact same way, only one of the characters is controlled via IA [[12|https://sf2platinum.wordpress.com/2017/01/20/the-ai-engine/]].

### The principles of Street Fighter II
With all the information we have now, we're ready to begin to talk about how the player is supposed to play. In other words, how can the player reach Intentionality.

First thing is understanding which are the player's options at any given time: [[21|http://wiki.shoryuken.com/Street_Fighter_2:_The_World_Warrior]]
<ol>
<li> Attack</li>
<ol>
<li> Buttons</li> The most basic form of attack. Each character has 6 attacks which properties change depending on the character status (standing, airborne, crouching).
<li> Throws</li> Unblockable attacks. Usually with long startups and not too much range.
<li>Specials</li> Character specific moves which can be executed combining hand motions and button presses.
</ol>
<li> Move</li>
<ol>
<li> Forward </li> While moving forward, the character is vulnerable to attacks. However, lack of advancing gives the opponent an advantage, since it's easier for the opponent to put you in the corner (we'll discuss later why this is highly undesirable).
<li> Backwards</li> Moving backward does block the opponents attacks. While extremely important, an excessive defensive approach is problematic since the opponent will be able to throw at little risk. 
<li>Jump</li> Jumping is essential to Street Fighter: it's the most common way to avoid projectiles while maintaining initiative, as well as a perfect option to punish an opponents aggression (opponent performs a normal attack, player jumps over it an hits the opponent while it's still in hitstun, thus punishing it for whiffing a normal). Excessive jumping however is extremely dangerous, since most characters can punish it heavily on prediction.
<li> Crouch</li> Crouching prevents the character from moving, but lowers it's hitbox drastically. It's used to avoid high hitbox attacks or block low hitbox attacks (most crouching attacks are blocked crouching, but hit on standing guarding opponents).
</ol>
<li> Do nothing</li> 
<ol>
<li> React</li> it's a usual tactic against over-agressive opponents to just stand actionless, waiting for them to perform an unsafe move (misstiming a jump or performing attacks with long startup while being close to the opponent). Reacting to your opponent and punishing their unsafe choices accordingly is in itself a plan of action.
<li> Predict</li> if picking up on opponent tendencies (for example, enemy Ryu always does a hadouken after landing from a jump), it is an option to stay actionless while our opponent performs the initial part of our predicted behaviour and punishing them on the end. Following our example, we would jump towards our opponent immediatly after jumping (predicting his hadouken). Should it come, we would avoid it and punish our opponent. Acting on prediction allows us to both punish almost all of our opponent actions, however, should we fail our prediction, our opponent would be able to punish us on reaction.
</ol>
</ol>

Now that we understand what the player can do, we are now ready to talk about what <en> should </en> the player do (intentionality). 
In order to understand how a game of SFII is meant to be played we need only consider three things at any given time: character's at play, relative positions and player's status.
<ul>
<li> Character's at play: the 6 characters of SF2: The World Warrior all have distinct play styles, strengths and weaknesses. Understanding what our character does better than our opponents helps us define a game plan. Doing the same exercise from our opponents perspesctive tells us what we should avoid. For example, if playing Chun Li facing Zangief, we know our character is more nimble and has more aerial proficiency than our opponents. Since Zangief has powerful throws to break our defense, the player using Chun Li should be trying to react to Zangrief's attacks jumping over them and punishing them with an airborne normal. Reacting to them by blocking would be a risky decision, since we know Zangief does have powerful tools to respond to that. </li>
<li> Relative positions: It's important to take into consideration at every time where our character is, where our opponent's character is and how far are each one from a corner. To better understand this, we will discuss why in different instances.</li>
<ul>
<li>Relative position to our opponent: the distance that separates both players is one of the most important things to have in mind at all times. Some characters are extremely dangerous at certain distances (for example Zangrief at point blank or Dhalsim at max range) while being almost useless at the opposite situation. Some characters prefer maintaining certain distance and trying to react to their opponent (Ryu), etc. Knowing where does each character shine should tell the player when to attack and where to defend, while trying at every time to position themselves in a way his character is more "dangerous" than it's opponent. </li>
<li>Relative position to the corner (or wall): As we have discussed in the previous point, it's extremely important to position ourselves favorably. This is accomplished by walking either forward or backwards. Due to the nature of such interaction, it is never correct for both players to pursue the same objective (that means both players should never want to approach each other or create space between them at the same time). One player should always try to approach the enemy while the other should always try to flee them. So, what happens when one of those characters hits a wall? If the character wants to create space, it's now unable to do so: being impossible to move further backwards, its only option is to either endlessly block (facing the risk of getting thrown) or move forward (which benefits the opponent). Under normal circumstances, a character that wants to close distances would be trying to get in the range of the other one. At some point, either on reaction or prediction, they would momentarily walk backwards, thus making the ranged option attacks of the opponent miss. Using their recovery time, they would be able to approach them risk-free. However, with the back on the wall, that option is gone. Therefore, they are now in a "duck in a barrel" situation, where the superior ranged options of their opponent keep them pinned to the wall, unable to respond to them. For that reason, knowing where the wall is becomes vital: one should be trying to avoid it at all times while trying to put their opponent in them..</li>
</ul>
<li> Player status: This includes quite the collection of variables: character status flag (standing, crouching, airborne, dizzy, stunned, recovering, grounded), HP remaining of both characters, approximate dizzy % of each character (In SF2, such information is hidden to the player. If we add to that that attacks do a random amount of dizzy damage within a range, we understand how each player can only make a wild guess about how close they are to dizzyness), rounds won by each player and time remaining in the round. This is probably the more non-objective thing to keep in mind and how the player takes all of that information in consideration depends heavily on personality and gameplay preferences. However, taking all of those variables into account does help to make the correct decision. For example, if we have more HP then our opponent with 4 seconds left of round, probably is correct to just flee our opponent and try to win by default once that timer hits zero. </li>

</ul>

So, we now know how a match of SF2 is supposed to look like: two players trying to position themselves in a way they have tactical advantage, with the intent to use that advantage to reduce their opponent's HP to zero before their own HP does.

To close up the design analysis, we'll delve a bit on each playable character's gameplay [[11|https://streetfighter.fandom.com/wiki/Street_Fighter_series]], [[21|http://wiki.shoryuken.com/Street_Fighter_2:_The_World_Warrior]].

<ul>

<il>Dhalsim: the first instance of a keep-away character to ever appear in a fighting game. Extremely good projectiles in Yoga Fire and Yoga Flame, topping with far-reaching normals such as crouching mp or standing hk. Dhalsim always wants their opponents as far as possible. Dhalsim game plan should always be harrassing with projectiles and punishing his opponents attempts to jump over them. If the opponent is overly defensive due to his superior range, Dhalsim can be a bit more aggresive and attempt to close the gap in order to throw.</il>

<il>Guile: the first instance of a charge character. His more distinct move, the Sonic Boom, requires to hold back for a while in order to "charge" the move (hence the name). He's quite versatile, beign able to pressure the opponent from afar and keep his pressure at melee range (due to his hard hitting normals). Guile players should be specially aware of opponent's jump-ins, since Guile's options to punish a jump while hard-hitting and multiple, are all quite slow.</il>

<il>Chun Li: the most agile playable character by far. While not specially hard-hitting or enduring, his walk speed has no equal (as well as jump speed). This allows Chun Li to excel at footsies and punishing opponent mistakes. Chun Li tries to maximaze this situation and force airborne interactions, since she has multiple fast hitting attacks as well as an aerial throw.</il>

<il>Blanka: Rushdown character. Always wants to be up close and personal, where his good normals can shine. In order to punish opponents trying to flee, he can perform a special move (rolling attack) to launch himself forward). To punish enemy jump-ins, he can do his most recognizable move: Electricity, a hard hitting attack with a hit box on top of his body.</il>

<il>E. Honda: Slow moving, hard-hitting behemoth. Large health pool but slow move and jump speed. General game plan should be to slowly approach the opponent in order to try to put them in the corner. Can launch himself forward using sumo headbutt, in case the opponent whiffs an attack at far range.</il>

<il>Ryu: Archetypical fighter. While not shinning in any specific department, doesn't feel luckluster in any aspect. General Ryu gameplay revolves around controlling spacte using the hadouken and punishing the opponent whith shoryuken, should they try to jump over the projectile. With that said, Ryu's playstyle is highly adaptable.</il>

<il>Ken: Slightly more aggressive version of Ryu. Does not have the unparalleled versatily of the former, but makes up for it with a faster and stronger version of the shoryuken, as well as slightly faster normals. In terms of gameplay, it plays as a flashier version of Ryu: taking slight risks here and there, trying to predict the opponent's movement. </il>

<il>Zangief: First instance of a grappeler to ever appear in a fighting game. Largest health pool of the cast, slowest moves. Packing 3 different throws (crouch, standing and a special move far-reaching throw), each one extremely damaging, Zangief playstile is clear and simple: pressure the opponent and make them guess if your next move is a throw or an attack. That puts them in a 50/50 situation, where guessing wrong means taking huge chunks off their health pool and guessing right only takes a bit of Zangief's. </il>

</ul>

<br> <br> 
***
> * Return to [Page Index](https://github.com/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/wiki/Design/#page-index).<br> 
> * Go to the [Next Page](https://github.com/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/wiki/UI).<br> 
> * Return to [Main Page](https://github.com/Rengrow/Street-Fighter-II-Gamusinos-Fighters-/wiki). 
***
> We don't own any of the information or images of this wiki. Street Fighter II and all of the content used for the wiki is property of Capcom. Every piece of content is used and can be used by anyone for non-commercial projects.
***