## 1. Problèmes à résoudre 
Nous avons constaté dans notre entourage que la plupart du temps, les gens oubliaient de prendre leurs médicaments, ou même
leurs rendez-vous chez le médecin. Selon cette étude [http://www.silvereco.fr/pourquoi-oublie-t-on-de-prendre-ses-medicaments/3143033](http://www.silvereco.fr/pourquoi-oublie-t-on-de-prendre-ses-medicaments/3143033), 44% des patients atteints de maladies chroniques ne prennent pas leurs médicaments à temps tout
simplement parce qu'ils ont oublié de la faire. Et ce pourcentage concerne également toutes les tranches d'âge. Le même phénomène d'oubli se retrouve également dans le cas des rendez-vous chez le médecin.
Notre objectif est d'aider à la résolution de ces deux problèmes, en proposant une application d'aide à la médication.

## 2. Utilisateur cible
Par exemple, l'application est destinée à une certaine Aida Diop. Aida est une maman salariée de 45 ans atteinte d'une maladie chronique. Elle occupe un poste de responsabilité dans une grande entreprise de la place, en plus de s'occuper de ses enfants.  Aida est de ce fait très chargée et a du mal à se souvenir de ses rendez-vous chez le médecin, ainsi que de l'heure où elle doit prendre ses médicaments.

## 3. Fonctionnalités devant être offertes par l'application
* possibilité de renseigner et d'organiser ses rendez-vous chez le médecin
* possibilité de renseigner la fréquence des prises des médicaments
* création d'alertes
* trouver le médecin le plus proche et prendre rendez-vous en cas de besoin
* envoi de SMS de rappel pour les rendez-vous

## 4. Unicité de la solution et Etat de l'art
En faisant quelques recherches sur le PlayStore, nous nous sommes rendus compte qu'il existe une quantité d'applications en rapport avec le monde médical (quelques exemples: Doctolib, MedoClock, MediSafe, etc.). Mais ces applications sont pour la plupart thématiques( du genre suivi des règles,  grossesse, pression artérielles, etc.).
Le plus de notre application par rapport aux solutions existantes sera, en plus de ne pas restreindre les rappels de prise de médicaments à un thème (par exemple prise de médicaments pour diabétiques), sera la possibilité de géolocaliser les médecins  **Sénégalais** et de pouvoir prendre rendez-vous.

## 5. Technologies et outils
* Android 4.4 (KitKat), MinSDK=19 TargetSDK=24
* SmsManager API [https://developer.android.com/reference/android/telephony/SmsManager.html](https://developer.android.com/reference/android/telephony/SmsManager.html)
* AlarmManager class [https://developer.android.com/training/scheduling/alarms.html](https://developer.android.com/training/scheduling/alarms.html)
* Application SenMap [https://play.google.com/store/apps/details?id=sn.orange.mobile.senmap](https://play.google.com/store/apps/details?id=sn.orange.mobile.senmap) qui géolocalise certains points médicaux.