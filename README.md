# 🏠 Projet-Immobiliere-AI

> Plateforme web de location et de vente immobilière enrichie par l'Intelligence Artificielle.

Une application complète qui réunit propriétaires et clients : publication et recherche d'annonces, gestion des comptes, locations, visites, transactions, maintenance et réclamations. Des modules d'IA interviennent à chaque étape : estimation du prix, détection d'annonces suspectes, classement personnalisé, diagnostic de maintenance et assistant documentaire (RAG).

![Accueil](docs/captures/FRONT-004-1-accueil-clair.png)

---

## ✨ Fonctionnalités

### Gestion des annonces
- CRUD complet des annonces (vente / location) avec filtres (ville, prix, type…)
- Upload de photos avec vérification du type de fichier
- Historique des modifications
- Site public + espace propriétaire (« Mes annonces », tableau de bord)
- Thème clair / sombre et interface responsive (mobile)

### Gestion des utilisateurs
- Inscription, connexion, profil, changement de mot de passe, photo, suppression de compte
- Rôles **client** et **propriétaire**
- Authentification **JWT en cookies httpOnly** avec protection **CSRF**
- Détection des connexions inhabituelles, avec un code envoyé par e-mail

### Location, visites et transactions
- Gestion des locations et des transactions
- Planification des visites (recherche de créneaux, prise en compte des absences, modèle ML)
- Dossiers de litige : analyse des pièces, organisation des preuves, traduction

### Maintenance et réclamations
- Déclaration de problèmes de maintenance avec photo
- Assistant de réclamations basé sur un LLM (Gemini ou Ollama en local)

---

## 🤖 Modules d'Intelligence Artificielle

| Module | Rôle | Technologies |
|---|---|---|
| **Estimation du prix** | Prédit le prix d'un bien à partir de ses caractéristiques | scikit-learn (Random Forest), pandas |
| **Détection d'anomalies** | Repère les annonces suspectes ou incohérentes | TF-IDF, IsolationForest, MiniLM + LoRA (optionnel) |
| **Fiabilité des annonces** | Évalue la fiabilité d'une annonce avec des seuils calibrés | sentence-transformers, PEFT/LoRA |
| **Classement des annonces** | Trie les annonces selon leur pertinence | LightGBM LambdaRank (repli chronologique) |
| **Génération de description** | Rédige automatiquement la description d'une annonce | Gemini |
| **Diagnostic de maintenance (RAG)** | Analyse une photo et propose un diagnostic avec une estimation des coûts | ChromaDB, sentence-transformers, Gemini / Ollama |
| **Assistant documentaire (RAG)** | Chat sur les documents, checklists, analyse de documents, génération de contrats | ChromaDB, PyMuPDF, pypdf, Tesseract OCR |
| **Sécurité des connexions** | Détecte les connexions anormales | scikit-learn |
| **Planification des visites** | Propose les meilleurs créneaux de visite | scikit-learn |

---

## 🏗️ Architecture

```
React + Vite (frontend/)  →  API REST JSON  →  Flask (backend/)  →  SQLite (dev) / MySQL (prod)
                                                    │
                                                    ├── Modèles ML (scikit-learn, LightGBM, LoRA)
                                                    ├── Base vectorielle (ChromaDB)
                                                    └── LLM (Gemini API / Ollama local)
```

- **Backend** : Flask 3 (pattern *Application Factory*), Blueprints, Flask-SQLAlchemy, Flask-Migrate (Alembic), Marshmallow 4, Flask-JWT-Extended
- **Frontend** : React 19, Vite, React Router, Axios
- **Tests** : pytest + pytest-cov (backend), Vitest + Testing Library (frontend)

### Structure du projet

```
Projet-Immobiliere-AI/
├── backend/
│   ├── app/
│   │   ├── routes/        # Blueprints Flask (annonces, auth, ia, rag, visites…)
│   │   ├── models/        # Modèles SQLAlchemy
│   │   ├── schemas/       # Validation Marshmallow
│   │   ├── services/      # Logique métier
│   │   ├── ia/            # Modules d'IA (prix, anomalies, RAG, litiges…)
│   │   └── commandes.py   # Commandes CLI Flask (entraînement, seed…)
│   ├── migrations/        # Migrations Alembic
│   ├── requirements.txt
│   ├── requirements-ia.txt
│   ├── .env.example
│   └── run.py
├── frontend/
│   ├── src/
│   └── package.json
├── docs/
│   ├── captures/          # Captures d'écran
│   └── sorties/           # Résultats des tests
└── demarrer.ps1           # Lance backend + frontend
```

---

## 🚀 Installation

### Prérequis
- Python 3.14
- Node.js 20+
- (Optionnel) [Ollama](https://ollama.com) pour un LLM local, Tesseract pour l'OCR
- (Optionnel) une clé API Gemini

### 1. Cloner le dépôt
```bash
git clone https://github.com/eyakhadhraoui/Projet-Immobiliere-AI.git
cd Projet-Immobiliere-AI
```

### 2. Backend
```powershell
cd backend
python -m venv venv
venv\Scripts\Activate.ps1          # Linux/macOS : source venv/bin/activate
pip install -r requirements.txt
pip install -r requirements-ia.txt # optionnel : modèles IA avancés (torch, LoRA, LightGBM)

copy .env.example .env             # puis remplir SECRET_KEY, JWT_SECRET_KEY, GEMINI_API_KEY…
flask --app run db upgrade
```

Pour générer les clés secrètes :
```bash
python -c "import secrets; print(secrets.token_hex(32))"
```

### 3. Frontend
```bash
cd frontend
npm install
```

### 4. Lancer l'application

**Option rapide (Windows)**, depuis la racine :
```powershell
.\demarrer.ps1            # démarre le backend (port 5000) et le frontend (port 5173)
.\demarrer.ps1 -Arreter   # arrête les deux serveurs
```

**Option manuelle :**
```bash
# Terminal 1
cd backend && python run.py
# Terminal 2
cd frontend && npm run dev
```

Ouvrir ensuite **http://localhost:5173**.

---

## 🧠 Commandes CLI (données et modèles)

À lancer depuis `backend/` avec le venv activé :

```bash
flask --app run seed-utilisateurs           # crée des comptes de démonstration
flask --app run seed-annonces               # génère des annonces de démonstration
flask --app run entrainer-prix              # entraîne le modèle d'estimation du prix
flask --app run entrainer-anomalies-annonces
flask --app run entrainer-connexions        # modèle de sécurité des connexions
flask --app run evaluer-fiabilite
flask --app run rapport-fiabilite
```

---

## 🔌 API REST (principaux endpoints)

| Préfixe | Description |
|---|---|
| `/api/auth` | Inscription, connexion, déconnexion |
| `/api/utilisateurs` | Profils utilisateurs |
| `/api/annonces` | CRUD des annonces |
| `/api/locations` | Locations |
| `/api/visites` | Planification des visites |
| `/api/transactions` | Transactions |
| `/api/maintenance` | Demandes de maintenance et diagnostic IA |
| `/api/reclamations` | Réclamations et assistant IA |
| `/api/dossiers-litige` | Dossiers de litige |
| `/api/ia` | Estimation du prix, anomalies, description automatique |
| `/api/ia/fiabilite` | Fiabilité des annonces |
| `/api/rag` | Chat documentaire, analyse et génération de contrats |

Les erreurs sont renvoyées en JSON (400 / 404 / 500).

---

## ✅ Tests

```bash
# Backend (depuis backend/)
pytest --cov=app

# Frontend (depuis frontend/)
npm test
```

Les sorties des tests sont archivées dans [`docs/sorties/`](docs/sorties).

---

## 🔒 Sécurité et données personnelles
- Aucune donnée sensible dans le code : tout passe par le fichier `.env` (jamais commité)
- Mots de passe hachés, jamais renvoyés ni journalisés
- Numéro de CIN toujours masqué dans les réponses de l'API
- Cookies JWT httpOnly avec protection CSRF
- Adresses IP pseudonymisées dans le module de sécurité

---

## 📸 Captures d'écran

| Tableau de bord (sombre) | Mes annonces (mobile) |
|---|---|
| ![](docs/captures/FRONT-004-3-tableau-de-bord-sombre.png) | ![](docs/captures/FRONT-004-5-mobile-mes-annonces-clair.png) |

| Connexion | Annonce avec photo |
|---|---|
| ![](docs/captures/USER-002-1-connexion-clair.png) | ![](docs/captures/CRUD-003-3-annonce-avec-photo.png) |

---

## 👩‍💻 Auteure

**Eya Khadhraoui** — [@eyakhadhraoui](https://github.com/eyakhadhraoui)

Projet réalisé dans le cadre d'un projet académique à ESPRIT.
