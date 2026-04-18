# <img src="https://user-images.githubusercontent.com/74038190/235294015-47144047-25ab-417c-af1b-6746820a20ff.gif" width="25px"> Discord Quest Bypass Script

## **Description**
Script permettant de **simuler certaines activités Discord** afin de compléter automatiquement des quêtes sans réaliser réellement les actions demandées.

Il exploite le **runtime Webpack de Discord** pour accéder aux modules internes et envoyer des mises à jour de progression.

## **Fonctionnalités**
- Détection automatique des **quêtes actives**
- Support des tâches suivantes :
  - **WATCH_VIDEO**
  - **WATCH_VIDEO_ON_MOBILE**
  - **PLAY_ON_DESKTOP**
  - **STREAM_ON_DESKTOP**
  - **PLAY_ACTIVITY**
- Simulation de **progression**
- Enchaînement automatique des **quêtes**

## **Utilisation**
1. Ouvrir **Discord** (application desktop recommandée)
2. Ouvrir la console développeur (**Ctrl + Shift + I**)
3. Coller le script
4. Laisser s’exécuter

## **Fonctionnement**
Le script injecte du code dans **Webpack** et récupère plusieurs stores internes :
- **QuestsStore** pour les quêtes
- **RunningGameStore** pour simuler un jeu lancé
- **ApplicationStreamingStore** pour simuler un stream
- **FluxDispatcher** pour intercepter les événements

Selon le type de tâche :
- **WATCH_VIDEO** : envoie des timestamps pour simuler le visionnage
- **PLAY_ON_DESKTOP** : simule un jeu actif
- **STREAM_ON_DESKTOP** : simule un stream en cours
- **PLAY_ACTIVITY** : envoie des requêtes heartbeat

## **Limitations**
- Certaines quêtes nécessitent l’**application desktop**
- Peut ne plus fonctionner après une **mise à jour Discord**
- Dépend du fonctionnement interne **non documenté**

## **Avertissement**
Ce script n’est **pas officiel** et peut enfreindre les conditions d’utilisation de Discord. Son utilisation peut entraîner des sanctions.

## **Technologies**
- **JavaScript**
- **Webpack**
- **API interne Discord**
