# tokin-users

Lista de **huellas (SHA-256)** de los emails autorizados para la extensión **Tokin AutoPedido**.

La extensión lee este archivo (solo lectura) para saber qué emails pueden usarla:
hashea el email de la sesión y compara contra esta lista. Los emails en claro **no** están publicados.

Para dar/quitar acceso, el administrador:
1. Calcula el hash del email:
   - **Windows (PowerShell):**
     ```powershell
     -join ([System.Security.Cryptography.SHA256]::Create().ComputeHash([Text.Encoding]::UTF8.GetBytes("email@correo.com")) | % { $_.ToString("x2") })
     ```
   - **Linux/macOS/Git Bash:** `echo -n "email@correo.com" | sha256sum`
2. Edita `allowed_users.json`, agrega/quita el hash y hace commit.
3. La extensión toma el cambio en hasta 24 h, o el usuario aprieta **Ajustes → Refrescar acceso**.

Formato:
```json
{
  "allowed_hashes": [
    "82aacda0937698e0a358cff359fb30b7874d945d97740821d24a06fe59bb6e11"
  ]
}
```
