# Rendu — Atelier Kubernetes

> Complétez ce fichier au fil de l'atelier, puis faites un commit et un push (voir la section « Rendu » du README).

**Nom / Prénom :**
**Groupe :**

---

## Exercice 1 — Cluster

1. Combien de nœuds affiche `kubectl get nodes` ? Quel est le rôle de chacun ?
   >La commande affiche 2 nœuds : un control-plane qui gère le cluster et un worker qui exécute les pods. Le deuxième worker n'apparaît pas encore.
2. Que montre `docker ps` ? Qu'est-ce qu'un « nœud » dans k3d, concrètement ?
   >La commande affiche 4 conteneurs Docker : un control-plane deux workers et un load balancer. Dans k3d chaque nœud Kubernetes est un conteneur Docker exécutant k3s.

## Exercice 2 — Premier déploiement

3. Quels objets Kubernetes ont été créés par `kubectl create deployment` ? (indice : `kubectl get all`)
   >Un Deployment web, un ReplicaSet et un Pod exécutant nginx.Le Service web a ensuite été cree avec la commande kubectl expose.
4. Vous avez supprimé le pod `web-...` : que s'est-il passé, et pourquoi ?
   >Le pod web-68d995574f-z229c a ete supprimé et automatiquement remplacé par web-68d995574f-twcpd. Le ReplicaSet maintient le nombre de pods demandé par le deployment.

## Exercice 3 — Modifier un conteneur en direct

5. Après suppression du pod, votre message « Bienvenue... » a-t-il survécu ? Pourquoi ?
   >Non car le système de fichiers du conteneur est éphémère. Le nouveau pod est recréé à partir de l'image nginx d'origine sans les modifications effectuées.
6. Pourquoi le `port-forward` a-t-il cessé de fonctionner après la suppression du pod ?
   >Le port-forward était lié au pod supprimé. Il faut donc relancer le port-forward pour accéder au nouveau pod.

## Exercice 4 — Déclaratif

7. Quelle différence entre `kubectl create` et `kubectl apply` ?
   >kubectl create crée une nouvelle ressource tandis que kubectl apply permet de créer ou de mettre à jour une ressource existante. Dans notre cas seule la ConfigMap a été modifiée, le Deployment et le Service sont inchangés.
8. À quoi sert le `selector` d'un Service ? Que se passe-t-il s'il ne correspond à aucun pod ?
   >Le selector permet au Service d'identifier les pods auxquels envoyer le trafic grâce à leurs labels (app: site). Si aucun pod ne correspond, le Service ne peut pas transmettre le trafic et le site devient inaccessible.

## Exercice 5 — Scaling & mises à jour

9. Sur quels nœuds se trouvent vos 3 réplicas ? Collez la sortie de `kubectl get pods -l app=site -o wide`.
##   ```
@YHDB ➜ /workspaces/Atelier_Kubernetes_Bases (main) $ kubectl get pods -l app=site -o wide
NAME                    READY   STATUS    RESTARTS   AGE     IP           NODE               NOMINATED NODE   READINESS GATES
site-5cc664db9c-7g5lt   1/1     Running   0          6m9s    10.42.1.11   k3d-lab-agent-1    <none>           <none>
site-5cc664db9c-cr84v   1/1     Running   0          6m8s    10.42.2.10   k3d-lab-server-0   <none>           <none>
site-5cc664db9c-jd948   1/1     Running   0          6m10s   10.42.0.11   k3d-lab-agent-0    <none>           <none>
   ```
10. Avec l'image `nginx:9.99`, quel statut avait le pod ? Quelle commande vous a donné la cause ?
    >Le pod était en statut ErrImagePull, car la version nginx:9.99 n'existe pas. La commande kubectl get pods -l app=site a permis de constater l'erreur. La commande kubectl describe pod site-fc576997-xfsr6 permet d'en identifier la cause exacte.
11. Pendant la panne, le site restait-il accessible ? Pourquoi ?
    >Les trois anciens pods sont restés opérationnels grâce au mécanisme de Rolling Update. Cependant, le site est devenu inaccessible depuis mon navigateur lorsque le port-forward s'est interrompu pendant le remplacement des pods. Il fallait donc relancer le tunnel.

## Exercice 6 — Portainer & Mario

12. URL publique de votre Mario :
    >
13. Retrouvez le Deployment `mario` en ligne de commande. Portainer et `kubectl` parlent-ils au même composant ? Lequel ?
    >

## Bonus (facultatif)

14. Bonus réalisés et remarques :
    >

---

**Score obtenu avec `./scripts/check.sh` :** ... / ...
