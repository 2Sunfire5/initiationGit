# TP Git & GitLab – BTS CIEL  
Découverte de Git, branches, commits et Merge Requests

Ce TP a pour objectif de vous faire pratiquer les bases essentielles de Git et GitLab utilisées en entreprise.

Objectifs :
- Cloner un dépôt GitLab  
- Créer une clé SSH si nécessaire  
- Modifier un fichier et faire un commit  
- Créer une branche  
- Faire une Merge Request (MR)

Durée estimée : 30 minutes à 1 heure

---

## 1) Préparation : cloner le dépôt

Dans un terminal :

```bash
git clone <URL_SSH_DU_DEPOT>
cd <nom_du_dossier_clone>
```

Si vous voyez une erreur :

```text
Permission denied (publickey)
```

C’est normal : il faut créer votre clé SSH (voir plus bas).

---

## 2) Générer une clé SSH (si vous n’en avez pas)

GitLab utilise une clé SSH pour vous authentifier sans mot de passe.

### 2.1 Vérifier si vous avez déjà une clé

Windows / Linux / macOS :

```bash
ls ~/.ssh
```

Vous avez déjà une clé si vous voyez au moins un de ces fichiers :

- `id_ed25519.pub`  
- ou `id_rsa.pub`

Si oui, passez directement à l’étape « Ajouter la clé dans GitLab ».

---

### 2.2 Générer une nouvelle clé SSH

#### Windows (PowerShell)

```powershell
ssh-keygen -t ed25519 -C "votre.email@exemple.com"
```

#### Linux / macOS

```bash
ssh-keygen -t ed25519 -C "votre.email@exemple.com"
```

- Validez avec Entrée pour tous les choix proposés.  
- Laissez la passphrase vide (pour éviter qu’on vous la demande à chaque fois).

Votre clé se trouve dans :

```text
~/.ssh/id_ed25519
~/.ssh/id_ed25519.pub
```

---

### 2.3 Ajouter la clé publique dans GitLab

Afficher votre clé :

#### Windows

```powershell
cat $env:USERPROFILE\.ssh\id_ed25519.pub
```

#### Linux / macOS

```bash
cat ~/.ssh/id_ed25519.pub
```

Copiez tout ce qui s’affiche (une seule ligne).

Ensuite, sur GitLab :

- Menu (en haut à droite) → Preferences  
- SSH Keys → Add SSH Key  
- Collez la clé et validez.

---

### 2.4 Vérifier que GitLab vous reconnaît

```bash
ssh -T git@gitlab.com
```

Vous devez voir un message du type :

```text
Welcome to GitLab, @votre_nom !
```

---

## 3) Modifier le fichier de l’exercice

Ouvrir le fichier :

```text
exo_etudiants/etudiants.txt
```

Y ajouter une ligne :

```text
- NOM Prénom (branche: prenom_nom)
```

Exemple :

```text
- DUPONT Alice (branche: alice_dupont)
```

---

## 4) Créer votre branche

```bash
git checkout -b prenom_nom
```

Exemples :

```bash
git checkout -b alice_dupont
git checkout -b lucas_martin
```

---

## 5) Commiter votre modification

```bash
git add exo_etudiants/etudiants.txt
git commit -m "Ajout de NOM Prénom à la liste"
```

---

## 6) Pousser votre branche vers GitLab

```bash
git push origin prenom_nom
```

---

## 7) Créer une Merge Request (MR)

Sur GitLab :

1. Aller dans « Repository » → « Branches »  
2. Trouver votre branche `prenom_nom`  
3. Cliquer sur « Create merge request »

Remplir :

- Titre : `Ajout de NOM Prénom à la liste`  
- Description : `Modification du fichier exo_etudiants/etudiants.txt.`

Le professeur validera ou demandera une correction si nécessaire.

---

## 8) Problèmes courants et solutions

### Erreur : `Permission denied (publickey)`

Votre clé SSH n’est pas installée dans GitLab ou vous utilisez la mauvaise clé.

- Vérifiez la présence de `id_ed25519.pub` dans `~/.ssh`
- Vérifiez que son contenu est bien ajouté dans GitLab (SSH Keys)

---

### Erreur : `fatal: not a git repository`

Vous n’êtes pas dans le dossier cloné.

```bash
cd <nom_du_dossier_clone>
```

---

### `git push` demande un mot de passe GitLab

Vous utilisez l’URL HTTPS au lieu de l’URL SSH.

- Vérifiez l’URL du dépôt :

```bash
git remote -v
```

- Si nécessaire, remplacez-la par l’URL SSH :

```bash
git remote set-url origin git@gitlab.com:groupe/projet.git
```

---

## 9) Fin du TP

Compétences travaillées :

- Versionner un fichier avec Git  
- Travailler dans une branche  
- Envoyer une modification vers un serveur GitLab  
- Créer une Merge Request  
- Utiliser SSH pour Git

Ces notions sont utilisées en entreprise dans tous les projets collaboratifs.
