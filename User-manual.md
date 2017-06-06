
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

[[images/dashboard.png]]

Aby dostać się do konkretnego monitora i zobaczyć pomiary, używamy do tego celu przycisku **View Details**.



***
# Monitor
***


# Sensor