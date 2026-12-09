# Machine à états finis

Jusqu'ici, vous avez appris à écrire des **tâches** qui s'exécutent sans bloquer le programme grâce à `millis()`. Quand le robot doit se comporter différemment selon la situation (attendre, avancer, éviter un obstacle, etc.), les `if` imbriqués deviennent vite difficiles à lire. La machine à états finis permet de structurer ce genre de programme.

---

# Définition

- Un système peut avoir un ou plusieurs **états**. Il ne se trouve que dans **un seul état à la fois**.
- Pour passer d'un état à l'autre, il y a une **transition**.
- Une transition est déclenchée par un **événement** : un bouton appuyé, une distance trop courte, un délai expiré, une commande reçue, etc.
- Une transition peut être accompagnée d'une **action** : allumer une DEL, arrêter un moteur, afficher un message, etc.
- La réaction à un événement dépend de l'état actuel du système. Un même événement peut produire un résultat différent selon l'état dans lequel on se trouve.
- On utilise souvent le sigle FSM dans la documentation, pour *Finite State Machine*.

---

Pensez à une ampoule qui peut avoir 2 états : allumée ou éteinte.

- Pour passer d'un état à l'autre, on appuie sur un bouton.
- Il n'y a qu'un seul événement possible : le clic.
- Le même clic allume l'ampoule si elle est éteinte et l'éteint si elle est allumée. C'est l'état actuel qui décide.

![](assets/fsm_single_click.png)

---

On retrouve souvent des interrupteurs avec minuterie. On ajoute alors un nouveau type d'événement lié au **temps passé dans un état**. Si l'ampoule est allumée et que le délai est dépassé, elle s'éteint.

On retrouve ainsi :

- Un événement : délai expiré
- Une action : éteindre la lumière
- Une transition d'état : passage de allumée à éteinte

![](assets/fsm_click_timeout.png)

---

# Tâche ou état?

Les deux notions se ressemblent dans le code, car ce sont deux fonctions qui reçoivent le temps courant. Elles n'ont toutefois pas le même rôle.

| | Tâche | État |
|---|---|---|
| Rôle | Faire un travail précis et répétitif | Représenter une situation dans laquelle se trouve le système |
| Quand est-elle appelée? | À chaque tour de `loop()`, peu importe la situation | Seulement lorsque c'est l'état actif |
| Combien en même temps? | Plusieurs tâches tournent en parallèle | Un seul état actif à la fois |
| Décide du comportement? | Non, elle produit des données ou lève des drapeaux | Oui, elle décide quoi faire et quand changer d'état |
| Exemples | Lire le capteur de distance, faire clignoter une DEL, afficher dans le moniteur série | `REPOS`, `AVANCE`, `EVITEMENT`, `URGENCE` |

!!! example "Exemple"
    Un robot aspirateur a une tâche qui lit le capteur de distance toutes les 100 ms. Cette tâche ne sait pas ce que fait le robot, elle met simplement la distance à jour.

    L'état `AVANCE` utilise cette distance pour décider s'il doit passer à l'état `EVITEMENT`. Dans l'état `REPOS`, la même distance est ignorée.

---

# Implémentation

Pour implémenter une FSM, nous utiliserons deux principes de programmation :

1. L'**énumération** pour nommer les états
2. Le **switch case** pour appeler la fonction de l'état actif

On ajoutera ensuite un **modèle de fonction d'état** et un **modèle de tâche** que l'on réutilisera dans tous nos projets.

---

## Rappel : l'énumération

L'énumération est un type de donnée qui consiste en un ensemble de valeurs nommées.

```cpp
enum Jour {DIMANCHE, LUNDI, MARDI, MERCREDI, JEUDI, VENDREDI, SAMEDI};

Jour jour = MERCREDI;

void setup() {
  Serial.begin(115200);
  Serial.println(jour);
}

void loop() {}
```

La valeur 3 s'affichera dans le moniteur série.

**Question :** pour quelle raison ce sera cette valeur?

---

Un `enum` est très pratique pour lister les états de notre système. Le programmeur s'y retrouve facilement, car on lit `AVANCE` au lieu d'un chiffre sans signification.

```cpp
enum AppState {STOP, AVANCE, EVITEMENT};

AppState appState = STOP;  // L'état courant du système
```

La variable globale `appState` contient en tout temps l'état actif.

---

## Rappel : le switch case et le gestionnaire d'états

Je vous laisse lire la documentation sur le [switch/case](https://docs.arduino.cc/language-reference/en/structure/control-structure/switchCase/){target="_blank"}. Son intérêt est que, dans une machine à états, on doit sans cesse dire : « si l'état courant est celui-ci, alors fais cela, sinon si c'est celui-là, alors fais autre chose ». Avec plusieurs états, les `if` imbriqués deviennent illisibles. Le `switch/case` simplifie tout cela.

On regroupe ce `switch` dans une fonction appelée `stateManager()`. Son seul travail est d'appeler la fonction de l'état actif.

```cpp
void stateManager(unsigned long ct) {
  switch (appState) {
    case STOP:
      stopState(ct);
      break;
    case AVANCE:
      avanceState(ct);
      break;
    case EVITEMENT:
      evitementState(ct);
      break;
  }
}
```

---

## Le modèle d'état

Chaque état est une fonction qui reçoit le temps courant. Elle est divisée en **4 parties**.

```cpp
void xState(unsigned long ct) {
  static unsigned long lastTime = 0;
  const int rate = 500;

  static bool firstTime = true;
  static unsigned long tempsEntree = 0;

  // 1. ENTRÉE : exécuté une seule fois en arrivant dans l'état
  if (firstTime) {
    // Code d'initialisation de l'état
    // Exemples : angle de référence, affichage, initialiser le lastTime
    lastTime = ct;
    tempsEntree = ct;

    firstTime = false;
    return;
  }

  // 2. TRAVAIL : exécuté à chaque appel, au rythme de rate (si nécessaire)
  if (ct - lastTime < rate) return;

  lastTime = ct;

  // Code de job à faire

  // 3. TRANSITIONS : qu'est-ce qui fait que l'on sort de l'état?
  bool exiting = false;
  AppState prochainEtat = appState;

  // Transition sur un drapeau : on le consomme si la transition est prise
  bool transitionA = obstacleDetecte;

  if (transitionA) {
    obstacleDetecte = false;  // On consomme le drapeau
    prochainEtat = EVITEMENT;
    exiting = true;
  }

  // Transition sur une condition : rien à consommer
  bool transitionB = ct - tempsEntree >= DUREE_MAX;

  if (transitionB) {
    prochainEtat = STOP;
    exiting = true;
  }

  // 4. SORTIE : nettoyage commun à toutes les transitions
  if (exiting) {
    // Code pour terminer l'état
    // Exemples : arrêter les moteurs, éteindre les DELs

    firstTime = true;         // Pour que l'entrée soit refaite au prochain passage
    appState = prochainEtat;  // Changement d'état
  }
}
```

### 1. L'entrée

- La variable `static bool firstTime` permet de savoir si c'est le premier appel depuis que l'on est entré dans l'état.
- On y met le code qui ne doit s'exécuter **qu'une seule fois** : réinitialiser des variables, mémoriser l'heure d'entrée, afficher « Entrée état : ... », etc.
- Le `return` fait en sorte que le premier tour ne sert qu'à l'initialisation.

### 2. Le travail

- C'est le code qui s'exécute tant que l'on reste dans l'état.
- Le `rate` est optionnel. Si l'état n'a pas de travail périodique, on peut retirer ce bloc.

!!! warning "Attention!"
    Les transitions placées **après** le `return` du `rate` ne sont vérifiées qu'au rythme du `rate`. Si une transition doit réagir rapidement (ex. : un arrêt d'urgence), placez-la **avant** ce `return`.

### 3. Les transitions

- Un état peut avoir plusieurs transitions. Chacune est d'abord évaluée dans une variable `bool transition...`, puis, si elle est vraie, indique le prochain état et met `exiting` à vrai.
- Si la transition dépend d'un **drapeau** (voir plus bas), c'est la transition qui le **consomme** en le remettant à `false`.
- Si plusieurs conditions sont vraies en même temps, c'est la **dernière** qui gagne. Placez donc la transition la plus prioritaire à la fin, ou utilisez des `else if`.

### 4. La sortie

- Peu importe la transition, le nettoyage est fait **une seule fois** dans le bloc `if (exiting)`.
- On remet `firstTime` à vrai pour que l'entrée soit refaite la prochaine fois que l'on reviendra dans cet état.
- On change l'état **en dernier**. Au prochain tour de `loop()`, `stateManager()` appellera la fonction du nouvel état.

---

## Le modèle de tâche

Les tâches sont indépendantes des états. Elles sont appelées à chaque tour de `loop()` et s'exécutent à leur propre rythme.

**Tâche sans retour** : clignotement, affichage, etc.

```cpp
void xTask(unsigned long ct) {
  static unsigned long lastTime = 0;
  const int rate = 500;

  if (ct - lastTime < rate) return;

  lastTime = ct;

  // Faire le code de la tâche ici
}
```

**Tâche avec retour** : lecture d'un capteur. Entre deux lectures, elle retourne la dernière valeur mesurée.

```cpp
int xTaskWithReturn(unsigned long ct) {
  static unsigned long lastTime = 0;
  const int rate = 500;
  static int lastResult = 0;

  if (ct - lastTime < rate) return lastResult;

  lastTime = ct;

  // Faire la lecture ici
  lastResult = 1;

  return lastResult;
}
```

---

## Les drapeaux d'événements

Un événement comme « un clic a été détecté » ou « un obstacle est devant le robot » est représenté par un **drapeau** (*flag*) : une variable globale de type `bool`.

```cpp
bool obstacleDetecte = false;  // Drapeau levé par une tâche, consommé par un état
```

Le principe est toujours le même :

1. **Une tâche lève le drapeau** (`obstacleDetecte = true;`). Elle ne décide de rien d'autre : elle ne change pas d'état, n'allume rien, n'arrête pas les moteurs.
2. **L'état actif consomme le drapeau.** Il l'utilise comme condition de transition et, si la transition est prise, il le remet à `false`.

```cpp
bool transition = obstacleDetecte;

if (transition) {
  obstacleDetecte = false;  // On consomme le drapeau
  prochainEtat = EVITEMENT;
  exiting = true;
}
```

!!! note "Pourquoi un drapeau?"
    On aurait pu mettre directement le code de la réaction dans la tâche qui détecte l'événement. Mais alors la tâche devrait connaître l'état du système pour savoir quoi faire, et le comportement serait éparpillé partout dans le programme.

    Avec un drapeau, la détection et la décision sont séparées. La tâche dit seulement « c'est arrivé »; c'est l'état actif qui décide de ce que ça veut dire.

!!! warning "Attention!"
    Un drapeau reste levé tant qu'aucun état ne le consomme. Si un événement n'est pas utilisé dans l'état actif, il peut déclencher une transition plus tard, à un moment inattendu. Si ça pose problème, remettez le drapeau à `false` dans le bloc d'**entrée** de l'état.

---

## La structure du programme

La `loop()` ne fait qu'orchestrer. Elle ne contient jamais de `delay()`.

```cpp
unsigned long currentTime = 0;

void loop() {
  currentTime = millis();

  // 1. Les tâches lisent les capteurs et mettent les données à jour
  distance = distanceTask(currentTime);
  affichageTask(currentTime);

  // 2. L'état actif réagit
  stateManager(currentTime);
}
```

Vous trouverez le modèle complet dans le dépôt du cours : [modele_fsm.ino](https://github.com/nbourre/1SX_robotique/blob/master/autres/modele_fsm/modele_fsm.ino){target="_blank"}.

---

# Mise en pratique : Robot Ranger

Le robot possède un anneau de 12 DELs RGB. Nous allons l'utiliser pour réaliser une machine à états.

## Faire un « clic » sans bouton

Il n'y a pas de bouton sur le robot. Nous allons donc lever nos **drapeaux** de deux façons :

- **Avec le capteur de distance** : si la main reste à moins de 10 cm du capteur pendant 1 seconde, c'est un clic. Il faut retirer la main avant de pouvoir faire un autre clic.
- **Avec le port série** : la réception du caractère `1` est un clic, et celle du caractère `2` est un double clic.

On a donc deux drapeaux : `clicDetecte` et `doubleClicDetecte`. Les tâches les lèvent et l'état actif les consomme dans ses transitions. La `loop()`, elle, ne touche jamais aux drapeaux.

```cpp
// Drapeaux d'événements : levés par les tâches, consommés par les états
bool clicDetecte = false;
bool doubleClicDetecte = false;

void loop() {
  currentTime = millis();

  // 1. Les tâches lisent les capteurs et lèvent les drapeaux
  distance = distanceTask(currentTime);
  clicDistanceTask(currentTime);
  serialTask(currentTime);

  // 2. L'état actif réagit aux drapeaux et les consomme
  stateManager(currentTime);
}
```

Voici les tâches qui lèvent les drapeaux. Remarquez qu'aucune d'elles ne change l'état ou n'allume l'anneau.

```cpp
MeUltrasonicSensor ultraSensor(PORT_10);  // Adaptez le port selon votre branchement

int distance = 400;

// Tâche avec retour : lecture du capteur de distance
int distanceTask(unsigned long ct) {
  static unsigned long lastTime = 0;
  const int rate = 100;
  static int lastResult = 400;

  if (ct - lastTime < rate) return lastResult;

  lastTime = ct;

  lastResult = ultraSensor.distanceCm();

  return lastResult;
}

// Tâche qui transforme la distance en « clic »
void clicDistanceTask(unsigned long ct) {
  static bool mainPresente = false;
  static bool clicEnvoye = false;
  static unsigned long debutPresence = 0;

  if (distance > 0 && distance < SEUIL_CLIC_CM) {
    if (!mainPresente) {
      mainPresente = true;
      clicEnvoye = false;
      debutPresence = ct;
    }

    if (!clicEnvoye && ct - debutPresence >= DUREE_CLIC) {
      clicDetecte = true;
      clicEnvoye = true;
    }
  } else {
    mainPresente = false;
  }
}

// Tâche de lecture du port série
// '1' : clic, '2' : double clic
void serialTask(unsigned long ct) {
  if (!Serial.available()) return;

  char c = Serial.read();

  if (c == '1') clicDetecte = true;
  else if (c == '2') doubleClicDetecte = true;
}
```

**Question :** dans `clicDistanceTask`, à quoi sert la variable `clicEnvoye`? Que se passerait-il sans elle si on laisse la main devant le capteur pendant 5 secondes?

---

## Exercice 1 : Allumer l'anneau

Nous souhaitons démarrer avec tout éteint et que chaque clic allume un segment de plus de l'anneau :

- Premier clic : le segment vert s'allume
- Deuxième clic : le segment vert reste allumé et on allume le jaune
- Troisième clic : le segment orange s'allume en plus
- Quatrième clic : le segment rouge s'allume en plus
- Cinquième clic : tout s'éteint

On peut décrire cette machine ainsi.

Les états :

| `REPOS` | `ETAT_V` | `ETAT_VJ` | `ETAT_VJO` | `ETAT_VJOR` |
|:---:|:---:|:---:|:---:|:---:|
| ![REPOS](assets/anneau_repos.png){ width="140" } | ![ETAT_V](assets/anneau_v.png){ width="140" } | ![ETAT_VJ](assets/anneau_vj.png){ width="140" } | ![ETAT_VJO](assets/anneau_vjo.png){ width="140" } | ![ETAT_VJOR](assets/anneau_vjor.png){ width="140" } |
| Tout éteint | Vert | Vert et jaune | Vert, jaune et orange | Vert, jaune, orange et rouge |

Chaque segment contient 3 DELs. Sur le module, les DELs sont numérotées de 1 à 12 dans le sens horaire, en partant du haut. Attention : avec `setColorAt()`, l'index 0 n'est **pas** la DEL du haut. Il correspond à la DEL située à **10 h** (la DEL 11 du module), puis les index avancent dans le sens horaire.

| Segment | DELs du module | Index `setColorAt()` |
|---|---|---|
| Vert | 11, 12, 1 | 0, 1, 2 |
| Jaune | 2, 3, 4 | 3, 4, 5 |
| Orange | 5, 6, 7 | 6, 7, 8 |
| Rouge | 8, 9, 10 | 9, 10, 11 |

L'état initial est `REPOS` et l'événement possible est le clic. Voici le diagramme des transitions possibles.

![](assets/fsm_diagram_01.png)

---

Commençons par l'énumération et une fonction qui affiche un niveau sur l'anneau. Puisque la couleur des DELs est persistante, on éteint tout l'anneau avant d'allumer les segments.

```cpp
#include <MeAuriga.h>

#define LEDNUM  12
#define LED_PIN 44

#define SEUIL_CLIC_CM 10    // Distance sous laquelle la main est détectée
#define DUREE_CLIC    1000  // Temps (ms) que la main doit rester devant le capteur

enum AppState {REPOS, ETAT_V, ETAT_VJ, ETAT_VJO, ETAT_VJOR};

AppState appState = REPOS;

MeRGBLed led(0, LEDNUM);

// Allume les « niveau » premiers segments de 3 DELs
// 0 : tout éteint, 4 : tout allumé
void afficherNiveau(int niveau) {
  const uint8_t couleurs[4][3] = {
    {0, 127, 0},    // Vert
    {127, 127, 0},  // Jaune
    {127, 50, 0},   // Orange
    {127, 0, 0}     // Rouge
  };

  led.setColor(0, 0, 0);

  for (int segment = 0; segment < niveau; segment++) {
    for (int i = 0; i < 3; i++) {
      led.setColorAt(segment * 3 + i,
                     couleurs[segment][0],
                     couleurs[segment][1],
                     couleurs[segment][2]);
    }
  }

  led.show();
}
```

Voici les deux premiers états. Remarquez que ces états n'ont pas de travail périodique : ils allument l'anneau à l'entrée et attendent que le drapeau `clicDetecte` soit levé.

```cpp
void reposState(unsigned long ct) {
  static bool firstTime = true;

  if (firstTime) {
    Serial.println("Entrée état : REPOS");
    afficherNiveau(0);

    firstTime = false;
    return;
  }

  bool exiting = false;
  AppState prochainEtat = REPOS;

  bool transitionClic = clicDetecte;

  if (transitionClic) {
    clicDetecte = false;  // On consomme le drapeau
    prochainEtat = ETAT_V;
    exiting = true;
  }

  if (exiting) {
    Serial.println("Sortie état : REPOS");
    firstTime = true;
    appState = prochainEtat;
  }
}

void vState(unsigned long ct) {
  static bool firstTime = true;

  if (firstTime) {
    Serial.println("Entrée état : V");
    afficherNiveau(1);

    firstTime = false;
    return;
  }

  bool exiting = false;
  AppState prochainEtat = ETAT_V;

  bool transitionClic = clicDetecte;

  if (transitionClic) {
    clicDetecte = false;  // On consomme le drapeau
    prochainEtat = ETAT_VJ;
    exiting = true;
  }

  if (exiting) {
    Serial.println("Sortie état : V");
    firstTime = true;
    appState = prochainEtat;
  }
}
```

**À faire :**

1. Écrivez les fonctions `vjState`, `vjoState` et `vjorState`.
2. Écrivez la fonction `stateManager()`.
3. Dans le `setup()`, initialisez le port série à 115200 et configurez la broche de l'anneau avec `led.setpin(LED_PIN)`.
4. Testez avec votre main devant le capteur, puis avec le moniteur série.

!!! tip "Astuce"
    Grâce aux messages « Entrée état » et « Sortie état », le moniteur série vous montre exactement le chemin parcouru dans le diagramme. C'est votre meilleur outil de débogage.

---

## Exercice 2 : Le double clic

C'est bien d'augmenter la luminosité petit à petit, mais il y a des gens pressés sur terre. On nous demande maintenant qu'un double clic (caractère `2` dans le moniteur série) :

- allume tous les segments s'ils ne sont pas déjà tous allumés;
- éteigne tout si tout était allumé.

On a un nouvel événement à prendre en compte, le double clic. Il génère de nouvelles transitions : de tous les états sauf `ETAT_VJOR` vers `ETAT_VJOR`, et de `ETAT_VJOR` vers `REPOS`.

![](assets/fsm_diagram_02.png)

Ces nouvelles transitions s'ajoutent aux anciennes.

---

Avec notre modèle, on n'a qu'à ajouter une transition dans chaque état. Le bloc de sortie, lui, ne change pas. Par exemple, dans `vState` :

```cpp
  bool exiting = false;
  AppState prochainEtat = ETAT_V;

  bool transitionClic = clicDetecte;

  if (transitionClic) {
    clicDetecte = false;  // On consomme le drapeau
    prochainEtat = ETAT_VJ;
    exiting = true;
  }

  // Nouvelle transition
  bool transitionDoubleClic = doubleClicDetecte;

  if (transitionDoubleClic) {
    doubleClicDetecte = false;  // On consomme le drapeau
    prochainEtat = ETAT_VJOR;
    exiting = true;
  }

  if (exiting) {
    Serial.println("Sortie état : V");
    firstTime = true;
    appState = prochainEtat;
  }
```

**À faire :** ajoutez la transition du double clic dans tous les états.

**Question :** dans `ETAT_VJOR`, le clic et le double clic mènent tous les deux à `REPOS`. Pourquoi est-il préférable de garder deux transitions séparées plutôt que d'écrire `if (clicDetecte || doubleClicDetecte)`? Indice : que deviendrait le drapeau qui n'a pas été remis à `false`?

---

## Exercice 3 : La minuterie

On nous demande maintenant d'être économe : « Si l'anneau est allumé plus de 15 secondes sans action de la part de l'utilisateur, alors tout éteindre. »

Il s'agit d'un nouveau type d'événement : le **temps qui passe**. Il génère une transition de tous les états, sauf `REPOS`, vers `REPOS`.

![](assets/fsm_diagram_03.png)

Ces nouvelles transitions s'ajoutent aux anciennes.

---

On ne peut bien sûr pas mettre de `delay(15000)` dans le code, sinon le robot ne réagirait plus aux clics. On ne doit pas bloquer le code!

Remarquez que chaque action de l'utilisateur fait changer d'état. Ainsi, « 15 secondes sans action » revient à dire « 15 secondes dans le même état ». C'est exactement ce à quoi sert le bloc d'**entrée** : on y mémorise le moment où l'on est entré dans l'état.

```cpp
#define DELAI_INACTIVITE 15000  // Temps (ms) sans action avant de tout éteindre

void vState(unsigned long ct) {
  static bool firstTime = true;
  static unsigned long tempsEntree = 0;

  if (firstTime) {
    Serial.println("Entrée état : V");
    afficherNiveau(1);
    tempsEntree = ct;  // On mémorise l'heure d'entrée

    firstTime = false;
    return;
  }

  bool exiting = false;
  AppState prochainEtat = ETAT_V;

  bool transitionClic = clicDetecte;

  if (transitionClic) {
    clicDetecte = false;  // On consomme le drapeau
    prochainEtat = ETAT_VJ;
    exiting = true;
  }

  bool transitionDoubleClic = doubleClicDetecte;

  if (transitionDoubleClic) {
    doubleClicDetecte = false;  // On consomme le drapeau
    prochainEtat = ETAT_VJOR;
    exiting = true;
  }

  // Nouvelle transition : délai expiré
  bool transitionDelai = ct - tempsEntree >= DELAI_INACTIVITE;

  if (transitionDelai) {
    prochainEtat = REPOS;
    exiting = true;
  }

  if (exiting) {
    Serial.println("Sortie état : V");
    firstTime = true;
    appState = prochainEtat;
  }
}
```

**À faire :** ajoutez la minuterie dans `vjState`, `vjoState` et `vjorState`.

---

## Code final

Ce code correspond à l'ensemble du diagramme d'états.

![](assets/fsm_diagram_04.png)

Même si le diagramme semble compliqué, le code ne l'est pas. Chaque état est une fonction indépendante et chaque nouvelle exigence s'est traduite par une transition de plus. C'est ce qui rend cette structure saine et évolutive.

<details markdown="1"><summary>Cliquez pour voir le code final</summary>

```cpp
#include <MeAuriga.h>

#define LEDNUM  12
#define LED_PIN 44

#define SEUIL_CLIC_CM    10     // Distance sous laquelle la main est détectée
#define DUREE_CLIC       1000   // Temps (ms) que la main doit rester devant le capteur
#define DELAI_INACTIVITE 15000  // Temps (ms) sans action avant de tout éteindre

// La liste des états possibles du système
enum AppState {REPOS, ETAT_V, ETAT_VJ, ETAT_VJO, ETAT_VJOR};

AppState appState = REPOS;

MeRGBLed led(0, LEDNUM);
MeUltrasonicSensor ultraSensor(PORT_10);  // Adaptez le port selon votre branchement

unsigned long currentTime = 0;
int distance = 400;

// Drapeaux d'événements : levés par les tâches, consommés par les états
bool clicDetecte = false;
bool doubleClicDetecte = false;

#pragma region Affichage

// Allume les « niveau » premiers segments de 3 DELs
// 0 : tout éteint, 4 : tout allumé
void afficherNiveau(int niveau) {
  const uint8_t couleurs[4][3] = {
    {0, 127, 0},    // Vert
    {127, 127, 0},  // Jaune
    {127, 50, 0},   // Orange
    {127, 0, 0}     // Rouge
  };

  led.setColor(0, 0, 0);

  for (int segment = 0; segment < niveau; segment++) {
    for (int i = 0; i < 3; i++) {
      led.setColorAt(segment * 3 + i,
                     couleurs[segment][0],
                     couleurs[segment][1],
                     couleurs[segment][2]);
    }
  }

  led.show();
}

#pragma endregion

#pragma region Tâches

// Tâche avec retour : lecture du capteur de distance
int distanceTask(unsigned long ct) {
  static unsigned long lastTime = 0;
  const int rate = 100;
  static int lastResult = 400;

  if (ct - lastTime < rate) return lastResult;

  lastTime = ct;

  lastResult = ultraSensor.distanceCm();

  return lastResult;
}

// Tâche qui transforme la distance en « clic »
// Clic : la main reste à moins de SEUIL_CLIC_CM pendant DUREE_CLIC
// Il faut retirer la main pour pouvoir faire un autre clic
void clicDistanceTask(unsigned long ct) {
  static bool mainPresente = false;
  static bool clicEnvoye = false;
  static unsigned long debutPresence = 0;

  if (distance > 0 && distance < SEUIL_CLIC_CM) {
    if (!mainPresente) {
      mainPresente = true;
      clicEnvoye = false;
      debutPresence = ct;
    }

    if (!clicEnvoye && ct - debutPresence >= DUREE_CLIC) {
      clicDetecte = true;
      clicEnvoye = true;
    }
  } else {
    mainPresente = false;
  }
}

// Tâche de lecture du port série
// '1' : clic, '2' : double clic
void serialTask(unsigned long ct) {
  if (!Serial.available()) return;

  char c = Serial.read();

  if (c == '1') clicDetecte = true;
  else if (c == '2') doubleClicDetecte = true;
}

#pragma endregion

#pragma region États

void reposState(unsigned long ct) {
  static bool firstTime = true;

  if (firstTime) {
    Serial.println("Entrée état : REPOS");
    afficherNiveau(0);

    firstTime = false;
    return;
  }

  bool exiting = false;
  AppState prochainEtat = REPOS;

  bool transitionClic = clicDetecte;

  if (transitionClic) {
    clicDetecte = false;  // On consomme le drapeau
    prochainEtat = ETAT_V;
    exiting = true;
  }

  bool transitionDoubleClic = doubleClicDetecte;

  if (transitionDoubleClic) {
    doubleClicDetecte = false;  // On consomme le drapeau
    prochainEtat = ETAT_VJOR;
    exiting = true;
  }

  if (exiting) {
    Serial.println("Sortie état : REPOS");
    firstTime = true;
    appState = prochainEtat;
  }
}

void vState(unsigned long ct) {
  static bool firstTime = true;
  static unsigned long tempsEntree = 0;

  if (firstTime) {
    Serial.println("Entrée état : V");
    afficherNiveau(1);
    tempsEntree = ct;

    firstTime = false;
    return;
  }

  bool exiting = false;
  AppState prochainEtat = ETAT_V;

  bool transitionClic = clicDetecte;

  if (transitionClic) {
    clicDetecte = false;  // On consomme le drapeau
    prochainEtat = ETAT_VJ;
    exiting = true;
  }

  bool transitionDoubleClic = doubleClicDetecte;

  if (transitionDoubleClic) {
    doubleClicDetecte = false;  // On consomme le drapeau
    prochainEtat = ETAT_VJOR;
    exiting = true;
  }

  bool transitionDelai = ct - tempsEntree >= DELAI_INACTIVITE;

  if (transitionDelai) {
    prochainEtat = REPOS;
    exiting = true;
  }

  if (exiting) {
    Serial.println("Sortie état : V");
    firstTime = true;
    appState = prochainEtat;
  }
}

void vjState(unsigned long ct) {
  static bool firstTime = true;
  static unsigned long tempsEntree = 0;

  if (firstTime) {
    Serial.println("Entrée état : VJ");
    afficherNiveau(2);
    tempsEntree = ct;

    firstTime = false;
    return;
  }

  bool exiting = false;
  AppState prochainEtat = ETAT_VJ;

  bool transitionClic = clicDetecte;

  if (transitionClic) {
    clicDetecte = false;  // On consomme le drapeau
    prochainEtat = ETAT_VJO;
    exiting = true;
  }

  bool transitionDoubleClic = doubleClicDetecte;

  if (transitionDoubleClic) {
    doubleClicDetecte = false;  // On consomme le drapeau
    prochainEtat = ETAT_VJOR;
    exiting = true;
  }

  bool transitionDelai = ct - tempsEntree >= DELAI_INACTIVITE;

  if (transitionDelai) {
    prochainEtat = REPOS;
    exiting = true;
  }

  if (exiting) {
    Serial.println("Sortie état : VJ");
    firstTime = true;
    appState = prochainEtat;
  }
}

void vjoState(unsigned long ct) {
  static bool firstTime = true;
  static unsigned long tempsEntree = 0;

  if (firstTime) {
    Serial.println("Entrée état : VJO");
    afficherNiveau(3);
    tempsEntree = ct;

    firstTime = false;
    return;
  }

  bool exiting = false;
  AppState prochainEtat = ETAT_VJO;

  bool transitionClic = clicDetecte;

  if (transitionClic) {
    clicDetecte = false;  // On consomme le drapeau
    prochainEtat = ETAT_VJOR;
    exiting = true;
  }

  bool transitionDoubleClic = doubleClicDetecte;

  if (transitionDoubleClic) {
    doubleClicDetecte = false;  // On consomme le drapeau
    prochainEtat = ETAT_VJOR;
    exiting = true;
  }

  bool transitionDelai = ct - tempsEntree >= DELAI_INACTIVITE;

  if (transitionDelai) {
    prochainEtat = REPOS;
    exiting = true;
  }

  if (exiting) {
    Serial.println("Sortie état : VJO");
    firstTime = true;
    appState = prochainEtat;
  }
}

void vjorState(unsigned long ct) {
  static bool firstTime = true;
  static unsigned long tempsEntree = 0;

  if (firstTime) {
    Serial.println("Entrée état : VJOR");
    afficherNiveau(4);
    tempsEntree = ct;

    firstTime = false;
    return;
  }

  bool exiting = false;
  AppState prochainEtat = ETAT_VJOR;

  bool transitionClic = clicDetecte;

  if (transitionClic) {
    clicDetecte = false;  // On consomme le drapeau
    prochainEtat = REPOS;
    exiting = true;
  }

  bool transitionDoubleClic = doubleClicDetecte;

  if (transitionDoubleClic) {
    doubleClicDetecte = false;  // On consomme le drapeau
    prochainEtat = REPOS;
    exiting = true;
  }

  bool transitionDelai = ct - tempsEntree >= DELAI_INACTIVITE;

  if (transitionDelai) {
    prochainEtat = REPOS;
    exiting = true;
  }

  if (exiting) {
    Serial.println("Sortie état : VJOR");
    firstTime = true;
    appState = prochainEtat;
  }
}

#pragma endregion

void stateManager(unsigned long ct) {
  switch (appState) {
    case REPOS:
      reposState(ct);
      break;
    case ETAT_V:
      vState(ct);
      break;
    case ETAT_VJ:
      vjState(ct);
      break;
    case ETAT_VJO:
      vjoState(ct);
      break;
    case ETAT_VJOR:
      vjorState(ct);
      break;
  }
}

#pragma region setup-loop

void setup() {
  Serial.begin(115200);
  led.setpin(LED_PIN);
}

void loop() {
  currentTime = millis();

  // 1. Les tâches lisent les capteurs et lèvent les drapeaux
  distance = distanceTask(currentTime);
  clicDistanceTask(currentTime);
  serialTask(currentTime);

  // 2. L'état actif réagit aux drapeaux et les consomme
  stateManager(currentTime);
}

#pragma endregion
```

</details>

---

# Références

- [Modèle FSM du cours](https://github.com/nbourre/1SX_robotique/blob/master/autres/modele_fsm/modele_fsm.ino){target="_blank"}
- [Modèle de base états et tâches](https://github.com/nbourre/1SX_robotique/blob/master/modele_base_etat_tache/modele_base_etat_tache.ino){target="_blank"}
- [Billet sur la programmation d'automate fini/machine à état fini](https://forum.arduino.cc/t/programmation-automate-fini-machine-a-etat/452532){target="_blank"}, qui a inspiré les exercices
