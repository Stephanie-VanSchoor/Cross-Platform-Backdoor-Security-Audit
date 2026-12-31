from pathlib import Path
import zipfile, os

base = Path("/mnt/data/cross_platform_backdoor_audit")
scripts = base / "scripts"
readme = r'''# Cross-Platform Backdoor & Security Audit

## Présentation

Projet d'audit de sécurité destiné à rechercher des signes possibles de compromission, d'accès non autorisé et de mécanismes de persistance sur :

- Linux (Fedora)
- Windows
- macOS

L'objectif est d'inventorier les comptes, privilèges, services, accès distants, tâches planifiées, programmes au démarrage, connexions réseau et journaux de sécurité.

> **Important :** un élément inconnu n'est pas automatiquement une backdoor. Les résultats doivent être vérifiés dans leur contexte. Ce projet est un outil d'inventaire et d'aide à l'investigation, pas une garantie de détection.

---

## Objectifs de l'audit

L'audit couvre six axes :

1. **Comptes et privilèges** : comptes locaux, groupes administrateurs, permissions.
2. **Persistance et démarrage** : services, tâches planifiées, scripts et programmes lancés automatiquement.
3. **Accès distants** : SSH, RDP, VNC et autres services de contrôle distant.
4. **Services et processus** : processus actifs, services inconnus, exécutables.
5. **Journaux** : connexions, authentifications, élévations de privilèges et modifications de comptes.
6. **Intégrité et détection** : vérifications de fichiers système et recherche d'indices de logiciels malveillants.

---

## Structure du projet

```text
cross-platform-backdoor-audit/
├── README.md
└── scripts/
    ├── backdoor_audit_fedora.sh
    ├── backdoor_audit_windows.ps1
    └── backdoor_audit_macos.sh
```

## Scripts d'audit

Les trois scripts sont conçus pour réaliser un **inventaire en lecture seule**. Ils ne suppriment aucun fichier, ne désactivent aucun service et ne modifient pas les paramètres de sécurité.

| Fichier | Système | Contrôles principaux |
|---|---|---|
| `scripts/backdoor_audit_fedora.sh` | Fedora Linux | Comptes, groupe `wheel`, SSH, services, cron/anacron, sockets, processus et journaux |
| `scripts/backdoor_audit_windows.ps1` | Windows | Utilisateurs locaux, administrateurs, services, tâches planifiées, démarrage, ports en écoute, Defender et événements |
| `scripts/backdoor_audit_macos.sh` | macOS | Utilisateurs, groupe admin, connexion distante, LaunchAgents/Daemons, cron, sockets, processus et journaux |

### Exécution sur Fedora

Depuis la racine du dépôt :

```bash
chmod +x scripts/backdoor_audit_fedora.sh
./scripts/backdoor_audit_fedora.sh
```

Pour accéder à davantage d'informations système et de journaux :

```bash
sudo ./scripts/backdoor_audit_fedora.sh
```

Le rapport est enregistré dans un fichier texte horodaté dans le répertoire courant.

### Exécution sur Windows

Ouvrir PowerShell. Pour obtenir un inventaire plus complet, lancer PowerShell en tant qu'administrateur, puis :

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\scripts\backdoor_audit_windows.ps1
```

Le changement de stratégie ne s'applique qu'à la session PowerShell en cours.

### Exécution sur macOS

Depuis le répertoire du dépôt :

```bash
chmod +x scripts/backdoor_audit_macos.sh
./scripts/backdoor_audit_macos.sh
```

Certaines informations peuvent nécessiter des droits administrateur.

---

## Résultats préliminaires — Fedora

Les contrôles suivants ont été effectués manuellement sur une installation Fedora.

### 1. Comptes utilisateurs et privilèges

Commandes :

```bash
getent passwd | awk -F: '$3 >= 1000 && $3 < 60000 {print $1, $3, $6, $7}'
getent group wheel
```

Résultats observés :

- `vanschoor` : compte utilisateur principal.
- `labtech` : compte de laboratoire de l'utilisateur.
- Seul `vanschoor` apparaît dans le groupe `wheel`.

### 2. Sessions ouvertes

Commande :

```bash
who
```

Les sessions affichées étaient des sessions locales de l'utilisateur. Cette commande donne un instantané et ne permet pas, seule, d'exclure tout accès distant antérieur.

### 3. Connexions réseau

Commande :

```bash
ss -tunap
```

Les connexions TCP établies observées étaient attribuées à Firefox, avec des services réseau locaux et système.

**Analyse :** ces éléments sont compatibles avec une activité courante de navigation et du système. Une adresse IP ou une connexion isolée ne constitue pas une preuve d'intrusion.

### 4. Services actifs

Commande :

```bash
systemctl --type=service --state=running
```

Parmi les services observés figuraient notamment :

- `firewalld`
- `fail2ban`
- `auditd`
- `chronyd`
- `clamav-freshclam`
- `clamd@scan`
- `NetworkManager`
- `crond`

La présence de ces services est cohérente avec des fonctions système, réseau et de sécurité. Elle ne certifie pas à elle seule l'intégrité de la machine.

### 5. Serveur SSH

Commandes :

```bash
systemctl status sshd
sudo journalctl -u sshd --since "7 days ago" --no-pager
```

Résultats observés :

- `sshd` était inactif et désactivé.
- Aucun événement n'a été affiché dans le journal SSH sur la période consultée.

Cela concerne le service SSH et la période vérifiée ; d'autres moyens d'accès distant ne sont pas exclus par ce seul contrôle.

### 6. Cron et Anacron

Commande :

```bash
systemctl status crond
```

Résultats observés :

- `crond` était actif et activé au démarrage.
- Le processus `/usr/sbin/anacron -s` était lancé dans son groupe de contrôle.

Vérification du binaire :

```bash
rpm -q anacron
ls -l /usr/sbin/anacron
rpm -qf /usr/sbin/anacron
```

`rpm -q anacron` n'a pas trouvé de paquet portant exactement ce nom. En revanche, RPM a identifié le propriétaire du binaire :

```text
cronie-anacron-1.7.2-17.fc45.x86_64
```

**Analyse :** le nom du paquet installé est `cronie-anacron`, et non `anacron`. La différence de nom explique le résultat de la première commande.

Vérification de `/etc/cron.d/` :

```bash
sudo ls -la /etc/cron.d/
rpm -qf /etc/cron.d/0hourly
```

Fichier observé : `0hourly`, appartenant au paquet :

```text
cronie-1.7.2-17.fc45.x86_64
```

Contenu examiné :

```bash
# Run the hourly jobs
SHELL=/bin/bash
PATH=/sbin:/bin:/usr/sbin:/usr/bin
MAILTO=root
01 * * * * root run-parts /etc/cron.hourly
```

Cette entrée lance les scripts de `/etc/cron.hourly` à la première minute de chaque heure. Le fichier est attribué au paquet `cronie`.

### Bilan de l'audit Fedora à ce stade

- [x] Comptes utilisateurs examinés.
- [x] Groupe `wheel` examiné.
- [x] Sessions ouvertes observées.
- [x] Connexions réseau observées.
- [x] Services actifs examinés.
- [x] Service SSH vérifié.
- [x] Service Cron vérifié.
- [x] Binaire Anacron attribué à son paquet RPM.
- [x] Fichier `/etc/cron.d/0hourly` attribué à son paquet RPM.
- [ ] Répertoire `/etc/cron.hourly/` à examiner.
- [ ] Répertoire `/etc/cron.daily/` à examiner.
- [ ] Tâches planifiées de chaque utilisateur à examiner.
- [ ] Services et mécanismes de persistance à approfondir.

**Conclusion provisoire :** les éléments Cron et Anacron examinés ont une origine identifiée par RPM. Aucun indice de backdoor n'a été établi dans les contrôles décrits ici. L'audit global reste incomplet.

---

## Feuille de route

- [x] Premiers contrôles des comptes Fedora.
- [x] Vérification du groupe administrateur.
- [x] Vérification des sessions.
- [x] Vérification initiale des connexions réseau.
- [x] Examen des services actifs.
- [x] Vérification du serveur SSH.
- [x] Analyse initiale de Cron et Anacron.
- [ ] Terminer l'audit des tâches planifiées Fedora.
- [ ] Approfondir les services, démarrages automatiques et journaux Fedora.
- [ ] Exécuter et examiner l'inventaire Windows.
- [ ] Exécuter et examiner l'inventaire macOS.
- [ ] Rédiger le rapport final et les recommandations.

---

## Méthodologie et précautions

- Privilégier les commandes et scripts en lecture seule.
- Identifier le paquet propriétaire des fichiers système lorsque c'est possible.
- Vérifier l'origine et la fonction des services, tâches et exécutables inconnus.
- Ne pas supprimer un fichier ou désactiver un service uniquement parce que son nom est inconnu.
- Conserver les rapports et noter la date de chaque contrôle.
- Masquer les noms d'utilisateur, noms d'hôte, adresses IP, chemins privés et autres informations sensibles avant publication.

## Limites

Ces scripts ne sont pas des outils forensiques exhaustifs et ne garantissent pas la détection de toutes les portes dérobées. Ils peuvent ne pas identifier certains malwares, implants noyau, compromissions de micrologiciel ou mécanismes sophistiqués de persistance. Les résultats nécessitent une analyse humaine et peuvent inclure des éléments légitimes.

## Licence

À définir.
'''
(base / "README.md").write_text(readme, encoding="utf-8")
# Remove the separate README add-on so the combined project has one canonical README.
add_on = base / "README_AJOUT.md"
if add_on.exists():
    add_on.unlink()

zip_path = Path("/mnt/data/cross_platform_backdoor_audit_complete.zip")
with zipfile.ZipFile(zip_path, "w", zipfile.ZIP_DEFLATED) as z:
    z.write(base / "README.md", "cross-platform-backdoor-audit/README.md")
    for p in sorted(scripts.glob("*")):
        z.write(p, f"cross-platform-backdoor-audit/scripts/{p.name}")
    notice = base / "NOTICE.txt"
    if notice.exists():
        z.write(notice, "cross-platform-backdoor-audit/NOTICE.txt")

print("README unique créé :", base / "README.md")
print("Archive complète créée :", zip_path)
