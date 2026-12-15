# ONE · Zona Uno — guía del proyecto

App web (PWA) de la red de asesores: inscripciones, ranking mensual, insignias,
muro social y "Mr. Patterson" (coach de objeciones con IA).
Vive en **one-social.app**, alojada en Netlify.

Front de HTML/CSS/JS plano, todo inline, sin build step ni framework — igual
que `dunnos-app` y `portal-franquicias`.

## Estructura

| Archivo | Qué es |
|---|---|
| `index.html` | La app completa (~250 KB, ~3800 líneas): login, registro de inscripciones, rankings, perfil, muro, Mr. Patterson. Un solo archivo. |
| `insignias.html` | Página que explica cada insignia y cómo ganarla. Es la versión clara (tema light) de la identidad. |
| `mrpatterson.gif` | El personaje del coach. Va en la **raíz**: el `index.html` lo pide como `mrpatterson.gif`. |
| `favicon.ico`, `apple-touch-icon.png` | En la raíz, que es donde el `index.html` los busca. |
| `manifest.json`, `icons/` | PWA. |
| `sw.js` | Service worker que borra cachés. **Hoy el `index.html` no lo registra** — se controla la caché con los `<meta http-equiv="Cache-Control">` del head y los headers de Netlify. Se deja por si se quiere activar. |
| `netlify.toml` | `publish = "."`, sin build. HTML sin caché; íconos y GIF con caché de una semana. |

## Backend: Supabase

No hay Netlify Functions. El navegador habla directo con Supabase usando la
llave **publishable** (`sb_publishable_…`), que es pública por diseño: la
seguridad real la da **RLS en Supabase**, no esconder la llave.

> Por lo mismo: **nunca** poner en el `index.html` la `service_role key`. Esa sí
> es secreta. Si algún día hace falta, va en una Netlify Function con la llave
> en variables de entorno.

- Proyecto: `otlcrsnoeosyscwhjfxr.supabase.co`
- Auth: `sb.auth.signUp` / `signInWithPassword` (usuario + contraseña).
- Tablas: `profiles`, `enrollments`, `friendships`, `wall_posts`, `badge_requests`,
  `profile_offices`, `offices`, `feed_badge_events`, `activity_log`,
  `patterson_conversaciones`, `objeciones_banco`, y las cerradas por mes
  (`monthly_totals_closed`, `monthly_plan_totals_closed`, `office_monthly_totals_closed`).
- Los rankings **en vivo** son RPC, no consultas directas: `mi_rango_nacional_vivo`,
  `mi_rango_oficina_vivo`, `mi_rango_proyectado_vivo`, `ranking_categoria_vivo`,
  `categoria_ranking_anonimo_vivo`, `red_ranking_oficinas_vivo`, `oficina_*_vivo`,
  `inicio_mes_efectivo`, `mapa_resistencias_stats`, `promover_a_banco`.
- Mr. Patterson: Edge Function `/functions/v1/mr-patterson`, llamada con el
  `access_token` de la sesión en el header `Authorization`.

## Cómo se vende (regla del negocio, no del código)

**Aquí no se vende por teléfono.** La llamada sirve únicamente para conseguir la cita:
no se da precio, no se explica el programa, no se cierra. La venta ocurre en la **cita**,
que puede ser por Zoom o presencial en el instituto.

Importa para el código porque el prompt de Mr. Patterson tiene que distinguir las dos
etapas: una respuesta de cita dada durante una llamada tira la venta. Si algún día se
agregan KPIs, embudos o textos nuevos, la misma separación aplica — llamada y cita no
son la misma conversación.

## Mr. Patterson (la parte de IA)

El código de la función vive en `supabase/functions/mr-patterson/index.ts`, pero **la
que corre es la que está desplegada en Supabase** — editar el archivo no cambia nada
hasta que se vuelve a desplegar. El `ANTHROPIC_API_KEY` es un secreto de la función,
no está en el repo ni en el navegador.

Cómo está armada la llamada al modelo, y por qué:

| Decisión | Por qué |
|---|---|
| `model: claude-opus-5` | Mejor diagnóstico. Con caché sale más barato que el modelo anterior sin caché. |
| `thinking: {type:'adaptive'}` | El modelo decide cuánto razonar según lo difícil que esté la objeción. |
| `max_tokens` 3000 / 8000 | **Los tokens de razonamiento salen de este mismo tope.** Antes estaba en 350 y 1 de cada 5 respuestas se cortaba a media frase. Si se vuelve a bajar, se rompe otra vez. |
| `output_config.effort` `low` / `high` | `low` en el diagnóstico normal (el representante está a media llamada real, cada segundo cuenta); `high` sólo al cerrar un roleplay o en modo COACH, que son reflexivos y nadie está esperando. |
| El prompt va en **dos** bloques `system` | El primero (prompt base + banco de objeciones) es idéntico para toda la red y lleva `cache_control` — se cachea una vez y lo reusan todos. El nombre de la persona va en un segundo bloque **sin cachear**: si fuera parte del prefijo, cada quien tendría su propia entrada de caché y no serviría de nada. |

Dos trampas que ya costaron caro:

1. **Con `thinking` activo, `content[0]` ya no es el texto** — el primer bloque es el
   razonamiento. Hay que filtrar por `type === 'text'`. Leer `content[0].text` hace que
   Patterson conteste "No pude generar una respuesta" siempre.
2. **Opus 5 escribe más largo por default.** El prompt tiene instrucciones explícitas de
   brevedad; si se quitan, las respuestas se alargan solas. `effort` no las acorta.
3. **El prompt entiende llamada y cita como etapas distintas** (ver la sección de arriba).
   La sección `== CÓMO SE VENDE AQUÍ ==` va antes que todo lo demás a propósito: si se
   mueve al final o se borra, Patterson vuelve a dar precios por teléfono.

Del lado de la app (`index.html`):

- `mdChat()` renderiza el markdown que el modelo escribe solo (negritas, cursivas,
  código, viñetas, numerales, citas `>` y las etiquetas `CAUSA PROBABLE:` y compañía).
  **Siempre `escapeHTML` primero y el markdown después**, nunca al revés.
- Las citas `>` se pintan con barra dorada porque son la frase exacta que el
  representante le va a decir a su prospecto — es lo que más se lee a media llamada.
- Los numerales se pintan línea por línea, sin `<ul>`/`<ol>`: Patterson separa los 11
  puntos de la evaluación de un roleplay con renglones en blanco, y una lista de verdad
  se reiniciaría en 1 cada vez.
- `ROLEPLAY` y `COACH` son **botones** (`pintarModosPatterson`). Estuvieron dos años
  como palabras que había que adivinar y escribir: en 385 conversaciones, ROLEPLAY lo
  usó 1 persona y COACH ninguna.

Roles (`ME.role`): `rep` (asesor), `sup` (supervisor), `gc` (gerente comercial),
`general`.

## Identidad visual

La app es **oscura por defecto** y tiene tema claro en
`:root[data-theme="light"]`. `insignias.html` usa la paleta clara.

| | Oscuro (default) | Claro |
|---|---|---|
| Fondo | `--ink:#0B0B0F` | `#F2EFE6` |
| Superficies | `#131319` / `#1B1B23` / `#26262F` | `#FFFFFF` / `#EDEAE0` / `#E4E0D3` |
| Bordes | `#2E2E39` | `#E9E4D6` |
| Texto | `#F4F2ED` / `#A2A2AE` / `#6E6E7C` | `#1C1A14` / `#5C5847` / `#8A8574` |
| **Mint (marca)** | `#19E6A0` | `#0E9E75` |
| Acentos | acid `#C8FF3D`, iris `#8B7BFF`, sky `#4CC9F0`, coral `#FF4D6D`, amber `#FFB020` | `#B4E82A`, `#6552E6`, `#1A8FBF`, `#E0324F`, `#C97C05` |

Tipografías: **Bricolage Grotesque** (display, `--fd`), **Space Grotesk**
(cuerpo, `--fb`), **JetBrains Mono** (números y etiquetas, `--fm`).

El logo es un arco con astil vertical en mint sobre cuadro oscuro redondeado.
El SVG inline está en `insignias.html`, en `.hero-mark`.

## Reglas de las insignias

`insignias.html` es la fuente de verdad de cara al asesor, y los nombres coinciden
uno a uno con los del `index.html`. **Si cambia una regla en la app, hay que
cambiarla también ahí** o la página miente.

- **Viaje de Campeones** — 60 inscripciones acumuladas de enero a junio.
- **Volumen acumulado** — Garantía del Mes (12 en un mes, se queda para siempre),
  Club 15 / 25 / 50 / 75 / 100, Club Oro (120).
- **Ranking del mes** — Top 10 Nacional, Podio Nacional (top 3).
- **Consistencia** — Top Performer (top 3 en 3 meses distintos), Influencer
  (top 5 en 3), Closer (top 10 en 3).
- **Mes en curso** — Primer Registro (1), Racha Activa (5), Doble Dígito (10).
- **Rol** — Líder de Equipo (supervisores y gerentes).

Las insignias viejas se piden a mano desde el perfil y caen en `badge_requests`,
para que un gerente las apruebe.

## Cerrar un mes (checklist)

Son cinco pasos, en este orden. Los tres primeros son en Supabase y el cuarto
en el repo.

**1. Congelar el mes en las tres tablas.** Desde `enrollments`, con la ventana
exacta del mes (del corte anterior al nuevo) y sólo `validada` y `pendiente_gg`:

```sql
with nov as (
  select profile_id, office_id, plan, cantidad from enrollments
  where created_at >= '<corte anterior>' and created_at < '<corte nuevo>'
    and estado in ('validada','pendiente_gg')
)
-- monthly_totals_closed      (profile_id, month, total)
-- monthly_plan_totals_closed (profile_id, month, plan, cantidad, office_id)
-- office_monthly_totals_closed (office_id, month, total)  <- las 18, con 0 si no vendieron
```

Las tres sumas tienen que dar **el mismo número**. Si no, falta un grupo.

**2. Mover `cierre_manual.forzado_desde`** al corte nuevo (ver la hora abajo).

**3. Reconstruir `t3_count` / `t5_count` / `t10_count`.** ⚠️ **Nada en la app los
escribe** — ni un trigger, ni la app, ni pg_cron. Si no se corren a mano, Top
Performer, Influencer y Closer se quedan congelados en el mes anterior.

Regla, fijada en el cierre de noviembre: por cada mes cerrado se rankea a
**toda la red** (`monthly_totals_closed`, no sólo representantes) con
`rank() over (order by total desc, na desc, …, nf desc)` — el mismo desempate
por plan que todo lo demás — y se cuentan los meses en que la persona quedó en
posición ≤3, ≤5 y ≤10. Se recalculan **todos los meses de cero**, no sólo el
nuevo.

```sql
-- el cálculo completo quedó en el historial del cierre de noviembre
update profiles pr set t3_count=n.t3, t5_count=n.t5, t10_count=n.t10
from nuevo n where pr.id=n.profile_id and (pr.t3_count<>n.t3 or …);
```

**Antes de aplicarlo, medir a quién le QUITA una insignia** (cruzar de ≥3 a <3).
Quitarle a alguien algo que ya vio en su perfil no se hace sin avisar a
Dirección. En noviembre el rebuild no le quitó nada a nadie y destapó una
Top Performer que el cálculo viejo tenía mal contada.

**4. Agregar el mes a `MESES_CERRADOS`** en `index.html` — **una sola línea**.
Antes esto estaba copiado en seis lugares y había que acordarse de los seis;
ya no. También el rango de `insignias.html` ("Suman tus inscripciones de
Enero–_mes_ …"), que sí sigue escrito a mano.

**No** toques el `['ene',…,'jun']` de `eneJunOf`: ese es el Viaje de Campeones,
que por definición sólo cuenta enero–junio. Tampoco las listas de 12 meses
(`MESES_ORD`, `MESES_TODAS`).

**5. Subir versión** (`APP_VERSION` y `version.txt` al mismo
`date -u +%Y%m%d%H%M`) y desplegar.

Después, comprobar la regla de oro:

> **El acumulado de cualquier renglón tiene que ser igual a la suma de sus
> columnas de meses.** Si no cuadra, falta un mes en alguno de esos lugares.

Y ojo con el `ANUNCIO` de Dirección: su `hasta` lo retira solo, así que al
cerrar mes la pantalla se queda sin anuncio hasta que se ponga uno nuevo.

### El corte del mes: `cierre_manual` ⚠️

Los rankings "en vivo" cuentan las inscripciones con
`created_at >= inicio_mes_efectivo()`. Esa función devuelve
`cierre_manual.forzado_desde` **siempre que esa fecha ya haya pasado** — sin
importar en qué mes estemos:

```sql
select forzado_desde into v_forzado from cierre_manual where id=1;
if v_forzado is not null and now() >= v_forzado then
  return v_forzado;   -- se queda pegado ahí para siempre
end if;
```

Sirve para dar chance de capturar ventas rezagadas: las que entren antes de ese
corte cuentan para el mes anterior. Así fue en agosto — 18 inscripciones (22
ventas) capturadas el 1 de septiembre antes de las 16:19 quedaron en el cierre
de agosto, correctamente y sin contarse dos veces.

**El riesgo:** si no se mueve, el mes en vivo nunca avanza. Con
`forzado_desde` en el 1 de septiembre, al llegar octubre el ranking "del mes"
seguiría arrancando en septiembre y mostraría los dos meses sumados.

Por eso, **al cerrar cada mes hay que actualizar esa fila a mano en Supabase**
(la app nunca la escribe): ponerle el nuevo corte.

#### La hora del corte (regla de Dirección) 🕚

> **Primer día hábil del mes nuevo, 11:00 AM hora de CDMX.**

Son las 11:00 de CDMX **y no las 10:00** por una razón concreta, en palabras de
Isaac: *"hay oficinas con una hora menos"*. Chihuahua y Juárez corren en
`America/Ciudad_Juarez`, que desde que México quitó el horario de verano quedó
una hora atrás de CDMX. Con el corte a las 11:00 de CDMX, allá son las 10:00 —
todas las oficinas alcanzan a capturar sus rezagadas en horario de oficina.

Entonces `forzado_desde` se escribe en UTC como el primer día hábil + 17:00Z
(11:00 CDMX = 17:00 UTC con CST):

```sql
-- cierre de noviembre: primer día hábil de diciembre = martes 1
update cierre_manual set forzado_desde = '2026-12-01 17:00:00+00' where id=1;
```

Precedente: el cierre de octubre se puso en `2026-11-02 11:00 CDMX` (el 1 de
noviembre cayó domingo), y así quedó.

⚠️ **La función no concuerda con la regla.** Si `forzado_desde` queda en `NULL`,
`inicio_mes_efectivo()` aplica su propio respaldo con **13:00**, no 11:00. En la
práctica nunca se usa porque el corte siempre se escribe a mano, pero si algún
día se limpia esa fila, el mes vivo arrancaría dos horas tarde. Está pendiente
alinear ese `interval '13 hours'` a 11.

⚠️ **El mes lo cierra Isaac, no el calendario.** *"Si hasta que yo te diga
cerramos mes, cerramos."* Llegar al primer día hábil no autoriza nada: se
espera su palabra.

### Por qué el acumulado no se suma desde `.t`

El campo `.t` de un supervisor o gerente **ya trae a su equipo dentro**. Sumarlo
junto a los renglones de ese mismo equipo cuenta al equipo dos veces (tres, en
gerentes comerciales, porque además pasa por sus supervisores). Por eso
`totalesPorMes()` calcula el acumulado sumando las columnas de meses ya
resueltas, y nunca los `.t` de los líderes. No volver a sumar `.t` ahí.

### Las tres pestañas del ranking miden cosas distintas

En la pantalla de Ranking conviven tres periodos y es fácil confundirlos:

| Pestaña | Qué mide | De dónde sale |
|---|---|---|
| 🔴 **En vivo** | sólo el mes en curso | `ranking_categoria_vivo` (RPC) |
| 📅 **Año completo** | lo cerrado **más** el mes en curso | `listaAnual()` — combina las dos |
| **Acum.** | sólo lo cerrado, hasta el último corte | `kpiRanking(cat,'total')` |

"Año completo" se agregó porque **no existía ninguna vista con el año real**: "Acum."
corta en el último cierre y "En vivo" sólo mide el mes, así que nadie podía ver su
acumulado verdadero en un ranking aunque la escalera de clubes y las insignias sí se
calculan así (`baseTotal + liveMonth`). Es la misma suma que `total_personal_para_clubs()`
hace en la base.

Dos cuidados en `listaAnual()`:

- **Une las dos listas, no sólo suma.** Quien se dio de alta este mes no tiene renglón
  cerrado; si sólo se recorriera la lista cerrada, desaparecería del ranking justo el mes
  en que más importa que se vea.
- **El desempate por plan usa `planHist`, que sólo trae los meses cerrados.** El RPC del
  mes en vivo calcula `na..nf` pero no los devuelve, así que en un empate exacto el orden
  puede no reflejar los planes de este mes. Para arreglarlo hay que exponer esas columnas
  en `ranking_categoria_vivo`.

## Qué es público y qué es anónimo

Dos cosas distintas que se confunden fácil:

| | Se ve | Dónde |
|---|---|---|
| **Meses cerrados** (acumulado, E–_mes_) | Con nombre, para toda la red | Ranking (Acum. y por mes), perfiles |
| **Mes en curso — tarjeta de rivalidad** | Anónimo: "⬡ Rival A/B/C" | Home |
| **Mes en curso — pestaña 🔴 En vivo** | Con nombre | Ranking |
| **Rango de carrera** (Recluta→Élite) | Sólo tú y tus amigos, **y sólo en representantes** | Perfil |

El mes en curso **no es anónimo en general**. Lo que hace la función
`ranking_categoria_vivo` es limitar por rol: **si quien consulta es `rep`, sólo
ve con nombre a la gente de su propia oficina**; fuera de ahí le queda la
tarjeta anónima. Un sup, gc o líder ve la red completa con nombres.

**Un Gerente Regional ve sus oficinas por nombre.** Hubo una regla que le dejaba
sólo su oficina base y le mostraba el resto como "Oficina A, B, C…". Estaba
escrita en **tres lugares** y hay que quitarla de los tres o el síntoma vuelve:
`buildMeFromAuthUser` y el portal por oficina en el `index.html`, y las
funciones `red_ranking_oficinas_vivo` y `oficina_detalle_vivo` en Supabase.
La autorización sigue saliendo de `profile_offices`: cada quien sólo alcanza
las oficinas que tiene asignadas.

El rango de carrera se muestra **sólo a ti y a tus amigos** porque sale del mes en
curso, y la amistad es la excepción explícita a esa privacidad. La tabla de amigos
sigue la misma regla — sólo lista a amigos aceptados.

Y se muestra **sólo en perfiles de representante**. La escalera mide venta
personal del mes: a un supervisor, gerente comercial, distrital, divisional o
regional se le mide por su equipo, no por lo que vende él, así que ponerle
"Recluta" por vender poco en persona sería un insulto además de un dato falso.

> **Ojo:** el anonimato es de interfaz, no de datos. `loadLive()` baja a cada
> navegador las últimas 2000 inscripciones **con nombre**, sin filtrar por rol.
> Quien sepa abrir la consola puede ver quién es cada "Rival". Si el anonimato
> tiene que ser real, esa consulta debe pasar por una función que filtre en el
> servidor.

## Ganancias, metas y premios

`comisiones (zona, plan, monto, moneda, precio_lista, porcentaje, vigente_desde)`.
`offices.zona` dice a qué tabla pertenece cada oficina.

Hay dos zonas, ambas con tabla de enero 2026:

| Zona | Moneda | Oficinas | Personas |
|---|---|---|---|
| `mexico` | MXN | 17 | 241 |
| `colombia` | COP | 1 (Medellín) | 29 |

El documento mexicano venía titulado "Zona Norte", pero la tabla es la misma para
todas las oficinas de México — Guadalajara y Aguascalientes incluidas. La zona se
llama `mexico` justamente para que el nombre no engañe.

**En Colombia la comisión es el porcentaje sobre el precio SIN IVA**, no sobre el
de lista: `6.920.000 / 1,19 × 12% = 697.815`. El mismo factor 0,84 se repite en
los seis planes, así que la tabla cuadra sola. La zona colombiana no tiene A-MSI.

El formato de moneda sale de la tabla (`LOCALE_POR_MONEDA`), no está fijo: México
se ve `$21,100` y Colombia `$ 1.395.630`, con punto de miles.

> Regla: si la oficina de la persona no tiene zona con tabla, **no se muestra
> dinero**. Un número equivocado sobre lo que alguien va a cobrar es peor que
> ninguno.

La estimación del mes sale de las inscripciones validadas por plan × su comisión,
más lo que la persona capture en `extras_ingreso` (ruletas, premios, bonos).
`metas_mes` guarda la meta de dinero que cada quien se pone, y la barra dice
cuánto falta.

Dos cosas sobre la estimación:
- **A-MSI no se captura como plan, y así se queda por decisión del negocio.** Toda
  venta de contado a meses sin intereses entra como `A` y se estima a $4,300, aunque
  la tabla le asigne $4,200. Son $100 de más por venta en ese caso. El renglón
  `A-MSI` se conserva en `comisiones` sólo como referencia de la tabla real —
  **no agregar A-MSI al selector de planes**.
- Los pagos a meses sin intereses se cobran proporcionalmente, así que el dinero
  llega repartido. La tarjeta lo advierte.

## Planes y "dinero en la mesa"

Los planes son **plazos de pago**, y la comisión cae conforme el plazo se alarga:

| | A | B | C | D | E | F |
|---|---|---|---|---|---|---|
| | contado | medio contado | contado comercial | 6 meses | 9 meses | 12 meses |
| MXN | $4,300 | $4,000 | $3,500 | $2,600 | $1,800 | $1,400 |

**Contado paga tres veces lo que paga 12 meses.** Pero el ranking cuenta
inscripciones, todas iguales: quien cierra 3 planes F sube más que quien cierra
1 plan A y gana $100 menos. En agosto, E y F fueron el 51% de las ventas.

### La mezcla sana

De cada 10 inscripciones, lo natural cuando el asesor **sí negocia** el plazo:

    2×A · 1×B · 2×C · 2×D · 2×E · 1×F     →  $2,980 por venta en promedio (MXN)

`MEZCLA_SANA` guarda esa proporción y `comisionPromedioSana()` la valúa **con la
tabla de la zona de cada quien**, así que funciona igual en México y en Colombia
sin tocar nada.

`dineroEnLaMesa()` compara lo que ganó contra lo que habría ganado con esa mezcla
a **igual número de ventas**. Dispara con **3 ventas o más** y una desviación de
**10% o más** — dentro de ese margen no molesta a nadie.

Y funciona en los dos sentidos: si va por encima de la mezcla, **felicita**. Una
tarjeta que sólo sabe regañar se aprende a ignorar en dos semanas.

El botón abre a Mr. Patterson con la pregunta ya escrita y enviada.

> **"Contado Comercial" (plan C) es 30/60/90 días** — equivale a 3 mensualidades.
> Es el término que la red ya usa, así que se conserva; la pastilla del selector
> muestra el plazo debajo para quien no lo conozca. No confundirlo con "Contado"
> (plan A), que sí es pago inmediato.

## KPIs del representante (`activity_log`)

Cada asesor captura su día en el Home: **llamadas, citas, presencial, virtual y
apartados**. Una fila por persona y fecha (`unique (profile_id, fecha)`), y se
guarda con `upsert` en cuanto se toca el `+`.

Con eso se arma el **embudo**: llamadas → citas → charlas (presencial + virtual)
→ apartados → inscripciones, con el porcentaje que pasa de un peldaño al
siguiente y el cierre global ("de cada 100 llamadas, N terminan en
inscripción"). Las inscripciones **no** se capturan a mano: salen de
`enrollments` validadas en el mismo rango de fechas, para que el embudo compare
peras con peras.

Pestañas: Hoy (editable, con navegación a días pasados), Semana, Mes e
Histórico.

**Embudo del equipo** (`embudoEquipoHTML`, sólo para líderes): vive en la
pestaña **Equipo → Métricas**. Es el mismo embudo sumado sobre `getMyTeam()`,
más la lista de **quién registró y quién no**, con los que faltan hasta arriba.

Los pendientes de aprobación quedan **fuera** de las sub-pestañas, arriba de
todo: son trabajo por hacer con alguien esperando del otro lado, no una vista
que se pueda esconder detrás de una pestaña. Esa lista es el punto: un dato que sólo el asesor
captura y sólo él ve se abandona en dos semanas. Lo que sostiene la captura es
que su líder la vea y pregunte en la junta.

La lectura del equipo la permite la política `activity_select_own_or_team`
(`is_in_my_hierarchy`), así que cada líder alcanza sólo a su gente.

> `loadActv()` carga **12 meses**, no sólo el mes en curso. Antes cargaba desde
> el día 1 del mes actual, así que al cambiar de mes toda la captura anterior
> desaparecía de la pantalla y la gente reportaba que "no se guardaba" — sí se
> guardaba, sólo no se volvía a leer.

## Cómo se modela dónde está cada quien

Dos campos distintos, y confundirlos descuadra rankings y embudos:

- **`profiles.office_id`** — su **base**, la oficina donde está físicamente.
- **`profile_offices`** — las oficinas que **cubre**. Un gerente comercial o un
  distrital puede llevar oficinas fuera de su base, como gerente externo: Adriana
  Ávila tiene base en Juárez Plutarco y cubre además Guadalajara y Aguascalientes;
  Daniel Ponce, distrital, cubre cuatro.

**Un supervisor tiene UNA sola oficina.** Es regla del negocio, no del código. Si
un supervisor se cambia de oficina, se actualiza su `office_id` y su renglón en
`profile_offices` — no se le acumulan las dos. Su historial no se pierde: cada
venta guarda su propia oficina y mes en `monthly_plan_totals_closed`.

Dos consultas que deben dar **cero** siempre:

```sql
-- representantes con supervisor de otra oficina
select count(*) from profiles r join profiles s on s.id = r.supervisor_id
where r.role='rep' and r.office_id is distinct from s.office_id;

-- supervisores con más de una oficina
select count(*) from (select p.id from profiles p
  join profile_offices po on po.profile_id = p.id
  where p.role='sup' group by p.id having count(*) > 1) x;
```

Cuando un supervisor deja una oficina, **sus representantes no se van con él**:
se les quita el `supervisor_id` y quedan con el GC y el distrital que ya cubrían
esa oficina. Si no, sus ventas le siguen sumando al equipo equivocado.

### Un cambio de mando no reescribe el pasado

`profiles.supervisor_id` y `profiles.gc_id` son los de **hoy**: con ellos se
aprueba y se cuenta el mes en vivo. Para los meses ya cerrados manda el
historial, y son **dos** tablas con la misma forma
(`profile_id, <líder>_id, desde_mes`):

| Tabla | Resuelve | Función en el `index.html` |
|---|---|---|
| `supervisor_historico` | quién supervisaba esa persona ese mes | `supDelMes(rep, mes)` |
| `gc_historico` | quién era su gerente comercial ese mes | `gcDelMes(x, mes)` |

Reglas de las dos:

- **Sin renglones, cuenta el líder de hoy todo el año** — que es como funcionó
  siempre, y por eso no hay que sembrar la red entera.
- **Si hay historial, tiene que estar completo.** Un mes anterior al primer
  renglón no cuenta para nadie. Caer en "el de hoy" sería justo el error que esto
  arregla, así que se pone un renglón `desde_mes='ene'` — con el líder anterior, o
  con `null` si no tenía.
- `gc_historico` hace falta porque `cuentaDesde()` sólo distingue por **oficina**,
  y dos gerentes comerciales pueden compartirla: en Torreón, Ayrton y Claribel
  llevaban cada uno su equipo en la misma oficina.

**Los cuatro lugares que resuelven un líder tienen que usar las mismas funciones**
o el Ranking y la pestaña Equipo se contradicen: el rollup de `sups` y el de `gcs`
en `loadDirectoryFromSupabase`, y `supCategoryList()` y `gcCategoryList()`, que
recalculan los meses por su cuenta para el Ranking por categoría.

## Acceso: bloqueo por inactividad

`profiles.last_seen_at` se sella al entrar, y también por trigger cuando se
registra una inscripción a nombre de esa persona — así no se castiga a quien
vende aunque sea su líder quien captura.

Con **60 días** sin señal (`DIAS_INACTIVIDAD` en el `index.html`) se le cierra
el acceso al entrar. **La persona no se borra**: sigue contando en rankings,
cierres e históricos. Sólo deja de poder entrar.

Para reactivar a alguien, en Supabase:

```sql
update profiles set last_seen_at = now(), auto_deactivated = false
where nombre = 'NOMBRE EXACTO';
```

La revisión vive en el navegador, como la regla de representantes que ya
existía. Sirve para sacar a quien ya no está en la empresa, no como barrera
de seguridad: alguien con conocimientos técnicos podría saltársela hablando
directo con Supabase. Lo que sí quedó cerrado con llave son los datos (abajo).

## Olvidé mi contraseña: la liga de acceso

**No hay correo al cual mandar nada.** Las direcciones `usuario@zonauno.app` son falsas —
existen sólo para que Supabase acepte el login — y `profiles` no guarda correo ni teléfono
de nadie. El "te enviamos un enlace de recuperación" está descartado de origen.

En su lugar, **la liga la emite el líder** y se la pasa en mano:

| Pieza | Qué hace |
|---|---|
| `recovery_tokens` | La liga. De un solo uso, vive 24 h, y emitir otra mata la anterior. Nadie la lee por RLS. |
| `generar_liga_de_recuperacion(profile_id)` | La emite. Misma regla que `reactivar_representante`: Dirección, tu cadena (`is_in_my_hierarchy`) o el dueño de la oficina. Si la persona **no tiene cuenta**, responde que le toca su liga de *reclamo*, que es otra cosa. |
| `recuperacion_por_token(token)` | Lo que lee la página: nombre, oficina y **su usuario**. El usuario sólo se revela con la liga viva en la mano. |
| `recuperar_con_token(token, password)` | Fija la contraseña. Consume el token en el mismo `update`, así que dos intentos simultáneos no pueden ganar los dos. |
| `recupera.html` | La página. Saluda, le dice cuál es su usuario, pide contraseña nueva dos veces y la mete a la app. |
| Botón **Liga de acceso** | En el perfil de cualquiera de tu equipo. Copia al portapapeles un mensaje listo para WhatsApp, con su usuario adentro. |

Dos cosas que importan y no se ven:

- **El usuario es la mitad del problema.** Hay 35 personas cuyo usuario no se deduce de su
  nombre — NATHALIA AYALA es `nataliaayala`, *sin hache*; Samuel Tena es `labestiatena`.
  Como la app da el mismo error para "ese usuario no existe" y "contraseña incorrecta",
  nadie puede distinguir un caso del otro. Por eso la página se lo dice de entrada.
- **`recuperar_con_token` rellena las ocho columnas de token de `auth.users` con cadena
  vacía.** GoTrue no tolera `NULL` ahí: una cuenta con NULL en `confirmation_token`,
  `recovery_token`, `email_change` o `email_change_token_new` **no puede iniciar sesión**, y
  el error que recibe el navegador es genérico, así que la app lo muestra como "usuario o
  contraseña incorrectos". Si algún día se crean cuentas con `insert` directo a `auth.users`,
  hay que poner esas ocho en `''` o la cuenta nace rota.

## Qué puede escribir un usuario en su propio perfil

`profiles` tenía `UPDATE` abierto en **todas** sus columnas para `anon` y
`authenticated`. Con la política `profiles_update_own` eso permitía que
cualquiera, desde la consola del navegador, se pusiera `base_total_ej = 999`
(subir en el ranking y auto-otorgarse insignias), `role = 'general'` (ver toda
la red) o `manual_block = false`. RLS no limita columnas: eso se hace con
`GRANT` por columna, y ya está puesto.

Sólo estas once son escribibles, que son justo las que la app usa:

    bio, fecha_nacimiento, instagram, tiktok, facebook, threads, foto_url,
    username, auth_user_id, auto_deactivated, last_seen_at

**Si algún día la app necesita escribir otra columna, hay que otorgarla
explícitamente** o la escritura falla en silencio.

## Frase del día

`FRASES` en el `index.html`, en cinco familias con su propio color y etiqueta:

| Familia | Etiqueta | Ejemplos |
|---|---|---|
| `ventas` | Frase del día | Ziglar, Rohn, Tracy, Cardone, Sinek, Carnegie |
| `autoayuda` | Frase del día | Robbins, Covey, Hill, Maxwell, Angelou, Ford |
| `estoicos` | De los estoicos | Marco Aurelio, Séneca, Epicteto |
| `literatura` | De la literatura | Shakespeare, Milton, Kipling, Tennyson, Shaw |
| `biblia` | Versículo del día | Reina-Valera 1960 |

Rota **por fecha, no al azar**: la misma para toda la red cada día, para que se
vuelva tema de conversación. `FRASES_ORDEN` recorre las familias **en ronda**
(ventas → autoayuda → estoicos → literatura → versículo → …), así que dos días
seguidos nunca caen del mismo tipo. Al agregar frases el reparto se reacomoda
solo y el ciclo se alarga.

Para agregar una, basta con un renglón más en `FRASES` con su `k`. **Verifica la
atribución antes**: circulan muchas citas famosas mal atribuidas — por ejemplo
"la suerte es lo que pasa cuando la preparación se encuentra con la oportunidad"
se le cuelga a Séneca y no es suya. Cuando una cita venga de una obra, se anota
(`Marco Aurelio · Meditaciones`).

## Cómo se publica (no se sube nada a mano)

Netlify está conectado a este repo. No hay build: sirve los archivos tal cual.

1. Los cambios se hacen en una rama y se hace push.
2. Al fusionar en `main`, Netlify despliega solo en ~1 minuto.

**Editar aquí + merge a `main` = actualización en vivo.**
Los pasos de la conexión inicial están en `DESPLIEGUE.md`.

## Cómo llega una versión nueva a la gente

No hay service worker y Netlify sirve el `index.html` con `no-cache`, así que
**quien cierra la app y la vuelve a abrir ya recibe la versión nueva**. No hay
que borrar cachés ni reinstalar nada.

El problema es quien nunca la cierra: en iPhone, la app instalada en la pantalla
de inicio queda suspendida días y sigue corriendo el código viejo. Para eso está
`arrancarVigilanciaDeVersion()`: compara el `last-modified` del `index.html` en
el servidor contra el que había al cargar — cada 5 minutos y **al volver a la
app** — y si cambió muestra un aviso fijo con botón *Actualizar*.

No hay archivo de versión que recordar actualizar: la marca la pone Netlify sola
en cada deploy.

> El aviso sólo aparece en dispositivos que ya cargaron una versión **que
> incluye este código**. La primera vez, quien tenga la app abierta desde antes
> tiene que cerrarla y reabrirla una vez. De ahí en adelante ya se avisa solo.

No se recarga automáticamente a propósito: alguien puede estar a media captura
de una inscripción o escribiendo en el muro, y una recarga sin avisar le borra
lo que llevaba.

## Insignias: una sola implementación

`insigniasAutoDe(nombre)` e `insigniasDe(nombre)` son la **única** forma de saber qué
insignias tiene alguien. Antes el cálculo estaba copiado en tres lados: el Perfil, el
Home de representantes y —faltando— el Home de líderes. Esa tercera ausencia dejó el
**Club 100 de una supervisora fuera del Feed**: su perfil se la mostraba, pero
`registrarBadgesNuevosEnFeed()` sólo se llamaba en la rama de representantes, así que
ningún líder había anunciado nunca una insignia.

Reglas que el helper respeta y que no hay que romper:

- Mide **venta personal** (`personalBaseTotal`), nunca la del equipo. Un gerente con
  190 de equipo y 24 propias no es Club 100.
- El rol `general` las recibe todas por decreto, y por eso **no** se le registran en el
  Feed: serían 17 anuncios de golpe.
- `findRepData()` sólo encuentra representantes, así que a un líder le llegan
  `t3/t5/t10` en 0 y no puede ganar Top Performer, Influencer ni Closer. Viene así de
  antes; si se quiere cambiar hay que usar `findAnyPersonData()` y avisar que de pronto
  aparecerán insignias nuevas para los líderes.

### Los clubes ya se detectan en el servidor

El registro del navegador corre **en la sesión de cada quien** (la política de
`feed_badge_events` exige `profile_id = my_profile_id()`) y `detectNewBadges()` sólo
reporta lo que cambia **entre dos renders de la misma sesión**. Quien cruzaba su club con
la app cerrada no se anunciaba nunca: le pasó a Andoni Vázquez con el Club 100 el 15 de
diciembre de 2026 y hubo que insertarle la fila a mano.

Desde entonces los clubes se detectan en la base, con el trigger
`trg_registrar_clubs` sobre `enrollments` (`after insert or update of estado`):

- `total_personal_para_clubs(profile)` repite **la misma cuenta que la app** — suma de
  meses cerrados, no `base_total_ej`, más el mes en vivo por `cantidad`, con los estados
  `validada` y `pendiente_gg` y el corte de `inicio_mes_efectivo()`. Si algún día cambia
  la regla de la app, hay que cambiarla **en los dos lados** o el Feed anuncia clubes
  falsos.
- `clubs_ganados(profile)` devuelve los clubes que esa cuenta ya alcanza.
- El trigger ignora lo que todavía no cuenta (`pendiente`, `aprobado_sup`, `rechazada`) y
  al rol `general`, que tiene todas por decreto.
- `UNIQUE (profile_id, badge_id)` hace que cada insignia se registre una sola vez, así que
  un club nunca se "re-anuncia" ni se pierde al rechazarse una venta posterior.

El **respaldo** de lo ya ganado se insertó antes del trigger, fechado el **1 de enero a
propósito** y no con `now()`: el Feed lee los 1000 eventos más recientes por fecha, así
que los viejos quedan hasta abajo como historia en vez de tapar lo de hoy. No se pudo
fechar cada club el día real en que se cruzó porque **`enrollments` no guarda el año
completo** — los meses viejos entraron como agregado en `monthly_totals_closed`, y 241 de
308 personas no cuadran contra sus filas crudas.

**Sólo los clubes.** Top 10, Podio, Viaje, Top Performer, Influencer, Closer, Racha, Doble
Dígito y Líder siguen dependiendo de la sesión: cambian sin que entre una inscripción
(por rankings, por el mes en vivo o por el puesto), así que un trigger sobre `enrollments`
no es su lugar.

## Anuncios de Dirección

La constante `ANUNCIO` arriba de `anuncioHTML()` pinta una tarjeta **arriba del Home de
todos los roles**. Se cambia editando el bloque y desplegando; con `activo:false`
desaparece sin borrar el texto, y `hasta:'AAAA-MM-DD'` la apaga sola.

`color` e `icono` son **llaves, no CSS**: se traducen con `ANUNCIO_COLORES` y `ico()`,
y el texto pasa por `escapeHTML()`. Nunca meter CSS crudo ni HTML desde la constante.

Lo que la hace servir para algo más que informar es `miEscaleraHTML()`: debajo del
anuncio, cada quien ve **cuánto le falta para su siguiente club**, con su venta
personal. Dirección y franquiciatarios no la ven porque no compiten en esa escalera.

## Convenciones

- Mensajes de commit en español, estilo `feat:`, `fix:`, `chore:`.
- No partir `index.html` en varios archivos: la app depende de que todo esté inline.
- `index.html` es enorme — buscar la sección con `grep -n` antes de tocarlo,
  no leerlo entero.
- Al tocar la interfaz, revisar que se vea bien **en los dos temas**: hay tokens
  que sólo existen en uno de los dos bloques `:root`.
