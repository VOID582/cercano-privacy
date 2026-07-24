# Cercano Privacy Policy / Política de privacidad de Cercano

*See also: [Terms and Conditions / Términos y Condiciones](../terms-and-conditions/)*

---

## English

**Last updated: July 24, 2026**

### 1. Introduction

This Privacy Policy explains, in plain language, how Cercano ("the App") handles information when
you install and use it. Cercano is developed by the developer of Cercano, operating under the trade
name **Swisdom Studio** ("we", "us", "the Developer"). We wrote this policy to be read by an actual
human being, not just to satisfy a checklist — if anything here is unclear, write to us at the
address in Section 12 and we will clarify it.

This policy applies to the Cercano Android application distributed through Google Play, to any
update or new version we release, and to the limited set of third-party services described in
Section 6. It does not apply to third-party apps, websites, or services you may reach through links
inside Cercano, which are governed by their own privacy policies.

### 2. Our guiding principle: local-first, privacy by design

Cercano is built around a single non-negotiable design principle: **your data belongs on your
device, not on our servers.** We do not operate a backend for user data, we do not run analytics or
telemetry, and we have deliberately designed the App so that, in the overwhelming majority of use
cases, we have no technical means of ever seeing what you type into Cercano. This is not a marketing
claim layered on top of the product — it is a structural property of how the App is built, described
in more technical detail throughout this policy.

### 3. Who is the data controller

The data controller responsible for the limited processing described in this policy is the
developer of Cercano, operating under the trade name **Swisdom Studio**. Because Cercano stores your
data exclusively on your own device, in practice **you are the one who controls almost all of your
data** — our role as "controller" in the formal sense is narrow, and is limited mainly to the
subscription-validation processing described in Section 6.

### 4. What data the App handles, and where it lives

- **People, cadences, interactions, notes, special dates, links, and photos** you add: stored only
  on your device, inside an encrypted local database (SQLCipher). The encryption key for that
  database is itself protected by the Android Keystore, the hardware-backed key store built into
  the Android operating system — the same mechanism used to protect credentials for banking apps.
  We never see this data, because it never leaves your device unless you explicitly export it.
- **App preferences** (theme, accent color, language, sort order, daily reminder time, and similar
  settings): stored locally on your device using Android's DataStore, never transmitted anywhere.
- **Backups**: generated only when you explicitly request one, from the Settings screen. Each
  backup is encrypted end-to-end with a passphrase that only you choose and only you know — we
  never receive, store, or have any way to recover that passphrase. You decide where the backup
  file is saved (locally, or to a cloud storage app you control). Photos are intentionally excluded
  from backup files to keep them small and portable.
- **Home-screen widget**: if you add the "Today" widget to your home screen, it reads directly from
  the same on-device, encrypted repositories the App already uses — it does not open a separate
  connection to your data and does not introduce any new storage location.

### 5. What Cercano does NOT do

We think it is just as important to tell you what we deliberately chose not to build:

- No account creation, no sign-up, no "Sign in with Google" flow of any kind.
- No servers of ours ever receive your data: there is no analytics SDK, no crash-telemetry service,
  no advertising SDK, and no background sync of any kind.
- We do not read your call log and we do not read your SMS messages — Cercano never requests the
  permissions that would allow either.
- We do not request blanket access to your address book. When you import a contact, Android's own
  system contact picker opens outside the App; you choose exactly one contact, and only that
  contact's name, phone number, and photo are copied into Cercano. The App never requests the
  `READ_CONTACTS` permission for this flow.
- We do not sell, rent, or share your data with data brokers, advertisers, or any other third party,
  because we do not have your data to begin with.

### 6. Permissions the App may request, and why

Android requires apps to explicitly request sensitive permissions. Cercano requests the minimum set
needed for the features you actually use, each tied to a specific, user-visible purpose:

- **Notifications (`POST_NOTIFICATIONS`)**: requested during onboarding, used to show the daily
  digest reminder ("today it's a good day to reach out to X") and special-date reminders (like
  birthdays). You can revoke it at any time in Android's app settings, and Cercano keeps working
  without it — you simply won't receive reminders.
- **Exact alarms (`SCHEDULE_EXACT_ALARM`)**: used so that special-date reminders (for example, a
  birthday) fire precisely at the time you configured, rather than at some approximate time chosen
  by the system's battery-optimization heuristics. This is requested from Settings, with a clear
  explanation, never silently.
- **Boot-completed receiver (`RECEIVE_BOOT_COMPLETED`)**: exact alarms do not survive a device
  restart on Android; this permission lets the App silently re-schedule your existing reminders
  after you restart your phone, so you don't have to reopen the App for them to keep working.

Cercano does **not** request, and will never request, `READ_CALL_LOG`, `READ_SMS`, background
location, or full `READ_CONTACTS` access — these are excluded by design, not merely unused today.

### 7. Purchases and the third-party services involved

The optional "Cercano Pro" subscription is processed through **Google Play Billing**, using the
Google account already configured on your device. We never receive, see, or store your payment
card, bank details, or any other financial information — that information is handled entirely by
Google, under Google's own privacy policy and terms.

To determine whether a given install of the App is entitled to Cercano Pro features, we use a
third-party subscription-management service, **RevenueCat**. RevenueCat receives only an anonymous,
app-specific transaction identifier generated by Google Play Billing — never your name, your Google
account email, your contacts, notes, or any other content you enter into the App. You can review
RevenueCat's own privacy policy at <https://www.revenuecat.com/privacy>, and Google's at
<https://policies.google.com/privacy>.

Because RevenueCat and Google operate infrastructure that may process data outside of your country
of residence, this narrow, anonymized transaction data may be transferred internationally as part
of normal subscription validation. No other category of data described in this policy is ever
transferred anywhere, because no other category of data ever leaves your device.

### 8. How long we keep data

Because almost all of your data lives exclusively on your device, retention is, in practice, up to
you: your People, Interactions, Notes, and Special Dates remain in the App's encrypted database for
as long as you keep the App installed, and are permanently removed when you uninstall it or delete
them manually from within the App. Backup files you create persist wherever you chose to save them,
for as long as you choose to keep them — we have no visibility into, and no control over, backup
files once they leave the App. The narrow, anonymized subscription-transaction identifier described
in Section 7 is retained by RevenueCat and Google according to their own retention policies, not
ours.

### 9. How we protect the data we do handle

Even though our processing footprint is intentionally small, we take it seriously:

- All user-generated content is stored in a SQLCipher-encrypted database at rest, not a plaintext
  file that any app with storage access could read.
- The database encryption key is generated and protected using the Android Keystore, so the key
  itself is never stored in plain form anywhere the App's own code could accidentally expose it.
- Backup files use end-to-end encryption keyed to a passphrase only you hold; we could not decrypt
  a backup file even if compelled to, because we never receive the passphrase.
- We do not log encryption keys, passphrases, or the content of your data to any diagnostic system,
  local or remote.

No security measure is perfect, and we cannot guarantee absolute security against a sufficiently
resourced attacker with physical access to an unlocked, unencrypted device — but the design choices
above reflect a genuine attempt to minimize risk, not a compliance afterthought.

### 10. Your rights

Because your data exists almost entirely on your own device, you already have the most complete
form of control available: you can export it, delete it, or take it with you at any time, without
needing to ask us for permission or wait for us to process a request. Concretely:

- **Access and portability**: export your data at any time from Settings → Privacy, in a format you
  can read or move elsewhere.
- **Rectification**: edit any Person, Interaction, Note, or Special Date directly within the App at
  any time.
- **Deletion / erasure**: delete individual records from within the App, or remove all data at once
  by uninstalling the App.
- **Objection / restriction**: since the App does not process your data for any purpose you have not
  directly initiated (there is no analytics or profiling to object to), this right is, in practice,
  automatically respected.

For the narrow subscription-validation data described in Section 7, which we do not control
directly, you can exercise your rights with Google and RevenueCat through their own respective
privacy policies, or contact us and we will do our reasonable best to assist.

### 11. Children's privacy

Cercano is not directed at children, and we do not knowingly collect information from children,
beyond whatever an adult user voluntarily and deliberately enters about a minor as part of their own
use of the App (for example, a child's birthday, entered by a parent). If you believe a child has
provided us with personal data in some other way, contact us and we will address it.

### 12. Changes to this policy

We may update this policy from time to time, to reflect changes in the App's functionality or in
applicable law. When we make a material change, we will update the "Last updated" date at the top
of this page, and, where reasonably practical, mention the change inside the App or on its Google
Play listing. We encourage you to review this page periodically.

### 13. Contact

Questions, concerns, or requests related to this policy can be sent to:
**swisdomgames@gmail.com**

---

## Español

**Última actualización: 24 de julio de 2026**

### 1. Introducción

Esta Política de Privacidad explica, en lenguaje claro, cómo Cercano ("la App") maneja la
información cuando la instalas y la usas. Cercano es desarrollada por el desarrollador de Cercano,
operando bajo el nombre comercial **Swisdom Studio** ("nosotros", "el Desarrollador"). Escribimos
esta política para que la lea una persona de verdad, no solo para cumplir un requisito formal — si
algo aquí no queda claro, escríbenos a la dirección de la Sección 12 y te lo aclaramos.

Esta política aplica a la aplicación Android Cercano distribuida a través de Google Play, a
cualquier actualización o nueva versión que publiquemos, y al conjunto limitado de servicios de
terceros descrito en la Sección 6. No aplica a apps, sitios web o servicios de terceros a los que
puedas llegar a través de enlaces dentro de Cercano, que se rigen por sus propias políticas.

### 2. Nuestro principio rector: local-first, privacidad por diseño

Cercano está construida alrededor de un único principio de diseño no negociable: **tus datos
pertenecen a tu dispositivo, no a nuestros servidores.** No operamos un backend para datos de
usuario, no corremos analítica ni telemetría, y hemos diseñado deliberadamente la App para que, en
la inmensa mayoría de los casos de uso, no tengamos ningún medio técnico de ver jamás lo que
escribes en Cercano. Esto no es una frase de marketing sobre el producto — es una propiedad
estructural de cómo está construida la App, descrita con más detalle técnico a lo largo de esta
política.

### 3. Quién es el responsable del tratamiento

El responsable del tratamiento de los datos limitados que se describen en esta política es el
desarrollador de Cercano, operando bajo el nombre comercial **Swisdom Studio**. Como Cercano guarda
tus datos exclusivamente en tu propio dispositivo, en la práctica **eres tú quien controla casi
todos tus datos** — nuestro rol como "responsable" en el sentido formal es acotado, y se limita
principalmente al tratamiento de validación de suscripción descrito en la Sección 6.

### 4. Qué datos maneja la app y dónde están

- **Personas, cadencias, interacciones, notas, fechas especiales, vínculos y fotos** que tú añades:
  se guardan solo en tu dispositivo, dentro de una base de datos local cifrada (SQLCipher). La
  clave de cifrado de esa base de datos está a su vez protegida por el Android Keystore, el
  almacén de claves respaldado por hardware que forma parte del sistema operativo Android — el
  mismo mecanismo que protegen apps bancarias para sus credenciales. Nunca vemos estos datos,
  porque nunca salen de tu dispositivo salvo que tú los exportes explícitamente.
- **Preferencias de la app** (tema, color de acento, idioma, orden de la lista, hora del aviso
  diario y ajustes similares): se guardan localmente en tu dispositivo usando DataStore de
  Android, nunca se transmiten a ningún lado.
- **Respaldos**: se generan únicamente cuando tú lo pides explícitamente, desde la pantalla de
  Ajustes. Cada respaldo se cifra de extremo a extremo con una frase que eliges y conoces
  únicamente tú — nunca recibimos, almacenamos, ni tenemos forma alguna de recuperar esa frase. Tú
  decides dónde se guarda el archivo de respaldo (localmente, o en una app de almacenamiento en la
  nube que tú controles). Las fotos quedan intencionalmente excluidas de los respaldos para que el
  archivo sea pequeño y portable.
- **Widget de pantalla de inicio**: si añades el widget "Hoy" a tu pantalla de inicio, este lee
  directamente de los mismos repositorios cifrados en el dispositivo que ya usa la App — no abre
  una conexión separada a tus datos ni introduce un nuevo lugar de almacenamiento.

### 5. Qué NO hace Cercano

Nos parece igual de importante contarte qué decidimos deliberadamente no construir:

- No hay creación de cuenta, no hay registro, no hay flujo de "Iniciar sesión con Google" de
  ningún tipo.
- Ningún servidor nuestro recibe jamás tus datos: no hay SDK de analítica, no hay servicio de
  telemetría de fallos, no hay SDK de publicidad, y no hay sincronización en segundo plano de
  ningún tipo.
- No leemos tu registro de llamadas ni tus mensajes SMS — Cercano nunca solicita los permisos que
  permitirían ninguna de las dos cosas.
- No pedimos acceso completo a tu agenda de contactos. Cuando importas un contacto, se abre el
  selector de contactos del propio sistema Android, fuera de la App; eliges exactamente un
  contacto, y solo el nombre, teléfono y foto de ese contacto se copian a Cercano. La App nunca
  solicita el permiso `READ_CONTACTS` para este flujo.
- No vendemos, alquilamos ni compartimos tus datos con corredores de datos, anunciantes, ni ningún
  otro tercero, porque de entrada no tenemos tus datos.

### 6. Permisos que puede pedir la app, y por qué

Android exige que las apps soliciten explícitamente los permisos sensibles. Cercano solicita el
mínimo conjunto necesario para las funciones que realmente usas, cada uno ligado a un propósito
concreto y visible para ti:

- **Notificaciones (`POST_NOTIFICATIONS`)**: se solicita durante el onboarding, se usa para
  mostrar el aviso diario ("hoy es buen día para contactar a X") y los recordatorios de fechas
  especiales (como cumpleaños). Puedes revocarlo en cualquier momento desde los ajustes de Android,
  y Cercano sigue funcionando sin él — simplemente no recibirás recordatorios.
- **Alarmas exactas (`SCHEDULE_EXACT_ALARM`)**: se usa para que los recordatorios de fechas
  especiales (por ejemplo, un cumpleaños) suenen exactamente a la hora que configuraste, en lugar
  de a una hora aproximada elegida por las heurísticas de optimización de batería del sistema. Se
  solicita desde Ajustes, con una explicación clara, nunca de forma silenciosa.
- **Receptor de reinicio (`RECEIVE_BOOT_COMPLETED`)**: las alarmas exactas no sobreviven un
  reinicio del dispositivo en Android; este permiso permite que la App reprograme silenciosamente
  tus recordatorios existentes después de reiniciar tu teléfono, sin que tengas que volver a abrir
  la App para que sigan funcionando.

Cercano **no** solicita, y nunca solicitará, `READ_CALL_LOG`, `READ_SMS`, ubicación en segundo
plano, ni acceso completo a `READ_CONTACTS` — estos quedan excluidos por diseño, no simplemente sin
usar hoy.

### 7. Compras y los servicios de terceros involucrados

La suscripción opcional "Cercano Pro" se procesa a través de **Google Play Billing**, usando la
cuenta de Google ya configurada en tu dispositivo. Nunca recibimos, vemos ni almacenamos tu tarjeta
de pago, datos bancarios, ni ninguna otra información financiera — esa información la maneja
Google en su totalidad, conforme a su propia política de privacidad y términos.

Para determinar si una instalación de la App tiene derecho a las funciones de Cercano Pro, usamos
un servicio de terceros de gestión de suscripciones, **RevenueCat**. RevenueCat recibe únicamente
un identificador de transacción anónimo y específico de la app, generado por Google Play Billing —
nunca tu nombre, el correo de tu cuenta de Google, tus contactos, notas, ni ningún otro contenido
que introduzcas en la App. Puedes revisar la política de privacidad de RevenueCat en
<https://www.revenuecat.com/privacy>, y la de Google en <https://policies.google.com/privacy>.

Como RevenueCat y Google operan infraestructura que puede procesar datos fuera de tu país de
residencia, este dato de transacción acotado y anonimizado puede transferirse internacionalmente
como parte de la validación normal de la suscripción. Ninguna otra categoría de datos descrita en
esta política se transfiere jamás a ningún lado, porque ninguna otra categoría de datos sale de tu
dispositivo.

### 8. Cuánto tiempo conservamos los datos

Como casi todos tus datos viven exclusivamente en tu dispositivo, la conservación depende, en la
práctica, de ti: tus Personas, Interacciones, Notas y Fechas especiales permanecen en la base de
datos cifrada de la App mientras la mantengas instalada, y se eliminan permanentemente cuando la
desinstalas o los borras manualmente desde dentro de la App. Los archivos de respaldo que generas
persisten donde tú hayas elegido guardarlos, durante el tiempo que tú decidas conservarlos — no
tenemos visibilidad ni control alguno sobre los archivos de respaldo una vez que salen de la App.
El identificador de transacción acotado y anonimizado de la Sección 7 lo conservan RevenueCat y
Google conforme a sus propias políticas de retención, no a las nuestras.

### 9. Cómo protegemos los datos que sí manejamos

Aunque nuestra huella de tratamiento es intencionalmente pequeña, la tomamos en serio:

- Todo el contenido generado por el usuario se guarda en una base de datos cifrada con SQLCipher
  en reposo, no en un archivo plano que cualquier app con acceso al almacenamiento pudiera leer.
- La clave de cifrado de la base de datos se genera y protege usando el Android Keystore, de modo
  que la clave en sí nunca se guarda en forma plana en ningún lugar que el propio código de la App
  pudiera exponer accidentalmente.
- Los archivos de respaldo usan cifrado de extremo a extremo ligado a una frase que solo tú tienes;
  no podríamos descifrar un respaldo aunque se nos exigiera, porque nunca recibimos la frase.
- No registramos claves de cifrado, frases de respaldo, ni el contenido de tus datos en ningún
  sistema de diagnóstico, local o remoto.

Ninguna medida de seguridad es perfecta, y no podemos garantizar seguridad absoluta frente a un
atacante suficientemente capaz con acceso físico a un dispositivo desbloqueado y sin cifrar — pero
las decisiones de diseño anteriores reflejan un intento genuino de minimizar el riesgo, no un
trámite de cumplimiento tardío.

### 10. Tus derechos

Como tus datos existen casi por completo en tu propio dispositivo, ya tienes la forma más completa
de control disponible: puedes exportarlos, borrarlos, o llevártelos contigo en cualquier momento,
sin necesidad de pedirnos permiso ni esperar a que procesemos una solicitud. En concreto:

- **Acceso y portabilidad**: exporta tus datos en cualquier momento desde Ajustes → Privacidad, en
  un formato que puedas leer o mover a otro lugar.
- **Rectificación**: edita cualquier Persona, Interacción, Nota o Fecha especial directamente desde
  la App en cualquier momento.
- **Cancelación / supresión**: borra registros individuales desde dentro de la App, o elimina todos
  los datos de una vez desinstalando la App.
- **Oposición / limitación**: como la App no trata tus datos para ningún propósito que tú no hayas
  iniciado directamente (no hay analítica ni perfilamiento al cual oponerte), este derecho, en la
  práctica, ya se respeta automáticamente.

Para el dato acotado de validación de suscripción de la Sección 7, que no controlamos directamente,
puedes ejercer tus derechos ante Google y RevenueCat a través de sus respectivas políticas de
privacidad, o contactarnos y haremos nuestro mejor esfuerzo razonable por ayudarte.

### 11. Privacidad de menores

Cercano no está dirigida a menores de edad, y no recopilamos a sabiendas información de menores,
más allá de lo que un usuario adulto decida voluntaria y deliberadamente introducir sobre un menor
como parte de su propio uso de la App (por ejemplo, el cumpleaños de un hijo, introducido por su
madre o padre). Si consideras que un menor nos ha proporcionado datos personales de alguna otra
forma, contáctanos y lo atenderemos.

### 12. Cambios a esta política

Podemos actualizar esta política de tanto en tanto, para reflejar cambios en la funcionalidad de la
App o en la legislación aplicable. Cuando hagamos un cambio sustancial, actualizaremos la fecha de
"Última actualización" al inicio de esta página, y, cuando sea razonablemente posible, lo
mencionaremos dentro de la App o en su ficha de Google Play. Te recomendamos revisar esta página
periódicamente.

### 13. Contacto

Preguntas, dudas o solicitudes relacionadas con esta política pueden enviarse a:
**swisdomgames@gmail.com**
