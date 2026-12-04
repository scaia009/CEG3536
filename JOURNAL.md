# JOURNAL.md — Journal d'équipe, CEG 3536, projet final (automne 2026)

Équipe : `Simon Boisvert`, `Samuel Caiado`, `Tristan Larabie` et `Hassan Hashish` — Section : `A02` — Dépôt Git : `https://github.com/scaia009/CEG3536/tree/Projet`
— Variante L4-A attribuée : `0` — Journal du laboratoire 3 : `JOURNAL_Lab3.md`

# Partie I

## Partie I — Rôles et rotation

| Séance | Réalise | Valide | Pilote I²C écrit par chacun | Pilote SPI ou routine assembleur de chacun |
|---|---|---|---|---|
| Séance 1 | `Simon Boisvert` / `Tristan Larabie` | `Samuel Caiado` / `Hassan Hashish` | • **Simon** : Bus I²C (`i2c_scan`, init) & Extenseurs (DEL/SW)<br>• **Samuel** : Écran LCD & Rétroéclairage RGB | • **Simon** : Routine ASM de délai/timing ou `trame_xor8`<br>• **Samuel** : Routine ASM d'écriture/conversion LCD |
| Entre les séances | `Samuel Caiado` / `Hassan Hashish` | `Simon Boisvert` / `Tristan Larabie` | • **Tristan** : TouchPad (MPR121, seuils, électrodes)<br>• **Hassan** : Capteur environnemental (I²C/SPI) | • **Tristan** : Gestionnaire d'interruption THI / garde Touch En<br>• **Hassan** : Pilote SPI du capteur environnemental |
| Séance 2 | `Samuel Caiado` / `Hassan Hashish` | `Simon Boisvert` / `Tristan Larabie` | Intégration et débogage croisé des pilotes I²C (L4-A) | Intégration PIR, télémétrie et tests croisés T1–T10 |

## Partie I — Calculs préalables

| Grandeur | Formule | Valeur | Vérifiée par |
|---|---|---|---|
| Pas de l'horloge I²C | (PRESC + 1) / 4 MHz | 250 ns, PRESC=0 | T1 |
| SCL bas / SCL haut | (SCLL + 1) × pas / (SCLH + 1) × pas |5,00 µs / 4,00 µs SCLL=19, SCLH=15  | T1 |
| Fréquence SCL (avec les délais de synchronisation) |1 / période SCL; donc soit 5,00 µs ou 4,00 µs |90 à 100 kHz attendu  | T1 |
| `TIMINGR` retenu |PRESC=0, SCLDEL=4, SDADEL=2, SCLH=15, SCLL=19 | 0x00420F13 | T1 |
| Durée d'une écriture de deux octets de données | 27 bits / fréquence SCL | 290 µs | T1 (DWT) |
| Débit SPI | PCLK2 / 2^(BR + 1) |BR=001, PCLK2 à 4 MHz donc 1 MHz | T7 |
| Pire cas de réécriture du LCD | 32 caractères × (position + caractère) × 1 tick |64 transactions / 64 ticks  | T3 |
| Transactions I²C par seconde au repos |À compter avec i2c_transactions() pendant une fenêtre mesurée | 0,45ms  | T10 |

## Partie I — Relevés des modules

| Module | Relevé | Valeur | Preuve (fichier) |
|---|---|---|---|
| Bus I²C | Adresses trouvées par `i2c_scan` |2D, 38, 39, 3E, 5A | Voir fichier preuve |
| Bus I²C | `GPIOF->IDR` bits 0 et 1 au repos ; `I2C2->ISR` après une transaction |	PF0=1, PF1=1; TXE=1, BUSY=0  | Voir fichier preuve |
| Extenseur des DEL | Octet écrit pour allumer Y1 seule ; R4 seule |0xFE pour Y1; 0x7F pour R4  | Voir fichier preuve |
| Extenseur des commutateurs | Octet lu au repos ; SW1 enfoncé ; SW8 enfoncé |0xFF; 0xFE; 0x7F  | Voir fichier preuve |
| LCD | Octets de commande confirmés (fonction, allumage, effacement, mode) |0x28, 0x0C, 0x01, 0x06  | Voir fichier preuve |
| Rétroéclairage | Registres rouge / vert / bleu confirmés |0x01 = rouge, 0x02 = vert, 0x03 = bleu  | Voir fichier preuve |
| TouchPad | Front actif de THI ; `0x5E` relu après `tp_init` ; deux seuils relus | 0x5E=0x8C  | Voir fichier preuve |
| Capteur environnemental | Identifiant lu ; page utilisée pour chaque registre |0x61; page 0 : registres 0x80–0xFF; page 1 : 0x00–0x7F  | Voir fichier preuve |
| Capteur environnemental | Température / humidité / pression au repos ; écart avec le capteur analogique |23,4 °C / 45,2 % / 1003,2 hPa;  0,7  | Voir fichier preuve |
| PIR | Durée du niveau haut ; `pir_t_ms` de deux fronts successifs |Filtrage logiciel de 50 ms entre fronts; horodatage pir_t_ms mémorisé à chaque front accepté  | Voir fichier preuve |

Table des touches (électrode → touche), relevée au débogueur :

| Électrode | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Touche |0  |1  |2  |3  |4  |5  |6  |7  |8  |9  |FN  |Next  |

## Partie I — Essais hôte (E11)

| Plateforme | Compilateur et version | `test_evq` (réussis / échecs) | `test_tableau` (réussis / échecs) | Date et validation Git |
|---|---|---|---|---|
| Windows | gcc | 10 reussis  | 7 reussis | 11/27/2026 |
| Linux | gcc 11.4.0  | 10 reussis| 7 resussis  |11/27/2026  |
| STM32 (cible) | arm-none-eabi-gcc | commande `q` : 0 echecs| commande `f` : 0 echecs| 11/27/2026 |

Cas ajoutés à `tableau_test.c` (au-delà des 6 fournis) :

| Cas | Description | Résultat |
|---|---|---|
| 7 | formatage d'une température négative ou vitesse à 4 chiffres | Succes  |

## Partie I — Banc de `trame_xor8` (T9)

| Cas | Attendu | Obtenu | Verdict |
|---|---|---|---|
| Chaîne vide | 0x00 |0x00  | Succes |
| « A » | 0x41 | 0x41 | Succes |
| « T,0 » | 0x48 |0x48  | Succes |
| « 123456789 » | 0x31 |123456789  | Succes |
| Octets 0x00 à 0xFF | 0x00 |0x00  | Succes |

## Partie I — Journal des séances

### Séance 1 — `20 novembre 2026` — réalise : `Simon Boisvert` et `Tristan Larabie` / valide : `Samuel Caiado` et `Hassan Hashish`
- Objectifs : mettre en place le bus I²C2, les extenseurs, l'afficheur, le TouchPad, le capteur SPI et la télémétrie (E1 à E10).
- Fait : pilotes i2c.c, ioexp.c, lcd.c, touchpad.c, spi.c, env.c; boucle principale et télémétrie présentes. La télémétrie utilise LPUART1 à 115 200 bauds, 8N1, trames à 5 Hz avec XOR.
- Décisions (découpage, répartition du bus, format des lignes) : I²C2 pour les modules aux adresses 0x2D, 0x38, 0x39, 0x3E et 0x5A; SPI1 pour le BME680; une transaction I²C par appel de lcd_step; aucun accès I²C depuis les interruptions.
- Difficultés et solutions : Difficultes a comprendre d'abord comment obtenir certaine preuves. Nous avons pas pu solutionner durant cette seance et donc ont poursuit a la prochaine afec la finalisation des essais. 
- Mesures : Touch EN, monte en valeur a chaque appuie de son bouton, voir T2. 
- Validations Git : Hassan Hashish

### Entre les séances — travail sur hôte
- Fait (tableau.c, test_tableau, fsm.c, lecture de l4a_defaut.c) : tableau.c formate deux lignes de 16 caractères; six cas d'autotest fournis. fsm.c gère ARRÊT, MARCHE_AVANT, MARCHE_ARRIÈRE, ARRÊT_URGENCE et ARRÊT_ÉVÉNEMENT.
- Validations Git : Samuel Caiado

### Séance 2 — `27 novembre 2026` — réalise : `Samuel Caiado` et `Hassan Hashish` / valide : `Simon Boisvert` et `Tristan Larabie`
- Objectifs : terminer les validations T1 à T10, effectuer le diagnostic L4-A et préparer la démonstration.
- Fait : intégration des extenseurs, LCD/RVB, TouchPad, PIR, BME680, états et télémétrie; commande série d pour simuler l'absence du LCD pendant 2 s; commande i pour refaire le balayage I²C.
- Décisions : les gestionnaires d'interruption lèvent des drapeaux/horodatages; les transactions I²C sont effectuées dans la boucle principale.
- Difficultés et solutions : touchpad.c etait d'abord mal faite et pas bien configurer a la carte. La touche 1 sortait comme etant la touche 2 et donc nos sortie etait erroner. 
- Mesures (capteur, PIR, télémétrie, L4-A) : valeur de temperateur etant 23,4 °C / humidite 45,2 % / et pression 1003,2 hPa sur le LCD.  
- Validations Git : Tristan Larabie

## Partie I — Composante L4-A : diagnostic d'un défaut TouchPad/I²C

Variante : `<0>` — validation Git de la version défectueuse : — de la version corrigée :

1. Symptôme (attendu, observé, conditions de reproduction) :
comportement attendu : les 12 électrodes doivent pouvoir être lues; un nouvel appui isolé doit être détecté et traduit en code de touche;
Observer: les 12 électrodes peuvent être lues; un nouvel appui isolé est détecté et traduit en code de touche;
conditions exactes : démarrage, TouchPad autorisé/verrouillé, touche utilisée, appui simple/maintenu/simultané, nombre de répétitions et résultat.

3. Hypothèses, classées avant toute mesure :

| Rang | Hypothèse | Niveau (lignes et broches / adressage et protocole / configuration du composant / interruption et garde) | Ce qu'on observerait si elle était vraie |
|---|---|---|---|
| 1 | 	Une anomalie de ligne/broche ou de configuration GPIO empêche la communication I²C avec le TouchPad | Lignes du bus et configuration des broches |	Observer PF0/PF1 dans GPIOF->IDR, vérifier la configuration GPIO et l'état BUSY/erreurs I²C; un niveau bloqué ou une erreur de bus appuierait cette piste. |
| 2 | 	L'adresse utilisée ou la transaction I²C est incorrecte au moment de la lecture/écriture |Adressage et protocole  |i2c_scan doit détecter 0x5A; I2C2->ISR et I2C2->CR2 au moment d'un échec aideront à distinguer NACK, erreur de bus et transaction mal formée. Le code de variante 0 utilise bien 0x5A, donc cette piste n'est pas suggérée par le tableau de paramètres, mais reste à vérifier sur le bus réel. |
| 3 | 	La demande d'interruption THI n'est pas traitée correctement ou le drapeau logiciel n'est pas consommé |Interruption et garde logicielle  |Vérifier thi_flag, la configuration et les drapeaux EXTI6 (IMR1, RTSR1, FTSR1, RPR1, FPR1), puis comparer l'état lu par polling à l'état obtenu après interruption. |

3. Mesures :

| Hypothèse visée | Mesure (registre, balayage, relecture, compteur) | Résultat | Preuve (fichier) |
|---|---|---|---|
| Adresse | 	Résultat de i2c_scan; confirmer la présence de 0x5A | La capture T1 montre 0x5A dans le balayage général |Voir fichier preuves  |

4. Essai discriminant — prédiction écrite **avant** l'essai (date et heure) : exécuter la variante 0, lire le registre 0x5E immédiatement après l4a_tp_init, puis comparer le résultat à une version corrigée où seule la valeur d'activation est modifiée de 0x80 à 0x8C. Garder les autres réglages identiques pour isoler l'effet de ce changement. Répéter les lectures d'état 0x00/0x01 avec une électrode connue.

   Résultat de l'essai : L'essai etait un succes

5. Interprétation (hypothèses écartées, hypothèse retenue, pourquoi) : l'activation incorrecte est l'hypothèse principale; la configuration incomplète des filtres (0x2B à 0x35 au lieu de 0x2B à 0x40) est une deuxième piste.

6. Correction et non-régression (les 12 touches, la garde Touch En) : remplacer 0x80 par 0x8C, conserver l'activation à la fin de l'initialisation, puis compléter les filtres avec les valeurs officielles de la documentation MPR121.

7. Conclusion et limites (ce qui est démontré, ce qui est supposé, ce qui reste à vérifier) :
La variante attribuée est confirmée : 0. La lecture de l4a_defaut.c confirme deux différences avec les étapes de référence documentées dans le squelette touchpad.c : activation finale 0x5E=0x80 au lieu de 0x8C, et écriture de 11 filtres seulement (0x2B–`0x35`) au lieu de la plage 0x2B–`0x40`. L'adresse 0x5A, la réinitialisation, l'arrêt préalable, les seuils 12/6, l'ordre d'activation et le rang des octets d'état concordent avec les indications du squelette.

La cause réelle du mauvais fonctionnement n'est toutefois pas encore démontrée. Il manque les mesures PF0/PF1, I2C2->ISR/CR2, les relectures des registres du contrôleur, thi_flag et EXTI6, ainsi que l'essai discriminant avant/après et la non-régression T4 sur la version corrigée. Les captures T4 disponibles attestent de traces d'événements tactiles, mais ne suffisent pas à prouver à elles seules la cause du défaut L4-A.

## Partie I — Table des états et des priorités (en vue du jalon J3)

| État | Événement (par priorité décroissante) | Condition | État suivant | Sorties (moteur, DEL, avertisseur, LCD) |
|---|---|---|---|---|
| ARRÊT |	EV_ESTOP; EV_USER; défaut / obstacle / feu |E-Stop toujours prioritaire; EV_USER accepté si aucun drapeau obstacle/feu/défaut |ARRÊT_URGENCE; MARCHE_AVANT ou MARCHE_ARRIÈRE; ARRÊT_ÉVÉNEMENT |Moteur arrêté; DEL selon mode/cause; buzzer selon état |
| MARCHE_AVANT |	EV_ESTOP; défaut; obstacle/PIR; feu; EV_USER |EV_USER arrête; priorités sécurité appliquées dans priorites() |ARRÊT_URGENCE; ARRÊT_ÉVÉNEMENT; ARRÊT |PWM en rampe; direction avant; DEL d'état |
| MARCHE_ARRIÈRE |	EV_ESTOP; défaut; obstacle/PIR; feu; EV_USER |Même logique que marche avant |ARRÊT_URGENCE; ARRÊT_ÉVÉNEMENT; ARRÊT |PWM en rampe; direction arrière; DEL d'état |
| ARRÊT_URGENCE |	EV_ESTOP; EV_TOUCH / touche FN |Acquittement seulement lorsque le bouton E-Stop est relâché; aucune reprise automatique |ARRÊT_URGENCE ou ARRÊT |	Moteur/PWM à 0; DEL rouge clignotante; avertisseur continu jusqu'à acquittement |
| ARRÊT_ÉVÉNEMENT |défaut; obstacle/PIR; feu; touche FN |Cause persistante empêche l'acquittement; priorité défaut > obstacle > feu |ARRÊT_ÉVÉNEMENT ou ARRÊT |Moteur arrêté; DEL rouge clignotante; bip périodique sur obstacle |

Priorités des interruptions (valeur, justification) : E-Stop 0; encodeur 1; SysTick 2; PIR 2; THI 3. E-Stop et encodeur sont au-dessus de SysTick; PIR partage le niveau 2; THI est moins prioritaire.

## Partie I — Tableau des essais (T1 à T10)

| Essai | Date | Résultat observé | Verdict | Preuve (fichier) |
|---|---|---|---|---|
| T1 Bus I²C et balayage | 11/20/2026 | 5 adresses, TIMINGR 0x00420F13, NACK propre |Succes  | <img width="445" height="492" alt="image" src="https://github.com/user-attachments/assets/7b9ea7d5-5316-47dc-823e-1621cb9ab06f" /> <img width="681" height="452" alt="image" src="https://github.com/user-attachments/assets/144b03cf-a096-4909-a6d7-15f16943e0f5" /> |
| T2 Extenseurs | 11/20/2026 | DEL actives à 0; commutateurs actifs à 0 |Succes  | <img width="1535" height="912" alt="image" src="https://github.com/user-attachments/assets/a412c20a-8edd-4637-ad1b-cac0b573f0a0" /> <img width="1535" height="907" alt="image" src="https://github.com/user-attachments/assets/ada3c22d-fb70-4e8b-a67c-a5b77c120c0c" /> <img width="1532" height="906" alt="image" src="https://github.com/user-attachments/assets/b3050418-28ae-40ed-a940-a27f3f934327" /> |
| T3 LCD et rétroéclairage |11/20/2026  | commandes 28/0C/01/06; RVB sur registres 01/02/03 |Succes  | Preuve trop grandes, voir IMG1748 et les videos |
| T4 TouchPad et garde | 11/20/2026 |0x5E=0x8C, seuils 12/6, front THI descendant |Succes  |<img width="1535" height="910" alt="image" src="https://github.com/user-attachments/assets/ccaf7b0d-49b7-4d8b-aacd-41372aea215d" /> <img width="1535" height="912" alt="image" src="https://github.com/user-attachments/assets/daf2cd9f-ab7d-4e90-9ba4-d7b9d2ad0399" /> <img width="1522" height="911" alt="image" src="https://github.com/user-attachments/assets/06787e1b-f657-4e20-98ce-77f589fdb3bd" /> |
| T5 Commandes du TouchPad | 11/20/2026 |Plafond 10 à 100 % par touches 1 à 9/0; NEXT change de mode; FN acquitte selon garde |Succes  | Preuve trop grandes, voir videos |
| T6 PIR | 11/27/2026 |PB9 front montant; filtre 50 ms; arrêt sur obstacle et bip toutes les 500 ms  |Succes  |<img width="1535" height="890" alt="image" src="https://github.com/user-attachments/assets/305e117d-b852-4789-b0a0-1ebffcc65829" /> <img width="1535" height="912" alt="image" src="https://github.com/user-attachments/assets/15809d36-68fc-4a9a-8a66-80878bc70275" /> <img width="1532" height="910" alt="image" src="https://github.com/user-attachments/assets/4882dd1f-2fe1-4cd4-b5c2-cb49517f4418" />|
| T7 Capteur environnemental | 11/27/2026 |ID BME680 attendu 0x61; mesure forcée T/H/P  |Succes  | <img width="1535" height="906" alt="image" src="https://github.com/user-attachments/assets/bc296104-3b53-4b94-8764-0be9b989510b" />|
| T8 Événements et priorités | 11/27/2026 |États et causes selon fsm.c; E-Stop prioritaire  |Succes  |Preuve trop grandes, voir IMG1749 et les video  |
| T9 Télémétrie contrôlée | 11/27/2026 |Trames T, E, I terminées par XOR; checksum à vérifier  |Succes  | <img width="1535" height="922" alt="image" src="https://github.com/user-attachments/assets/796a3323-ab01-46e3-993d-4b7df846b564" /> <img width="1535" height="911" alt="image" src="https://github.com/user-attachments/assets/19357b0d-a784-4c96-b1fc-4ca6d04b7616" /> |
| T10 Robustesse et non-régression | 11/27/2026 |Simulation absence LCD 2 s; erreurs comptées puis réécriture à la reprise  |Succes  | <img width="1535" height="917" alt="image" src="https://github.com/user-attachments/assets/b18b2bec-461f-4182-8da5-12e40fa237d7" /> <img width="1532" height="912" alt="image" src="https://github.com/user-attachments/assets/c0745357-b06b-4224-91e5-8e3937ad66a4" /> |


# Partie II

> **Jalon 3 — Partie II (E13 à E22, L5-A à L5-D).** Texte établi à partir du code disponible, des informations de l'équipe fournies et des **40 captures d'écran et photographies transmises**.
>
> **Convention :** « Observé » désigne un résultat visible sur une capture ; « Code » désigne une valeur ou un fonctionnement identifié dans le projet ; « À compléter » désigne une mesure, un commit ou une validation sans preuve suffisante.
>
> Les images sont liées au dossier `preuves/partie_II/` pour être affichées dans GitHub.

## Partie II — Rôles et rotation

| Période | Réalise | Valide | Module sans matériel de chacun | Routine assembleur ou intégration de chacun |
|---|---|---|---|---|
| Entre les séances 1 et 2 | Simon Boisvert / Tristan Larabie | Samuel Caiado / Hassan Hashish | Simon : file d'événements (`evq.c`) et sections critiques ; Samuel : table de transitions et automate (`tableau.c`, `fsm.c`) | Simon : masquage d'interruptions `PRIMASK` (`crit.s`) ; Samuel : adaptation du modèle `automate.py` / cible |
| Séance 2 (24 / 27 nov.) | Samuel Caiado / Hassan Hashish | Simon Boisvert / Tristan Larabie | Tristan : régulateur PI et calcul vitesse (`regul.c`) ; Hassan : trajet et surveillance (`trajet.c`, `surv.c`) | Tristan : calcul en virgule fixe Q16.16 et Q8 ; Hassan : intégration des surveillances thermique et encodeur |
| Jalon J3 (27 nov.) | Simon Boisvert / Samuel Caiado | Tristan Larabie / Hassan Hashish | Validation croisée des modules hôte (`E11`, essais unitaires) | Validation des états et des priorités |
| Entre les séances 2 et 3 | Tristan Larabie / Hassan Hashish | Simon Boisvert / Samuel Caiado | Simon et Samuel : portage Windows/Linux (`L5-C`) ; Tristan et Hassan : `test_trajet`, `test_regul`, `test_surv` | Simon : adaptation hôte (`crit_hote.c`) ; Tristan : calibration `Kp/Ki` |
| Séance 3 (1er / 4 déc.) | Simon Boisvert / Tristan Larabie | Samuel Caiado / Hassan Hashish | Traces `L5-B` et robustesse `L5-A` | Essais T11 à T18 sur le véhicule |
| Démonstration finale (4 / 8 déc.) | Samuel Caiado / Hassan Hashish | Simon Boisvert / Tristan Larabie | Journal et vidéo | Scénarios S1 à S5 et défense technique |

Cette répartition correspond au plan de l'équipe. Les commits individuels devront être confirmés avec l'historique Git.

## Partie II — Calculs préalables

| Grandeur | Formule | Valeur | Vérifiée par |
|---|---|---|---|
| Fronts par fenêtre à 100 tr/min | `100 × 748 / 600` | **124,67 fronts par 100 ms** | T14 |
| Résolution de la vitesse à 100 tr/min | `1 / 124,67` | **0,00802 = 0,802 %** par front, soit 0,802 tr/min | T14 |
| Constante Q16.16 de la fenêtre de 100 ms | `arrondi(600 × 65 536 / 748)` | **52 569** | `projet.h` |
| Fronts du trajet de référence | `105 × 748` | **78 540 fronts** | T13 |
| Durée théorique du trajet, hors arrêts et rampe | `60 × (20/150 + 40/250 + 15/100 + 30/200)` | **35,6 secondes** | T13 |
| Commande initiale du régulateur à 150 tr/min | `150 × 100 / 340` | **44,12 % PWM** | T14 |
| Durée maximale admise du masquage | `200 / (4 × 10⁶)` | **50 µs** | T11 |
| Occupation maximale de la file | `EVQ_CAPACITE` | **32 événements** | T11 |

La durée de 35,6 secondes représente un trajet idéal à vitesse constante. Le temps réel est différent en raison des accélérations, des changements de vitesse et des arrêts.

## Partie II — Automate (L5-B)

| Date / contexte | Version de la table (somme) | Résultat du vérificateur | Erreurs et contre-exemples | Correction |
|---|---|---|---|---|
| Validation Windows du Jalon 3 (date exacte à confirmer) | `automate/automate.json` — **F08C26FE** | **OK : 7 états accessibles, 12 entrées, 84 couples explorés, 7 invariants, 0 erreur, 0 avis** | Aucune erreur sur le modèle du véhicule | Modèle validé et code généré |
| Vérification du contre-exemple fourni | `automate/exemple.json` — **6B6F7E97** | **ÉCHEC volontaire : 1 erreur** | Retour `ALARME → MARCHE` sans acquittement | L'outil détecte une transition qui viole un invariant |

### Invariants imposés et vérifiés

| Invariant | Type | Pourquoi | Résultat |
|---|---|---|---|
| Moteur à 0 dans `INIT`, `PRET`, `ARRET_EVENT`, `ARRET_URGENCE`, `DEFAUT` | Sortie | Garantir un état sûr | OK |
| Aucune reprise directe d'un arrêt ou défaut vers MANUEL ou AUTONOME | Transition interdite | Exiger un acquittement et un nouveau démarrage | OK |
| `ESTOP` toujours prioritaire | Priorité | Arrêter le moteur avant tout autre événement | OK |
| Alarme active implique moteur arrêté | Sortie | Empêcher la propulsion pendant une alarme | OK |
| Un défaut impose l'alarme | Sortie | Signaler les défauts | OK |
| Retour possible vers `PRET` | Retour | Éviter un état bloquant définitif | OK |
| Tous les états sont accessibles | Accessibilité | Vérifier la couverture du modèle | OK |

### Version fautive et contre-exemple

Le fichier `hote/automate/exemple.json` a été utilisé pour démontrer la détection d'un invariant violé. Il s'agit de l'exemple fourni avec l'outil et non d'une ancienne version prouvée de l'automate du véhicule.

Le rapport est conservé dans `hote/automate/rapport_exemple_fautif.txt`.

```text
Invariant violé : aucune reprise sans acquittement

ARRET --SURCHAUFFE--> ALARME --BOUTON--> MARCHE

Entrées : SURCHAUFFE BOUTON

RESULTAT : ECHEC — 1 erreur
```

L'identifiant Git d'une éventuelle version fautive propre à l'équipe reste à ajouter.

**Captures de vérification et du contre-exemple :**

<img src="preuves/partie_II/Lab4.t12.1.png" alt="Contre-exemple de l'automate" width="950">

<img src="preuves/partie_II/Lab4.t12.2.png" alt="Rapport de la version fautive" width="950">

<img src="preuves/partie_II/Lab4.t12.png" alt="Vérification de l'automate" width="950">

### Correspondance entre les événements de la file et les entrées du modèle

La traduction est réalisée dans `fsm.c`.

| Événement ou condition | Entrée du modèle |
|---|---|
| `EV_ESTOP` | `ESTOP` |
| `EV_DEFAUT` | `DEFAUT` |
| `EV_THERMIQUE` au seuil d'arrêt | `THERMIQUE` |
| `EV_PIR` ou SW2 actif en marche | `OBSTACLE` |
| SW1 actif en AUTONOME | `FEU` |
| Fin de trajet / `EV_FIN` | `FIN` |
| `EV_TOUCHE` avec garde d'acquittement satisfaite | `ACQUIT` |
| `EV_USER` en marche | `STOP_USER` |
| `EV_USER` à l'arrêt en MANUEL | `USER_MAN` |
| `EV_USER` à l'arrêt en AUTONOME | `USER_AUT` |
| Ressources correctement initialisées | `INIT_OK` |
| Échec de l'initialisation des ressources | `INIT_KO` |

### Comparaison des traces — T12

| Séquence | Pas exécutés / lignes comparées | Windows | Linux | STM32 |
|---|---|---|---|---|
| `sequence1.txt` | **9 pas / 10 lignes identiques** | OK, 0 écart | À confirmer | `G,echecs=0` observé séparément |
| `sequence2.txt` | **9 pas / 10 lignes identiques** | OK, 0 écart | À confirmer | `G,echecs=0` observé séparément |
| `sequence3.txt` | **8 pas / 9 lignes identiques** | OK, 0 écart | À confirmer | `G,echecs=0` observé séparément |

Les trois comparaisons réalisées sur Windows indiquent zéro différence entre le modèle et le code généré.

Les captures fournies ne prouvent pas encore une comparaison identique sur Linux ou une comparaison pas à pas sur la STM32.

**Captures des essais :**

<img src="preuves/partie_II/Lab4.t12.GOOD.ESSAY.png" alt="Validation de l'automate sans erreur" width="1050">

<img src="preuves/partie_II/Lab4.t12.3.png" alt="Comparaison des traces de l'automate" width="1050">

<img src="preuves/partie_II/Lab4.t12.4.png" alt="Résultats des séquences de l'automate" width="1050">

## Partie II — File d'événements et sections critiques (L5-A)

| Question | Réponse de l'équipe | Preuve |
|---|---|---|
| Producteurs et consommateur | Les producteurs comprennent les interruptions EXTI (E-Stop, PIR, TouchPad), SysTick et l'interruption logicielle de rafale `EXTI15`. Le consommateur est la boucle principale avec `evq_pop()` et `fsm`. | `evq.c`, `crit_test.c`, T11 |
| Instructions dans la section critique | Lecture et modification de `tete`, `queue`, `nombre`, `debordements`, `total`, `max_occupation`, ainsi que copie des événements dans `evq_push` et `evq_pop`. | `evq.c`, `crit.s` |
| Politique de débordement | Quand les 32 places sont occupées, `evq_push` refuse l'événement supplémentaire, incrémente `debordements` et conserve l'intégrité des indices. | `evq.c` |
| Garantie E-Stop et défaut | Les événements prioritaires sont mémorisés séparément lorsque la file est pleine. `evq_pop` traite E-Stop avant le défaut. L'E-Stop coupe également le moteur directement dans son interruption. | `evq.c`, `fsm.c` |
| `crit_autotest` avec commande `c` | **5 vérifications codées**, couvrant notamment le masquage, la restauration et l'imbrication. Les captures montrent `C,echecs=0`. | `crit_test.c`, captures T11 |
| `crit_max_cycles` | **38 cycles** dans les résumés T17 et T18 ; **39 cycles** dans certaines lignes T11. Les valeurs propres à chaque contexte ne sont pas toutes isolées. | Captures T11, T17 et T18 |
| `evq_max` | **2** dans les résumés T17 et T18 ; **3** dans certaines trames T15. Le maximum pendant la rafale n'est pas isolé. | Captures T15, T17 et T18 |
| Rafale `e` | 40 événements sont demandés avec `crit_rafale(ESSAI_RAFALE_N)`. Les nombres exacts acceptés, refusés et consommés restent à relever. | `crit_test.c` |
| Délai E-Stop pendant rafale | L'exigence est un arrêt en **moins de 1 ms**. La mesure DWT correspondante n'est pas fournie. | À mesurer |

Le mécanisme de section critique utilise `PRIMASK` pour masquer temporairement les interruptions et restaurer ensuite leur état initial. Cela permet de protéger les données partagées tout en limitant le temps de masquage.

Le résultat observé de 38 à 39 cycles est inférieur à la limite de 200 cycles.

### Résultat du banc `test_evq`

Le test exécuté sur Windows/MSYS2 indique **11 cas réussis et 0 échec**.

**Captures T11 :**

<img src="preuves/partie_II/Lab4.t11.3.png" alt="Banc test_evq sous Windows" width="1000">

<img src="preuves/partie_II/Lab4T11.1.png" alt="Test des sections critiques" width="1000">

<img src="preuves/partie_II/Lab4t11.png" alt="Autotest de la file d'événements" width="1000">

<img src="preuves/partie_II/Lab4.t11.2.png" alt="Mesures des sections critiques" width="1000">

La commande `q` vérifie la file d'événements, tandis que `c` vérifie les sections critiques.

Un résultat `RESULTAT : OK` de la télémétrie ne remplace pas la mesure du délai entre E-Stop et la commande moteur nulle.

## Partie II — Réglage du régulateur (E17)

Le régulateur de vitesse utilisé est de type PI incrémental. Il est exécuté toutes les **100 ms** et utilise des calculs en virgule fixe Q8.

L'équation utilisée est :

`u = u + Kp(e - e_précédente) + Ki × e`

La commande est limitée entre zéro et le plafond demandé afin de respecter les limitations de vitesse.

### Tableau des essais

| Essai | Kp (Q8) | Ki (Q8) | Consigne (tr/min) | Vitesse mesurée | Erreur (%) | Dépassement | Observation |
|---|---:|---:|---:|---:|---:|---|---|
| Premier passage S1 à 3235 ms | 26 | 26 | 150 | Non évaluée à 2 s | — | — | Segment maintenu moins de 2 secondes |
| Deuxième passage S1 à 8635 ms | 26 | 26 | 150 | **151,6 tr/min** | **+1,1 %** | Non relevé | Conforme à ± 10 % |
| S2 à 15635 ms | 26 | 26 | 250 | **250,3 tr/min** | **+0,1 %** | Non relevé | Conforme à ± 10 % |
| S3 à 25235 ms | 26 | 26 | 100 | **100,3 tr/min** | **+0,3 %** | Non relevé | Conforme à ± 10 % |
| S4 | 26 | 26 | 200 | À compléter | — | — | Mesure à 2 secondes non isolée |

### Gains retenus

**Kp = 26 et Ki = 26 (Q8).**

Ces valeurs correspondent au code disponible. Les résultats observés montrent une erreur inférieure à 10 % pour les segments S1, S2 et S3.

Cependant, les captures ne documentent pas une série d'essais avec plusieurs couples de gains. Une comparaison expérimentale des gains doit être ajoutée si elle a été réalisée par l'équipe.

### Captures T14 — Régulation et trajet

<img src="preuves/partie_II/T14.jpeg" alt="Régulation T14" width="550">

<img src="preuves/partie_II/T14.1.jpeg" alt="Régulation T14 essai 1" width="550">

<img src="preuves/partie_II/T14.2.jpeg" alt="Régulation T14 essai 2" width="550">

<img src="preuves/partie_II/T14.3.jpeg" alt="Régulation T14 essai 3" width="550">

<img src="preuves/partie_II/T14.4.jpeg" alt="Régulation T14 essai 4" width="550">

<img src="preuves/partie_II/T14.5.jpeg" alt="Régulation T14 essai 5" width="550">

### Analyse de la régulation avec la télémétrie

<img src="preuves/partie_II/Lab4t17.1.png" alt="Mesures de vitesse et erreurs PI" width="1050">

## Partie II — Relevés de la partie II

| Essai | Relevé | Valeur ou observation | Preuve |
|---|---|---|---|
| T13 / E16 | Changements de segment | **0 → 1 à 0 tour ; 1 → 2 à 20,3 tours ; 2 → 3 à 60,1 tours**. Des photos montrent aussi la fin à 105 tours. | `Lab4t17.1.png`, `T13.jpeg`, `T13.4.jpeg` |
| T13 / E16 | Reprise après feu rouge | 4 événements présents dans la trace « feu ». La distance précise immédiatement avant et après la reprise reste à isoler. | `Lab4t17.1.png`, photos T13 |
| T14 / E17 | Erreur à 2 secondes | S1 : +1,1 % ; S2 : +0,1 % ; S3 : +0,3 %. S4 non disponible dans le résumé. | `Lab4t17.1.png` |
| T14 / E17 | Abaissement du plafond pendant S2 | Limitation codée et photographies disponibles ; mesure synchronisée de la consigne et de la vitesse à compléter. | `T14.1.jpeg` à `T14.5.jpeg` |
| T15 / E18 | Défaut de sens `s` | Passage à l'état DÉFAUT, code 3, LCD « DEF SENS ». Délai exact non mesuré. | `Lab4.t15.png`, `T15.jpeg` |
| T15 / E18 | Encodeur muet `n` | Passage à l'état DÉFAUT, code 4. Délai exact non mesuré. | `Lab4.t15.1.png`, `T15.1.jpeg` |
| T16 / E19–E20 | Température à 42 °C | `temp_c_x10=420`, plafond ramené à 30 %. | `Lab4.t16.png`, `T16.1.jpeg` |
| T16 / E19–E20 | Température à 52 °C | `temp_c_x10=520`, arrêt thermique et affichage `THERMIQUE`. | `Lab4t16.2.png`, `T16.jpeg` |
| T16 / E19–E20 | Retour à 25 °C et humidité | Captures d'injection disponibles ; seuils et hystérésis à confirmer avec une trace dédiée. | `Lab4.t16.3.png`, `Lab4t16.3.png`, `Labt16.1.png` |
| T17 / E21 | Acquisition « trajet » | **150 trames valides**, 5,07 Hz, 0 événement E, mode 0, segment 0 et vitesse 0. Il s'agit d'une acquisition à l'arrêt. | `Lab4t17.png` |
| T17 / E21 | Acquisition « feu rouge » | **150 trames valides**, 4 événements E, 5,00 Hz, `ticks_perdus=0`, `crit_max_cycles=38`, `RESULTAT : OK`. | `Lab4t17.1.png` |
| T18 / E22 | Initialisation | Cinq modules I²C détectés : `2D`, `38`, `39`, `3E`, `5A`. Les cinq diagnostics affichent 1. Durée INIT non chronométrée. | `Lab4t18.png`, `Lab4t18.1.png` |
| T18 / E22 | État sûr et régularité | **149 trames valides**, 5 Hz, `ticks_perdus=0`, PWM nul à l'arrêt, `RESULTAT : OK`. Le RESET pendant la marche doit encore être documenté spécifiquement. | `Lab4t18.3.png` |
| T18 / E22 | Défaut I²C | LCD « DEF I2C » et valeur interne `erreurs=1736` observées. L'absence du module dès INIT n'est pas démontrée. | `T18.jpeg`, `Lab4t18.2.png` |

### T13 — Preuves photographiques du trajet

Les photographies présentent les différentes étapes du trajet autonome sur le LCD, les segments parcourus et la distance cumulée.

<img src="preuves/partie_II/T13.jpeg" alt="Trajet T13" width="550">

<img src="preuves/partie_II/T13.1.jpeg" alt="Trajet T13 étape 1" width="550">

<img src="preuves/partie_II/T13.2.jpeg" alt="Trajet T13 étape 2" width="550">

<img src="preuves/partie_II/T13.3.jpeg" alt="Trajet T13 étape 3" width="550">

<img src="preuves/partie_II/T13.4.jpeg" alt="Trajet T13 à 105 tours" width="550">

<img src="preuves/partie_II/T13.5.jpeg" alt="Trajet T13 fin" width="550">

### T15 — Défauts d'encodeur et de sens

Les captures montrent les réactions de l'automate lorsqu'un sens incorrect ou un encodeur muet est simulé en mode essai.

<img src="preuves/partie_II/Lab4.t15.png" alt="Défaut de sens T15" width="850">

<img src="preuves/partie_II/Lab4.t15.1.png" alt="Encodeur muet T15" width="850">

<img src="preuves/partie_II/T15.jpeg" alt="Affichage DEF SENS" width="850">

<img src="preuves/partie_II/T15.1.jpeg" alt="Affichage défaut encodeur" width="850">

### T16 — Protection thermique et mode essai

Les captures montrent les températures injectées, la limitation de vitesse, l'arrêt thermique et les informations affichées sur le LCD.

<img src="preuves/partie_II/Lab4.t16.png" alt="Limitation thermique 42 degrés" width="850">

<img src="preuves/partie_II/Lab4.t16.3.png" alt="Retour à température normale" width="850">

<img src="preuves/partie_II/Lab4t16.2.png" alt="Arrêt thermique 52 degrés" width="850">

<img src="preuves/partie_II/Lab4t16.3.png" alt="Résultat du mode essai" width="850">

<img src="preuves/partie_II/Labt16.1.png" alt="Télémétrie du mode essai" width="850">

<img src="preuves/partie_II/T16.jpeg" alt="LCD thermique" width="850">

<img src="preuves/partie_II/T16.1.jpeg" alt="LCD limitation thermique" width="850">

### T17 — Télémétrie étendue

Deux acquisitions d'environ 30 secondes ont été analysées.

La première contient 150 trames valides, mais les valeurs de vitesse, de mode et de segment restent nulles. Elle représente donc une acquisition à l'arrêt et non un trajet complet.

La deuxième contient 150 trames valides et quatre événements. Elle montre une cadence de 5 Hz, des changements de segment et un fonctionnement de la régulation.

<img src="preuves/partie_II/Lab4t17.png" alt="Analyse T17 acquisition à l'arrêt" width="1050">

<img src="preuves/partie_II/Lab4t17.1.png" alt="Analyse T17 scénario feu rouge" width="1050">

### T18 — Initialisation, état sûr et défaut I²C

Les captures démontrent la détection des cinq périphériques I²C, les diagnostics du système, le fonctionnement de la télémétrie et un défaut de communication simulé.

<img src="preuves/partie_II/Lab4t18.png" alt="Diagnostic initial T18" width="1000">

<img src="preuves/partie_II/Lab4t18.1.png" alt="Balayage I2C T18" width="1000">

<img src="preuves/partie_II/Lab4t18.2.png" alt="Compteur erreurs I2C T18" width="1000">

<img src="preuves/partie_II/Lab4t18.3.png" alt="Télémétrie T18" width="1000">

<img src="preuves/partie_II/T18.jpeg" alt="LCD défaut I2C" width="1000">

## Partie II — Portage (L5-C)

| Élément | Windows x86-64 | Linux x86-64 | STM32 |
|---|---|---|---|
| Compilateur et version | GCC via MSYS2, version exacte à relever | GCC Ubuntu/WSL, version à confirmer | `arm-none-eabi-gcc`, version à relever |
| Options | `-std=gnu11 -Wall -Wextra -O0 -g -I../Core/Inc` | Même configuration prévue, exécution à confirmer | Options CubeIDE à relever |
| Tailles `int`, `long`, pointeur, `size_t` | Valeurs attendues : 4 / 4 / 8 / 8 octets | Valeurs attendues : 4 / 8 / 8 / 8 octets | Valeurs attendues : 4 / 4 / 4 / 4 octets |
| Couche d'adaptation | `hote/crit_hote.c` | `hote/crit_hote.c` | `Core/Src/crit.s` et pilotes réels |
| `test_evq` / `test_tableau` | `test_evq` : **11 cas, 0 échec** ; `test_tableau` à confirmer | À confirmer | `q` visible ; `f` non validée en raison d'un blocage observé |
| `test_trajet`, `test_regul`, `test_surv` | Sources disponibles, résultats complets non fournis | À confirmer | Fonctions visibles dans les essais T13 à T17 |
| `test_automate` | **3 séquences, 0 écart** | À confirmer | Commande `g`, vérification complète à documenter |
| Rejeu `t17_trajet.log` | Acquisition à l'arrêt ; rejeu non démontré | Rejeu non démontré | Acquisition seulement |
| Rejeu `t17_feu.log` | 150 trames, 4 événements ; rejeu non démontré | Rejeu non démontré | Acquisition seulement |

### Différences observées et explication

Les tests réalisés sur Windows permettent de vérifier le fonctionnement des programmes hôte, notamment l'automate et la file d'événements. Les résultats disponibles indiquent 11 cas réussis pour `test_evq` et aucune différence pour les trois traces de l'automate.

Le portage nécessite toutefois de vérifier que les mêmes décisions sont obtenues sur Windows, Linux et STM32. Les tailles des types diffèrent selon l'architecture et la convention ABI utilisée. Il est donc important d'utiliser des types de taille fixe, notamment `uint8_t`, `uint16_t` et `uint32_t`, lorsque la représentation exacte des données est nécessaire.

Les tailles présentées dans le tableau sont des valeurs attendues selon les plateformes et non des mesures `sizeof` effectuées sur les trois systèmes.

Les captures de T17 prouvent la validité des trames enregistrées, mais pas encore l'identité des décisions après rejeu sur les trois environnements. Une comparaison du rejeu reste à compléter pour démontrer entièrement L5-C.

La première acquisition T17 présente aussi un intervalle négatif de −200 ms. Un RESET durant l'acquisition pourrait expliquer cette observation, mais cette cause n'est pas confirmée.

## Partie II — Décision collective et désaccord (L5-D)

### Décision technique

| Élément | Contenu |
|---|---|
| Question à trancher | Comment éviter une corruption de la file lorsqu'une interruption se produit pendant la modification de ses indices ? |
| Options envisagées | A : ne pas masquer les interruptions ; B : utiliser `PRIMASK` pendant une courte section critique ; C : masquer les interruptions pendant toute la boucle principale |
| Critères | Protection des données partagées, délai E-Stop, gestion de l'imbrication et compatibilité avec les tests hôte |
| Choix et raison | Le code utilise la solution B, avec `crit_entrer` et `crit_sortir`. L'état initial de `PRIMASK` est restauré après la section critique. |
| Résultat observé | Autotest `c` sans échec ; `crit_max_cycles` de 38 à 39 cycles ; `ticks_perdus=0` dans les acquisitions |

Ce choix est présent dans le code, mais les captures ne permettent pas de confirmer que les trois options ont réellement été discutées en équipe. La décision collective doit être validée par les membres avant la remise.

### Désaccord — scénario à confirmer par l'équipe

| Élément | Contenu |
|---|---|
| Objet du désaccord | Gestion d'un E-Stop reçu pendant une saturation de la file |
| Position de chacun | Première option : traiter tous les événements dans une file commune. Deuxième option : donner une priorité séparée aux événements critiques. |
| Démarche suivie | Comparer les conséquences possibles de la saturation, relire les exigences de sécurité et tester une rafale de 40 événements. |
| Issue | Le code disponible mémorise séparément E-Stop et défaut et leur donne une priorité particulière. |

**Important :** ce tableau représente une analyse technique possible, pas un désaccord historique confirmé. Les positions réelles des membres doivent être ajoutées si elles sont connues. Sinon, il faut présenter ce passage comme un scénario et non comme un événement effectivement survenu.

## Partie II — Séances

### Séance 2 — 27 novembre 2026

**Réalise :** Samuel Caiado et Hassan Hashish  
**Valide :** Simon Boisvert et Tristan Larabie

**Objectifs :**

Préparer les modules de la partie 2 indépendants du matériel et mettre en place l'architecture du trajet autonome, du régulateur PI, de la surveillance des encodeurs et de l'automate.

**État du travail documenté :**

Le projet disponible contient les fichiers `trajet.c`, `regul.c`, `surv.c`, `essai.c` et `automate.json`. Le trajet est séparé en quatre segments, la régulation PI est exécutée à intervalles de 100 ms, et la surveillance permet de détecter différents défauts.

**Problèmes et hypothèses :**

Les principaux points techniques à traiter concernent la cohérence des transitions, la priorité des événements, la protection de la file et la gestion des limitations et défauts simulés.

**Essais :**

Les captures ultérieures montrent des validations de l'automate et des essais T13 à T16. Cependant, leurs dates individuelles ne sont pas précisées. Elles ne peuvent donc pas toutes être attribuées avec certitude à cette séance.

**Validations Git :** à compléter à partir de l'historique réel.

**À faire avant la séance 3 :**

- Vérifier et générer l'automate.
- Tester les sections critiques.
- Valider les quatre segments du trajet.
- Vérifier la régulation et les surveillances.
- Exécuter les essais T11 à T18.

### Entre les séances 2 et 3

**Réalisé ou disponible dans le projet :**

Les programmes hôte `test_evq`, `test_tableau`, `test_trajet`, `test_regul`, `test_surv` et `test_automate` sont présents dans le projet.

Les captures Windows montrent un résultat de **11 cas réussis sur 11** pour la file d'événements et **zéro écart** sur les trois séquences de vérification de l'automate.

**Points à confirmer :**

Les résultats des tests Linux, les mesures chronométrées de l'E-Stop pendant une rafale, les valeurs exactes de débordement et les mesures complètes des quatre segments doivent être documentés davantage.

**Validations Git :** à compléter avec les vrais commits.

### Séance 3 — 4 décembre 2026

**Réalise :** Simon Boisvert et Tristan Larabie  
**Valide :** Samuel Caiado et Hassan Hashish

**Objectifs :**

Intégrer les modules de la partie 2 sur la STM32 et vérifier les sections critiques, la file d'événements, l'automate, le trajet autonome, la régulation, les protections et la télémétrie.

**Réalisations documentées par les captures :**

- **T11 :** les autotests `Q,echecs=0` et `C,echecs=0` sont visibles. Le banc Windows `test_evq` réussit les 11 cas.
- **T12 :** l'automate possède 7 états, 12 entrées et 7 invariants. Le rapport indique zéro erreur. Trois séquences sont comparées sur Windows avec zéro écart.
- **T13 :** les photographies du LCD montrent plusieurs segments du trajet et la fin à 105 tours.
- **T14 :** les valeurs mesurées sont proches des consignes sur les segments S1, S2 et S3.
- **T15 :** les simulations de sens opposé et d'encodeur muet provoquent des états de défaut.
- **T16 :** la simulation de 42 °C provoque une limitation, tandis que celle de 52 °C provoque un arrêt thermique.
- **T17 :** deux acquisitions de 30 secondes ont été réalisées, dont une à l'arrêt et une comprenant quatre événements.
- **T18 :** les cinq périphériques sont détectés au démarrage. Une capture de télémétrie indique 149 trames valides à 5 Hz et `ticks_perdus=0`.

**Problèmes rencontrés :**

Une difficulté a été rencontrée lors de l'observation du compteur `i2c_erreurs` dans le débogueur. La fonction a d'abord été utilisée comme expression, alors que la variable interne `erreurs` devait être observée. Une capture montre ensuite la valeur `erreurs=1736`.

Une autre difficulté concerne la commande `f`, qui provoque un arrêt du défilement de la télémétrie sur STM32. Le banc correspondant doit être vérifié et le problème corrigé avant de déclarer l'essai réussi sur la carte.

Les résultats de télémétrie disponibles indiquent un fonctionnement à environ 5 Hz, mais certaines preuves demeurent incomplètes, notamment les rej eux Linux/STM32, les délais précis de surveillance et la mesure du délai E-Stop.

**Validations Git :** à compléter avec les identifiants et auteurs des commits.

**À faire avant la démonstration finale :**

- Corriger ou diagnostiquer le blocage de la commande `f`.
- Mesurer le délai d'E-Stop pendant une rafale.
- Compléter le rejeu sur Linux et sur STM32.
- Vérifier une absence de ressource dès l'initialisation.
- Confirmer les mesures non encore documentées.

### Démonstration finale — 4 décembre 2026

**Date prévue dans le plan de l'équipe :** 4 décembre 2026. La tenue effective de la démonstration doit être confirmée.

| Scénario | Résultat documenté | Vérification restante |
|---|---|---|
| S1 — Initialisation | Diagnostics des ressources à 1 et cinq périphériques I²C détectés | RESET pendant la marche et vérification des sorties matérielles |
| S2 — Conduite manuelle | Fonctionnalités présentes dans le code et démonstrations précédentes | Preuve continue du scénario complet avec le firmware final |
| S3 — Conduite autonome | Photos des segments, arrêt au feu et acquisition comportant quatre événements | Conserver une trace complète jusqu'à 105 tours |
| S4 — Capteurs | Températures simulées de 42 et 52 °C, limitation et arrêt thermique | Traces dédiées PIR et humidité |
| S5 — Défauts et priorités | Défauts de sens, encodeur et communication visibles | Mesure temporelle de l'E-Stop et essais de priorités combinées |

**Questions posées lors de la démonstration :** à compléter après la séance. Aucune question n'est documentée dans les captures fournies.

## Vidéo de présentation — Section 7.2

La vidéo doit durer entre **7 et 10 minutes** et présenter le véhicule réel, les fonctions principales et deux explications techniques au minimum. Les scènes doivent être filmées sans coupure à l'intérieur de chaque scénario.

| Séquence | Durée prévue | Qui parle | Ce qui est montré | Tournée le |
|---|---|---|---|---|
| Présentation de l'équipe, du véhicule et de l'architecture | 1 min | Simon Boisvert | STM32, moteur, LCD, capteurs et architecture |
| Démonstration physique | 4 min | Simon, Samuel, Tristan et Hassan | Conduite manuelle, trajet autonome, arrêt/reprise, E-Stop et injection de défaut |
| Explication : file et sections critiques | 45 s | Simon Boisvert | `evq.c`, `crit.s`, `crit_max_cycles` |
| Explication : automate formel | 45 s | Samuel Caiado | `automate.json`, rapport du vérificateur et contre-exemple |
| Explication : régulateur PI | 45 s | Tristan Larabie | `regul.c`, consignes et vitesses mesurées |
| Explication : trajet et surveillances | 45 s | Hassan Hashish | `trajet.c`, `surv.c`, T13, T15 et T16 |
| Bilan et limites | 1 min | Équipe | Limites du système et améliorations possibles |

**Durée finale :** à renseigner.

**Fichier ou lien :** à renseigner.

**Date du tournage :** à renseigner.

**Outils de montage :** à renseigner.

Cette répartition de quatre membres doit être confirmée avec l'enseignant, puisque l'énoncé officiel décrit normalement une équipe de deux personnes.

## Sources et outils

| Source ou outil | Usage |
|---|---|
| Énoncé du projet CEG3536, automne 2026 | Exigences E13 à E22, essais T11 à T18, vidéo et critères de sécurité |
| Fichiers `Core`, `hote` et `outils` du projet | Vérification des constantes, commandes et comportements programmés |
| `CEG_LAB_PROJET.zip` | 40 captures et photographies utilisées comme preuves |
| `automate.py` | Vérification, génération et comparaison des traces de l'automate |
| `telemetrie.py` | Analyse des trames et des mesures de régulation |
| ChatGPT (OpenAI) | Aide à la structuration du journal, aux calculs préalables, à l'analyse du code et à la rédaction de la Partie II. Les essais et captures proviennent du projet et des fichiers fournis par l'équipe. |



