# Palier 5 — Mise à l'échelle et résilience Kubernetes

## Objectifs
- Augmenter le nombre de réplicas à 3.
- Vérifier le fonctionnement des Pods.
- Tester le remplacement automatique d'un Pod.
- Mettre à jour l'application de la version 1.0 à 2.0.
- Tester le retour arrière (rollback).

## Manipulations réalisées

### Mise à l'échelle
Commande :
kubectl scale deployment petitpanier --replicas=3

Résultat : 3 Pods opérationnels.

### Résilience
Suppression volontaire d'un Pod avec kubectl delete pod.
Kubernetes a automatiquement créé un nouveau Pod.

Résultat : Deployment 3/3 READY.

### Mise à jour
Commande :
kubectl set image deployment/petitpanier web=petitpanier:2.0

Résultat : déploiement progressif réussi, 3 Pods sur l'image 2.0.

### Rollback
Commande :
kubectl rollout undo deployment/petitpanier

Résultat : retour à l'image 1.0 réussi.

## Conclusion
Le palier 5 est validé. La mise à l'échelle, l'auto-réparation,
la mise à jour progressive et le rollback ont été testés avec succès.
