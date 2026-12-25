# Pendientes explícitos

Lo que **no** está resuelto, con quién depende de ello. La regla que gobierna este archivo:
un pendiente se declara acá o no existe. **Nada se simula en silencio.**

Un pendiente simulado sin declarar es peor que uno abierto: produce un artefacto que parece
válido, y alguien lo va a presentar como si lo fuera.

Última revisión: 2026-09-02.

**Resuelto desde la última revisión:** T-11 (persistencia en DynamoDB del almacén de
idempotencia y del repositorio de transacciones); T-06 (el panel pasó a `node` con suite
propia); **N-01, N-03, N-05 y N-06**, cerrados por los textos oficiales incorporados a
`docs/diseno/normativa/`. El `DOC-ICPP-20 v2.0` confirma que RSA es obligatorio —ECDSA
habría incumplido— y que el perfil alcanza al certificado del firmante, no solo al del
prestador. Lo que abre es un inventario de apartamientos concretos:
`docs/CONFORMIDAD-PERFIL-CERTIFICADO.md`.

---

## 1. Bloqueantes del nivel 2 en producción

**Reencuadrado por el ADR-0011.** FNC dejó de ser prestador, así que estos requisitos ya no
bloquean al proyecto: **B-03 no aplica**, y B-01 y B-02 pasan a ser condiciones que debe
cumplir el *cliente* que quiera operar el nivel 2 en producción. FNC entrega el motor capaz de
usarlas.

Lo que no cambia es la regla: sin fecha cierta de un tercero y sin una CA real, una firma con
certificado efímero es inverificable a futuro. El art. 63.1.b de la ley lo confirma incluso
para la firma cualificada, que **no hace fe respecto de la fecha** sin sello de tiempo de un
prestador cualificado.

| # | Pendiente | Depende de | Estado |
| :-- | :---- | :---- | :---- |
| B-01 | *(pasa al cliente)* **Contratar la TSA cualificada** con un PCSC habilitado en Paraguay (Confirma, VIT, CODE 100, Documenta, SOS Tecnología). Sin fecha cierta de un tercero, una firma con certificado efímero es inverificable a futuro (ADR-0004) | Negocio | Abierto |
| B-02 | *(pasa al cliente)* **Emitir el certificado real de la CA intermedia** sobre la clave que ya vive en KMS. Hoy `dev` usa una raíz autofirmada generada por Terraform | SecOps + PKI | Abierto |
| ~~B-03~~ | ~~**Presentar el formulario `FOR-ICPP-02`** ante la DGFDCE del MIC~~ **Cerrado por el ADR-0011: no aplica.** El art. 15 de la ley dirige la obligación a los *prestadores*, y FNC dejó de serlo. Reaparecería si el modelo de entrega pasara a alojamiento gestionado por FNC | — | **No aplica** |

Mientras tanto, `dev` opera con CA autofirmada y TSA de prueba **etiquetadas en cada
certificado y en cada acta** (`environment=dev`, `tsa=test`).

---

## 2. Verificaciones normativas sin fuente de primera mano

Estas afirmaciones sostienen decisiones ya tomadas y **provienen de documentos de análisis,
no del texto oficial**. No están en el repositorio y nadie del equipo las leyó de primera
mano.

| # | Qué hay que verificar | Qué decisión sostiene | Riesgo si es falsa |
| :-- | :---- | :---- | :---- |
| N-08 | **Ley N.º 4868/2013 y Decreto N.º 1165/2014**, sobre contratación electrónica | Obligaciones de información previa, resumen revisable, acuse de recibo y conservación que la revisión del primer tenant atribuye a esos textos, citando sus arts. 16 y 17 como relevantes para la pantalla de revisión y la entrega posterior | **No están en el repositorio**: ninguna de esas afirmaciones está contrastada |
| N-02 | **Texto de la Res. SS.SG. N.º 210/2025**, arts. 4 y 9 | Norma citada en la constancia del perfil `PY` | La constancia citaría mal la norma que la habilita |
| N-07 | **Artículo 404 del Código Civil Paraguayo** | Qué hay que probar cuando se impugna la autenticidad de una firma electrónica: es la remisión del art. 40 de la ley | Es el requisito central de la firma no cualificada y no está contrastado. Sustituye a la cita del art. 308 del Código Procesal Civil, que los documentos de análisis daban por buena y **es incorrecta** |
| N-04 | Número **PEN** de la organización para el OID de política de certificado | Extensión `certificatePolicies` | Hoy el OID es un marcador de posición |

**Acción concreta:** los textos oficiales tienen que entrar al repositorio antes de que se
los cite en producción. Una norma sin su PDF es una cita que nadie puede contrastar.

**Los textos que ya entraron viven en `docs/diseno/normativa/`,** con un `LEEME.md` que
distingue lo que cada uno acredita de lo que no. Conseguir un documento no cierra por sí
solo la verificación que lo motivó: la Res. 262/2024 está en el repositorio y N-01 sigue
abierto, porque lo que hace falta es su Anexo.

---

## 3. Revisión legal pendiente

| # | Pendiente | Detalle |
| :-- | :---- | :---- |
| L-01 | **Revisión legal de la lista de actos excluidos** (`legal_guard`) por asesoría paraguaya | La lista se construyó por criterio técnico. Su historial en el control de versiones es evidencia de diligencia, pero no sustituye el dictamen |
| L-02 | **Datos de identificación del prestador en la DPSC** | El documento tiene campos entre corchetes: razón social, registro público, REPSE, representante legal, dominio, contacto del CISO |
| L-03 | **Coherencia entre la DPSC y el algoritmo implementado** | La DPSC declara RSA-4096. Si N-01 cambia la decisión del ADR-0006, **la DPSC debe corregirse antes de presentarse** |
| L-04 | **Póliza de responsabilidad civil voluntaria** | No exigible a un PSCNC, pero recomendada por el tratamiento de biometría de terceros. Decisión de negocio |
| L-05 | **Consulta escrita al MIC** sobre el alcance del registro y sobre el perfil | Cierra el punto opinable del encuadre, y suma tres preguntas que el `DOC-ICPP-20` no responde: (a) si el `extendedKeyUsage` admite OID adicionales a los dos enumerados; (b) si el perfil admite apartamientos en entornos no productivos, donde el certificado debe poder distinguirse a simple vista; (c) **quién emite el certificado de la CA intermedia de un prestador no cualificado** — el `DOC-ICPP-01 v2.0` declara que la política de la ACR-Py alcanza a los certificados emitidos a prestadores *cualificados*, y no dice si emite a los no cualificados. De la respuesta depende que nuestra raíz ancle en el Estado o sea privada |

---

## 4. Conformidad del certificado efímero con el `DOC-ICPP-20 v2.0`

Apartamientos entre el perfil que la norma fija para el *certificado no cualificado de
firma electrónica* (§4.1) y lo que emite `crypto/ephemeral_ca.py`. **P-01, P-02, P-04 y la mayor parte de P-05
están corregidos**; queda lo de abajo. No
son alcance diferido: son **incumplimientos de campos marcados obligatorios**, detectados
al leer el texto oficial. El análisis campo por campo, con lo que la norma además
*confirma*, está en `docs/CONFORMIDAD-PERFIL-CERTIFICADO.md`.

Ninguno afecta al **nivel 1**, que no emite certificados. Todos bloquean el nivel 2 en
producción, que ya estaba bloqueado por B-01 y B-02.

| # | Apartamiento | Detalle |
| :-- | :---- | :---- |
| P-03 | **Falta decidir dónde viaja el identificador de transacción en producción** | Resuelto a medias: la OU ya vale el literal del perfil en producción y conserva la marca `[NO VALIDO - ENTORNO {ENV}]` fuera de ella, de modo que los dos entornos nunca emiten el mismo sujeto. Lo que queda es el identificador de transacción, que en producción ya no cabe en la OU. **No se perdió el vínculo**: el acta sellada registra el número de serie del certificado. Falta decidir si se reubica —extensión propia, `User Notice` de `certificatePolicies`— o si alcanza con el serial |
| P-05 | **`authorityInfoAccess` ausente, y no hay a qué apuntar** | Resuelto todo lo demás: `keyUsage` ya lleva `keyEncipherment`, `extendedKeyUsage` ya lleva `clientAuth`, y `certificatePolicies` ya emite el *CPS Pointer* y el *User Notice*. Queda el `authorityInfoAccess`, que **no se puede emitir con verdad hoy**: el campo apunta al método de acceso a la información de revocación —OCSP— y el servicio publica CRL, no OCSP. Declarar una URL que no se sirve sería una afirmación falsa en un documento probatorio. Exige decidir entre levantar un respondedor OCSP o publicar el certificado de la CA para un `caIssuers`, y en ambos casos es trabajo de infraestructura que además depende de B-02 |
| P-06 | **El OID de *Document Signing* de Microsoft se conserva deliberadamente** | El perfil enumera dos OID en el `extendedKeyUsage` sin declarar la lista cerrada, y ese tercero es el que hace que Adobe reconozca el propósito del certificado. Quitarlo degradaría el producto por una regla que puede no existir. **Es una decisión de producto tomada bajo incertidumbre**, no una obligación legal: se revisa con la respuesta a L-05 |

El orden de ataque sugerido y las tres preguntas que el texto no cierra están al final de
`docs/CONFORMIDAD-PERFIL-CERTIFICADO.md`; las preguntas viajan con L-05.

---

## 5. Alcance técnico diferido

| # | Pendiente | Por qué se difiere |
| :-- | :---- | :---- |
| T-27 | **`deploy.sh` usa `npm ci` sin `package-lock.json`** | `deploy.sh` (`fase_calidad`, línea 580, solo si falta `node_modules`) ejecuta `npm ci`, que exige un `package-lock.json`, y los paquetes Node del repositorio usan `pnpm` con `pnpm-lock.yaml` (política contra ataques de cadena de suministro; nunca `npm install`). Afecta al panel y al SDK. Antes de usarlo hay que cambiarlo a `pnpm install --frozen-lockfile` con `ignore-scripts=true` y revisar también las líneas 502 (`requiere_comando npm`), 583, 589-590 y 687-689 (`npm run`, `npm test`). Es un cambio de script del estándar: se coordina con Seguridad General |
| T-28 | **`# type: ignore` sin comentario que explique por qué** | La regla del proyecto exige explicarlos. Sin comentario: `crypto/ca_signer.py` (líneas 82 y 96), `orchestrator/security.py:87` (cliente de Secrets Manager) y los seis `attr-defined` de `evidence/report.py` (líneas 126-131). Los de `crypto/pades.py` y `crypto/tsa.py` ya están explicados. Se documentan o se reemplazan por tipos propios |
| T-29 | **`jobs/crl_publisher.py` habla con S3 sin pasar por `repositories/`** | La regla de capas dice que solo `repositories/` habla con DynamoDB y S3. El publicador de CRL usa `put_object` y `get_object` directos (líneas 140-141 y 168-170); se mueve detrás de un puerto o se declara la excepción en un ADR |
| T-30 | **`state_machine.py` y el contrato v1 no coinciden** | CLAUDE.md dice que toda transición pasa por `orchestrator/state_machine.py`, pero `orchestrator/transacciones.py` (contrato v1) maneja sus propios estados (`CREATED`, `CONFIRMED` y `EXPIRED`; `REJECTED` está declarado en `models/v1.py` y nada lo usa). Se decide con Andres, con botón, cuando se toque ese código |
| T-31 | **Vencimientos de excepciones de dependencias** | Excepción de `pillow` (`CVE-2026-137940`) vence el 2027-01-22: si ya hay versión corregida, subirla y borrar la excepción. `CKV_GHA_7` y las de infraestructura vencen el 2027-03-01. Están en el registro de vencimientos de Seguridad General |
| T-22 | **La respuesta heredada de `POST /v1/signing-sessions/{id}/confirm` no declara si el sello es cualificado** | Su `TimestampInfo` publica autoridad, serie y hora, y nada más: un integrador que lea esa respuesta no distingue un sello de prueba de uno de fecha cierta sin analizar el token. **La evidencia sí lo declara**: la pista de auditoría registra `tsa_qualified` y el expediente deja de afirmar un prestador cualificado cuando el sello es de prueba — que es lo que se exhibe. No se agregó a la respuesta porque cambia el contrato público de una superficie prevista para retirarse (el contrato v1 se montó en un router aparte justamente para poder quitarla), y el SDK no la consume. Se cierra retirando `/v1/signing-sessions` o, si se decide conservarla, agregando el campo como cambio compatible con su `api/openapi.yaml` regenerado |
| T-19 | **El bloque de constancia no se emite todavía desde el flujo de firma** | `ConstanciaFirma` y su impresión están hechos y probados, pero el nivel 2 aún no lo arma a partir de la transacción: faltan el carácter en que se firma, el nombre del documento y el correlativo del tenant, que el contrato v1 no pide. Es un cambio de contrato y va con su ADR |
| T-20 | **Decidir si la cédula del bloque va enmascarada o completa** | La revisión del tenant se contradice: su regla dice «cédula, al menos parcialmente» y su ejemplo muestra el número entero. El bloque viaja dentro del PDF que el firmante descarga y reenvía, así que es una decisión de exposición de datos y no de maquetación. Hoy el motor imprime lo que recibe: la política la fija quien despliega |
| T-24 | **La hoja de firma existe solo en el script de prueba** | `scripts/firmar-prueba-alianza.py --hoja-de-firma` agrega una página final para las firmas como actualización incremental: la huella del archivo original, el bloque del firmante y un espacio reservado para la firma cualificada posterior. Se usó en la prueba con Alianza (2026-09-11) porque el documento no tenía lugar libre para el bloque. Para entrar al motor necesita ADR: cambia **qué documento se cierra y se hashea** (regla #3) —el bloque declara la huella del original más la hoja, no la del archivo que envió el tenant— y toca el contrato v1. Es una decisión de producto, no una obligación legal |
| T-26 | **Falta el resultado de la prueba con el firmador de Alianza** | El PDF de prueba se entregó el 2026-09-11 con la firma no cualificada de un cliente ficticio. Localmente quedó comprobado —con pyHanko y con `pdfsig`— que una segunda firma incremental no invalida la primera. Falta saber si **su** firmador acepta un PDF con una firma previa emitida por una CA no confiable (si la rechaza, se le entrega el certificado de la CA de desarrollo), dónde estampa la suya y si agrega sello de tiempo, que en la reunión del 03-sep quedó sin confirmar. El resultado se registra acá |
| T-21 | **Datos del tenant con caracteres que la fuente del bloque no codifica** | El bloque usa Courier estándar, que el visor lee en WinAnsi, y pyHanko escribe el texto en PDFDocEncoding: coinciden en ASCII y en las letras acentuadas, y difieren en signos tipográficos —«…» sale «ƒ»; el apóstrofo tipográfico de un apellido, las rayas y las comillas curvas también se desplazan—, y lo que no entra en PDFDocEncoding sale en UTF-16, ilegible. Los rótulos del perfil y la huella ya son ASCII, y `test_constancia_visible.py::TestLaFuenteCodificaLoQueSeImprime` lo verifica; **los datos del firmante, no**: el motor imprime lo que recibe. Hay dos salidas y ninguna es de maquetación: normalizar a ASCII —cambia el nombre que el bloque declara— o incrustar una fuente con cobertura Unicode. Se decide con T-19, que es cuando esos datos empiezan a llegar desde la transacción |
| T-16 | **Falta verificar un despliegue real en la cuenta de un cliente** | Resuelto lo documental y lo de nombres: el contrato de despliegue está en `docs/DESPLIEGUE-DEL-CLIENTE.md`, el prefijo de recursos es la variable `resource_prefix` (por defecto `fenc`, que ya no etiqueta al cliente como prestador) y la configuración deriva la cuenta con `aws_caller_identity`. Lo que **no** está comprobado es que un `apply` completo funcione en una cuenta ajena: nunca se aplicó contra ninguna. Hasta hacerlo, «es desplegable por el cliente» es una lectura del código, no un hecho |
| T-17 | **Alojamiento gestionado como servicio limitado, sin construir todavía** | Recomendado y aceptado por dirección como opción comercial futura. **Reabre la obligación de registro del art. 15**: si FNC aloja la plataforma y crea las firmas a cambio de una remuneración, presta un servicio de confianza aunque el cliente firme lo suyo. Exige su propio ADR, la comunicación al MIC con `FOR-ICPP-02` y la conformidad con el `DOC-ICPP-20` — es decir, revive B-02, B-03 y los pendientes P-*. No se empieza antes del dictamen de L-05 |
| T-18 | **Elegir la autoridad de sellado de tiempo del entorno de desarrollo** | Existen TSA públicas gratuitas conformes a RFC 3161 (FreeTSA, DigiCert, Sectigo) y es posible operar una propia sobre KMS con `sigstore/timestamp-authority`. **Ninguna sirve para fecha cierta en Paraguay**: el art. 63.1.b exige un sello de un *prestador cualificado*, y ninguna de ellas lo es acá. Sirven para desarrollo y pruebas, donde el acta ya declara `timestamp.qualified: false` |
| T-13 | **La CA raíz autofirmada de `dev` se genera a mano, no con Terraform** | El encargo preveía generarla en la IaC. Hoy la producen las pruebas y el entorno local; falta el recurso de Terraform que la cree y la publique para `dev`. No bloquea el desarrollo del nivel 2 |
| T-01 | **PAdES-B-LTA** para contratos de larga duración | Exige recolectar la cadena completa de validación (OCSP/CRL) e incrustarla en `/DSS`. El nivel B-T ya es suficiente mientras el sellado de tiempo esté garantizado (ADR-0004) |
| T-02 | **Habilitación comercial de la jurisdicción `BO`** | El perfil es estructural y está marcado `sin_validacion_legal`. Exige documentos fuente bolivianos y revisión legal local (ADR-0008) |
| T-03 | **Dígito verificador de la cédula paraguaya** | La validación comprueba formato, no dígito verificador |
| T-04 | **Modo COMPLIANCE de S3 Object Lock no se puede simular fielmente** en pruebas locales | Se valida en el entorno `dev` real (ADR-0003) |
| T-05 | **Alta automatizada de tenant** | Crear un tenant implica claves, alias y políticas de KMS: es una operación de infraestructura, no un registro en una tabla (ADR-0006) |
| T-14 | **El visor forense sigue con datos sintéticos, y no puede dejar de estarlo todavía** | La verificación pública **ya consume la API real**: `GET /v1/verify/{code}` y `/.well-known/fnc-keys.json` no exigen credenciales, así que el panel trae la constancia, verifica su acta con WebCrypto y contrasta ambas. El expediente forense es otra cosa: la API B2B se autentica con **HMAC sobre un secreto compartido por inquilino**, y ese secreto no puede vivir en un navegador — ponerlo ahí lo entregaría a cualquiera que abra las herramientas de desarrollo, junto con la capacidad de firmar peticiones en nombre del inquilino. Depende de T-15 |
| T-15 | **El panel no tiene sesión propia** | `esquema-dashboard-b2b-pscnc.md` §5.2 prevé Cognito o el proveedor federado del cliente con MFA obligatorio, y no existe: no hay endpoints de sesión del panel ni control de acceso por rol. Es el requisito que bloquea T-14, y no es trabajo de frontend |
| T-07 | **Límite de tiempo en la extracción de texto del PDF** | Ya no hay CVE abiertas en pypdf —se actualizó a 6.16.2—, pero la mitigación sigue teniendo sentido por sí misma: `legal_guard` analiza un PDF que envía el tenant, y ni el límite de tamaño (25 MiB) ni el de caracteres (200.000) detienen un bucle infinito. Deja de ser urgente y pasa a ser defensa en profundidad |
| T-08 | **WAF con limitación de tasa sobre CloudFront** | Excepción AWS-0011 del manifiesto, con vencimiento el 2026-12-02. **El egreso ya está restringido**: el grupo de seguridad declara destinos concretos —listas de prefijos de AWS y un rango configurable para la TSA— en lugar de abrir el puerto 443 entero, de modo que una exfiltración desde el contenedor no tiene salida. La lista de rangos externos está vacía hasta contratar la TSA (B-01), lo que impide que el nivel 2 opere: es lo que el ADR-0007 ya declara |
| T-09 | **Las condiciones de las políticas de clave de KMS no están verificadas contra AWS real** | Ver el detalle abajo: es una limitación del simulador, no un olvido |
| T-12 | **El modo `otp_mode: FNC_MANAGED` está declarado pero no implementado** | Exige el proveedor de mensajería. Hoy se rechaza con un motivo propio en lugar de fallar de forma ambigua. El primer tenant usa `TENANT_VERIFIED`, así que no bloquea su integración |
| T-10 | **`moto` ignora `MessageType="DIGEST"` de `kms:Sign`** | Vuelve a aplicar SHA-256 sobre el digest, mientras AWS lo firma tal cual. Por eso el sellado de actas se prueba contra un doble fiel a la semántica documentada y no contra `moto`. Conviene reverificarlo contra `dev` real junto con la prueba de humo de T-09 |

### T-09 · Qué prueban y qué no prueban los tests de aislamiento por clave

Distinción que conviene no perder de vista al leer `test_tenant_keys.py`, porque de ella
depende cuánta confianza merece:

**Lo que sí queda demostrado, y es criptográfico:** un texto cifrado para el inquilino A no
puede descifrarse en el contexto del inquilino B ni en el de otra transacción. El contexto
de cifrado va **autenticado junto con el texto cifrado**, de modo que alterarlo invalida el
descifrado por construcción del cifrado autenticado, no por una regla que alguien pueda
desactivar. Ese comportamiento es idéntico en `moto` y en AWS, y está comprobado.

**Lo que NO queda demostrado:** que las *condiciones de la política de clave* funcionen.
`moto` no evalúa políticas de KMS — se verificó explícitamente: permite cifrar **sin**
contexto de cifrado, que es justamente lo que la política de producción deniega. En
consecuencia, estas condiciones están escritas y revisadas, pero no ejercitadas:

* `kms:EncryptionContext:tenant_id` obligatorio e igual al inquilino de la clave.
* `kms:EncryptionContext:transaction_id` obligatorio.
* `kms:ViaService` acotado a S3 y DynamoDB de la región.
* La denegación de `kms:ScheduleKeyDeletion` fuera del rol de emergencia.
* La separación de funciones: que los roles de administración no puedan firmar.

**Cómo se cierra:** una prueba de humo contra el entorno `dev` real, una vez que exista la
cuenta de AWS (B-01/B-02), que intente cada operación denegada y espere `AccessDenied`.
Mientras tanto, el control existe en la política pero su eficacia se apoya en la revisión
del código, no en una comprobación automática.

---

## 6. Configuración remota de GitHub (la ejecuta el propietario)

El bootstrap del estándar se ejecutó con `--sin-gh`: crear variables y secretos, y
aplicar rulesets, son cambios en la cuenta de GitHub y no los hace un agente.

**Dos identidades, a propósito.** `AndresAlberdi` es la persona que revisa y aprueba;
`segurolotengopy` es la identidad de automatización que empuja ramas y abre los PR. No es
una duplicación pendiente de limpiar: es lo que hace efectiva la separación de funciones.
GitHub no permite aprobar el propio PR, de modo que si el agente abriera los PR con la
cuenta de la persona, el ruleset de `main` no podría satisfacerse — y quitarle la
aprobación obligatoria para resolverlo eliminaría la revisión por pares, que es la razón
de ser del ruleset. Por eso `aprobado_por` de cada excepción de seguridad nombra a la
persona: una excepción aprobada por la identidad de automatización no es una aprobación.

**Secretos** (Settings → Secrets → Actions). Ninguno es imprescindible hoy, porque el
manifiesto declara `produccion: false`:

| Secreto | Para qué | ¿Hace falta ya? |
| :---- | :---- | :---- |
| `GITLEAKS_LICENSE` | Solo si el repositorio pasa a una organización | No |
| `RELEASE_TOKEN` | PAT fine-grained para que el tag de `release.yml` dispare el pipeline | No, hasta el primer release |
| Credenciales de despliegue | Se generan con `setup-oidc-aws.sh` cuando exista la cuenta | No, hasta B-01/B-02 |

**Variables** (Settings → Variables → Actions): `MODO=A`, `GHAS_ENABLED=false`,
`NODE_VERSION=22`, `PYTHON_VERSION=3.12`, `COVERAGE_MIN=70`, `BLOQUEAR_EN=CRITICAL,HIGH`,
`WORKFLOW_PRODUCCION=ci-multicloud.yml`, `TAG_FIRMADO_REQUERIDO=false`. Las de despliegue
(`STAGING_URL`, `PROD_URL` y las de la nube) quedan para cuando exista la cuenta.

**Ruleset de `main`**: exigir el check `compuerta-pr` y revisión por pares. Es lo que impide
que un cambio entre sin pasar el pipeline.

**Estado (2026-09-02): el pipeline pasa por completo.** Corrió por primera vez en el PR #9,
donde se corrigieron ocho fallos —cuatro de configuración del repositorio y cuatro defectos
del propio estándar—. `compuerta-pr` termina en verde con 34 checks.

**Orden que conviene respetar:** el check tiene que haber corrido y pasado **antes** de
exigirlo. Aplicar el ruleset sobre un check que nunca se ejecutó deja el repositorio
bloqueado esperando algo que puede fallar por causas todavía desconocidas, y obliga a
depurar el pipeline con `main` ya protegido.

---

## 7. Decisiones de negocio abiertas

| # | Pregunta | Quién decide |
| :-- | :---- | :---- |
| D-01 | ¿Se ofrece custodia del PDF firmado como servicio contratable? Hoy el nivel 2 procesa en memoria y no conserva | Producto |
| D-02 | ¿Aislamiento físico (cuenta AWS dedicada) para qué tipo de tenant? El ADR-0005 lo contempla como modelo *silo* opcional | Producto + Arquitectura |
| D-03 | Política de precios por nivel de servicio y por transacción | Negocio |
