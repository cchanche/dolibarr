# Dolibarr

- [Dolibarr](#dolibarr)
  - [Install / Upgrade](#install--upgrade)
    - [Using docker / docker-compose](#using-docker--docker-compose)
    - [On synology](#on-synology)
  - [Backup on Synology](#backup-on-synology)
  - [Configure the *Web Station* on Synology](#configure-the-web-station-on-synology)

## Install / Upgrade

> [!note]
> [Official docs](https://wiki.dolibarr.org/index.php/Installation_-_Upgrade)

### Using docker / docker-compose

Using Docker (here), simply change the desired tag inside the compose file.

User data are inside `./dollibarr_documents` and the database container.

When upgrading, the `./dollibarr_documents/install.lock` file has to be deleted (if present). If omitted, a warning page will block the upgrade saying exactly this.

For `etatscompta`, clone [cchanche/dolibarr-etatscompta](https://github.com/cchanche/dolibarr-etatscompta) inside `dolibarr_custom`, and create config file. For more info, read the repo's README file.

### On synology

TLDR : Followed the [**installation** procedure at from the wiki](https://wiki.dolibarr.org/index.php/Installation_-_Upgrade#With_Dolibarr_.28standard_.zip_package_or_from_git.2C_for_Windows.2C_OS_X.2C_Mac_OS.2C_Linux.2C_BSD.2C_....29) (scroll to section **or from git repository**)

1. SSH into NAS using the DSM login/password (no 2FA required). `ssh [NAS hostname] -l [DSM login]`
2. Make sure `git` is installed. (available as a community package from the *Package Center*)
3. Navigate to the configured home for the web server. (`volume2/web`)
4. Perform `git clone --depth 1 -b 22.0.4 http://github.com/Dolibarr/dolibarr.git dolibarr`
5. Create conf file at `dolibarr/htdocs/conf/conf.php` (contains DB credentials)
6. Create folder `mkdir -p dolibarr/documents`
7. Change ownership `sudo chmod -R 755 dolibarr` and `sudo chown -R http:users dolibarr`
8. Proceed to install Dolibarr at `https://[NAS hostname]/dolibarr/htdocs/`
9. Create empty file `documents/install.lock` and set correct ownership (as suggested by the web GUI once install is done)

> [!note]
> You are connected as a DSM user, which will probably no have read access to the `dolibarr` folder once the install is done.
>
> This causes git to act funny, especialy since DSM users do not have a `home` folder git can use to configure globals.

For `etatscompta` :

```bash
# Clone sources
cd /volume2/web/dolibarr/htdocs/custom && sudo git clone --depth 1 https://github.com/cchanche/dolibarr-etatscompta.git etatscompta

# Create config file with credentials
cd /volume2/web/dolibarr/htdocs/custom/etatscompta
cp include/conf.inc.php.example include/conf.inc.php
nano include/conf.inc.php

# Run chmod & chown again
cd /volume2/web
sudo chmod -R 755 dolibarr
sudo chown -R http:users dolibarr
```

> [!note]
> For upgrades :
>
> 1. review the installation steps
> 2. Checkout the Wiki on [performing upgrades using Git](https://wiki.dolibarr.org/index.php/Installation_-_Upgrade#For_installation_that_used_GIT)

## Backup on Synology

- Make a sql backup from the database
- Make a `/documents` backup
- Make a `/custom` backup

## Configure the *Web Station* on Synology

TODO
