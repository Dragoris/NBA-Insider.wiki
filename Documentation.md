
/nba, GET
response:

```
{
  "GSW": {
        "players": {
            "Alen,Smailagic": {
                "age": 20.0, 
                "ast_per_g": 0.3, 
                "blk_per_g": 0.3, 
                "fg3_pct": 0.4, 
                "fg_pct": 0.407, 
                "ft_pct": 0.333, 
                "height": "6-10", 
                "mp_per_g": 5.6, 
                "per": 8.9, 
                "picture": "https://www.basketball-reference.com/req/202106291/images/players/smailal01.jpg", 
                "player": "Alen Smailagic", 
                "pos": "PF", 
                "pts_per_g": 1.9, 
                "salary": "$1,517,981", 
                "stl_per_g": 0.2, 
                "tov_per_g": 0.3, 
                "trb_per_g": 1.1, 
                "ts_pct": 0.472, 
                "vorp": -0.1, 
                "weight": 215.0, 
                "ws": 0.0
            }, 
       },
       "teamData": {
            "logo": "https://d2p3bygnnzw9w3.cloudfront.net/req/202109021/tlogo/bbr/GSW-2021.png", 
            "name": "GSW"
        }
  },
  LAC: {...}
}
```


![NBA insider db diagram](https://i.imgur.com/tZA9mLW.png)

https://dbdiagram.io/d


```
//// -- LEVEL 1
//// -- Tables and References

// Creating tables
Table teams as T {
  id int [pk, increment] // auto-increment
  team_name_abv varchar
  logo varchar
  team_name varchar
}

Table players as P {
  id int [pk, increment]
  team_id int
  name varchar
  age float
  ast_per_g float
  blk_per_g float
  fg3_pct float
  fg_pct float
  ft_pct float
  height float
  mp_per_g float
  per float
  picture varchar
  player varchar
  pos varchar
  pts_per_g float
  salary varchar
  stl_per_g float
  tov_per_g float
  trb_per_g float
  ts_pct float
  vorp float
  weight float
  ws float
}

Table trades as T {
  id varchar 
}
Ref: players.team_id > teams.id
```