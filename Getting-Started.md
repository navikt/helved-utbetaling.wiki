# Prerequisite
`brew install docker colima`

Tester som bruker Postgres benytter seg av `Testcontainers`.

```properties
# ~/.testcontainers.properties
docker.client.strategy=org.testcontainers.dockerclient.UnixSocketClientProviderStrategy
checks.disable=true
testcontainers.reuse.enable=true
ryuk.disabled=true
```

Oppdater rc for ditt shell, f.eks `bash`: 

```properties
# ~/.bash_profile
export DOCKER_HOST="unix://${HOME}/.colima/docker.sock"
export TESTCONTAINERS_DOCKER_SOCKET_OVERRIDE="/var/run/docker.sock"
```

# Build
Bygg hele prosjektet: `./gradlew build`

Bygg én app: `./gradlew apps:abetal:build`

# Developer Workflow
Vi kjører `trunc based development` og par-programmering.
Det betyr at vi kun bruker `main` og pusher kode direkte dit. Dette fungerer fint fordi vi par-programmerer.
Dersom man jobber på noe alene kan man enten lage en branch med pull-request, 
eller vente med merge til en annen på teamet har tid til å se igjennom før du pusher rett til remote (main).

Alle tjenestene (under `/apps`) har sin egen workflow (på Github Actions).
Når en endring blir gjort en app (`/apps/<appname>/*` eller i et av bibliotekene (`/libs/*`) så vil den eller de berørte workflowene trigges.
Tjenestene deployes til både `dev-gcp` og `prod-gcp` samtidig.

Alle topics (`/topics`) har en egen workflow som deployer alle topics til dev og prod hvis noe i topics-direcoy er endret.

Bibliotekene releases ikke, men er kun avhengige `gradle modules`, med unntak av xml-tjenestekontrakter som ligger i et eget repo:
[helved-libs](https://github.com/navikt/helved-libs)