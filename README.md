<div align="center">

# Pfm

**Tu dinero y el de tu negocio, en una sola cuenta.**

Finanzas personales y contabilidad de empresa conviviendo bajo el mismo inicio de
sesión: presupuestos, ahorro e informes por un lado; facturación, libros y
calendario DIAN por el otro. Sin que ninguna se meta con la otra.

[![Java](https://img.shields.io/badge/Java-17-orange?logo=openjdk)](https://openjdk.org/)
[![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.5.16-6DB33F?logo=spring)](https://spring.io/projects/spring-boot)
[![MySQL](https://img.shields.io/badge/MySQL-8-4479A1?logo=mysql)](https://www.mysql.com/)
[![Thymeleaf](https://img.shields.io/badge/Thymeleaf-3.1-005F0F?logo=thymeleaf)](https://www.thymeleaf.org/)
[![Pruebas](https://img.shields.io/badge/pruebas-1731-2F9E7E)](#pruebas)
[![OWASP](https://img.shields.io/badge/seguridad-auditada%20seg%C3%BAn%20OWASP-5B8DEF)](#seguridad)
[![Licencia](https://img.shields.io/badge/licencia-propietaria-C4985A)](#licencia)

<br>

<img src="docs/capturas/01-landing.png" width="900"
     alt="Página de inicio de Pfm: «Controla tus finanzas. Tu dinero y tu negocio en un solo lugar»">

</div>

---

## El problema

Quien tiene un negocio pequeño acaba mezclando la plata del bolsillo con la del
negocio. No por desorden: **porque las herramientas obligan a elegir.** Las
aplicaciones de finanzas personales no saben de IVA ni de retenciones; los
programas contables dan por hecho que ya tienes contador y no te preguntan cómo
vas de gastos este mes. La misma cuenta paga el mercado y al proveedor, y no hay
un sitio donde eso se vea.

Pfm no elige. Es **una cuenta con dos modos**, y se cambia de uno a otro con un
clic desde la barra superior.

---

## Los dos modos

### Modo Personal

Para llevar tu propia plata, sin abrir ninguna empresa.

| | |
|---|---|
| **Cuentas** | Bancarias, efectivo, tarjeta de crédito e inversión, con saldo derivado de sus movimientos |
| **Transacciones** | Ingresos, gastos y transferencias entre cuentas, con categorías y adjuntos |
| **Presupuestos** | Tope mensual por categoría, con barra de avance y aviso al acercarse al límite |
| **Fondos de ahorro** | Bolsas con meta anual, aportes desde tus cuentas y seguimiento mes a mes |
| **Informes** | Evolución mensual, gasto por categoría y comparativas, exportables a CSV, Excel y PDF |
| **Alertas** | Recordatorios de gastos fijos y avisos por correo |
| **Multimoneda** | COP, USD y EUR con conversión y tasa histórica |

<img src="docs/capturas/03-panel-personal.png" alt="Panel del Modo Personal">

<sub><b>El panel</b> · el saldo de todas las cuentas y lo que entró y salió en el mes; debajo, cada cuenta, lo que falta pagar, los avisos y los últimos movimientos, sin entrar a ninguna pantalla.</sub>

<table>
<tr>
<td width="50%">
<img src="docs/capturas/04-transacciones.png" alt="Historial de transacciones por categoría">
<sub><b>Movimientos</b> · el historial de la cuenta, día por día, con lo que entró y salió en el mes arriba.</sub>
</td>
<td width="50%">
<img src="docs/capturas/05-presupuestos.png" alt="Presupuestos con barra de avance">
<sub><b>Presupuestos</b> · un tope por categoría y los gastos fijos del mes; el de mercado ya en ámbar al 78 %.</sub>
</td>
</tr>
<tr>
<td width="50%">
<img src="docs/capturas/06-fondos.png" alt="Fondos de ahorro con meta anual">
<sub><b>Fondos de ahorro</b> · bolsas con meta anual y su proyección.</sub>
</td>
<td width="50%">
<img src="docs/capturas/07-informes.png" alt="Informes: ahorro del período y evolución del saldo">
<sub><b>Informes</b> · lo ahorrado en el período, la tasa de ahorro y cómo se movió la plata día a día. Exportable.</sub>
</td>
</tr>
</table>

### Modo Empresa

Contabilidad completa para una pyme colombiana, con validez fiscal.

| | |
|---|---|
| **Panel** | Caja disponible, ingresos, gastos y utilidad del período, con serie de seis meses |
| **Movimientos** | Ingresos y egresos con IVA, impuesto al consumo y retenciones —también la de IVA— calculados según el régimen del tercero y la fecha del hecho |
| **Cuentas y bancos** | Caja, bancos y tarjetas de crédito —la tarjeta como lo que es, una deuda—, y los traslados entre ellas asentados en los libros |
| **Facturación** | Emisión y numeración consecutiva, cotizaciones, notas crédito con los conceptos de la DIAN y documento soporte para comprarle a quien no factura |
| **Contabilidad** | Plan de cuentas editable, asientos automáticos y manuales, libros y balance de prueba |
| **Salud contable** | Seis comprobaciones cruzadas que dicen cuál no cuadra, **por cuánto** y dónde se arregla |
| **DIAN** | Calendario de vencimientos que se mueve con el dígito del NIT; borradores de los formularios 300 (IVA), 310 (impuesto al consumo) y 2593 (anticipo del Régimen Simple), el cierre del año del Simple, retenciones y exógena |
| **Inventario** | Catálogo con costo y existencias, y kardex valorizado |
| **Activos fijos** | Alta, depreciación y baja, con el IVA de la compra como mayor valor o como descuento en renta |
| **Nómina** | Liquidación con sus aportes, provisiones y retención, con el salario mínimo, el auxilio y la UVT del año del período |
| **Cierres** | Mensual —con carpeta lista para el contador— y anual |
| **Terceros** | Clientes y proveedores con su régimen y su documento |
| **Colaboradores** | Seis roles: propietario, contador, auxiliar contable, revisor fiscal, socio en solo lectura y vendedora del local |
| **Local compartido** | Varios negocios, cada uno con su NIT, venden en un mismo local: caja única, mercancía en consignación, liquidación con la comisión del local y factura en mandato. El local vende también lo suyo |
| **Activos digitales** | Trazabilidad de cripto con score de origen de fondos |

<img src="docs/capturas/08-panel-empresa.png" alt="Tablero ejecutivo del Modo Empresa">

<sub><b>El tablero ejecutivo</b> · caja, ingresos, gastos y utilidad con su margen; la serie de seis meses, la salud fiscal y los vencimientos que vienen, en una pantalla.</sub>

<table>
<tr>
<td width="50%">
<img src="docs/capturas/09-movimientos.png" alt="Movimientos del mes con IVA neto y pulso de caja">
<sub><b>Movimientos</b> · el IVA neto ya calculado, y el pulso de caja día a día.</sub>
</td>
<td width="50%">
<img src="docs/capturas/10-facturacion.png" alt="Facturación de venta con numeración consecutiva">
<sub><b>Facturación</b> · numeración consecutiva, cliente con su NIT y estado de cobro.</sub>
</td>
</tr>
<tr>
<td width="50%">
<img src="docs/capturas/11-libros.png" alt="Plan de cuentas sobre el PUC">
<sub><b>Contabilidad</b> · el plan de cuentas sobre el PUC, con asientos, retenciones y activos fijos.</sub>
</td>
<td width="50%">
<img src="docs/capturas/12-calendario-dian.png" alt="Calendario tributario DIAN del año">
<sub><b>DIAN</b> · qué se debe, cuándo vence y qué ya está pagado, en todo el año.</sub>
</td>
</tr>
</table>

> Las capturas del Modo Empresa usan la **empresa de práctica** que trae el propio
> producto —de ahí la etiqueta *Práctica* junto al nombre—. Viene sembrada con
> datos de ejemplo para que se pueda probar la contabilidad sin arriesgar una
> empresa real.

### Lo que une a los dos

- **Lo que sacas del negocio llega a tus finanzas.** Cuando sacas plata de tu
  negocio para la casa —o pones de tu bolsillo—, el Modo Personal te lo sugiere
  y tú escoges la cuenta. Nada se crea solo, y en la contabilidad de la empresa
  queda contra tu capital, no como gasto ni como venta.
- **Capi**, un asistente que acompaña ambos modos y responde sobre tus propios datos.
- **Aislamiento por diseño.** Un colaborador ve la empresa a la que lo invitaste y
  nada más: nunca las finanzas personales de nadie. Hay pruebas dedicadas a que
  esa frontera no se mueva.
- **Enlace de auditor.** Una vista de solo lectura para el contador, con **token
  expirable y sin necesidad de cuenta**.

<img src="docs/capturas/13-capi.png" alt="Capi respondiendo sobre los datos de la empresa">

<sub><b>Capi</b> · responde con tus propias cifras —lo que queda en caja después de lo que debes, lo pendiente con la DIAN— y <b>funciona sin conectar ninguna IA</b>: busca en tus datos. Conectar un modelo solo añade preguntarle en tus palabras.</sub>

---

## Vienes de Excel

Cambiar de herramienta no debería costar la historia. Se importan cuatro cosas:

| | |
|---|---|
| **Clientes y proveedores** | Nombre, NIT y contacto |
| **Movimientos** | Ingresos y egresos con su fecha, valor e IVA |
| **Saldos iniciales** | El balance con el que llegas: caja, cartera, deudas y patrimonio |
| **Inventario** | Catálogo con costo y existencias |

Tú emparejas las columnas —nada se adivina cuando adivinar cambiaría un número—,
la importación dice **qué fila no pudo leer y por qué**, y si aun así sale mal,
**se deshace**.

<img src="docs/capturas/14-importar-excel.png" alt="Asistente de importación desde Excel en cinco pasos">

<sub>Cinco pasos, y el tercero es <b>tuyo</b>: emparejar las columnas. Nada se adivina cuando adivinar cambiaría un número.</sub>

---

## PFM Cnota

**Las cuentas del negocio del cuaderno, desde el celular.**

Pfm le sirve a quien ya lleva cuentas. Cnota es para quien todavía las lleva en
un cuaderno, o de memoria: la persona que teje, cultiva, cocina, revende o vende
en una feria y necesita saber **cuánto le quedó**, no aprender contabilidad. Es una
aplicación aparte, hermana de Pfm, que se instala desde el navegador y
**funciona sin señal**.

<img src="docs/capturas/15-cnota.png" alt="Página de PFM Cnota: «Las cuentas de tu negocio, sin enredos»">

<sub><b>PFM Cnota</b> · en piloto. Se entra con un código de invitación y es gratis.</sub>

### Lo que hace

| | |
|---|---|
| **Vendí y Gasté** | Dos botones. Una venta se anota tocando el producto; un gasto, escogiendo en qué fue y cuánto. Lo que más se vende se anota desde Hoy de un solo toque, con Deshacer |
| **Anotar hablando** | En prueba, y se enciende en Ajustes. Se dice «vendí dos gorros de lana a doña Inés, paga después» y la app llena el formulario; nada se guarda hasta que la persona lo confirma con un toque. Entiende también los encargos («me encargaron dos bufandas para el viernes»), lo que llega, lo que pagan, los precios nuevos y cuántos quedan, y responde cuánto debe alguien y qué falta por entregar. Espera si la persona hace una pausa para pensar y no cuenta las muletillas («eh», «pues», «o sea»). Sin señal no puede oír: lo dice y ofrece anotar a mano |
| **Paga después** | Lo fiado: quién quedó debiendo y cuánto, y «Me pagó» cuando abona. Se puede dejar debiendo solo una parte de la venta. Lo mismo con lo que el negocio debe a sus proveedores |
| **Por entregar** | Lo que se encarga hoy y se entrega otro día: para quién, para cuándo, qué dejó y lo que adelantó. Hoy dice cuántos hay, cuál sigue y cuáles se atrasaron; al entregar se dice si pagó lo que faltaba. No cuenta como venta hasta que se entrega. En Clientes, cada cliente muestra sus pedidos y lo que falta, aparte de lo que debe |
| **Recibo por WhatsApp** | De cualquier venta —o de un pedido, con su número y el día de la entrega— sale el recibo, listo para mandárselo al cliente: lo que llevó, lo que abonó y lo que le queda por pagar. Cada negocio escribe una vez lo que su recibo dice al final —su garantía, sus condiciones—, y a quien debe se le manda su cuenta. La app no envía nada sola: abre WhatsApp y la persona lo manda |
| **Productos y servicios** | Un producto se vende por unidad o por medida (libra, kilo, litro, metro), con su código si lo tiene. Un servicio se cobra por persona, por hora o a precio fijo, como un taller o un plan mensual, o a un precio que cambia cada vez, como un viaje o un arreglo |
| **Surtir y lo que cuesta** | Lo que llega de un producto se anota en un paso: sube lo que se tiene, guarda a cuánto salió cada pieza y, si quedó debiendo, la deuda con el proveedor. Con el costo, la app dice cuánto se gana en cada pieza y, en Informes, cuánto se ganó en lo vendido. Cada producto dice a quién se le compra |
| **Lo que tengo** | A cada producto se le puede llevar la cuenta de cuántos quedan: baja sola al vender y avisa cuando se está acabando. Es opcional y nunca impide una venta |
| **Descuentos y promociones** | Un descuento en la venta, por pieza o sobre el total, en porcentaje o en pesos. O una promoción del producto hasta una fecha, que se aplica sola y se acaba sola |
| **Tarjeta de crédito** | Lo comprado con tarjeta es gasto del día, pero no sale de la plata de hoy: Hoy dice aparte cuánto se debe en ella. Se paga toda o compra por compra, y los intereses cuentan como gasto |
| **Tu plata y la del negocio** | «Saqué para mí» y «Puse de mi bolsillo» mueven la plata que hay en la mano sin contar como gasto ni como venta |
| **Para qué fue el gasto** | Un gasto puede ir «para» un producto, y la app dice cuánto se le ha gastado y si ya se recuperó |
| **Hoy** | Lo que queda del mes —o del día—, en grande; debajo, lo vendido y lo gastado, que cambian la lista. En el computador, al lado, lo que está por entregar y lo que le deben al negocio |
| **Informes** | Por día, semana, mes o año, con lo que más se vendió y lo que más se compró. Un panel compara con el periodo anterior y muestra el mejor día, cómo pagaron y lo que hay por cobrar |
| **Fotos** | La de un recibo o de un pedido se toma en el momento o se escoge de las que ya hay. En el computador se toma con el celular: se le apunta a un código y la foto llega sola (con Pfm desplegado) |
| **Copia de seguridad** | Las cuentas se guardan en un archivo y se recuperan en otro celular |

<img src="docs/capturas/16-cnota-app.png" alt="Tres pantallas de Cnota: Hoy, Vendí y anotar hablando">

<sub><b>La app</b>, versión 0.35.3 · <b>Hoy</b> con lo que queda del mes, lo vendido, lo gastado y lo que más se vende; <b>Vendí</b>, una página de la hoja del +, con la mochila escogida y el total en el botón; y <b>anotar hablando</b>, que muestra lo que entendió y espera el «sí». Con datos de ejemplo.</sub>

La bienvenida pregunta a qué se dedica la persona y con eso arma la app: las
medidas que ofrece, las categorías de gasto y el aspecto. No hay nada que
configurar.

### Cómo se conecta con Pfm

Cnota está pensada como la puerta de entrada: lo que la persona anota en
lenguaje llano —«vendí», «gasté», «me quedó debiendo»— Pfm lo recibe y lo
convierte en asientos contables, para que una entidad de apoyo o un contador
vean cuentas en regla sin que nadie haya tenido que aprender el PUC.

Cada cosa llega a su cuenta: lo comprado con tarjeta, como una deuda con el
banco; lo que se surte para revender, como costo de la mercancía; lo que un
cliente adelanta por un encargo, como un anticipo que se cruza el día de la
entrega; y lo que el dueño saca para él, contra su capital —y de ahí, si lo
acepta, a su Modo Personal—.

- **El lado de Pfm está construido**: el alta por invitación, la recepción de lo
  anotado y la entrada desde un segundo celular, con su contrato documentado.
- **En el piloto la app corre sola.** Mientras Pfm no esté desplegado, Cnota se
  publica sin servidor: todo lo anotado **se queda en el celular** y no sale de
  él. Lo pendiente por enviar queda en cola para cuando haya a dónde. Lo único
  que sale sin que la persona lo mande es la voz, y solo si se enciende anotar
  hablando; un recibo o un informe salen por WhatsApp cuando ella los envía.
- **Ensayado de punta a punta en local.** Un celular con 500 productos y 610
  anotaciones sin enviar se conectó por primera vez: todo subió, bajó idéntico a
  un segundo celular y reenviarlo no duplicó nada. Un encargo con anticipo hizo
  el mismo camino, de la app a los libros: al entregarlo, el anticipo y lo que
  debía el cliente quedaron en cero.
- **Lo que falta**: desplegar Pfm, encender la conexión y que un contador revise
  la correspondencia entre lo que se anota y las cuentas contables.

### Por dentro

Es una PWA con Vite y Preact que guarda en IndexedDB y se sirve como archivos
estáticos. Lleva **682 pruebas** propias
(Vitest) y, antes de cada publicación, un revisor que la detiene si el paquete
trae mapas de código, rutas del equipo, claves o rastros de Pfm.

Anotar hablando usa el reconocimiento de voz del navegador, que envía el audio a
su propio servicio —por eso necesita señal—. Entender la frase y llenar el
formulario sí pasa en el celular, con reglas propias probadas frase por frase y
sin ningún modelo de IA: lo que no entiende lo deja vacío en vez de adivinarlo.

---

## Planes

Al registrarte entras con **30 días de Pro incluidos**. Al terminar, la cuenta
vuelve a Free automáticamente y no se cobra nada.

<img src="docs/capturas/02-precios.png" alt="Los tres planes: Free, Pro y Empresa">

| | **Free** | **Pro** | **Empresa** |
|---|---|---|---|
| Precio | $0, sin caducidad | $19.900 COP/mes | $69.900 COP/mes |
| Cuentas · presupuestos · fondos | 1 · 3 · 1 | Sin límite | Sin límite |
| Informes en pantalla | Sí | Sí | Sí |
| Exportación y alertas por correo | — | Sí | Sí |
| Capi | — | Sí | Sí |
| Modo Empresa | — | Sobre una **empresa de práctica** | Sobre **tu empresa real** |
| Invitar a tu contador | — | — | Sí |

Un **local compartido** paga el plan Empresa más un complemento por cada negocio
que tiene en custodia; el cobro lo muestra línea por línea.

> **Degradar no es despojar.** Si dejas de pagar, no se borra nada: la cuenta
> vuelve a Free y la empresa pasa a **solo lectura**. La sigues viendo entera y
> puedes exportar tus libros, tu inventario y tus movimientos. Lo que no puedes
> es seguir registrando hasta reactivar el plan.

Los precios se leen de la configuración en un único sitio, así que la página de
planes, el cobro y los datos estructurados del buscador **no pueden decir cifras
distintas**.

---

## Stack

| Capa | Tecnología |
|---|---|
| Lenguaje | Java 17 |
| Framework | Spring Boot 3.5.16 — Web, Data JPA, Security, Validation, Mail |
| Vistas | Thymeleaf 3.1 con `thymeleaf-extras-springsecurity6` |
| Base de datos | MySQL 8 |
| Documentos | Apache PDFBox · Apache POI, con la marca y la letra Sora en cada PDF |
| Construcción | Maven (wrapper incluido) |

Sin framework de front: HTML, CSS y JavaScript propios; la única librería es
Chart.js, para las gráficas. En la página de inicio, los dos modos se muestran
con capturas en WebP de unos 35 KB; las demás maquetas del sitio público son
HTML y CSS, no imágenes: pesan casi nada y se ven nítidas en cualquier pantalla.

### Dimensiones

| | |
|---|---|
| Código Java | ~70.900 líneas en 577 clases |
| Entidades | 79 |
| Servicios | 99 |
| Plantillas | 126 |
| Endpoints HTTP | 334 |
| Código de pruebas | ~49.700 líneas en 175 clases |
| Pruebas | **1.731** |

---

## Decisiones de diseño que vale la pena conocer

**El balance no se guarda: se deriva.** Sale de los asientos cada vez que se
pide, así que no existe el saldo desactualizado que hay que recalcular. Cuadra
por construcción.

**Una sola puerta por regla.** Quién entra al Modo Empresa se decide en un único
método. La regla llegó a estar escrita en tres sitios y el desajuste dejó entrar
al panel personal bajo el cromo de empresa; desde entonces, una regla, un sitio.

**Sacar plata no es perderla.** Lo que el dueño saca del negocio va contra su
capital, no al gasto: el negocio no sale en rojo por el mercado de la casa, y el
Modo Personal lo recibe como ingreso si el dueño lo acepta. Es la frontera entre
los dos modos, dicha en contabilidad.

**Un encargo no es una venta.** Lo que se encarga hoy y se entrega después se
vende el día de la entrega, como pide la norma de las microempresas. Lo que el
cliente adelanta es una deuda con él (2805) hasta entonces, y ese día se cruza
contra la venta, como hacen Alegra o Siigo al aplicar un anticipo a la factura.

**Ninguna heurística decide sola algo que cambie un número.** En la importación,
una columna llamada «Valor» puede ser base o puede llevar el IVA dentro: las dos
lecturas dan cifras creíbles y una está mal en un 19%. Se pregunta. Lo mismo al
anotar hablando en Cnota: se muestra lo que se entendió, y nada se guarda hasta
el «sí».

**Salud contable no puntúa: señala.** No da una nota sobre 100 —que no se puede
accionar— sino la comprobación que falla, la diferencia exacta y el enlace a la
pantalla donde se arregla.

**Las cifras de la ley tienen fecha.** La UVT, el salario mínimo y el auxilio de
transporte se guardan por año, y las tarifas y cuantías mínimas con su vigencia.
Cada cálculo usa las de la fecha del hecho: una retención de 2025 registrada hoy
sale con la UVT de 2025. Cuando el Consejo de Estado suspende un decreto, es una
fila nueva, no un cambio de código. Un registro normativo versionado junto al
código dice, de cada cifra, qué norma la fija, dónde vive y qué prueba la cuida.

**En el celular, inventario periódico.** Cnota no lleva kardex: anota lo que se
compra para revender y cuenta lo que hay, el sistema que el Decreto 2706 de 2012
permite a las microempresas. El inventario valorizado, con costo promedio, es del
Modo Empresa.

**Un logo hecho de los dos modos.** El símbolo son dos piezas: una moneda, que
es el Modo Personal, y una celda de libro contable, que es el Modo Empresa. Va a
una sola tinta —negra sobre claro, blanca sobre oscuro— y esas mismas piezas
marcan cada modo dentro de la aplicación. Los PDF que se exportan llevan la
misma marca y la misma letra, Sora, que tiene licencia libre (OFL); los Excel,
el encabezado en la tinta de la marca.

**El color de la marca no es color de letra.** El dorado y el teal son tonos de
fondo, de borde y de ícono. Escritos como letra daban de 1,9 a 3,3:1 en el tema
claro, por debajo del 4,5:1 que pide la WCAG. Cada uno tiene su tinta de letra,
más honda en claro y más clara en oscuro, que pasa sobre todas las superficies;
una prueba la mide en los dos temas.

**El esquema se versiona a mano y es idempotente.** `ddl-auto` está en `none`.
Cada migración vive en `database/schema.sql` y puede volver a ejecutarse sin
romper nada.

---

## Pruebas

**1.731 pruebas, todas verdes con `clean`** — unas 49.700 líneas de código de
prueba para 70.900 de producción.

No son 1.731 comprobaciones de que un método devuelve lo que devuelve. Hay tres
familias, y cada una nació de un fallo real que la anterior no habría cogido.

### 1 · Lo que solo se ve mirando

Un defecto visual no rompe nada, así que ninguna prueba de dominio lo nota. **O se
fija con una prueba, o vuelve.**

| Prueba | Qué impide |
|---|---|
| `AislamientoPersonalTest` · `FronteraEntreModosTest` | Que un colaborador alcance datos personales, o que un modo pinte los del otro |
| `InvariantesPlanTest` | Que la escalera de planes se rompa y un plan superior pierda lo que ya tenía |
| `PagoIdempotenteTest` | Que un pago repetido cobre dos veces |
| `PlantillasSanasTest` | Comentarios mal cerrados y `confirm()` del navegador |
| `SeoTest` | Canónica que ignora la cabecera `Host`, JSON-LD válido y precios que no se duplican |
| `ContrasteAaTest` · `TintasDeLetraTest` | Que un cambio de color deje texto por debajo del mínimo legible, o que el dorado y el teal de la marca vuelvan a usarse como letra |
| `LandingComprobadoTest` | Anclas rotas, imágenes sin `alt`, títulos repetidos |
| `LogotipoSinDeformarTest` · `BarraSuperiorTest` | Dos defectos visuales reales que llegaron a producirse y no rompían nada |
| `ConfiguracionProduccionTest` | Que algo pensado para desarrollo se cuele en producción |

### 2 · Uso real, apartado por apartado

**236 casos** que recorren la aplicación *como la usa alguien*, con usuarios
desechables y por los mismos formularios que envía el navegador. Los 23 apartados
de los dos modos, más 13 recorridos completos.

Los casos se ordenan por **probabilidad de que un usuario llegue ahí**: lo que
hace todo el mundo, el uso normal, **el usuario que se equivoca** —la banda que
más defectos entrega— y lo raro pero grave.

Encontró siete defectos que las 1.085 pruebas de entonces no veían, entre ellos un
formato de moneda que **cambiaba según la máquina donde corriera el servidor** y
un mensaje técnico de la base de datos que llegaba a la pantalla del usuario.

### 3 · Seguridad, por clase de vulnerabilidad

<a name="seguridad"></a>Una campana distinta: no *dónde llega un usuario* sino
**por dónde entra un atacante**, ordenada por la prevalencia real del **OWASP
Top 10**.

| | Qué se comprueba |
|---|---|
| `PostsExigenCsrfTest` | Que las ~150 rutas que escriben **exijan su token**, y que ninguna atienda a un anónimo |
| `AislamientoEntreEmpresasTest` | Que una empresa no vea a otra, ni por pantalla, ni por sesión forzada, ni por export |
| `RecursosHijosAcotadosTest` | Que un soporte o una factura no se sirvan por su id a secas |
| `NadaSeInyectaEnLaPantallaTest` | XSS, en las 126 plantillas y en lo que devuelve el servidor |
| `CadenasDeAtaqueTest` | Siete cadenas completas: escalada de rol, robo de sesión, plan vencido |
| `NadaSensibleSeEscapaTest` | Que una contraseña no acabe nunca en el archivo de registro |
| `FormularioNoPrometeMasQueLaEntidadTest` | Que ningún formulario acepte más de lo que la base aguanta |

El proyecto pasó por un **proceso de refuerzo guiado por el OWASP Top 10**:
revisión capa por capa —configuración, controladores, servicios, repositorios,
plantillas y JavaScript—, pruebas dirigidas por clase de vulnerabilidad, y
cadenas de ataque que encadenan pasos que por separado no son nada.

Las dependencias se auditan con **OWASP dependency-check** contra la base del
NVD, y se mantienen al día: el trabajo de refuerzo incluyó actualizar el
framework, el servidor de aplicaciones y las bibliotecas de documentos.

### Y antes de cerrar una línea de trabajo, un recorrido

Una prueba la recorre de punta a punta **contra una copia de la base real** —se
niega a correr en otra— con cada cifra calculada a mano: 113 casos el local
compartido y 67 el Hito Fiscal. Lo que todavía no cumple la norma no cuenta
como falla: queda como sonda, con cifras, para decidir qué va primero.

---

## Puesta en marcha

Requisitos: **JDK 17** y **MySQL 8**.

```bash
# 1 · Base de datos
mysql -u TU_USUARIO -p < database/schema.sql

# 2 · Configuración local
cp src/main/resources/application.properties.example \
   src/main/resources/application.properties
#    …y edítalo con tus credenciales.

# 3 · Arrancar
./mvnw spring-boot:run          # http://localhost:8080

# 4 · Pruebas
./mvnw clean test
```

> `src/main/resources/application.properties` **no se versiona**: lleva
> credenciales. El fichero `.example` documenta cada clave que hace falta.

---

## Estado

**MVP aprobado en la sustentación, auditado y endurecido.** En ensayo de
despliegue. Desde entonces el trabajo es producto: el local compartido y el Hito
Fiscal salieron de conversaciones con microempresarios.

**Construido**

- Modo Personal y Modo Empresa, ambos operativos
- Los tres planes, con su cobro y su degradación
- Migración desde Excel de punta a punta
- Capi
- Local compartido: caja de varios negocios, consignación, liquidación y factura en mandato
- Hito Fiscal: notas crédito, documento soporte, Régimen Simple, retención de IVA,
  impuesto al consumo (formulario 310) e IVA de los activos fijos
- Las cifras legales de cada año, con su registro normativo
- Sitio público: mensaje, planes, preguntas, páginas legales y SEO técnico
- PFM Cnota: la aplicación del celular (versión 0.35.3, en piloto cerrado por
  invitación), con pedidos por entregar y anotar hablando en prueba, y su lado
  en Pfm
- El puente entre los dos modos: lo que el dueño saca del negocio le llega, como
  sugerencia, a su Modo Personal

**Verificado**

- **Auditoría de uso** — 23 apartados y 13 recorridos, 236 casos. Los siete
  defectos que encontró, corregidos con su prueba.
- **Refuerzo de seguridad** — revisión por capa de código y pruebas por clase de
  vulnerabilidad, guiadas por el OWASP Top 10. Dependencias auditadas y al día.
- **Ensayo con el perfil de producción** — arranque, recorrido completo y
  configuración real verificados contra una base aparte.
- **Restauración de la copia de seguridad** — la base reconstruida desde cero
  solo con el respaldo: 52 tablas y 1.378 filas, todas coincidentes.
- **Recorridos contra una copia de la base** — el local compartido (113 casos) y
  el Hito Fiscal (67), todos bien.

**Pendiente**

- Ensayo con HTTPS, para cerrar lo que sin TLS no puede probarse
- Conectar PFM Cnota con Pfm una vez desplegado, y la revisión de sus cuentas por un contador
- Probar anotar hablando con las personas del piloto, frase por frase
- Verificación de correo antes del período de prueba
- Facturación electrónica con un proveedor tecnológico autorizado: hoy la factura
  sale como comprobante interno, sin CUFE

---

## Licencia

**Software propietario. Todos los derechos reservados.**

Copyright © 2026 Rubén Agudelo Alzate.

Este repositorio se publica con fines de **consulta y evaluación**. No se concede
licencia para usar, copiar, modificar, distribuir ni explotar comercialmente el
software ni ninguna parte de él. El texto completo y vinculante está en
[`LICENSE`](LICENSE).

Las bibliotecas de terceros conservan sus propias licencias, y ninguna de las
condiciones de arriba pretende alterarlas.

---

<div align="center">
<sub>Hecho en Colombia.</sub>
</div>
