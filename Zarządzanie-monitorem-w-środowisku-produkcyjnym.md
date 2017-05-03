# Środowisko:
Dane do logowania
* IP: 52.232.125.49
* Użytkownik: distributed_user


# Startowanie monitora
Po zalogowaniu w folderze domowym użytkownika należy uruchomić skrypt: "run_monitor.sh"

```sh
export PYTHONPATH=/home/distributed_user/DistributedMonitor
cd /home/distributed_user/DistributedMonitor/src/monitor/
nohup python3.5 run.py > /home/distributed_user/monitor.log &
```





# Zamykanie monitora
Po zalogowaniu w folderze domowym użytkownika należy uruchomić skrypt: "stop_monitor.sh"

```sh
lsof -i:8080 -t | xargs kill -9
```

