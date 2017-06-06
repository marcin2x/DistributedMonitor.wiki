
1. [Serwis autentykacyjny]()
2. [Klient automatyczny]()
3. [Klient webowy]()
4. [Monitor]()
5. [Sensor]()


***
# Serwis autentykacyjny
***


# Klient automatyczny

Uruchamiany jest on poprzez odpalenie pliku .jar:

`java -jar nazwa_pliku.jar`

Po uruchomieniu widzimy okno logowania. Jako użytkownika wpisujemy zarejestrowanego maila, oraz hasło.

[[images/desktop_login.png]]

Gdy użytkownik zaloguje się, przeniesie nas to do listy monitorów z podaną nazwą, adresem oraz portem.

[[images/auto_client.png]]

Jest możliwość wyświetlenia pomiarów dla konkretnego monitora. Należy wybrać dany monitor, by dostać się do pomiarów.

***

# Klient webowy

### Uruchomienie aplikacji webowej

Przed uruchomieniem aplikacji należy zainstalować wymagane pakiety przez uruchomienie: `npm install`

Po zainstalowaniu pakietów możemy zbudować projekt i uruchomić go w przeglądarce przez polecenie: `npm run postinstall`

Należy odpalić `npm run server` aby uruchomić serwer proxy'ujący do api. 

W celu uruchomienia api lokalnie, możemy do tego użyć polecenia: `npm run localapi`

### Wejście na aplikację webową





***
# Monitor
***


# Sensor