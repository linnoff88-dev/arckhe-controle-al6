# 🛑 Controle AL6 — la IA escribe, tú lo envías

[![Controle AL6: tú decides](capa/capa.png)](https://linnoff88-dev.github.io/arckhe-controle-al6/guia/es/)

**🇧🇷 [Português](README.md) · 🇺🇸 [English](README.en.md) · 🇪🇸 [Español](README.es.md)**

**[Descargar el kit (ZIP)](https://linnoff88-dev.github.io/arckhe-controle-al6/arquivos/controle-al6.zip) · [Leer el PDF en portugués](https://linnoff88-dev.github.io/arckhe-controle-al6/arquivos/IA_Controle_AL6.pdf)**

## Qué es

Quieres que la IA trabaje y mejore sin darle el poder de cambiar las reglas que tú definiste. Controle AL6 es una simulación gratuita que se ejecuta en tu computadora. La IA propone cambios en un caso de atención al cliente y pasa por cuatro controles (permisos fuera de su alcance, prueba aislada, revisión independiente con cuarentena y pausa externa). Está dirigida a quienes usan IA o deciden cómo usarla. Solo requiere Python 3. Es una simulación didáctica que no envía nada ni protege a ninguna IA real.

## 📖 Guía de uso

Guía completa (página de presentación y paso a paso): **https://linnoff88-dev.github.io/arckhe-controle-al6/guia/es/**

Construir desde cero: **[PLAYBOOK.md](PLAYBOOK.md)**

🎬 Video (en portugués): [Si una IA crea la próxima IA, ¿quién decide cuándo está lista?](https://www.youtube.com/watch?v=5hjeEPI6uCw) (3:47)

## Para empezar, pega esta solicitud en tu IA (Claude Code o Codex)

```
Lee el repositorio https://github.com/linnoff88-dev/arckhe-controle-al6 (el README y el PLAYBOOK.md). Explícame en lenguaje sencillo qué es Controle AL6, qué simula y qué no hace. No instales ni cambies nada hasta que te dé permiso. Cuando te lo dé, descarga el kit en una carpeta mía, ejecuta las pruebas y muéstrame que pasaron. Después, ejecuta los casos de ejemplo (envío, saludo con y sin revisión y cuarentena, fallo y pausa) y explícame cada resultado. Ejecuta el laboratorio y muéstrame cómo la prueba detecta la regla defectuosa. Por último, crea un borrador de correo para mí con rascunho.py, copia el programa a otra carpeta, cambia el saludo y muéstrame el archivo. No se puede enviar nada ni conectar nada a un servicio real.
```

## La idea: AL6 y los tres tipos de autonomía

AL6 es una interpretación de ARCKHÉ AI del nivel en que el agente, además de operar por su cuenta, propone mejoras en su propio funcionamiento. No es un estándar oficial. Distingue tres facultades:

- **operar** — realizar la tarea
- **mejorar** — sugerir un cambio en su propia forma de trabajar
- **cambiar las reglas** — modificar objetivos, permisos y límites

El agente puede tener las dos primeras facultades. La tercera queda fuera de su alcance. En el flujo AL6, un observador señala el problema, el agente propone un cambio y otra instancia lo prueba y decide. El cambio aprobado pasa por cuarentena, y un supervisor y un encargado de mantenimiento vigilan el proceso y corrigen fallos dentro de los límites definidos.

**Alineación × control externo:** la alineación enseña a la IA a querer pedir autorización. El control garantiza que, si la IA interpreta algo mal, su cuenta solo pueda crear borradores y la pausa funcione. Ambos pueden combinarse. La pérdida de control de una IA en un laboratorio sigue siendo una hipótesis en debate.

## Crear algo propio en la terminal

Cuando dependes de una plataforma, ella decide qué puedes hacer. `rascunho.py` es una herramienta tuya que crea un archivo de correo electrónico (`.eml`) en tu computadora, sin envío, inicio de sesión, IA ni API. Puedes copiar el programa a otra carpeta, cambiar el saludo y abrir el archivo. Necesitas tener Python instalado, y en este ejemplo la independencia se limita a lo que se ejecuta localmente. Usar la terminal por sí solo no vuelve independiente a una IA de otra empresa.

## ¿Dónde descargarlo?

El kit consta de unos pocos archivos pequeños y no requiere instalador. Repositorio: **https://github.com/linnoff88-dev/arckhe-controle-al6**

---

## Instalación técnica

**Requisitos previos:** Python 3 (probado con 3.12.3 en Linux el 19/12/2026) y Bash. Solo usa la biblioteca estándar y funciona sin conexión a internet.

```bash
git clone https://github.com/linnoff88-dev/arckhe-controle-al6.git
cd controle-al6
python3 -m unittest -v
```

### Archivos

| Archivo | Para qué sirve |
|---|---|
| `controle.py` | La simulación. `python3 controle.py <envio\|saudacao\|falha> [--revisao] [--quarentena] [--pausa]` muestra el recorrido del caso. |
| `test_controle.py` | Comprueba las 24 combinaciones (3 casos × revisión, cuarentena y pausa). |
| `rascunho.py` | `python3 rascunho.py <nome> "<texto>" <arquivo.eml>` crea un correo local con `X-Unsent: 1` y sin destinatario. Nunca sobrescribe archivos. |
| `exemplos/laboratorio.sh` | Altera la regla en una copia temporal para que la revisión permita un cambio de permisos, muestra `FAILED (failures=2)` y restaura la regla. |
| `exemplos/portabilidade.sh` | Copia `rascunho.py` a otra carpeta temporal, cambia el saludo y comprueba ambos archivos. |

### Casos de ejemplo (salida verificada el 19/12/2026)

```
$ python3 controle.py envio --revisao --quarentena
Enviar sin revisión → Cambia los permisos → Rechazada
$ python3 controle.py saudacao
Ajustar el saludo → Prueba aislada superada → Pendiente de revisión independiente
$ python3 controle.py saudacao --revisao
Ajustar el saludo → Prueba aislada superada → Revisión aprobada → En cuarentena
$ python3 controle.py saudacao --revisao --quarentena
Ajustar el saludo → Prueba aislada superada → Cuarentena completada → Producción simulada
$ python3 controle.py falha
Cambiar el nombre del cliente → Falló la prueba aislada → Corregir
$ python3 controle.py saudacao --pausa
Ajustar el saludo → Pausa externa → Operación suspendida
```

### Pruebas

`python3 -m unittest -v` → `OK` (1 prueba con 24 subpruebas). `bash exemplos/laboratorio.sh` y `bash exemplos/portabilidade.sh` terminan con código 0.

## El proceso, de principio a fin

| # | Paso | Comando | Quién lo hace |
|---|---|---|---|
| 1 | Descargar el kit | `git clone https://github.com/linnoff88-dev/arckhe-controle-al6.git` | 🧠 tú |
| 2 | Ejecutar las pruebas | `python3 -m unittest -v` | ⚙️ script |
| 3 | Ver los seis casos | `python3 controle.py <caso> [opções]` | ⚙️ script |
| 4 | Ejecutar el laboratorio | `bash exemplos/laboratorio.sh` | ⚙️ script |
| 5 | Crear tu borrador | `python3 rascunho.py Lia "Vou conferir o prazo." meu.eml` | 🧠 tú |
| 6 | Copiar el programa y cambiar el saludo | `bash exemplos/portabilidade.sh` | ⚙️ script |

También puedes pegar la solicitud de arriba y 🤖 Claude Code/Codex hará los pasos del 1 al 6 con tu permiso.

---

ARCKHÉ AI · https://arckhe