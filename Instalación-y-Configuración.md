# Instalación y Configuración

Esta sección te guiará para instalar y configurar Astra Universe Partner en tu entorno local.

***

## Requisitos previos

* Tener instalado Node.js (recomendado: versión 14 o superior).
* Tener instalado npm o yarn.
* (Opcional) Tener instalado Expo CLI para pruebas en dispositivo o emulador.

***

## Pasos de instalación

1. Clona el repositorio

```
git clone https://github.com/JudithRC/AstraUniversePartner.git
cd AstraUniversePartner
```

2. Instala las dependencias
Con npm:
```
npm install
```

Con yarn:

```
yarn
```

3. Ejecuta la aplicación

Para npm:

```
npm start
```

Para Expo CLI:

```
expo start
```

4. Prueba la aplicación

Puedes abrir el proyecto en un emulador Android/iOS, o escanear el código QR con la app Expo Go en tu dispositivo móvil.

***

## Resolución de problemas comunes

* Si tienes problemas con dependencias, ejecuta `npm install` o `yarn` nuevamente.
* Para limpiar la caché de Expo, usa:
```
expo start -c
```
* Asegúrate de tener la última versión de Node.js y Expo CLI

***
## Notas adicionales

* Si se requiere configuración especial (APIs, claves, etc.), agrégala aquí.
* Si usas un backend diferente al de pruebas, revisa la documentación de la API.