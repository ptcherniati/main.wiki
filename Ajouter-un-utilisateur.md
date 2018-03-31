### ligne de commande

`createuser -P user` (with prompt)

`createuser -s -P user` (super user)

`createuser -e user`  (verbose)

### psql

Créez un utilisateur sans mot de passe :

`CREATE USER jonathan;`

Créez un utilisateur avec un mot de passe :

`CREATE USER davide WITH PASSWORD 'jw8s0F4';`
Créez un utilisateur avec un mot de passe qui est valide jusqu'à la fin 2004. Après une seconde dans 2005, le mot de passe n'est plus valide.

`CREATE USER miriam WITH PASSWORD 'jw8s0F4' VALID UNTIL '2005-01-01';`

Créez un compte où l'utilisateur peut créer des bases de données :

`CREATE USER manuel WITH PASSWORD 'jw8s0F4' CREATEDB;`