# Asistente

Un bichito de felpa que vive en tu escritorio de Windows. Lo tocás y se abre un globo de chat: le preguntás lo que quieras y te contesta una IA (Claude, ChatGPT o Gemini, con tu propia clave). También te anota recordatorios y te avisa a la hora, busca en internet, te explica o resume lo que copiaste o un archivo que le soltás encima, y te escucha si le hablás.

Acá están solo los instaladores. El programa se actualiza solo: cuando sale una versión nueva, el bichito te avisa en el globo y la instala con un botón.

## Cómo instalarlo

1. En **[Releases](../../releases/latest)**, bajá `Asistente-…-instalador.exe`.
2. Abrilo. Como el instalador todavía no está firmado, Windows puede mostrar **"Windows protegió su PC"**: tocá **"Más información"** y después **"Ejecutar de todas formas"**.
3. Seguí los pasos. No pide permiso de administrador.
4. La primera vez se abre un recorrido cortito para conocerte y elegir cómo querés tu bichito.

Necesitás Windows 10 u 11.

## Tu clave de IA

En el paso **"IA"** del recorrido elegís con qué piensa y pegás tu clave:

| IA | Dónde sacar la clave |
|---|---|
| Claude | [console.anthropic.com](https://console.anthropic.com), en **API Keys** |
| ChatGPT | [platform.openai.com](https://platform.openai.com/api-keys), en **API keys** |
| Gemini | [aistudio.google.com](https://aistudio.google.com/apikey), en **Get API key** |

Cada respuesta se cobra en tu cuenta de esa IA, por uso (no es una suscripción). "Probar" revisa que la clave ande sin gastar nada.

Después lo podés cambiar cuando quieras: clic derecho en el bichito, **"Configuración…"**.

## Tus datos

- Tu clave queda guardada en el **Administrador de credenciales de Windows**, no en un archivo, y solo sale de tu compu para hablar con esa IA.
- Tus recordatorios y tu configuración quedan en tu compu, en la carpeta `.asistente` de tu usuario.
- La charla no se guarda en disco: se olvida al otro día o con "Empezar de cero".
- Lo que le decís por el micrófono se pasa a texto en tu compu: el audio no se guarda ni se manda a ningún lado.

## Para desinstalarlo

Configuración de Windows → **Aplicaciones** → **Asistente** → **Desinstalar**.
