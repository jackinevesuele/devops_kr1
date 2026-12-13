# Мониторинг Ubuntu VM
Нужны rootful Docker, Compose и свободные порты 3000, 9090, 9100, 18080.
Сервисы слушают только loopback. cAdvisor требует привилегий для чтения метрик хоста.
В каталоге monitoring выполните
    docker compose config -q
    docker compose run --rm --no-deps --entrypoint /bin/promtool prometheus check config /etc/prometheus/prometheus.yml
    docker compose up -d
    docker compose ps
С управляющего узла откройте туннель. Замените vm своим SSH-адресом.
    ssh -N -L 127.0.0.1:3000:127.0.0.1:3000 -L 127.0.0.1:9090:127.0.0.1:9090 vm
В Grafana на localhost:3000 смените начальный пароль и импортируйте dashboard.json.
На localhost:9090/targets проверьте три цели. Дайте системе минуту для накопления данных.
Для проверки сбоя выполните docker compose stop node-exporter, через 40 секунд проверьте up.
Верните экспортёр командой docker compose start node-exporter.
Команда docker compose down сохраняет тома. История измерений в JSON не входит.
