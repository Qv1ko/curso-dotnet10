# Tema 16 - Diseño de sistemas distribuidos y seguridad en microservicios

## Índice

1. [Dominio e identificación de servicios](#1-dominio-e-identificación-de-servicios)
2. [El proyecto final: SuministraB2B](#2-el-proyecto-final-suministrab2b)
3. [Persistencia por servicio](#3-persistencia-por-servicio)
4. [Mensajería y coordinación de eventos](#4-mensajería-y-coordinación-de-eventos)
5. [Seguridad](#5-seguridad)
6. [Observabilidad](#6-observabilidad)
7. [Despliegue y CI/CD](#7-despliegue-y-cicd)
8. [Lista de comprobación del proyecto final](#8-lista-de-comprobación-del-proyecto-final)

---

## 1. Dominio e identificación de servicios

### 1.1. Bounded Contexts

El diseño de un sistema distribuido robusto empieza por comprender el dominio del negocio. En .NET 10, aplicar **Domain-Driven Design (DDD)** es fundamental para evitar un *monolito distribuido*.

El concepto central es el **Bounded Context** (contexto delimitado): un límite explícito dentro del cual un modelo de dominio es válido y tiene un lenguaje ubicuo consistente.

Un mismo concepto puede significar cosas distintas según el área. Por ejemplo, **Cliente**:

| Departamento | Qué le importa |
|---|---|
| Marketing | Perfil, preferencias y campañas |
| Facturación | Datos fiscales, métodos de pago y morosidad |

Unificarlos en un único modelo de datos genera acoplamiento y bloquea la autonomía de los equipos. Cada contexto delimitado se convierte en uno o varios microservicios, con su propio código, persistencia y ciclo de despliegue.

### 1.2. Identificación de microservicios

Una técnica muy extendida es el **Event Storming**: un taller en el que expertos del dominio y desarrolladores modelan los procesos a través de eventos de dominio (cosas que han ocurrido).

1. **Descubrir eventos:** por ejemplo, `PedidoCreado`, `PagoRechazado` o `StockReservado`.
2. **Identificar comandos y agregados:** qué acciones provocan los eventos y sobre qué entidades principales actúan.
3. **Agrupar en Bounded Contexts:** reunir agregados y eventos con un mismo lenguaje ubicuo y reglas cohesivas.
4. **Mapear a microservicios:** un servicio por contexto, o varios si el contexto requiere separación por escalabilidad.

### 1.3. Ejemplo: comercio electrónico B2B

Una plataforma donde las empresas compran suministros industriales, con catálogo amplio, carritos, pedidos con aprobaciones jerárquicas, inventario en varios almacenes y facturas a 30, 60 o 90 días.

| Microservicio | Responsabilidad | Agregados | Características |
|---|---|---|---|
| **Catálogo** | Productos, categorías, especificaciones y precios base | `Product`, `Category` | Muchas lecturas, búsqueda de texto completo, datos poco estructurados |
| **Ventas** | Carrito, creación del pedido y flujo de aprobación | `Order`, `ShoppingCart` | Alta criticidad transaccional, reglas complejas (descuentos por volumen, límites de crédito) |
| **Inventario** | Stock físico y reservas de mercancía | `StockItem`, `Warehouse` | Alta concurrencia, consistencia fuerte para evitar sobreventas |
| **Facturación** | Facturas, cobros y condiciones de pago | `Invoice`, `Payment` | Pasarelas de pago, documentos legales, procesos batch mensuales |

Gracias a esta separación, añadir un atributo a los productos no afecta a la base de datos ni al código de Facturación.

---

## 2. El proyecto final: SuministraB2B

El objetivo es diseñar y construir la base de la plataforma aplicando lo visto en el curso.

### 2.1. Decisiones de arquitectura

| Pieza | Decisión | Temas |
|---|---|---|
| Límites de servicio | Catálogo, Ventas, Inventario y Facturación, cada uno con su base de datos | 3, 4 y 5 |
| Entrada pública | API Gateway con YARP; JWT validado en el gateway y en cada servicio | 6 y 12 |
| Persistencia | Ventas e Inventario: EF Core 10 sobre SQL Server (escrituras) y Dapper (consultas). Catálogo: MongoDB | 8 y 9 |
| Coordinación | Coreografía con eventos de integración en RabbitMQ, Outbox y consumidores idempotentes | 7 y 10 |
| Resiliencia | Manejador estándar en llamadas HTTP; caché híbrida en Catálogo | 13 |
| Observabilidad | OpenTelemetry con OTLP y un nombre de servicio por microservicio | 11 |
| Entrega | Imagen y pipeline por servicio; Kubernetes con sondas y estrategia controlada | 14 y 15 |

**Flujo principal de extremo a extremo:** el cliente confirma un pedido en Ventas, que publica `PedidoConfirmado`. Al recibirlo, Inventario reserva el stock y Facturación prepara la factura. Ningún servicio consulta la base de datos de otro.

### 2.2. Estructura de la solución

Es un monorepo con una carpeta por servicio. Cada servicio tiene su proyecto, imagen y pipeline, y se despliega por separado.

```text
SuministraB2B/
├── SuministraB2B.slnx
├── Directory.Build.props        # propiedades comunes (TreatWarningsAsErrors, lock files...)
├── Directory.Packages.props     # versiones centralizadas de los paquetes NuGet
├── .github/workflows/
│   ├── ventas.yml               # un workflow por servicio
│   └── inventario.yml
├── src/
│   ├── SuministraB2B.AppHost/          # orquestación local con Aspire
│   ├── SuministraB2B.ServiceDefaults/  # telemetría, salud, resiliencia
│   ├── SuministraB2B.Contratos/        # eventos de integración (solo tipos simples)
│   ├── SuministraB2B.Gateway/          # YARP
│   ├── SuministraB2B.Catalogo.Api/
│   ├── SuministraB2B.Ventas.Api/
│   ├── SuministraB2B.Inventario.Api/
│   └── SuministraB2B.Facturacion.Api/
├── tests/
│   ├── SuministraB2B.Ventas.Tests/
│   └── SuministraB2B.Inventario.Tests/
└── deploy/k8s/                  # manifiestos por servicio (Tema 14)
```

**Reglas de dependencia:**

- Un servicio nunca referencia el proyecto de otro. Solo se comparten `Contratos` (eventos de integración) y `ServiceDefaults` (configuración técnica, sin lógica de negocio).
- `Contratos` no depende del dominio: contiene records con tipos simples y la versión en el nombre. Con repositorios separados, se publicaría como paquete NuGet versionado.
- `AppHost` referencia todos los servicios, pero solo sirve para desarrollo local y para describir la aplicación. No se despliega.

### 2.3. Entorno local con Aspire

Aspire (antes .NET Aspire) permite describir en C# la infraestructura y los servicios. Al ejecutar el AppHost, arranca los contenedores, lanza los proyectos, inyecta conexiones y direcciones y abre un panel con logs, trazas y métricas.

**Requisitos y creación:**

- Docker Desktop (o un motor compatible) en ejecución.
- La CLI de Aspire:

  ```bash
  # macOS y Linux
  curl -sSL https://aspire.dev/install.sh | bash
  ```

  ```powershell
  # Windows
  irm https://aspire.dev/install.ps1 | iex
  ```

- Las plantillas:

  ```bash
  dotnet new install Aspire.ProjectTemplates
  dotnet new aspire-apphost -n SuministraB2B.AppHost
  dotnet new aspire-servicedefaults -n SuministraB2B.ServiceDefaults
  ```

- En el AppHost, los paquetes `Aspire.Hosting.SqlServer`, `Aspire.Hosting.MongoDB` y `Aspire.Hosting.RabbitMQ`, y una referencia a cada servicio.
- Se ejecuta con `aspire run` desde la carpeta de la solución.

**`AppHost.cs`**

```csharp
var builder = DistributedApplication.CreateBuilder(args);

// Infraestructura (contenedores locales)
var sql = builder.AddSqlServer("sql").WithDataVolume();
var ventasDb = sql.AddDatabase("ventasdb");
var inventarioDb = sql.AddDatabase("inventariodb");
var catalogoDb = builder.AddMongoDB("mongo").AddDatabase("catalogodb");
var mensajeria = builder.AddRabbitMQ("mensajeria").WithManagementPlugin();

// Microservicios: cada uno recibe solo las dependencias que le pertenecen
var catalogo = builder.AddProject<Projects.SuministraB2B_Catalogo_Api>("catalogo")
    .WithReference(catalogoDb).WaitFor(catalogoDb);

var ventas = builder.AddProject<Projects.SuministraB2B_Ventas_Api>("ventas")
    .WithReference(ventasDb).WaitFor(ventasDb)
    .WithReference(mensajeria).WaitFor(mensajeria);

var inventario = builder.AddProject<Projects.SuministraB2B_Inventario_Api>("inventario")
    .WithReference(inventarioDb).WaitFor(inventarioDb)
    .WithReference(mensajeria).WaitFor(mensajeria);

// Punto de entrada público
builder.AddProject<Projects.SuministraB2B_Gateway>("gateway")
    .WithReference(catalogo)
    .WithReference(ventas)
    .WithReference(inventario)
    .WithExternalHttpEndpoints();

builder.Build().Run();
```

**Cómo se lee:**

- `AddSqlServer`, `AddMongoDB` y `AddRabbitMQ` declaran contenedores; `AddDatabase` declara una base de datos en el servidor.
- `WithDataVolume()` conserva los datos entre ejecuciones y `WithManagementPlugin()` activa la consola web de RabbitMQ.
- `AddProject<Projects.X>("nombre")` añade un proyecto referenciado. El tipo lo genera el SDK cambiando los puntos del nombre por guiones bajos.
- `WithReference(recurso)` inyecta la conexión: cadena de conexión para bases de datos y broker (`GetConnectionString("ventasdb")`), y descubrimiento de servicios para otros proyectos (`https+http://ventas`).
- `WaitFor(recurso)` retrasa el arranque hasta que el recurso está listo.
- `WithExternalHttpEndpoints()` marca el gateway como único punto accesible desde fuera.

Como cada servicio recibe solo sus dependencias, la regla «cada servicio es dueño de sus datos» queda reflejada en el código. Sin Aspire, la alternativa es un `compose.yaml` con variables equivalentes (`ConnectionStrings__ventasdb=...`).

---

## 3. Persistencia por servicio

### 3.1. Criterios de selección

Cada servicio es **dueño exclusivo de sus datos**: ningún otro accede a su base de datos, y la comunicación se hace por API o mensajería. Esto permite la **persistencia políglota**, es decir, elegir la tecnología que mejor se adapte a cada contexto. Una base relacional compartida acoplaría esquemas y despliegues.

| Criterio | Pregunta |
|---|---|
| Naturaleza de los datos | ¿Estructurados, semiestructurados o grafos? |
| Patrones de acceso | ¿Más lecturas que escrituras? ¿Búsquedas complejas? |
| Consistencia | ¿Transacciones ACID o consistencia eventual? |

En .NET 10 se dispone de **EF Core 10** (SQL Server, PostgreSQL), **drivers NoSQL** (MongoDB, Cosmos DB) y micro-ORMs como **Dapper**.

La persistencia se configura en la inyección de dependencias de cada servicio. Con CQRS es habitual usar EF Core para los comandos (protegen la integridad del agregado) y Dapper para las consultas (DTO planos sin seguimiento de cambios).

### 3.2. Ventas: EF Core 10 y Dapper

**Paquetes:** `Microsoft.EntityFrameworkCore.SqlServer`, `Dapper` y `Microsoft.Data.SqlClient`.

Ventas requiere ACID: el pedido, sus líneas y el mensaje de Outbox se guardan de forma atómica.

```csharp
// Program.cs del microservicio de Ventas
builder.Services.AddDbContext<VentasDbContext>(options =>
    options.UseSqlServer(builder.Configuration.GetConnectionString("ventasdb"),
        sql => sql.EnableRetryOnFailure(
            maxRetryCount: 3,
            maxRetryDelay: TimeSpan.FromSeconds(10),
            errorNumbersToAdd: null)));

builder.Services.AddSingleton<ConsultasPedidos>();
```

Para las lecturas (listado de pedidos del panel del cliente) se usa Dapper:

```csharp
using Dapper;
using Microsoft.Data.SqlClient;

public sealed record ResumenPedido(Guid Id, DateTime Fecha, decimal Importe, EstadoPedido Estado);

public sealed class ConsultasPedidos(IConfiguration configuration)
{
    private readonly string _cadena = configuration.GetConnectionString("ventasdb")
        ?? throw new InvalidOperationException("Falta la cadena de conexión 'ventasdb'.");

    public async Task<IEnumerable<ResumenPedido>> DeClienteAsync(Guid clienteId, CancellationToken ct)
    {
        await using var conexion = new SqlConnection(_cadena);

        const string sql = """
            SELECT Id, Fecha, Importe, Estado
            FROM Pedidos
            WHERE ClienteId = @clienteId
            ORDER BY Fecha DESC
            """;

        // Dapper mapea cada fila al record; la columna entera Estado se convierte al enum
        return await conexion.QueryAsync<ResumenPedido>(
            new CommandDefinition(sql, new { clienteId }, cancellationToken: ct));
    }
}
```

La consulta es parametrizada y recibe el token de cancelación mediante `CommandDefinition`. La clase puede ser singleton porque no guarda conexiones: abre una por consulta y el pool de `SqlClient` las reutiliza.

### 3.3. Catálogo: MongoDB

**Paquete:** `MongoDB.Driver`.

Los productos tienen atributos dinámicos (un ordenador tiene RAM y CPU; una silla, material y dimensiones). Un esquema relacional obligaría a tablas EAV (Entidad-Atributo-Valor) difíciles de consultar.

```csharp
using MongoDB.Driver;

// Program.cs del microservicio de Catálogo
// La cadena "catalogodb" que inyecta el AppHost incluye el nombre de la base de datos
var cadena = builder.Configuration.GetConnectionString("catalogodb")
    ?? throw new InvalidOperationException("Falta la cadena de conexión 'catalogodb'.");
var url = MongoUrl.Create(cadena);

// MongoClient es seguro entre hilos y debe ser único en la aplicación
builder.Services.AddSingleton<IMongoClient>(new MongoClient(url));
builder.Services.AddSingleton(sp =>
    sp.GetRequiredService<IMongoClient>().GetDatabase(url.DatabaseName));
```

Así, un cambio en el almacenamiento de un servicio no obliga a cambiar los demás.

---

## 4. Mensajería y coordinación de eventos

### 4.1. Coreografía frente a orquestación

Las transacciones distribuidas (como 2PC) están fuertemente desaconsejadas por su impacto en disponibilidad y rendimiento. En su lugar se usa **consistencia eventual** con mensajería asíncrona (RabbitMQ, Azure Service Bus o Apache Kafka).

| Patrón | Funcionamiento | Cuándo usarlo |
|---|---|---|
| **Orquestación** | Un servicio central envía comandos y espera respuestas | Pasos condicionales, compensaciones y sagas complejas |
| **Coreografía** | Cada servicio reacciona a los eventos sin controlador central | Flujos sencillos con bajo acoplamiento |

El flujo *pedido confirmado → reservar stock → preparar factura* no tiene pasos condicionales, así que se resuelve por **coreografía**.

### 4.2. Eventos de dominio y de integración

| Tipo | Alcance | Características |
|---|---|---|
| **De dominio** | Dentro de un Bounded Context, en memoria | Actualizan agregados o disparan efectos locales |
| **De integración** | Hacia el exterior, a través de un broker | Contrato público estable y versionado, con tipos simples y sin exponer el modelo interno |

> **Nota:** MediatR se distribuye con licencia comercial desde la versión 13.

Guardar en la base de datos y publicar el evento deben ser **atómicos**: si se guarda el pedido pero falla la publicación, el sistema queda inconsistente. Se resuelve con el **patrón Outbox**, cuya implementación completa se estudió en el Tema 7.

### 4.3. Ejemplo: del evento de dominio al Outbox

#### Paso 1. Contratos compartidos

Resolver el tipo con `Type.GetType(GetType().Name)` es frágil: sin nombre completo y ensamblado devuelve `null`, y cualquier cambio de nombre rompe a los consumidores. Es mejor un **nombre estable de contrato** y un registro que lo traduzca al tipo.

```csharp
namespace SuministraB2B.Contratos;

// Contratos públicos: solo tipos simples, versionados en el nombre
public sealed record LineaPedidoV1(string ProductoId, int Cantidad);

public sealed record PedidoConfirmadoV1(
    Guid PedidoId,
    Guid ClienteId,
    decimal Importe,
    IReadOnlyList<LineaPedidoV1> Lineas,
    DateTime OcurridoEn);

public static class CatalogoEventos
{
    // Nombre estable del contrato (viaja en el mensaje) -> tipo .NET (no viaja)
    public static readonly IReadOnlyDictionary<string, Type> Tipos = new Dictionary<string, Type>
    {
        ["ventas.pedido-confirmado.v1"] = typeof(PedidoConfirmadoV1)
    };

    public static string NombreDe<T>() => Tipos.Single(par => par.Value == typeof(T)).Key;
}
```

El publicador escribe el nombre en la propiedad `Type` del mensaje. El consumidor lo resuelve con `CatalogoEventos.Tipos.TryGetValue(tipo, out var clr)` y deserializa con `JsonSerializer.Deserialize(cuerpo, clr)`. Un nombre no registrado se envía a la cola de mensajes fallidos.

#### Paso 2. El agregado registra eventos de dominio

```csharp
public interface IEventoDominio;

public abstract class Entidad
{
    private readonly List<IEventoDominio> _eventos = [];
    public IReadOnlyCollection<IEventoDominio> EventosDominio => _eventos;
    protected void AgregarEvento(IEventoDominio evento) => _eventos.Add(evento);
    public void LimpiarEventos() => _eventos.Clear();
}

public sealed record PedidoConfirmado(Pedido Pedido) : IEventoDominio;

public enum EstadoPedido { Borrador, Confirmado, Aprobado }

public class Pedido : Entidad
{
    public Guid Id { get; private set; } = Guid.NewGuid();
    public Guid ClienteId { get; private set; }
    public decimal Importe { get; private set; }
    public DateTime Fecha { get; private set; } = DateTime.UtcNow;
    public EstadoPedido Estado { get; private set; }
    public List<LineaPedido> Lineas { get; private set; } = [];

    public void Confirmar()
    {
        Estado = EstadoPedido.Confirmado;
        AgregarEvento(new PedidoConfirmado(this));
    }

    public void Aprobar() => Estado = EstadoPedido.Aprobado;
}

public class LineaPedido
{
    public int Id { get; private set; }
    public string ProductoId { get; private set; } = "";
    public int Cantidad { get; private set; }
}

// Misma estructura que en el Tema 7
public class MensajeOutbox
{
    public Guid Id { get; set; }
    public string Tipo { get; set; } = "";
    public string Contenido { get; set; } = "";
    public DateTime OcurridoEn { get; set; }
    public DateTime? ProcesadoEn { get; set; }
}
```

#### Paso 3. El DbContext convierte los eventos en mensajes de Outbox

```csharp
using System.Text.Json;
using Microsoft.EntityFrameworkCore;
using SuministraB2B.Contratos;

public class VentasDbContext(DbContextOptions<VentasDbContext> options) : DbContext(options)
{
    public DbSet<Pedido> Pedidos => Set<Pedido>();
    public DbSet<MensajeOutbox> Outbox => Set<MensajeOutbox>();

    protected override void OnModelCreating(ModelBuilder modelBuilder)
    {
        modelBuilder.Entity<Pedido>().Property(p => p.Importe).HasPrecision(18, 2);
        modelBuilder.Entity<Pedido>().Ignore(p => p.EventosDominio);
    }

    public override async Task<int> SaveChangesAsync(CancellationToken cancellationToken = default)
    {
        // Entidades con eventos pendientes
        var entidades = ChangeTracker.Entries<Entidad>()
            .Select(e => e.Entity)
            .Where(e => e.EventosDominio.Count > 0)
            .ToList();

        foreach (var entidad in entidades)
        {
            foreach (var evento in entidad.EventosDominio)
            {
                if (evento is PedidoConfirmado { Pedido: var p })
                {
                    var integracion = new PedidoConfirmadoV1(p.Id, p.ClienteId, p.Importe,
                        p.Lineas.Select(l => new LineaPedidoV1(l.ProductoId, l.Cantidad)).ToList(),
                        DateTime.UtcNow);

                    Outbox.Add(new MensajeOutbox
                    {
                        Id = Guid.NewGuid(), // se publicará como MessageId
                        Tipo = CatalogoEventos.NombreDe<PedidoConfirmadoV1>(),
                        Contenido = JsonSerializer.Serialize(integracion),
                        OcurridoEn = integracion.OcurridoEn
                    });
                }
            }

            entidad.LimpiarEventos(); // cada evento se convierte una sola vez
        }

        // Pedido y mensajes de Outbox en la misma transacción
        return await base.SaveChangesAsync(cancellationToken);
    }
}
```

**Puntos clave:**

- Limpiar los eventos evita mensajes duplicados si se llama dos veces a `SaveChangesAsync`. Los mensajes ya añadidos siguen en el `ChangeTracker`, así que se guardan al reintentar con el mismo contexto.
- `evento is PedidoConfirmado { Pedido: var p }` comprueba el tipo y extrae el agregado en una expresión.
- `Ignore(p => p.EventosDominio)` indica que la lista no es una columna ni una relación.

#### Paso 4. Publicación y consumo

- **Publicador:** el `PublicadorOutbox` del Tema 7 sirve sin cambios (`PeriodicTimer`, confirmaciones del broker y `MessageId` igual al `Id`). Crea un ámbito por vuelta con `IServiceScopeFactory`, porque un `BackgroundService` es singleton y el `DbContext` es scoped. Con varias réplicas, o solo una publica o se bloquean las filas leídas. Los mensajes publicados se eliminan periódicamente.
- **Consumidores (Inventario y Facturación):** son idempotentes. Registran el `MessageId` en la misma transacción que el efecto y descartan repetidos, porque el Outbox garantiza entrega *al menos una vez*. Los errores se capturan (reintento limitado y después cola de fallidos) y nunca detienen el host.
- **Bibliotecas:** MassTransit ofrece Outbox para EF Core (`AddEntityFrameworkOutbox`), pero los reintentos de consumo deben configurarse (`UseMessageRetry`). Desde la versión 9 tiene licencia comercial.

---

## 5. Seguridad

### 5.1. Zero Trust y API Gateway

En un sistema distribuido la superficie de ataque se multiplica. **Zero Trust** significa no confiar en ninguna petición por defecto, aunque proceda de la red interna.

El **API Gateway** es el único punto de entrada público y se encarga de:

- Terminación TLS.
- Validación inicial de los tokens de acceso.
- Limitación de peticiones (*rate limiting*) y protección frente a abusos.
- Enrutamiento a los servicios internos.

En .NET la opción habitual es **YARP** (`Yarp.ReverseProxy`). Con Aspire, `Microsoft.Extensions.ServiceDiscovery.Yarp` permite enrutar a nombres de servicio:

```csharp
var builder = WebApplication.CreateBuilder(args);
builder.AddServiceDefaults(); // telemetría, salud y descubrimiento de servicios

builder.Services.AddReverseProxy()
    .LoadFromConfig(builder.Configuration.GetSection("ReverseProxy")) // rutas y clústeres
    .AddServiceDiscoveryDestinationResolver(); // resuelve "https+http://ventas"

var app = builder.Build();
app.MapDefaultEndpoints();
app.MapReverseProxy();
app.Run();
```

Detrás del gateway, el tráfico entre servicios debería usar **mTLS**, normalmente gestionado por un *service mesh* (Istio o Linkerd) sin que el código maneje certificados.

### 5.2. Autenticación centralizada

Se delega en un proveedor de identidad (IdP) con **OpenID Connect** y **OAuth 2.0**: Microsoft Entra ID, Keycloak o Duende IdentityServer (este requiere licencia comercial salvo en lo que cubre su edición gratuita).

1. El cliente se autentica en el IdP y obtiene un token de acceso JWT.
2. Envía `Authorization: Bearer <token>` al gateway.
3. El gateway valida firma, emisor y caducidad, y rechaza lo no válido.
4. Reenvía la petición al servicio con el JWT original.
5. El servicio vuelve a validar el token con su propia audiencia y aplica la autorización según los claims.

### 5.3. Ejemplo: JWT, políticas y autorización por recursos

**Paquete:** `Microsoft.AspNetCore.Authentication.JwtBearer`.

#### Paso 1. Autenticación JWT

```csharp
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options =>
    {
        // URL del IdP: el middleware descarga su configuración y sus claves públicas
        options.Authority = builder.Configuration["Identity:Authority"];
        // Audiencia esperada: el identificador de este microservicio
        options.Audience = builder.Configuration["Identity:Audience"];
        // Conserva los nombres de claim tal como vienen en el token
        options.MapInboundClaims = false;
        options.TokenValidationParameters.RoleClaimType = "roles";
        options.TokenValidationParameters.NameClaimType = "name";
        // Margen de reloj entre servidores (por defecto, 5 minutos)
        options.TokenValidationParameters.ClockSkew = TimeSpan.FromSeconds(30);
    });
```

La validación de emisor, audiencia, caducidad y firma está activada por defecto. `RoleClaimType` debe coincidir con el claim de roles que emite el IdP (Entra ID usa `roles`).

#### Paso 2. Políticas de autorización

Los roles sirven para reglas simples y las políticas permiten nombrar y combinar requisitos. Si la decisión depende del dato concreto (el importe del pedido), se usa **autorización basada en recursos**.

```csharp
using System.Globalization;
using Microsoft.AspNetCore.Authorization;

public sealed class LimiteAprobacionRequirement : IAuthorizationRequirement;

// Compara el límite de aprobación del usuario con el importe del pedido
public sealed class LimiteAprobacionHandler
    : AuthorizationHandler<LimiteAprobacionRequirement, Pedido>
{
    protected override Task HandleRequirementAsync(
        AuthorizationHandlerContext context, LimiteAprobacionRequirement requirement, Pedido pedido)
    {
        var claim = context.User.FindFirst("limite_aprobacion");

        if (claim is not null
            && decimal.TryParse(claim.Value, NumberStyles.Number,
                CultureInfo.InvariantCulture, out var limite)
            && pedido.Importe <= limite)
        {
            context.Succeed(requirement);
        }

        return Task.CompletedTask; // sin Succeed, el requisito no se cumple
    }
}
```

**Registro:**

```csharp
builder.Services.AddAuthorizationBuilder()
    // Por defecto, todo endpoint exige usuario autenticado
    .SetFallbackPolicy(new AuthorizationPolicyBuilder().RequireAuthenticatedUser().Build())
    .AddPolicy("GestorVentas", policy => policy.RequireRole("Manager", "Administrator"))
    .AddPolicy("PuedeAprobarPedido", policy =>
        policy.AddRequirements(new LimiteAprobacionRequirement()));

builder.Services.AddSingleton<IAuthorizationHandler, LimiteAprobacionHandler>();
```

#### Paso 3. Aplicación en el endpoint

```csharp
app.UseAuthentication();
app.UseAuthorization();

app.MapPost("/api/v1/pedidos/{id:guid}/aprobar",
    async (Guid id, ClaimsPrincipal user, IAuthorizationService autorizacion,
           VentasDbContext db, CancellationToken ct) =>
    {
        var pedido = await db.Pedidos.FindAsync([id], ct);
        if (pedido is null) return Results.NotFound();

        // Autorización sobre el recurso ya cargado
        var resultado = await autorizacion.AuthorizeAsync(user, pedido, "PuedeAprobarPedido");
        if (!resultado.Succeeded) return Results.Forbid();

        pedido.Aprobar();
        await db.SaveChangesAsync(ct);
        return Results.NoContent();
    })
    .RequireAuthorization("GestorVentas"); // primero, el rol
```

| Situación | Respuesta |
|---|---|
| Sin token válido | 401 |
| Sin el rol requerido | 403 (política del endpoint) |
| Con rol, pero límite inferior al importe | 403 (`Results.Forbid()`) |
| Todo correcto | 204 |

---

## 6. Observabilidad

### 6.1. Trazas distribuidas

Una sola acción del usuario puede desencadenar muchas peticiones y mensajes, y revisar logs aislados es lento y poco fiable. La observabilidad se apoya en **logs, métricas y trazas**. La trazabilidad distribuida los une mediante un **Trace ID** que se genera en la entrada y se propaga.

- .NET 10 usa **W3C Trace Context** (`traceparent` y `tracestate`).
- `HttpClient` añade las cabeceras y ASP.NET Core las lee.
- RabbitMQ.Client 7 crea actividades y propaga el contexto; basta con suscribirse a `RabbitMQ.Client.*`.
- No conviene inventar cabeceras de correlación propias: rompen la correlación con las herramientas estándar.

### 6.2. Logs estructurados y métricas

**OpenTelemetry** instrumenta y exporta telemetría con una API neutral (Application Insights, Datadog, Jaeger, Prometheus...) mediante el protocolo **OTLP**.

Los logs deben ser estructurados:

```text
Texto plano:   "El usuario 123 compró el producto 456"
Estructurado:  "El usuario {UsuarioId} compró {ProductoId}"
```

La clave es la uniformidad: la configuración vive en `ServiceDefaults` y cada servicio la activa con `builder.AddServiceDefaults()`.

### 6.3. Ejemplo: configuración común de OpenTelemetry

**Paquetes:** `OpenTelemetry.Extensions.Hosting`, `OpenTelemetry.Instrumentation.AspNetCore`, `OpenTelemetry.Instrumentation.Http`, `OpenTelemetry.Instrumentation.SqlClient` (solo con SQL Server) y `OpenTelemetry.Exporter.OpenTelemetryProtocol`.

```csharp
using OpenTelemetry;
using OpenTelemetry.Metrics;
using OpenTelemetry.Resources;
using OpenTelemetry.Trace;

builder.Services.AddOpenTelemetry()
    // Nombre con el que el servicio aparece en los paneles: el del proyecto
    .ConfigureResource(resource => resource.AddService(builder.Environment.ApplicationName))
    .WithTracing(tracing => tracing
        .AddAspNetCoreInstrumentation(o =>
            o.Filter = ctx => !ctx.Request.Path.StartsWithSegments("/health")) // sin ruido de sondas
        .AddHttpClientInstrumentation()   // llamadas HTTP salientes
        .AddSqlClientInstrumentation()    // consultas a SQL Server
        .AddSource("RabbitMQ.Client.*")   // publicación y consumo de mensajes
        .AddSource(builder.Environment.ApplicationName)) // actividades propias
    .WithMetrics(metrics => metrics
        .AddAspNetCoreInstrumentation()   // http.server.request.duration, etc.
        .AddHttpClientInstrumentation()
        .AddMeter("System.Runtime"))      // métricas del runtime (desde .NET 9)
    .WithLogging()                        // los logs de ILogger también salen
    .UseOtlpExporter();                   // un único exportador para las tres señales
```

`UseOtlpExporter()` toma el destino de `OTEL_EXPORTER_OTLP_ENDPOINT`. Aspire la rellena en local; en Kubernetes se define en el Deployment apuntando al OpenTelemetry Collector. Desde .NET 9 no hace falta `OpenTelemetry.Instrumentation.Runtime`.

#### Enriquecimiento con datos de negocio

Las etiquetas permiten buscar trazas por datos del dominio:

```csharp
using System.Diagnostics;

app.MapPost("/api/v1/pedidos/{id:guid}/confirmar",
    async (Guid id, VentasDbContext db, CancellationToken ct) =>
    {
        var pedido = await db.Pedidos.FindAsync([id], ct);
        if (pedido is null) return Results.NotFound();

        var actividad = Activity.Current; // la traza de la petición en curso
        actividad?.SetTag("negocio.cliente_id", pedido.ClienteId);
        actividad?.SetTag("negocio.importe", pedido.Importe);

        if (pedido.Importe > 50_000m)
        {
            actividad?.AddEvent(new ActivityEvent("PedidoDeImporteAlto"));
        }

        pedido.Confirmar();
        await db.SaveChangesAsync(ct);
        return Results.NoContent();
    });
```

Ante un error, el equipo busca el `TraceId` y ve el recorrido completo: gateway, Ventas, consulta SQL, publicación y consumo en Inventario, con sus logs.

---

## 7. Despliegue y CI/CD

### 7.1. Diseño de pipelines

Cada servicio debe construirse y desplegarse por separado. En un monorepo, hay un workflow por servicio que se dispara al cambiar sus ficheros o los compartidos (`Contratos`, `ServiceDefaults` y propiedades comunes).

1. **CI:** restauración con ficheros de bloqueo, compilación sin advertencias, pruebas y cobertura.
2. **Artefacto:** imagen del servicio, versionada y publicada en el registro.
3. **Despliegue:** actualización del Deployment o Rollout con una estrategia controlada.

### 7.2. Estrategias de despliegue en Kubernetes

| Servicio | Estrategia razonable | Motivo |
|---|---|---|
| Catálogo | Rolling Update | Cambios frecuentes y de bajo riesgo; las versiones conviven |
| Ventas | Canary con análisis de métricas | Tráfico alto y reglas difíciles de probar fuera de producción |
| Facturación | Blue-Green | Vuelta atrás en segundos y capacidad para duplicar |

En todos los casos, los cambios de esquema y de contratos deben ser **compatibles hacia atrás**, porque conviven dos versiones.

### 7.3. Ejemplo: pipeline y Dockerfile de Ventas

El workflow restaura, compila y prueba el proyecto de pruebas de Ventas, que arrastra la API y los proyectos compartidos. No compila toda la solución porque incluye el AppHost, que no se despliega y exige la CLI de Aspire.

```yaml
name: Ventas

on:
  push:
    branches: [ "main" ]
    paths:
      - 'src/SuministraB2B.Ventas.Api/**'
      - 'src/SuministraB2B.Contratos/**'
      - 'src/SuministraB2B.ServiceDefaults/**'
      - 'tests/SuministraB2B.Ventas.Tests/**'
      - 'Directory.*.props'
      - '.github/workflows/ventas.yml'
  pull_request:
    branches: [ "main" ]
    paths:
      - 'src/SuministraB2B.Ventas.Api/**'
      - 'src/SuministraB2B.Contratos/**'
      - 'src/SuministraB2B.ServiceDefaults/**'
      - 'tests/SuministraB2B.Ventas.Tests/**'
      - 'Directory.*.props'
      - '.github/workflows/ventas.yml'

permissions:
  contents: read

jobs:
  build-and-test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v7
      - uses: actions/setup-dotnet@v6
        with:
          dotnet-version: '10.0.x'
      - run: dotnet restore tests/SuministraB2B.Ventas.Tests/SuministraB2B.Ventas.Tests.csproj --locked-mode
      - run: >
          dotnet build tests/SuministraB2B.Ventas.Tests/SuministraB2B.Ventas.Tests.csproj
          --configuration Release --no-restore -p:TreatWarningsAsErrors=true
      - run: >
          dotnet test tests/SuministraB2B.Ventas.Tests/SuministraB2B.Ventas.Tests.csproj
          --configuration Release --no-build
          --logger trx --results-directory ./TestResults --collect:"XPlat Code Coverage"

  # publish-image y el job de despliegue: como en el Tema 15,
  # con file: src/SuministraB2B.Ventas.Api/Dockerfile y la imagen suministrab2b/ventas
```

**Dockerfile** (`src/SuministraB2B.Ventas.Api/Dockerfile`, con el contexto en la raíz del repositorio):

```dockerfile
FROM mcr.microsoft.com/dotnet/sdk:10.0 AS build
ARG APP_VERSION=0.0.0
WORKDIR /src
COPY ["Directory.Build.props", "Directory.Packages.props", "./"]
COPY ["src/SuministraB2B.Ventas.Api/SuministraB2B.Ventas.Api.csproj", "src/SuministraB2B.Ventas.Api/"]
COPY ["src/SuministraB2B.Contratos/SuministraB2B.Contratos.csproj", "src/SuministraB2B.Contratos/"]
COPY ["src/SuministraB2B.ServiceDefaults/SuministraB2B.ServiceDefaults.csproj", "src/SuministraB2B.ServiceDefaults/"]
RUN dotnet restore "src/SuministraB2B.Ventas.Api/SuministraB2B.Ventas.Api.csproj"
COPY src/ src/
RUN dotnet publish "src/SuministraB2B.Ventas.Api/SuministraB2B.Ventas.Api.csproj" -c Release --no-restore \
    -o /app/publish /p:UseAppHost=false -p:Version=$APP_VERSION

FROM mcr.microsoft.com/dotnet/aspnet:10.0-noble-chiseled AS final
WORKDIR /app
EXPOSE 8080
COPY --from=build /app/publish .
USER $APP_UID
ENTRYPOINT ["dotnet", "SuministraB2B.Ventas.Api.dll"]
```

> **Sondas de salud:** `MapDefaultEndpoints()` de la plantilla solo publica `/health` y `/alive` en desarrollo. En producción hay que mapear explícitamente las rutas de las sondas, sin exponer detalles internos.

---

## 8. Lista de comprobación del proyecto final

| Área | Comprobación |
|---|---|
| Límites | Ningún servicio referencia el proyecto ni la base de datos de otro; solo comparten `Contratos` y `ServiceDefaults` |
| Datos | Persistencia justificada por la carga; consultas Dapper parametrizadas |
| Mensajería | Outbox con nombres de contrato estables; consumidores idempotentes con cola de fallidos |
| Seguridad | Gateway y servicios validan el JWT; autenticación por defecto; autorización por recursos para datos concretos |
| Resiliencia | Manejador HTTP estándar; sin `catch (Exception)` que oculte la cancelación |
| Observabilidad | Mismo `ServiceDefaults`; trazas HTTP y RabbitMQ con el mismo Trace ID |
| Contenedores | Imagen chiseled, usuario no root, puerto 8080, `.dockerignore` |
| Kubernetes | Sondas startup, liveness y readiness con endpoints separados; recursos declarados |
| Entrega | Workflow por servicio con filtros de rutas; imagen versionada; estrategia elegida por servicio |
| Local | `aspire run` levanta toda la plataforma y el panel muestra las trazas del flujo de pedido |
