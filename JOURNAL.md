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

## Partie II — Rôles et rotation

| Période | Réalise | Valide | Module sans matériel de chacun | Routine assembleur ou intégration de chacun |
|---|---|---|---|---|
| Entre les séances 1 et 2 (prise en main de l'outil) | `Simon Boisvert` / `Tristan Larabie` | `Samuel Caiado` / `Hassan Hashish` | • **Simon** : File d'événements (`evq.c`) & sections critiques<br>• **Samuel** : Table de transitions & automate (`tableau.c`, `fsm.c`) | • **Simon** : Primitives ASM de masquage d'interruptions (`PRIMASK`)<br>• **Samuel** : Interface d'adaptation automate (`automate.py` / cible) |
| Séance 2 (24 / 27 nov.) | `Samuel Caiado` / `Hassan Hashish` | `Simon Boisvert` / `Tristan Larabie` | • **Tristan** : Régulateur PI et calcul vitesse (`regul.c`)<br>• **Hassan** : Gestion du trajet et surveillance (`trajet.c`, `surv.c`) | • **Tristan** : Routine ASM de calcul Q16.16 / Q8 pour le PI<br>• **Hassan** : Intégration des capteurs de sécurité (thermique, encodeur) |
| Jalon J3 (27 nov.) | `Simon Boisvert` / `Samuel Caiado` | `Tristan Larabie` / `Hassan Hashish` | Validation croisée des modules hôte (`E11`, tests unitaires) | Démonstration et validation de la table des états/priorités |
| Entre les séances 2 et 3 | `Tristan Larabie` / `Hassan Hashish` | `Simon Boisvert` / `Samuel Caiado` | • **Simon & Samuel** : Portage multiplateforme (`L5-C`, Windows/Linux)<br>• **Tristan & Hassan** : Bancs de test hors-cible (`test_trajet`, `test_regul`, `test_surv`) | • **Simon** : Couche d'abstraction matérielle (HAL/mock)<br>• **Tristan** : Calibration des gains Kp/Ki |
| Séance 3 (1er / 4 déc.) | `Simon Boisvert` / `Tristan Larabie` | `Samuel Caiado` / `Hassan Hashish` | Validation des traces d'exécution (`L5-B`) et robustesse (`L5-A`) | Intégration complète sur le véhicule et essais T11–T18 |
| Démonstration finale (4 / 8 déc.) | `Samuel Caiado` / `Hassan Hashish` | `Simon Boisvert` / `Tristan Larabie` | Finalisation du journal (`JOURNAL.md`) et montage vidéo | Présentation des scénarios S1 à S5 et défense technique |

## Partie II — Calculs préalables

| Grandeur | Formule | Valeur | Vérifiée par |
|---|---|---|---|
| Fronts par fenêtre à 100 tr/min | 100 × 748 / 600 |  | T14 |
| Résolution de la vitesse à 100 tr/min | 1 front / fronts par fenêtre |  | T14 |
| Constante Q16.16 de la fenêtre de 100 ms | 600 × 65 536 / 748, arrondie |  | banc du lab. 3 |
| Fronts du trajet de référence | 105 × 748 |  | T13 |
| Durée prévue du trajet de référence | somme des tours / (tr/min / 60) |  | T13 |
| Commande initiale du régulateur à 150 tr/min | 150 × 100 / 340 |  | T14 |
| Durée de masquage admise | 200 cycles / 4 MHz |  | T11 |
| Occupation de la file au pire cas prévu |  |  | T11 |

## Partie II — Automate (L5-B)

| Date | Version de la table (somme) | Résultat du vérificateur | Erreurs et contre-exemples | Correction |
|---|---|---|---|---|
|  |  |  |  |  |

Invariants imposés et ajoutés par l'équipe :

| Invariant | Type | Pourquoi | Résultat |
|---|---|---|---|
|  |  |  |  |

Version fautive conservée : fichier `…`, validation Git `…`, contre-exemple :

```
(copier ici le contre-exemple produit par l'outil)
```

Correspondance entre les événements de la file et les entrées du modèle
(traduction faite dans `fsm.c`) :

| Événement, garde | Entrée du modèle |
|---|---|
|  |  |

Comparaison des traces (au moins trois séquences) :

| Séquence | Pas | Hôte Windows | Hôte Linux | Cible (commande `g`) |
|---|---|---|---|---|
|  |  |  |  |  |

## Partie II — File d'événements et sections critiques (L5-A)

| Question | Réponse de l'équipe | Preuve |
|---|---|---|
| Producteurs (gestionnaires) et consommateur |  |  |
| Instructions placées dans la section critique |  |  |
| Politique de débordement retenue, et pourquoi |  |  |
| Mécanisme de garantie pour E-Stop et défaut |  |  |
| `crit_autotest` (commande `c`) : cas réussis |  |  |
| `crit_max_cycles` relevé (repos, scénario S3, rafale) |  |  |
| `evq_max` relevé (repos, scénario S3, rafale) |  |  |
| Rafale `e` : événements acceptés, refusés, consommés |  |  |
| Délai de E-Stop pendant une rafale |  |  |

## Partie II — Réglage du régulateur

Consigner chaque essai, y compris ceux qui échouent : c'est la justification
des gains retenus.

| Essai | Kp (Q8) | Ki (Q8) | Consigne (tr/min) | Vitesse à 2 s | Erreur (%) | Dépassement | Observation |
|---|---|---|---|---|---|---|---|
| 1 | 26 | 26 |  |  |  |  |  |
|  |  |  |  |  |  |  |  |

Gains retenus : Kp = `…`, Ki = `…` — raison :

## Partie II — Relevés de la partie II

| Essai | Relevé | Valeur | Preuve (fichier) |
|---|---|---|---|
| T13 | Distance aux changements de segment (20, 60, 75) et à la fin (105) |  |  |
| T13 | Reprise après un arrêt au feu rouge : distance avant / après |  |  |
| T14 | Erreur 2 s après chaque changement de consigne (quatre segments) |  |  |
| T14 | Plafond abaissé pendant S2 : commande et vitesse |  |  |
| T15 | Délai entre la commande `s` et l'état DÉFAUT |  |  |
| T15 | Délai entre la commande `n` et l'état DÉFAUT |  |  |
| T16 | Limitation à 42,0 °C ; arrêt à 52,0 °C ; sortie à 25,0 °C |  |  |
| T18 | Initialisation : durée de INIT, ressources vérifiées |  |  |
| T18 | Démarrage avec un module absent (commande `d`) |  |  |

## Partie II — Portage (L5-C)

| | Windows x86-64 | Linux x86-64 | STM32 |
|---|---|---|---|
| Compilateur et version |  |  |  |
| Options |  |  |  |
| Tailles : `int`, `long`, pointeur, `size_t` |  |  |  |
| Fichiers remplacés (couche d'adaptation) |  |  |  |
| `test_evq` / `test_tableau` |  |  |  |
| `test_trajet` / `test_regul` / `test_surv` |  |  |  |
| `test_automate` (traces) |  |  |  |
| Rejeu de la trace du scénario `…` |  |  |  |
| Rejeu de la trace du scénario `…` |  |  |  |

Différences observées et explication :

## Partie II — Décision collective et désaccord (L5-D)

Décision technique prise en équipe :

| Élément | Contenu |
|---|---|
| Question à trancher |  |
| Options envisagées |  |
| Critères |  |
| Choix et raison |  |
| Résultat observé après coup |  |

Désaccord (réel, ou scénario de `dossier/scenario_desaccord.md`) :

| Élément | Contenu |
|---|---|
| Objet du désaccord |  |
| Position de chacun |  |
| Démarche suivie |  |
| Issue |  |

## Partie II — Séances

### Séance 2 — date : `27 novembre 2026` — réalise : `Samuel Caiado` et `Hassan Hashish` / valide : `Simon Boisvert` et `Tristan Larabie`

- Objectifs :
- Réalisé :
- Problèmes rencontrés, hypothèses, essais :
- Validations Git (auteur, identifiant, objet) :
- À faire avant la séance 3 :

### Entre les séances 2 et 3

- Réalisé :
- Validations Git :

### Séance 3 — date : `4 decembre 2026` — réalise : `Simon Boisvert` et `Tristan Larabie` / valide : `Samuel Caiado` et `Hassan Hashish`

- Objectifs :
- Réalisé :
- Problèmes rencontrés, hypothèses, essais :
- Validations Git (auteur, identifiant, objet) :
- À faire avant la démonstration finale :

### Démonstration finale — date : `4 decembre 2026` — réalise : `Samuel Caiado` et `Hassan Hashish` / valide : `Simon Boisvert` et `Tristan Larabie`

- Scénarios S1 à S5 : résultat de chacun
- Questions posées et réponses à approfondir dans le rapport :

## Vidéo de présentation (énoncé, section 7.2)

Durée visée : 7 à 10 minutes. Filmer les scénarios dès qu'ils fonctionnent, sans attendre la veille de la remise.

| Séquence | Durée prévue | Qui parle | Ce qui est montré (véhicule, afficheur, télémétrie, code) | Tournée le |
|---|---|---|---|---|
| Présentation de l'équipe, du véhicule et de l'architecture | 1 min |  |  |  |
| Démonstration : conduite manuelle, trajet autonome, arrêt et reprise, E-Stop, défaut injecté | 4 min |  |  |  |
| Explication technique du membre A (`Simon Boisvert`) : `…` | 45 s |  |  |  |
| Explication technique du membre B (`Samuel Caiado`) : `…` | 45 s |  |  |  |
| Explication technique du membre C (`Tristan Larabie`) : `…` | 45 s |  |  |  |
| Explication technique du membre D (`Hassan Hashish`) : `…` | 45 s |  |  |  |
| Bilan : limites, ce qui serait fait autrement | 1 min |  |  |  |

Durée finale : `…` — fichier ou lien : `…` — outils de montage : `…`

## Sources et outils

| Source ou outil | Usage |
|---|---|
| Compléments du laboratoire 4 et du projet |  |
| Outil `automate.py` |  |
| Corrigé du laboratoire 3 (le cas échéant) |  |
| Fiches techniques, manuel |  |
| Outils d'IA générative (outil, version, usage) ou « aucun usage » |  |
