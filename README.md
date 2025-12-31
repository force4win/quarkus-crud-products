# quarkus-k8s-crud-productos

Este proyecto es una aplicación Quarkus que implementa operaciones CRUD (Crear, Leer, Actualizar, Eliminar) para productos, con persistencia usando Hibernate ORM con Panache y una base de datos PostgreSQL. Está configurado para ser desplegado en Kubernetes.

## Inicialización del Proyecto (solo si no lo has creado)

Si aún no has creado el proyecto, puedes usar el siguiente comando de Maven para inicializarlo con las extensiones necesarias:

```bash
mvn io.quarkus.platform:quarkus-maven-plugin:3.30.5:create \
    -DprojectGroupId=com.alvaro \
    -DprojectArtifactId=quarkus-k8s-crud-productos \
    -Dextensions="resteasy-jackson,hibernate-orm-panache,jdbc-postgresql,kubernetes,container-image-jib,smallrye-openapi"
```

**Nota:** He añadido `smallrye-openapi` a la lista de extensiones para asegurar que Swagger UI esté habilitado por defecto si se recrea el proyecto.

## Ejecución en Modo Desarrollo

Para ejecutar la aplicación en modo desarrollo, lo que permite recargas en caliente, usa el siguiente comando:

```bash
./mvnw quarkus:dev
```

Esto iniciará la aplicación y automáticamente detectará los cambios en el código.

## Despliegue en Kubernetes

Los siguientes pasos describen cómo desplegar la aplicación en un clúster de Kubernetes. Asegúrate de tener `kubectl` configurado y apuntando a tu clúster.

1.  **Desplegar la Base de Datos PostgreSQL:**
    Primero, necesitas desplegar una instancia de PostgreSQL en tu clúster de Kubernetes. Este comando crea un Pod de PostgreSQL.

    ```bash
    kubectl run postgres --image=postgres:15 --env="POSTGRES_USER=quarkus" --env="POSTGRES_PASSWORD=quarkus" --env="POSTGRES_DB=quarkus" --port=5432 --labels="app=postgres"
    ```
    **Nota:** Si ya existe un despliegue de `postgres` con el mismo nombre, bórralo primero con `kubectl delete deployment postgres`.

2.  **Exponer el Servicio de Base de Datos (Opcional, pero recomendado si el servicio no se crea automáticamente):**
    Quarkus espera un servicio llamado `postgres-db`. Si `kubectl run` no lo crea automáticamente, puedes crearlo manualmente:
    ```bash
    kubectl expose deployment postgres --port=5432 --target-port=5432 --name=postgres-db
    ```

3.  **Eliminar Despliegues Anteriores de la Aplicación (Opcional):**
    Si ya tienes una versión anterior de la aplicación desplegada, puedes eliminarla con:
    ```bash
    kubectl delete deployment quarkus-k8s-crud-productos
    ```

4.  **Construir y Desplegar la Aplicación:**
    Este comando construirá la aplicación, generará los manifiestos de Kubernetes y los aplicará a tu clúster.
    ```bash
    ./mvnw clean package -Dquarkus.kubernetes.deploy=true -Dquarkus.kubernetes.namespace=default
    ```
    Asegúrate de que Docker esté corriendo ya que este comando también se encarga de construir la imagen del contenedor.

5.  **Verificar los Pods Desplegados:**
    Para asegurarte de que los pods de tu aplicación se han desplegado correctamente, puedes listar los pods:
    ```bash
    kubectl get pods
    ```
    Busca un pod con un nombre similar a `quarkus-k8s-crud-productos-xxxxxxxxx-yyyyy`.

6.  **Acceder a la Aplicación mediante Port-Forwarding:**
    Una vez que el pod esté en ejecución, puedes acceder a la aplicación desde tu máquina local reenviando un puerto. Reemplaza `quarkus-k8s-crud-productos-7cc6bf6678-d7bw7` con el nombre de tu pod real obtenido del paso anterior.
    ```bash
    kubectl port-forward pod/quarkus-k8s-crud-productos-7cc6bf6678-d7bw7 8080:8080
    ```
    Después de ejecutar este comando, podrás acceder a tu aplicación en `http://localhost:8080` y a la interfaz de Swagger UI en `http://localhost:8080/q/swagger-ui`.