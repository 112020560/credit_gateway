# CreditApiGateway

A minimal YARP reverse-proxy gateway built with ASP.NET Core (.NET 10).

## Requirements

- .NET 10 SDK
- Backend service running on `http://localhost:5156` (required; the gateway forwards all requests to this backend)

## Running the Gateway

```bash
dotnet run --project src/CreditApiGateway
```

The gateway starts on `http://localhost:5085` (and `https://localhost:7075`).

## Endpoints

- **API Documentation UI**: `http://localhost:5085/scalar/v1` — Scalar documentation interface
- **OpenAPI Spec**: `http://localhost:5085/swagger/v1/swagger.json` — OpenAPI specification (proxied from backend)

All other requests are forwarded to the backend at `http://localhost:5156`.
