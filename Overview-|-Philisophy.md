# Definition
Fellestjeneste for å enklere kunne utbetale, avstemme og simulere utbetalinger mot "OS/UR/Oppdrag Z".

# Why monorepo
Det er fler teknologier involvert i en middlware mellom nyere og eldre teknologier.

Derfor har vi separert tjenestene (under `/apps`) mot vedtaksteamene og mot legacy systemene.

Egne biblioteker (under `/libs`) gjør oppgradering på tvers av tjenester sømløst og robust
fordi vi kan bygge alle systemene samtidig.

Vi opplever lavere kognitiv last ved å ha alt som er relatert samlet ett sted.
Navigasjon og endring blir enklere.

# Tech stack
Kotlin
Ktor (http server)
Kafka Streams (integration)
PostgresSQL (jdbc)
IBM MQ (javax.jms)
JAXb (xml soap webservice)
Open Telemetry (tracing)

# Architecture
TODO