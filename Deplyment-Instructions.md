## Prerequisites 
Before starting the deployment, make sure the application has access to the following environment variables:

**OWM_API_KEY** => Open Weather Map API key

It can be obtained here: [https://openweathermap.org/](https://openweathermap.org/)

**DB_URL** = > Connection URL for your MySQL instance

It must be formatted as follows:
`<user>:<password>@tcp(<SERVERIP>:<PORT>)/?<PARAMS>`

example: `root:123@tcp(10.0.0.140:3306)/?tls=skip-verify&autocommit=true`


# General binary deployment
_General deployment shows how to deploy this applcation regardless the environment. Just compile the code and run._

1. Download the source code
```bash
git clone https://github.com/gabrielpsilva/IntersectBot.git
```
2. Compile the source code
```bash
cd IntersectBot/
go build .
```
3. Run the application
```bash
chmod +x 700 intersectBot
./intersectBot
```
4. Do not forget to work on the pre requisites.