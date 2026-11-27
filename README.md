# Config Server

Lee la rama `main` del repositorio público `tp-config-repo` y entrega la configuración de clientes y productos. Requiere Java 21 y acceso al remoto Git. El Wrapper obtiene Maven y sus dependencias si es la primera ejecución.

```powershell
$env:CONFIG_REPO_URI = Read-Host 'URL del repositorio público de configuración'
./mvnw.cmd spring-boot:run
```

Arrancá este servicio primero. En otra terminal, verificá qué archivos devolvió para cada aplicación.

```powershell
(Invoke-RestMethod http://127.0.0.1:8888/customer-service/default).propertySources
(Invoke-RestMethod http://127.0.0.1:8888/product-service/default).propertySources
```

La primera respuesta debe incluir `customer-service.yml` con el puerto `8081` y la segunda `product-service.yml` con `8082`. Ambas incluyen `application.yml`. Para verificar compilación y empaquetado, ejecutá `./mvnw.cmd clean verify`.

Si aparece solo `application.yml`, verificá que el archivo del servicio se llame exactamente como su `spring.application.name` y esté publicado en la rama `main` del remoto configurado.
