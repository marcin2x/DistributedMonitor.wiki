# Wymagania systemowe
## Serwer GUI:
* Node.js

## Monitor oraz sensor:
* Python3.5 lub nowszy
* pip

## Autoclient
* Java SDK 1.8
* Apache Maven 3

# Instalacja pakietów
W głównym folderze z modułem znajduje się plik requirements.txt, który zawiera wszystkie potrzebne pakiety do uruchomienia danego modułu. Aby je zainstalować należy wywołać:\
`pip install -r requirements.txt`

# Zmiana konfiguracji modułów
Wszystkie moduły są wstępnie skonfigurowane. W przypadku konieczności wprowadzenia zmian:
### Połączenie serwer GUI <-> Serwer autoryzacyjny:
1. /src/webapp/app.js - linie 23, 24
2. /src/authentication_service/run.py - linia 2
3. /scripts/stop_auth.sh

### Połączenie Serwer GUI <-> Monitor:
1. /src/webapp/app.js - linia 48
2. /src/monitor/run.py - linia 4
3. /scripts/stop_monitor.sh linia 1

### Połączenie Monitor <-> Sensor:
1. /src/monitor/tcp_server_config.json
2. /src/sensor/sensor_config.json
3. /scripts/stop_monitor.sh linia 2

### Połączenie Autoclient <-> Serwer autoryzacyjny:
1. /src/auto_client/desktop/src/main/resources/pl/client/config.properties

