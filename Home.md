# AuctionPlanning-Service Dokumentation

**AuctionPlanning-Service** håndterer auktioner i `Auctions\listings` Database\collection.
<br>Man kan tilgå servicen igennem Nginx-servicen som ruter den igennem port 4000: `localhost:4000/auctionplanning/`

## API Endpoints

### [POST] /AuctionPlanningService/[addAuction](https://github.com/GitPushers-Auktionshus/AuctionPlanning-Service/blob/develop/AuctionPlanningServiceAPI/Service/MongoDBService.cs#L99)

Opretter en ny auktionsplan i databasen.
Modtager et JSON-dokument med denne format:
```
{
  "HighestBid": 25000,
  "BidCounter": 69,
  "StartDate": "2023-05-15T12:00:00",
  "EndDate": "2023-05-20T12:00:00",
  "Views": 61,
  "ArticleID": "66"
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
  "HighestBid": 1000,
  "BidCounter": 79,
  "StartDate": "2023-05-15T12:00:00",
  "EndDate": "2023-05-20T12:00:00",
  "Views": 241,
  "ArticleID": "66"
}
```

## Dependencies & Packages
* BCrypt.net
* MongoDB.driver
* NLog
* NLog.Web.AspNetCore
* NLog.Targets.Loki