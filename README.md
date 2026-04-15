# AirportManagementBouthainaKh

Projet d'exercices .NET (C#) pour la gestion simplifiée d'un aéroport.

Caractéristiques
- Cible : .NET 10
- Solution composée de :
  - AM.ApplicationCore : classes métier (Passenger, Staff, Traveller, Flight, Plane...)
  - AM.UI.Console : projet console pour tests et démonstration

Fonctionnalités implémentées
- Polymorphisme par signature et héritage :
  - Passenger.CheckProfile(...) : surcharges pour (first, last), (first, last, email) et une version params qui remplace les deux.
  - Passenger.PassengerType() (virtual) ; overrides dans Staff et Traveller réutilisant base.PassengerType().
- Tests manuels ajoutés dans AM.UI.Console\Program.cs pour vérifier CheckProfile et PassengerType.

Comment construire et exécuter
1. Ouvrir le projet dans Visual Studio 2026 ou utiliser l'interface en ligne de commande.
2. Depuis la racine du dépôt, en PowerShell :

   dotnet build
   dotnet run --project AM.UI.Console

Ceux-ci compileront la solution et lanceront le projet console qui affiche les tests ajoutés.

Prochaines tâches suggérées
- Implémenter la liste statique List<Flight> listFlights et la classe de service FlightMethods.
- Implémenter les méthodes demandées pour les structures itératives :
  - GetFlightDates(string destination) (for et foreach)
  - GetFlights(string filterType, string filterValue)
- Ajouter des tests automatisés (unit tests).

Exemples de commandes Git

   git add .
   git commit -m "Implémentation du polymorphisme et tests (Passenger, Staff, Traveller)"
   git push origin main

Contacter
- Ce dépôt contient des exercices pédagogiques ; adaptez les noms de branche et la description de commit selon vos conventions.
