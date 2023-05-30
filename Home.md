# AuctionPlanning-Service Dokumentation

**AuctionPlanning-Service** håndterer auktioner i `Auctions\listings` Database\collection.
<br>Man kan tilgå servicen igennem Nginx-servicen som ruter den igennem port 4000: `localhost:4000/auctionplanning/`

## API Endpoints

### [POST] /AuctionPlanningService/[addAuction](https://github.com/GitPushers-Auktionshus/AuctionPlanning-Service/blob/develop/AuctionPlanningServiceAPI/Service/MongoDBService.cs#L99)

Opretter en ny auktionsplan i databasen.
Modtager et JSON-dokument med denne format:
```
{
  "StartDate": "2022-01-01T12:00:00",
  "EndDate": "2040-01-02T14:00:00",
  "ArticleID": "646c69fc35339888a6b1c5b7"
}

```


### [GET] /AuctionPlanningService/[getauction/{auctionID}](https://github.com/GitPushers-Auktionshus/AuctionPlanning-Service/blob/develop/AuctionPlanningServiceAPI/Service/MongoDBService.cs#L179)

Henter en specifik auktion fra databasen ud fra auctionsID.
<br>Returnerer alt information om auktionen med det tilhørende AuktionID.

### [GET] /AuctionPlanningService/[getAll](https://github.com/GitPushers-Auktionshus/AuctionPlanning-Service/blob/develop/AuctionPlanningServiceAPI/Service/MongoDBService.cs#L129)
Henter alle auktioner fra databasen og returnere dem i en liste.

### [DELETE] /AuctionPlanningService/[deleteAuction/{auctionID}](https://github.com/GitPushers-Auktionshus/AuctionPlanning-Service/blob/develop/AuctionPlanningServiceAPI/Service/MongoDBService.cs#L150)
Sletter en auktion fra databasen med samme auktionsID som sendes med i stien.

### [PUT] /AuctionPlanningService/[updateauction/{auctionID}](https://github.com/GitPushers-Auktionshus/AuctionPlanning-Service/blob/develop/AuctionPlanningServiceAPI/Service/MongoDBService.cs#L206)
Opdaterer en auktion i databasen.
<br>Modtager et JSON-dokument med denne format:
```
{
  "StartDate": "2040-05-10T13:00:00",
  "EndDate": "2069-05-02T19:00:00",
  "ArticleID": "646c69fc35339888a6b1c5b7"
}
```

### [GET] /AuctionPlanningService/[categories/{categoryCode}](https://github.com/GitPushers-Auktionshus/AuctionPlanning-Service/blob/fff66aa0fb4d01ee774ca9d53676ab4b972c2867/AuctionPlanningServiceAPI/Controllers/AuctionPlanningController.cs#LL70C5-L70C11)

Henter alle auktioner der matcher kategorikoden fra databasen og returnerer dem i en liste.

### [GET] /AuctionPlanningService/[getAllActive](https://github.com/GitPushers-Auktionshus/AuctionPlanning-Service/blob/fff66aa0fb4d01ee774ca9d53676ab4b972c2867/AuctionPlanningServiceAPI/Controllers/AuctionPlanningController.cs#LL63C7-L63C7)

Henter alle aktive auktioner fra databasen og returnerer dem i en liste.


Henter alle auktioner der matcher kategorikoden fra databasen og returnerer dem i en liste.

## Dependencies & Packages
* MongoDB.driver
* NLog
* NLog.Web.AspNetCore
* NLog.Targets.Loki