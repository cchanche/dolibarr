# Dolibarr

## Install / Upgrade

> [!note]
> [Official docs](https://wiki.dolibarr.org/index.php/Installation_-_Upgrade)

### Using docker / docker-compose

Using Docker (here), simply change the desired tag inside the compose file.

User data are inside `./dollibarr_documents` and the database container.

When upgrading, the `./dollibarr_documents/install.lock` file has to be deleted (if present). If omitted, a warning page will block the upgrade saying exactly this.

### On synology

TODO

## Backup on Synology

- Make a sql backup from the database
- Make a `/documents` backup
- Make a `/custom` backup

## Install etats compta

This extension is not exactly a module, and needs to be converted to one in order to be detected by Dolibarr.

The original files are in [the official GitLab](https://gitlab.com/BenoitCier/consultation-dolibarr-comptabilite), later adapted into a module by *Mathieu Brulaire* ([source](https://github.com/MathieuB19/etatscompta))

> [!note]
> For (some) support, you may want to checkout [the original forum post](https://www.dolibarr.fr/forum/t/consultation-comptabilite-bilan-compte-de-resultat-ecriture-de-cloture-et-a-nouveaux/31762)

1. Download module refactor from [the archive in github](https://github.com/MathieuB19/etatscompta)
2. Copy/Paste the contents into `dolibarr_custom/etatscompta/`

For support about module development, checkout [the official docs](https://wiki.dolibarr.org/index.php/Module_development)
