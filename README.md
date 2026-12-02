# IELTS Trainer (Android)

Entrenador IELTS (Academic y General Training): Listening (4 partes), Reading (TRUE/FALSE/NOT GIVEN, encabezados, completar resúmenes, emparejar), Writing (Task 1 con gráficas o cartas, Task 2) y Speaking (partes 1, 2 con tarjeta y 3), con plan diario con metas, vocabulario con repetición espaciada y simulacros con banda 0–9.

## Descargar el APK
Cada cambio en `main` compila el APK automáticamente con GitHub Actions y lo publica en **Releases**:
https://github.com/jheosoriogal/IELTS-training/releases/latest

## Funciones en el teléfono
- Audio de Listening y Speaking con la voz en inglés británico del teléfono.
- Dictado por voz con el reconocimiento de Android (pide permiso de micrófono la primera vez).
- Recordatorio diario (Plan de hoy › Ajustes).
- Corrección con IA opcional por criterios IELTS: pega tu clave de API de Anthropic en Plan de hoy › Ajustes. La clave se guarda solo en el teléfono.
- El progreso se guarda en el teléfono; usa Inicio › Datos y respaldo para copiarlo o pasarlo a otro dispositivo.

## Estructura
- `www/index.html`: la app web (la misma del entrenador en Claude).
- `android/`: proyecto Android generado con Capacitor 8. Firma con una clave de depuración fija (`android/app/debug.keystore`) para que cada versión se instale encima de la anterior.
- `.github/workflows/android.yml`: compilación del APK.

Si el teléfono no tiene voz en inglés: Ajustes › Sistema › Idiomas › Salida de texto a voz › instalar datos de voz en inglés (Reino Unido).
