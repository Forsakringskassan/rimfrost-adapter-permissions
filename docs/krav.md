# Krav — Permissions Adapter

## Bakgrund

Adaptern kapslar in anrop till permissions-tjänsten och exponerar dess `hasSidPermission`-endpoint
som ett typat Java-API för konsumenter inom Rimfrost.

---

## Funktionella krav

### PERM-FR-01 — Kontrollera SID-behörighet

- **PERM-FR-01.1** Adaptern ska returnera `true` om permissions-tjänsten svarar att användaren har SID-behörighet.
- **PERM-FR-01.2** Adaptern ska returnera `false` om permissions-tjänsten svarar att användaren saknar SID-behörighet.
- **PERM-FR-01.3** Om permissions-tjänsten svarar med HTTP 404 ska adaptern kasta ett `PermissionsException` med `ErrorType.NOT_FOUND`.
- **PERM-FR-01.4** Om permissions-tjänsten svarar med HTTP 400 ska adaptern kasta ett `PermissionsException` med `ErrorType.BAD_REQUEST`.
- **PERM-FR-01.5** Om permissions-tjänsten svarar med HTTP 503 ska adaptern kasta ett `PermissionsException` med `ErrorType.SERVICE_UNAVAILABLE`.
- **PERM-FR-01.6** Vid övriga HTTP-fel eller kommunikationsfel ska adaptern kasta ett `PermissionsException` med `ErrorType.UNEXPECTED_ERROR`.

### PERM-FR-02 — Identitet i anropet till permissions-tjänsten

- **PERM-FR-02.1** Adaptern ska skicka identiteten som `{"anvandare":{"typId":…,"varde":…}}` enligt `SidPermissionRequest` i rimfrost-service-permissions-openapi 1.0.0 (IDN-FR-04.3). Wire-formatet är brytande, så rimfrost-service-permissions med 1.0.0 ska vara driftsatt innan konsumenterna lyfter till den här adapterversionen.
- **PERM-FR-02.2** Adapterns publika API `hasSidPermission(String typId, String varde)` ska vara oförändrat, så att konsumenternas produktionskod bara behöver lyfta versionen (IDN-FR-04.3). Konsumenternas teststubbar som matchar på request-bodyn (t.ex. `$.idVarde`) måste uppdateras till `$.anvandare.varde`.
