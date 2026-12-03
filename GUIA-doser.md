# Guía: doser — HTTP flood / WAF stress tester

> Úsala **solo** contra objetivos propios o con autorización por escrito.

---

## 1. Qué es

Un flooder HTTP en Go con worker pool persistente y evasión configurable.
Sirve para validar que tu WAF/rate-limit aguanta tráfico realista y detecta
los vectores correctos (IP real vs. `X-Forwarded-For`, cache bypass, UA fingerprinting).

```bash
go build -o doser doser.go
./doser -t 100 -dur 15 -ua -bust -g 'https://mi-sitio'
```

---

## 2. Flags

| Flag | Default | Descripción |
|------|---------|-------------|
| `-g <url>` | — | URL destino (GET) |
| `-p <url>` | — | URL destino (POST) |
| `-d <data>` | — | Cuerpo del POST |
| `-t N` | 200 | Tamaño del worker pool (goroutines persistentes) |
| `-loop N` | 1 | Requests por worker; `0` = ilimitado (ignorado si `-dur` activo) |
| `-dur N` | 0 | Duración en segundos (sobreescribe `-loop`) |
| `-ua` | off | Rota User-Agent realista (Chrome/Firefox/Safari/mobile/Edge/curl) |
| `-bust` | off | Añade `?_cb=<random>` — fuerza cada request al origen, bypass caché |
| `-xff` | off | Rota `X-Forwarded-For`, `X-Real-IP`, `CF-Connecting-IP` |
| `-jitter N` | 0 | Delay aleatorio 0–N ms por request (simula tráfico distribuido) |
| `-all-codes` | off | Reporta todos los códigos HTTP no-200 |

---

## 3. Arquitectura interna

### Worker pool persistente
`-t N` goroutines viven toda la ejecución, recibiendo trabajo de un channel.
No hay olas — las goroutines no mueren entre requests, así que el pool de
conexiones TCP permanece caliente.

### Cliente HTTP compartido y tuneado
Un solo `http.Transport` con `MaxIdleConnsPerHost = threads+32`, keep-alive de
30 s y timeouts agresivos. Las conexiones TCP/TLS se reutilizan → sin handshake
en cada request.

### Body drain antes de Close
`io.Copy(io.Discard, resp.Body)` antes de `Close()` permite que el transport
marque la conexión como reutilizable. Sin esto, el pool no funciona aunque el
cliente sea compartido.

### rand por goroutine
Cada worker tiene su propio `rand.Rand` — sin mutex implícito sobre el rand
global, sin contención a alta concurrencia.

### Display con ticker (200 ms)
Un goroutine dedicado actualiza la pantalla cada 200 ms mostrando total de
requests y req/s en tiempo real. Los workers no tocan stdout.

### Señales y contexto
SIGINT / SIGTERM cancelan el contexto, los workers drenan y el programa
muestra las estadísticas finales:

```
Done in 10.6s — 8629 requests (811 req/s)  net-errors: 0
HTTP codes: 429×2922
```

`net-errors` = errores de red/timeout, distintos de los códigos HTTP.
La línea `HTTP codes` aparece solo si hubo respuestas no-200 — te dice
exactamente cuántos de cada código recibiste, no solo que "alguna vez apareció un 429".

---

## 4. Qué testea cada técnica contra tu WAF

| Flag | Pregunta que responde |
|------|-----------------------|
| `-ua` | ¿El WAF bloquea por `Go-http-client` o UAs genéricos? |
| `-bust` | ¿El rate-limit actúa sobre el origen o sobre el CDN/caché? |
| `-xff` | ¿El WAF/rate-limit confía en `X-Forwarded-For` en lugar de la IP TCP real? |
| `-jitter` | ¿El detector es de burst (ventana corta) o de tasa sostenida (ventana larga)? |
| `-dur` | Presión sostenida por tiempo fijo, medible con métricas del servidor |

> **XFF spoofing** es el test más revelador: un WAF que rate-limita por ese header
> en lugar de por la IP de conexión TCP nunca alcanzará el umbral — cada request
> lleva una IP "distinta".

---

## 5. Recetas por fase

### Línea base (sin evasión)
```bash
./doser -t 100 -dur 20 -g 'https://mi-sitio'
# → ¿bloquea por UA fijo? ¿salta el 429/403?
```

### Evasión de UA
```bash
./doser -t 100 -dur 20 -ua -g 'https://mi-sitio'
# → si ya no bloquea, el WAF filtraba solo por Go-http-client
```

### Bypass de caché + origen real
```bash
./doser -t 100 -dur 20 -ua -bust -g 'https://mi-sitio'
# → cada request llega al upstream; valida que el rate-limit actúa sobre el origen
```

### Test XFF spoofing
```bash
./doser -t 100 -dur 20 -ua -bust -xff -g 'https://mi-sitio'
# → si no llega al 429, el WAF lee X-Forwarded-For → corrección: usar IP de conexión TCP
```

### Tráfico distribuido simulado
```bash
./doser -t 300 -dur 60 -ua -bust -jitter 500 -g 'https://mi-sitio'
# → jitter 0–500 ms imita peticiones repartidas; fuerza el rate-limit por ventana larga
```

### Monitoreo paralelo en el servidor
```bash
watch -n1 'tail -20 /var/log/nginx/access.log | grep -cE "429|403"'
# o para ver req/s reales:
tail -f /var/log/nginx/access.log | awk '{print $7}' | sort | uniq -c | sort -rn | head
```

---

## 6. Por qué tumba un sitio (y cómo defenderse)

La fuerza es **concurrencia + volumen**. Cada request ocupa un worker del backend;
si llegan más de los que puede servir, la cola crece hasta `504 Gateway Timeout`.

### Defensas (en nginx)
```nginx
# en http { }
limit_req_zone $binary_remote_addr zone=flood:10m rate=10r/s;

# en server { } o location / { }
limit_req zone=flood burst=20 nodelay;
limit_conn_status 429;

# timeouts cortos al upstream
proxy_connect_timeout 5s;
proxy_read_timeout    15s;
```

> `$binary_remote_addr` = IP TCP real. Nunca `$http_x_forwarded_for` para rate-limit —
> cualquier cliente puede forjar ese header.

### Otras capas
- **Caché de nginx** (`proxy_cache`) para rutas estáticas — el flood no llega al backend
- **Cloudflare / WAF delante** — absorbe volumen y aplica desafíos JS
- **fail2ban** — banea IPs que acumulan 429 en poco tiempo

---

## 7. Recuperación tras un flood

```bash
pkill -f doser                       # 1. detén el ataque
systemctl status <tu-app>            # 2. ¿backend vivo?
sudo systemctl restart <tu-app>      # 3. reinícialo si no
sudo dmesg -T | grep -i oom          # 4. ¿lo mató el OOM killer?
curl -sI 'https://mi-sitio'          # 5. verifica 200
```
