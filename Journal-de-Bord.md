Nous avons choisi de vous présenter ce journal sous forme de blocs dont chacun représente une séance de travail d'équipe. Chaque bloc détaille les actions réalisé ou commencé à cette date. Nous n'avons pas développer le travail individuel en dehors de ces sessions (finir notre partie du travail pour le rendez-vous suivant, réfléchir aux futurs implémentations, ...)


# 11/09/2024

* **Où :** Séance de cours
* **Temps passé :** de 14h15 à 15h45
* **Résumé :** Implémentation des classes Vector3d et Particle et affichage des particules à l'écran

Durant cette séance, nous avons commencé le projet en créant une classe Vector3d et une classe Particule. Nous y avons implémenté toutes les surcharges d'opérateurs nécessaires ainsi que les constructeurs et autres méthodes demandées. Nous avons réalisé cette partie tous ensemble.


# 13/09/2024

* **Où :** dans une salle avec un tableau blanc à la bibliothèque de l'UQAC
* **Temps passé :** de 14h à 17h
* **Résumé :** Séparation des tâches de la phase 1 et séance d'implémentation en équipe

Durant cette séance, nous nous sommes répartis les tâches de la partie 1 pour augmenter notre efficacité. Voici notre répartition :
* Lydie : vérification de la classe vecteurs et uniformisationn du code + début d'implémentation des classes Matrix3 et Matrix4 (pour la suite du projet)
* Roméo : intégration, affichage des frames
* Evan : canon et gestion de l'affichage (gestion des axes, ...)
* Mathis : tests unitaires et projectiles

Durant cette séance, nous n'avons pas rencontré de problème majeur. Nous avons cependant discuté des conventions de code que nous allions adopter. Par rapport à cela, nous avons choisi de coder en anglais et de commenter notre code sous une forme compréhensible par Doxygen afin d'avoir la possibilité de générer une documentation propre rapidement par la suite si nous le voulons.


# 18/09/2024

* **Où :** Séance de cours + travail en groupe à la fin du cours
* **Temps passé :** de 14h à 17h
* **Résumé :** Fix des bugs et fusion de nos codes

Nous avons consacré cette séance à finir nos tâches si besoin et à corriger nos bugs. 
La plus grande difficulté de cette phase a été la gestion des axes.
De base, les axes sont en mode ordinateur, donc l'origine est en haut à gauche avec l'axe Y vers le bas et X vers la droite. 
Notre but était de mettre ce repère en bas à gauche de l'écran et l'axe Y vers le haut. Cela permet de placer facilement le rectangle sur l'écran qui agira comme canon et de le faire tourner en suivant l'angle de la souris.
Nous n'avons pas réussi à faire cela pendant le temps de travail qu'on s'était donné, nous avons donc continué pendant la soirée.
N'ayant pas beaucoup d'idée sûr ou allé chercher dans la documentation, nous avons décidé d'utiliser ChatGPT pour avoir des pistes de réflexion. 
En croisant les informations, avec différents forums et la documentation d'open framework, nous avons enfin réussi à atteindre notre objectif.
Pour cela nous avons du déplacer le repaire initial à l'aide de "ofTranslate" et le mettre en bas à gauche, puis utiliser "ofScale" qui nous a permis de mettre l'axe Y vers le haut, ensuite nous avons pris les bonnes coordonnées de la souris avec "ofGetMouseX" pour l'axe X et "ofGetHeight() - ofGetMouseY()" pour l'axe Y. Le tout a été mis entre les méthodes "ofPushMatrix" et "ofPopMatrix" pour pouvoir garder les transformations faite, sans oublier de faire les dessins entre ces deux méthodes aussi pour que les transformations est un impact sur eux aussi.

Nous avons également commencé a réaliser les fichiers à donner pour notre rendu.


# 20/09/2024

* **Où :** dans une salle avec un tableau blanc à la bibliothèque de l'UQAC
* **Temps passé :** de 14h à 17h30
* **Résumé :** fin de la phase 1 (quelques ajustements sont nécessaires)

La première chose que nous avons faite lors de cette séance a été de vérifier l'uniformité de chaque code. Nous avons également passé en revue les tests afin de vérifier qu'il testait toutes les méthodes implémentées ainsi que leur cas limite.
Ensuite, nous avons fusionné la fin de nos codes (les différentes particules), avant de nous charger de l'affichage des frames (le dernier point à traiter pour compléter notre projet).
Enfin, nous avons complété notre journal de bord, qui retrace les difficultés que nous avons rencontrées ainsi que certains choix réalisés ; ainsi que notre ReadMe, afin d'y indiquer le fonctionnement de notre programme et sa bonne utilisation.

Il nous reste quelques bugs à régler (notamment au niveau de la gestion de nos tests et de leur présentation ainsi qu'au niveau du changement de projectile). Nous nous sommes donc répartis les derniers ajustements avant de rendre notre projet.

# 24/09/2024

* **Résumé :** Rendu de la phase 1

Tous les derniers ajustements nécessaires, qui ont été réalisés individuellement, étant finis, nous avons rendu notre projet sur Moodle. Lors de notre prochaine séance, nous discuterons de la marche à suivre pour mener à bien la phase 2. La principale difficulté de cette première phase a été de s'approprier le fonctionnement d'OpenFrameworks, notamment le fait de gérer les repères ainsi que de créer notre HUD.