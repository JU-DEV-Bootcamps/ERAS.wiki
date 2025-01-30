Para generar un certificado autofirmado para un entorno local de desarrollo, ejecute el siguiente comando con OpenSSL:

```bash
openssl req -x509 -newkey rsa:4096 -keyout key.pem -out cert.pem -days 365 -nodes
```


Configurar SSL en .NET Usando Kestrel (ASP.NET Core)
Modifique el archivo appsettings.json para configurar el servidor Kestrel:


{
  "Kestrel": {
    "Endpoints": {
     
