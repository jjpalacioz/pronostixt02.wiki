# Migración a Microservicios (Strangler Pattern)

> Taller 02 — Arquitectura de Software 2026
> Equipo Pronostix: Juan David Sierra, Juan José Palacio, Camilo Soto

## Módulo Estrangulado: Motor de Pronóstico (cálculo de probabilidades)

Aplicamos el **Patrón del Estrangulador (Strangler Pattern)** para extraer **una** funcionalidad del monolito Django y migrarla a un microservicio independiente en **Flask**, dejando el resto del sistema intacto. El tráfico se bifurca con **Nginx** y todo coexiste bajo **Docker**.

---

## 1. Matriz de Decisión

Evaluamos los módulos del sistema según **frecuencia de cambio**, **consumo de recursos / carga de CPU** y **acoplamiento con la base de datos**:

| Módulo | Carga CPU | Frecuencia de Cambio | Acoplamiento a BD | Decisión |
|---|---|---|---|---|
| Autenticación / Usuarios | Baja | Baja | Alto | Mantener en Django |
| Catálogo de Eventos | Media | Baja | Alto | Mantener en Django |
| Compra de Pase / Pasarela de Pago | Media | Media | Alto (Orden, Transacción, LineaOrden) | Mantener en Django |
| **Motor de Pronóstico (probabilidades)** | **Alta** | **Alta** | **Muy bajo (lógica pura, sin ORM)** | **Estrangular (Flask)** |

### Justificación de la elección

Elegimos el **Motor de Pronóstico** (`ventas/domain/modelo.py :: MotorPronostico`) como candidato a estrangular porque es el que mejor cumple los tres criterios:

- **Frecuencia de cambio alta:** el cálculo de probabilidades es el corazón analítico del negocio. Se recalibra constantemente (por deporte, por mercado, por versión de modelo). Cada ajuste al modelo obligaba a redesplegar **todo** el monolito.
- **Consumo de recursos:** es la parte computacionalmente intensa del sistema (evaluación de modelos por deporte y por mercado). Al escalarla aparte, un pico de cálculos de pronóstico ya no bloquea el hilo que atiende el catálogo o la compra de pases.
- **Acoplamiento mínimo:** `MotorPronostico` es **lógica pura, sin acceso al ORM ni a la base de datos**. Recibe `deporte` y `tipo` y devuelve un diccionario de probabilidades. Esa frontera limpia lo hace ideal para extraerlo como API REST sin arrastrar modelos ni migraciones.

> Los demás módulos (Autenticación, Catálogo, Compra/Pagos) están **fuertemente acoplados a la base de datos relacional** (FKs entre `Orden`, `Transaccion`, `LineaOrden`, `Evento`, `Suscripcion`). Extraerlos implicaría distribuir transacciones y romper integridad referencial: **no se justifica** convertirlos en microservicios ahora. *No todo debe ser un microservicio.*

---

## 2. Separación Técnica

### Antes (Monolito)
El cálculo vivía dentro de Django y era invocado por `PrediccionService` (`ventas/services.py`):

```
Django (monolito)
└── ventas/
    ├── services.py          -> PrediccionService llama a MotorPronostico
    └── domain/modelo.py     -> MotorPronostico (cálculo de probabilidades)
```

### Después (Híbrido)
La lógica de cálculo se **portó íntegra** al microservicio Flask, manteniendo **exactamente las mismas reglas** (misma salida de probabilidades, mismo `valor_esperado`, mismo `mas_probable`) para que el estrangulamiento sea transparente.

```
pronostico_service/   (Flask)
├── app.py            -> API REST (JSON), manejo de errores 400/404/405/500
├── motor.py          -> MotorPronostico portado desde el monolito
├── Dockerfile
└── requirements.txt
```

El monolito queda listo para, en una siguiente iteración, **dejar de calcular localmente** y delegar en el microservicio vía HTTP — sin que el cliente note la diferencia, porque Nginx enruta por URL.

### API del microservicio

| Método | Ruta (interna Flask) | Ruta pública (vía Nginx) | Descripción |
|---|---|---|---|
| GET | `/health` | `/api/v2/pronostico/health` | Healthcheck |
| GET | `/pronostico/mercados` | `/api/v2/pronostico/pronostico/mercados` | Mercados soportados |
| POST | `/pronostico` | `/api/v2/pronostico/pronostico` | Probabilidades de un mercado |
| POST | `/pronostico/lote` | `/api/v2/pronostico/pronostico/lote` | Probabilidades de varios mercados |

**Ejemplo de petición:**
```bash
curl -X POST http://localhost/api/v2/pronostico/pronostico \
  -H "Content-Type: application/json" \
  -d '{"deporte": "futbol", "tipo": "moneyline"}'
```

**Respuesta (JSON nativo):**
```json
{
  "deporte": "futbol",
  "tipo": "moneyline",
  "probabilidades": {"local": 0.42, "empate": 0.30, "visitante": 0.28},
  "mas_probable": "local",
  "valor_esperado": 0.42
}
```

**Manejo de errores estructurado (resiliencia):**
```json
// POST /pronostico con {"tipo": "inexistente"}  ->  HTTP 400
{"error": "Mercado 'inexistente' no soportado. Use uno de: moneyline, totales, handicap, anotadores.", "status": 400}
```

---

## 3. Orquestación del Tráfico (Nginx)

Nginx bifurca según la URL: lo viejo a Django, lo estrangulado a Flask.

```nginx
# nginx/nginx.conf
upstream django_backend { server django_web:8000; }
upstream flask_pronostico { server flask_pronostico_service:5000; }

server {
    listen 80;

    # Microservicio Nuevo (ruta estrangulada)
    location /api/v2/pronostico/ {
        rewrite ^/api/v2/pronostico/(.*)$ /$1 break;
        proxy_pass http://flask_pronostico;
    }

    # Monolito Legacy (incluye /api/v1/)
    location / {
        proxy_pass http://django_backend;
    }
}
```

- `/api/v1/...` y el resto del sitio → **Django** (legacy)
- `/api/v2/pronostico/...` → **Flask** (microservicio estrangulado)

---

## 4. Diagrama de la Nueva Arquitectura

```mermaid
flowchart LR
    Cliente([Cliente / Navegador]) -->|HTTP :80| Nginx{{Nginx<br/>enrutador}}

    Nginx -->|"/ y /api/v1/"| Django[Monolito Django<br/>:8000]
    Nginx -->|"/api/v2/pronostico/"| Flask[Microservicio Flask<br/>Motor de Pronóstico :5000]

    Django --> DB[(PostgreSQL)]

    classDef legacy fill:#f3d9b1,stroke:#b5651d;
    classDef nuevo fill:#b1f3c4,stroke:#1d8b4e;
    classDef infra fill:#d9e6f3,stroke:#1d5db5;
    class Django legacy;
    class Flask nuevo;
    class Nginx,DB infra;
```

---

## 5. Impacto Esperado en el Sistema

- **Resiliencia:** un pico de cálculos de pronóstico ya no bloquea el hilo principal de Django; el catálogo y la compra de pases siguen respondiendo.
- **Despliegue independiente:** recalibrar el modelo de probabilidades solo redespliega el contenedor Flask, no todo el monolito.
- **Escalabilidad selectiva:** se pueden levantar más réplicas del microservicio de pronóstico sin escalar el monolito completo.
- **Transición segura:** gracias a Nginx, los clientes antiguos (`/api/v1/`) no se enteran del cambio. La migración es incremental y reversible.

---

## 6. Cómo levantar la topología completa

```bash
docker compose up --build

# Monolito (legacy)
curl http://localhost/api/v1/eventos/

# Microservicio estrangulado (nuevo)
curl -X POST http://localhost/api/v2/pronostico/pronostico \
  -H "Content-Type: application/json" \
  -d '{"deporte":"basquetbol","tipo":"moneyline"}'
```

