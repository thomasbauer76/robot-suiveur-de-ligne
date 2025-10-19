# Robot Suiveur de Ligne

## À propos du projet

Ce projet a été réalisé dans le cadre du cours **Électronique Pour Les Systèmes Embarqués** à l'INSA Rouen Normandie. L'objectif principal était d'appliquer de façon concrète les notions de travaux dirigés, travaux pratiques et de cours sur un exemple de système embarqué autonome.

## Description technique

Il s'agit de la **conception et programmation d'un robot suiveur de ligne**, développé en langage C sur Raspberry Pi avec utilisation de capteurs et actionneurs divers.

### Caractéristiques principales

Le robot est capable de :
- **Suivre une ligne noire** automatiquement grâce à des capteurs de ligne
- **Détecter les intersections** et gérer les changements de trajectoire
- **Mesurer et afficher la distance** avec un obstacle frontal
- **S'arrêter automatiquement** en cas d'obstacle trop proche
- **Repartir** lorsque la voie est libre
- **Être contrôlé manuellement** via une manette (mode manuel)

### Composants et technologies

- **Raspberry Pi** comme contrôleur principal
- **Capteurs de ligne** pour la détection du tracé
- **Capteur de distance ultrason** pour la détection d'obstacles
- **Moteurs** pour la propulsion et direction
- **Écran LCD I2C** pour l'affichage d'informations
- **Buzzer** pour les alertes sonores
- **Manette DualSense** pour le contrôle manuel

### Compilation et exécution

Le projet utilise un Makefile pour faciliter la compilation :

```bash
# Compiler le projet
make

# Exécuter le programme (sur Raspberry Pi avec les composants connectés)
./bin/rc

# Générer le rapport PDF
make pdf

# Nettoyer les fichiers compilés
make clean
```

**Dépendances requises :**
- gcc
- wiringPi (bibliothèque GPIO pour Raspberry Pi)
- SDL2 (pour la gestion de la manette)
- LaTeX (pour la génération du rapport)

## Documentation

Un rapport complet détaillant la conception, les choix techniques, les difficultés rencontrées et les solutions apportées est disponible via le document `rapport.pdf`.

Le schéma électronique du circuit est disponible au format Fritzing dans `circuit/Projet_ELEC.fzz`.

## Apprentissages

Ce projet m'a permis d'apprendre à :
- Diriger une équipe sur un projet technique
- Concevoir et implémenter un système embarqué complet
- Programmer en C pour Raspberry Pi avec gestion des GPIO
- Intégrer et contrôler divers capteurs et actionneurs
- Gérer la communication I2C avec un écran LCD
- Travailler avec des threads pour la gestion multi-tâches
- Développer une architecture logicielle modulaire et maintenable

---

**Établissement** : INSA Rouen Normandie  
**Année académique** : 2023-2024
