# Środowisko:
Dane do logowania
* IP: 52.232.125.49
* Użytkownik: distributed_user


# Startowanie monitora
Po zalogowaniu w folderze **DistributedMonitor/setup** należy uruchomić skrypt: "run_monitor.sh"

```sh
export PYTHONPATH=$(cd ..; pwd)
cd ../src/monitor/
nohup python3.5 run.py >> $PYTHONPATH/logs/monitor.log &
nohup python3.5 -u run_tcp_server.py >> $PYTHONPATH/logs/monitor_tcp.log &
```





# Zamykanie monitora
Po zalogowaniu w folderze **DistributedMonitor/setup** należy uruchomić skrypt: "stop_monitor.sh"

```sh
lsof -i:8080 -t | xargs kill -9
lsof -i:8000 -t | xargs kill -9
```

