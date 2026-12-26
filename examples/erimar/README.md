# Perfil ERIMAR para OpenCode

Este perfil utiliza el proveedor Groq que ya viene integrado en este fork y deja OpenAI/Codex disponible como alternativa seleccionable. No agrega dependencias de proveedores ni introduce OpenRouter.

## Activar el perfil

1. Copia `opencode.jsonc` desde esta carpeta a la raíz del proyecto que quieras trabajar, o adapta sus valores a tu configuración existente.
2. Asegura que el proceso local de OpenCode tenga acceso a la credencial Groq mediante `GROQ_API_KEY` o mediante `opencode auth login groq --method key`.
3. Inicia OpenCode en la carpeta del proyecto. El modelo predeterminado será `groq/openai/gpt-oss-120b`.

La credencial nunca debe escribirse en este archivo, en el repositorio, en un commit ni en una captura de pantalla.

## Codex como alternativa

OpenCode puede conectar la cuenta de ChatGPT/Codex a través del proveedor OpenAI:

1. Ejecuta `/connect`.
2. Selecciona **OpenAI** y el método de inicio de sesión con ChatGPT/Codex que aparezca disponible para la cuenta.
3. Ejecuta `/models` y selecciona uno de los modelos OpenAI/Codex que la cuenta muestre.

La selección de `/models` cambia el modelo de la sesión actual; el valor predeterminado del perfil sigue siendo Groq. No se fija un ID de modelo Codex porque la lista disponible depende de la cuenta y del método de autenticación.

## Aprobaciones y límites

El perfil está configurado para que:

- La lectura del proyecto esté permitida, pero se deniegue leer archivos `.env`, claves privadas y archivos de credenciales.
- Toda edición de archivos requiera aprobación del usuario.
- Los comandos de shell requieran aprobación, salvo consultas de solo lectura de Git (`status`, `diff` y `log`).
- Se bloqueen `git push`, comandos de Vercel, despliegues Netlify, publicación npm y comandos AWS.
- El acceso a directorios externos requiera aprobación.

Estas reglas son una barrera local de OpenCode, no una sustitución de la autorización de MAREB. La integración que haga que MAREB autorice cada trabajo remoto/local y registre sus evidencias debe conectarse por separado.

## Límite actual de la clave Groq de Vercel

Una variable `GROQ_API_KEY` configurada en Vercel no se transmite automáticamente al proceso de OpenCode que corre en el PC. Para usar la clave que ya reside en Vercel sin copiarla al PC ni guardarla en este repositorio, ERIMAR todavía necesita implementar un relay autenticado de Red Colmena que valide el nodo emparejado y reenvíe las solicitudes a Groq desde el servidor.

Hasta que ese relay exista, la conexión de Groq local requiere una credencial disponible en el proceso local o guardada por el propio OpenCode. **Este commit no implementa el relay, no empareja un PC y no cambia la producción de ERIMAR Vitrina.**

## Componentes reutilizados

- Proveedor nativo: `packages/ai/src/providers/groq.ts`.
- Modelo elegido: `openai/gpt-oss-120b`.
- OpenAI/Codex: conexión seleccionable mediante `/connect` y modelo disponible mediante `/models`.
