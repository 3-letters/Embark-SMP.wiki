# Job Confirmation:

### Possible Fields for _list:_
* community (Community Infrastructure)
* guild_builds (Guild Infrastructure)
* personal (Personal Projects)

## For Infinite Claims ♾
`/function ag:admin/reward/player {player:"JoeSchmo",list:"community",id:0}`

## For 1 Claim per Person 🧍
`/function ag:admin/reward/once_per_player {player:"JoeSchmo",list:"community",id:0}`

## For Everyone Signed Up for a Listing 🌎
`/function ag:admin/reward/listing {player:"JoeSchmo",list:"community",id:0}`\
_Will delete the listing._

## For Every Single Member on the Server 🌐
`/function ag:admin/reward/listing {player:"JoeSchmo",list:"community",id:0}`\
_Will delete the listing._