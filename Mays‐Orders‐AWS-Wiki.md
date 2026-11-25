![Mays-Orders-AWS RC4](https://raw.githubusercontent.com/maynowak/mays-order-aws/main/docs/assets/mays-orders-aws-rc4-hero.png)

# Willkommen bei Mays-Orders-AWS

> **Modular bauen. Sicher planen. Den gesamten Lebenszyklus nachvollziehen.**

Mays-Orders-AWS ist ein modulares, serverloses Bestellsystem für AWS. Das Repository enthält den Order-Service, wiederverwendbare Terraform-Module, einen Module Builder und einen Installer mit Sicherheitsprüfungen.

Diese Wiki bietet einen verständlichen Einstieg für Interessierte, API-Entwicklerinnen und -Entwickler sowie Cloud- und Betriebsteams. Die verlinkten Repository-Dokumente enthalten die technischen Details und Nachweise.

## Aktueller Stand

> **`v0.6.0-rc.1` ist ein Release Candidate, kein Produktionsrollout.** Es wurde kein Produktionsdeployment durchgeführt. Retention und produktive Privacy-Aktivierung sind nicht freigegeben.

F012 ergänzt `orderDescription` und ist in `main` integriert, aber noch nicht deployed. Mays-Orders-AWS und Mays-RIS sind getrennte Systeme; ein Release dieses Repositories aktualisiert RIS nicht automatisch.

## Was steckt im Projekt?

- **Order-Service:** API, Statusmodell, Speicherung und asynchrone Verarbeitung.
- **Terraform-Module:** Bausteine für die konfigurierbare AWS-Infrastruktur.
- **Module Builder:** erstellt aus ausgewählten Bausteinen ein eigenständiges Projekt.
- **Installer:** prüft Projektkontext, Plan, State und Artefakte rund um Terraform.

Die Architektur verwendet Cognito und JWT für die Benutzeranmeldung, API Gateway als HTTP-Einstieg, Lambda für die Geschäftslogik, DynamoDB für Orders und optional SQS mit Worker für asynchrone Verarbeitung.

## Schnell zum passenden Einstieg

- [Produkt und Rollen](https://github.com/maynowak/mays-order-aws/blob/main/docs/wiki/01-produkt-und-rollen.md)
- [Architektur](https://github.com/maynowak/mays-order-aws/blob/main/docs/wiki/02-architektur.md)
- [Orders und API](https://github.com/maynowak/mays-order-aws/blob/main/docs/wiki/03-orders-und-api.md)
- [Module Builder](https://github.com/maynowak/mays-order-aws/blob/main/docs/wiki/04-module-builder.md)
- [Installer und sichere Bedienung](https://github.com/maynowak/mays-order-aws/blob/main/docs/wiki/05-installer.md)
- [Sicherheit und Datenschutz](https://github.com/maynowak/mays-order-aws/blob/main/docs/wiki/06-sicherheit-und-datenschutz.md)
- [Betrieb und Release-Stand](https://github.com/maynowak/mays-order-aws/blob/main/docs/wiki/07-betrieb-und-release.md)
- [Entwicklungschronik](https://github.com/maynowak/mays-order-aws/blob/main/docs/wiki/09-entwicklungschronik.md)
- [Dokumentationsportal](https://github.com/maynowak/mays-order-aws/blob/main/docs/wiki/11-dokumentationsportal.md)
- [Häufige Fragen](https://github.com/maynowak/mays-order-aws/blob/main/docs/wiki/12-faq.md)

## Wichtige Hinweise

Ein erzeugtes Terraform-Projekt ist noch keine AWS-Bereitstellung. `deploy`/`apply` und `destroy` verändern echte AWS-Ressourcen und brauchen eine ausdrückliche Freigabe sowie die vorgesehenen Prüfungen. Ein bestandener lokaler Test ist außerdem kein Produktionsnachweis.

Für den verbindlichen aktuellen Stand siehe [Projektstatus](https://github.com/maynowak/mays-order-aws/blob/main/docs/PROJECT_STATUS.md), [Release Notes](https://github.com/maynowak/mays-order-aws/blob/main/docs/RELEASE_NOTES.md) und [Roadmap](https://github.com/maynowak/mays-order-aws/blob/main/docs/roadmap/ROADMAP.md).