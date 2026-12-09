# Backend: ASP.NET Core + JwtBearer + Keycloak

Code templates referenced from [SKILL.md](../SKILL.md). Adjust namespaces and folder location to match the target project's conventions.

## Configuration

`appsettings.json`:

```json
{
  "Auth": {
    "ClientId": "<spa-client-id>",
    "MetadataAddress": "https://<keycloak-host>/realms/<realm-name>/.well-known/openid-configuration",
    "Audience": "<api-audience-or-client-id>"
  }
}
```

Ask whether the API audience should be configured or hardcoded. If hardcoded, omit `Audience` from this section and from `AuthOptions`, and assign the agreed API audience directly to `options.Audience` below. Do not disable audience validation.

## Options

```csharp
public class AuthOptions
{
    public static string SectionName => "Auth";

    public string ClientId { get; set; } = string.Empty;
    public string MetadataAddress { get; set; } = string.Empty;
    public string? Audience { get; set; }
}
```

`Audience` is only needed when the audience is configured. `ClientId` identifies the SPA and is not necessarily the API audience.

## Extension method

```csharp
using Microsoft.AspNetCore.Authentication;
using Microsoft.AspNetCore.Authentication.JwtBearer;
using Microsoft.IdentityModel.Tokens;

public static class AuthExtensions
{
    public static WebApplicationBuilder AddKeycloakAuthentication(this WebApplicationBuilder builder)
    {
        builder.Services.AddOptions<AuthOptions>().Bind(builder.Configuration.GetSection(AuthOptions.SectionName));
        var authOptions = builder.Configuration.GetSection(AuthOptions.SectionName).Get<AuthOptions>()
            ?? throw new InvalidOperationException("The Auth configuration section is required.");
        if (string.IsNullOrWhiteSpace(authOptions.ClientId) ||
            string.IsNullOrWhiteSpace(authOptions.MetadataAddress) ||
            string.IsNullOrWhiteSpace(authOptions.Audience))
        {
            throw new InvalidOperationException("Auth:ClientId, Auth:MetadataAddress and Auth:Audience are required.");
        }

        builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
            .AddJwtBearer(JwtBearerDefaults.AuthenticationScheme, options =>
            {
                options.RequireHttpsMetadata = true;
                options.SaveToken = true;
                options.MetadataAddress = authOptions.MetadataAddress;
                options.Audience = authOptions.Audience;
                options.TokenValidationParameters = new TokenValidationParameters
                {
                    ValidateIssuerSigningKey = true
                };
            });

        builder.Services.AddAuthorization();

        builder.Services.AddTransient<IClaimsTransformation, KeycloakClaimsTransformer>();

        return builder;
    }
}
```

The example uses a configured audience. For a hardcoded audience, remove `Audience` from `AuthOptions` and the configuration validation above, and replace `authOptions.Audience` with the agreed API audience literal. The metadata document supplies issuer and signing-key information; no separate `Authority` or `Issuer` option is needed. HTTPS metadata is required in every environment.

Wire it up in the entry point:

```csharp
builder.AddKeycloakAuthentication();
// ...
var app = builder.Build();
app.UseAuthentication();
app.UseAuthorization();
```

## Config endpoint

Exposes the public Keycloak config (url, realm, client id) so the frontend can bootstrap without duplicating it. Implement whichever way matches the project's existing endpoint style.

Use this helper in either endpoint:

```csharp
public static class KeycloakPublicConfig
{
    public static object FromOptions(AuthOptions options)
    {
        if (!Uri.TryCreate(options.MetadataAddress, UriKind.Absolute, out var metadataUrl))
        {
            throw new InvalidOperationException("Auth:MetadataAddress must be an absolute URI.");
        }

        var segments = metadataUrl.AbsolutePath.Split('/', StringSplitOptions.RemoveEmptyEntries);
        var realmsIndex = Array.IndexOf(segments, "realms");
        if (realmsIndex < 0 || realmsIndex + 1 >= segments.Length)
        {
            throw new InvalidOperationException("Auth:MetadataAddress must contain a realm after /realms/.");
        }

        return new
        {
            ClientId = options.ClientId,
            Realm = segments[realmsIndex + 1],
            Url = metadataUrl.GetLeftPart(UriPartial.Authority)
        };
    }
}
```

`Url` contains only the scheme, host, and optional port, as required by this contract. For Keycloak hosted under a path prefix (such as `/auth`), adapt the public URL contract to include that prefix so the Angular client can reach it.

Minimal API:

```csharp
using Microsoft.Extensions.Options;

public static class KeycloakConfigEndpoints
{
    public static RouteHandlerBuilder MapKeycloakConfigEndpoint(this WebApplication app)
    {
        return app.MapGet("api/keycloak-config", (IOptions<AuthOptions> authOptions) =>
            Results.Ok(KeycloakPublicConfig.FromOptions(authOptions.Value)))
            .AllowAnonymous();
    }
}
```

```csharp
app.MapKeycloakConfigEndpoint(); // call after app.UseAuthorization()
```

MVC controller:

```csharp
using Microsoft.Extensions.Options;

[ApiController]
[Route("api/keycloak-config")]
public class KeycloakConfigController(IOptions<AuthOptions> authOptions) : ControllerBase
{
    [HttpGet]
    [AllowAnonymous]
    public IActionResult Get()
    {
        return Ok(KeycloakPublicConfig.FromOptions(authOptions.Value));
    }
}
```

## Claims transformation

ASP.NET Core's role checks (`ClaimTypes.Role`, `[Authorize(Roles = ...)]`, `User.IsInRole(...)`) expect flat role claims. Keycloak emits roles nested inside `realm_access` and `resource_access` JSON claims, so they must be flattened once per request.

```csharp
using Microsoft.AspNetCore.Authentication;
using Newtonsoft.Json; // or System.Text.Json, keep consistent with the rest of the project
using System.Security.Claims;

public class KeycloakClaimsTransformer : IClaimsTransformation
{
    public Task<ClaimsPrincipal> TransformAsync(ClaimsPrincipal principal)
    {
        var identity = (ClaimsIdentity)principal.Identity;
        if (!identity.IsAuthenticated)
        {
            return Task.FromResult(principal);
        }

        // "realm_access": { "roles": ["role-a", "role-b"] }
        var realmAccessClaim = identity.FindFirst("realm_access");
        if (realmAccessClaim is not null)
        {
            var realmAccess = JsonConvert.DeserializeObject<Dictionary<string, string[]>>(realmAccessClaim.Value);
            foreach (var role in realmAccess.GetValueOrDefault("roles") ?? [])
            {
                identity.AddClaim(new Claim(ClaimTypes.Role, role));
            }
        }

        // "resource_access": { "<client-id>": { "roles": ["role-a"] } }
        var resourceAccessClaim = identity.FindFirst("resource_access");
        if (resourceAccessClaim is not null)
        {
            var resourceAccess = JsonConvert.DeserializeObject<Dictionary<string, Dictionary<string, string[]>>>(resourceAccessClaim.Value);
            foreach (var (resource, resourceRoles) in resourceAccess)
            {
                foreach (var role in resourceRoles.GetValueOrDefault("roles") ?? [])
                {
                    identity.AddClaim(new Claim(ClaimTypes.Role, $"{resource}:{role}"));
                }
            }
        }

        return Task.FromResult(principal);
    }
}
```

## Current user helper (optional)

Keep this minimal — only add helpers the project actually needs.

```csharp
using System.Security.Claims;

public interface ICurrentUser
{
    string GetUserId();
    string GetEmail();
    bool IsInRole(string role);
}

public sealed class CurrentUser(IHttpContextAccessor httpContextAccessor) : ICurrentUser
{
    private ClaimsPrincipal User => httpContextAccessor.HttpContext?.User;

    public string GetUserId() => User?.FindFirst(ClaimTypes.NameIdentifier)?.Value ?? User?.FindFirstValue("sub");
    public string GetEmail() => User?.FindFirst(ClaimTypes.Email)?.Value;
    public bool IsInRole(string role) => User?.IsInRole(role) ?? false;
}
```

Custom authorization requirements/handlers are project-specific — implement them alongside the domain, not as part of this generic setup.
