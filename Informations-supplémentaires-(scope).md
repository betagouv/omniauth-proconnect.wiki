# Informations supplémentaires (scope)

Le protocole OIDC définit le concept de `scope` qui, pour simplifier, permet de
demander plusieurs jeux d'informations sur votre utilisateur en les combinant
dans l'attribut scope avec des espaces : `scope="name email telephone
pointure_chaussure aime_coriandre_ou_pas etc"`.

Il existe des [scopes standards définis par la norme
OIDC](https://openid.net/specs/openid-connect-core-1_0.html#StandardClaims) et
[ProConnect fournit aussi des scopes
standards](https://partenaires.proconnect.gouv.fr/docs/fournisseur-service/scope-claims).

Donc si vous voulez obtenir plus que le simple email qu'on vous retourne par
défaut, par exemple le SIRET et le nom, vous pouvez configurer la stratégie pour
en lui passant une liste de scopes supportés par ProConnect (voir lien
précédent) :

```diff
Rails.application.config.middleware.use OmniAuth::Builder do
  provider(
    :proconnect,
    {
      # [...]
+      scope: "email given_name usual_name siret"
    }
  )
end
```
