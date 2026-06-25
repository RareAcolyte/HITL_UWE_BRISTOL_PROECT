# 🛡️ HITL Penetration Testing Framework

**Use of AI and Novel Technology for Red Agent Penetration Testing**

Un framework de recherche combinant **Intelligence Artificielle** et **supervision humaine** pour automatiser partiellement les tests d'intrusion, tout en garantissant le contrôle et la pertinence des actions.

[![University](https://img.shields.io/badge/University-UWE%20Bristol-red)](https://www.uwe.ac.uk/)
[![License](https://img.shields.io/badge/License-Academic%20Use%20Only-blue)](LICENSE)
[![Python](https://img.shields.io/badge/Backend-Node.js%20%2B%20REST%20API-green)](https://nodejs.org/)
[![React](https://img.shields.io/badge/Frontend-React.js%20%2B%20TypeScript-61dafb)](https://react.dev/)
[![AI](https://img.shields.io/badge/AI-GPT--4%20%2B%20Claude-orange)](https://openai.com/)

---

## 📌 À propos du projet

Ce projet de recherche a été réalisé à l'**University of the West of England (UWE Bristol)** dans le cadre d'un stage de 8 semaines (avril-juin 2025), au sein du **Cyber Security and AI Research Group**.

### Problématique centrale

Comment **intégrer efficacement l'intelligence artificielle** dans les tests d'intrusion, tout en **conservant un niveau de contrôle humain** nécessaire pour garantir la **pertinence, la sécurité et l'éthique** des actions menées ?

### Solution proposée : Human-in-the-Loop (HITL)

**L'IA propose, l'humain dispose.**

- 🤖 **Module IA** : Génère des scénarios d'attaque réalistes (GPT-4 + Claude)
- 👤 **Validation humaine** : Chaque scénario est validé/modifié/rejeté par un expert
- 📊 **Scoring intelligent** : Évaluation basée sur la pertinence, le risque et la faisabilité
- 📝 **Traçabilité complète** : Tous les échanges sont loggés et auditable

---

## 👥 Équipe

| Rôle | Nom | Responsabilités |
|------|-----|-----------------|
| **Front-End** | **Jérémie MONTEGU** | Interface utilisateur React, scoring visuel, validation humaine |
| **IA & ML** | Benoît DIJOUX | Modèles d'IA, entraînement, intégration scoring |
| **Back-End** | Noah TECHER | API REST, communication modules IA ↔ Interface |
| **Documentation & Tests** | Miguel ILATA | Veille concurrentielle, tests & validations |

**Tuteur UWE Bristol** : Dr Arabo Abdullahi (Cybersécurité offensive & IA systèmes critiques)

---

## 🏗️ Architecture technique

### Stack complet

```
┌─────────────────────────────────────────────────┐
│         Interface Web (React.js)               │
│   - InputBox, OutputDisplay, ResponseCard      │
│   - Validation: Accept/Modify/Reject           │
│   - Gestion discussions & historique            │
└──────────────────┬──────────────────────────────┘
                   │ (API REST)
                   ↓
┌─────────────────────────────────────────────────┐
│         Backend (Node.js + Express)            │
│   - Router API (/input, /output)               │
│   - Communication modules IA                    │
│   - Historique & persistance données            │
└──────────────────┬──────────────────────────────┘
                   │
        ┌──────────┴──────────┐
        ↓                     ↓
   ┌─────────┐          ┌──────────┐
   │  GPT-4  │          │  Claude  │
   │(OpenAI) │          │(Anthropic)
   └────┬────┘          └─────┬────┘
        │                     │
        └──────────┬──────────┘
                   ↓
         ┌─────────────────────┐
         │   Scoring Module    │
         │ (Évaluation scénarios)
         └──────────┬──────────┘
                    │
                    ↓
         ┌─────────────────────┐
         │   Docker Sandbox    │
         │  (Exécution sécurisée)
         │   - Whitelist cmds  │
         │   - Logs détaillés  │
         └─────────────────────┘
```

### Technologies utilisées

**Frontend**
- **React.js** + **TypeScript** : Interface dynamique & réactive
- **Tailwind CSS** : Styling responsive
- **Material UI & ShadCN UI** : Composants professionnels
- **React Router** : Navigation entre discussions

**Backend**
- **Node.js + Express** : API REST légère
- **JSON Storage** : Persistance historique

**IA & Sécurité**
- **GPT-4 API** (OpenAI) : Génération scénarios
- **Claude API** (Anthropic) : Génération alternative
- **MITRE ATT&CK** : Framework structuration attaques
- **Docker** : Sandbox exécution isolée

**Outils Pentesting** (whitelist)
- `nmap` : Scan de ports
- `nikto` : Tests vulnérabilités web
- `enum4linux` : Énumération SMB
- `whois` : Reconnaissance domaines
- `Metasploit` : Framework exploitation

---

## 🚀 Démarrage rapide

### Prérequis

```bash
Node.js >= 16
npm or yarn
Docker (pour sandbox)
Clés API OpenAI & Anthropic
```

### Installation

```bash
# Clone le dépôt
git clone https://github.com/jeremie-montegu/HITL-Penetration-Testing.git
cd HITL-Penetration-Testing

# Install dependencies
npm install

# Configure les variables d'environnement
cp .env.example .env
# Ajoute tes clés API OpenAI et Anthropic
```

### Lancer l'application

```bash
# Backend
npm run server

# Frontend (autre terminal)
npm run dev

# Accède à http://localhost:3000
```

### Utilisation

1. **Créer une nouvelle discussion** : `New Conversation`
2. **Entrer un prompt** : Décris ton scénario de pentesting
3. **Comparer les réponses IA** : GPT-4 vs Claude côte à côte
4. **Valider/Modifier/Rejeter** : Chaque suggestion
5. **Historique complet** : Tous les échanges sont loggés

---

## 📊 Phases du projet

### Semaine 1-2 : Recherche & State of the Art
- Analyse état de l'art: CAI, ReaperAI, LASHED
- Framework MITRE ATT&CK
- Résilience infrastructures critiques

### Semaine 3-4 : Conception
- Définition objectifs & limites éthiques
- Architecture modulaire
- Prompt engineering (GPT-4 + Claude)
- Sécurité & sandbox Docker

### Semaine 5-6 : Développement frontend
- Maquettes interface
- Composants React (InputBox, OutputDisplay, ResponseCard)
- Intégration validation humaine
- Gestion discussions & historique

### Semaine 7-8 : Intégration & Tests
- Connexion backend API
- Tests & validations
- Rapport final & documentation

---

## 🎯 Cas d'usage

| Scénario | Description |
|----------|------------|
| **Audit web public** | Détection serveurs, technologies, vulnérabilités potentielles |
| **Analyse réseau interne** | Scan ports, énumération SMB, recherche points d'entrée |
| **Formation cybersécurité** | Apprentissage pentesting via dialogue pédagogique avec IA |
| **Génération rapports** | Synthèse automatique actions & failles détectées |

---

## 📈 Résultats & Performances

✅ **Interface complète et intuitive** : Validation humaine intégrée  
✅ **Modularité** : Remplacement facile des modèles IA (GPT-4 ↔ Claude ↔ LLaMA)  
✅ **Sécurité renforcée** : Docker sandbox + whitelist commandes + logs exhaustifs  
✅ **Traçabilité 100%** : Tous les échanges enregistrés & auditables  
✅ **Approche hybride validée** : IA + supervision = efficacité + maîtrise  

### Limitations actuelles

⚠️ Pas d'exploits complexes (overflow, injection avancée) sans supervision manuelle  
⚠️ Mémoire à court terme : pas de vraie persistance multi-session (v2)  
⚠️ Dépendance qualité données d'entrée (parsing résultats outils)  

---

## 🔮 Perspectives d'évolution

### Court terme (v2)
- [ ] Intégration modèles IA plus avancés (fine-tuned sur pentesting)
- [ ] Apprentissage continu via retours humains
- [ ] Outils analytiques (Elastic Stack, Wazuh SIEM)

### Moyen terme (v3)
- [ ] Infrastructure cloud multi-utilisateurs
- [ ] Collaborations temps réel
- [ ] Dashboard d'analytics avancées

### Long terme (v4+)
- [ ] Déploiement en environnements professionnels réels
- [ ] Certifications sécurité (ISO 27001)
- [ ] API publique pour intégrateurs

---

## 📚 Documentation

| Document | Contenu |
|----------|---------|
| **[Rapport complet (FR)](./docs/MONTEGU_Jeremie_rapport_stage.pdf)** | 34 pages : recherche, conception, développement, bilan |
| **[Rapport hebdomadaire](./docs/Global_Report_Jeremie_MONTEGU.pdf)** | Progression semaine par semaine |
| **[Schémas architecture](./docs/architecture.md)** | Diagrammes techniques détaillés |
| **[Extraits code](./docs/code-samples.md)** | React components clés & API examples |
| **[Glossaire technique](./docs/glossaire.md)** | HITL, MITRE ATT&CK, pentesting, etc. |

---

## 🔐 Sécurité & Éthique

### Principes fondamentaux

1. **Environnement de test uniquement** : Machines vulnérables, labs, simulations
2. **Contrôle humain systématique** : Aucune action sans validation explicite
3. **Traçabilité complète** : Tous les logs accessibles pour audit
4. **Whitelist stricte** : Seules commandes autorisées exécutables
5. **Transparence** : L'utilisateur comprend les décisions de l'IA

### Mécanismes de sécurité

```python
# Sandbox Docker isolée
- Pas d'accès Internet
- Pas d'accès fichiers système
- Commandes whitelist (nmap, nikto, enum4linux, whois)
- Logs exhaustifs de toutes les actions
- Isolation par conversation/user
```

---

## 📝 Licences & Attribution

**Licence** : Academic Use Only (UWE Bristol 2025)

**Mention requise** :
```
HITL Penetration Testing Framework
Projet de recherche, UWE Bristol (avril-juin 2025)
Équipe : Jérémie MONTEGU, Benoît DIJOUX, Noah TECHER, Miguel ILATA
Tuteur : Dr Arabo Abdullahi (Cyber Security and AI Research Group)
```

---

## 🤝 Contribution

Ce projet est une recherche académique. Les contributions externes ne sont pas acceptées pour le moment, mais **les retours sont les bienvenus** via [issues](https://github.com/jeremie-montegu/HITL-Penetration-Testing/issues).

---

## 📧 Contact

**Jérémie MONTEGU**
- Email: j.montegu@rt-iut.re
- GitHub: [@jeremie-montegu](https://github.com/jeremie-montegu)
- Location: Saint-Pierre, La Réunion 🇷🇪

---

## 📖 Citation

Si tu utilises ce projet dans ta recherche, cite-le comme suit :

```bibtex
@misc{montegu2025hitl,
  title={Use of AI and Novel Technology for Red Agent Penetration Testing},
  author={Montegu, Jérémie and Dijoux, Benoît and Techer, Noah and Ilata, Miguel},
  year={2025},
  institution={University of the West of England},
  supervisor={Abdullahi, Arabo},
  note={Research Project, 8 weeks}
}
```

---

<p align="center">
  <strong>🎓 Recherche académique | 🔐 Cybersécurité offensive | 🤖 IA & Machine Learning</strong>
</p>

<p align="center">
  ⭐ Si ce projet t'a plu, considère de le mettre en favoris !
</p>
