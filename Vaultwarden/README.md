# TP — Déploiement natif de Vaultwarden sur Proxmox

**Formation :** Administrateur DevOps — environnement de formation  
**Date :** 17 décembre 2026  
**Organisation :** DevOps-Lab  
**Périmètre :** environnement pédagogique interne

## 1. Objectif

Déployer un gestionnaire centralisé de mots de passe accessible depuis un navigateur, permettant aux membres de l'équipe de disposer de coffres individuels et de partager des identifiants par collection et par rôle.

Les choix de ce TP sont volontairement simples : installation native, sans conteneurisation, SQLite, service systemd, reverse proxy Nginx et certificat autosigné. Aucun serveur SMTP ni 2FA n'a été configuré dans le cadre du TP. Ne pas utiliser cette configuration telle quelle en production ni y stocker de secrets réels.

## 2. Architecture

```mermaid
flowchart TD
    U["Utilisateurs (navigateur web)"] -->|"HTTPS :443"| N
    subgraph P["Proxmox — VM Debian 13 Trixie"]
        N["Nginx — terminaison TLS"] -->|"HTTP 127.0.0.1:8000"| V["Vaultwarden 1.37.5 — systemd"]
        V --> D[("SQLite — données persistantes")]
    end
```

| Composant | Configuration |
| --- | --- |
| Hyperviseur | Proxmox VE |
| Système invité | Debian 13 Trixie, amd64 |
| Nom d'hôte | vaultwarden |
| Compte système | vaultadmin (élévation via su -) |
| Interface | ens18 |
| IPv4 initiale (DHCP) | 192.0.2.68/24 |
| IPv4 finale (statique) | 192.0.2.99/24 |
| Passerelle | 192.0.2.1 |
| Vaultwarden | 1.37.5 (paquet 1.37.5-2~trixie) |
| Backend | 127.0.0.1:8000 |
| Reverse proxy | Nginx, TCP/443, redirection TCP/80 |
| Base de données | SQLite (configuration par défaut) |

Le dimensionnement proposé était 2 vCPU, 2 Go de RAM et 20 Go de disque ; les paramètres effectivement alloués dans Proxmox n'ont pas été relevés. Le service Vaultwarden consommait environ 7,1 Mo de mémoire au premier démarrage, hors autres processus.

> Version publique anonymisée : les adresses du réseau réel ont été remplacées par des adresses de documentation (192.0.2.0/24, RFC 5737), non destinées à être routées en production. Adapter les adresses, la passerelle, les DNS et le nom de l'organisation à votre propre laboratoire avant d'exécuter les commandes. Aucun mot de passe, jeton, clé privée ou adresse personnelle n'est inclus.

## 3. Préparation du système

Depuis un poste du réseau :

```bash
ssh vaultadmin@192.0.2.68
su -
```

Les connexions directes en root par mot de passe étaient refusées. La connexion avec le compte standard suivie de `su -` a fonctionné, sans modifier la politique SSH.

```bash
apt update && apt upgrade -y
apt install -y sudo curl wget ca-certificates gnupg nginx sqlite3 openssl qemu-guest-agent
```

Les commandes suivantes permettent de vérifier le réseau avant intervention :

```bash
ip -br a
ip route
cat /etc/resolv.conf
cat /etc/network/interfaces
ping -c 3 192.0.2.1
ping -c 3 1.1.1.1
getent ahostsv4 github.com
getent ahostsv4 deb.debian.org
```

Résultat initial : passerelle accessible, accès Internet sans perte de paquets, résolution DNS fonctionnelle.

## 4. Configuration réseau statique

L'adresse 192.0.2.99/24 a été choisie pour la VM. Dans tout autre environnement, vérifier que l'adresse est libre et réservée hors du pool DHCP.

Sauvegarder la configuration :

```bash
cp /etc/network/interfaces /etc/network/interfaces.bak
cp /etc/resolv.conf /root/resolv.conf.bak
```

Fichier `/etc/network/interfaces` :

```ini
source /etc/network/interfaces.d/*

auto lo
iface lo inet loopback

auto ens18
iface ens18 inet static
    address 192.0.2.99/24
    gateway 192.0.2.1
```

Appliquer depuis la console Proxmox, car la session SSH est interrompue :

```bash
systemctl restart networking
```

Se reconnecter sur la nouvelle adresse :

```bash
ssh vaultadmin@192.0.2.99
```

### Incident : résolution DNS perdue

Après le changement d'adresse, la passerelle et Internet répondaient, mais `getent ahostsv4 github.com` ne renvoyait plus rien. Le fichier `/etc/resolv.conf` avait été régénéré par dhcpcd sans serveurs DNS.

Correction : renseigner les DNS internes autorisés dans `/etc/resolv.conf.head`, en reprenant les valeurs du fichier sauvegardé (non reproduites ici).

```bash
grep -E '^(domain|search|nameserver)[[:space:]]' /root/resolv.conf.bak > /etc/resolv.conf.head
cat /etc/resolv.conf.head > /etc/resolv.conf
getent ahostsv4 github.com
getent ahostsv4 deb.debian.org
apt update
```

La résolution DNS a été rétablie. Le mécanisme `.head` évite que dhcpcd perde ces paramètres lors d'une régénération du fichier.

## 5. Installation native de Vaultwarden

Le projet communautaire [dionysius/vaultwarden-deb](https://github.com/dionysius/vaultwarden-deb) fournit des paquets Debian incluant le service systemd et l'interface web via les dépendances. Ces paquets sont tiers ; ils ne sont pas maintenus par le projet Vaultwarden. En production, évaluer leur provenance, leur maintenance et leur calendrier de mises à jour.

Télécharger et inspecter le script de configuration du dépôt :

```bash
curl -fsSL https://apt.crunchy.run/vaultwarden/install.sh -o /tmp/vaultwarden-install.sh
less /tmp/vaultwarden-install.sh
bash /tmp/vaultwarden-install.sh
apt update
apt install -y vaultwarden
```

### Incident : signature OpenPGP dans le futur

APT a refusé le dépôt avec le message :

```text
Signature ... was created after the --not-after date.
```

L'horloge de la VM était incorrecte, problème déjà rencontré dans le laboratoire. Vérification avec `date` et `timedatectl`.

Pour ce TP, désactivation de la synchronisation automatique et réglage manuel à la date et à l'heure réelles du poste :

```bash
timedatectl set-ntp false
timedatectl set-timezone Europe/Paris
# Exemple : remplacer l'horodatage par la date et l'heure réelles.
timedatectl set-time "AAAA-MM-JJ HH:MM:SS"
timedatectl
apt update
apt install -y vaultwarden
```

L'installation a ensuite réussi. Aucune désactivation du contrôle de signature APT n'a été nécessaire. Dans un environnement pérenne, corriger la source NTP plutôt que maintenir l'heure manuellement.

```bash
systemctl enable --now vaultwarden
systemctl status vaultwarden --no-pager
ss -lntp | grep vaultwarden
```

Résultat : service démarré, écoute sur 127.0.0.1:8000.

## 6. Configuration du service

Fichier `/etc/vaultwarden/vaultwarden.env`. Conserver les paramètres fournis par le paquet, et ajouter ou modifier uniquement les variables suivantes, sans doublons :

```ini
DOMAIN=https://192.0.2.99
ROCKET_ADDRESS=127.0.0.1
ROCKET_PORT=8000
SIGNUPS_ALLOWED=true
WEB_VAULT_ENABLED=true
```

```bash
systemctl restart vaultwarden
systemctl is-active vaultwarden
curl -I http://127.0.0.1:8000
```

### Incident : fichier d'environnement illisible

Après un copier-coller accidentel, la sortie de `systemctl status` avait été introduite à plusieurs reprises dans le fichier d'environnement. Vaultwarden terminait avec `status=255/EXCEPTION`.

Diagnostic :

```bash
journalctl -u vaultwarden -n 60 --no-pager -l
grep -n 'Invocation:' /etc/vaultwarden/vaultwarden.env
```

Message déterminant : `Failed parsing environment file`, suivi d'une ligne `Invocation:` qui n'est pas une variable d'environnement.

Restauration à partir du paquet exact installé, sans réinstallation ni modification des données :

```bash
cp -a /etc/vaultwarden/vaultwarden.env /etc/vaultwarden/vaultwarden.env.bak
mkdir -p /tmp/vaultwarden-recovery
cd /tmp/vaultwarden-recovery
apt download "vaultwarden=$(dpkg-query -W -f='${Version}' vaultwarden)"
dpkg-deb -x vaultwarden_*.deb extracted
find extracted -type f -iname '*env*'
```

Le modèle se trouvait dans `extracted/usr/share/vaultwarden/vaultwarden.env`. Restaurer seulement après avoir vérifié son existence :

```bash
cat extracted/usr/share/vaultwarden/vaultwarden.env > /etc/vaultwarden/vaultwarden.env
cat >> /etc/vaultwarden/vaultwarden.env <<'EOF'

# Configuration TP DevOps
DOMAIN=https://192.0.2.99
ROCKET_ADDRESS=127.0.0.1
ROCKET_PORT=8000
SIGNUPS_ALLOWED=true
WEB_VAULT_ENABLED=true
EOF
systemctl reset-failed vaultwarden
systemctl restart vaultwarden
systemctl is-active vaultwarden
```

Résultat observé : `active`, puis réponse `HTTP/1.1 200 OK` du serveur Rocket sur le port 8000.

## 7. Mise en place de HTTPS et de Nginx

Le coffre web a besoin d'un contexte sécurisé pour ses fonctions cryptographiques. En TP, un certificat autosigné avec SAN pour l'adresse IP est utilisé. Il ne bénéficie pas de la confiance d'une autorité de certification publique.

```bash
mkdir -p /etc/nginx/ssl
openssl req -x509 -nodes -days 365 \
    -newkey rsa:2048 \
    -keyout /etc/nginx/ssl/vaultwarden.key \
    -out /etc/nginx/ssl/vaultwarden.crt \
    -subj "/CN=192.0.2.99" \
    -addext "subjectAltName=IP:192.0.2.99"
chmod 600 /etc/nginx/ssl/vaultwarden.key
```

Fichier `/etc/nginx/sites-available/vaultwarden` :

```nginx
map $http_upgrade $vaultwarden_connection {
    default upgrade;
    '' close;
}

server {
    listen 80;
    server_name 192.0.2.99;
    return 301 https://192.0.2.99$request_uri;
}

server {
    listen 443 ssl;
    server_name 192.0.2.99;

    ssl_certificate /etc/nginx/ssl/vaultwarden.crt;
    ssl_certificate_key /etc/nginx/ssl/vaultwarden.key;

    client_max_body_size 128M;

    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_http_version 1.1;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection $vaultwarden_connection;
        proxy_read_timeout 3600s;
    }
}
```

Activer le VirtualHost :

```bash
ln -s /etc/nginx/sites-available/vaultwarden /etc/nginx/sites-enabled/vaultwarden
rm -f /etc/nginx/sites-enabled/default
nginx -t && systemctl reload nginx
curl -kI https://192.0.2.99
```

Résultat observé : `HTTP/1.1 200 OK`, en-tête `Server: nginx`, en-têtes de sécurité transmis par Vaultwarden. Le paramètre curl `-k` a servi uniquement au diagnostic du certificat autosigné du TP. Il ne valide pas la chaîne de confiance.

L'interface web s'est ouverte sur le poste Arch Linux et le premier compte a pu se connecter. Le certificat était signalé comme non approuvé dans le navigateur, conformément au choix de laboratoire.

## 8. Organisation et gestion des identifiants

Organisation créée : **DevOps-Lab**.

Objectif : distinguer le compte d'administration de l'organisation des comptes personnels. Le rôle Owner permet de gérer les membres et les collections. Il ne doit pas être confondu avec l'interface globale `/admin` du serveur.

Procédure :
1. Créer un compte administrateur dédié (adresse de test).
2. Depuis le propriétaire initial, ouvrir la console d'administration de l'organisation, puis **Membres** > **Inviter un membre**.
3. Attribuer le rôle Propriétaire (Owner) au compte administrateur.
4. Confirmer l'adhésion, vérifier ses droits en se connectant à ce compte, puis seulement ajuster les droits du propriétaire initial.
5. Pour partager un identifiant, sélectionner l'organisation comme propriétaire de l'élément et la collection adéquate.

L'organisation et le compte initial ont été constatés sur les captures du TP. La finalisation de la configuration de l'Owner a été indiquée comme terminée par l'utilisateur ; la liste finale des membres n'a pas été fournie.

Collections proposées : Proxmox, GitLab, GitLab Runners, Linux, Windows Server, Réseau, Ansible, Docker et Comptes de service.

Exemple de matrice de recette (à tester, non constatée lors du TP) :

| Rôle de test | Proxmox | GitLab | Linux |
| --- | --- | --- | --- |
| Owner | Gestion | Gestion | Gestion |
| Membre A | Lecture | Lecture/écriture | Aucun accès |
| Membre B | Aucun accès | Lecture | Lecture/écriture |

Ne jamais publier de mots de passe de démonstration réutilisés ailleurs, de jetons GitLab ou de clés privées dans Git.

## 9. Recette et résultats

| Contrôle | Résultat |
| --- | --- |
| Connexion SSH via l'utilisateur standard | OK |
| IP statique et routage | OK |
| Ping Internet et résolution DNS | OK après correction |
| Vérification des signatures APT | OK après correction de l'horloge |
| Démarrage Vaultwarden systemd | OK — active |
| Backend Rocket (127.0.0.1:8000) | OK — HTTP 200 |
| Reverse proxy Nginx (HTTPS) | OK — HTTP 200 |
| Accès au coffre web et connexion | OK |
| Création de l'organisation | OK |
| Compte Owner dédié | Finalisation déclarée par l'utilisateur |
| Validation des restrictions par collection | Non documentée |
| Sauvegarde/restauration applicative | Non testée |

## 10. Conclusion et perspectives

Vaultwarden a été déployé nativement dans une VM Debian 13 sur Proxmox, avec un service systemd, un backend Rocket accessible localement et Nginx comme reverse proxy. L'accès au coffre et la création de l'organisation ont été validés. Ce TP illustre également la résolution d'incidents réseau, de synchronisation horaire et de parsing de configuration.

Pour une mise en production : certificat approuvé, gestion de l'heure fiable, inscription sur invitation, MFA, restrictions réseau, sauvegardes cohérentes et chiffrées, restauration testée, mises à jour suivies et recette des droits d'accès. Ces mesures n'ont pas été réalisées ou validées ici.

## 11. Références

- [Vaultwarden — projet upstream](https://github.com/dani-garcia/vaultwarden)
- [Wiki Vaultwarden](https://github.com/dani-garcia/vaultwarden/wiki)
- [Paquets Debian communautaires et configuration](https://github.com/dionysius/vaultwarden-deb)
- [Exemples de reverse proxy](https://github.com/dani-garcia/vaultwarden/wiki/Proxy-examples)
- [Modèle de configuration officiel](https://github.com/dani-garcia/vaultwarden/blob/main/.env.template)
- [Gestion des membres Bitwarden](https://bitwarden.com/help/managing-users/)

