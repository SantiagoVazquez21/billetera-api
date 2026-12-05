# Billetera API

API REST de práctica: una billetera virtual (usuarios, cuentas, transferencias y movimientos) hecha con ASP.NET Core, Entity Framework Core y SQL Server. Es un proyecto de estudio para el portfolio.

## Cómo trabajamos

- **Claude escribe el código; el dueño del repo (dev junior) lo revisa.** El objetivo no es solo que funcione: él tiene que poder entender y defender en una entrevista cada línea que entra al repo.
- **Pasos chicos.** Cada cambio tiene que poder revisarse de una sola vez (como guía, 50 a 100 líneas). Si una tarea es más grande, proponé cómo dividirla antes de empezar.
- **Primero el plan, después el código.** Antes de editar, contá en pocas líneas qué archivos vas a tocar y por qué.
- **Explicá cada cambio** al terminar: qué hace, por qué se hizo así y qué alternativa se descartó. Si aparece un concepto nuevo (inyección de dependencias, DbContext, middleware...), explicalo con palabras simples.
- **No toques archivos fuera de la tarea.** Si ves algo para mejorar en otro lado, avisá en el mensaje; no lo cambies.
- **Ante una duda de diseño, preguntá** en vez de decidir solo. Las decisiones importantes se anotan en `DECISIONES.md`.
- **Ignorá por completo `Plan_Proyecto_Billetera.md`:** no lo leas, no lo sigas y no lo uses como referencia. Las tareas las pide el dueño en cada sesión.

## Convenciones de código

- **El código va en inglés:** clases, métodos, variables, endpoints y mensajes de log.
- **Los comentarios van en español** y explican el *por qué*, no repiten lo que ya dice el código.
- La plata siempre es `decimal`, nunca `double` ni `float`.
- Secretos (cadena de conexión, claves JWT) en `dotnet user-secrets` o variables de entorno; nunca en `appsettings.json` ni en el repo.
- Antes de dar una tarea por terminada, que compile (`dotnet build`) y, si hay tests, que pasen (`dotnet test`).

## Git

- Una rama por fase del plan (`fase-0-base`, `fase-1-...`) y un pull request al cerrar cada fase.
- **No commitees ni pushees sin el OK explícito del dueño:** primero revisa el diff.
- Mensajes de commit en español, cortos y en imperativo ("Agregar endpoint de transferencias").
