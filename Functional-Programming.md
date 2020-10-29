## Week 1

Ik heb in de vakantie meerdere cursussen gedaan om mijn kennis op te krikken. Dit heb ik gedaan omdat ik een beetje bang was voor dit blok en had ik er eigenlijk niet zo veel zin in. In het begin van deze week heb ik gewerkt aan de "basic data structures" op freecodecamp. Dit heeft mij best veel geholpen om de opdracht beter te begrijpen en vooral ook waar ik moet beginnen met de data. 

Uiteindelijk ben ik gaan kijken naar de data van vorig blok. Het leek me leuk om te kijken of onze CMD studenten meer katten-mensen zijn of honden-mensen. Ik heb dit onderzocht en de afbeelding hieronder is het resultaat. Ik heb de data opgeschoond en heb de "dirty" value's meegenomen in het eindresultaat.

Ik heb gelijk een stuk meer zin in dit blok en mijn motivatie is weer helemaal 100%!!!!!!

![](https://github.com/sreen020/functional-programming/tree/main/survey-data/wikiImages/img-week-1.png)


***

## Week 2

In week 2 ben ik begonnen met het bekijken van de RDW data. Dit zijn 37 grote bestanden die vol staan met honderden/duizenden regels data. Uiteindelijk ben ik tot een actueel en interessant concept gekomen. 

“Amsterdam wilt steeds minder auto's in de stad hebben, heeft dit invloed op de aantal verkoop punten die er worden neergezet en weggehaald?” 

Na het bekijken van de data heb ik gefilterd op wat ik allemaal nodig heb voor mijn visualisatie. Hierbij heb ik ook gekeken naar hoe de data uit de dataset komt. De datums komen zo uit de dataset: 20180719. Ik heb doormidden van .slice de waardes gescheiden waardoor ik ze straks in elk date formaat kan plaatsen.

```js

    const getYears = dataRow.startdatesellingpoint.slice(0, 4);
    const getMonths = dataRow.startdatesellingpoint.slice(4, 6);
    const getDays = dataRow.startdatesellingpoint.slice(6, 8);

    const date = `${getDays}-${getMonths}-${getYears}`;


```

Verder ga ik werken met de locatie van bepaalde verkooppunten. Deze data is opgedeeld in latitude en longitude. Omdat ik nog niet goed kon vinden hoe D3 deze data wilt hebben, heb ik ze maar gescheiden in verschillende variable. 

```js

  dataArray.forEach((dataRow) => {
    const latitude = dataRow.location.latitude;
    const longitude = dataRow.location.longitude;

    const coordinates = `${latitude} - ${longitude}`;
  });


```

Na het “schoonmaken” en bekijken van deze data ben ik voor mijzelf gaan nadenken hoe ik deze data wil visualiseren. Ik heb schetsen gemaakt om mijn concept vorm te geven:

SCHETSEN
