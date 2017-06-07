
1. [Serwis autentykacyjny]()
2. [Klient automatyczny]()
3. [Klient webowy]()
4. [Monitor]()
5. [Sensor]()


***
# Serwis autentykacyjny

Aby uruchomić serwis autentykacyjny, należy uruchomić skrypt `scripts/run_auth.sh`.

W celu zatrzymania serwisu uruchamiamy skrypt `scripts/stop_auth.sh`.
***


# Klient automatyczny

Uruchamiany jest on poprzez odpalenie pliku .jar:

`java -jar nazwa_pliku.jar`

Po uruchomieniu widzimy okno logowania. Jako użytkownika wpisujemy zarejestrowanego maila, oraz hasło.

[[https://github.com/marcin2x/DistributedMonitor/blob/master/images/desktop_login.png]]

Gdy użytkownik zaloguje się, przeniesie nas to do listy monitorów z podaną nazwą, adresem oraz portem.

[[https://github.com/marcin2x/DistributedMonitor/blob/master/images/auto_client.png]]

Jest możliwość wyświetlenia pomiarów dla konkretnego monitora. Należy wybrać dany monitor, by dostać się do pomiarów.

[[https://github.com/marcin2x/DistributedMonitor/blob/master/images/auto_client_measurements.png]]

***

# Klient webowy

### Uruchomienie aplikacji webowej

Przed uruchomieniem aplikacji należy zainstalować wymagane pakiety przez uruchomienie: `npm install`

Po zainstalowaniu pakietów możemy zbudować projekt przez polecenie: `npm run postinstall`

Należy odpalić `npm run server` aby uruchomić serwer proxy'ujący do api oraz aplikację na porcie **8080**. 

W celu uruchomienia api lokalnie, możemy do tego użyć polecenia: `npm run localapi`

### Wejście na aplikację webową

Po uruchomieniu api oraz aplikacji, możemy uruchomić ją w przeglądarce na bieżącej maszynie pod portem 8080.

Zostaniemy przekierowani na stronę logowania. Aby uzyskać dostęp należy przejść proces rejestracji. 
Przechodzimy do podstrony `/register` klikając przycisk **Sign up** pod formularzem logowania.
Po podaniu danych i zatwierdzeniu rejestracji wracamy do ekranu logowania i logujemy się do aplikacji.

Na ekranie dashboard'u zostanie pokazana lista dodanych przez użytkownika monitorów. 
Możemy zarejestrować monitory pod wskazanym adresem oraz portem.

[[https://github.com/marcin2x/DistributedMonitor/blob/master/images/dashboard.PNG]]

Aby dostać się do konkretnego monitora i zobaczyć pomiary, używamy do tego celu przycisku **View Details**.

Po wejściu w detale będziemy w stanie śledzić pomiary na wykresach dla wybranych sensorów. Wykres umożliwia wyświetlenie
danych pochodzących z zasobów **CPU** oraz **RAM**, przesyłanych przez wybrany sensor. Dodatkowo możemy filtrować dane wyświetlane na wykresie po dacie. Domyślnie wykres odświeża się co 10 sekund. Możemy to zmienić w polu nad wykresem.

[[https://github.com/marcin2x/DistributedMonitor/blob/master/images/webapp_chart.PNG]]

Pod wykresem znajduje się lista ostatnich pomiarów, które zostały przesłane do monitora.
Listę możemy filtrować wyszukując po nazwie hosta.

Oprócz prostych pomiarów pochodzących z sensora, możemy dodawać własne złożone pomiary:
- średnia ruchoma istniejącego pomiaru
- minimum istniejącego pomiaru 
- maximum istniejącego pomiaru

[[https://github.com/marcin2x/DistributedMonitor/blob/master/images/complex.PNG]]

Po zatrzymaniu odświeżania wykresu, możemy wyeksportować dane do pliku __.csv__

***
# Monitor

Aby uruchomić monitor należy uruchomić skrypt `scripts/run_monitor.sh`.

W pliku **tcp_server_config.json** podany jest host i port, pod którym uruchomiony jest monitor.

W celu zatrzymania monitora uruchamiamy skrypt `scripts/stop_monitor.sh`.
***
# Sensor

Sensor uruchamiany jest skryptem `scripts/run_sensor.sh`.

Aby ustawić adres i port monitora do którego sensor wysyła pomiary otwieramy plik **sensor_config.json**, gdzie jesteśmy w stanie modyfikować te wartości.

W celu zatrzymania sensora uruchamiamy skrypt `scripts/stop_sensor.sh`.
