# #1 Docker Desktop Update

## Software updates
- Open Docker Desktop app.
- Goto `Setting` icon on top right corner and click on it.
- Goto `Software updates` menu from the list (on left side).
- Download the updates and apply.
- Restart the laptop. 

## Check Docker running state
- Open Docker Desktop app.
- You should see 'Engine Running' state in the bottom left corner. 




# #2 Neo4j Docker Container

## Get the required yml file
- Goto SDLC SharePoint Documents path ( SDLC -> Documents -> Docker Containers -> neo4j )     [Neo4jDockerComposeYml](https://innoartin.sharepoint.com/sites/SDLC/Shared%20Documents/Forms/AllItems.aspx?id=%2Fsites%2FSDLC%2FShared%20Documents%2FDocker%20Containers%2Fneo4j&viewid=b5bea8be%2D393f%2D4e1e%2D9b05%2Dcabf93a3a5aa)
- Download docker-compose.yml file. 
- Move to "D:\Docker Containers\neo4j"

|docker-compose.yml|
|------------------|
```
services:

  database:
    user: neo4j:neo4j
    image: neo4j:5.23
    ports:
      - 7687:7687
      - 7474:7474
    volumes:
      - ./data:/data
    environment:
      - NEO4J_AUTH=${NEO4J_USERNAME-neo4j}/${NEO4J_PASSWORD-password}
      - NEO4J_PLUGINS=["apoc"]
      - NEO4J_db_tx__log_rotation_retention__policy=false
      - NEO4J_dbms_security_procedures_unrestricted=apoc.*
    healthcheck:
        test: ["CMD-SHELL", "wget --no-verbose --tries=1 --spider localhost:7474 || exit 1"]
        interval: 15s
        timeout: 30s
        retries: 10
    networks:
      - net

 
networks:
  net:
```



## Create local volume data folder
- Goto "D:\Docker Containers\neo4j"
- Create `data` folder

## Execute Docker Compose
- Open Docker Desktop app.
- Open Terminal in Docker Desktop app. 
- Goto "D:\Docker Containers\neo4j" in Terminal using CD command.

**To start**
```
docker compose up -d
```
**To stop**
```
docker compose down
```

> [!WARNING]
> Do not remove the `data` folder once data added. 

> [!NOTE]
> Docker compose up and down can be used as required. i.e., at end of the day, container can be stopped and next day it can be brought up again with data entry made on the previous day. (Hence do not remove data folder if old data required)


Available variables:
| Variable Name          | Default value                      | Description                                                             |
|------------------------|------------------------------------|-------------------------------------------------------------------------|
| NEO4J_USERNAME         | neo4j                              | REQUIRED - Username for Neo4j database                                  |
| NEO4J_PASSWORD         | password                           | REQUIRED - Password for Neo4j database                                  |


# #3 Applications

Here's what's in this Docker Compose:

| Name |  URL  | Description |
|------|-------|-------------|
| DB Client | http://localhost:7474 | Neo4j Browser. The database can be explored at http://localhost:7474/. |
|Bolt Connector| bolt://localhost:7687| Used by Cypher Shell, Neo4j Browser, and the official Neo4j drivers.|


