## Prerequisites 
Before starting the deployment, make sure the application has access to the following environment variables:

**OWM_API_KEY** => Open Weather Map API key

It can be obtained here: [https://openweathermap.org/](https://openweathermap.org/)

**DB_URL** = > Connection URL for your MySQL instance

It must be formatted as follows:
`<user>:<password>@tcp(<SERVERIP>:<PORT>)/?<PARAMS>`

example: `root:123@tcp(10.0.0.140:3306)/?tls=skip-verify&autocommit=true`


# General binary deployment
_General deployment shows how to deploy this application regardless of the environment. Just compile the code and run._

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
4. Do not forget to work on the prerequisites.

# Deploy using docker
You can use the Dockerfile included in the source code to containerize the application

**Building the container:**
```bash
git clone https://github.com/gabrielpsilva/IntersectBot.git
cd IntersectBot/
go build .
chmod +x 700 intersectBot
cd ..
docker build -t <your_tag:version> -f IntersectBot/Dokcerfile .
```
**Running the container:**

Do not forget to work on the prerequisites and expose then to the container as below:
```Bash
docker run --rm -it -e OWM_API_KEY=$OWM_API_KEY -e DB_URL=$DB_URL -p 80:8000 -p 3306:3306 <your_tag:version>
```