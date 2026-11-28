# Logpose

> **Projet en cours.** Le prototype ne fonctionne pas encore de bout en bout : la liaison Bluetooth directe entre la montre et le téléphone reste à résoudre. Cette page décrit l'objectif, ce qui a été vérifié sur le vrai matériel et ce qui bloque.

Logpose enregistre la position **une fois par heure** sur une montre **Garmin fenix 7**, en tâche de fond. Les positions sont **chiffrées sur la montre** et récupérées par une **app Android** quand le téléphone est à portée.

## Les contraintes

- **Aucun compte, aucun cloud.** Les positions ne passent pas par Garmin Connect ni par un serveur tiers.
- **La montre ne peut pas relire ses propres positions.** Elle chiffre avec la clé publique du téléphone, compilée dans l'app. Une montre perdue ou volée ne révèle rien.
- **Transport visé :** Bluetooth Low Energy direct entre la montre et l'app Android.

## Architecture visée

- Une activité native de la montre (idéalement le mode Expédition) tient le GPS allumé.
- Toutes les heures, la tâche de fond de l'app lit la position, la chiffre, la stocke et tente l'envoi.
- **Chiffrement de type ECIES** : échange ECDH P-256 éphémère avec la clé publique du téléphone, puis AES-CBC et HMAC.
- Numéros de séquence, accusé de réception signé par le téléphone, purge des points anciens.
- L'annonce Bluetooth est publique, n'importe qui peut s'y connecter : la sécurité repose sur le chiffrement et les signatures, pas sur le lien.

## État d'avancement

| Brique | État |
|---|---|
| Chiffrement sur la montre (AES, HMAC, ECDH P-256) | **Validé**, y compris en tâche de fond : deux opérations ECDH d'environ 32 ms |
| Lecture de la position en tâche de fond | **Possible seulement** si une activité native tient le GPS |
| App Android réceptrice (serveur GATT, service de premier plan) | **Fonctionne** sur deux téléphones |
| Liaison Bluetooth directe montre → téléphone | **Bloquante** : jamais réussie de bout en bout |
| App montre finale, protocole chiffré, déchiffrement Android | Pas commencé |

## Ce que les tests sur la montre ont appris

Une app de test (la « sonde ») mesure chaque brique sur la vraie montre. Plusieurs hypothèses du plan initial se sont révélées fausses :

- **Allumer le GPS depuis la tâche de fond est impossible** : l'appel provoque une erreur fatale qu'on ne peut pas rattraper. Hors activité, la tâche de fond n'obtient que la dernière position connue, horodatée « maintenant » et décalée de plusieurs centaines de mètres.
- **Pendant une activité native**, la tâche de fond lit une position précise.
- La tâche de fond dispose de 64 Ko de mémoire et de 30 secondes. Elle ne se réveille pas tant que la montre est branchée en USB, et le premier réveil après une mise à jour exécute encore l'ancien code.
- **Batterie** : environ 0,6 % par heure pour un réveil toutes les 5 minutes, contre 3 à 4 % par heure avec l'app ouverte.
- Les transports qui passent par Garmin Connect (`transmit()`, requêtes web) fonctionnent depuis la tâche de fond, mais ils sont exclus par les contraintes.

## Le point bloquant

L'API Bluetooth de Connect IQ ne donne à la montre que le rôle central : elle scanne et se connecte, le téléphone annonce un service et attend.

- Avec le téléphone principal, qui est déjà relié à la montre par Garmin Connect, la montre voit l'annonce mais **la connexion n'aboutit jamais**. Hypothèse : le Bluetooth refuse un second lien entre les deux mêmes appareils.
- Avec un téléphone de test sans Garmin Connect, la montre **ne voit pas l'annonce**, alors qu'un PC témoin la capte bien.
- Un paramètre mal formé à l'enregistrement du profil Bluetooth a bloqué toute la pile Bluetooth de l'app jusqu'au redémarrage de la montre.

Prochaine étape : deux tests ciblés pour trancher entre ces hypothèses. Si le double lien est confirmé, il restera deux voies : un récepteur séparé, ou Garmin Connect utilisé comme relais aveugle avec un chiffrement de bout en bout.

## Technique

- **Montre** : Monkey C, SDK Connect IQ 9.2, fenix 7
- **Android** : Kotlin, serveur GATT, service de premier plan, Android 8.0 minimum
- **Outillage** : scripts PowerShell de build, de déploiement sur la montre en USB et de rapatriement des journaux ; un scanner BLE pour PC (petit exécutable C# appelé depuis PowerShell) qui sert de témoin indépendant

## Code source

Le code est dans un dépôt privé, disponible sur demande.
