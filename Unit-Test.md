### The Code
There are 3 test cases implemented in [endpoints_test.go](https://github.com/gabrielpsilva/IntersectBot/blob/master/endpoints_test.go).

### Test output example

```
[GIN-debug] [WARNING] Running in "debug" mode. Switch to "release" mode in production.
 - using env:	export GIN_MODE=release
 - using code:	gin.SetMode(gin.ReleaseMode)

[GIN-debug] POST   /v1/weather               --> intersectBot.getWeather (1 handlers)
[GIN-debug] POST   /v1/weather-status        --> intersectBot.getWeatherStatus (1 handlers)
[GIN-debug] [WARNING] Running in "debug" mode. Switch to "release" mode in production.
 - using env:	export GIN_MODE=release
 - using code:	gin.SetMode(gin.ReleaseMode)

[GIN-debug] POST   /v1/weather               --> intersectBot.getWeather (1 handlers)
[GIN-debug] POST   /v1/weather-status        --> intersectBot.getWeatherStatus (1 handlers)
[GIN-debug] [WARNING] Running in "debug" mode. Switch to "release" mode in production.
 - using env:	export GIN_MODE=release
 - using code:	gin.SetMode(gin.ReleaseMode)

[GIN-debug] POST   /v1/weather               --> intersectBot.getWeather (1 handlers)
[GIN-debug] POST   /v1/weather-status        --> intersectBot.getWeatherStatus (1 handlers)
2020/01/29 01:38:18 can not get data about California,YY
2020/01/29 01:38:18 can not get data about Toronto,ZZ
2020/01/29 01:38:18 can not get data about Toronto,AA
2020/01/29 01:38:18 can not get data about Toronto,BB
2020/01/29 01:38:18 can not get data about Texas,CC
2020/01/29 01:38:18 can not get data about Tokyo,DD
2020/01/29 01:38:18 can not get data about Lima,EE
2020/01/29 01:38:18 can not get data about Brasilia,FF
2020/01/29 01:38:18 can not get data about Uruguay,GG
2020/01/29 01:38:18 can not get data about Paris,HH
2020/01/29 01:38:18 can not get data about Alaska,II
2020/01/29 01:38:19 can not get data about Cairo,JJ
PASS
ok  	intersectBot	3.446s
```