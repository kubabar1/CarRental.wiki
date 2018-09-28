## Warstwa persystencji w aplikacji składa się z 3 elementów:
### 1. Encje 
Dzięki wykorzystaniu frameworka *Hibernate* tabele bazy danych są mapowane na odpowiednie obiekty - encje. Mechanizm ten nazywamy mapowaniem obiektowo relacyjnym - ORM. 

<img src="https://github.com/kubabar1/readme_images_repository/blob/master/car_rental_images/entities.png"/>

### 2. Repozytoria
Każde repozytorium odpowiada za komunikację z oddzielną encją. W projekcie została wykorzystana technologia *Spring Data JPA* dzięki czemu pisanie metod odpowiedzialnych za komunikację z bazą danych stało się o wiele łatwiejsze. Wystarczyło bowiem stworzyć interfejs implementujący *JpaRepository*, a następnie umieścić w nim odpowiednio nazwaną metodę (np.: Vehicle getModelById(Long id) - pobiera z tabeli *Vehicle* rekord o podanym numerze *id*) albo zwykłą metodę z adnotację *@Query(value="zapytanie")* nad nią. Ponieważ część z zapytań do bazy danych wymagała bardziej zaawansowanej i dłuższej konstrukcji, stworzyłem w części przypadków dodatkowe interfejsy (kończące się nazwą *Custom*), które zawierają listę owych metod i są implementowane przez klasy, których nazwy kończą się na *Imp*.

<img src="https://github.com/kubabar1/readme_images_repository/blob/master/car_rental_images/repositories.png"/>

### 3. Serwisy
Serwisy służą do zapewnienia konkretnych funkcjonalności i dodatkowego ułatwienia przeprowadzanych operacji na bazie danych. O ile repozytoria znajdują się najbliżej bazy danych i bezpośrednio komunikują się z danymi tabelami, o tyle serwisy służą do realizacji konkretnych procesów biznesowych. 

<img src="https://github.com/kubabar1/readme_images_repository/blob/master/car_rental_images/services.png"/>