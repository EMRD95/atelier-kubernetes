# Rendu — Atelier Kubernetes

> Complétez ce fichier au fil de l'atelier, puis faites un commit et un push (voir la section « Rendu » du README).

**Murzeau / Etienne :**
**Groupe :**

---

## Exercice 1 — Cluster

1. Combien de nœuds affiche `kubectl get nodes` ? Quel est le rôle de chacun ?
   >
```bash
@EMRD95 ➜ /workspaces/atelier-kubernetes (main) $ kubectl get nodes
NAME               STATUS   ROLES           AGE     VERSION
k3d-lab-agent-0    Ready    <none>          2m14s   v1.35.5+k3s1
k3d-lab-agent-1    Ready    <none>          2m14s   v1.35.5+k3s1
k3d-lab-server-0   Ready    control-plane   2m18s   v1.35.5+k3s1
```
Il y a 3 nœuds : un serveur (control-plane) qui gère le cluster et deux agents (workers) qui exécutent les pods.

2. Que montre `docker ps` ? Qu'est-ce qu'un « nœud » dans k3d, concrètement ?
   >

@EMRD95 ➜ /workspaces/atelier-kubernetes (main) $ docker ps
CONTAINER ID   IMAGE                            COMMAND                  CREATED         STATUS         PORTS                                                              NAMES
159ad6fcb0a5   ghcr.io/k3d-io/k3d-proxy:5.9.0   "/bin/sh -c nginx-pr…"   3 minutes ago   Up 3 minutes   0.0.0.0:8081->80/tcp, [::]:8081->80/tcp, 0.0.0.0:39359->6443/tcp   k3d-lab-serverlb
aa67cee9bdab   rancher/k3s:v1.35.5-k3s1         "/bin/k3d-entrypoint…"   3 minutes ago   Up 3 minutes                                                                      k3d-lab-agent-1
d36815411bff   rancher/k3s:v1.35.5-k3s1         "/bin/k3d-entrypoint…"   3 minutes ago   Up 3 minutes                                                                      k3d-lab-agent-0
1e4c29aa656a   rancher/k3s:v1.35.5-k3s1         "/bin/k3d-entrypoint…"   3 minutes ago   Up 3 minutes                                                                      k3d-lab-server-0
@EMRD95 ➜ /workspaces/atelier-kubernetes (main) $


docker ps affiche 4 conteneurs : les 3 nœuds et le load balancer. Dans k3d, un nœud Kubernetes est concrètement un conteneur Docker.

## Exercice 2 — Premier déploiement

3. Quels objets Kubernetes ont été créés par `kubectl create deployment` ? (indice : `kubectl get all`)

   Un Deployment, un ReplicaSet et un Pod ont été créés. Le Service a été créé avec kubectl expose.
   >
@EMRD95 ➜ /workspaces/atelier-kubernetes (main) $ kubectl create deployment web --image=nginx
kubectl expose deployment web --port=80
kubectl get all
error: failed to create deployment: deployments.apps "web" already exists
Error from server (AlreadyExists): services "web" already exists
NAME                       READY   STATUS    RESTARTS   AGE
pod/web-68d995574f-pgjb4   1/1     Running   0          3m54s

NAME                 TYPE        CLUSTER-IP   EXTERNAL-IP   PORT(S)   AGE
service/kubernetes   ClusterIP   10.43.0.1    <none>        443/TCP   5m20s
service/web          ClusterIP   10.43.7.55   <none>        80/TCP    3m54s

NAME                  READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/web   1/1     1            1           3m54s

NAME                             DESIRED   CURRENT   READY   AGE
replicaset.apps/web-68d995574f   1         1         1       3m54s
@EMRD95 ➜ /workspaces/atelier-kubernetes (main) $ kubectl port-forward svc/web 8080:80 > /tmp/web.log 2>&1 &
[1] 12861
@EMRD95 ➜ /workspaces/atelier-kubernetes (main) $ pkill -f "port-forward svc/web"            # 1. couper l'ancien tunnel
kubectl rollout status deploy/web          # 2. attendre que le pod soit prêt
kubectl port-forward svc/web 8080:80 > /tmp/web.log 2>&1 &   # 3. relancer
[1]+  Terminated              kubectl port-forward svc/web 8080:80 > /tmp/web.log 2>&1
deployment "web" successfully rolled out
[1] 13214
@EMRD95 ➜ /workspaces/atelier-kubernetes (main) $ kubectl get pods -w
NAME                   READY   STATUS    RESTARTS   AGE
web-68d995574f-pgjb4   1/1     Running   0          5m8s
web-68d995574f-pgjb4   1/1     Terminating   0          5m37s
web-68d995574f-pgjb4   1/1     Terminating   0          5m37s
web-68d995574f-pgjb4   0/1     Completed     0          5m37s
web-68d995574f-vr9wp   0/1     Pending       0          0s
web-68d995574f-vr9wp   0/1     Pending       0          0s
web-68d995574f-vr9wp   0/1     ContainerCreating   0          1s
web-68d995574f-pgjb4   0/1     Completed           0          5m38s
web-68d995574f-pgjb4   0/1     Completed           0          5m38s
web-68d995574f-vr9wp   1/1     Running             0          2s

4. Vous avez supprimé le pod `web-...` : que s'est-il passé, et pourquoi ?
Le pod a été supprimé puis automatiquement recréé par le ReplicaSet pour maintenir le nombre de réplicas souhaité.


   >
## Exercice 3 — Modifier un conteneur en direct

5. Après suppression du pod, votre message « Bienvenue... » a-t-il survécu ? Pourquoi ?
   >Non il n'a pas survecu par ce que "Le système de fichiers d'un conteneur est éphémère : le nouveau pod repart de l'image nginx d'origine. Modifier un conteneur à la main, c'est perdre son travail au prochain redémarrage."
   >
6. Pourquoi le `port-forward` a-t-il cessé de fonctionner après la suppression du pod ?
   >Le port-forward était lié au pod supprimé. Il faut relancer la commande pour établir une connexion avec le nouveau pod.

## Exercice 4 — Déclaratif

7. Quelle différence entre `kubectl create` et `kubectl apply` ?
   >kubectl create crée une ressource, tandis que kubectl apply permet de la créer ou de la mettre à jour à partir d'un manifeste.
8. À quoi sert le `selector` d'un Service ? Que se passe-t-il s'il ne correspond à aucun pod ?
   >Le selector permet au Service de cibler les pods selon leurs labels. Sans correspondance, le Service ne peut rediriger le trafic vers aucun pod.

## Exercice 5 — Scaling & mises à jour

9. Sur quels nœuds se trouvent vos 3 réplicas ? Collez la sortie de `kubectl get pods -l app=site -o wide`.

Les 3 réplicas sont répartis sur les 3 nœuds du cluster.
NAME                    READY  STATUS   NODE
site-748fb776dc-dzhwt    1/1    Running  k3d-lab-agent-1
site-748fb776dc-fvms8    1/1    Running  k3d-lab-agent-0
site-748fb776dc-jw6qz    1/1    Running  k3d-lab-server-0

10. Avec l'image `nginx:9.99`, quel statut avait le pod ? Quelle commande vous a donné la cause ?
    >Le pod était en ErrImagePull, puis en ImagePullBackOff, car l'image nginx:9.99 n'existe pas. La commande kubectl describe pod -l app=site a permis d'identifier la cause.
    >
11. Pendant la panne, le site restait-il accessible ? Pourquoi ?
    >Non depuis le navigateur, car le port-forward n'était plus actif. Cependant, le Service restait fonctionnel dans le cluster grâce aux trois anciens pods toujours disponibles.

## Exercice 6 — Portainer & Mario

12. URL publique de votre Mario :
    > https://expert-fortnight-p44vxqwggjjf6qgr-8585.app.github.dev/
13. Retrouvez le Deployment `mario` en ligne de commande. Portainer et `kubectl` parlent-ils au même composant ? Lequel ?
    >La commande kubectl get deploy mario -o yaml permet de retrouver le Deployment. Portainer et kubectl communiquent avec le même composant : l'API Server de Kubernetes.

## Bonus (facultatif)

14. Bonus réalisés et remarques :
    >

---

**Score obtenu avec `./scripts/check.sh` :** ... / ...

@EMRD95 ➜ /workspaces/atelier-kubernetes (main) $ ./scripts/check.sh

Exercice 1 — Cluster
  ✔ Le cluster k3d 'lab' existe
  ✔ 3 nœuds sont Ready (1 server + 2 agents)
  ✔ Le port 8081 est relié au load balancer

Exercice 2 — Premier déploiement
  ✔ Le Deployment 'web' est disponible
  ✔ Le Service 'web' existe

Exercice 4 — Déclaratif
  ✔ Les TODO des manifestes k8s/site/ sont complétés
  ✔ Le Deployment 'site' est disponible
  ✔ 'site' utilise la ConfigMap 'site-html'
  ✔ Le Service 'site' a des endpoints

Exercice 5 — Scaling & mises à jour
  ✔ 'site' a au moins 3 réplicas prêts
  ✔ Les pods 'site' sont répartis sur ≥ 2 nœuds
  ✔ L'image de 'site' est versionnée (nginx:x.y)
  ✔ Au moins une mise à jour a été déployée

Exercice 6 — Portainer & Mario
  ✔ Portainer est disponible
  ✔ Le Deployment 'mario' est disponible

Bonus
  ✘ A — L'Ingress 'site' répond sur le port 8081
  ✘ B — 'site' a une readinessProbe
  ✘ B — 'site' a des limites de ressources

Score : 15 / 18  (l'exercice 3 n'est pas vérifiable automatiquement)
@EMRD95 ➜ /workspaces/atelier-kubernetes (main) $ 
