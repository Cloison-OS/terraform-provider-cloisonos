# terraform-provider-cloisonos

Provider **Terraform/OpenTofu** de CloisonOS : gestion déclarative d'une appliance par son API.

- **Phase** : MVP Flex, jalon J4b ([ligne du MVP](https://github.com/Cloison-OS/docs/blob/main/docs/mvp-flex.md)).
- **Référentiel** : l'API est le référentiel parent ; le provider n'utilise que les routes du [référentiel des routes](https://github.com/Cloison-OS/docs/blob/main/docs/architecture/api-routes.md) ([ADR-0038](https://github.com/Cloison-OS/docs/blob/main/docs/decisions/ADR-0038-api-reference-contract-first.md)).
- **Authentification** : certificat client mTLS de 24 h d'un compte de service, émis par l'appliance ; jamais de session TOTP.
- **État** : les ressources sont identifiées par leur **UUID**, invariant ; le nom reste modifiable sans recréation.
- **Périmètre minimal du MVP** : source de données `cloisonos_status`, ressources `cloisonos_tunnel` (site à site et nomade) et `cloisonos_nomad_client`, import par UUID ; validation à blanc pour le `plan`, `If-Match` pour les écritures.
- **Technique** : Go, Terraform Plugin Framework, compatible Terraform et OpenTofu ; dépendances validées au cas par cas et vendorisées ([ADR-0013](https://github.com/Cloison-OS/docs/blob/main/docs/decisions/ADR-0013-api-language.md)).

## État

Dépôt initialisé ; pas encore de code.

## Licence

[BSD-2-Clause](LICENSE).
