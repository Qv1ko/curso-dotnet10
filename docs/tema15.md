# Tema 15 - CI/CD y Automatización

## Índice

- [Manual: Pipeline profesional, despliegues Blue-Green y Canary](#manual-pipeline-profesional-despliegues-blue-green-y-canary)
- [15.1 Integración Continua (CI)](#151-integración-continua-ci)
- [15.2 Docker Delivery en CI](#152-docker-delivery-en-ci)
- [15.3 CD a Staging y Smoke Tests](#153-cd-a-staging-y-smoke-tests)
- [Anexo: Despliegue en Azure (AKS)](#anexo-despliegue-en-azure-aks)
- [15.4 Revisión de la plataforma y siguientes pasos](#154-revisión-de-la-plataforma-y-siguientes-pasos)

---

## Manual: Pipeline profesional, despliegues Blue-Green y Canary

### 1. Fundamentos del pipeline profesional en soluciones .NET 10

#### 1.1. Anatomía de un pipeline de CI/CD

En el desarrollo de arquitecturas modernas y distribuidas con .NET 10, la forma en que el código viaja desde el ordenador del desarrollador hasta el entorno de producción es tan crítica como el código mismo. Un pipeline de Integración Continua (CI) y Entrega Continua (CD) no es simplemente un script que copia archivos de un servidor a otro; es un sistema automatizado, repetible y auditable que protege la calidad, la seguridad y la estabilidad del software.

La **Integración Continua (CI)** se centra en la fusión frecuente de código en un repositorio central. Su objetivo principal es detectar errores lo antes posible. Cada vez que un desarrollador envía código, el pipeline de CI se activa automáticamente para compilar la solución, ejecutar pruebas unitarias y de integración, y analizar la calidad del código. Si alguna de estas validaciones falla, el pipeline se detiene, impidiendo que el código defectuoso avance.

La **Entrega Continua (CD)**, por su parte, toma el relevo una vez que la fase de CI ha finalizado con éxito. Su propósito es empaquetar la aplicación validada en un artefacto inmutable (como una imagen de contenedor) y desplegarla de manera automatizada a través de varios entornos (Desarrollo, QA, Preproducción y Producción). La intervención humana se reduce a aprobaciones en los entornos críticos, mientras que la ejecución técnica queda en manos de la herramienta de automatización.

#### 1.2. Fases críticas: desde el código fuente hasta producción

Un pipeline profesional para una solución .NET 10 debe estructurarse en fases secuenciales y dependientes. Si una fase falla, las siguientes no deben ejecutarse.

1. **Adquisición del código:** el servidor de CI descarga la versión del código fuente que ha disparado la ejecución desde el sistema de control de versiones (por ejemplo, Git).
2. **Restauración de dependencias:** se descargan los paquetes NuGet necesarios y se comprueba si tienen vulnerabilidades conocidas. En entornos profesionales, suele hacerse contra un feed de artefactos privado para garantizar la seguridad y disponibilidad de las dependencias.
3. **Compilación (build):** el código fuente se transforma en ensamblados con la configuración de producción (`Release`).
4. **Pruebas (testing):** ejecución de la suite de pruebas automatizadas, con pruebas unitarias (aisladas) y de integración (que verifican la interacción entre componentes).
5. **Análisis de calidad y seguridad:** herramientas de análisis estático revisan el código en busca de vulnerabilidades, _code smells_ y violaciones de estándares de codificación.
6. **Generación de artefactos:** creación de un paquete inmutable. En arquitecturas de microservicios, esto se traduce en la construcción de una imagen de contenedor.
7. **Despliegue controlado:** el artefacto se distribuye a los entornos de ejecución con estrategias que minimizan el riesgo de impacto en los usuarios finales.
8. **Validación post-despliegue (feedback):** monitorización activa de la aplicación en el nuevo entorno para confirmar que el despliegue ha sido exitoso o, en su defecto, iniciar una reversión (rollback).

#### 1.3. Estructura de un workflow de GitHub Actions

Los ejemplos usan GitHub Actions, la plataforma de práctica del curso. Azure Pipelines y GitLab CI siguen las mismas ideas, pero con otra sintaxis. Un workflow es un fichero YAML en `.github/workflows/` con estos elementos:

| Elemento           | Función                                                                                                                                                                 |
| ------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `on`               | Eventos que lo disparan: `push`, `pull_request`, `workflow_dispatch` (lanzamiento manual)...                                                                            |
| `permissions`      | Permisos del token `GITHUB_TOKEN`. Se declaran los mínimos (`contents: read`) y se amplían solo donde hace falta (`id-token: write` para el inicio de sesión federado). |
| `jobs`             | Trabajos. Cada uno se ejecuta en una máquina limpia (`runs-on`) y, por defecto, en paralelo con los demás.                                                              |
| `needs`            | Hace que un job espere a otros y solo se ejecute si terminaron bien. Permite leer sus salidas con `needs.<job>.outputs.<nombre>`.                                       |
| `if`               | Condición para ejecutar un job o un paso, por ejemplo `github.event_name == 'push' && github.ref == 'refs/heads/main'`.                                                 |
| `environment`      | Entorno de despliegue de GitHub. Puede exigir la aprobación de revisores antes de que el job arranque y guarda sus propios secretos.                                    |
| `steps`            | Pasos del job: `uses` ejecuta una acción publicada y `run`, comandos de shell. Un paso con `id` puede exponer salidas (`steps.<id>.outputs.<nombre>`).                  |
| `secrets` / `vars` | Secretos y variables del repositorio o del entorno: `${{ secrets.NOMBRE }}`, `${{ vars.NOMBRE }}`.                                                                      |

Un workflow de lanzamiento manual puede pedir parámetros, que se leen con `${{ inputs.<nombre> }}`:

```yaml
on:
  workflow_dispatch:
    inputs:
      version:
        description: "Versión de la imagen que se despliega"
        required: true
        type: string

jobs:
  deploy:
    runs-on: ubuntu-latest
    env:
      VERSION: ${{ inputs.version }} # el parámetro pasa al script como variable de entorno
    steps:
      - run: echo "Desplegando $VERSION"
```

Los parámetros y otros valores que puede controlar un usuario se pasan a los scripts mediante `env`, en lugar de escribir `${{ ... }}` directamente dentro de `run`: la expresión se sustituye como texto antes de ejecutar el script, y un valor malicioso podría inyectar comandos.

Los jobs pueden ejecutarse en máquinas de GitHub (`runs-on: ubuntu-latest`) o en runners autoalojados de la empresa (`runs-on: [self-hosted, linux]`), que tienen acceso a la red interna y las herramientas que se les hayan instalado.

Las acciones se referencian como `propietario/repositorio@referencia`. La referencia puede ser una etiqueta de versión (`actions/checkout@v7`) o el SHA completo de un commit, como se explica en el apartado 2.3.

### 2. Construcción y validación: compilación, pruebas y análisis

#### 2.1. Estrategias de compilación optimizada para .NET 10

La compilación en un pipeline profesional debe ser rápida, reproducible y estar optimizada para producción. A diferencia de la compilación local, en CI debe garantizarse que no existan dependencias ocultas del entorno local.

Para lograrlo, se ejecutan los comandos de la CLI de .NET de forma explícita y separada. Un simple `dotnet build` restaura los paquetes de forma implícita, lo que dificulta saber el origen de un fallo (¿falló la descarga de un paquete o la compilación?). La estrategia correcta consiste en separar la restauración de la compilación:

1. **Restauración explícita:** `dotnet restore --locked-mode`. La restauración usa exactamente las versiones registradas en los ficheros `packages.lock.json` y falla si el grafo de dependencias ya no coincide con ellos, en lugar de resolver versiones nuevas sin que nadie las haya revisado. Los ficheros de bloqueo no existen por defecto: se generan activando `<RestorePackagesWithLockFile>true</RestorePackagesWithLockFile>` (normalmente en un `Directory.Build.props` común), ejecutando una restauración en local y añadiéndolos al repositorio.
2. **Compilación estricta:** `dotnet build --configuration Release --no-restore -p:TreatWarningsAsErrors=true`.
   - `--configuration Release`: compila con optimizaciones. Los símbolos de depuración se siguen generando (ficheros `.pdb` portables), lo que permite obtener trazas de pila con número de línea en producción.
   - `--no-restore`: usa la restauración del paso anterior en lugar de repetirla.
   - `-p:TreatWarningsAsErrors=true`: convierte las advertencias del compilador y de los analizadores en errores, de modo que una advertencia (como una posible referencia nula) detiene la integración. Es la misma propiedad que puede fijarse en el `.csproj` o en `Directory.Build.props` para que local y pipeline coincidan.

Desde .NET 10, `dotnet new sln` crea las soluciones en formato `.slnx` (XML), más legible y con menos conflictos de fusión que el `.sln` clásico. `dotnet restore`, `build` y `test` aceptan ambos formatos, así que los ejemplos usan `MiSolucion.slnx`.

#### 2.2. Ejecución de pruebas automatizadas y cobertura

Las pruebas automatizadas son la red de seguridad del pipeline. Sin ellas, la Entrega Continua es simplemente la automatización del despliegue de errores a producción. La ejecución en el pipeline debe ser explícita:

```bash
dotnet test --configuration Release --no-build --logger trx --collect:"XPlat Code Coverage"
```

- `--no-build`: evita recompilar, de modo que las pruebas se ejecutan sobre los binarios del paso anterior. Por eso exige que se hayan compilado también los proyectos de prueba (la solución completa) y con la misma configuración.
- `--logger trx`: genera resultados en formato TRX, que las plataformas de CI/CD pueden mostrar o guardar como artefacto.
- `--collect:"XPlat Code Coverage"`: usa el recolector de Coverlet (paquete `coverlet.collector`, incluido en las plantillas de proyectos de prueba) para medir qué parte del código se ha ejecutado. Genera un `coverage.cobertura.xml` por proyecto de prueba en el directorio de resultados.

Estas opciones corresponden al motor clásico (VSTest), que sigue siendo el predeterminado de `dotnet test`. .NET 10 permite usar el nuevo motor Microsoft.Testing.Platform declarándolo en `global.json`; en ese caso las opciones de registro y cobertura cambian y deben consultarse en su documentación.

Un pipeline profesional suele fijar un umbral mínimo de cobertura acordado por el equipo (por ejemplo, un 80 % de líneas). Si la cobertura cae por debajo, el pipeline falla. El recolector no aplica umbrales por sí mismo: se comprueba en un paso posterior que lea el informe Cobertura (apartado 2.4).

#### 2.3. Análisis estático, auditoría de dependencias y cadena de suministro

**Análisis estático (SAST).** Consiste en inspeccionar el código fuente sin ejecutarlo para encontrar vulnerabilidades (inyecciones SQL, exposición de datos sensibles) y problemas de mantenibilidad. En .NET 10 se apoya en los analizadores de Roslyn incluidos en el SDK, configurados con un `.editorconfig` en la raíz y con propiedades como `<AnalysisLevel>` o `<EnforceCodeStyleInBuild>`. Como se ejecutan durante la compilación, sus advertencias detienen el pipeline gracias a `TreatWarningsAsErrors`. Plataformas como SonarQube añaden un servidor central con _Quality Gates_: el escáner envuelve la compilación con comandos de inicio y fin, y si el código no supera la puerta, el pipeline se detiene.

**Auditoría de dependencias (NuGet Audit).** `dotnet restore` compara los paquetes con la base de vulnerabilidades conocidas (GitHub Advisory Database, a través de nuget.org) y emite advertencias según la gravedad: NU1901 (baja), NU1902 (moderada), NU1903 (alta) y NU1904 (crítica). En proyectos `net10.0`, la auditoría revisa por defecto también las dependencias transitivas (`NuGetAuditMode` vale `all`; en versiones anteriores solo las directas). Con `TreatWarningsAsErrors` estas advertencias también rompen la compilación; si solo se quiere bloquear por las graves:

```xml
<PropertyGroup>
  <WarningsAsErrors>$(WarningsAsErrors);NU1903;NU1904</WarningsAsErrors>
</PropertyGroup>
```

Para ver el detalle, `dotnet package list --vulnerable --include-transitive` lista los paquetes afectados (en .NET 10 los comandos siguen el orden nombre-verbo; la forma anterior, `dotnet list package`, sigue funcionando), y `dotnet package update --vulnerable` actualiza a la primera versión sin vulnerabilidades conocidas.

**Imagen de contenedor.** Conviene analizar la imagen final con un escáner (Trivy, Grype, Docker Scout...) y generar su SBOM (_Software Bill of Materials_, la lista de componentes que contiene). `docker/build-push-action` genera el SBOM y la atestación de procedencia con sus entradas `sbom` y `provenance` (apartado 3.3).

**Acciones de terceros.** Una etiqueta como `@v1` es una referencia móvil: su propietario (o alguien que robe sus credenciales) puede moverla a otro commit, y el workflow ejecutaría ese código sin que cambie el fichero. Ocurrió en marzo de 2026 con `aquasecurity/trivy-action`, cuyas etiquetas se reescribieron para robar secretos. La práctica recomendada es fijar las acciones que no son de GitHub ni de proveedores de confianza por el SHA completo del commit, dejando la versión en un comentario para que Dependabot pueda actualizarlas:

```yaml
uses: irongut/CodeCoverageSummary@51cc3a756ddcd398d447c044c02cb6aa83fdae95 # v1.3.0
```

#### 2.4. Ejemplo práctico: definición de la fase CI completa

**Contexto inicial:** una API en .NET 10 con su proyecto de pruebas en `MiSolucion.slnx`, en la raíz del repositorio, y los `packages.lock.json` versionados. El código debe compilar sin advertencias, pasar las pruebas con al menos un 80 % de cobertura de líneas y dejar los resultados disponibles.

`.github/workflows/ci.yml`:

```yaml
name: CI .NET 10

on:
  push:
    branches: ["main"]
  pull_request:
    branches: ["main"]

permissions:
  contents: read

jobs:
  build-and-test:
    runs-on: ubuntu-latest
    steps:
      # Paso 1: obtener el código fuente
      - name: Checkout del código
        uses: actions/checkout@v7

      # Paso 2: instalar el SDK de .NET 10
      - name: Configurar .NET 10
        uses: actions/setup-dotnet@v6
        with:
          dotnet-version: "10.0.x"

      # Paso 3: restaurar con los ficheros de bloqueo (incluye la auditoría de NuGet)
      - name: Restaurar dependencias
        run: dotnet restore MiSolucion.slnx --locked-mode

      # Paso 4: compilar la solución completa (API y pruebas) sin advertencias
      - name: Compilar solución
        run: dotnet build MiSolucion.slnx --configuration Release --no-restore -p:TreatWarningsAsErrors=true

      # Paso 5: ejecutar las pruebas sobre los binarios ya compilados y recoger la cobertura
      - name: Ejecutar pruebas
        run: >
          dotnet test MiSolucion.slnx
          --configuration Release
          --no-build
          --logger trx
          --results-directory ./TestResults
          --collect:"XPlat Code Coverage"

      # Paso 6: fallar si la cobertura de líneas es inferior al 80 %
      - name: Verificar umbral de cobertura
        uses: irongut/CodeCoverageSummary@51cc3a756ddcd398d447c044c02cb6aa83fdae95 # v1.3.0
        with:
          filename: "TestResults/**/coverage.cobertura.xml"
          fail_below_min: true
          thresholds: "80 90" # mínimo 80 %; a partir del 90 % se considera satisfactorio

      # Paso 7: guardar los resultados aunque algún paso anterior haya fallado
      - name: Publicar resultados de pruebas
        if: always()
        uses: actions/upload-artifact@v7
        with:
          name: resultados-pruebas
          path: TestResults
```

**Explicación del resultado:** el pipeline garantiza que cualquier código integrado en `main` compila, no introduce advertencias ni dependencias con vulnerabilidades (la auditoría se ejecuta en el paso 3 y sus advertencias se convierten en errores en el paso 4) y mantiene la red de seguridad de las pruebas. Si un desarrollador olvida actualizar un test tras modificar la lógica de negocio, el paso 5 fallará. Si añade código sin pruebas, el paso 6 detectará la caída de cobertura. El paso 7 usa `if: always()` para que los resultados estén disponibles precisamente cuando algo falla.

### 3. Generación y gestión de artefactos inmutables

#### 3.1. Empaquetado de aplicaciones .NET 10 y contenedores

Una vez compilado, probado y analizado el código, se genera el artefacto que será desplegado. Un principio fundamental es la **inmutabilidad del artefacto**: se construye una sola vez y esa misma imagen, identificada por su digest `sha256:...`, es la que se despliega en Desarrollo, QA y Producción. Nunca se vuelve a construir para cada entorno.

En .NET 10 el artefacto habitual es la imagen de contenedor, construida con el Dockerfile multietapa del Tema 14 (o con `dotnet publish /t:PublishContainer`). Hay una aparente contradicción: la construcción de la imagen vuelve a compilar el código en la etapa del SDK, así que sus binarios no son los mismos ficheros que se probaron en CI. Lo que se garantiza es que ambos salen del mismo commit, con el mismo SDK y las mismas dependencias bloqueadas; a partir de ahí, la imagen es el artefacto inmutable que se promociona. Si se quiere que los binarios sean exactamente los probados, la alternativa es publicar en el job de CI y construir una imagen que solo copie esa carpeta.

Las configuraciones de cada entorno (cadenas de conexión, claves de API, URLs de otros microservicios) nunca se incluyen en la imagen. La aplicación las lee en tiempo de ejecución desde variables de entorno, ConfigMaps y Secrets de Kubernetes o gestores como Azure Key Vault.

#### 3.2. Versionado semántico y trazabilidad del artefacto

Un artefacto sin una versión clara es un riesgo operativo. Si ocurre un error en producción, el equipo debe saber qué versión del código está fallando. Se utiliza el **Versionado Semántico (SemVer)**, con formato `Mayor.Menor.Parche` (por ejemplo, `2.1.4`).

En un pipeline automatizado, la versión no se asigna a mano. GitVersion o Nerdbank.GitVersioning la calculan a partir de commits, ramas y etiquetas, por lo que necesitan el historial completo: `actions/checkout` descarga por defecto solo el último commit, y hay que pedir todo con `fetch-depth: 0`. En GitHub Actions, GitVersion se usa en dos pasos: `gittools/actions/gitversion/setup` instala la herramienta y `gittools/actions/gitversion/execute` calcula la versión y la expone como salidas (`semVer`, `fullSemVer`, `majorMinorPatch`...).

La versión se aplica a dos elementos:

1. **Los ensamblados de .NET:** se inyecta al publicar con `-p:Version=2.1.4`. Como la publicación ocurre dentro del Dockerfile, se pasa como argumento de construcción (`--build-arg APP_VERSION=2.1.4`), y el Dockerfile debe declararlo con `ARG`:

   ```dockerfile
   FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
   ARG APP_VERSION=0.0.0
   WORKDIR /src
   COPY ["MiApi/MiApi.csproj", "MiApi/"]
   RUN dotnet restore "MiApi/MiApi.csproj"
   COPY . .
   RUN dotnet publish "MiApi/MiApi.csproj" -c Release --no-restore -o /app/publish \
       /p:UseAppHost=false -p:Version=$APP_VERSION
   # ... la etapa final es igual que en el Tema 14
   ```

   Un `ARG` declarado después de `FROM` solo existe en esa etapa; si no se pasa `--build-arg`, toma el valor por defecto (`0.0.0`).

2. **La etiqueta de la imagen:** se usa para etiquetarla en el registro (por ejemplo, `miregistro.azurecr.io/mi-api:2.1.4`).

Además, se añade el SHA del commit como etiqueta secundaria, para identificar el código exacto que generó una imagen en ejecución.

#### 3.3. Ejemplo práctico: construcción y publicación en registros

**Contexto inicial:** el job de CI del apartado 2.4 ha terminado bien. Ahora, solo en los push a `main` (nunca en una pull request, que puede venir de una rama no revisada), hay que construir la imagen, publicarla en Azure Container Registry y dejar la versión disponible para el despliegue.

El inicio de sesión en Azure usa identidad federada (OIDC): en Microsoft Entra ID se registra una aplicación o identidad administrada con una credencial federada que confía en este repositorio y rama, y se le da el rol `AcrPush` sobre el registro. El workflow obtiene un token temporal de GitHub (por eso necesita `id-token: write`) y lo intercambia por uno de Azure, sin guardar contraseñas. Los identificadores `AZURE_CLIENT_ID`, `AZURE_TENANT_ID` y `AZURE_SUBSCRIPTION_ID` no son secretos en sentido estricto, pero se guardan como tales para no exponerlos.

Nuevo job en el mismo workflow:

```yaml
publish-image:
  needs: build-and-test
  if: github.event_name == 'push' && github.ref == 'refs/heads/main'
  runs-on: ubuntu-latest
  permissions:
    contents: read
    id-token: write # permite solicitar el token OIDC
  outputs:
    version: ${{ steps.gitversion.outputs.semVer }}
  steps:
    - name: Checkout con historial completo
      uses: actions/checkout@v7
      with:
        fetch-depth: 0 # GitVersion necesita todo el historial

    - name: Instalar GitVersion
      uses: gittools/actions/gitversion/setup@v4
      with:
        versionSpec: "6.8.x"

    - name: Calcular versión
      id: gitversion
      uses: gittools/actions/gitversion/execute@v4

    - name: Iniciar sesión en Azure (OIDC)
      uses: azure/login@v3
      with:
        client-id: ${{ secrets.AZURE_CLIENT_ID }}
        tenant-id: ${{ secrets.AZURE_TENANT_ID }}
        subscription-id: ${{ secrets.AZURE_SUBSCRIPTION_ID }}

    - name: Iniciar sesión en el registro
      run: az acr login --name miregistro

    - name: Preparar Buildx
      uses: docker/setup-buildx-action@v4

    - name: Construir y publicar la imagen
      uses: docker/build-push-action@v7
      with:
        context: .
        file: ./MiApi/Dockerfile
        push: true
        sbom: true # genera el SBOM de la imagen
        provenance: mode=max # atestación de procedencia
        tags: |
          miregistro.azurecr.io/mi-api:${{ steps.gitversion.outputs.semVer }}
          miregistro.azurecr.io/mi-api:${{ github.sha }}
        build-args: |
          APP_VERSION=${{ steps.gitversion.outputs.semVer }}
```

**Explicación del resultado:**

- `needs: build-and-test` impide publicar si la CI ha fallado, y el `if` evita publicar desde pull requests u otras ramas.
- `az acr login` usa la sesión abierta por `azure/login` para autenticar a Docker, sin usuario ni contraseña.
- La imagen recibe dos etiquetas: la versión semántica y el SHA del commit. `APP_VERSION` llega al `ARG` del Dockerfile y acaba en los ensamblados.
- `outputs.version` publica la versión para que el job de despliegue la lea con `needs.publish-image.outputs.version`.
- El SBOM y la atestación de procedencia se guardan en el registro junto a la imagen. El análisis de vulnerabilidades se añadiría como paso posterior, con la acción fijada por SHA.

En el entorno del curso no hace falta una suscripción: se puede probar la parte de CI en un repositorio propio, o sustituir el registro por GitHub Container Registry (`ghcr.io`) iniciando sesión con `docker/login-action@v4` y el `GITHUB_TOKEN` (con `packages: write`).

### 4. Estrategias de despliegue controlado: reducción de riesgos

#### 4.1. Limitaciones de los despliegues directos (Big Bang)

El despliegue directo consiste en detener la versión actual, actualizar los binarios y arrancar la nueva. En arquitecturas de alta disponibilidad es inaceptable por dos motivos:

1. **Tiempo de inactividad:** durante el apagado, la actualización y el arranque, la aplicación no atiende peticiones.
2. **Alto riesgo de impacto:** si la nueva versión contiene un error no detectado (rendimiento con carga real, configuración incorrecta), todos los usuarios lo sufren a la vez, y revertir implica repetir el despliegue.

Las estrategias de despliegue controlado separan **desplegar** (instalar la versión nueva) de **liberar** (enviarle tráfico de usuarios). En el Tema 14 se estudiaron Rolling Update, Blue-Green y Canary y su configuración en Kubernetes: el selector del Service para Blue-Green y los pesos de una HTTPRoute de Gateway API para Canary. Aquí el foco está en automatizarlos desde el pipeline.

#### 4.2. Blue-Green y Canary como fases del pipeline

Automatizar un despliegue controlado consiste en convertir cada paso manual del patrón en un paso del job, con una comprobación que decida si se continúa:

| Paso                     | Blue-Green                                                                                      | Canary                                                   |
| ------------------------ | ----------------------------------------------------------------------------------------------- | -------------------------------------------------------- |
| Desplegar                | Actualizar la imagen del entorno inactivo y esperar a que esté listo (`kubectl rollout status`) | Crear o actualizar la versión canaria con pocas réplicas |
| Validar antes de liberar | Pruebas de humo contra el Service de prueba del entorno inactivo                                | Opcional: pruebas de humo contra el Service canario      |
| Liberar                  | Cambiar el selector del Service de producción                                                   | Subir el peso de la versión canaria por escalones        |
| Decidir                  | Vigilar métricas durante un tiempo tras el corte                                                | Analizar métricas en cada escalón (apartado 5)           |
| Revertir                 | Devolver el selector al entorno anterior                                                        | Devolver el peso a 0                                     |

Tres prácticas de GitHub Actions encajan con este esquema:

- **Entornos con aprobación:** `environment: production` hace que GitHub espere a un revisor autorizado (si el entorno tiene esa regla) y da acceso a los secretos del entorno.
- **Credenciales del clúster sin secretos de larga duración:** con AKS, el job inicia sesión con `azure/login` (OIDC) y obtiene el kubeconfig con `az aks get-credentials`.
- **Esperas que fallan:** `kubectl rollout status --timeout=...` termina con error si el despliegue no se completa a tiempo, y detiene el job antes de liberar tráfico.

Para Canary, escribir a mano el bucle "subir peso, esperar, consultar métricas, decidir" es frágil. Por eso se delega en un controlador de entrega progresiva (Argo Rollouts o Flagger), como se ve en el apartado 5.3.

#### 4.3. Ejemplo práctico: job de despliegue Blue-Green automatizado

**Contexto inicial:** en AKS existen los Deployments `pedidos-blue` y `pedidos-green` (contenedor `pedidos`), el Service de producción `pedidos` y el Service de prueba `pedidos-preview`, ambos con selector `app: pedidos` más `version: blue` o `version: green`. El job debe desplegar la versión recién publicada en el color inactivo, probarla, cambiar el tráfico y dejar la otra versión intacta para poder revertir.

```yaml
deploy-production:
  needs: publish-image
  runs-on: ubuntu-latest
  environment: production # requiere aprobación si el entorno lo exige
  permissions:
    contents: read
    id-token: write
  env:
    VERSION: ${{ needs.publish-image.outputs.version }}
  steps:
    - name: Iniciar sesión en Azure (OIDC)
      uses: azure/login@v3
      with:
        client-id: ${{ secrets.AZURE_CLIENT_ID }}
        tenant-id: ${{ secrets.AZURE_TENANT_ID }}
        subscription-id: ${{ secrets.AZURE_SUBSCRIPTION_ID }}

    - name: Instalar kubectl
      uses: azure/setup-kubectl@v5

    - name: Obtener credenciales del clúster
      run: az aks get-credentials --resource-group rg-pedidos --name aks-pedidos

    - name: Detectar el color inactivo
      run: |
        ACTIVO=$(kubectl get service pedidos -o jsonpath='{.spec.selector.version}')
        if [ "$ACTIVO" = "blue" ]; then INACTIVO=green; else INACTIVO=blue; fi
        echo "ACTIVO=$ACTIVO" >> "$GITHUB_ENV"
        echo "INACTIVO=$INACTIVO" >> "$GITHUB_ENV"

    - name: Desplegar en el color inactivo
      run: |
        kubectl set image deployment/pedidos-$INACTIVO pedidos=miregistro.azurecr.io/pedidos:$VERSION
        kubectl rollout status deployment/pedidos-$INACTIVO --timeout=5m

    - name: Pruebas de humo contra el Service de prueba
      run: |
        kubectl patch service pedidos-preview -p "{\"spec\":{\"selector\":{\"app\":\"pedidos\",\"version\":\"$INACTIVO\"}}}"
        kubectl run smoke-${{ github.run_id }} --rm -i --restart=Never --image=curlimages/curl -- \
          curl -fsS http://pedidos-preview/health/ready

    - name: Cambiar el tráfico de producción
      run: kubectl patch service pedidos -p "{\"spec\":{\"selector\":{\"app\":\"pedidos\",\"version\":\"$INACTIVO\"}}}"
```

**Explicación del resultado:**

- El color inactivo se calcula leyendo el selector actual del Service y se guarda en `GITHUB_ENV` para los pasos siguientes.
- Si los Pods nuevos no superan su Readiness Probe en 5 minutos, `rollout status` falla y el job termina sin tocar el tráfico.
- La prueba de humo se ejecuta dentro del clúster con un Pod temporal: `curl -fsS` devuelve error si la respuesta no es 2xx, `kubectl run` propaga ese código y el job se detiene antes del corte.
- El corte es un único cambio de selector. Para revertir basta con volver a aplicar el selector con el color de `ACTIVO`, que sigue en ejecución; puede hacerse con un workflow manual (`workflow_dispatch`).

### 5. Feedback de producción y cierre del ciclo operativo

#### 5.1. Integración de telemetría y observabilidad en el pipeline

Un pipeline profesional no termina cuando el código se despliega. La Entrega Continua requiere un _feedback loop_ que confirme que el despliegue ha sido correcto desde la perspectiva del usuario y del sistema. Para ello se consultan las métricas de la nueva versión (Prometheus, Grafana, Application Insights) durante un Canary o justo después de un corte Blue-Green:

- **Tasa de errores:** proporción de respuestas HTTP 5xx sobre el total de peticiones.
- **Latencia:** tiempo de respuesta, normalmente un percentil alto (p95 o p99), comparado con el de la versión estable.
- **Saturación:** uso de CPU y memoria; una fuga de memoria en la versión nueva debe detectarse pronto.

En ASP.NET Core 10, estas métricas salen del instrumento integrado `http.server.request.duration` (un histograma en segundos, con atributos como `http.response.status_code`, `http.request.method` o `http.route`). Al exportar a Prometheus con OpenTelemetry (Tema 11), el histograma aparece como `http_server_request_duration_seconds` con las series `_bucket`, `_sum` y `_count`, y el atributo como la etiqueta `http_response_status_code`. La tasa de errores de un servicio se calcula así:

```promql
sum(rate(http_server_request_duration_seconds_count{service="pedidos-canary", http_response_status_code=~"5.."}[2m]))
/
sum(rate(http_server_request_duration_seconds_count{service="pedidos-canary"}[2m]))
```

Para la latencia se usan las series `_bucket` con `histogram_quantile`. El percentil 95 (en segundos) en los últimos 2 minutos es:

```promql
histogram_quantile(0.95,
  sum by (le) (rate(http_server_request_duration_seconds_bucket{service="pedidos-canary"}[2m])))
```

`sum by (le)` agrega todos los Pods y rutas conservando la etiqueta `le` (límite superior de cada intervalo), que `histogram_quantile` necesita. El resultado está en segundos: "p95 por debajo de 300 ms" se escribe `result[0] < 0.3`.

La etiqueta `service` no la emite la aplicación: la añade Prometheus al recoger las métricas. Con Prometheus Operator y un `ServiceMonitor`, cada serie lleva el nombre del Service por el que se ha descubierto el Pod. Con otra configuración, el nombre puede ser distinto.

#### 5.2. Mecanismos de rollback automatizado basado en métricas

La verdadera potencia de combinar despliegues controlados con telemetría es poder revertir automáticamente. Si una persona tiene que mirar un panel para decidir, el proceso es lento y propenso a errores.

Controladores como Argo Rollouts o Flagger gestionan el aumento gradual del tráfico canario y, en cada escalón, consultan el servidor de métricas. Si una consulta incumple el umbral, abortan: devuelven todo el tráfico a la versión estable, reducen la canaria y marcan el despliegue como degradado.

En Argo Rollouts, la pieza central es el recurso `Rollout`, que sustituye al Deployment: tiene los mismos `replicas`, `selector` y `template`, y añade una `strategy` con los escalones. El análisis se define en un `AnalysisTemplate`, con estos campos por métrica:

| Campo                                   | Significado                                                                                                                                                   |
| --------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `interval`                              | Cada cuánto se toma una medición                                                                                                                              |
| `count`                                 | Cuántas mediciones se toman en total. Sin `interval`, el análisis toma una única medición y termina; dentro de los `steps`, `count: 0` hace que no se ejecute |
| `successCondition` / `failureCondition` | Expresión evaluada sobre `result` (el vector que devuelve la consulta; `result[0]` es su primer valor)                                                        |
| `failureLimit`                          | Número de mediciones fallidas que se toleran (por defecto, 0); si se supera, el análisis falla y el Rollout se aborta                                         |

Cuando no hay tráfico, la división da `NaN`, y cualquier comparación con `NaN` es falsa, así que un periodo sin peticiones cuenta como fallo. Para tratarlo como correcto se escribe, por ejemplo, `isNaN(result[0]) || result[0] <= 0.01`.

Sin integración con la capa de enrutamiento (`trafficRouting`), Argo Rollouts aproxima el porcentaje con el número de réplicas (`setWeight: 10` con 10 réplicas significa 1 Pod canario). Con Gateway API se usa su plugin oficial (`argoproj-labs/gatewayAPI`), que se instala una vez en el controlador y modifica los pesos de la HTTPRoute.

#### 5.3. Ejemplo práctico: Canary progresivo con Argo Rollouts

**Contexto inicial:** Argo Rollouts está instalado con el plugin de Gateway API y permiso para modificar HTTPRoutes. Existen los Services `pedidos-stable` y `pedidos-canary`, ambos con selector `app: pedidos` (Argo Rollouts añade la etiqueta del hash de cada versión para separarlos), y la HTTPRoute `pedidos` con ambos como backends. Queremos: 10 % de tráfico, análisis de 5 minutos, 50 %, pausa de 10 minutos y 100 %.

```yaml
# analysis-template.yaml
apiVersion: argoproj.io/v1alpha1
kind: AnalysisTemplate
metadata:
  name: tasa-errores-http
spec:
  args:
    - name: service-name
  metrics:
    - name: tasa-errores
      interval: 1m # una medición por minuto...
      count: 5 # ...durante 5 minutos
      failureLimit: 1 # se tolera como mucho 1 medición fallida
      # Correcto si hay como mucho un 1 % de respuestas 5xx (o si no hubo tráfico)
      successCondition: isNaN(result[0]) || result[0] <= 0.01
      provider:
        prometheus:
          address: http://prometheus-operated.monitoring.svc.cluster.local:9090
          query: |
            sum(rate(http_server_request_duration_seconds_count{service="{{args.service-name}}", http_response_status_code=~"5.."}[2m]))
            /
            sum(rate(http_server_request_duration_seconds_count{service="{{args.service-name}}"}[2m]))
```

```yaml
# rollout.yaml
apiVersion: argoproj.io/v1alpha1
kind: Rollout
metadata:
  name: pedidos
spec:
  replicas: 5
  selector:
    matchLabels:
      app: pedidos
  template:
    metadata:
      labels:
        app: pedidos
    spec:
      containers:
        - name: pedidos
          image: miregistro.azurecr.io/pedidos:2.1.0
          ports:
            - containerPort: 8080
  strategy:
    canary:
      stableService: pedidos-stable
      canaryService: pedidos-canary
      trafficRouting:
        plugins:
          argoproj-labs/gatewayAPI:
            httpRoute: pedidos # la HTTPRoute cuyos pesos gestiona Argo Rollouts
      steps:
        - setWeight: 10
        - analysis: # el Rollout espera a que termine el análisis
            templates:
              - templateName: tasa-errores-http
            args:
              - name: service-name
                value: pedidos-canary
        - setWeight: 50
        - pause: { duration: 10m }
        - setWeight: 100
```

En el pipeline, el job ya no cambia selectores ni pesos: actualiza la imagen del Rollout y espera el resultado con el plugin de `kubectl` de Argo Rollouts, que devuelve error si el Rollout termina degradado:

```bash
kubectl argo rollouts set image pedidos pedidos=miregistro.azurecr.io/pedidos:$VERSION
kubectl argo rollouts status pedidos --timeout 30m
```

**Explicación del resultado:** al cambiar la imagen, Argo Rollouts crea los Pods de la versión nueva, pone el peso de `pedidos-canary` al 10 % y lanza el análisis: cinco mediciones, una por minuto, de la tasa de errores del Service canario. Si la tasa es, por ejemplo, 0,003 (0,3 %), la condición se cumple; si todas las mediciones son correctas (o solo falla una), el Rollout pasa al 50 %, espera 10 minutos y termina al 100 %, momento en que la versión nueva pasa a ser la estable. Si dos mediciones dan, por ejemplo, 0,08 (8 %), el análisis falla: Argo Rollouts aborta, devuelve el 100 % del tráfico a `pedidos-stable`, reduce la canaria y marca el Rollout como degradado, y `kubectl argo rollouts status` termina con error, lo que hace fallar el job y avisa al equipo.

---

## 15.1 Integración Continua (CI)

**Bloque 15: CI/CD y Automatización** · Duración: 30 min · Nivel: Avanzado

**Objetivo:** crear un pipeline en GitHub Actions que compile y pruebe el código automáticamente. Aprenderemos a levantar infraestructura efímera (_Service Containers_) para que los tests de integración funcionen en la nube igual que en local.

### Conceptos clave

1. **GitHub Actions Runner:** máquina virtual (normalmente Ubuntu) que GitHub nos presta. Viene vacía: tiene .NET instalado, pero no tus secretos, ni SQL Server, ni RabbitMQ.
2. **Service Containers:** pedimos en el YAML que GitHub levante contenedores Docker temporales (SQL y Rabbit) solo durante los tests.
3. **Inyección de configuración:** en CI no existen `appsettings.Development.json` ni los User Secrets. Se inyecta la configuración (ConnectionStrings, claves JWT) con variables de entorno (`env`).
4. **Cold Start (arranque en frío):** un SQL Server nuevo no tiene base de datos. Los tests fallarán si el código no la crea (`EnsureCreated`) antes de la primera petición.

### Laboratorio 1: el pipeline YAML

Este archivo define la infraestructura necesaria: levantamos servicios y configuramos variables de entorno para que la API crea que tiene todo lo necesario.

Archivo: `.github/workflows/backend-ci.yml`

```yaml
name: B2BOrders Backend CI

on:
  push:
    branches: ["main"]
  pull_request:
    branches: ["main"]

jobs:
  build-and-test:
    name: Build & Test
    runs-on: ubuntu-latest

    # SERVICIOS: Infraestructura temporal para los tests
    services:
      sqlserver:
        image: mcr.microsoft.com/mssql/server:2022-latest
        ports:
          - 1433:1433
        env:
          ACCEPT_EULA: Y
          MSSQL_SA_PASSWORD: Password_1234!

      rabbitmq:
        image: masstransit/rabbitmq:latest
        ports:
          - 5672:5672
          - 15672:15672

    steps:
      - name: Checkout Code
        uses: actions/checkout@v4

      - name: Setup .NET
        uses: actions/setup-dotnet@v4
        with:
          dotnet-version: 10.0.x

      - name: Restore Dependencies
        run: dotnet restore B2BOrders.sln

      - name: Build
        run: dotnet build B2BOrders.sln --configuration Release --no-restore

      - name: Run Tests
        # CONFIGURACIÓN: Inyectamos lo que falta en appsettings.json
        env:
          # Conexión a la BBDD del servicio 'sqlserver' (localhost en el runner)
          ConnectionStrings__DefaultConnection: "Server=localhost,1433;Database=B2BOrders_Test;User Id=sa;Password=Password_1234!;TrustServerCertificate=True;"
          # Clave JWT para que la API arranque sin error
          Jwt__Key: "ClaveSecreta_Para_CI_GitHub_Actions_1234!"
          Jwt__Issuer: "B2BOrders.Api"
          Jwt__Audience: "B2BOrders.Client"
          # Conexión a RabbitMQ
          EventBus__Host: "localhost"
          EventBus__Username: "guest"
          EventBus__Password: "guest"
        run: dotnet test B2BOrders.sln --configuration Release --no-build --verbosity normal
```

### Laboratorio 2: adaptar el código de tests

El código debe funcionar en tu PC (puerto 1435, secretos locales) y en CI (puerto 1433, variables de entorno).

#### 1. `DbFixture.cs` (híbrido local/CI)

El fixture lee la cadena de conexión del entorno si existe.

```csharp
public DbFixture()
{
    // Prioridad: Variable de Entorno (CI) > Hardcodeado (Local)
    var connectionString =
        Environment.GetEnvironmentVariable("ConnectionStrings__DefaultConnection")
        ?? "Server=localhost,1435;Database=B2BOrders_Test;User Id=sa;Password=Aa123456!;TrustServerCertificate=True;";

    var options = new DbContextOptionsBuilder<OrdersDbContext>()
        .UseSqlServer(connectionString)
        .Options;

    Context = new OrdersDbContext(options);
    Context.Database.EnsureCreated(); // Vital para crear tablas
}
```

#### 2. `CustomerIntegrationTests.cs` (inicialización web)

Al usar `WebApplicationFactory`, la API arranca pero la BBDD está vacía. Debemos forzar su creación.

```csharp
public CustomerIntegrationTests(WebApplicationFactory<Program> factory)
{
    _factory = factory;

    // TRUCO PRO: Creamos un scope para acceder a la BBDD y asegurar que existe
    using (var scope = _factory.Services.CreateScope())
    {
        var db = scope.ServiceProvider.GetRequiredService<OrdersDbContext>();
        db.Database.EnsureCreated();
    }
}
```

### Resolución de problemas

| Error en log                               | Causa                                                                                      | Solución                                                                                                        |
| ------------------------------------------ | ------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------------------------- |
| `IDX10703: Key length is zero`             | La API busca `Jwt:Key` en `appsettings.json`, pero en GitHub Actions ese valor está vacío. | Añadir `Jwt__Key` en la sección `env` del paso de tests.                                                        |
| `BrokerUnreachableException`               | El test intenta conectar a RabbitMQ en localhost, pero el runner no lo tiene.              | Añadir el servicio `rabbitmq` en la sección `services`.                                                         |
| `SqlException: Login failed for user 'sa'` | Contraseña incorrecta o puerto que no coincide (1435 vs 1433).                             | Asegurar que `DbFixture` usa el puerto 1433 en CI o lee la variable de entorno correcta.                        |
| `SqlException: Cannot open database`       | La conexión funciona, pero la BBDD no existe.                                              | Añadir `db.Database.EnsureCreated()` en el constructor de los tests (`CustomerIntegrationTests` o `DbFixture`). |

### Checklist

- [ ] **YAML:** `.github/workflows/backend-ci.yml` creado con `services` (SQL, Rabbit) y `env` configurados.
- [ ] **Fixture:** `DbFixture.cs` lee la ConnectionString de variables de entorno.
- [ ] **Tests web:** `CustomerIntegrationTests.cs` llama a `EnsureCreated()` en el constructor.
- [ ] **GitHub:** haces push y en la pestaña Actions ves el check verde.

¡Felicidades! Tienes un sistema de CI robusto. Ahora puedes confiar en que tu rama `main` siempre funciona.

---

## 15.2 Docker Delivery en CI

**Bloque 15: Automatización y Delivery** · Duración: 20 min · Nivel: Avanzado

**Objetivo:** automatizar la creación de la imagen Docker y subirla a GitHub Container Registry (GHCR). Al finalizar, tu código se convertirá en un artefacto desplegable con cada push exitoso a `main`.

### Conceptos clave

1. **Container Registry:** el "almacén" de las imágenes Docker. GitHub tiene el suyo (GHCR), lo que evita crear cuentas externas en Docker Hub.
2. **Inmutabilidad (SHA vs. latest):**
   - `latest`: etiqueta móvil que cambia con cada subida. Útil para despliegues rápidos, peligrosa para rastrear errores.
   - `${{ github.sha }}`: ID único del commit. Garantiza que la imagen contiene exactamente ese código.
3. **Dependencia de jobs (`needs`):** `needs: build-and-test` asegura que la imagen solo se construye si los tests han pasado.
4. **Secretos automáticos:** GitHub inyecta `GITHUB_TOKEN`, que usamos para iniciar sesión en el registro sin configurar nada.

### Laboratorio: el pipeline completo

Reemplaza tu `.github/workflows/backend-ci.yml` con esta versión. Puntos críticos:

- **Indentación:** `permissions` y `env` van en el nivel raíz, no dentro de `on`.
- **Agnóstico:** usamos `${{ github.repository }}` para que funcione con cualquier usuario.
- **Sanitización:** el truco de Bash `${VAR,,}` convierte el nombre de la imagen a minúsculas (Docker no admite mayúsculas).

```yaml
name: B2BOrders Backend CI

# 1. TRIGGERS: ¿Cuándo se ejecuta?
on:
  push:
    branches: ["main"]
  pull_request:
    branches: ["main"]

# 2. PERMISOS: Necesarios para subir paquetes (Nivel Raíz)
permissions:
  contents: read
  packages: write

# 3. VARIABLES GLOBALES: Configuración dinámica (Nivel Raíz)
env:
  REGISTRY: ghcr.io
  # Coge automáticamente "Usuario/Repo" (ej: CarlosDev/B2BOrders)
  IMAGE_NAME: ${{ github.repository }}

jobs:
  # --- JOB 1: CALIDAD (TESTS) ---
  build-and-test:
    name: Build & Test
    runs-on: ubuntu-latest

    # Servicios temporales para los tests de integración
    services:
      sqlserver:
        image: mcr.microsoft.com/mssql/server:2022-latest
        ports: ["1433:1433"]
        env:
          ACCEPT_EULA: Y
          MSSQL_SA_PASSWORD: Password_1234!
      rabbitmq:
        image: masstransit/rabbitmq:latest
        ports: ["5672:5672", "15672:15672"]

    steps:
      - name: Checkout Code
        uses: actions/checkout@v4

      - name: Setup .NET
        uses: actions/setup-dotnet@v4
        with:
          dotnet-version: 10.0.x

      - name: Restore Dependencies
        run: dotnet restore B2BOrders.sln

      - name: Build
        run: dotnet build B2BOrders.sln --configuration Release --no-restore

      - name: Run Tests
        env:
          ConnectionStrings__DefaultConnection: "Server=localhost,1433;Database=B2BOrders_Test;User Id=sa;Password=Password_1234!;TrustServerCertificate=True;"
          Jwt__Key: "ClaveSecreta_Para_CI_GitHub_Actions_1234!"
          Jwt__Issuer: "B2BOrders.Api"
          Jwt__Audience: "B2BOrders.Client"
          EventBus__Host: "localhost"
          EventBus__Username: "guest"
          EventBus__Password: "guest"
        run: dotnet test B2BOrders.sln --configuration Release --no-build --verbosity normal

  # --- JOB 2: DELIVERY (DOCKER) ---
  docker-push:
    name: Build & Push Docker
    needs: build-and-test # Dependencia crítica: espera a los tests
    runs-on: ubuntu-latest
    # Solo ejecutar en push a main (evita subir imágenes de PRs rotos)
    if: github.event_name == 'push' && github.ref == 'refs/heads/main'

    steps:
      - name: Checkout Code
        uses: actions/checkout@v4

      # Login automático al registro de GitHub
      - name: Log in to GitHub Container Registry
        uses: docker/login-action@v3
        with:
          registry: ${{ env.REGISTRY }}
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}

      - name: Build and Push
        run: |
          # TRUCO: Convertir a minúsculas (Bash Lowercase)
          # Docker fallará si tu usuario tiene mayúsculas, esto lo arregla.
          IMAGE_ID=${REGISTRY}/${IMAGE_NAME,,}

          echo "Generando imagen para: $IMAGE_ID"

          # 1. Build
          docker build -t $IMAGE_ID:${{ github.sha }} .

          # 2. Push SHA (Versión inmutable)
          docker push $IMAGE_ID:${{ github.sha }}

          # 3. Push Latest (Versión móvil)
          docker tag $IMAGE_ID:${{ github.sha }} $IMAGE_ID:latest
          docker push $IMAGE_ID:latest
```

### Instrucciones de ejecución

1. **Actualizar el archivo:** pega el código anterior en `.github/workflows/backend-ci.yml`.
2. **Commit y push:**

   ```bash
   git add .
   git commit -m "CI: Pipeline completo con Docker Delivery"
   git push origin main
   ```

3. **Verificar en GitHub:** en la pestaña _Actions_ aparecen dos círculos conectados: _Build & Test_ y _Build & Push Docker_.
4. **Verificar el artefacto:** cuando termine en verde, en la pestaña _Code_, columna derecha, busca _Packages_. Deberías ver un paquete llamado `b2borders-api` (o similar).

### Resolución de problemas

| Error en GitHub Actions                  | Causa probable                        | Solución                                                                                    |
| ---------------------------------------- | ------------------------------------- | ------------------------------------------------------------------------------------------- |
| `Unexpected value 'permissions' / 'env'` | Indentación del YAML.                 | `permissions` y `env` deben estar pegados a la izquierda, no dentro de `on`.                |
| `repository name must be lowercase`      | Mayúsculas en el nombre de la imagen. | Verifica que estás usando el bloque `run:` con `${IMAGE_NAME,,}`.                           |
| `403 Forbidden / Denied`                 | No hay permiso para subir la imagen.  | Revisa `permissions: packages: write` al inicio del YAML.                                   |
| Job `docker-push` _skipped_              | El job aparece en gris.               | Es normal si el push fue a una rama que no es `main` (por el `if`) o si los tests fallaron. |

### Checklist

- [ ] El YAML es válido (sin líneas rojas en el editor).
- [ ] El pipeline tiene 2 jobs conectados por `needs`.
- [ ] Al hacer push, los tests pasan primero.
- [ ] La imagen se sube a GHCR con dos etiquetas (SHA y `latest`).
- [ ] El paquete se ve en la sección _Packages_ de tu perfil o repositorio.

¡Felicidades! Tu código pasa de tu teclado a un contenedor empaquetado en la nube automáticamente.

---

## 15.3 CD a Staging y Smoke Tests

**Bloque 15: Automatización y Delivery**

**Objetivo:** configurar el despliegue automático a un clúster Kubernetes y añadir un script de validación final que detenga el proceso si la API no responde.

El concepto clave es el **Smoke Test** (prueba de humo). Viene de la electrónica: "enchúfalo, y si no sale humo, es que la cosa pinta bien". En software, significa lanzar una petición real contra el entorno recién desplegado para confirmar que arranca y responde.

### Conceptos clave

1. **Continuous Deployment (CD):** automatización del lanzamiento. Cada cambio que pasa los tests se despliega automáticamente (al menos a pruebas/staging).
2. **Smoke Test:** subconjunto mínimo de pruebas de las funciones básicas. No busca bugs profundos, solo "¿está encendido?".
3. **`kubectl set image`:** aunque tu YAML diga `image: latest`, Kubernetes no siempre recarga si la etiqueta no cambia. Forzar la imagen con el SHA específico garantiza que se despliega el código exacto del commit.
4. **`kubectl rollout status`:** detiene el script hasta que K8s confirma que los nuevos Pods están corriendo. Si el despliegue falla, da error y el pipeline se detiene.

### Guion del vídeo (~10 min)

#### 00:00 - 02:00 · Intro: ¿qué es CD y por qué "Smoke"?

_[Escena: diagrama del pipeline completo]_

> "Ya tenemos la imagen Docker en la nube. ¿Ahora qué? ¿Entramos manualmente al servidor y escribimos comandos? ¡No! Eso es error humano garantizado."
>
> "Vamos a configurar CD (Continuous Deployment). GitHub se conectará a nuestro clúster Kubernetes y aplicará los cambios."
>
> "Pero, ¿y si el despliegue tiene éxito pero la app no arranca por un error de configuración? Ahí entran los Smoke Tests: un script rápido que pregunta '¿Estás vivo?' justo después de desplegar."

#### 02:00 - 05:00 · Fase 1: el script de Smoke Test

_[Escena: VS Code, creando `scripts/smoke-test.sh`]_

> "Antes de tocar el YAML, vamos a crear el inspector de calidad. Un script sencillo en Bash."

**Acción:** crear la carpeta `scripts` y el archivo `smoke-test.sh`.

```bash
#!/bin/bash
# Uso: ./smoke-test.sh <URL_BASE>

URL=$1

echo " Iniciando Smoke Tests contra: $URL"

# 1. Verificar Health Check (Reintentando por si está arrancando)
echo " Comprobando salud..."
for i in {1..10}; do
  HTTP_CODE=$(curl -s -o /dev/null -w "%{http_code}" $URL/health/ready)
  if [ "$HTTP_CODE" == "200" ]; then
    echo " API Saludable (200 OK)"
    break
  fi
  echo " Esperando arranque... ($i/10)"
  sleep 5
done

if [ "$HTTP_CODE" != "200" ]; then
  echo " Error: La API no está saludable. Código: $HTTP_CODE"
  exit 1
fi

# 2. Verificar Endpoint de Negocio
echo " Verificando endpoint de Orders..."
HTTP_CODE_ORDERS=$(curl -s -o /dev/null -w "%{http_code}" $URL/orders)

# Aceptamos 200 (OK) o 401 (Unauthorized) como señal de que la app responde
if [[ "$HTTP_CODE_ORDERS" == "200" || "$HTTP_CODE_ORDERS" == "401" ]]; then
  echo " Endpoint de Orders responde correctamente."
else
  echo " Error en /orders. Código: $HTTP_CODE_ORDERS"
  exit 1
fi

echo " SMOKE TESTS SUPERADOS"
exit 0
```

> "Este script es brutalmente honesto. Si no recibe un 200, devuelve exit 1, lo que hará que el pipeline de GitHub se ponga rojo."

#### 05:00 - 08:00 · Fase 2: configurar el job de despliegue

_[Escena: VS Code, `backend-ci.yml`]_

> "Añadimos el tercer y último trabajo: deploy-staging. Este paso requiere tener acceso a un clúster real."

**Nota técnica:** necesitas un clúster y guardar tu kubeconfig en los Secretos de GitHub (`KUBE_CONFIG`). Sin clúster, el código se explica pero no se ejecutará en tu repositorio gratuito.

```yaml
# --- JOB 3: DESPLIEGUE A STAGING ---
deploy-staging:
  name: Deploy to Staging
  needs: docker-push # Espera a que la imagen se suba
  runs-on: ubuntu-latest
  if: github.event_name == 'push' && github.ref == 'refs/heads/main'

  steps:
    - name: Checkout Code
      uses: actions/checkout@v4

    # A) Configurar herramienta kubectl
    - name: Set up Kubectl
      uses: azure/setup-kubectl@v3

    # B) Autenticación con el Clúster (Simulado con Secret)
    - name: Set Kubeconfig
      uses: azure/k8s-set-context@v3
      with:
        method: kubeconfig
        kubeconfig: ${{ secrets.KUBE_CONFIG }} # Esto se configura en GitHub Settings

    # C) Desplegar Manifiestos
    - name: Deploy to K8s
      run: |
        # Aplicamos la configuración y servicios
        kubectl apply -f k8s/api-config.yaml
        kubectl apply -f k8s/api-service.yaml
        kubectl apply -f k8s/api-ingress.yaml

        # Aplicamos el deployment
        kubectl apply -f k8s/api-deployment.yaml

        # IMPORTANTE: Forzamos la actualización de la imagen con la nueva versión (SHA)
        # Si no hacemos esto, K8s podría no detectar cambios si usamos 'latest'
        kubectl set image deployment/b2borders-api api=${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:${{ github.sha }}

        # Esperamos a que el despliegue termine
        kubectl rollout status deployment/b2borders-api

    # D) Ejecutar Smoke Tests
    - name: Run Smoke Tests
      run: |
        chmod +x ./scripts/smoke-test.sh
        # Suponiendo que el Ingress nos da esta URL
        ./scripts/smoke-test.sh http://staging.b2borders.local
```

#### 08:00 - 10:00 · Conclusión: la red de seguridad

_[Escena: diagrama de flujo]_

1. Commit → Trigger.
2. Tests unitarios → si fallan, STOP.
3. Docker build → si falla, STOP.
4. Deploy → se aplica en K8s.
5. Smoke Test → si falla, GitHub marca el despliegue como fallido.

> "Esto protege a producción. Si subes un código que compila perfecto pero que tiene mal la conexión a base de datos, el Smoke Test lo detectará en Staging antes de que llegue a tus usuarios reales."
>
> "¡Y con esto terminamos el Bloque 15! Ya tenéis un ciclo de vida profesional completo."

### El código: `scripts/smoke-test.sh`

Crea este archivo en una carpeta `scripts` en la raíz.

```bash
#!/bin/bash
# Archivo: scripts/smoke-test.sh

TARGET_URL=$1

if [ -z "$TARGET_URL" ]; then
  echo "Uso: ./smoke-test.sh <URL>"
  exit 1
fi

echo " Ejecutando Smoke Tests contra: $TARGET_URL"

# Reintentos para dar tiempo al pod a arrancar
MAX_RETRIES=10
COUNT=0
SUCCESS=false

while [ $COUNT -lt $MAX_RETRIES ]; do
  # Comprobamos el endpoint de salud
  HTTP_STATUS=$(curl -s -o /dev/null -w "%{http_code}" "$TARGET_URL/health/ready")

  if [ "$HTTP_STATUS" == "200" ]; then
    echo " Health Check OK (200)"
    SUCCESS=true
    break
  else
    echo " Esperando API... (Intento $((COUNT+1))/$MAX_RETRIES) - Estado: $HTTP_STATUS"
    sleep 5
    COUNT=$((COUNT+1))
  fi
done

if [ "$SUCCESS" = false ]; then
  echo " FALLO: La API no levantó a tiempo."
  exit 1
fi

# Prueba extra: endpoint de negocio (Orders)
# Esperamos 401 (Unauthorized) o 200 (OK), ambos significan que la app procesa peticiones
HTTP_STATUS_ORDERS=$(curl -s -o /dev/null -w "%{http_code}" "$TARGET_URL/orders")

if [[ "$HTTP_STATUS_ORDERS" == "200" || "$HTTP_STATUS_ORDERS" == "401" ]]; then
  echo " Endpoint /orders responde correctamente ($HTTP_STATUS_ORDERS)."
  exit 0
else
  echo " FALLO en endpoint de negocio: $HTTP_STATUS_ORDERS"
  exit 1
fi
```

### Configuración real vs. educativa

Para que `deploy-staging` funcione, necesitas un clúster real.

- **Si tienes un clúster** (AKS, EKS, DigitalOcean, Minikube Tunnel):
  1. Obtén tu archivo `config` de Kubernetes.
  2. Ve a GitHub > Settings > Secrets > Actions.
  3. Crea un secreto `KUBE_CONFIG` y pega el contenido.
- **Si no tienes clúster:** añade el job comentado o estudia el código. El script sí puedes probarlo contra tu Docker Compose: `./scripts/smoke-test.sh http://localhost:8080`.

### Checklist final del proyecto

- [ ] **Clean Architecture:** Domain, Application, Infrastructure, API.
- [ ] **Patrones:** CQRS, Mediator, Repository, Domain Events.
- [ ] **Tecnología:** .NET 8/10, EF Core, RabbitMQ, SQL Server.
- [ ] **Calidad:** Unit Tests, Integration Tests.
- [ ] **DevOps:** Docker, Docker Compose, Kubernetes, GitHub Actions CI/CD.

---

## Anexo: Despliegue en Azure (AKS)

**Requisito:** cuenta de Azure activa (puede ser la suscripción gratuita) y Azure CLI instalado.

**Objetivo:** crear un clúster Kubernetes real en la nube y conectar el pipeline de CI/CD para que despliegue allí automáticamente.

### Fase 1: creación de la infraestructura

En lugar del portal web usamos la terminal: es más rápido, profesional y reproducible.

#### 1. Iniciar sesión y preparar el terreno

```bash
# 1. Login interactivo (se abrirá el navegador)
az login

# 2. Crear un Grupo de Recursos (una carpeta para agrupar todo lo del proyecto)
# Ubicación: westeurope (Holanda) suele ser barata y rápida para Europa.
az group create --name B2BOrders-RG --location westeurope
```

#### 2. Crear el clúster (AKS)

Clúster económico para desarrollo (1 nodo, máquina pequeña). Tiempo estimado: 5-10 minutos.

```bash
az aks create \
  --resource-group B2BOrders-RG \
  --name B2BOrders-Cluster \
  --node-count 1 \
  --node-vm-size Standard_B2s \
  --enable-managed-identity \
  --generate-ssh-keys
```

`Standard_B2s` es una máquina de bajo coste ideal para pruebas. En producción usaríamos al menos 3 nodos.

#### 3. Conectar tu ordenador al clúster

```bash
az aks get-credentials --resource-group B2BOrders-RG --name B2BOrders-Cluster
```

Verificación:

```bash
kubectl get nodes
# Deberías ver una línea con estado "Ready". ¡Ya estás en la nube!
```

#### 4. Instalar el Ingress Controller (Nginx)

AKS no trae un Ingress Controller por defecto. Necesitamos Nginx para que `api-ingress.yaml` funcione y nos asigne una IP pública.

```bash
kubectl apply -f https://raw.githubusercontent.com/kubernetes/ingress-nginx/controller-v1.8.2/deploy/static/provider/cloud/deploy.yaml
```

### Fase 2: conectar GitHub con Azure

Hacen falta dos llaves: una para que GitHub entre al clúster y otra para que el clúster descargue la imagen privada desde GitHub.

#### 1. Secreto `KUBE_CONFIG` (GitHub → AKS)

1. Obtén el contenido de tu configuración:
   - Bash/Mac: `cat ~/.kube/config`
   - PowerShell: `type $env:USERPROFILE\.kube\config`
2. Copia todo el contenido (desde `apiVersion` hasta el final).
3. Ve a tu repositorio > Settings > Secrets and variables > Actions.
4. Crea un secreto `KUBE_CONFIG` y pega el contenido.

#### 2. Secreto ImagePullSecret (AKS → GHCR)

1. Genera un Personal Access Token (Classic) en GitHub (Settings > Developer Settings > Tokens) con permiso `read:packages`.
2. Ejecuta en tu terminal (conectada a Azure):

```bash
# Sustituye TUS datos reales
kubectl create secret docker-registry ghcr-secret \
  --docker-server=ghcr.io \
  --docker-username=TU_USUARIO_GITHUB \
  --docker-password=TU_TOKEN_PERSONAL_GITHUB \
  --docker-email=tu@email.com
```

#### 3. Actualizar el manifiesto de despliegue

Archivo: `k8s/api-deployment.yaml`

```yaml
spec:
  template:
    spec:
      # AÑADIR ESTO (al mismo nivel que 'containers')
      imagePullSecrets:
        - name: ghcr-secret

      containers:
        - name: api
          image: ...
```

Haz commit y push de este cambio.

### Fase 3: despliegue y validación

1. Al hacer el push anterior, GitHub Actions se disparará.
2. Si todo va bien, el job `deploy-staging` terminará en verde.

#### Obtener la IP pública

```bash
kubectl get ingress
# Verás algo como:
# NAME               CLASS   HOSTS             ADDRESS      PORTS
# b2borders-ingress  nginx   b2borders.local   20.105.X.X   80
```

#### Prueba final

Como `b2borders.local` no existe en internet:

- **Opción A (archivo hosts):** añade `20.105.X.X b2borders.local` a tu `/etc/hosts`.
- **Opción B (curl directo):**

```bash
# Pedimos la salud de la API a la IP pública
curl -H "Host: b2borders.local" http://20.105.X.X/health/ready
```

### Fase 4: limpieza (¡IMPORTANTE!)

La nube cobra por minutos. Cuando termines, borra todo para evitar cargos inesperados.

```bash
# Esto borra el clúster, los discos, las IPs y todo lo contenido en el grupo.
az group delete --name B2BOrders-RG --yes --no-wait
```

### Troubleshooting Azure

| Error                                   | Solución                                                                                                                   |
| --------------------------------------- | -------------------------------------------------------------------------------------------------------------------------- |
| `ErrImagePull` / `ImagePullBackOff`     | El clúster no puede bajar la imagen. Revisa que creaste `ghcr-secret` y lo añadiste en `imagePullSecrets`.                 |
| Ingress Address vacío                   | La IP pública tarda unos minutos. Ejecuta `kubectl get svc -n ingress-nginx` para ver si el LoadBalancer tiene IP externa. |
| `The subscription is not registered...` | La primera vez puede que haya que registrar el proveedor: `az provider register --namespace Microsoft.ContainerService`.   |

---

## 15.4 Revisión de la plataforma y siguientes pasos

**Bloque 15: Proyecto Final**

**Objetivo:** recorrer la arquitectura completa, consolidar cómo interactúan las piezas (DDD, CQRS, K8s, CI/CD) y usar el proyecto como plantilla de referencia en la empresa.
