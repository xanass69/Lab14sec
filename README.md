# Lab14sec

🎯 Objectif du projet
Maîtriser et automatiser les techniques dynamiques de contournement des détections de root sur Android, via trois approches complémentaires :

Outil	Rôle principal
Frida	Instrumentation JavaScript bas niveau
Objection	Couche d’abstraction simplifiée
Medusa	Automatisation avec scripts préfabriqués
⚙️ Environnement technique
Élément	Détail
PC hôte	Windows / Linux / macOS
Appareil cible	Android 10/11+ (émulateur ou USB)
Outils requis	ADB, Python 3.8+, Frida, Objection, Medusa
App cible (exemple)	jakhar.aseem.diva / com.pwnsec.firestorm
Frida-server	Version alignée avec Frida PC
📦 Étape 1 – Installation rapide
bash
# Vérifications
python --version
pip --version
adb devices
frida --version

# Installation des outils
pip install frida-tools objection
🚀 Étape 2 – Démarrage de Frida-server
bash
adb push frida-server-17.9.1-android-x86 /data/local/tmp/frida-server
adb shell chmod 755 /data/local/tmp/frida-server
adb shell "/data/local/tmp/frida-server -l 0.0.0.0"
✅ Validation :

bash
frida-ps -U
🧠 Étape 3 – Comprendre Frida (10 min – débutant)
Frida injecte du code JavaScript dans des apps en cours d’exécution.

Principe de base – bypass anti-root
javascript
Java.perform(function() {
    var RootDetection = Java.use("com.example.RootChecker");
    RootDetection.isDeviceRooted.implementation = function() {
        return false;
    };
});
🔧 Étape 4 – Bypass manuel avec Frida
4.1 Identifier la cible
bash
frida-ps -U
4.2 Script bypass_root.js
javascript
Java.perform(function() {
    console.log("[*] Hooking root detection methods...");

    var RootBeer = Java.use("com.scottyab.rootbeer.RootBeer");
    RootBeer.isRooted.overload().implementation = function() {
        console.log("[+] isRooted() retourne false");
        return false;
    };
});
4.3 Exécution
bash
frida -U -n jakhar.aseem.diva -l bypass_root.js
🧰 Étape 5 – Bypass simplifié avec Objection
bash
objection -g jakhar.aseem.diva explore
Dans le shell Objection :

text
android root disable
android sslpinning disable
✅ Aucun script à écrire

🤖 Étape 6 – Automatisation avec Medusa
bash
medusa
Sélection du périphérique :

text
Enter the index of the device to use: 3   # emulator-5554
Lancement :

text
medusa> run jakhar.aseem.diva
Résultat attendu :

text
---LOADING ANTI ROOT DETECTION SCRIPT---
Loaded 16007 classes!
🧩 Étape 7 – Quand utiliser Magisk plutôt que Frida ?
Technique	Niveau d’action	Cas d’usage
Frida / Objection	Instrumentation (runtime)	Tests dynamiques rapides
Magisk Hide	Système (noyau)	Appareil rooté quotidien
Magisk Zygisk	Système (avancé)	Contournement robuste
⚠️ Limite des hooks :
Certaines apps vérifient la présence de su, frida-server, ou utilisent des checks natifs (C/C++). Dans ce cas, préférer Magisk.

🔧 Étape 8 – Dépannage (débutant)
Problème	Solution
frida-ps -U ne voit rien	Vérifier adb devices + redémarrer frida-server
Objection ne trouve pas l’app	Utiliser -g avec le vrai nom du package
Java.perform() échoue	L’app doit être en cours d’exécution
App crash après injection	Désactiver SSL Pinning avant root disable
Root encore détecté	L’app utilise des checks natifs → essayer Magisk
✅ Étape 9 – Check-list rapide
Action	✅
ADB reconnaît l’appareil	☐
Frida-server installé + lancé	☐
frida-ps -U fonctionne	☐
Objection installé	☐
Attachement réussi (objection -g explore)	☐
Commande android root disable exécutée	☐
L’app ne détecte plus le root

## Screenshots 
<img width="911" height="317" alt="l14" src="https://github.com/user-attachments/assets/0b0cae8f-8cd4-4915-9c14-cb56e92b154c" />
<img width="525" height="425" alt="la14" src="https://github.com/user-attachments/assets/ed77bc5f-2490-484c-8d91-f661a716a6ee" />
<img width="346" height="125" alt="lab14" src="https://github.com/user-attachments/assets/ff71caa4-6335-4009-95fc-b061dc7c9b1d" />
<img width="428" height="414" alt="laab14" src="https://github.com/user-attachments/assets/13abeb20-063a-405a-9aa4-779004a672ec" />

