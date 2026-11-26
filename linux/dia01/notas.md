# Día 1 – Linux básico

## Lo que aprendí
- **Moverme entre carpetas:** `pwd` (dónde estoy), `ls` / `ls -l` (qué hay, con detalles), `mkdir` (crear carpeta), `cd` / `cd ..` (entrar / subir un nivel).
- **Crear archivos desde la terminal:** `echo "texto" > archivo` crea o **sobrescribe**; `>>` **agrega** al final.
- **Consultar un CSV:** `cat` (todo), `head -3` (primeras líneas), `wc -l` (cuenta líneas), `grep "texto"` (busca), `grep -c "texto"` (cuenta coincidencias).

## Errores que cometí
- `ls-l` falla: el comando y la opción van separados por un espacio (`ls -l`).
- Usé `>` dos veces y borré la línea anterior.
- En un CSV, los espacios después de la coma quedan como parte del nombre de la columna.
- `grep "MX"` busca en toda la línea; es más seguro `grep ",MX,"`.
