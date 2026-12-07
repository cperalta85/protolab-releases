# ProtoLab

Gestor local de prototipos React + Vite para macOS: importa un prototipo o abre un paquete `.protolab`, mira sus flujos en un mapa, preséntalo, recoge feedback con pines y evalúalo con un test de usuarios sintéticos.

Este repositorio solo publica la app. Descárgala desde **[Releases](../../releases/latest)**.

## Instalar

1. Descarga `ProtoLab-<versión>-macOS.zip` del último release, descomprímelo y arrastra **ProtoLab.app** a Aplicaciones.
2. Ábrela con doble clic. Como la app aún no está firmada por Apple, macOS mostrará un aviso de que no puede verificarla: pulsa **OK** (no la muevas a la papelera).
3. Ve a **Ajustes del Sistema › Privacidad y seguridad**, baja hasta la sección **Seguridad** y pulsa **Abrir igualmente** junto a «Se bloqueó el uso de ProtoLab». Confirma con tu contraseña o Touch ID.
4. Listo: desde ahí se abre normalmente. Solo hay que hacerlo la primera vez (y otra vez tras instalar una versión nueva).

Alternativa en la Terminal, si prefieres: `xattr -dr com.apple.quarantine /Applications/ProtoLab.app`

## Requisitos

- macOS 13 o posterior, Apple Silicon o Intel.
- [Node.js](https://nodejs.org) instalado (por ejemplo, con `brew install node`).
- Opcional: `cloudflared` para compartir prototipos con un enlace público.
