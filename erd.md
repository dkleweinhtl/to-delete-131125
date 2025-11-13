# ERD - Entity-Relationship-Diagramm

```puml
@startuml
entity "Ben

utzer" as User {
  * BenutzerID : int <<PK>>
  --
  * Benutzername : varchar
  * Passwort : varchar
  * Email : varchar
}