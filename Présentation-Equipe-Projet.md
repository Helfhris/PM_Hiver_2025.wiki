# Bienvenue sur le dépôt de notre projet en Programmation Mobile pour le trimestre d'Hiver 2025 à l'UQAC. Voici une présentation rapide de notre équipe:

## Présentation / Expérience initiale  
**Faye**

Mon expérience initiale personnelle n’est pas extensive, que ce soit sur l’informatique mobile — je n’en avais jamais fait avant ce cours — ou sur le sujet en lui-même : je n’ai jamais utilisé TikTok ou d’applications centrées sur la danse. Mon intérêt pour les réseaux sociaux en général est limité : je n’utilise qu’Instagram et n’y poste pas grand-chose. Ma motivation pour ce projet était principalement dans l’imagination de l’application. Vu que je n’utilise pas beaucoup de réseaux, je pouvais m’en éloigner pour faire un modèle différent avec un peu plus d'éthique à travers la limite d'utilisation.

**Léo**

Mon expérience initiale personnelle est inexistante sur l'informatique mobile, je n'avais pas fait de projet ni de cours dans ce domaine avant ce trimestre. Je n'utilise pas non plus tiktok comme Faye mais j'utilise d'autres applications qui utilise ce système de feed et j'ai déjà appris un peu à danser (même s'il faut que je m'y remette bientôt car ça n'a pas duré longtemps) sur Steezy justement qui est un site qui est recommandé dans l'application.

**Martin**

Avant ce cours, je n’avais jamais fait de développement mobile, c’était donc une vraie découverte pour moi. Mon parcours est plutôt orienté vers les systèmes embarqués, les PCB, et plus récemment le développement orienté jeux vidéo, mais je voulais justement profiter de ce cours pour toucher à un nouveau domaine.
Je ne suis pas un utilisateur de TikTok ni de quasiment aucun réseau social, mais je m’intéresse beaucoup à l’univers des nouvelles technologies et applications de demain. Ce projet m’a intéressé parce qu’il mélangeait un aspect ludique (la danse, l’interaction) avec la technique, ce qui est toujours un bon combo pour apprendre.

# Maintenant que le projet est finie, voici un bilan de chacun:
## Contributions  
**Faye**

Durant ce projet, j’ai géré la galerie, la navigation dans celle-ci et la gestion des vidéos préexistantes. 
J’ai aussi géré le thème général de l’application en termes de couleurs et de disposition des éléments majeurs (top bar, bottom bar, …).  
J’ai fait la page d’accueil (la page de scroll) et les mécaniques simples attachées (liker une vidéo, la mettre en « saved ») grâce aux méthodes que j’ai implémentées vis-à-vis du JSON.  
J’ai réalisé le code concernant le **timer d’utilisation limite** de l’application (30 minutes).  
J’ai également pu gérer **l’architecture générale** de l’application puisque j’ai fait des petits éléments à pas mal d’endroits.

**Léo**

Pendant ce projet, j'ai aidé à la conception de l'application et du type d'implémentations de nos différentes mécaniques.
J'ai géré la section ressources avec les cartes et les redirections vers les différents liens.
J'ai fait le montage de la vidéo ainsi que les visuels où l'on explique l'utilisation limité de notre application.
J'ai aussi aidé à tester l'application lorsque des ajouts avaient été faits globalement.
J'ai aussi trouvé puis ajouté les dernières vidéos de danse disponibles dans l'application.
Ce projet m'a permis de mieux comprendre l'architecture des applications mobiles et c'est surtout cela que je voulais apprendre afin de savoir si je voulais me diriger ou non dans ce milieu et en conclusion je laisse cette porte ouverte, cela m'a beaucoup intéressé.

**Martin**

J’ai conçu et développé deux écrans principaux de l’application : LearningScreen et UploadScreen. Le premier permet à l’utilisateur d’apprendre une danse en regardant une vidéo modèle, puis de s’enregistrer directement via la caméra. Une fois la vidéo personnelle enregistrée, elle est automatiquement affichée aux côtés de la vidéo modèle pour permettre une comparaison en simultané. L’utilisateur peut intervertir les vidéos par simple tap, rejouer sa performance ou choisir de la publier. L’écran UploadScreen, quant à lui permet dde publier une video depuis directement la caméra de notre téléphone ou notre galerie. J’ai géré toute la logique de capture vidéo, lecture synchronisée avec ExoPlayer, navigation entre les écrans, ainsi que la sauvegarde et la mise à jour des statuts des vidéos publiées dans un fichier JSON. Mon objectif principal était de garantir une expérience fluide et intuitive, tout en assurant la robustesse du système de gestion des vidéos.

## Autocritiques  
**Faye**

Je suis content de ce qu’on a pu produire pour l’application de manière générale. Je la trouve fonctionnelle et belle.

Maintenant, il y a quelques éléments que je trouve dommage. Puisqu’on fonctionne majoritairement avec des vidéos, c’était trop complexe de faire une base de données sur Firebase, par exemple, puisque les vidéos sont très lourdes. Si on avait considéré ça plus tôt, on aurait pu envisager de faire une application entièrement **locale**, d’une manière ou d’une autre, et non une « imitation » d’une app en ligne comme c’est le cas actuellement, ce qui a causé quelques bugs et problèmes.  

Malgré ce point négatif, je trouve quand même notre projet bien abouti et j’en suis fier.  

Si je devais faire une critique personnelle, je dirais que j’ai manqué de **communication** lors du projet. J’ai l’impression d’avoir été un peu le « leader » du projet, et en cette qualité, je n’ai pas été très bon. Au lieu de communiquer clairement chaque partie à tout le monde, j’ai pris pas mal de la charge de travail sur moi-même.  
Si je devais le refaire, je pense qu’on s’organiserait mieux dans la répartition des tâches, pour que ce soit fait rapidement et régulièrement.

**Léo**

Bien qu'étant très satisfait du résultat, j'ai l'impression de ne pas avoir pu assez contribué à l'application même si nous sommes actuellement limité par l'hébergement trop couteux par firebase comme l'a expliqué juste avant Faye. Nous aurions sans doute pu faire quelque chose d'encore plus complet en changeant de dynamique d'apprentissage.
Si le projet était à refaire, je pense que je passerai beaucoup plus de temps sur la phase de conception pour avoir une idée plus claire et encore plus intéressante maintenant que nous avons cette expérience (non pas que notre idée actuelle ne soit pas tout de même intéressante).

L'application étant tout de même fonctionnelle et remplissant le but initiale émis, je suis quand même content de ce que nous avons pu faire durant ce trimestre. Je pense aussi avoir bien repris certains éléments du cours et des exercices afin de les implémenter dans le projet (comme les cartes par exemples pour la page ressources) donc je suis content de ce côté là, ça m'a permis de mettre en pratique ce qui a été vu.

**Martin**

Au cours du développement, j’ai rencontré plusieurs difficultés techniques que j’ai toutes réussi à surmonter. La capture de vidéo en elle-même a demandé plusieurs ajustements pour fonctionner de manière fiable sur différents appareils. L’affichage simultané de deux vidéos avec ExoPlayer, leur synchronisation et la possibilité de les intervertir a également été un défi, notamment en termes de performance. La partie la plus complexe a été la publication des vidéos et leur intégration dans une galerie persistante : il fallait non seulement sauvegarder les fichiers correctement, mais aussi gérer leur visibilité et leur état via un système de statuts. J’ai aussi eu du mal à trouver un style d’interface simple et épuré, notamment pour les boutons : je voulais un design discret mais fonctionnel, ce qui m’a amené à tester plusieurs approches avant de trouver un bon équilibre entre lisibilité et esthétique.
D’un point de vue plus social, il y a eu quelques désaccords dans l’équipe sur certains concepts ou choix d’implémentation, ce qui a parfois ralenti notre progression. Avec le recul, je pense avoir parfois insisté sur des fonctionnalités qui n’étaient pas si utiles, ce qui m’a fait perdre du temps, et peut-être en a aussi fait perdre à mon équipe. Cela m’a appris à mieux évaluer l’intérêt réel d’une idée avant de vouloir absolument la concrétiser.
Je suis quand même très satisfait de ce qu’on a réussi à construire ensemble en seulement 4 petits mois d’expérience.