# RENDU — Évaluation LLM Lab

- **Nom et prénom** : Rihab BEN HANIA
- **Classe** : DS-G1
- **Matière** : Déploiement de modèle IA
- **Dépôt** : https://github.com/rihab-benhania/llm-lab
- **Voie choisie en partie 6** : A, mon modèle entraîné dans Colab
  
## Suivi

- [x] Étape 1 — Repartir de zéro
- [x] Étape 2 — Lab 4 : CloudFormation
- [x] Étape 3 — Lab 5 : pipeline CI/CD
- [x] Étape 4 — Lab 6 : modèle affiné
- [x] Étape 5 — Lab 7 : RAG
- [x] Parties 1 et 2 — Registre S3 et modèle v1
- [x] Parties 3 à 5 — Déploiement de v1 par le pipeline
- [x] Parties 6 et 7 — Version v2 et retour arrière
- [x] Partie 8 — Interface personnalisée
- [x] Partie 9 — Questions de synthèse
- [x] Bonus A 
- [x] Bonus B (voie A)

---

# Partie obligatoire

## Étape 1 — Repartir de zéro

Sortie des trois commandes de vérification (1.4) :

<img width="1036" height="154" alt="image" src="https://github.com/user-attachments/assets/65bd55a2-fe10-4a0d-b8ca-504a7ec5af82" />



## Étape 2 — Lab 4 : CloudFormation

**Sortie de `describe-stacks`** (tâche 1) :

<img width="1280" height="184" alt="image" src="https://github.com/user-attachments/assets/c12dfb78-bcbf-4330-afa7-128cbaab816a" />


**L'interface répond à une question** (tâche 2) :
<img width="1919" height="972" alt="image" src="https://github.com/user-attachments/assets/e075cfee-9735-4399-b469-3ea41232399d" />


### Question de la tâche 3

**1. Dans `UserData`, à quoi sert la ligne `until docker compose exec -T ollama ollama list; do sleep 2; done` ?**

Cette ligne sert à **attendre qu'Ollama soit complètement démarré et prêt à répondre**. Elle lance ollama list toutes les 2 secondes jusqu'à ce que la commande réussisse. Sans elle, le script essaierait de télécharger le modèle trop tôt et la commande échouerait.

### Questions de synthèse du Lab 4

**1. Le modèle ne crée aucun rôle IAM. Pourquoi, dans le Learner Lab ?**

Le **Learner Lab**(compte AWS pour étudiants) ne nous donne pas le droit de créer des rôles IAM. Le fichier réutilise donc un profil déjà fourni, LabInstanceProfile, lié au rôle **LabRole**, qui donne à l'instance les droits nécessaires

**2. Le code d'accès est déclaré `NoEcho`. Que cache cette option, et que ne cache-t-elle pas ? (Indice : `sudo cat /opt/llm/.env` sur l'instance.)**

**NoEcho** masque le code d'accès dans CloudFormation : la console et les commandes affichent des étoiles **** . Mais il ne chiffre rien : sur l'instance, le code est écrit en clair dans /opt/llm/.env

**3. Citez deux avantages d'une pile par rapport à une installation faite à la main.**

Elle est **reproductible** : une seule commande recrée la même installation, sans oublier d'étape.
Elle est **facile à modifier et à supprimer** : on change un paramètre, ou on supprime toutes ses ressources d'un coup.

## Étape 3 — Lab 5 : pipeline CI/CD
<img width="1919" height="1022" alt="image" src="https://github.com/user-attachments/assets/948c8dc7-914d-470a-89a0-e914c7e5eab6" />

**Historique de l'onglet Actions**, avec l'exécution rouge de la tâche 4 et les exécutions vertes :
<img width="1919" height="972" alt="image" src="https://github.com/user-attachments/assets/6a57eb17-0a08-4c45-96a7-9ac501ad1e9a" />


**Détail de l'exécution rouge** (`test` en échec, `deploy` ignoré) :

<img width="1901" height="985" alt="image" src="https://github.com/user-attachments/assets/f1e1a61a-cf51-44f0-a212-e84ad45c3819" />

==> **Je remet 4000, le pipeline repasse au vert et déploie une nouvelle version.**

<img width="1888" height="770" alt="image" src="https://github.com/user-attachments/assets/1a4817fd-6a02-49ff-9def-f68f850d6abd" />

<img width="1919" height="551" alt="image" src="https://github.com/user-attachments/assets/254ef11c-3c72-491d-9339-3c10d6227b72" />

### Questions de synthèse du Lab 5

**1. Quelle étape du pipeline est de l'intégration continue, laquelle du déploiement continu ?**

L'intégration continue (CI) est l'étape test : elle vérifie le code à chaque commit. Le déploiement continu (CD) est l'étape deploy : elle construit l'image et met la nouvelle version en ligne.

**2. Pourquoi ne pas avoir collé les identifiants AWS du Learner Lab dans les secrets GitHub ?**

Parce qu'ils sont temporaires : ils changent à chaque session du Learner Lab. En plus, c'est un risque s'ils sont volés. On n'en a pas besoin, car le runner est sur l'instance et utilise déjà le rôle LabRole.

**3. La dernière étape interroge `/api/health`. Que se passerait-il sans elle si le conteneur ne démarrait pas ?**

<img width="1115" height="240" alt="image" src="https://github.com/user-attachments/assets/ff9bcea3-b5e5-43a4-ad0c-db494e408b6e" />
Le pipeline pourrait être vert alors que le site ne marche pas. On croirait que le déploiement a réussi. Avec cette étape, le pipeline devient rouge et on voit le problème tout de suite.

## Étape 4 — Lab 6 : modèle affiné
avant le fine-tuning 
<img width="1919" height="968" alt="image" src="https://github.com/user-attachments/assets/4653495f-a5d5-4666-b485-187ad33954ed" />

**En-tête « eps-assistant · modèle prêt »** :

<img width="1919" height="971" alt="image" src="https://github.com/user-attachments/assets/f318ed60-865d-415d-b76c-73d6ea1804c2" />


**Les deux lignes de rappel** (tâche 5) :

<img width="1197" height="178" alt="image" src="https://github.com/user-attachments/assets/c6edd46b-4cc6-4475-93ba-61eaded0385d" />

**Chercher Limites**
<img width="1919" height="968" alt="image" src="https://github.com/user-attachments/assets/641c29f7-2aa6-4876-97bd-05cfb333c93c" />


### Questions de synthèse du Lab 6

**1. Pourquoi évaluer sur des formulations différentes de celles de l'entraînement ?**

Pour vérifier que le modèle a vraiment appris l'information, et pas seulement mémorisé la question par cœur. Les vrais utilisateurs posent leurs questions de plusieurs façons

**2. Le modèle affiné pèse 2 Go, comme le modèle de base, et répond à la même vitesse. Pourquoi ?**

Le fine-tuning change les valeurs des paramètres, pas leur nombre. Le modèle garde la même structure et la même compression, donc la même taille et la même vitesse.

**3. Où sont rangés le modèle et le choix du modèle : dans l'image ECR, sur le disque de l'instance, ou dans le dépôt GitHub ? Que se passe-t-il si la pile CloudFormation est recréée ?**

Les deux sont sur le disque de l'instance : le modèle dans Ollama, et son choix dans le fichier /opt/llm/.env. Ils ne sont ni dans l'image ECR, ni dans GitHub. Si la pile est recréée, on les perd : le site revient à llama3.2:3b et il faut refaire l'installation

**4. Les frais changeront l'an prochain. Que faudra-t-il refaire ? Citez une approche qui éviterait de réentraîner le modèle.**

Il faudra corriger les données, réentraîner le modèle, puis le réinstaller. 
Pour **éviter cela**, on peut utiliser le **RAG** : on modifie seulement un document, et le modèle le lit au moment de la question.

## Étape 5 — Lab 7 : RAG
### Questions de la tâche 1 (lecture de `app/main.py`)

Ouvrez app/main.py et repérez les fonctions lire_passages, rechercher et consigne. Répondez :

**Quelle opération mathématique mesure la proximité entre la question et un passage ?**

C'est le produit scalaire entre deux vecteurs normalisés, donc la similarité cosinus.

**À quel endroit les passages sont-ils ajoutés aux messages envoyés au modèle ?**

Ils sont ajoutés au prompt système, avant la question de l'utilisateur.

**Que se passe-t-il si aucun passage ne dépasse le seuil ?**

Aucun passage n'est envoyé au modèle. Il répond avec ses connaissances générales.

**Une réponse avec sa ligne « Sources »** (tâche 5) :

<img width="1919" height="972" alt="image" src="https://github.com/user-attachments/assets/290bd742-31dd-4a54-9809-ec2e0d23c90f" />


**Mes quatre rappels** (tâche 6) :

| Modèle | Sans RAG | Avec RAG |
| --- | --- | --- |
| `llama3.2:3b` (origine) | 32,2 % | 76,6 % |
| `eps-assistant` (affiné) | 100 % | 100 % |

<img width="1113" height="222" alt="image" src="https://github.com/user-attachments/assets/c8d3d7ba-c670-4242-9afe-b376703b6f55" />

<img width="1096" height="367" alt="image" src="https://github.com/user-attachments/assets/303dce7b-86bd-47bd-9260-1eb6e9c5ae61" />

**Réponse sur la session TEF Canada**, après le commit de `connaissances.md` (tâche 7) :

<img width="1919" height="976" alt="image" src="https://github.com/user-attachments/assets/46b008bd-1838-418c-a27d-9f9bc56b92c2" />


### Questions de synthèse du Lab 7

**1. Comparez le fine-tuning du Lab 6 et le RAG : que faut-il refaire quand les frais changent ? Lequel des deux permet de citer ses sources ?**

Avec le fine-tuning, il faut corriger les données, réentraîner le modèle et le réinstaller. Avec le RAG, il suffit de modifier le fichier connaissances.md. Seul le RAG permet de citer ses sources, car on sait quels passages ont été utilisés.

**2. À quoi sert le seuil de 0,45 ? Que se passerait-il avec un seuil de 0 ? Avec un seuil de 0,9 ?**

Il sert à garder seulement les passages assez proches de la question. Avec un seuil de 0, l'application donnerait toujours 3 passages, même sans rapport, et le modèle pourrait se tromper. Avec 0,9, presque aucun passage ne serait gardé : le modèle répondrait sans le document et pourrait inventer.

**3. L'application ne cherche qu'à partir de la dernière question. Que se passe-t-il si l'on demande « Combien coûte le cycle ingénieur ? », puis « Et pour un étudiant étranger ? » ? Comment l'améliorer ?**

L'application cherche seulement avec « Et pour un étudiant étranger ? ». Cette phrase ne dit pas qu'on parle du prix du cycle ingénieur, donc elle peut trouver de mauvais passages. Pour améliorer, il faut chercher aussi avec la question d'avant.

**4. Demandez « Est-ce qu'il y a un internat à l'EPS ? ». Aucun passage n'en parle, et pourtant le modèle peut inventer. Pourquoi la consigne ne suffit-elle pas ?**

Un modèle de langage génère les mots les plus probables, il ne vérifie pas si c'est vrai. La consigne est un conseil, pas une règle obligatoire. La recherche peut aussi donner des passages proches, mais sans la réponse, et le modèle invente à partir d'eux.

---

# Évaluation

## Partie 1 — Registre de modèles dans S3

Sortie de `get-bucket-versioning` :

<img width="912" height="224" alt="image" src="https://github.com/user-attachments/assets/7b74ac16-aa3c-419d-a370-659b81d05dc6" />

Dans cette partie, on crée un espace de stockage S3 avec le versionnage activé, pour garder nos modèles en sécurité en dehors de l'instance et pouvoir retrouver les anciennes versions.

## Partie 2 — Publication de la version v1

Sortie de `aws s3 ls` :
<img width="1098" height="129" alt="image" src="https://github.com/user-attachments/assets/ca4b9211-bedb-4012-ab8a-a0c51676c07b" />

Dans cette partie, on vérifie l'empreinte du modèle de l'école, puis on le range dans S3 sous le nom eps-assistant/v1, pour que le pipeline puisse le télécharger et l'installer automatiquement.

## Partie 3 — Décrire le modèle dans le dépôt

Dans cette partie, on écrit la description du modèle (nom, version, emplacement, empreinte) dans GitHub, car le fichier de 2 Go est trop lourd pour Git.

## Partie 4 — Questions sur le script de déploiement

**1. Pourquoi le script ne télécharge-t-il rien quand le modèle est déjà dans Ollama ? Qu'est-ce que cela apporte pour un retour en arrière ?**

Parce que le modèle est déjà sur le serveur, donc le télécharger encore ne sert à rien. Pour revenir en arrière, c'est rapide : l'ancien modèle est toujours là, on le réactive simplement.

**2. Que se passe-t-il si `MODEL_SHA256` ne correspond pas au fichier téléchargé ? Le `.env` est-il modifié ?**

Le script supprime le fichier téléchargé, affiche une erreur et s'arrête. Le pipeline devient rouge. Le .env n'est pas modifié, car il est changé seulement à la fin : le site continue avec l'ancien modèle.

**3. Le modèle est créé sous le nom `eps-assistant:v1`, et non `eps-assistant`. Pourquoi est-ce utile ?**

Pour savoir quelle version est utilisée et garder plusieurs versions en même temps, comme v1 et v2. Une nouvelle version ne remplace pas l'ancienne, donc on peut revenir en arrière.

## Partie 5 — Déploiement de v1 par le pipeline

**Étape « Déployer le modèle » dépliée** :

<img width="1919" height="977" alt="image" src="https://github.com/user-attachments/assets/1125acc5-2d78-4363-b6f5-f4fabd7facb9" />

<img width="1919" height="949" alt="image" src="https://github.com/user-attachments/assets/eccbc85b-9ba5-47e2-beb0-7d361e85d4e9" />

**En-tête de l'interface (« eps-assistant:v1 »)** :

<img width="1919" height="957" alt="image" src="https://github.com/user-attachments/assets/4235876a-197b-458c-918c-cbb998303632" />


## Partie 6 — Publication de la version v2

**Voie choisie** : A, mon modèle entraîné dans Colab.

Sortie de `aws s3 ls`, avec les deux versions :

<img width="1200" height="57" alt="image" src="https://github.com/user-attachments/assets/cdbebc3f-5099-4278-9d82-9ce3e019d2fc" />

Dans cette partie, j'ai entraîné mon propre modèle sur la cuisine tunisienne dans Colab, puis je l'ai rangé dans S3 comme version v2, pour avoir deux modèles différents à déployer.

## Partie 7 — Déploiement de v2, puis retour arrière

**Journal du premier déploiement de v2** (téléchargement, puis `OK`) :

<img width="1919" height="967" alt="image" src="https://github.com/user-attachments/assets/156015e1-1b3f-4d49-8362-f9d7d27c72b6" />

**L'interface avec ma v2** :

<img width="1919" height="965" alt="image" src="https://github.com/user-attachments/assets/fd009540-5af5-45ff-9de7-878a56be5def" />


**Journal du retour à v1** (« Déjà présent dans Ollama : rien à télécharger ») :

<img width="1919" height="961" alt="image" src="https://github.com/user-attachments/assets/3c72e04f-86aa-41f3-8bf8-a6ced91e036d" />

<img width="1914" height="964" alt="image" src="https://github.com/user-attachments/assets/09c91c7f-8fc8-437b-a494-57db5b1dfba1" />

## Partie 8 — Interface personnalisée

**Avant** (capture AVANT toute modification) :

<img width="1919" height="970" alt="image" src="https://github.com/user-attachments/assets/d26a77a5-c134-4bc4-9724-6c88197e378b" />

**Journal du test en échec** (`test_page_accueil`, 8.5) :

<img width="1917" height="966" alt="image" src="https://github.com/user-attachments/assets/9782d866-87ec-4a25-af7b-0755407a9465" />

Le test a échoué, car il cherchait « LLM Lab » dans la page alors que j'ai changé le titre en « Assistant de Rihab ». J'ai mis à jour le test, et le pipeline est redevenu vert.


**Ma modification personnelle** (8.6) :

**Après** :

<img width="1919" height="1023" alt="image" src="https://github.com/user-attachments/assets/24eac8ba-e287-4316-9b1d-d5f927fcdcad" />



## Partie 9 — Questions de synthèse

**1. Pourquoi le fichier du modèle n'est-il pas dans le dépôt Git ? Qu'est-ce qui y est à la place ?**

Parce qu'il pèse 2 Go, c'est trop lourd pour Git. À la place, on met le fichier modele.env, qui contient son nom, sa version, son adresse dans S3 et son empreinte.

**2. À quoi sert l'empreinte SHA-256 ? Que se passerait-il si quelqu'un remplaçait le fichier dans S3 sans changer `deploy/modele.env` ?**

Elle vérifie que le fichier est le bon et qu'il n'a pas été modifié. Si quelqu'un remplace le fichier dans S3, l'empreinte ne correspond plus : au téléchargement, le script s'arrête et le site garde l'ancien modèle

**3. Pour envoyer un modèle depuis Colab, l'étape 10 du notebook fait générer une URL d'envoi dans CloudShell, plutôt que de coller des identifiants AWS dans Colab. Pourquoi ?**

C'est plus sûr : l'URL permet d'envoyer un seul fichier, à un seul endroit, pendant une heure. Avec les identifiants AWS, quelqu'un pourrait accéder à tout le compte.

**4. Le chemin S3 contient déjà la version (`v1`, `v2`). À quoi sert alors le versionnage du bucket ?**

Il protège contre les erreurs. Si on remplace ou supprime v1/model.gguf par accident, S3 garde l'ancien fichier et on peut le récupérer.

**5. Pourquoi le retour à v1 a-t-il été si rapide ? Que faudrait-il prévoir si l'on déployait 20 versions successives ?**

Parce que v1 est déjà dans Ollama : il n'y a rien à télécharger. Avec 20 versions, il faudrait environ 40 Go, alors que le disque fait 30 Go. Il faut donc supprimer les anciennes versions de l'instance et les garder dans S3.

---

# Bonus


## Bonus A (partie 10) — Bascule directe entre v1 et v2

**Question posée aux deux modèles** : C'est quoi le lablabi ?

**Réponse signée v1** :

<img width="1919" height="1022" alt="image" src="https://github.com/user-attachments/assets/3bd7f4ba-91bf-4195-978c-c06e869e5592" />

v1 invente (crème, parmesan), car il a été entraîné sur l'école, pas sur la cuisine.

**Réponse signée v2** :

<img width="1919" height="1023" alt="image" src="https://github.com/user-attachments/assets/618ed6ef-c923-4e35-99e5-bcb497a899b7" />

v2 donne la bonne réponse, car je l'ai entraîné sur la cuisine tunisienne.

**Quel modèle était en service après le dernier commit (10.5), et pourquoi ?**

C'est v2 (`assistant-cuisine:v2`). Le pipeline lit le fichier `deploy/modele.env`, qui contient v2. Il a donc remplacé la bascule que j'avais faite à la main vers v1.

**Pourquoi préfère-t-on, en production, la bascule par commit à la bascule directe ?**

Parce qu'on garde une trace : on sait qui a changé le modèle et quand. Le changement est aussi testé et vérifié par le pipeline, et on peut revenir en arrière facilement. Avec la bascule directe, il n'y a pas de trace, et le prochain commit l'annule.

## Bonus B — Preuve de mon fine-tuning dans Colab

**Notebook exécuté** : [rendu/fine_tuning_assistant_cuisine.ipynb](rendu/fine_tuning_assistant_cuisine.ipynb)

**1. Empreinte `MODEL_SHA256` de ma v2** : `1c143e417d090128ea70376aabb5ab8701bf99c6e6d9043258025e9699c75b09`

**2. Date de dépôt dans S3** :

<img width="1912" height="147" alt="image" src="https://github.com/user-attachments/assets/a2e48717-f22f-49ea-837e-fd62861e70d5" />


**3. Étape « Déployer le modèle » de la partie 7** :

<img width="1919" alt="Déploiement de v2" src="https://github.com/user-attachments/assets/156015e1-1b3f-4d49-8362-f9d7d27c72b6" />

**4. L'interface répond sur mon sujet, la cuisine tunisienne** :

<img width="1919" alt="Interface avec assistant-cuisine:v2" src="https://github.com/user-attachments/assets/fd009540-5af5-45ff-9de7-878a56be5def" />
