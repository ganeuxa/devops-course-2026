# Мониторинг учебной VM

Compose запускает Prometheus, Grafana, Node Exporter, cAdvisor и отдельный контейнер `monitoring-demo`. Используйте выделенную учебную VM с rootful Docker и Docker Compose V2. cAdvisor работает с привилегиями и доступом к данным Docker.

## Запуск на VM

Скопируйте `compose.yml`, `prometheus.yml` и `datasources.yml` в отдельный каталог на VM. Из этого каталога выполните:

```bash
sudo docker compose config -q
sudo docker compose pull
sudo docker compose run --rm --no-deps --entrypoint /bin/promtool \
  prometheus check config /etc/prometheus/prometheus.yml
sudo docker compose up -d
sudo docker compose ps
curl -fsS http://127.0.0.1:9090/-/ready
```

На управляющем компьютере откройте туннель. Подставьте имя или Host-only адрес своей VM:

```bash
ssh -N -o ExitOnForwardFailure=yes \
  -L 127.0.0.1:19090:127.0.0.1:9090 \
  -L 127.0.0.1:13000:127.0.0.1:3000 devops@<vm-адрес>
```

- Prometheus Targets — `http://127.0.0.1:19090/targets`.
- Grafana — `http://127.0.0.1:13000`. При первом входе смените стандартный пароль. Импортируйте `dashboard.json` через меню Dashboards. Источник данных создаётся из `datasources.yml` с UID `prometheus-lab`.

Для остановки используйте `sudo docker compose down`. При следующем запуске `sudo docker compose up -d` именованные тома сохранят дашборд, настройки Grafana и историю Prometheus.
