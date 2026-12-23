# trueq

App móvil para intercambiar productos entre particulares, desarrollada con Flutter y Supabase.

## Funcionalidades

- **Descubrimiento por tarjetas:** productos deslizables, seleccionados según las categorías que más interesan a cada usuario.
- **Chat en tiempo real** con estado de conexión y notificaciones push.
- **Publicación de productos** con imágenes, favoritos y perfiles de otros usuarios.
- **Ubicación** mediante geolocalización y Google Maps.
- **Autenticación** con correo, Google y Facebook, verificación de correo y recuperación de contraseña mediante deep links.
- **Interfaz en español e inglés.**

## Tecnologías

| Área | Herramientas |
| --- | --- |
| App | Flutter, Dart, GetX, Rive |
| Backend | Supabase (Auth, PostgreSQL, Storage, Realtime) |
| Servicios | Google Maps, OneSignal, Google Mobile Ads |

## Estructura

```text
lib/
├── data/       # Autenticación y redirecciones
├── screens/    # Pantallas: onboarding, login, inicio, chats, perfil…
├── utils/      # Constantes, temas, textos y funciones auxiliares
└── main.dart
```

## Puesta en marcha

Requiere Flutter con Dart 3.7 o superior y un proyecto de Supabase propio.

1. Clona el repositorio e instala las dependencias:

   ```bash
   git clone https://github.com/PabloRomanCalero/trueq.git
   cd trueq
   flutter pub get
   ```

2. Crea un archivo `.env` en la raíz:

   ```env
   SUPABASE_URL=
   SUPABASE_ANON_KEY=
   SUPABASE_SERVICE_ROLE_KEY=
   GOOGLE_WEB_CLIENT_ID=
   GOOGLE_IOS_CLIENT_ID=
   ONESIGNAL_APP_ID=
   ONESIGNAL_REST_API_KEY=
   ```

3. Ejecuta la app con `flutter run`.

> El esquema de la base de datos no está incluido en el repositorio.
