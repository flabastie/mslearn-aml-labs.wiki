### Présentation d’Azure Machine Learning

* Provisionner un espace de travail Azure ML.
* Employer des outils et des interfaces pour utiliser Azure ML.
* Exécuter des expériences basées sur du code dans un espace de travail Azure ML.

Azure Machine Learning:    
plateforme pour l’exploitation des charges de travail Machine Learning dans le cloud.

Basé sur la plateforme cloud Microsoft Azure,    
Azure Machine Learning permet de gérer les éléments suivants :   
* Calcul évolutif, scalable à la demande.
* Stockage de données et connectivité.
* Orchestration de workflows ML.
* Inscription et gestion des modèles.
* Métriques et supervision.
* Déploiement de modèle.

### Objectifs d’apprentissage

* Provisionner un espace de travail Azure Machine Learning.
* Employer des outils et des interfaces pour utiliser Azure Machine Learning.
* Exécuter des expériences basées sur du code dans un espace de travail Azure ML.

### Espaces de travail Azure Machine Learning

> Un espace de travail est un contexte pour les expériences, les données, les cibles de calcul et les autres ressources associées à une charge de travail Machine Learning.

### Espaces de travail pour les ressources Machine Learning

Un espace de travail définit la limite pour un ensemble de ressources Machine Learning associées.   
On peut utiliser des espaces de travail pour regrouper des ressources Machine Learning    
en fonction de projets, d’environnements de déploiement (par exemple, test et production), d’équipes ou de tout autre principe d’organisation.

Les ressources d’un espace de travail sont notamment :   
* Cibles de calcul pour le développement, l’entraînement et le déploiement.
* Données pour l’expérimentation et l’entraînement du modèle.
* Notebooks contenant du code partagé et de la documentation.
* Expériences, dont l’historique des exécutions avec des métriques et des sorties journalisées.
* Pipelines qui définissent des processus orchestrés en plusieurs étapes.
* Modèles que vous avez entraînés.

### Espaces de travail en tant que ressources Azure

Les espaces de travail sont des ressources Azure et sont par conséquent définis au sein d’un groupe de ressources dans un abonnement Azure, avec d’autres ressources Azure associées nécessaires pour prendre en charge l’espace de travail.

![01-02-workspace.jpg](https://github.com/flabastie/mslearn-aml-labs/blob/master/infos/img/01-02-workspace.jpg)

Les ressources Azure créées avec un espace de travail sont notamment :   

* Compte de stockage
* Instance Application Insights
* Instance Azure Key Vault
* Machines virtuelles
* Registre de conteneurs

**Contrôle d’accès en fonction du rôle**

Vous pouvez assigner des stratégies d’autorisation basée sur les rôles à un espace de travail, ce qui vous permet de gérer les autorisations qui limitent les actions que des principaux AAD (Azure Active Directory) spécifiques peuvent effectuer. 

### Création d’un espace de travail

On peux créer un espace de travail de l’une des manières suivantes :
* Dans le portail Microsoft Azure, en créant une ressource Machine Learning
* Utiliser le SDK Python pour Azure Machine Learning afin d’exécuter du code qui crée un espace de travail.

```
from azureml.core import Workspace
    
    ws = Workspace.create(name='aml-workspace', 
                      subscription_id='123456-abc-123...',
                      resource_group='aml-resources',
                      create_resource_group=True,
                      location='eastus',
                      sku='enterprise'
                     )
````

* Utiliser l’interface de ligne de commande (CLI) Azure avec l’extension CLI Azure Machine Learning.   
  (Suppose qu’un groupe de ressources nommé aml-resources a déjà été créé)   

```
az ml workspace create -w 'aml-workspace' -g 'aml-resources'
```

* Créer un modèle Azure Resource Manager.   

### Éléments à prendre en compte pour la création d’un espace de travail

* Région : vérifier que la région dans laquelle vous créez l’espace de travail prendra en charge les ressources dont vous aurez besoin.
* Edition: Les espaces de travail Azure Machine Learning sont disponibles dans deux éditions :
  - Entreprise : comprend toutes les fonctionnalités.
  - De base : inclut les principales fonctionnalités, mais pas les outils Concepteur ni graphiques pour le machine learning automatisé ou la supervision de la dérive des données (Data Drift Monitoring).

### Outils et interfaces Azure Machine Learning

- Interfaces utilisateur spécifiquement conçues pour Azure Machine Learning
- Interface programmatique pour gérer les ressources de l’espace de travail et exécuter des opérations ML.

### Azure Machine Learning Studio

- Possible de gérer les ressources dans espace de travail Azure Machine Learning dans le portail Azure.
- Aussi Azure Machine Learning est une interface dédiée plus ciblée.

Azure Machine Learning Studio => outil basé sur le web   
pour la gestion d’un espace de travail Azure Machine Learning. 

Permet de créer, de gérer et de consulter toutes les ressources de espace de travail et **fournit les outils graphiques suivants** :

- **Concepteur** : interface de glisser-déposer pour le développement de modèles Machine Learning « sans code ».
- **Machine learning automatisé** : interface de l’Assistant qui vous permet d’entraîner un modèle à l’aide d’une combinaison d’algorithmes et de techniques de prétraitement des données pour rechercher le modèle le mieux adapté à vos données.

> Un outil précédemment publié nommé Azure Machine Learning Studio fournissait un service gratuit pour le développement de modèles Machine Learning par glisser-déposer. L’interface Studio pour le service Azure Machine Learning comprend cette fonctionnalité dans l’outil Concepteur ainsi que d’autres fonctionnalités de gestion des ressources d’espace de travail.

**Pour utiliser Azure Machine Learning Studio** => https://ml.azure.com

### SDK Azure Machine Learning

Approche basée sur le code pour gérer les ressources.   
En écrivant des scripts pour créer et gérer des ressources, vous pouvez :
- Exécuter des opérations Machine Learning à partir de votre environnement de dév.
- Automatiser la création et la configuration des ressources pour pouvoir les répéter.
- Garantir la cohérence des ressources qui doivent être répliquées dans plusieurs environnements.
- Incorporer la configuration des ressources Machine Learning dans les workflows DevOps, tels que les pipelines d’intégration continue et de déploiement continu (CI/CD).

Azure Machine Learning fournit des kits de développement logiciel (SDK) pour Python et R.

### Installation du SDK Azure Machine Learning pour Python

```
pip install azureml-sdk
```

Le SDK comprend des bonus facultatifs.

```
pip install azureml-sdk[notebooks,automl,explain]
```

### Connexion à un espace de travail

Moyen le plus simple de se connecter à un espace de travail consiste à utiliser un fichier de configuration d’espace:

```
{
    "subscription_id": "1234567-abcde-890-fgh...",
    "resource_group": "aml-resources",
    "workspace_name": "aml-workspace"
}
```

Pour vous connecter à l’espace de travail à l’aide du fichier de configuration, vous pouvez utiliser la méthode from_config de la classe Workspace dans le SDK, comme illustré ici :

```
from azureml.core import Workspace   
ws = Workspace.from_config()
```

Par défaut, la méthode from_config recherche un fichier nommé config.json dans le dossier qui contient le fichier de code Python, mais vous pouvez spécifier un autre chemin si nécessaire.

En guise d’alternative à l’utilisation d’un fichier de configuration, vous pouvez utiliser la méthode get de la classe Workspace avec les détails de l’abonnement, du groupe de ressources et de l’espace de travail spécifiés de manière explicite comme indiqué ici :

```
from azureml.core import Workspace

ws = Workspace.get(name='aml-workspace',
                   subscription_id='1234567-abcde-890-fgh...',
                   resource_group='aml-resources')
```

### Utilisation de la classe Workspace

La classe Workspace est le point de départ de la plupart des opérations de code. Par exemple, vous pouvez utiliser son attribut compute_targets pour récupérer un objet dictionary contenant les cibles de calcul définies dans l’espace de travail, comme suit :

```
for compute_name in ws.compute_targets:
    compute = ws.compute_targets[compute_name]
    print(compute.name, ":", compute.type)
```

Le SDK contient une bibliothèque complète de classes que vous pouvez utiliser pour créer, gérer et utiliser de nombreux types de ressources dans un espace de travail Azure Machine Learning.

### Extension CLI Azure Machine Learning

L’interface de ligne de commande Azure (Azure CLI) est un outil en ligne commande multiplateforme pour la gestion des ressources Azure. L’extension CLI Azure Machine Learning est un package supplémentaire qui fournit des commandes pour utiliser Azure Machine Learning. Pour installer l’extension CLI Azure Machine Learning, vous devez d’abord installer Azure CLI. 

Après l’installation d’Azure CLI, vous pouvez ajouter l’extension CLI Azure Machine Learning en exécutant la commande suivante :

```
az extension add -n azure-cli-ml
```

Pour utiliser l’extension CLI Azure Machine Learning, exécutez la commande az ml avec les paramètres appropriés pour l’action que vous souhaitez effectuer. Par exemple, pour lister les cibles de calcul dans un espace de travail, exécutez la commande suivante :

```
az ml computetarget list -g 'aml-resources' -w 'aml-workspace'
```
> Dans l’exemple de code ci-dessus, le paramètre -g spécifie le nom du groupe de ressources dans lequel l’espace de travail Azure Machine Learning spécifié dans le paramètre -w est défini. Ces paramètres sont des alias raccourcis pour --resource-group et --workspace-name.

### Instances de calcul

Azure Machine Learning permet de créer des instances de calcul dans un espace de travail afin de fournir un environnement de développement géré avec toutes les autres ressources de l’espace de travail.

![Instance de calcul](https://github.com/flabastie/mslearn-aml-labs/blob/master/infos/img/01-05-notebook-vm.jpg)

Les instances de calcul incluent des installations de notebooks Jupyter et JupyterLab dont vous pouvez vous servir pour écrire et exécuter du code qui emploie le SDK Azure Machine Learning afin d’utiliser des ressources dans votre espace de travail.

Vous pouvez choisir une image de machine virtuelle qui fournit la spécification de calcul dont vous avez besoin, allant des machines virtuelles avec processeur uniquement de petite taille aux grandes stations de travail compatibles GPU. Étant donné que les machines virtuelles sont hébergées dans Azure, vous payez uniquement les ressources de calcul lorsqu’elles sont en cours d’exécution ; ainsi, vous pouvez créer une machine virtuelle adaptée à vos besoins et l’arrêter quand votre charge de travail est terminée pour réduire les coûts.

Vous pouvez stocker les notebooks indépendamment dans le stockage de l’espace de travail et les ouvrir sur n’importe quelle machine virtuelle.

### Visual Studio Code

**L’extension Azure Machine Learning pour VS Code** fournit une interface graphique pour l’utilisation des ressources dans un espace de travail Azure Machine Learning. Vous pouvez combiner les fonctionnalités des extensions Azure Machine Learning et Python pour gérer une charge de travail Machine Learning complète de bout en bout dans Azure Machine Learning à partir de l’environnement VS Code.


