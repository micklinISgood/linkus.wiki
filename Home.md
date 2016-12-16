Welcome to the linkus wiki!
### api
#### LinkusUser
```sql
[POST]
request
{
   "data":""
}
response
{
  200
}
```
#### GetLinkusUser
```sql
[POST]
request
{
   "id":"xx", 
   "lat":"-120",
   "lng":"40"
}
response
{
   "data":[
   {
      "nearby_id":"XX",
      "education":"XX"
   },
   {
      "nearby_id":"XX",
      "education":"XX"
   },
   { 
      "nearby_id":"XX",
      "education":"XX"
   }]
}
```
#### LinkusUserAct
```sql
[POST]
request
{
   "id":"xx", 
   "cand":"xx",
   "rnak":"0"
}
response
{
  "statusCode": 200,
  "matched_id0":"x"
}
```

