# Helm-Chart: pool

Dieses Helm-Chart deployt die Demo-Anwendung für die Passwort-Rotation mit Istio in einen kind-Cluster. Es rendert das Deployment der Spring-Boot-Anwendung, das Secret `pool-db` mit den DB-Zugangsdaten, einen Service `mysql` für die MySQL außerhalb des Clusters sowie Service, Istio-Gateway und VirtualService für den Zugriff von außen.

Die Beispiele verwenden das Release `pool` im Namespace `pool`. Alle Befehle aus dem Projekt-Root ausführen.

## Wichtige Werte (`values.yaml`)

| Key | Beschreibung | Default |
|---|---|---|
| `name` | Name von Deployment und Service, Präfix des Secrets (`<name>-db`) | `pool` |
| `replicaCount` | Anzahl Replicas | `1` |
| `image.repository` / `image.tag` | Container-Image | `localhost:5001/pool` / `latest` |
| `service.port` | Port der Anwendung und des Service | `8080` |
| `hosts` | Hostnamen für Gateway und VirtualService | `pool.localhost`, `pool.gmk.lan` |
| `database.host` | IP oder Hostname der MySQL, Pflichtwert ohne Default | `""` |
| `database.port` / `database.name` | Port und Datenbankname der MySQL | `3306` / `pool` |
| `database.username` / `database.password` | Startwerte für das Secret beim ersten Install | `pool` / `poolsecret` |
| `hikari.*` | HikariCP-Einstellungen, gesetzt als `SPRING_DATASOURCE_HIKARI_<KEY>` | z. B. `maximumPoolSize: 10`, `maxLifetime: 300000` |
| `resources` | Requests und Limits des Containers | Requests `200m`/`300Mi`, Limit `500Mi` |

Das Deployment bindet das Secret zusätzlich als Volume unter `/etc/pool-db` ein. Ändert sich das Secret, aktualisiert kubelet die Dateien, und die Anwendung stellt den Hikari-Pool auf die neuen Zugangsdaten um.

## Installieren

Voraussetzung: Image liegt in `localhost:5001/pool`, Namespace `pool` existiert mit `istio-injection=enabled`. Beides erledigt `install.sh`.

`database.host` ist Pflicht. Ohne den Wert bricht das Chart mit `database.host fehlt (config.env)` ab. `<DB_HOST>` und `<DB_PORT>` sind die Werte aus `config.env`. Eine IP wird zu Service plus EndpointSlice, ein Hostname zu einem `ExternalName`-Service.

```bash
kubectl create namespace pool --dry-run=client -o yaml | kubectl apply -f -
kubectl label namespace pool istio-injection=enabled --overwrite

helm install pool ./pool-chart -n pool \
  --set image.repository=localhost:5001/pool \
  --set-string image.tag=<TAG> \
  --set-string database.host=<DB_HOST> \
  --set database.port=<DB_PORT>
```

Beim ersten Install legt das Chart das Secret `pool-db` mit `database.username` / `database.password` aus `values.yaml` an.

## Aktualisieren

```bash
helm upgrade --install pool ./pool-chart -n pool \
  --set image.repository=localhost:5001/pool \
  --set-string image.tag=<NEUER_TAG> \
  --set-string database.host=<DB_HOST> \
  --set database.port=<DB_PORT>
kubectl rollout status deployment/pool -n pool --timeout=180s
```

`upgrade --install` funktioniert auch, wenn das Release noch nicht existiert. Nur ein neuer `image.tag` löst einen Rollout aus, mit `latest` sieht Helm keine Änderung. `--set-string` verhindert, dass ein reiner Zahlen-Tag wie `20261010120000` als Zahl gelesen wird.

Das Secret `pool-db` bleibt beim Upgrade unverändert (per `lookup`), ein rotiertes Passwort wird also nicht zurückgesetzt.

### Secret zurücksetzen

Wird die DB neu aufgesetzt, kennt sie nur noch `pool` / `poolsecret`. Enthält das Secret noch rotierte Zugangsdaten, scheitern neue Pods mit `Access denied for user ...`. `db-uninstall.sh` löscht das Secret deshalb mit, wenn es das Volume entfernt. Wurde die DB auf anderem Weg neu aufgesetzt, Secret von Hand löschen, damit das Chart es wieder aus `values.yaml` anlegt:

```bash
kubectl delete secret pool-db -n pool
helm upgrade --install pool ./pool-chart -n pool \
  --set image.repository=localhost:5001/pool \
  --set-string image.tag=<TAG> \
  --set-string database.host=<DB_HOST> \
  --set database.port=<DB_PORT>
kubectl rollout restart deployment/pool -n pool
kubectl rollout status deployment/pool -n pool --timeout=180s
```

Das Secret ist danach wieder auf dem Startwert (Version `initial`). `rollout restart` ist nötig, wenn sich `image.tag` nicht ändert, denn dann startet Helm keine neuen Pods. Laufende Pods mit kaputtem Pool würden sonst erst nach dem nächsten Volume-Sync von kubelet umstellen.

### Zurück auf eine frühere Version

Nicht `helm rollback` verwenden. Helm rendert die Templates dabei nicht neu, sondern spielt das gespeicherte Manifest der Ziel-Revision ein. Darin steht das Secret mit dem Stand, den `lookup` damals gefunden hat. Wurde seitdem rotiert, schreibt kubelet ein verworfenes Passwort in die Pods, und neue Verbindungen scheitern mit `Access denied`.

Stattdessen den alten Image-Tag mit `upgrade` neu ausrollen. Dabei übernimmt `lookup` das aktuelle Secret:

```bash
helm get values pool -n pool --revision <REVISION>   # image.tag der alten Revision
helm upgrade --install pool ./pool-chart -n pool \
  --set image.repository=localhost:5001/pool \
  --set-string image.tag=<ALTER_TAG> \
  --set-string database.host=<DB_HOST> \
  --set database.port=<DB_PORT>
```

Ist ein `helm rollback` schon passiert, kennt das Secret das aktuelle Passwort nicht mehr. Dann die DB als root an das Secret anpassen: `ALTER USER '<user>'@'%' IDENTIFIED BY '<passwort aus dem Secret>';`. Offene Verbindungen laufen weiter, neue Logins klappen wieder.

## Status

```bash
helm status pool -n pool                    # STATUS, Revision, letztes Deployment
helm status pool -n pool --show-resources   # erzeugte Objekte
helm history pool -n pool                   # alle Revisionen
helm get values pool -n pool                # per --set übergebene Werte
kubectl get pods -n pool                    # laufen die Pods wirklich?
```

## Deinstallieren

```bash
./uninstall.sh                              # helm uninstall, Namespace bleibt
```

Damit wird auch das Secret `pool-db` gelöscht. Enthält es rotierte Zugangsdaten (`version` ist nicht `initial`), bricht `uninstall.sh` ab, außer mit `--force`. Ein neuer Install legt es wieder mit dem Passwort aus `values.yaml` an. Wurde vorher mit `change-password.sh` oder `change-user.sh` rotiert, passen die Zugangsdaten nicht mehr zur DB. Dann beim Install `--set database.username=<User> --set database.password=<Passwort>` mit den aktuellen Werten mitgeben oder die DB mit `db.sh` neu aufsetzen.
