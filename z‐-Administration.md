# Job Confirmation:

### Possible Fields for _list:_
* community (Community Infrastructure)
* guild_builds (Guild Infrastructure)
* personal (Personal Projects)
* contest (Contests)
---
---
## For Infinite Claims ♾
`/function ag:admin/reward/player {player:"JoeSchmo",list:"community",id:0}`\
_Player must be online._

## For 1 Claim per Person 🧍
`/function ag:admin/reward/once_per_player {player:"JoeSchmo",list:"community",id:0}`\
_Player must be online._

## For Everyone Signed Up for a Listing 🌎
`/function ag:admin/reward/listing {list:"community",id:0}`\
_Will delete the listing._

## For Every Single Member on the Server 🌐
`/function ag:admin/reward/server {list:"community",id:0}`\
_Will delete the listing._

---
---
# How to reward a player for making a Player Challenge:
1. `/function ag:admin/reward/player {player:"JoeSchmo",list:"personal",id:2}`
2. `/function ag:admin/create_badge {id:-108754,type:-1,oc:"red",ic:"gold",sym:"🔥",name:"Fire",give:"JoeSchmo",count:"64"}`\
_> id: Must be a negative number. Pick 6 random numbers._\
_> type: Must always be -1 which corresponds to ()._\
_> oc: The outer color of the badge._\
_> ic: The inner color of the badge._\
_> sym: The actual emoji._\
_> name: What the badge is listed as in the Guild Journal._
3. `function ag:admin/create_listing {list:"challenges",title:"Name of Challenge",claim:4,reward:2,loc:"Actual Coordinates",rq1:"placeholder",rq2:"placeholder",rq3:"placeholder"}`

---
---
# Making a Brand New Listing:
`function ag:admin/create_listing {list:"community",title:"Name of Job",claim:0,reward:10,loc:"location",rq1:"placeholder",rq2:"placeholder",rq3:"placeholder"}`
### Types of Claims:
0 = 1 Claim Per World\
1 = 1 Claim Per Person\
2 = Infinite Claims\
3 = Contests\
4 = Player Quest

---
---
# Awarding an Exclusive Badge:
`/function ag:admin/reward/badge {player:"JoeSchmo",badge:"1st"}`\
_This function will only work if badge is one of these name spaces._
### Exclusive Badges:
* 1st
* 2nd
* 3rd
* artist
* audio
* developer
* director
* filming
* god
* guild_master
* legacy
* tester
* wiki