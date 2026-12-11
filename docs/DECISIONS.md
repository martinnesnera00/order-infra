# Deník rozhodnutí

Každý den 2–3 věty: co jsem rozhodl a proč.

## 7. 12. 2026

Každá služba má vlastní repozitář (`order-infra`, `objednavky-order-service`) a vlastní Postgres (order-db na 5432, notification-db na 5433), aby si služby nesahaly do cizích dat. Postgres 19 ukládá data do `/var/lib/postgresql`, ne do `.../data` jako dřív, proto je tam připojený pojmenovaný volume. Heslo zatím zůstává natvrdo v compose, přesun do `.env` jsem odložil na dobu před prvním skutečným heslem.

## 8. 12. 2026

Kafka padala s kódem 139 (SIGSEGV), protože Colima běžela jako x86_64 a JVM pod emulací na Apple Silicon nefunguje spolehlivě. Pro tenhle projekt mám proto vlastní Colima profil `objednavky` (aarch64, 4 CPU, 6 GiB) a pracovní profil `default` nechávám beze změny. Kafka `apache/kafka:4.4.0` běží v režimu KRaft s jedním uzlem v kombinovaném režimu (broker + controller), replikační faktor je 1; lokálně víc uzlů nepotřebuju a verzi image mám pevnou, ne `latest`.

## 9. 12. 2026

Kafka má tři listenery: INTERNAL (:19092, pro kontejnery přes `kafka:19092`), EXTERNAL (:29092, z Macu přes `localhost:9092`) a CONTROLLER (:9093). Healthcheck volá `kafka-broker-api-versions.sh` na INTERNAL, protože ověří, že broker opravdu odpovídá na protokol Kafky, ne jen že běží proces. Hikari má `connection-timeout` 5 s místo výchozích 30 s, aby `/actuator/health` při spadlé databázi odpověděl rychle (fail fast).

## 10. 12. 2026

Dockerfile pro order-service staví jar přes `./mvnw` uvnitř image (multi-stage), ne z `target/` na Macu, aby build nezávisel na mém prostředí a šlo zkoušet cache vrstev. Závislosti se stahují přes `dependency:go-offline` v samostatné vrstvě před kopírováním `src/`, výsledný image obsahuje jen JRE a vrstvy Spring Bootu a běží pod uživatelem `app`, ne pod rootem. Testy se při buildu přeskakují, dokud je nevyřeší Testcontainers (Fáze 3).
