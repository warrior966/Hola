# Source Explorer

Interfaz estática compatible con Safari en iPad y GitHub Pages.

## Publicar
1. En GitHub abre Settings → Pages.
2. En Build and deployment elige Deploy from a branch.
3. Selecciona la rama main y la carpeta /(root).
4. Guarda y espera a que termine el despliegue.

## Limitaciones
GitHub Pages solo aloja la interfaz. El navegador puede bloquear la lectura del HTML de otros dominios mediante CORS. Esta versión solo encuentra recursos referenciados en el HTML que el navegador permita leer; no inspecciona el panel Sources ni registra todas las peticiones dinámicas de red.
