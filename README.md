# Clase 2: Trabajar en equipo

## Reglas

- Cada grupo trabaja solo dentro de su carpeta.
- Nadie hace push directo a `main`.
- Todo cambio entra por un pull request aprobado por un compañero del mismo grupo.
- Usted solo hace merge de pull requests de su propio grupo.

## Convenciones

- Ramas: llevan el grupo como prefijo. Ejemplos: `g1-ana`, `g2-luis`.
- Títulos de pull request: llevan el grupo al inicio. Ejemplo: `[G1] Agrega sección de Ana`.
- Issues: llevan la etiqueta de su grupo. Ejemplo: `grupo-1`.

## El recorrido

Los ejemplos usan el grupo 1. Cambie el número por el de su grupo y `su-nombre` por su nombre.

1. Actualice su copia del repositorio:

   ```bash
   git pull
   ```

2. Cree su rama y cámbiese a ella:

   ```bash
   git switch -c g1-su-nombre
   ```

3. Cree el archivo `grupo-1/su-nombre.md`. Puede guiarse con el archivo `ejemplo.md` de su carpeta.

4. Prepare sus cambios:

   ```bash
   git add .
   ```

5. Guarde sus cambios en un commit:

   ```bash
   git commit -m "Agrega sección de su nombre"
   ```

6. Suba su rama a GitHub:

   ```bash
   git push -u origin g1-su-nombre
   ```

7. Abra el pull request en GitHub.

8. Pida a un compañero de su grupo que lo revise y lo apruebe.

9. Haga merge del pull request.

10. Regrese a `main`:

    ```bash
    git switch main
    ```

11. Traiga los cambios más recientes:

    ```bash
    git pull
    ```
