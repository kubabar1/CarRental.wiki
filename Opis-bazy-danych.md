<img src="https://github.com/kubabar1/readme_images_repository/blob/master/car_rental_images/CarRentalDatabaseDiagram.png"/>

# Tabele:

Baza danych składa się z 14 tabel:
1.	Bookings – tabela przechowująca rezerwacje aut.
2.	BookingStateCodes – tabela słownikowa przechowująca kody stanu zamówień.
3.	ChangesBookings – tabela przechowująca dane na temat zmian dokonanych na tabelo „Bookings”, jest ona zapełniana automatycznie poprzez napisany trigger,
4.	Locations – tabela przechowująca lokalizacje wypożyczalni aut.
5.	Users – tabela zawierająca dane użytkowników.
6.	AppUsersRoles – tabela zawierająca przypisania poszczególnym użytkownikom określonych ról.
7.	UserRoles – tabela zawierająca role przypisywane użytkownikom
8.	Vehicles – tabela zawierająca podstawowe dane pojazdów.
9.	VehicleParameters – tabela zawierająca większą liczbę danych pojazdów.
10.	VehicleStatus – tabela słownikowa przechowująca status pojazdów.
11.	Comments – tabela przechowująca komentarze na temat pojazdów.
12.	Stars – tabela przechowująca oceny pojazdów.
13.	Eqp – tabela zawierająca przypisania poszczególnym pojazdom określone elementy wyposażenia.
14.	Equipment – tabela zawierająca elementy dodatkowego wyposażenia pojazdów.

# Triggery:

## Insert:
* denyReservationUnavailableVehicle – trigger ten uniemożliwia zarezerwowanie (dodanie rezerwacji do tabeli „Bookings”) pojazdu który ma status niedostępny („UAV”);

## Delete:
* denyDeletingBooking – trigger ten uniemożliwia usuwanie rekordów z tebeli „Bookings”

## Update:
* bookingChangesStamp – trigger ten w wypadku dokonania jakiejkolwiek operacji update na tabeli zapisuje szczegóły odnośnie tej aktualizacji w tabeli „BookingChanges”

