# 🚀 FNS-Cloud Automation Engine
**Projet d'Expertise : Déploiement Industriel Kubernetes**

Ce dépôt contient le moteur d'automatisation permettant de déployer **50 instances WordPress isolées** en moins de 2 minutes sur un cluster K3s.

## 🛠 Points Forts Techniques
- **Isolation Totale** : Utilisation de Namespaces dynamiques (`fns-site-0` à `fns-site-49`) pour une sécurité multi-locataire.
- **Templating Avancé** : Développement d'un Helm Chart personnalisé avec boucles logiques (`range`) pour la scalabilité.
- **Infrastructure-as-Code** : Gestion complète via Git pour un déploiement reproductible sur n'importe quel cloud (AWS, GCP).

## 📋 Prérequis
- Kubernetes (K3s recommandé)
- Helm v3+

## 🚀 Lancement Rapide
```bash
git clone [https://github.com/abdalmaiga03/fns-cloud-automation.git](https://github.com/abdalmaiga03/fns-cloud-automation.git)
cd fns-cloud-automation
helm install fns-production .
