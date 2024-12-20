# The container cyberbro is running
1. ```docker exec -it cyberbro bash```
2. ```root@7b6e1c38676e:/app# apt update && apt install nano && nano secrets.json```
3. ```root@7b6e1c38676e:/app# service supervisor restart```
4. ```root@7b6e1c38676e:/app# exit```
5. Then go to http://127.0.0.1:5000 and user Cyberbro.

# The container cyberbro is not running
1. Edit `secrets.json` with the updated values
2. ```docker compose up --build --no-cache```
3. Then go to http://127.0.0.1:5000 and user Cyberbro.
