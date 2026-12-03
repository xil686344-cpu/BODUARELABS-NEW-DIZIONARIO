**🇪🇸 Español** | [🇬🇧 English](README.md) | [🇮🇹 Italiano](README.it.md) | [🇫🇷 Français](README.fr.md) | [🇩🇪 Deutsch](README.de.md)

# ★ Dizionario

![Dizionario: snap an object, learn the word](docs/screenshot-dizionario-es.png)

![Dizionario demo: snap, label, quiz, step by step](docs/demo-dizionario-es.gif)

Web app, tu **diccionario visual local**: fotografía objetos, etiquétalos en 5 idiomas, ponte a prueba con fotos, exporta listas imprimibles. Todo queda en tu dispositivo. Funciona en **Mac, PC, iOS y Android**. ★ BoduareLabs ©.

## Funciones

- 📸 Fotografía el objeto + escribe la palabra en italiano, inglés, español, francés, alemán
- 🗂️ 8 categorías (casa, comida, animales, ropa, cuerpo, viaje, trabajo, otros), gráfico por categoría
- 🎯 Quiz con foto y 4 opciones, puntos de sesión + récord
- 🔍 Búsqueda en cada idioma, exportar CSV/TXT, 100% sin conexión, 🌐 5 idiomas

## Inicio rápido

```bash
git clone https://github.com/xil686344-cpu/BoduareLabs-NEW-Dizionario.git
cd BoduareLabs-NEW-Dizionario
```

1. Abre `index.html` (o `python3 server.py`).
2. + Nueva: fotografía un objeto, escribe las 5 palabras, elige categoría, Guarda.
3. Quiz: mira la foto, toca la palabra correcta.

## Privacidad

Todo queda en tu dispositivo (localStorage). La documentación interna está en italiano.

## Monterey en Mac Pro 2013 (Trashcan): CONSEJOS y SOLUCIONES

Escrito para este Mac: **Mac Pro 2013 (MacPro6,1, Trashcan) — Xeon de 6 núcleos, 64 GB RAM, doble AMD FirePro D500 — con macOS Monterey (12.x)**, último macOS oficial para esta máquina. Catalina sigue soportado: abajo notas extra para Monterey.

- **Navegador**: en Monterey usa Chrome o Firefox actualizados (Safari 16 sirve para lo básico; micrófono y dictado mejor en Chrome). Todo corre en local: abre `index.html` o ejecuta `python3 server.py 808X`, luego http://localhost:808X.
- **Micrófono**: concédelo al navegador en Ajustes del Sistema → Privacidad y Seguridad; el dictado usa la voz integrada del navegador.
- **Instalable y sin conexión**: en iPhone/Android Compartir → Añadir a inicio; en Mac/PC funciona como página sin conexión. Sin cuenta, sin nube.
- **SOLUCIÓN puertos**: si el puerto está ocupado cámbialo (`python3 server.py 8085`) o cierra la otra app — el Trashcan Pack usa 8081–8098.

## Licencia

**MIT © 2026 BoduareLabs** — texto completo en [`LICENSE`](LICENSE).









<p align="center">BoduareLabs ©</p>
