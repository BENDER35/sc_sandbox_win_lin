# Windows — sc sandbox win lin

Versión Windows de este repo.

- Lanzador/es en raíz: `install_sandbox.ps1`

Uso:

```powershell
 powershell -ExecutionPolicy Bypass -File windows\sc-sandbox-win-lin.ps1 --list
 windows\sc-sandbox-win-lin.cmd
```

El lanzador detecta .exe publicado, proyecto .NET, lanzador PowerShell/CMD de la raíz, Python, Java o shell vía WSL (ver PLATAFORMAS.md).
