# blocduino
Programmation par blocs vers C++ Arduino (ESP32, Uno, Nano) 
## BlocDuino 1.0.0

Programmez votre carte Arduino avec des blocs visuels et obtenez du code C++ prêt pour l'IDE Arduino.

### Points forts
- Éditeur de blocs : glisser-déposer, imbrication, suppression.
- Aperçu du code C++ en direct, indenté et commenté.
- Trois cartes : ESP32, Arduino Uno, Arduino Nano.
- PWM adapté : `ledcAttach` / `ledcWrite` sur ESP32, `analogWrite` sur Uno et Nano.
- Avertissements de compatibilité : broches d'entrée seule, PWM, ADC2 avec Wi-Fi.
- Exemples fournis : LED, bouton + moniteur série, ultrason, Wi-Fi ESP32.
- Export `.ino`, copie du code, sauvegarde et chargement du projet en JSON.
- Mise à jour automatique depuis les versions GitHub.

### Installation
1. Télécharger `BlocDuino-Setup-1.0.0.exe`.
2. Windows peut afficher SmartScreen (application non signée) : **Informations complémentaires** → **Exécuter quand même**.
3. Suivre l'installateur, puis lancer BlocDuino.

### Configuration requise
- Windows 10 ou 11, 64 bits.
- Arduino IDE pour téléverser le code généré.
- Servo sur ESP32 : installer la bibliothèque **ESP32Servo**.

### Notes
- La mise à jour automatique fonctionne sur la version installée.
- Au premier lancement, l'application vérifie les nouvelles versions sur GitHub.
