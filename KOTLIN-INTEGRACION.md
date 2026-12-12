# Kairo: primera integración Kotlin

Esta versión conserva el flujo actual: GitHub Actions genera el proyecto Android con Capacitor y compila el APK. El workflow ahora habilita el compilador Kotlin, crea `KairoCorePlugin.kt` y lo registra en `MainActivity.java`.

## Qué aporta esta primera etapa
- Expone `getDeviceInfo()` para consultar fabricante, modelo y versión de Android.
- Expone `getRuntimeStatus()` para comprobar que el módulo nativo está disponible.
- Mantiene la interfaz HTML y el plugin de guardado existente.

## Cómo generar el APK desde GitHub en el teléfono
1. Subí el contenido de este ZIP a tu repositorio, reemplazando los archivos anteriores (o usá una rama nueva para probar).
2. Abrí la pestaña **Actions** del repositorio.
3. Elegí **Compilar APK de Kairo**.
4. Tocá **Run workflow** y confirmá.
5. Cuando termine, abrí la ejecución y descargá el artefacto `kairo-apk`.

## Cómo probar el puente desde JavaScript
En la consola de depuración o en código de la página, el plugin se expone mediante el puente de Capacitor como `window.Capacitor.Plugins.KairoCore` en esta configuración. Por ejemplo:

```js
const core = window.Capacitor?.Plugins?.KairoCore;
if (core) {
  const info = await core.getDeviceInfo();
  console.log(info);
} else {
  console.log('KairoCore solo está disponible dentro del APK');
}
```

## Seguridad de firma
El workflow original incluye una clave de depuración codificada en el archivo YAML. No uses esa clave para publicar una versión definitiva ni compartas el repositorio como si fuera una clave privada de producción. Para distribución real, configura una clave propia mediante GitHub Secrets.

Esta es una primera integración de prueba, no una migración completa: las operaciones nuevas deben trasladarse a Kotlin de manera gradual y probarse en el dispositivo.
