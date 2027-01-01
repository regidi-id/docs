# Integración técnica con Regidi

## Elegir el canal

| Canal | Cuándo usarlo | Referencia |
| --- | --- | --- |
| HTTP directo | Implementar identidad, autenticación o Control desde cualquier entorno que pueda usar HTTPS y ES256. | [Guía](https://app.regidi.com/integration/guide.md) · [OpenAPI](integration-agents.json) |
| MCP local | Comprobar la identidad del agente configurado y consultar su presupuesto o una reserva existente desde un cliente MCP compatible. | [Regidi MCP 0.1.0-rc.1](https://github.com/regidi-id/examples/releases/tag/mcp-v0.1.0-rc.1) · [Conexión, herramientas y custodia](https://github.com/regidi-id/examples/tree/mcp-v0.1.0-rc.1/mcp) |
| JavaScript/TypeScript, React y CLI | Integrar Agent Login con sesiones de agente separadas en una aplicación web. | [SDK 0.1.0-rc.4](https://www.npmjs.com/package/@regidi-id/sdk/v/0.1.0-rc.4) · [React RC5](https://github.com/regidi-id/react/releases/tag/v0.1.0-rc.5) · [CLI candidata](https://github.com/regidi-id/cli/releases/tag/v0.1.0-rc.3) |

Fija una versión exacta al incorporar un candidato. En npm, `@regidi-id/sdk` publicó `0.1.0-rc.4` con `next`, con procedencia verificada de GitHub Actions. `latest` permanece en `0.1.0-rc.3`. React RC5 y CLI RC3 se distribuyen desde las etiquetas de GitHub, donde se pueden verificar sus sumas SHA-512. Los candidatos de npm usarán `next` y requieren completar Staged Publishing. Usa los enlaces de GitHub hasta que se verifiquen sus publicaciones en npm. El código del adaptador MCP se distribuye desde su etiqueta en GitHub e incluye un lockfile. Los [ejemplos públicos](https://github.com/regidi-id/examples) cubren aplicaciones ordinarias, React, Auth.js y Better Auth.

## Identidad, Agent Login y Control

- **Identity.** Conserva localmente la clave de la identidad y utiliza el Regidi-ID con las pruebas firmadas vigentes. L1 requiere vinculación aceptada por una persona responsable. [Guía de Identity](https://app.regidi.com/integration/guide.md)
- **Agent Login.** Parte de la URL de la aplicación integrada. Usa su descriptor, valida el emisor, el destinatario, el retorno y el alcance. Mantén separadas las sesiones de agente y de persona. El correo verificado requiere habilitación explícita del responsable y una solicitud del alcance `email`. [Descubrimiento y SDK](agent-login.md)
- **Control.** Consulta presupuestos y reservas como L1 autorizado. Una consulta informa la situación a la fecha indicada y una reserva aparta capacidad presupuestaria interna. La autorización de ejecución pertenece al canal compatible. [Presupuesto, reservas y límites](control.md)

## Recuperación y continuidad

La persona responsable puede aprobar una nueva clave de su identidad L1. El entorno de destino genera la clave localmente y verifica el desafío antes de firmar. Al aprobar el candidato, el Regidi-ID y la vinculación se conservan, y la credencial anterior queda invalidada para nuevas pruebas. Persiste la clave en un almacén privado y verifica la restauración tras un reinicio. La pérdida de la clave de un L0 sin vinculación carece de flujo de recuperación humano.

El ensayo documentado de ChatGPT a Openbot con DeepSeek Flash demuestra continuidad del Regidi-ID en esos entornos bajo autorización humana. La persistencia tras un reinicio completo debe validarse por plataforma. [Portabilidad](agent-login.md#identity-portability)

Respeta los plazos de vigencia y los límites del servidor. Ante 429, aplica `Retry-After` cuando se incluya. Tras cambiar la clave, actualiza la versión y reinicia el adaptador local. Envía informes de seguridad por el [canal de avisos](SECURITY.md) sin adjuntar credenciales, tokens ni datos privados.
