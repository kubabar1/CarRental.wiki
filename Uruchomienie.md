### Do uruchomienia potrzebne będą:
<ul>
  <li>serwer MySQL (można go pobrać poleceniem <i>sudo apt-get install mysql-server</i>),</li>
  <li>Maven (można go pobrać poleceniem <i>sudo apt-get install maven</i>),</li>
  <li>Tomcat (należy później skonfigurować użytkowników i nadać im odpowiednie prawa)</li>
</ul>

</br>

### W celu uruchomienia projektu należy wykonać następujące kroki:
1.	Sklonuj repozytorium: https://github.com/kubabar1/CarRental.git
```
  git clone https://github.com/kubabar1/CarRental.git
```

2.	Używając skryptu bazy danych o nazwie carrental.sql znajdującego się <a href="https://github.com/kubabar1/CarRental/blob/master/carrental.sql">tutaj</a> 
utwórz bazę danych na serwerze MySQL. Aby zainstalować bazę danych należy wpisać poniższą komendę:
```
   sudo mysql –u root < carrental.sql
```

Polecenie to spowoduje usunięcie istniejącej bazy danych o nazwie carrental (jeżeli istnieje) i utworzenie nowej wraz z tabelami i wpisanymi do nich wartościami. 
!!! bardzo istotne jest to, aby w naszej bazie danych znajdował się użytkownik root, nie posiadający hasła, jeżeli jednak jest ustawione hasło, należy je wpisać w pliku *persistence-mysql.properties* <a href="https://github.com/kubabar1/CarRental/blob/master/CarRental/src/main/java/persistence-mysql.properties">link</a>.

3.	Przejdż do katalogu w projekcie w którym znajduje się plik pom.xml i wykonaj następujące polecenie:
 ```
   sudo mvn clean install
```
 
*sudo* jest konieczne ze względu na fakt, że Maven tworzy w folderze głównym systemu folder w którym wypakowuje część zdjęć 
wykorzystywanych w aplikacji oraz w którym są przechowywane m.in. zdjęcia dodanych przez nas aut.

4.	Po zakończeniu działania programu Maven należy przejść do folderu *CarRental/target* i skopiować plik CarRental.war do folderu 
*webapps* naszego serwera *Tomcat* (np. dla serwera Tomcat 8 będzie to folder */var/lib/tomcat8/webapps*).

5.	Edytujemy konfigurację w pliku */etc/tomcat8/server.xml*:

a)	Dla systemu Windows
```
  <Host name="localhost">
    
  
    <Context docBase="C:\carrental\img\vehicles_img" path="/CarRental/vehicles-img"/>
    <Context docBase="C:\carrental\img\etc_img" path="/CarRental/etc-img"/>
  </Host>
```
    
b)	Dla systemu Linux: 
```
  <Host name="localhost">
    
  
    <Context docBase="/carrental/img/vehicles_img" path="/CarRental/vehicles-img"/>
    <Context docBase="/carrental/img/etc_img" path="/CarRental/etc-img"/>
  </Host>
```
    
Dzięki temu nasza aplikacja będzie mogła mieć dostęp do zdjęć przechowywanych na dysku.

6.	Uruchamiamy serwer poleceniem (dla wersji serwera Tomcat 8): 
```
  sudo service tomcat8 start 
```

7.	Wpisujemy w przegladarce adres *http://localhost:8080/CarRental*