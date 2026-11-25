# Clase 7 · Planificamos un proyecto: números, pasos y cronograma

**Duración:** 120 minutos  
**Modalidad:** equipos de 3 o 4 personas  
**Producto:** una ficha de proyecto con objetivo, alcance, costos, pasos y diagrama de Gantt  
**Ciclo:** primera de las tres clases preparatorias del proyecto final (Clase 8 · sitio web y comunicación · Clase 9 · presentación)

## La pregunta de la clase

> Si mañana tuvieras que pedirle a alguien que apoye tu idea —un patrocinador, una familia, una institución—, ¿qué números y qué plazos necesitarías mostrar para que no suene solo a entusiasmo?

Discutan la pregunta al arranque y anoten una primera respuesta. Al final de la clase vuelven a ella con una ficha concreta sobre la mesa.

## El desafío

Cada equipo toma una idea de proyecto que le interesa —puede ser la candidata a su proyecto final— y la convierte en algo planificable. Para eso va a escribir:

1. un objetivo y un alcance;
2. una lista de pasos, con el orden entre ellos;
3. los costos y cuatro cuentas simples;
4. un diagrama de Gantt;
5. los tres supuestos que más pueden fallar.

La IA acompaña como asistente: ayuda a desglosar tareas, ordenar costos y calcular. **Lo que la IA devuelve es un borrador, no una prueba.** El equipo recalcula, busca los costos que faltan y decide.

> **Todas las cifras de esta guía son inventadas para practicar.** No representan precios reales ni un caso rentable. Antes de presentar un número como propio, el equipo tiene que cotizarlo.

## ¿Qué van a aprender?

- Convertir una idea difusa en un proyecto con objetivo y alcance.
- Partir un proyecto en pasos y detectar cuáles dependen de otros.
- Distinguir tres tipos de gasto: inversión inicial, costo fijo y costo variable.
- Hacer cuatro cuentas básicas: ganancia por unidad, punto de equilibrio, ganancia mensual y meses para recuperar la inversión.
- Leer y armar un diagrama de Gantt.
- Revisar una respuesta de IA: qué es cálculo, qué es suposición y qué es invención.

## Conceptos clave

### Idea y proyecto

Una **idea** es algo que te gustaría que existiera. Un **proyecto** es esa misma idea con bordes: sabés qué vas a lograr, en cuánto tiempo, con qué recursos y quién se encarga.

Estas son las piezas básicas:

- **Objetivo:** lo que querés lograr, dicho en una frase. Por ejemplo: "abrir un taller de bicicletas usadas en el barrio".
- **Alcance:** lo que el proyecto incluye y lo que **no** incluye esta vez. Decir "no incluye delivery" es una decisión válida y ayuda a que los números cierren.
- **Entregable:** lo que se puede ver al final (un evento, un sitio, un taller abierto).
- **Criterio de éxito:** una señal observable de que funcionó (por ejemplo, "20 vecinos atendidos el primer mes").
- **Supuesto:** algo que damos por cierto pero todavía no comprobamos. Por ejemplo: "los vecinos van a pagar 15.000 por un arreglo".

### Del objetivo a los pasos

Desglosar es partir el objetivo en tareas chicas. Una tarea está bien armada cuando tiene:

- un **verbo** claro (cotizar, entrevistar, comprar, publicar);
- un **resultado** que se puede ver (tres presupuestos comparados);
- una **duración** estimada;
- un **responsable**.

También importa el **orden**: hay tareas que no pueden empezar hasta que otra termine (no podés comprar herramientas antes de saber cuánto podés gastar) y otras que se hacen en paralelo.

```mermaid
flowchart LR
    A["Idea"] --> B["Objetivo y alcance"]
    B --> C["Pasos"]
    C --> D["Costos y cuentas"]
    D --> E["Cronograma"]
    E --> F["Revisión y decisión"]
    F -->|"los números no cierran"| B
```

El camino de vuelta es parte del método. Si los números no cierran, se recorta el alcance y se vuelve a calcular. Eso no es un fracaso: es el plan funcionando.

### Tres tipos de gasto

No los mezclen: es el error más común.

- **Inversión inicial:** se paga **una sola vez** al principio y queda (herramientas, equipamiento, stock de arranque, afiches de lanzamiento).
- **Costo fijo:** se paga **todos los meses**, vendas o no vendas (alquiler, impuestos, luz, limpieza).
- **Costo variable:** se paga **por cada unidad** que entregás (los repuestos de cada arreglo, el envío, la comisión de cada venta).

> **Tu trabajo también cuesta.** Si las horas de las personas del equipo no se pagan, anotalo igual: o se suma como costo, o se declara como trabajo voluntario durante un tiempo limitado.

### Cuatro cuentas básicas

Con estas cuatro cuentas se puede discutir casi cualquier proyecto que venda algo:

1. **Ganancia por unidad** = precio de venta − costo variable.  
   Es lo que te queda de cada arreglo o producto después de pagar lo que cuesta entregarlo.
2. **Punto de equilibrio** = costos fijos del mes ÷ ganancia por unidad.  
   Es la cantidad mínima por mes para no perder plata. **Siempre se redondea para arriba**: 18,75 arreglos significan 19.
3. **Ganancia mensual** = (ganancia por unidad × unidades por mes) − costos fijos del mes.
4. **Meses para recuperar la inversión** = inversión inicial ÷ ganancia mensual.

Tres advertencias:

- **Facturar no es ganar.** Una parte de lo que entra se va en costos.
- **Recuperar la inversión rápido no significa que el proyecto sea sostenible.** Puede ser un golpe de demanda aislado.
- **Un número demasiado bueno casi siempre esconde un costo que falta.**

### El retorno no es solo dinero

Muchos proyectos buscan algo que no se mide en pesos: aprendizaje, cuidado del barrio, visibilidad de un grupo, acceso a un servicio. Eso también se planifica con un **indicador observable**: cuántas personas participaron, cuántas veces se usó el servicio, qué aprendió el equipo y cómo se nota.

### Diagrama de Gantt

Un **diagrama de Gantt** es un calendario donde cada tarea es una barra. La posición de la barra muestra cuándo empieza y cuándo termina. Sirve para ver de un vistazo:

- qué tareas se hacen **en paralelo**;
- qué tareas **esperan** a otra;
- el **camino crítico**: la cadena de tareas que, si se atrasa, atrasa todo el proyecto;
- cuánto **margen** queda entre el final de la última tarea y la fecha límite.

Se escribe en **Mermaid**, un lenguaje de texto gratuito: no hay que instalar nada ni dibujar barras a mano. Se escribe el texto y el diagrama aparece. Reglas prácticas: una barra por tarea, con fecha de inicio y duración; los **hitos** (como "apertura") se marcan aparte porque no consumen tiempo; y si una barra no tiene responsable, nadie la va a mover.

## Caso de demostración (ficticio)

El caso que usa el profe en vivo es inventado.

> Un equipo de cuatro personas quiere montar un **taller de reparación de bicicletas usadas** en su barrio. Quieren saber si el proyecto se sostiene y en cuánto tiempo recuperan la inversión.

### Paso 1 · Pedir el desglose, con contexto y restricciones

El pedido no es "ayudame con un proyecto de bicicletas". Lleva objetivo, contexto, restricciones y formato:

```text
Estamos planificando un proyecto ficticio para un curso: un taller de
reparación de bicicletas usadas en un barrio, atendido por cuatro personas
que recién empiezan.

Objetivo: saber si el proyecto se sostiene y en cuánto tiempo se recupera la
inversión inicial.

Desglosá el trabajo en tareas con resultado observable e indicá qué tareas
dependen de otras. Separá las tareas de validación (comprobar que hay demanda
real) de las de ejecución. No inventes precios ni datos de mercado: dejá
corchetes donde yo tenga que cotizar.

Mostrame primero la lista de tareas y los supuestos que estás usando.
```

**Qué observar:** si la IA separa validar de ejecutar, si marca dependencias y si deja corchetes en los datos desconocidos o directamente inventa precios.

### Paso 2 · Pedir las cuentas con los datos del equipo

Acá el equipo aporta las cifras. La IA ordena y calcula; no investiga el mercado.

```text
Usá estos datos ficticios y mostrá el cálculo paso a paso. No agregues costos
que no te mencioné, pero decime qué costos habituales podrían estar faltando.

Inversión inicial (una sola vez): 600.000
Costos fijos por mes: 90.000
Precio por arreglo: 15.000
Costo variable por arreglo (repuestos): 5.000
Arreglos por mes: 25

Calculá: ganancia por unidad, punto de equilibrio, ganancia mensual y meses
para recuperar la inversión.
```

La IA devuelve algo así:

- Ganancia por unidad: 15.000 − 5.000 = **10.000**
- Punto de equilibrio: 90.000 ÷ 10.000 = **9 arreglos por mes**
- Ganancia mensual: (10.000 × 25) − 90.000 = **160.000**
- Recuperación de la inversión: 600.000 ÷ 160.000 = **3,75 meses**

### Paso 3 · Sospechar de los números bonitos

**Este es el paso que no se saltea.** Recuperar la inversión en menos de cuatro meses es una señal de alarma, no de éxito. Hay que preguntarse qué falta:

- ¿Están los **impuestos** del régimen que corresponda?
- ¿Están las **horas de trabajo** de las cuatro personas, o el modelo supone que son gratis?
- ¿Está el **mantenimiento** del espacio, la luz y la limpieza?
- ¿El costo de repuestos es el **promedio real** o el del repuesto más barato?
- ¿Los 25 arreglos por mes son un dato o un deseo? ¿Y la temporada baja?

El equipo revisa y corrige: costos fijos de **150.000** (suma impuestos, mantenimiento y horas pagas), repuestos de **7.000** por arreglo y **18** arreglos por mes (arranque lento). Con eso:

- Ganancia por unidad: 15.000 − 7.000 = **8.000**
- Punto de equilibrio: 150.000 ÷ 8.000 = 18,75, que se redondea a **19 arreglos por mes**
- Ganancia mensual: (8.000 × 18) − 150.000 = 144.000 − 150.000 = **−6.000**

El proyecto **no cierra**: hace falta vender 19 arreglos y la demanda realista es 18. La conclusión honesta no es "es una mala idea", sino **"este alcance no cierra; hay que cambiar algo"**.

### Paso 4 · Pedir opciones y decidir

```text
Con estos números revisados el proyecto no cubre costos. Proponé dos cambios
concretos y separados. Para cada uno recalculá punto de equilibrio y ganancia
mensual con las mismas fórmulas. No elijas por mí e indicá qué supuesto nuevo
tendría que verificar el equipo en cada caso.
```

Dos opciones que el equipo puede evaluar (todavía ficticias):

- **Opción A · Subir el precio a 20.000.** La ganancia por unidad pasa a 13.000. El equilibrio baja a 150.000 ÷ 13.000 = 11,5, o sea **12 arreglos**. 

  - La ganancia mensual es (13.000 × 18) − 150.000 = **84.000** y la inversión se recupera en 600.000 ÷ 84.000 ≈ **7,1 meses**. 
  - Supuesto a verificar: que los vecinos acepten pagar 20.000.
- **Opción B · Bajar los costos fijos a 110.000** (por ejemplo, con un espacio cedido por la municipalidad). El equilibrio baja a 110.000 ÷ 8.000 = 13,75, o sea **14 arreglos**. 
  - La ganancia mensual es (8.000 × 18) − 110.000 = **34.000** y la inversión se recupera en 600.000 ÷ 34.000 ≈ **17,6 meses**. 
  - Supuesto a verificar: que alguien ceda el espacio.

Los dos cambios hacen que el proyecto cierre, pero con consecuencias distintas: A recupera la inversión mucho más rápido, pero depende de lo que el barrio esté dispuesto a pagar; B depende de una cesión que todavía no existe. **Elegir es decisión del equipo, no de la IA.**

### Paso 5 · Cronograma

Recién ahora se arma el Gantt, con las tareas del paso 1 y las fechas reales del equipo.

```mermaid
gantt
    title Puesta en marcha del taller ficticio
    dateFormat YYYY-MM-DD
    axisFormat %d/%m
    todayMarker off

    section Validación
    Entrevistas a 10 vecinos           :entrevistas, 2026-12-01, 7d
    Contar demanda real del barrio     :demanda, after entrevistas, 5d

    section Números
    Cotizar herramientas y repuestos   :cotizar, 2026-12-01, 9d
    Completar ficha de inversión       :ficha, after cotizar, 5d
    Calcular punto de equilibrio       :equilibrio, after ficha, 4d
    Decidir precio y volumen           :decidir, after equilibrio, 3d

    section Puesta en marcha
    Negociar espacio y condiciones     :espacio, after demanda, 10d
    Comprar herramientas y stock       :comprar, after decidir, 7d
    Reparar tres bicis de prueba       :probar, after comprar, 7d
    Preparar difusión                  :difusion, after espacio, 6d

    section Hito
    Apertura al barrio                 :milestone, apertura, 2027-01-07, 0d
```

**Tres lecturas del diagrama:**

1. `entrevistas` y `cotizar` arrancan el mismo día: son tareas **en paralelo** y conviene asignarlas a personas distintas.
2. La cadena `cotizar → ficha → equilibrio → decidir → comprar → probar` suma **35 días** y termina el **4 de enero**. Es el **camino crítico**: cada día que se atrasa la cotización es un día que se atrasa la apertura.
3. `difusion` (difusión) termina el **28 de diciembre**, diez días antes del hito: tiene margen de sobra. En cambio `probar` termina el 4 de enero y la apertura es el 7: solo **tres días de margen**. Un Gantt honesto muestra los dos márgenes.

### Lo que la demostración intenta enseñar

No es "cómo calcular un negocio". Es el **circuito de trabajo**:

```mermaid
flowchart LR
    A["Pedir con contexto y restricciones"] --> B["Recibir borrador"]
    B --> C["Recalcular a mano"]
    C --> D["Buscar qué costo falta"]
    D --> E["Pedir opciones concretas"]
    E --> F["Decidir como equipo"]
    F --> G["Registrar supuestos y fechas"]
```

Una regla vale para todo el proyecto final: **si un número suena demasiado bueno, la primera tarea es buscar el costo que falta, no celebrar.**

## Errores frecuentes de la IA con números

- **Inventa precios o datos de mercado sin avisar.** Se detecta cuando aparece una cifra sin corchete ni fuente. Preguntale: "¿de dónde sacaste este valor?".
- **Olvida costos.** Impuestos, mantenimiento y horas de trabajo casi nunca aparecen si no se piden.
- **Calcula mal.** Recalculá siempre a mano la cuenta clave.
- **Redondea a favor.** El punto de equilibrio se redondea para arriba.
- **Mezcla tipos de gasto.** Preguntate: "¿esto se paga una vez o todos los meses?".

## Recorrido y tiempos

- **1. Abrimos:** discutir la pregunta de la clase · 10 min
- **2. Conceptos: proyecto y pasos:** objetivo, alcance y desglose · 15 min
- **3. Conceptos: números:** tipos de gasto y cuatro cuentas · 15 min
- **4. Demostración del profe:** pedir, recalcular, sospechar, decidir y graficar · 20 min
- **5. Actividad grupal:** ficha de proyecto y Gantt del equipo · 35 min
- **6. Puesta en común:** exponer y discutir decisiones · 15 min
- **7. Cerramos:** volver a la pregunta y registrar un compromiso · 10 min
- **Total:** 120 min

---

## 1. Abrimos · 10 minutos

Cada equipo escribe en una hoja la idea de proyecto que quiere trabajar hoy. Si todavía no tienen una, elijan una de estas (o inventen otra):

- Un espacio de estudio asistido después de clases.
- Una feria de emprendedores juveniles de un día.
- Un servicio de reparación de celulares y notebooks para el barrio.
- Un podcast del curso.
- Una huerta comunitaria con venta de lo que sobra.
- Un servicio de digitalización de archivos para comercios pequeños.

Después respondan por escrito, antes de leer nada:

1. ¿Qué **número** mostrarían primero para que alguien tome en serio la idea?
2. ¿Qué **plazo** mostrarían?
3. ¿Qué es lo que **todavía no saben** y podría arruinar el plan?

Al final de la clase comparan estas respuestas con la ficha que armaron.

## 2. Conceptos: proyecto y pasos · 15 minutos

Lean "Idea y proyecto" y "Del objetivo a los pasos".

En equipo, durante **8 minutos**:

1. Escriban el **objetivo** en una frase, con un verbo y un resultado.
2. Escriban el **alcance**: tres cosas que incluye y tres que **quedan afuera** esta vez.
3. Definan un **criterio de éxito** que se pueda observar.

Conversen los **7 minutos restantes**:

- ¿Qué tarea no puede empezar hasta que otra termine?
- ¿Qué parte depende de algo que **no** controlan (un permiso, un espacio, un proveedor)?
- ¿Qué están dando por cierto sin haberlo comprobado?

## 3. Conceptos: números · 15 minutos

Lean "Tres tipos de gasto" y "Cuatro cuentas básicas".

Individualmente, clasifiquen cada rubro del taller de bicicletas como **inversión inicial (I)**, **costo fijo (F)** o **costo variable (V)**:

- Banco de trabajo y herramientas
- Alquiler mensual del espacio compartido
- Repuestos de cada bici arreglada
- Impuesto mensual
- Stock inicial de repuestos
- Comisión que cobra la plataforma de pagos por cada cobro
- Afiches de lanzamiento
- Luz y limpieza del local

> **Para el docente:** I, F, V, F, I, V, I, F.

Después, en equipo, escriban los tres números que su proyecto necesita: precio por unidad, costo variable por unidad y costos fijos por mes. No los inventen como si fueran reales: escríbanlos como `[a cotizar]` y anoten **a quién o a qué fuente** van a consultar.

## 4. Demostración del profe · 20 minutos

El profe hace la demostración en vivo con ChatGPT, Claude o una herramienta equivalente, usando el caso ficticio del taller de bicicletas. Los datos son inventados y no se carga información personal ni confidencial.

**Qué tienen que mirar:**

1. Cómo se formula el pedido: objetivo, contexto, restricciones y formato.
2. Qué cifras aparecen **sin** que el equipo las haya aportado.
3. La recalculación a mano del punto de equilibrio.
4. Los costos que faltaban y cómo cambia el resultado.
5. El momento en que decide el equipo, no la IA.

**Cada persona anota tres cosas:**

- Una afirmación numérica de la IA que habría que verificar.
- Un costo que la IA no mencionó y que a su proyecto **sí** le aplica.
- Una pregunta concreta que le haría a la IA para mejorar su respuesta.

## 5. Actividad grupal: ficha de proyecto · 35 minutos

### Consigna

Completen la **ficha de proyecto** de su idea, en una hoja o en un documento compartido. Los números tienen que ser recalculados por el equipo, y el Gantt tiene que poder seguirlo otra persona sin explicaciones.

**Resultado observable:** una ficha con todos los pasos completos (los datos desconocidos admiten `[a cotizar]`, pero **no** una cifra inventada presentada como real) y un Gantt en Mermaid con al menos **ocho tareas** y **un hito**.

### Paso 1 · Objetivo y alcance · 5 minutos

Completen estas líneas:

- **Objetivo (una frase):**
- **Incluye (3 cosas):**
- **Queda afuera esta vez (3 cosas):**
- **Entregable:**
- **Criterio de éxito observable:**

### Paso 2 · Pasos y dependencias · 8 minutos

Escriban entre **8 y 10 tareas**. Pueden pedirle una primera lista a la IA, pero el equipo borra lo que sobra y agrega lo que falta.

```text
Ayudame a desglosar este proyecto ficticio en tareas con resultado observable.
Proyecto: [pegá el objetivo y el alcance]. Restricciones: [equipo de N
personas, plazo de X semanas, sin presupuesto confirmado]. Para cada tarea
indicá: resultado observable, responsable sugerido, duración estimada y de qué
tarea depende. Marcá cuáles se pueden hacer en paralelo. No inventes precios
ni datos de mercado: dejá [a cotizar].
```

Anoten cada tarea en una línea con este formato:

> **1.** Cotizar herramientas · resultado: tres presupuestos comparados · responsable: … · duración: 9 días · depende de: nada

Después, marquen la **cadena de tareas que no se puede acortar** (el camino crítico).

### Paso 3 · Costos y cuentas · 10 minutos

Hagan tres listas, con la fuente de cada número o `[a cotizar]`:

- **Inversión inicial** (se paga una vez): rubros y total.
- **Costos fijos por mes:** rubros y total.
- **Costo variable por unidad:** rubros y total.

Revisen que no falte nada: ¿está el trabajo de las personas? ¿Están los impuestos? ¿Está el mantenimiento? ¿Está la difusión del día a día, no solo la del lanzamiento?

Después definan el **precio por unidad** y las **unidades por mes** que consideran realistas, y calculen **a mano o en planilla**:

- Ganancia por unidad = precio − costo variable
- Punto de equilibrio = costos fijos ÷ ganancia por unidad (redondeado para arriba)
- Ganancia mensual = (ganancia por unidad × unidades por mes) − costos fijos
- Meses para recuperar la inversión = inversión inicial ÷ ganancia mensual

Si la ganancia mensual da negativa, **no la maquillen**: anoten qué cambio la mejoraría (precio, costos fijos, volumen o un alcance más chico) y qué supuesto habría que verificar para creer en ese cambio.

Agreguen un **retorno que no sea dinero** y su indicador observable. Por ejemplo: "20 vecinos atendidos en el primer mes".

### Paso 4 · Diagrama de Gantt · 8 minutos

Pasen las tareas del paso 2 a un Gantt en Mermaid. Pueden pegar esta plantilla en un editor gratuito de Mermaid o pedirle a la IA que la complete con sus tareas (y después revisar que las fechas y dependencias sean las suyas).

```mermaid
gantt
    title Proyecto del equipo · cronograma
    dateFormat YYYY-MM-DD
    axisFormat %d/%m
    todayMarker off

    section Validación
    Tarea de validación 1     :validar1, 2027-03-01, 5d
    Tarea de validación 2     :validar2, after validar1, 4d

    section Números
    Cotizar costos            :cotizarcostos, 2027-03-01, 5d
    Calcular punto de equilibrio :calcular, after cotizarcostos, 3d

    section Producción
    Tarea de producción 1     :producir1, after validar2, 6d
    Tarea de producción 2     :producir2, after calcular, 5d

    section Comunicar
    Preparar difusión         :difundir, after producir1, 4d

    section Hito
    Entrega final             :milestone, entrega, after difundir, 0d
```

Reemplacen la fecha de inicio, los nombres y las duraciones. Comprueben que el hito caiga **antes** de la fecha límite del proyecto final; si no, recorten el alcance.

### Paso 5 · Supuestos y riesgos · 4 minutos

Escriban los **tres supuestos que más pueden fallar**. Para cada uno respondan:

- ¿Cómo lo verificamos?
- ¿Qué hacemos si no se cumple?

## 6. Puesta en común · 15 minutos

Cada equipo expone en **2 minutos**, en este orden:

1. Objetivo y alcance (incluyendo **qué quedó afuera**).
2. El número más frágil de su ficha y por qué.
3. Punto de equilibrio y meses para recuperar la inversión.
4. Su Gantt: cuál es el camino crítico y dónde no hay margen.
5. Una corrección que el equipo le hizo a la respuesta de la IA.

Mientras escuchan, los demás equipos anotan **una pregunta sobre un número** para el equipo que expone.

Preguntas para el debate:

- ¿Ese punto de equilibrio es alcanzable con las personas y el tiempo que tiene el equipo?
- ¿Qué costo sospechan que falta?
- ¿El alcance está recortado o todavía dice "incluye todo"?
- ¿Qué pasaría si la demanda fuera la mitad?
- ¿Dónde quedó la decisión del equipo y dónde la sugerencia de la IA?
- ¿Qué tarea del Gantt, si se atrasa, atrasa todo lo demás?

No comparen proyectos por tamaño ni por ganancia. Comparen **qué tan justificadas** están las decisiones.

## 7. Cerramos · 10 minutos

Vuelvan a la pregunta de la clase:

> Si mañana tuvieras que pedirle a alguien que apoye tu idea, ¿qué números y qué plazos necesitarías mostrar para que no suene solo a entusiasmo?

Cada persona completa por escrito, sobre **su** proyecto:

- El número que todavía no puedo mostrar sin verificar es…
- Un costo que no estaba en mi ficha y que la clase me hizo agregar: …
- La tarea de mi Gantt que es el camino crítico: …
- Algo que la IA propuso y el equipo corrigió: …
- Una cosa que voy a averiguar esta semana, antes de la Clase 8: …

Síntesis para llevar:

> **Planificar un proyecto no es adivinar el futuro. Es escribir lo que suponemos, ponerle un número, un plazo y un responsable, y saber qué se cae primero.**

## Entrega del equipo

La ficha de proyecto, que sirve de insumo para la Clase 8 (sitio web y comunicación) y la Clase 9 (presentación). Tiene que incluir:

- objetivo, alcance (con lo que queda afuera), entregable y criterio de éxito;
- de 8 a 10 tareas con resultado observable, responsable, duración y dependencia, con el camino crítico marcado;
- inversión inicial, costos fijos y costo variable, con la fuente de cada rubro;
- ganancia por unidad, punto de equilibrio, ganancia mensual y meses para recuperar la inversión;
- un retorno que no sea dinero, con su indicador;
- un diagrama de Gantt en Mermaid con al menos ocho tareas y un hito;
- tres supuestos críticos con su forma de verificación;
- al menos una corrección que el equipo le hizo a una respuesta de la IA.

## Criterios de revisión

- **Alcance:** se dice qué incluye y qué queda afuera.
- **Desglose:** las tareas tienen resultado observable, responsable y duración.
- **Costos:** inversión, costos fijos y variables están separados correctamente y no falta ningún rubro obvio.
- **Cálculos:** el equipo recalculó las cuentas clave, no las copió de la IA.
- **Cronograma:** el Gantt refleja las dependencias reales y muestra el camino crítico.
- **Honestidad:** los datos desconocidos figuran como `[a cotizar]`, no como cifras presentadas como reales.
- **Decisión:** se ve qué propuso la IA y qué decidió el equipo, con su razón.
- **Comunicación:** otra persona podría seguir el plan sin que el equipo lo explique en voz alta.

## Ruta hacia el proyecto final

- **Clase 7 (esta):** objetivo, alcance, cuentas, pasos y cronograma. Deja la **ficha de proyecto**.
- **Clase 8 · Sitio web y marketing:** presencia digital, mensaje y canal de contacto. Deja un **sitio o landing y un mensaje** para el público definido en la ficha.
- **Clase 9 · Presentación:** exposición, defensa de supuestos y evaluación entre pares. Deja la **presentación y la evaluación del proyecto**.

La Clase 8 va a traducir la ficha de hoy en un sitio y un mensaje. Por eso conviene que el **público objetivo** y el **criterio de éxito** queden escritos: el sitio se diseña para ese público, no para "todo el mundo".

## Para trabajar con cuidado

- **No carguen datos reales de personas** en ninguna herramienta: ni nombres, teléfonos, direcciones ni información de clientes o proveedores.
- **Los precios y costos se cotizan.** Si todavía no se cotizaron, van en la ficha como `[a cotizar]` con la fuente a consultar.
- **Recalculen a mano** al menos el punto de equilibrio y la ganancia mensual.
- **Desconfíen de los resultados muy buenos.** Suelen indicar un costo que falta, no un proyecto rentable.
- **No le pidan a la IA que decida por ustedes.** Pidan opciones, cálculos y críticas; la decisión y la responsabilidad son del equipo.
- **Si una tarea se atrasa, se actualiza el cronograma;** no se abandona.
- **Los impuestos y los precios cambian según el país, la provincia y la actividad.** Verifíquenlos con una fuente local o con alguien que sepa.
