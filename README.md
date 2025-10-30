src/com/example/tp/
│
├─ Exercice 1 : Calculatrice sécurisée
│  ├─ Calculator.java    
│  └─ MainCalc.java      
│
├─ Exercice 2 : Lecture de fichier de nombres
│  ├─ FileUtil.java      
│  └─ MainFile.java      
│
├─ Exercice 3 : Validation d'utilisateur (Exception personnalisée)
│  ├─ InvalidUserException.java   
│  ├─ User.java                   
│  └─ MainUser.java               
│
└─ Exercice 4 (Journalisation centralisée)
   └─ ErrorLogger.java   // Utilisé par les Main*.java pour écrire dans error.log


  # Exercice 1 :  Calculatrice Sécurisée 
  ##  Objectif :
   Utilisation de l'ArithmeticException et des blocs try-catch-finally.
  ## Implémentation :
   La méthode Calculator.div(a, b) vérifie si $b=0$. Si oui, elle exécute throw new ArithmeticException("Division par zéro impossible").
   ## Gestion d'erreur :
   MainCalc.java utilise un bloc catch pour intercepter et journaliser l'erreur.

   <img width="732" height="231" alt="image" src="https://github.com/user-attachments/assets/e4b0b9a7-cacc-44d0-af06-ec176513f867" />

  # Exercice 2 : Lecture d'un Fichier de Nombres
## Objectif :
Gestion des exceptions d'E/S (IOException, FileNotFoundException) et des erreurs de format (NumberFormatException).

  ## Implémentation :
FileUtil.java utilise le try-with-resources pour garantir la fermeture du BufferedReader.

## Gestion d'erreur :
Les IOException sont attrapées pour signaler un problème d'accès au fichier.
Les NumberFormatException sont attrapées à l'intérieur de la boucle de lecture pour ignorer une ligne invalide et continuer le traitement du reste du fichier.

<img width="881" height="212" alt="image" src="https://github.com/user-attachments/assets/4b32ca30-3b4a-4a34-b9c7-3bbd16ac3448" />

  # Exercice 3 : Validation d’Utilisateur
 ## Objectif : 
 Définir et lancer une exception personnalisée pour les erreurs métier.

## Implémentation :
InvalidUserException.java : Hérite de Exception (checked exception).

## User.java :
La méthode validate() lance (throw) l'InvalidUserException si le nom est vide ou l'âge est inférieur à 18 ans.

<img width="892" height="240" alt="image" src="https://github.com/user-attachments/assets/740560c7-2f1f-452f-96cd-cf911d871922" />


