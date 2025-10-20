# 📖 Guide de Publication sur GitHub

## 🚀 Étapes pour Publier votre Rapport sur GitHub

### 1. Créer un Dépôt GitHub

1. Allez sur [GitHub](https://github.com)
2. Cliquez sur le bouton **"+"** en haut à droite → **"New repository"**
3. Remplissez les informations :
   - **Repository name** : `mission-red-eclipse`
   - **Description** : `Rapport de test d'intrusion - Mission Red Eclipse`
   - **Visibilité** : Choisissez **Private** (recommandé) ou **Public**
   - **Ne cochez PAS** "Initialize this repository with a README"
4. Cliquez sur **"Create repository"**

### 2. Pousser votre Code vers GitHub

Sur votre machine locale (Kali Linux), exécutez les commandes suivantes :

```bash
cd ~/github_rapport

# Ajouter l'URL de votre dépôt GitHub
git remote add origin https://github.com/VOTRE_USERNAME/mission-red-eclipse.git

# Pousser votre code
git branch -M main
git push -u origin main
```

**Note** : Remplacez `VOTRE_USERNAME` par votre nom d'utilisateur GitHub.

### 3. Authentification GitHub

GitHub vous demandera de vous authentifier. Vous avez deux options :

#### Option A : Personal Access Token (Recommandé)

1. Allez dans **Settings** → **Developer settings** → **Personal access tokens** → **Tokens (classic)**
2. Cliquez sur **"Generate new token (classic)"**
3. Donnez un nom au token : `Mission Red Eclipse`
4. Cochez les permissions : `repo` (Full control of private repositories)
5. Cliquez sur **"Generate token"**
6. **Copiez le token** (vous ne pourrez plus le voir après)
7. Utilisez ce token comme mot de passe lors du `git push`

#### Option B : SSH Key

```bash
# Générer une clé SSH
ssh-keygen -t ed25519 -C "votre_email@example.com"

# Copier la clé publique
cat ~/.ssh/id_ed25519.pub

# Ajouter la clé sur GitHub :
# Settings → SSH and GPG keys → New SSH key
```

Puis modifiez l'URL du remote :

```bash
git remote set-url origin git@github.com:VOTRE_USERNAME/mission-red-eclipse.git
git push -u origin main
```

### 4. Vérifier la Publication

1. Allez sur `https://github.com/VOTRE_USERNAME/mission-red-eclipse`
2. Vous devriez voir votre README.md affiché automatiquement
3. Toutes les images devraient s'afficher correctement

---

## 📁 Structure du Dépôt

```
mission-red-eclipse/
├── README.md                    # Rapport principal avec résumé des 4 étapes
├── GUIDE_GITHUB.md              # Ce guide
├── .gitignore                   # Fichiers à ignorer
└── images/
    ├── etape1/                  # 10 captures d'écran
    ├── etape2/                  # 7 captures d'écran
    ├── etape3/                  # 8 captures d'écran
    └── etape4/                  # 6 captures d'écran
```

---

## 🎨 Personnalisation

### Ajouter un Badge

Ajoutez ce badge en haut de votre README.md :

```markdown
![Status](https://img.shields.io/badge/Status-Completed-success)
![Lab](https://img.shields.io/badge/Lab-Red%20Eclipse-red)
```

### Ajouter une Table des Matières Cliquable

GitHub génère automatiquement des ancres pour les titres. Utilisez :

```markdown
- [Étape 1](#-étape-1--reconnaissance-active)
- [Étape 2](#-étape-2--identification-des-vulnérabilités)
```

---

## 🔒 Sécurité et Confidentialité

### ⚠️ Important

- **Ne publiez JAMAIS** de vraies adresses IP publiques
- **Ne publiez JAMAIS** de vrais mots de passe ou credentials
- **Ne publiez JAMAIS** d'informations sensibles sur des systèmes réels
- Ce laboratoire est **pédagogique** et utilise un environnement isolé

### Si vous devez rendre le dépôt privé

```bash
# Sur GitHub :
Settings → Danger Zone → Change repository visibility → Make private
```

---

## 📤 Partager votre Rapport

### Option 1 : Lien GitHub (Dépôt Public)

Partagez simplement l'URL :
```
https://github.com/VOTRE_USERNAME/mission-red-eclipse
```

### Option 2 : Inviter des Collaborateurs (Dépôt Privé)

1. Allez dans **Settings** → **Collaborators**
2. Cliquez sur **"Add people"**
3. Entrez le nom d'utilisateur GitHub de votre professeur
4. Cliquez sur **"Add [username] to this repository"**

### Option 3 : Exporter en PDF

Si vous devez soumettre un PDF :

```bash
# Sur Kali Linux
cd ~/github_rapport
manus-md-to-pdf README.md Mission_Red_Eclipse_Rapport_Final.pdf
```

---

## 🆘 Dépannage

### Erreur : "Permission denied (publickey)"

**Solution** : Utilisez HTTPS au lieu de SSH ou configurez votre clé SSH correctement.

```bash
git remote set-url origin https://github.com/VOTRE_USERNAME/mission-red-eclipse.git
```

### Erreur : "Updates were rejected"

**Solution** : Forcez le push (seulement si c'est votre premier push) :

```bash
git push -u origin main --force
```

### Les images ne s'affichent pas

**Vérifiez** :
1. Les chemins d'images dans le README.md : `images/etape1/etape1-000.png`
2. Que les images ont bien été poussées : `git ls-files | grep images`

---

## 📚 Ressources

- [Documentation GitHub](https://docs.github.com/)
- [Markdown Guide](https://www.markdownguide.org/)
- [Git Cheat Sheet](https://education.github.com/git-cheat-sheet-education.pdf)

---

**Bonne chance pour votre publication ! 🚀**

