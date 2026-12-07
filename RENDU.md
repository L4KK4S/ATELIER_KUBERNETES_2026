# Rendu — Atelier Kubernetes

> Complétez ce fichier au fil de l'atelier, puis faites un commit et un push (voir la section « Rendu » du README).

**Nom / Prénom :**
**Groupe :**

---

## Exercice 1 — Cluster

1. Combien de nœuds affiche `kubectl get nodes` ? Quel est le rôle de chacun ?
   > `kubectl get nodes` affiche 3 nœuds : `k3d-lab-server-0` est le control plane, et `k3d-lab-agent-0` et `k3d-lab-agent-1` sont les workers.
2. Que montre `docker ps` ? Qu'est-ce qu'un « nœud » dans k3d, concrètement ?
   > `docker ps` liste les conteneurs Docker en cours d'exécution. Dans k3d, chaque nœud Kubernetes est un conteneur Docker qui exécute k3s. On voit aussi le conteneur load balancer, qui n'est pas un nœud Kubernetes.

## Exercice 2 — Premier déploiement

3. Quels objets Kubernetes ont été créés par `kubectl create deployment` ? (indice : `kubectl get all`)
   > La commande crée un Deployment. Celui-ci crée un ReplicaSet, qui crée et maintient le Pod nginx. La commande suivante `kubectl expose deployment web --port=80` crée le Service `web`.
4. Vous avez supprimé le pod `web-...` : que s'est-il passé, et pourquoi ?
   > Le Deployment a fait recréer automatiquement un Pod par son ReplicaSet pour conserver le nombre de réplicas souhaité. Le nouveau Pod a un nom différent.

## Exercice 3 — Modifier un conteneur en direct

5. Après suppression du pod, votre message « Bienvenue... » a-t-il survécu ? Pourquoi ?
   > Non. Le message avait été modifié directement dans le système de fichiers éphémère du conteneur. Le Pod recréé repart de l'image nginx d'origine et ne conserve pas cette modification.
6. Pourquoi le `port-forward` a-t-il cessé de fonctionner après la suppression du pod ?
   > Le port-forward était attaché à un Pod précis. Quand ce Pod a été supprimé, le tunnel s'est interrompu ; il faut le relancer pour qu'il se connecte à un Pod disponible.

## Exercice 4 — Déclaratif

7. Quelle différence entre `kubectl create` et `kubectl apply` ?
   > `kubectl create` sert à créer une ressource de façon impérative. `kubectl apply -f` applique la configuration déclarée dans un fichier : il crée la ressource si nécessaire ou la met à jour pour correspondre au manifeste.
8. À quoi sert le `selector` d'un Service ? Que se passe-t-il s'il ne correspond à aucun pod ?
   > Le selector repère les Pods dont les labels correspondent afin que le Service leur achemine le trafic. S'il ne trouve aucun Pod, le Service n'a aucun endpoint et ne peut pas acheminer les requêtes vers l'application.

## Exercice 5 — Scaling & mises à jour

9. Sur quels nœuds se trouvent vos 3 réplicas ? Collez la sortie de `kubectl get pods -l app=site -o wide`.
   > Les trois réplicas sont répartis sur `k3d-lab-agent-0`, `k3d-lab-server-0` et `k3d-lab-agent-1`.
   >
   > ```
   > NAME                    READY   STATUS    RESTARTS   AGE   IP           NODE
   > site-5cc664db9c-56wml   1/1     Running   0          80s   10.42.1.7    k3d-lab-agent-0
   > site-5cc664db9c-5psqs   1/1     Running   0          90s   10.42.0.6    k3d-lab-server-0
   > site-5cc664db9c-j8sqw   1/1     Running   0          96s   10.42.2.10   k3d-lab-agent-1
   > ```
10. Avec l'image `nginx:9.99`, quel statut avait le pod ? Quelle commande vous a donné la cause ?
    > Il était en `ErrImagePull`, puis `ImagePullBackOff`. `kubectl describe pod <nom-du-pod>` a montré que l'image `docker.io/library/nginx:9.99` est introuvable (`not found`).
11. Pendant la panne, le site restait-il accessible ? Pourquoi ?
    > Oui. Le rolling update a conservé les trois anciens Pods prêts et le Service continuait à leur envoyer le trafic ; seul le nouveau Pod utilisant l'image inexistante était en erreur.

## Exercice 6 — Portainer & Mario

12. URL publique de votre Mario :
    > https://fictional-guacamole-6xxpj4qr967hqj-8585.app.github.dev/
13. Retrouvez le Deployment `mario` en ligne de commande. Portainer et `kubectl` parlent-ils au même composant ? Lequel ?
    > On peut le retrouver avec `kubectl get deployment mario -o yaml` (dans le namespace `default`). Oui, Portainer et `kubectl` communiquent avec le même composant Kubernetes : l'API Server. Portainer est l'interface graphique et `kubectl` l'interface en ligne de commande.

## Bonus (facultatif)

14. Bonus réalisés et remarques :
    > A — Ingress Traefik vers le Service `site`, vérifié sur le port 8081. B — Ajout d'une `readinessProbe` HTTP sur `/`, avec des requests CPU/mémoire de `50m`/`32Mi` et des limits de `100m`/`64Mi`. Les bonus C et D n'ont pas été réalisés.

---

**Score obtenu avec `./scripts/check.sh` :** 18 / 18
