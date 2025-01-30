
Para generar un certificado autofirmado para un entorno local de desarrollo, ejecute el siguiente comando con OpenSSL:

```bash
openssl req -x509 -newkey rsa:4096 -keyout key.pem -out cert.pem -days 365 -nodes

## Configurar SSL en .NET

### Usando Kestrel (ASP.NET Core)

1. Modifique el archivo `appsettings.json` para configurar el servidor Kestrel:

```json
"Kestrel": {
  "Endpoints": {
    "Https": {
      "Url": "https://localhost:5001",
      "Certificate": {
        "Path": "path/to/certificate.pfx",
        "Password": "your_password"
      }
    }
  }
}
