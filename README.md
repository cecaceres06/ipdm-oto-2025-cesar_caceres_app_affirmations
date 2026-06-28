# ipdm-oto-2025-cesar_caceres_app_affirmations

**Alumno:** Cesar Caceres  
**App:** Affirmations  
**Curso:** Android Basics with Compose - Unit 3, Pathway 2: Build a scrollable list

## Ejercicios realizados

1. **Cómo agregar una lista desplazable**
   - Se creó el modelo `Affirmation`.
   - Se creó `Datasource` con una lista de afirmaciones.
   - Se implementó `AffirmationCard` para mostrar imagen y texto.
   - Se implementó `LazyColumn` para la lista desplazable.

2. **Cómo cambiar el ícono de la app**
   - Se agregaron recursos para el ícono de la aplicación.
   - Se configuró `android:icon` y `android:roundIcon` en `AndroidManifest.xml`.
   - Se agregaron íconos adaptables en `mipmap-anydpi-v26` y versiones PNG para compatibilidad.

## Archivos principales

- `app/src/main/java/com/example/affirmations/MainActivity.kt`
- `app/src/main/java/com/example/affirmations/model/Affirmation.kt`
- `app/src/main/java/com/example/affirmations/data/Datasource.kt`
- `app/src/main/java/com/example/affirmations/ui/AffirmationsApp.kt`
- `app/src/main/res/values/strings.xml`
- `app/src/main/res/mipmap-anydpi-v26/ic_launcher.xml`
- `app/src/main/res/mipmap-anydpi-v26/ic_launcher_round.xml`

## Cómo abrir el proyecto

1. Abrir Android Studio.
2. Seleccionar **Open**.
3. Elegir la carpeta `ipdm-oto-2025-cesar_caceres_app_affirmations`.
4. Esperar la sincronización de Gradle.
5. Ejecutar la app en un emulador o dispositivo Android.

## Cómo subir a GitHub

Crear un repositorio vacío con este nombre:

```text
ipdm-oto-2025-cesar_caceres_app_affirmations
```

Luego ejecutar estos comandos desde la carpeta del proyecto:

```bash
git init
git add .
git commit -m "Implementa app Affirmations con lista desplazable e icono personalizado"
git branch -M main
git remote add origin https://github.com/TU_USUARIO/ipdm-oto-2025-cesar_caceres_app_affirmations.git
git push -u origin main
```
