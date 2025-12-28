# 🚀 Guide de Déploiement - Smart Metre

## 📋 Prérequis

### 1. Installer Git
```bash
# Vérifier si Git est installé
git --version

# Si pas installé, télécharger depuis: https://git-scm.com/downloads
```

### 2. Configurer Git (première fois uniquement)
```bash
git config --global user.name "Votre Nom"
git config --global user.email "votre.email@example.com"
```

---

## 📁 Structure du Projet

Organisez vos fichiers ainsi :

```
smart-metre/
├── app.py                    # Backend Flask
├── index.html                # Interface web principale
├── detection_pertes.html     # Page détection anomalies
├── requirements.txt          # Dépendances Python
├── README.md                 # Documentation
└── .gitignore               # Fichiers à ignorer
```

---

## 🔧 Étape 1 : Préparer les fichiers

### Créer `requirements.txt`
```bash
echo "flask==3.0.0
flask-cors==4.0.0" > requirements.txt
```

### Créer `.gitignore`
```bash
echo "# Python
__pycache__/
*.py[cod]
*$py.class
*.so
.Python
env/
venv/
ENV/
*.egg-info/
dist/
build/

# Flask
instance/
.webassets-cache

# IDE
.vscode/
.idea/
*.swp
*.swo

# OS
.DS_Store
Thumbs.db

# Environment
.env" > .gitignore
```

### Créer un README.md complet
```bash
cat > README.md << 'EOF'
# ⚡ Smart Metre - Compteur Intelligent

Système de gestion et d'analyse de transformateurs électriques avec détection automatique des pertes anormales.

## 🎯 Fonctionnalités

- ✅ Calcul de puissance (monophasé/triphasé)
- ✅ Analyse de rendement transformateur
- ✅ Calcul d'énergie consommée
- ✅ Bilan réseau-solaire complet
- ✅ Détection intelligente de pertes anormales
- ✅ Alertes en temps réel
- ✅ Historique des analyses

## 🚀 Installation

### Prérequis
- Python 3.8+
- pip

### Installation des dépendances
```bash
pip install -r requirements.txt
```

## 💻 Utilisation

### Démarrer le serveur Flask
```bash
python app.py
```

Le serveur démarre sur `http://localhost:5000`

### Accéder aux interfaces
- **Interface principale** : http://localhost:5000
- **Détection de pertes** : Ouvrir `detection_pertes.html` dans le navigateur

## 📡 API Endpoints

### POST /api/puissance
Calcul de puissance électrique
```json
{
  "tension": 230,
  "courant": 10,
  "cos_phi": 0.85,
  "triphase": false
}
```

### POST /api/rendement
Rendement du transformateur
```json
{
  "tension_entree": 20000,
  "courant_entree": 10,
  "tension_sortie": 400,
  "courant_sortie": 480,
  "cos_phi": 0.85
}
```

### POST /api/energie
Calcul d'énergie
```json
{
  "tension": 230,
  "courant": 10,
  "duree_heures": 5,
  "cos_phi": 0.85
}
```

### POST /api/bilan
Bilan réseau-solaire
```json
{
  "reseau": {"tension": 400, "courant": 50},
  "solaire": {"tension": 380, "courant": 30},
  "cos_phi": 0.85,
  "triphase": true
}
```

## 🔍 Détection de Pertes Anormales

L'algorithme analyse :
- Pertes réelles vs théoriques
- Rendement du transformateur
- Température de fonctionnement
- Taux de charge
- Déséquilibres de puissance

### Niveaux d'alerte
- 🟢 **NORMAL** : Fonctionnement optimal
- 🟡 **ATTENTION** : Surveillance renforcée recommandée
- 🔴 **DANGER** : Action immédiate requise

## 🛠️ Technologies Utilisées

- **Backend** : Flask (Python)
- **Frontend** : HTML5, CSS3, JavaScript
- **Graphiques** : Chart.js
- **API** : REST JSON

## 📊 Captures d'écran

*(Ajoutez vos captures d'écran ici)*

## 👥 Auteur

Nisrine Moujane

## 📄 Licence

MIT License

## 🤝 Contribution

Les contributions sont les bienvenues ! N'hésitez pas à ouvrir une issue ou un pull request.
EOF
```

---

## 🔄 Étape 2 : Initialiser Git et Pousser vers GitHub

### Méthode Complète (Recommandée)

```bash
# 1. Initialiser le dépôt Git
git init

# 2. Ajouter tous les fichiers
git add .

# 3. Faire le premier commit
git commit -m "Initial commit - Smart Metre project"

# 4. Renommer la branche en main
git branch -M main

# 5. Ajouter le dépôt distant
git remote add origin https://github.com/nisrinemoujane18-wq/smart-metre.git

# 6. Pousser vers GitHub
git push -u origin main
```

### Si vous rencontrez l'erreur "repository already exists"

```bash
# Option 1 : Forcer le push (écrase l'historique distant)
git push -u origin main --force

# Option 2 : Pull d'abord, puis push
git pull origin main --allow-unrelated-histories
git push -u origin main
```

---

## 🔐 Authentification GitHub

### Si vous utilisez HTTPS :

```bash
# GitHub demande vos identifiants
Username: nisrinemoujane18-wq
Password: (utilisez un Personal Access Token, pas votre mot de passe)
```

### Créer un Personal Access Token (PAT)

1. Allez sur GitHub → Settings → Developer settings
2. Personal access tokens → Tokens (classic)
3. Generate new token
4. Cochez : `repo`, `workflow`
5. Copiez le token généré
6. Utilisez-le comme mot de passe lors du push

### Alternative : SSH (Recommandé)

```bash
# Générer une clé SSH
ssh-keygen -t ed25519 -C "votre.email@example.com"

# Afficher la clé publique
cat ~/.ssh/id_ed25519.pub

# Copier et ajouter sur GitHub → Settings → SSH keys

# Changer l'URL du remote en SSH
git remote set-url origin git@github.com:nisrinemoujane18-wq/smart-metre.git

# Pousser
git push -u origin main
```

---

## 📝 Commandes Git Utiles

### Ajouter des fichiers
```bash
# Ajouter un fichier spécifique
git add nom_fichier.py

# Ajouter tous les fichiers modifiés
git add .

# Voir le statut
git status
```

### Faire des commits
```bash
# Commit avec message
git commit -m "Description des changements"

# Commit de tous les fichiers modifiés
git commit -am "Message"
```

### Pousser les changements
```bash
# Push vers la branche main
git push origin main

# Push et définir upstream (première fois)
git push -u origin main
```

### Récupérer les changements
```bash
# Pull depuis GitHub
git pull origin main
```

### Voir l'historique
```bash
# Historique des commits
git log

# Historique condensé
git log --oneline
```

---

## 🌐 Déploiement en Production

### Option 1 : Heroku

```bash
# Installer Heroku CLI
# https://devcenter.heroku.com/articles/heroku-cli

# Se connecter
heroku login

# Créer l'app
heroku create smart-metre-app

# Créer Procfile
echo "web: python app.py" > Procfile

# Modifier app.py pour Heroku
# Remplacer : app.run(debug=True, host='0.0.0.0', port=5000)
# Par : app.run(debug=False, host='0.0.0.0', port=int(os.environ.get('PORT', 5000)))

# Ajouter en haut de app.py
import os

# Push vers Heroku
git push heroku main

# Ouvrir l'app
heroku open
```

### Option 2 : PythonAnywhere

1. Créer un compte sur https://www.pythonanywhere.com
2. Upload des fichiers
3. Configurer WSGI
4. Démarrer l'application

### Option 3 : Render.com

1. Connecter votre repo GitHub
2. Render détecte automatiquement Flask
3. Configurer les variables d'environnement
4. Déployer

---

## 🐛 Résolution de Problèmes

### Erreur : "fatal: remote origin already exists"
```bash
git remote remove origin
git remote add origin https://github.com/nisrinemoujane18-wq/smart-metre.git
```

### Erreur : "Permission denied (publickey)"
Utilisez HTTPS au lieu de SSH ou configurez votre clé SSH.

### Erreur : "Updates were rejected"
```bash
git pull origin main --allow-unrelated-histories
git push origin main
```

### Fichiers trop volumineux
```bash
# Voir les gros fichiers
git ls-files -s | sort -k5 -n

# Supprimer de l'historique
git filter-branch --force --index-filter \
  'git rm --cached --ignore-unmatch chemin/vers/fichier' \
  --prune-empty --tag-name-filter cat -- --all
```

---

## ✅ Checklist de Déploiement

- [ ] Git installé et configuré
- [ ] Tous les fichiers créés
- [ ] `.gitignore` configuré
- [ ] `requirements.txt` complet
- [ ] README.md détaillé
- [ ] Dépôt GitHub créé
- [ ] Git initialisé localement
- [ ] Premier commit effectué
- [ ] Remote ajouté
- [ ] Push réussi
- [ ] Vérification sur GitHub
- [ ] Tests de l'application

---

## 📞 Support

Pour toute question :
- Ouvrir une issue sur GitHub
- Email : nisrinemoujane18@example.com

---

**Bonne chance avec votre déploiement ! 🚀**
