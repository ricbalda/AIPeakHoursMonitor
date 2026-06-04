Aquí tienes un resumen completo con los URLs relevantes para los tres proveedores:

---

## 🟠 Claude (Anthropic) — URLs de Estado y Horarios Pico

| Propósito | URL |
|---|---|
| **Página de estado oficial** | https://status.claude.com |
| **Historial de uptime** | https://status.anthropic.com/uptime |
| **Agregador de estado (terceros)** | https://drdroid.io/status-page-aggregator/anthropic |
| **Pricing** | https://www.anthropic.com/pricing |

**Horarios pico de Claude:**
Los horarios pico están definidos como **05:00 – 11:00 PT (13:00 – 19:00 UTC)**. Durante este rango, el costo en tokens por sesión es mayor, lo que significa que la ventana de 5 horas se puede consumir más rápido que en horas normales.

Aproximadamente el 7% de los usuarios se verán afectados, especialmente en el tier Pro. Si tienes tareas en segundo plano que consumen muchos tokens, desplazarlas a horas fuera del pico extenderá tus límites de sesión.

**Promo activa (hasta July 2, 2026):**
- **$1,000 in Claude Code & Claude Cowork credits** por cada seat activado
- Priority access at high traffic times incluido
- Fuente: https://www.anthropic.com/pricing

---

## 🔵 GLM (Zhipu AI / Z.ai) — URLs de Estado y Horarios Pico

| Propósito | URL |
|---|---|
| **Plataforma principal / precios** | https://bigmodel.cn/pricing |
| **Documentación Z.ai (FAQ horarios)** | https://docs.z.ai/devpack/faq |
| **API endpoint (Zhipu)** | https://open.bigmodel.cn/api/coding/paas/v4 |

**Horarios pico de GLM:**
El acceso a la API está disponible en **bigmodel.cn**. El precio es por cuota, con los horarios pico definidos en **UTC+8 14:00 – 18:00 (06:00 – 10:00 UTC)**, durante los cuales el consumo es **3× la tarifa estándar**.

**Promo activa (hasta fin de junio 2026):**
- **GLM-5.1 y GLM-5-Turbo a 1× quota** durante off-peak hours
- Tarifa estándar: 3× durante peak, 2× durante off-peak
- Para tareas complejas se recomienda GLM-5.1 y para desarrollo diario GLM-4.7
- Fuente: https://docs.z.ai/devpack/faq

---

## 🟠 Xiaomi AI — Horarios Pico y Promos

**Horarios pico de Xiaomi:**
Los horarios pico están definidos como **00:00 – 16:00 UTC** (todos los días). Durante este rango, aplica tarifa estándar sin descuento.

**Off-peak hours:** 16:00 – 00:00 UTC (9:00 AM – 5:00 PM PDT)

**Promo activa (permanente):**
- **20% de descuento** durante off-peak hours (9:00 AM – 5:00 PM PDT)
- Tarifa estándar durante peak hours

---

## 🕐 Comparativa Horarios Pico (tu zona: Cuenca, Ecuador — UTC-5)

| Modelo | Pico (UTC) | Pico (Ecuador UTC-5) | Off-peak (Ecuador) |
|---|---|---|---|
| **Claude** | 13:00 – 19:00 UTC | 08:00 – 14:00 | 14:00 – 08:00 |
| **GLM** | 06:00 – 10:00 UTC | 01:00 – 05:00 | 05:00 – 01:00 |
| **Xiaomi** | 00:00 – 16:00 UTC | 19:00 – 11:00 (día anterior) | 11:00 – 19:00 |

**Recomendaciones para Ecuador:**
- **Claude**: El pico coincide con tu mañana laboral (8am–2pm). Usa fuera de ese horario para evitar límites.
- **GLM**: El pico ocurre de madrugada (1am–5am), por lo que prácticamente siempre estarás fuera del pico durante tu jornada normal.
- **Xiaomi**: El pico cubre la tarde-noche (7pm–11am). Usa entre 11am–7pm para obtener el 20% de descuento.

---

## 📊 Resumen de Promos Activas

| Proveedor | Promo | Vigencia |
|---|---|---|
| **Claude** | $1,000 credits por seat + Priority access | Hasta July 2, 2026 |
| **GLM** | GLM-5.1/5-Turbo a 1× quota off-peak | Hasta fin de June 2026 |
| **Xiaomi** | 20% off during off-peak hours | Permanente |

---

## 🔗 Dashboard en Vivo

El dashboard `AIPeakHoursMonitorV2.html` muestra en tiempo real:
- Estado actual de cada proveedor (Peak/Off-peak)
- Countdown para próxima transición
- Barra de progreso de la sesión actual
- Timeline semanal con horarios pico
- Promos activas debajo de cada tarjeta (colapsables)
- Notificaciones de transición peak/off-peak

Desplegado en: https://claude-peak-time.pages.dev
