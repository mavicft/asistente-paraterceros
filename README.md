<img src="logo.png" alt="" width="96" align="right">

# Asistente

Bichi, un bichito de felpa que vive en tu escritorio de Windows. Lo tocás y se abre un globo de chat: le preguntás lo que quieras y te contesta una IA (Claude, ChatGPT, Gemini o Copilot, con tu cuenta). También te anota recordatorios y te avisa a la hora, busca en internet, te explica o resume lo que copiaste o un archivo que le soltás encima, y te escucha si le hablás.

Acá están solo los instaladores. El programa se actualiza solo: cuando sale una versión nueva, el bichito te avisa en el globo y la instala con un botón.

## Cómo instalarlo

1. En **[Releases](../../releases/latest)**, bajá `Asistente-…-instalador.exe`.
2. Abrilo. Como el instalador todavía no está firmado, Windows puede mostrar **"Windows protegió su PC"**: tocá **"Más información"** y después **"Ejecutar de todas formas"**.
3. Seguí los pasos. No pide permiso de administrador.
4. La primera vez se abre un recorrido cortito para conocerte y elegir cómo querés tu bichito.

Necesitás Windows 10 u 11.

## Con qué IA piensa

Es un proyecto personal: piensa con las cuentas de quien lo usa, sin claves de API. En el paso **"IA"** del recorrido elegís una y tocás **"Vincular"**: se abre una ventanita y entrás con tu cuenta en el navegador.

| IA | Qué necesita |
|---|---|
| Claude | Tu plan de Claude y la app de escritorio de Claude (con la pestaña Code abierta una vez) |
| ChatGPT | Tu cuenta de ChatGPT; el bichito instala Codex, el programa de OpenAI (y Node.js, si tu compu no lo tiene) |
| Gemini | Tu cuenta de Google; el bichito instala Gemini CLI, el programa de Google (y Node.js, si tu compu no lo tiene) |
| Copilot | La licencia de Microsoft 365 Copilot del trabajo, y que sistemas apruebe la app |

Ojo: con una cuenta gratis de Google, Google puede usar lo que le mandás para mejorar sus productos. No le pases datos del trabajo ni nada privado.

Después lo podés cambiar cuando quieras: clic derecho en el bichito, **"Configuración…"**.

## Tus datos

- La sesión de cada cuenta queda en tu compu, en una carpeta propia del bichito, y no tiene acceso a tus archivos ni puede ejecutar nada.
- Tus recordatorios y tu configuración quedan en tu compu, en la carpeta `.asistente` de tu usuario.
- La charla no se guarda en disco: se olvida al otro día o con "Empezar de cero".
- Lo que le decís por el micrófono se pasa a texto en tu compu: el audio no se guarda ni se manda a ningún lado.
- Si te contesta hablando con una voz «por internet» (Valentina o Mateo), lo que lee viaja a Microsoft para convertirse en voz. Con las «natural» o las de Windows no sale de tu compu.

## Para desinstalarlo

Configuración de Windows → **Aplicaciones** → **Asistente** → **Desinstalar**.

## Derechos

Copyright (c) 2026 mavicft. **Todos los derechos reservados.** Podés instalarlo y usarlo en tu compu; no está permitido copiarlo, modificarlo, descompilarlo, redistribuirlo ni usar sus personajes o su diseño en otros productos. Las condiciones completas están en [LICENCIA](LICENCIA.md) y el instalador te las muestra antes de instalar.
