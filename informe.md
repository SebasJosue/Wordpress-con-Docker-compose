
# Informe de Práctica: Despliegue de WordPress y MySQL mediante Docker Compose

## 1. Introducción

En esta práctica dimos un salto importante: pasamos de levantar contenedores uno por uno con comandos sueltos, a orquestarlos todos juntos con Docker Compose. El reto era montar una aplicación real (WordPress) conectada a su base de datos (MySQL) usando un solo archivo de configuración.

La verdad, fue la práctica que más me hizo sentir que estoy usando Docker en un escenario de la vida real, porque WordPress es una aplicación que cualquiera podría publicar en internet y, con este archivo, se levanta en segundos.

## 2. Objetivos

### Objetivo General
Desplegar una aplicación WordPress con su base de datos MySQL usando Docker Compose, garantizando la comunicación entre servicios y la persistencia de los datos.

### Objetivos Específicos
- Crear un archivo `docker-compose.yml` que defina los servicios de WordPress y MySQL.
- Configurar las credenciales y variables de entorno de ambos servicios.
- Definir una red interna para que los contenedores se comuniquen.
- Configurar volúmenes para que la base de datos y los archivos de WordPress no se pierdan.
- Ejecutar los servicios y completar la instalación inicial de WordPress.
- Verificar que los datos persisten al detener y volver a levantar los contenedores.

## 3. Marco Teórico

### 3.1 Docker Compose
Docker Compose es una herramienta que permite definir y ejecutar aplicaciones de varios contenedores a partir de un archivo YAML. Según Docker (s.f.), "dockerizar" una aplicación como WordPress significa empaquetarla junto a sus dependencias (en este caso MySQL) en un solo archivo, de modo que cualquier persona pueda levantar todo el entorno con un único comando `docker-compose up`. Esto elimina el problema clásico de "en mi máquina sí funciona".

### 3.2 WordPress y su base de datos
WordPress es un gestor de contenido (CMS) escrito en PHP que depende de una base de datos MySQL para guardar artículos, usuarios, configuraciones y todo el contenido del sitio. El repositorio de la UNAD (s.f.) explica que el acoplamiento entre la aplicación web y su motor de datos es justamente el caso de uso ideal para Compose, porque ambos servicios deben nacer juntos y comunicarse por una red interna.

### 3.3 Redes y volúmenes en Compose
En Compose, las redes se declaran bajo la clave `networks` y los volúmenes bajo `volumes`. La Universidad de Málaga (s.f.) señala que los volúmenes con nombre (como `db_data`) son gestionados por Docker y sobreviven aunque se borren los contenedores, lo que es crítico para no perder la base de datos. En cambio, los volúmenes anónimos o bind mounts se pierden si no se configuran bien.

### 3.4 Orquestación con múltiples servicios
Sofowoke (2022) demuestra en su artículo cómo WordPress y MySQL se coordinan en entornos más grandes (Docker Swarm), pero el principio es el mismo: un servicio "espera" al otro mediante `depends_on`, y la comunicación se resuelve por nombre de servicio dentro de la red (`db:3306`), sin necesidad de IPs fijas.

## 4. Procedimiento

### Paso 1: Crear la carpeta del proyecto

```powershell
mkdir C:\Users\gurli\wordpress-docker
cd C:\Users\gurli\wordpress-docker
```

![Creación de carpetas](img/creacion_de_carpetas.png)

### Paso 2: Crear el archivo docker-compose.yml

Abrí el Bloc de Notas con `notepad docker-compose.yml` y pegué la siguiente configuración:

```yaml
version: '3.8'

services:
  db:
    image: mysql:8
    container_name: wordpress_db
    restart: always
    environment:
      MYSQL_ROOT_PASSWORD: 1234
      MYSQL_DATABASE: wordpress_db
      MYSQL_USER: wp_user
      MYSQL_PASSWORD: 1234
    volumes:
      - db_data:/var/lib/mysql
    networks:
      - wp_network
    ports:
      - "3307:3306"

  wordpress:
    image: wordpress:latest
    container_name: wordpress_app
    restart: always
    depends_on:
      - db
    environment:
      WORDPRESS_DB_HOST: db:3306
      WORDPRESS_DB_USER: wp_user
      WORDPRESS_DB_PASSWORD: 1234
      WORDPRESS_DB_NAME: wordpress_db
    ports:
      - "8081:80"
    volumes:
      - wp_data:/var/www/html
    networks:
      - wp_network

volumes:
  db_data:
  wp_data:

networks:
  wp_network:
    driver: bridge
```

![Creación del archivo compose](img/creacion_de_composer-yml.png)

### Paso 3: Levantar los contenedores

```powershell
docker-compose up -d
```

Aquí sí me tomé mi tiempo, porque descargó las imágenes de MySQL 8 y WordPress, y tardó casi un minuto.

![Levantamiento de contenedores](img/levantamiento_de_contenedores.png)

### Paso 4: Verificar los contenedores corriendo

```powershell
docker ps
```

Salieron los dos servicios activos: `wordpress_app` en el puerto 8081 y `wordpress_db` en el 3307.

![Verificación de contenedores](img/verificacion_de_contenedores.png)

### Paso 5: Acceder a WordPress desde el navegador

Abrí `http://localhost:8081` y lo primero que me pidió fue elegir el idioma.

![Menú de selección de idioma](img/Menu_de_seleccion_idioma.png)

### Paso 6: Completar el formulario de instalación

Llené los datos con el nombre de mi sitio y mis credenciales de administrador:

| Campo | Valor |
|-------|-------|
| Título del sitio | World of magic un mundo de lectura |
| Usuario | Sebas45678 |
| Contraseña | Sebas12365G |
| Correo | sebas@ejemplo.com |

![Formulario de instalación](img/formulario_instalacion.png)

### Paso 7: Acceder al sitio y al panel

Una vez instalado, el sitio quedó corriendo y pude entrar tanto a la página pública como al panel de administración.

![Sitio corriendo](img/sitio_corriendo.png)

![Acceso al sitio](img/acceso_al_sitio.png)

### Paso 8: Verificar los volúmenes creados

```powershell
docker volume ls
```

Aparecieron `wordpress-docker_db_data` (base de datos) y `wordpress-docker_wp_data` (archivos de WordPress).

![Verificación de volúmenes](img/verificacion_de_volumenes.png)

### Paso 9: Detener los servicios

```powershell
docker-compose down
```

Aquí es donde viene la prueba importante: los contenedores desaparecen, pero los volúmenes NO.

![Detener los servicios](img/detener_los_servicios.png)

### Paso 10: Volver a levantar y confirmar que los datos siguen

```powershell
docker-compose up -d
```

Al entrar de nuevo a `http://localhost:8081`, mi sitio "World of magic un mundo de lectura" seguía intacto, con mi usuario y todo. Esto confirma que la persistencia funcionó gracias a los volúmenes.

![Volver a levantar los contenedores](img/volver_a_levantar_los_contenedores.png)

## 5. Resultados

| Elemento | Estado | Evidencia |
|----------|--------|-----------|
| Archivo docker-compose.yml creado | ✅ | creacion_de_composer-yml.png |
| Contenedores levantados con un solo comando | ✅ | levantamiento_de_contenedores.png |
| Red interna `wp_network` funcionando | ✅ | verificacion_de_contenedores.png |
| WordPress instalado y accesible | ✅ | formulario_instalacion.png |
| Volúmenes de datos creados | ✅ | verificacion_de_volumenes.png |
| Datos persisten tras `down` y `up` | ✅ | volver_a_levantar_los_contenedores.png |

### Análisis

Lo más llamativo para mí fue el contraste entre la Semana 3 y esta. Antes tenía que escribir `docker run` largo y tedioso para cada contenedor y conectarlos a mano a la red. Con Compose, todo eso quedó descrito en un archivo, y con un solo `up` se creó la red, los volúmenes y los dos contenedores ya hablando entre sí.

También confirmé que los volúmenes con nombre (los del bloque `volumes:` al final) son los que protegen la información: aunque borré los contenedores con `down`, al recrearlos WordPress no volvió a pedir la instalación, porque la base de datos seguía viva en el volumen.

## 6. Conclusiones

1. **Docker Compose me ahorró muchísimo tiempo.** Definir la red, los volúmenes y los servicios en un solo archivo es infinitamente más cómodo que lanzar contenedores a mano. Si mañana alguien más quiere mi entorno, solo le paso el `docker-compose.yml`.

2. **La persistencia de datos es real y comprobable.** Al detener y volver a levantar, mi sitio siguió igual. Esto me deja claro que los volúmenes son la pieza que evita desastres en producción.

3. **La comunicación por nombre de servicio es una gran ventaja.** No tuve que saber ninguna IP; con poner `db:3306` en la variable `WORDPRESS_DB_HOST`, WordPress encontró a MySQL dentro de la red.

4. **`depends_on` no es garantía de que la base esté lista.** Al principio WordPress tardó unos segundos en arrancar porque MySQL aún estaba inicializándose. Me quedé con la idea de que para producción conviene un healthcheck, algo que vi en los foros de la semana anterior.

5. **Puedo publicar un sitio real.** Ver mi propio blog "World of magic un mundo de lectura" corriendo en localhost, con todo en contenedores, me hizo entender de verdad para qué sirve Docker en el mundo laboral.

## 7. Bibliografía

Docker. (s.f.). *How to Dockerize WordPress*. Docker Blog. https://www.docker.com/blog/how-to-dockerize-wordpress/

Sofowoke, N. (2022). *Using Docker Swarm & Docker Stack to Deploy WordPress & MySQL*. Medium. https://medium.com/@nifemi.sofowoke/using-docker-swarm-docker-stack-to-deploy-wordpress-mysql-553e747b34b0

Universidad de Málaga. (s.f.). *Diseño e implementación de un clúster de contenedores con Docker Swarm*. RIUMA. https://riuma.uma.es/entities/publication/9ce0f614-b36c-44b8-bbc1-5b670cc6e250

Universidad Nacional Abierta y a Distancia. (s.f.). *Orquestación de contenedores con Docker Compose*. Repositorio Institucional UNAD. https://repository.unad.edu.co/items/ec8674d6-43d3-47aa-b6ef-29402b598ab9




