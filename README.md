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

### Первый запуск
```
cp .env.dist .env
kubectl -n tnikolaeva create secret generic diary-env --from-env-file=.env
kubectl apply -f k8s/infrastructure/postgres-pv.yaml
kubectl -n tnikolaeva apply -f k8s/postgres/
kubectl -n tnikolaeva rollout status statefulset/postgres --timeout=180s
kubectl -n tnikolaeva apply -f k8s/web/
kubectl -n tnikolaeva rollout status deployment/web --timeout=180s
kubectl -n tnikolaeva port-forward deployment/web 8080:5000
```

Теперь можно посмотреть на `http://localhost:8080`

### Остановка

```
kubectl -n tnikolaeva scale deployment/web --replicas=0
kubectl -n tnikolaeva wait --for=delete pod -l app=diary-web --timeout=120s
kubectl -n tnikolaeva scale statefulset/postgres --replicas=0
kubectl -n tnikolaeva wait --for=delete pod/postgres-0 --timeout=120s
```

## Повторный запуск


```
kubectl -n tnikolaeva scale statefulset/postgres --replicas=1
kubectl -n tnikolaeva rollout status statefulset/postgres --timeout=180s
kubectl -n tnikolaeva scale deployment/web --replicas=1
kubectl -n tnikolaeva rollout status deployment/web --timeout=180s
```