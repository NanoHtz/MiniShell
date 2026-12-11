<!-- ===================== BANNER ===================== -->
<p align="center">
  <img src="https://raw.githubusercontent.com/NanoHtz/Assets/main/minishell/banner.svg" alt="Minishell banner">
</p>

<p align="center"><i>🖥️ Minishell (42 Cursus) — Intérprete de shell en C con lexer/parser, pipes, redirecciones, expansión de variables, heredoc, señales y built-ins (comportamiento tipo bash).</i></p>

<p align="center">
    <img src="https://raw.githubusercontent.com/NanoHtz/Assets/main/minishell/mini.gif"
       alt="Demostración de Minishell" width="800">
</p>
<p align="center">
  <img src="https://raw.githubusercontent.com/NanoHtz/Assets/main/100.png" alt="mini nota" height="120">
</p>

<br>
<p align="center">
Gracias a mi compañero de MiniShell, <a href="https://github.com/pabferna">@pabferna</a>.
</p>
<br>

## Índice
- [Resumen](#resumen)
- [¿Para qué?](#para-que)
- [Explicación](#explicacion)
- [Compilación](#compilacion)
- [Uso y pruebas](#uso)
- [Leaks](#leaks)

---

<a id="resumen"></a>
## ✅ Resumen del proyecto

**Minishell** es un shell interactivo escrito en C. Implementa **tokenización y parseo**, **pipes y redirecciones** (`|`, `>`, `>>`, `<`, `<<`), **expansión de variables** (incl. `$?`), **comillas simples/dobles**, **heredoc** y **built-ins** (`cd`, `echo`, `pwd`, `env`, `export`, `unset`, `exit`). Maneja **señales** como `Ctrl+C` y reproduce el comportamiento esencial de **bash** (códigos de salida y mensajes de error incluidos).

> Este proyecto sigue la **Norma oficial de 42** para estilo en C (Norminette).
> En todos los proyectos de 42, el uso de la gran mayoría de bibliotecas está prohibido, siendo nuestro propio desarrollo libft el sustituto de las funciones básicas.
> - Código legible.
> - Funciones pequeñas (<25 líneas).
> - 4 parámetros por función.
> - Nombres claros en `snake_case` y en inglés.
> - 1 responsabilidad por función.
> - Variables declaradas al inicio del bloque (máximo 5 por función).

---

<a id="para-que"></a>
## 🧩 ¿Para qué?

**¿Qué se aprende?**
- **Parseo**: lexer/tokenizer, gramática mínima y construcción de comandos/pipelines.
- **Procesos y E/S**: `fork`, `execve`, `dup2`, `pipe`, `close`.
- **Redirecciones**: `>`, `>>`, `<`, `<<` (heredoc) y gestión de ficheros.
- **Expansión** de variables, reglas de comillas y `$?`.
- **Built-ins** y diferencias padre/hijo (entorno del shell).
- **Señales**: `SIGINT`/`SIGQUIT` en modo interactivo y heredoc.
- **Errores y códigos de salida** compatibles con bash.
- **Memoria**: diseño sin fugas, cierre ordenado de FDs y limpieza final.

---

<a id="explicacion"></a>
<details>
  <summary><h3>📝 Explicación</h3></summary>

<b>🧭 Flujo general</b><br>
1) Leer línea → 2) Tokenizar -> 3) Parsear → 4) Expandir variables → 5) Preparar redirecciones/pipes → 6) Ejecutar (built-ins o <i>execve</i>) → 7) Mostrar prompt de nuevo.
<br><br>

<b>🧾 Lexer & Parser</b><br>
• Se separa en <b>tokens</b> con una estructura enum (palabras, <code>|</code>, <code>&lt;</code>, <code>&gt;</code>, <code>&gt;&gt;</code>, <code>&lt;&lt;</code>).<br>
• <b>Comillas</b>: <code>' '</code> desactiva toda expansión; <code>" "</code> mantiene expansión de <code>$VAR</code> y respeta espacios internos, además se gestionan las comillas anidadas como "'$USER'".<br>
• Se construye una estructura por <b>comando</b> con su argv, redirecciones y, si procede, conexiones de <b>pipe</b>.
<br><br>

<b>💲 Expansión</b><br>
Permite declarar variables, que se guardan en diferentes estructuras de strings para cada entorno (bash, minishell y cada comando), generando para cada comando la lista de variables visibles.
Además se sigue una jerarquía: las variables a expandir se buscan en el orden inverso.<br>
• <code>$VAR</code> y <code>$?</code> (último status).<br>
• Sin expansión entre <code>' '</code>; con expansión entre <code>" "</code>.<br>
• Expansión antes de ejecutar y antes de abrir redirecciones (con reglas especiales de expansion para el heredoc).
<br><br>

<b>🔁 Pipes y redirecciones</b><br>
• <code>|</code> conecta la <b>salida</b> de un comando con la <b>entrada</b> del siguiente.<br>
• <code>&gt;</code>, <code>&gt;&gt;</code>: redirigen STDOUT (truncate / append).<br>
• <code>&lt;</code>: redirige STDIN desde fichero.<br>
• <code>&lt;&lt;</code> (heredoc): lee hasta el <b>delimitador</b>. Si el delimitador está entre <code>' '</code>, no se expanden <code>$</code>.
<br><br>

<b>⚙️ Built-ins</b><br>
• Implementados: <code>echo</code>, <code>cd</code>, <code>pwd</code>, <code>env</code>, <code>export</code>, <code>unset</code>, <code>exit</code>.<br>
• <b>cd/export/unset/exit</b> deben ejecutarse en el proceso <b>padre</b> cuando no hay pipe, para que afecten al entorno del shell.
<br><br>

<b>🧷 Señales</b><br>
• Interactivo: <b>Ctrl+C</b> (SIGINT) cancela la línea actual y muestra prompt en nueva línea; <b>Ctrl+\</b> (SIGQUIT) se ignora.<br>
• En procesos hijos, las señales se comportan como en bash (p.ej. <code>cat</code> abortado con SIGINT → status 130).
<br><br>

<b>📦 Heredoc</b><br>
• Captura entrada hasta el delimitador; si el delimitador va <b>entre comillas</b>, no hay expansión.<br>
• <b>Ctrl+C</b> durante heredoc cancela el heredoc y vuelve al prompt (sin cerrar el shell).
<br><br>

<b>📤 Códigos de salida (compatibles)</b><br>
• Comando no encontrado → <b>127</b>.<br>
• Permiso denegado / no ejecutable → <b>126</b>.<br>
• Señal SIGINT en un proceso → <b>130</b>; SIGQUIT → <b>131</b>.<br>
• Error de <b>sintaxis</b> (p. ej., <code>|</code> inesperado o comillas sin cerrar) → <b>2</b>.<br>
• <code>exit</code> usa su argumento numérico (módulo 256) o el último status.
<br><br>

</details>

---

<a id="compilacion"></a>
## 🛠️ Descarga y Compilación

⬇️ Descarga
```bash
git clone git@github.com:NanoHtz/MiniShell.git
```
```bash
make            # compila el ejecutable minishell
make re         # limpia y recompila desde cero
make clean      # borra objetos
make fclean     # borra objetos y el binario
```

<a id="uso"></a>
## ▶️ Uso y pruebas
Ejecuta con:
```bash
./minishell
```
🧪 Pruebas
- Para las pruebas recomiendo mucho el uso de: https://github.com/LucasKuhn/minishell_tester
- Recuerda hacer tus propias pruebas: el tester solo es una base y no comprueba bien los heredocs, las señales ni los leaks. Haz todas las pruebas que se te ocurran.

<a id="leaks"></a>
## 🧪 Leaks
Durante las pruebas verás que la función `readline` deja muchos *leaks*. No hay que gestionarlos, porque son de la propia librería. Para trabajar más cómodo y no verlos en cada llamada a Valgrind, el repositorio incluye un fichero de supresiones, [`readline.supp`](readline.supp), que oculta los bloques de readline, history y ncurses.

Úsalo al lanzar Valgrind:
```bash
valgrind --leak-check=full --show-leak-kinds=all --suppressions=./readline.supp ./minishell
```
