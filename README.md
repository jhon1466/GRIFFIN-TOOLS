# Griffin GM Tools

> [!IMPORTANT]
> **Este repositorio ya no se actualiza (18/12/2026).** Griffin GM Tools ahora vive dentro del repositorio principal, en la carpeta [`griffin tools`](https://github.com/jhon1466/GRIFFIN/tree/main/griffin%20tools), y se publica junto al servidor en sus [releases](https://github.com/jhon1466/GRIFFIN/releases/latest). Descarga desde ahí el `Griffin-GM-Tools.exe` nuevo: las copias antiguas (1.2.x) no se actualizan solas a la nueva ubicación.
>
> **This repository is no longer updated (2026-12-18).** Griffin GM Tools now lives in the main repository, folder [`griffin tools`](https://github.com/jhon1466/GRIFFIN/tree/main/griffin%20tools), and ships with the server in its [releases](https://github.com/jhon1466/GRIFFIN/releases/latest). Download the new `Griffin-GM-Tools.exe` there: old copies (1.2.x) do not update themselves to the new location.
>
> **本仓库已停止更新（2026-12-18）。** Griffin GM Tools 已并入主仓库的 [`griffin tools`](https://github.com/jhon1466/GRIFFIN/tree/main/griffin%20tools) 文件夹，随服务器在其 [Release](https://github.com/jhon1466/GRIFFIN/releases/latest) 中发布。请从那里下载新的 `Griffin-GM-Tools.exe`：旧版本（1.2.x）不会自动更新到新位置。

Aplicación de escritorio (Windows) para administrar tu servidor privado [GRIFFIN](https://github.com/jhon1466/GRIFFIN) de **Girls' Frontline 2: Exilium**: buscar cuentas, entregar objetos, personajes, armas y skins, poner cantidades a cero y ejecutar comandos del servidor.

> Proyecto sin ánimo de lucro, hecho con fines educativos. No está afiliado a SunBorn. Las imágenes del catálogo proceden de wikis públicas de la comunidad (ver [Créditos](#créditos)).

## Qué hace

- **Entregar objeto**: busca por nombre, ID o código, con icono y nombre oficial en español, inglés o chino.
- **Personajes**: elige una doll, su nivel y, además, **una o varias skins** de ella en una galería con imágenes.
- **Armas**: elige el arma, las copias y las skins de esa arma que quieras desbloquear.
- **Poner cantidades a cero**: limpia objetos o recursos de una cuenta conservando los registros.
- Cuentas (consulta y borrado por UID), consola de comandos del servidor y registro de auditoría en el servidor.

Todo el catálogo (nombres, iconos, retratos de personajes y skins) va **empaquetado en la aplicación**.

## Uso

1. Descarga `Griffin-GM-Tools.exe` de [Releases](../../releases) (no necesita instalación).
2. Arranca el servidor GRIFFIN con `scripts\start-server.ps1`. La primera vez genera el token de la API GM y lo guarda en `GRIFFIN_GM_TOKEN.txt` (en la carpeta del repositorio; no se sube a git). Ábrelo y copia su contenido.
   (Si prefieres tu propio token, de al menos 24 caracteres, pon `GRIFFIN_GM_TOKEN` en el entorno o crea ese archivo antes de arrancar.)
3. Abre la aplicación, deja el servidor en `https://127.0.0.1`, pega el token y pulsa **Conectar**. El token se guarda en el Administrador de credenciales de Windows.

Seguridad: la API del servidor solo acepta HTTPS desde `127.0.0.1`/`::1` con el token, y la aplicación rechaza cualquier otra dirección.

Necesitas un servidor GRIFFIN reciente (con los endpoints `costumes` y `weapon-skins` y el arreglo para conceder personajes y armas con el jugador conectado).

## Compilar

Requisitos: [Node.js](https://nodejs.org) 20+, [Rust](https://rustup.rs) y WebView2 (incluido en Windows 10/11).

```powershell
npm install
npm run tauri:build      # genera src-tauri\target\release\griffin-gm-tools.exe
npm run dev              # solo la interfaz web, en http://127.0.0.1:4321
```

Estructura: `src/` (interfaz Astro + SolidJS + Tailwind), `src/data/gm-catalog.json` y `public/catalog/` (catálogo e imágenes), `src-tauri/` (envoltorio Tauri 2 en Rust: guarda el token en Windows y solo permite las rutas de la API GM).

## Créditos

- Retratos de personajes y skins de doll: [Wiki oficial de GF2](https://gf2-bbs.exiliumgf.com/wiki/category).
- Iconos de objetos y skins de armas: [IOPWiki](https://iopwiki.com/wiki/GFL2).
- Nombres oficiales de las tablas del juego y del paquete de idiomas del servidor.

Licencia MIT (ver `LICENSE`). Girls' Frontline 2: Exilium pertenece a sus propietarios.
