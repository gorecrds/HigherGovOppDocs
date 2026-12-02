# HigherGov Opportunity Docs

A local Python app for finding HigherGov opportunities, downloading related documents, and optionally creating Odoo CRM opportunities.

In PowerShell, enter your Odoo API key for the current session, then start the web app:

```powershell
$odooKey = Read-Host 'Odoo API key' -AsSecureString
$env:ODOO_API_KEY = [System.Net.NetworkCredential]::new('', $odooKey).Password
Remove-Variable odooKey
python highergov_web.py
```

Application settings are read from a local `config.ini`, which is excluded from version control.
For XML-RPC, set `username` and `database` under `[odoo]` in `config.ini`.
The key remains available in this PowerShell session until you close it or run
`Remove-Item Env:ODOO_API_KEY`. Set it again in a new session before starting the server.
