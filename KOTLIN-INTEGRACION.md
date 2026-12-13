# Kairo · Núcleo nativo en Kotlin (versión 0.2.0)

## Qué cambió

- **Núcleo Kotlin con tres piezas**
  - `KairoCore`: información del teléfono, estado del núcleo y modo segundo plano.
  - `KairoSave`: guardado en Descargas/Kairo, ahora en Kotlin. Misma llamada que antes, así que la página no cambia.
  - `KairoKeepAliveService`: servicio que evita que Android congele Kairo mientras termina una respuesta.
- **La página ya usa el núcleo.** Mientras Kairo responde, la app avisa "Kairo está trabajando" y se libera 3 segundos después de terminar. Si no hay núcleo (navegador o APK antiguo), todo funciona igual que antes.
- **Ajustes de Kairo › Avanzado** muestra el estado del núcleo (versión, marca, modelo, Android y memoria).
- **Botón atrás corregido.** Se agregó `@capacitor/app`, que faltaba aunque el `index.html` ya lo usaba.
- **Firma sin clave en el repositorio.** La clave se lee de GitHub Secrets (ver más abajo).
- **Guardado más seguro.** Los nombres de archivo se limpian, no se pisan archivos existentes y en Android 9 o anterior se pide el permiso de almacenamiento.

## Archivos y dónde subirlos

| Archivo | Ruta en el repositorio |
|---|---|
| `index.html` | raíz |
| `build-apk.yml` | `.github/workflows/build-apk.yml` |
| `generar-clave.yml` | `.github/workflows/generar-clave.yml` (solo si eliges la opción B de firma) |
| `KOTLIN-INTEGRACION.md` | raíz |

El workflow crea el código Kotlin por sí solo: no hay que subir carpetas de código nativo.

## Firma del APK

Sin clave en Secrets, el APK se compila igual pero con una clave temporal: se instala, pero no encima de una versión anterior. El resumen de la ejecución lo avisa.

**Opción A · conservar tu clave actual** (recomendada si ya tienes Kairo instalado)

Así los APK nuevos se instalan encima de los anteriores y no pierdes tus chats.

1. Abre tu `build-apk.yml` anterior y copia el texto largo que está entre comillas en la línea `echo "…" | base64 -d > ~/.android/debug.keystore`.
2. En el repositorio ve a **Settings › Secrets and variables › Actions › New repository secret** y crea tres secretos:
   - `KAIRO_KEYSTORE_B64`: el texto que copiaste.
   - `KAIRO_KEYSTORE_PASSWORD`: `android`
   - `KAIRO_KEY_ALIAS`: `androiddebugkey`

Esos valores de alias y contraseña los comprobé en tu clave actual. Esa clave estuvo escrita en el repositorio, así que sigue en su historial: con repositorio privado el riesgo es bajo; con uno público, usa la opción B.

**Opción B · clave nueva** (solo repositorio privado)

1. En **Actions** ejecuta "Generar clave de firma de Kairo".
2. Descarga el artefacto `kairo-clave` y abre sus tres archivos de texto.
3. Crea tres secretos con esos contenidos: `KAIRO_KEYSTORE_B64`, `KAIRO_KEYSTORE_PASSWORD` y `KAIRO_KEY_ALIAS`.
4. Borra la ejecución y el artefacto (en la ejecución, menú **⋯ › Delete**).
5. La primera vez tendrás que desinstalar la app anterior. Eso borra los chats guardados en el teléfono.

Si algún secreto no coincide, el build se detiene con un mensaje claro en lugar de fallar al final.

## Cómo probarlo

1. Ejecuta el workflow y descarga `kairo-apk`.
2. Abre Kairo, toca su icono y entra en **Avanzado**: debe decir algo como "Núcleo nativo Kotlin 0.2.0 · tu marca y modelo · Android …". Si dice "no disponible en esta versión", el APK no es el nuevo.
3. Envía un mensaje largo y minimiza la app. Debe aparecer el aviso "Kairo está trabajando", y desaparecer poco después de terminar. En Android 13 o superior pedirá permiso de notificaciones una sola vez; si lo niegas, funciona igual pero sin aviso visible.
4. Descarga un archivo creado por Kairo: queda en **Descargas › Kairo**.

Prueba desde la consola del navegador remoto de Chrome:

```js
const core = window.Capacitor?.Plugins?.KairoCore;
await core.getRuntimeStatus();
await core.getDeviceInfo();
```

## Funciones del núcleo

| Llamada | Qué devuelve o hace |
|---|---|
| `KairoCore.getDeviceInfo()` | `manufacturer`, `model`, `androidVersion`, `sdkInt`, `totalMemMb`, `availMemMb`, `lowRam`, `cpuCores` |
| `KairoCore.getRuntimeStatus()` | `available`, `version`, `keepAlive` |
| `KairoCore.startKeepAlive({title, text})` | Mantiene Kairo vivo con un aviso. Se apaga solo a los 10 minutos como tope de seguridad. |
| `KairoCore.stopKeepAlive()` | Libera el modo segundo plano |
| `KairoSave.save({name, mime, data})` | Guarda en Descargas/Kairo; devuelve `path` y `name` (el nombre real si había uno igual) |

## Qué se probó y qué no

Probado aquí:

- Los dos workflows (YAML válido) ejecutados paso a paso sobre un proyecto Capacitor 6.2.4 real, con y sin clave en Secrets y con contraseña equivocada.
- El código Kotlin, compilado contra Android API 34.
- El `index.html`, arrancado en un navegador simulado, con una respuesta de IA simulada: el servicio se activa al enviar y se libera al terminar.

No se pudo probar:

- La compilación final con Gradle (necesita el SDK de Android).
- El comportamiento en un teléfono real.

Si la primera ejecución en Actions falla, copia las últimas líneas del error y se corrige.

Android puede seguir limitando apps en segundo plano según la marca (Xiaomi, Huawei, Samsung con ahorro de batería agresivo). Si notas cortes, excluye Kairo de la optimización de batería en los ajustes del teléfono.

## Siguientes pasos naturales

- Usar `lowRam` y `totalMemMb` para activar un modo ligero automático en móviles económicos.
- Mover al núcleo otras operaciones nativas (compartir, portapapeles) para depender de menos plugins.
