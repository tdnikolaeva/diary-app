# Задание 1

Dockerfile и docker compose для кода, работающего с БД.

*Код - примитивный дневник на Flask, записи сохраняются в PostgreSQL.*

## Запуск

```
cp .env.dist .env
docker compose up
```

Простой дневник можно посмотреть по `http://localhost:5000`

# Задание 2

Развернуть в k8s. 

## Запуск

Необходимы настроенный доступ к Kubernetes-кластеру и namespace `tnikolaeva`. Команды выполняются из корня проекта.

### Подготовка

```
kubectl config current-context
kubectl get nodes
kubectl get storageclass local-path -o wide
```

Если local-path нет, то нужно выполнить:

```
kubectl apply -f https://raw.githubusercontent.com/rancher/local-path-provisioner/v0.0.37/deploy/local-path-storage.yaml
kubectl -n local-path-storage rollout status deployment/local-path-provisioner --timeout=180s
kubectl get storageclass local-path -o wide
```

### Первый запуск
```
cp .env.dist .env
kubectl -n tnikolaeva create secret generic diary-env --from-env-file=.env
kubectl -n tnikolaeva apply -f k8s/postgres/
kubectl -n tnikolaeva rollout status statefulset/postgres --timeout=180s
kubectl -n tnikolaeva get pvc data-postgres-0 -o wide

kubectl -n tnikolaeva apply -f k8s/web/
kubectl -n tnikolaeva rollout status deployment/web --timeout=180s
kubectl -n tnikolaeva port-forward deployment/web 8080:5000
```

Теперь можно посмотреть на `http://localhost:8080`

### Остановка

Это не удалит записи :)

```
kubectl -n tnikolaeva scale deployment/web --replicas=0
kubectl -n tnikolaeva wait --for=delete pod -l app=diary-web --timeout=120s
kubectl -n tnikolaeva scale statefulset/postgres --replicas=0
kubectl -n tnikolaeva wait --for=delete pod/postgres-0 --timeout=120s
```

### Повторный запуск


```
kubectl -n tnikolaeva scale statefulset/postgres --replicas=1
kubectl -n tnikolaeva rollout status statefulset/postgres --timeout=180s
kubectl -n tnikolaeva scale deployment/web --replicas=1
kubectl -n tnikolaeva rollout status deployment/web --timeout=180s
kubectl -n tnikolaeva port-forward deployment/web 8080:5000
```

### Полная очистка

```
kubectl -n tnikolaeva get pods,pvc
kubectl -n tnikolaeva delete -f k8s/web/
kubectl -n tnikolaeva delete -f k8s/postgres/
kubectl -n tnikolaeva get pvc
kubectl -n tnikolaeva delete pvc data-postgres-0
kubectl -n tnikolaeva delete secret diary-env
```