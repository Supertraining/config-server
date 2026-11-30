# Config Server

Lee la rama `main` del [repositorio público `tp-config-repo`](https://github.com/Supertraining/tp-config-repo) y entrega la configuración de clientes y productos. Requiere Java 21 y acceso al remoto Git. El Wrapper obtiene Maven y sus dependencias si es la primera ejecución.

```powershell
$env:CONFIG_REPO_URI = 'https://github.com/Supertraining/tp-config-repo.git'
./mvnw.cmd spring-boot:run
```

Arrancá este servicio primero. En otra terminal, verificá qué archivos devolvió para cada aplicación.

```powershell
(Invoke-RestMethod http://127.0.0.1:8888/customer-service/default).propertySources
(Invoke-RestMethod http://127.0.0.1:8888/product-service/default).propertySources
```

La primera respuesta debe incluir `customer-service.yml` con el puerto `8081` y la segunda `product-service.yml` con `8082`. Ambas incluyen `application.yml`. Para verificar compilación y empaquetado, ejecutá `./mvnw.cmd clean verify`.

Si aparece solo `application.yml`, verificá que el archivo del servicio se llame exactamente como su `spring.application.name` y esté publicado en la rama `main` del remoto configurado.

## Demo con los repositorios locales

Si las carpetas están juntas, podés iniciar Config Server desde `config-server` con el repositorio Git local.

```powershell
$env:CONFIG_REPO_URI = [uri]::new((Resolve-Path -LiteralPath '../tp-config-repo').Path).AbsoluteUri
./mvnw.cmd spring-boot:run
```

Para la entrega, configurá la URL HTTPS pública del repositorio.
