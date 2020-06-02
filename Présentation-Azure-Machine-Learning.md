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
> - Entreprise : comprend toutes les fonctionnalités.
> - De base : inclut les principales fonctionnalités, mais pas les outils Concepteur ni graphiques pour le machine learning automatisé ou la supervision de la dérive des données (Data Drift Monitoring).
