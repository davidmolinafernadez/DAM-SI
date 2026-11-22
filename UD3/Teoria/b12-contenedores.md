# 3.8 · Contenedores y Docker para DAM

<div class="lesson-banner" markdown>
<div class="lesson-number">3.8</div>
<div markdown>
**De la máquina virtual al entorno de una aplicación**

Comprende la arquitectura, gestiona imágenes y contenedores y distingue aplicación, configuración y datos.
</div>
</div>

![Infografía: Imagen, contenedor y datos](imagenes/b12-contenedores.svg)

## 1. Para qué utilizar contenedores

En DAM, una aplicación puede necesitar una versión de Java, bibliotecas y una base de datos. Instalarlas manualmente en cada equipo facilita que aparezcan diferencias entre desarrollo, pruebas y despliegue. Una imagen permite distribuir un entorno de aplicación definido; el contenedor lo ejecuta con aislamiento de procesos, sistema de archivos y red.

La analogía con los contenedores marítimos ayuda a entender el empaquetado y el transporte, pero tiene límites: una imagen necesita una plataforma compatible. Arquitectura de CPU, kernel, dispositivos y configuración influyen en que funcione. Empaquetar una aplicación no garantiza compatibilidad universal ni elimina la necesidad de probarla.

Docker puede utilizarse en un portátil, un servidor local o la nube. La nube no es un requisito. Ejemplos: probar una base de datos sin instalarla directamente en el equipo, preparar un entorno común para un proyecto o repetir pruebas con distintas versiones de una aplicación.

## 2. Máquina virtual y contenedor

| Aspecto | Máquina virtual | Contenedor Linux |
| --- | --- | --- |
| Qué proporciona | Hardware virtual para un sistema invitado | Entorno aislado para procesos y sus dependencias |
| Kernel | El invitado utiliza su propio kernel | Comparte el kernel Linux del sistema que ejecuta el motor |
| Inicio | Arranca el sistema invitado | Inicia el proceso configurado; suele requerir menos preparación |
| Recursos | Incluye un sistema invitado completo | Puede compartir capas de imágenes y evita un kernel por contenedor |
| Uso en esta unidad | Instalar, arrancar y recuperar Ubuntu o Windows | Ejecutar una aplicación y comprobar sus datos |

En nuestro laboratorio conviven ambas tecnologías: **ordenador físico → VirtualBox → VM Ubuntu con su kernel → Docker Engine → contenedores**. Si el ordenador físico usa Windows, el contenedor de P7 comparte el kernel de Ubuntu, no el de Windows. Docker Desktop puede proporcionar otra arquitectura, pero no es la utilizada en esta práctica.

No establezcas una regla de rendimiento sin medir: aplicación, almacenamiento, red y límites de recursos afectan al resultado. Tampoco confundas aislamiento con protección absoluta: el acceso al motor y las imágenes elegidas importan.

## 3. Cliente, motor y registro

Cuando escribes una orden, intervienen tres elementos:

1. **Cliente:** el programa `docker` interpreta la petición y se comunica con el motor.
2. **Motor o servidor:** Docker Engine administra imágenes, contenedores, redes y volúmenes en la VM Ubuntu. Tener el cliente instalado no demuestra que el motor funcione.
3. **Registro:** almacena y distribuye imágenes. Docker Hub es el registro utilizado en nuestros ejemplos; hay otros registros públicos y privados.

Por ejemplo, `sudo docker pull nginx:stable-alpine` solicita descargar una imagen. `sudo docker run ... nginx:stable-alpine` solicita crear un contenedor; si falta la imagen, con la política predeterminada el motor intenta descargarla primero. Son operaciones distintas.

En [Docker Hub](https://hub.docker.com/_/nginx) comprueba quién publica la imagen, sus etiquetas, arquitecturas y documentación. Un resultado de búsqueda no acredita por sí solo que una imagen sea adecuada. Para P7 no necesitas crear una cuenta ni publicar imágenes.

Consulta la [arquitectura oficial de Docker](https://docs.docker.com/get-started/docker-overview/).

## 4. Imagen, etiqueta, digest y contenedor

Una **imagen** es una plantilla de solo lectura con archivos y valores de configuración. Puede incluir capas compartidas con otras imágenes. Al crear un **contenedor**, se añade una capa de escritura y se configura qué proceso se ejecutará. Una misma imagen permite crear varios contenedores independientes.

Una **etiqueta**, como `stable-alpine`, es una referencia que puede cambiar de contenido. `latest` es una etiqueta convencional: no demuestra que se haya descargado la versión más reciente ni fuerza una actualización de una copia local. El **digest** identifica un contenido concreto del registro. Para reconstruir un entorno registra imagen, digest y configuración, además de sus datos.

El nombre de un contenedor se elige para reconocerlo; su identificador permite distinguir instancias. Recrear un contenedor con el mismo nombre genera otro identificador. Detenerlo y volverlo a iniciar conserva su identificador y, normalmente, su capa de escritura.

### Ciclo de vida y órdenes básicas

| Orden de ejemplo | Qué permite comprobar o hacer |
| --- | --- |
| `sudo docker version` | Consultar versiones del cliente y servidor |
| `sudo docker image ls` | Listar imágenes locales |
| `sudo docker ps` | Ver contenedores en ejecución |
| `sudo docker ps -a` | Incluir también los contenedores detenidos |
| `sudo docker run --name prueba hello-world` | Crear un contenedor y ejecutar su proceso |
| `sudo docker start prueba` | Arrancar de nuevo ese contenedor existente |
| `sudo docker stop ud3-p7-web` | Detener el servidor de P7 sin eliminarlo |
| `sudo docker exec ud3-p7-web uname -r` | Ejecutar otra orden en el contenedor que está en marcha |
| `sudo docker logs ud3-p7-web` | Consultar la salida registrada por su proceso |
| `sudo docker rm prueba` | Eliminar ese contenedor una vez detenido |

`hello-world` termina después de mostrar su mensaje: encontrarlo detenido puede ser el resultado correcto. Un contenedor permanece en ejecución mientras lo haga su proceso principal. `run` crea; `start` reutiliza. Repetir `run` con un nombre ya ocupado produce un conflicto.

En una orden de creación, `--name` da un nombre, `-d` ejecuta en segundo plano, `-it` permite una interacción con terminal y `--rm` solicita eliminar automáticamente el contenedor cuando termina. No uses `--rm` si necesitas observar después el contenedor detenido como evidencia.

## 5. Publicación de puertos

En `-p 127.0.0.1:8081:80`, `127.0.0.1` es la dirección de escucha del sistema que ejecuta Docker, `8081` es su puerto publicado y `80` el puerto del contenedor. En P7, abre `http://127.0.0.1:8081` en Firefox **dentro de Ubuntu**. En el navegador del ordenador físico, esa dirección identifica el propio ordenador físico.

Escribir `EXPOSE 80` en un Dockerfile documenta un puerto, pero no sustituye su publicación. Una imagen descargada tampoco acredita que exista un servidor en marcha o que el navegador pueda alcanzarlo. El acceso desde otros equipos se estudia en UD4/P6.

## 6. Qué datos se conservan

| Ubicación | Al detener y arrancar el mismo contenedor | Al eliminar y recrear el contenedor |
| --- | --- | --- |
| Capa de escritura del contenedor | Habitualmente se conserva | Se pierde con el contenedor eliminado |
| Volumen con nombre | Se conserva | Se conserva si no lo eliminas y vuelves a montarlo |
| Carpeta del sistema que ejecuta Docker, montada mediante bind mount | Sus archivos permanecen fuera del contenedor | Permanecen y pueden montarse de nuevo |

Un volumen lo administra Docker; un **bind mount** utiliza una ruta que tú eliges en el sistema que ejecuta el motor. En P7 ese sistema es la VM Ubuntu. Cambiar un archivo en un montaje puede afectar a los datos externos al contenedor. La imagen, por su parte, no se modifica al editar archivos de una instancia.

`docker cp` copia entre el sistema local y un contenedor, incluso detenido; no establece una sincronización permanente ni sustituye una estrategia de persistencia. Ejemplo para extraer la página de P7 desde la terminal de Ubuntu:

```bash
sudo docker cp ud3-p7-web:/usr/share/nginx/html/index.html ./pagina-recuperada.html
```

Conservar un volumen no equivale a disponer de una copia de seguridad independiente. Si se pierde el disco de la VM, también pueden perderse sus volúmenes. Consulta [volúmenes](https://docs.docker.com/engine/storage/volumes/) y [copia de archivos](https://docs.docker.com/reference/cli/docker/container/cp/).

## 7. Introducción a Dockerfile

Un **Dockerfile** describe cómo construir una imagen. Frente a modificar manualmente una instancia, guardar la receta y sus archivos facilita revisar y repetir la construcción. El digest de la base y las versiones de las dependencias también influyen en la reproducibilidad.

```dockerfile
FROM nginx:stable-alpine
COPY index.html /usr/share/nginx/html/index.html
```

Este ejemplo parte de nginx y añade una página del proyecto. `FROM` selecciona la base y `COPY` incorpora un archivo del contexto de construcción. Otras instrucciones son `RUN`, que ejecuta órdenes durante la construcción, y `CMD`, que define el comando predeterminado de ejecución. Aquí heredamos el arranque de nginx de la imagen base.

Desde la carpeta que contiene `Dockerfile` e `index.html`, `sudo docker build -t ud3-p7-web:v1 .` construye la imagen. El punto es el contexto de construcción; `build` no arranca el servidor. Para ejecutarlo hace falta crear un contenedor.

`docker commit` puede capturar cambios de una instancia, pero no sustituye una receta documentada ni incluye los datos de los volúmenes montados. En el control utilizamos Dockerfile. [Guía oficial](https://docs.docker.com/build/concepts/dockerfile/).

### 7.1. De los archivos a la web

Crea una carpeta de trabajo vacía con `mkdir -p ~/ensayo-dockerfile` y entra en ella con `cd ~/ensayo-dockerfile`. Puedes crear los archivos con `nano index.html` y `nano Dockerfile`: guarda con **Ctrl + O**, confirma con **Intro** y sal con **Ctrl + X**. `index.html` puede contener un título HTML y un párrafo. El nombre `Dockerfile` respeta esa mayúscula y no lleva extensión. Ambos archivos deben estar en el contexto que pasarás a `build`.

En los ejemplos de terminal de P7 también se utiliza `cat > archivo <<'EOF'`: escribe en el archivo las líneas siguientes hasta encontrar una línea que contenga únicamente `EOF`. Ese delimitador no forma parte del contenido del archivo. Puedes usar nano para crear el mismo contenido.

Con los dos archivos preparados, la secuencia de ensayo es:

```bash
sudo docker build -t ensayo-web:v1 .
sudo docker image ls ensayo-web
sudo docker history ensayo-web:v1
sudo docker run -d --name ensayo-web -p 127.0.0.1:8082:80 ensayo-web:v1
```

`-t` asigna la referencia `ensayo-web:v1` a la imagen: `ensayo-web` es su nombre y `v1` su etiqueta. `image ls` permite localizarla y `history` muestra su historial de construcción. Abre `http://127.0.0.1:8082` en Firefox de Ubuntu. La imagen se ha construido, pero solo hay servidor cuando se crea y arranca el contenedor.

Si después modificas `index.html` en Ubuntu, la imagen ya construida y el contenedor existente mantienen su contenido anterior. Para distribuir la modificación debes volver a construir y crear otro contenedor a partir del nuevo resultado. Reiniciar el contenedor anterior no incorpora el archivo local modificado.

En este ensayo no montes el volumen de P7 sobre `/usr/share/nginx/html`: el montaje ocultaría los archivos de ese directorio incorporados a la imagen y verías los del volumen. Al terminar, retira solo el contenedor del ensayo con `sudo docker stop ensayo-web` y `sudo docker rm ensayo-web`. No reutilices un nombre o puerto ocupado sin identificar antes qué recurso lo usa.

Referencia: [contexto de construcción](https://docs.docker.com/build/concepts/context/).

## 8. Introducción a Compose y YAML

**Docker Compose** permite describir servicios, redes y volúmenes en un archivo YAML y gestionarlos conjuntamente. También resulta útil con un solo servicio, porque conserva su configuración. YAML expresa la estructura mediante sangrado: utiliza espacios y respeta los niveles.

```yaml
name: ud3-p7-demo
services:
  web:
    image: nginx:stable-alpine
    ports:
      - "127.0.0.1:8083:80"
    volumes:
      - datos:/usr/share/nginx/html
volumes:
  datos:
    external: true
    name: ud3_p7_webdatos
```

En este ejemplo, `services` contiene el servicio `web`, `image` selecciona su imagen y `ports` configura la publicación. Guarda el contenido como `compose.yaml` en una carpeta propia. Ejecuta las órdenes de Compose desde esa carpeta. Para construir una imagen propia utilizarás `build` con su contexto; aquí usamos una imagen ya preparada.

El ejemplo reutiliza el volumen de P7. La clave `datos` es el nombre lógico dentro del archivo. En el servicio, `datos:/usr/share/nginx/html` indica dónde montarlo. En el bloque superior `volumes`, `external: true` indica que el volumen ya existe y se administra fuera del proyecto; `name: ud3_p7_webdatos` identifica su nombre real en Docker. Comprueba antes su presencia con `sudo docker volume inspect ud3_p7_webdatos`. Si falta, Compose mostrará un error: no estás solicitando que cree un volumen nuevo.

| En `docker run` | En `compose.yaml` |
| --- | --- |
| `nginx:stable-alpine` | `image: nginx:stable-alpine` |
| `-p 127.0.0.1:8083:80` | Lista `ports` del servicio |
| `-v ud3_p7_webdatos:/usr/share/nginx/html` | Montaje `datos:/usr/share/nginx/html` y declaración del volumen externo |
| Nombre asignado con `--name` | Compose genera el nombre del contenedor a partir del proyecto, servicio e instancia; se gestiona por el servicio `web`. |

El `name` superior identifica el proyecto, no el volumen. El `name` dentro de `volumes.datos` identifica el volumen externo. Respeta los espacios del sangrado: el montaje pertenece al servicio y la declaración del volumen está al nivel superior.

| Orden | Resultado |
| --- | --- |
| `sudo docker compose config` | Comprobar y mostrar la configuración interpretada |
| `sudo docker compose up -d` | Crear o actualizar los servicios y arrancarlos en segundo plano |
| `sudo docker compose ps` | Consultar los contenedores del proyecto |
| `sudo docker compose ps -a` | Incluir los contenedores detenidos del proyecto |
| `sudo docker compose ps -q web` | Obtener el identificador del contenedor en ejecución del servicio `web` |
| `sudo docker compose logs` | Consultar sus registros |
| `sudo docker compose stop` | Detener los contenedores conservándolos |
| `sudo docker compose start` | Arrancar los contenedores existentes del proyecto |
| `sudo docker compose down` | Detener y eliminar los contenedores y redes del proyecto por defecto |

El campo superior `version:` está obsoleto; los ejemplos actuales lo omiten. `down` conserva por defecto los volúmenes con nombre; `down -v` solicita eliminar los volúmenes gestionados por el proyecto y los anónimos asociados. Los volúmenes declarados externos no se eliminan con `down`, tampoco al añadir `-v`. En el control utiliza `down` sin opciones de borrado y conserva el volumen de P7.

Para demostrar el ciclo de vida, guarda el resultado de `sudo docker compose ps -q web` después de `up -d`. Ejecuta `stop`, consulta `ps -a`, ejecuta `start` y vuelve a obtener el ID: debe ser el mismo. Después ejecuta `down`, comprueba el volumen con `docker volume inspect`, ejecuta `up -d` y vuelve a obtener el ID: debe ser diferente. Recarga la web y comprueba el archivo para demostrar que los datos permanecen. Un nombre de servicio igual no demuestra que sea el mismo contenedor.

Con varios servicios, `depends_on` puede ordenar el arranque, pero no garantiza por sí solo que una base de datos esté lista. Esa condición necesita una comprobación de salud y la dependencia correspondiente. Tampoco basta con pedir varias instancias de una base de datos para obtener replicación o reparto de carga correcto.

Referencias: [Compose](https://docs.docker.com/compose/gettingstarted/), [campo version](https://docs.docker.com/reference/compose-file/version-and-name/), [orden de arranque](https://docs.docker.com/compose/how-tos/startup-order/) y [down](https://docs.docker.com/reference/cli/docker/compose/down/).

Referencia para el montaje utilizado: [volúmenes y `external` en Compose](https://docs.docker.com/reference/compose-file/volumes/).

## 9. Diagnóstico y preparación del control

Diagnosticar consiste en elegir una comprobación, interpretar su salida y relacionarla con el fallo. Antes de cambiar nada, identifica desde qué sistema abres el navegador y qué contenedor o proyecto estás consultando.

| Situación | Qué comprobar | Cómo interpretar el resultado |
| --- | --- | --- |
| La imagen existe, pero no hay web | `sudo docker ps -a` o `sudo docker compose ps -a` | Una imagen descargada no inicia un servidor. Si el contenedor está detenido, revisa sus registros antes de arrancarlo. |
| El contenedor está en ejecución, pero la dirección no responde | `sudo docker port ud3-p7-web` o `sudo docker compose ps`, y la dirección del navegador | Comprueba el puerto publicado y abre Firefox dentro de Ubuntu. `127.0.0.1` en Windows no identifica a la VM. |
| El contenedor termina al iniciarse | `sudo docker logs ud3-p7-web` o `sudo docker compose logs web` | Los mensajes del proceso ayudan a identificar un fallo de configuración; no basta con repetir `run`. |
| El nombre ya está utilizado | `sudo docker ps -a` | Identifica el contenedor existente. `start` lo reutiliza; `run` intenta crear otro. No borres recursos ajenos. |
| El puerto está ocupado | `sudo docker ps` y `sudo ss -ltnp` | Localiza quién escucha en ese puerto. Usa un puerto libre autorizado y adapta también la dirección del navegador. |
| Compose no acepta el archivo | `sudo docker compose config` desde su carpeta | Revisa la línea señalada, el sangrado y las claves. Validar YAML no demuestra todavía que la web responda. |
| Compose indica que no existe el volumen externo | `sudo docker volume inspect ud3_p7_webdatos` | Verifica el nombre y la VM utilizada. El control requiere el volumen conservado de la parte básica. |
| La web muestra contenido anterior | `sudo docker exec ud3-p7-web cat /usr/share/nginx/html/index.html` o `sudo docker compose exec web cat /usr/share/nginx/html/index.html` | Distingue entre un archivo incorporado a una imagen y otro almacenado en un volumen. Revisa qué URL y qué montaje estás utilizando y recarga el navegador. |

Si la comprobación muestra un puerto diferente del esperado, explica ambos extremos. Por ejemplo, para publicar en `8084` debes cambiar el puerto de Ubuntu en `ports` y visitar `http://127.0.0.1:8084`; el puerto de nginx dentro del contenedor sigue siendo `80`. En Compose aplica la configuración con `sudo docker compose up -d` y comprueba de nuevo `ps`. En un contenedor creado con `docker run`, reiniciarlo no cambia su publicación: habría que recrearlo con la configuración nueva, preservando los datos que necesites.

Para comprobar el archivo incorporado a la imagen de ensayo utiliza `sudo docker exec ensayo-web cat /usr/share/nginx/html/index.html`. Para identificar el contenedor de P7 utiliza `sudo docker inspect ud3-p7-web --format '{{.Id}}'`. Compara resultados reales y guarda los ID como texto; no los deduzcas del nombre del contenedor.

**Antes del control debes poder:** construir y probar una imagen propia; explicar `FROM`, `COPY`, la etiqueta y el contexto; validar y ejecutar `compose.yaml`; reutilizar el volumen externo; diferenciar detener de recrear; demostrar persistencia con ID y contenido; y justificar una comprobación de diagnóstico. Estos contenidos corresponden a los apartados 4–9 de esta teoría y a los ejemplos de P7. El profesor limitará las modificaciones y preguntas del control a lo trabajado previamente.

## Preparación y permisos en el aula

El docente prepara Docker Engine en un clon Ubuntu siguiendo la [instalación oficial](https://docs.docker.com/engine/install/ubuntu/). Distinguimos el motor Docker Engine de la aplicación Docker Desktop y evitamos mezclar paquetes de procedimientos diferentes.

En P7 utilizamos órdenes con `sudo`. Pertenecer al grupo `docker` concede privilegios equivalentes a root sobre el sistema que ejecuta el motor; no lo presentes como acceso ordinario sin privilegios. [Permisos y postinstalación](https://docs.docker.com/engine/install/linux-postinstall/).

Solo se detienen o eliminan los recursos identificados del ejercicio. Las órdenes de limpieza global no son necesarias para completarlo.

## Práctica y comprobaciones · P7

Realiza [P7 · Contenedores: una web y sus datos persistentes](practicas/p7-contenedores.md). La parte obligatoria dura **dos horas** e incluye comprobación del motor, `hello-world`, ciclo de vida, web, comparación del kernel y persistencia. Entrega un único `P7_Apellidos_Nombre.pdf` con capturas explicadas y resultados reales.

El control práctico de Docker constituye una única prueba individual y presencial de **90 minutos**, con dos partes: crear una imagen con Dockerfile y desplegar y comprobar la persistencia con Compose. Sustituye al examen teórico de esta evaluación. Se realizará con el profesor presente, en el día y la franja horaria anunciados en Aules, después de trabajar estos contenidos en clase. Las prácticas habituales se valoran mediante sus entregas y el trabajo observado; el control tiene una rúbrica diferenciada y se documenta como anexo del mismo PDF, sin añadir otra entrega. Consulta las condiciones en P7. Las preguntas de vídeos se comentan en clase. En UD3 se mantienen nueve entregas: A1, A10 y P1–P7.

**Comprueba que puedes explicar:** por qué `hello-world` termina; qué diferencia `run` de `start`; qué sistema aporta el kernel; dónde se guardan los datos; y por qué una web puede fallar aunque la imagen exista.

## Vídeo explicativo · Docker: explicación inicial

<div class="video-frame">
<iframe src="https://www.youtube-nocookie.com/embed/9eTVZwMZJsA" title="Docker: explicación inicial" loading="lazy" allowfullscreen></iframe>
</div>

[Abrir el vídeo](https://www.youtube.com/watch?v=9eTVZwMZJsA) · [Ficha y preguntas de visionado](videos.md)

## Material de referencia docente

Contenido ampliado a partir del manual de aula `UD2Docker.pdf` y la presentación `UP2__2_Virtualitzacio-amb-Docker.pdf` del curso 2025–2026. Se aprovechan su secuencia de conceptos, arquitectura, gestión y ejemplos de construcción, adaptados al laboratorio actual y contrastados con las referencias oficiales enlazadas. Los comandos de las fichas web vigentes sustituyen a los ejemplos antiguos cuando difieren.
