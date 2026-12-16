# Laboratorio de simulación de phishing (entorno aislado)

Proyecto final académico — Ingeniería de Software, Universidad Veracruzana.

Simulación controlada de una campaña de phishing dentro de **máquinas virtuales aisladas**, con fines exclusivamente educativos: entender el ataque para diseñar su detección y defensa. Ninguna parte de este laboratorio debe usarse fuera del entorno virtual descrito aquí.

##  Demostración

[![Demostración del laboratorio: VM1-Servidor (izquierda) y VM2-Victima (derecha)](EVIDENCIAS/portada-demo.jpg)](EVIDENCIAS/demo-laboratorio.mp4)

*VM1-Servidor (izquierda) y VM2-Victima (derecha). Haz clic en la imagen para ver el video completo (47 s).*

---

##  Contenido del repositorio

| Carpeta / archivo | Contenido |
|---|---|
| `00-documentacion-general.docx` | Visión general del proyecto |
| `01-documento-diseno/` | Documento de diseño y diagramas (arquitectura, ER, flujo de datos, topología de red) |
| `02-manual-deteccion/` | Manual de detección y defensa |
| `03-reporte-riesgos/` | Reporte de riesgos |
| `04-guia-laboratorio/` | Guía paso a paso para montar y usar el laboratorio |
| `05-material-concienciacion/` | Infografía y presentación de concienciación |
| `EVIDENCIAS/` | Capturas y video del laboratorio en funcionamiento |

---

## Máquinas virtuales

Las dos VMs del laboratorio (**VM1-Servidor** y **VM2-Victima**) están en la sección **Releases** del repositorio, exportadas como un solo archivo `.ova` y divididas en **21 partes** porque GitHub no acepta archivos de más de 2 GiB.

### Requisitos
- **VirtualBox 7.2** o superior
- **7-Zip** (o WinRAR)
- **~85 GB libres** en disco durante el proceso (partes + `.ova` + discos importados). Al terminar puedes borrar las partes y el `.ova`, y quedan ~41 GB.

### Cómo reconstruir e importar

1. Entra a **Releases → v1.0** y descarga **las 21 partes**, de `phishing-lab.ova.7z.001` a `phishing-lab.ova.7z.021`.
2. Ponlas todas **en la misma carpeta**. Si falta una sola, la extracción falla.
3. Clic derecho en `phishing-lab.ova.7z.001` → **7-Zip → Extraer aquí**. 7-Zip une las partes automáticamente y obtienes `phishing-lab.ova.ova`.
4. En VirtualBox: **Archivo → Importar servicio virtualizado** → selecciona el `.ova` → **Importar**.
5. Se importan **VM1-Servidor** y **VM2-Victima**. Configúralas y úsalas según `04-guia-laboratorio/guia_laboratorio.docx`.

> Opcional: antes de extraer, puedes verificar que las partes llegaron bien con clic derecho en el `.001` → **7-Zip → Probar archivo**.

