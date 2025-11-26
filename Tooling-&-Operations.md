# Monorepo Tooling Guide
Alle applikasjoner skal ligge under `/apps`.

Alle felles biblioteker skal ligge under `/libs`.

Felles modeller (domene, dtoer) skal ligge under `/models`.

Alle topic-definisjoner (ikke internal kafka streams topics) skal ligge under `/topics`.

En app kan bygges eller testes med `./gradlew apps:<appnavn>:build` eller `./gradlew app:<appnavn>:test`.

For å bygge main classfiles: `./gradlew apps:<appnavn>:assembler`, eller test classfiles: `./gradlew apps:<appnavn>:testClasses`.

For å bygge og teste hele repoet: `./gradlew build` eller `./gradlew test`.

# CI/CD & Deployments
Bygg kjøres automatisk ved push til `main` branch. Her kjøres tester bygg, og ved suksess deployes dev og prod i parallell.

Vi har en workflow per applikasjon, og en egen workflow for `pull-requests` som benyttes av dependabot.
I tillegg har alle `topics` en egen workflow.

# Testing & Quality
Vi følger HoneyComb testing strategy, dvs at vi har flest integration tester (som martin fowler kaller component testing), og vi har få eller ingen integrated tester (e2e) eller implementation detail tester (unit-tester). Dvs at vi ikke bryr oss om implementasjonsdetaljer men heller legger lista på testet funksjonalitet. Vi får et mer robust test-grunnlag og vi styrker regresjon ved endringer.
