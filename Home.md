# Taller de Integración Continua con GitHub Actions

## Integrantes

| Nombre | Correo |
|---|---|
| Laura Sofía Rodriguez Gonzalez | laurarodrgon@unisabana.edu.co |
| Gabriel Armando González Sosa | gabrielgoso@unisabana.edu.co |
| Daniel Felipe Forero Sánchez | danielforsa@unisabana.edu.co |

## Contenido

1. [¿De qué se trata?](#de-qué-se-trata)
2. [El pipeline](#el-pipeline)
3. [Evidencias](#evidencias)
4. [Cobertura](#cobertura)
5. [Rama protegida](#rama-protegida)
6. [Reflexión final](#reflexión-final)

---

## ¿De qué se trata?

En este taller armamos un pipeline con GitHub Actions. Un pipeline es una serie de pasos que GitHub hace solo cada vez que subimos un cambio:

1. compila el proyecto;
2. corre las pruebas;
3. revisa que la cobertura sea de mínimo 80 %.

Si alguno de esos pasos falla, el pipeline sale en **rojo**. Si todo sale bien, sale en **verde**.

El proyecto es una calculadora de la nota final de una materia con tres cortes (30 %, 30 % y 40 %).

---

## El pipeline

El pipeline está en el archivo `.github/workflows/ci.yml`. Esto es lo que hace cada parte:

| Parte | Qué hace |
|---|---|
| `on` | Dice cuándo corre: en cada push, en cada Pull Request hacia main y cuando lo lanzamos a mano desde Actions. |
| `permissions` | El pipeline solo puede leer el código. No puede cambiar nada del repositorio, así es más seguro. |
| `runs-on: ubuntu-latest` | Cada vez GitHub prende una máquina nueva con Ubuntu. Como siempre empieza limpia, el resultado no depende del computador de cada uno. |
| Descargar el código | Trae el código del commit que acabamos de subir. |
| Instalar Java 17 | Instala Java y guarda las librerías de Maven para que la próxima vez sea más rápido. |
| `mvn -B verify` | Es el paso más importante: compila, corre las pruebas y revisa la cobertura. Si algo falla, el pipeline queda en rojo. |
| Resumen de cobertura | Muestra el porcentaje de cobertura en el resumen de la ejecución. |
| Subir reportes | Guarda los reportes de pruebas y cobertura para descargarlos, incluso si el pipeline falló. |

El mínimo de 80 % no está en el archivo del pipeline, sino en el `pom.xml` (propiedad `jacoco.cobertura.minima`). Así, si alguien corre `mvn verify` en su computador, le sale lo mismo que en GitHub.

---

## Evidencias

Subimos cada paso del taller en un commit diferente, para que en la pestaña Actions quedara una ejecución por cada uno.

### Paso 2: el primer pipeline en verde

Agregamos el archivo `integrantes.txt` y el pipeline salió en verde.

![Paso 2 en verde](https://raw.githubusercontent.com/wiki/lauraro18/DYAS-Integracion_continua/imagenes/01-paso2-verde.png)

En el resumen se ve que la cobertura de líneas quedó en 100 % (16 de 16 líneas).

![Paso 2 cobertura](https://raw.githubusercontent.com/wiki/lauraro18/DYAS-Integracion_continua/imagenes/02-paso2-cobertura.png)

### Paso 3: TDD (primero la prueba, después el código)

**Rojo.** Primero subimos solo la prueba `NotaNecesariaTest`, sin escribir el método que prueba. El pipeline salió en rojo.

![Paso 3 en rojo en la lista](https://raw.githubusercontent.com/wiki/lauraro18/DYAS-Integracion_continua/imagenes/03-paso3-rojo-lista.png)

![Paso 3 en rojo](https://raw.githubusercontent.com/wiki/lauraro18/DYAS-Integracion_continua/imagenes/04-paso3-rojo.png)

En el log se ve que falló la compilación con el error `cannot find symbol`: la prueba llamaba al método `notaNecesariaTercerCorte`, que todavía no existía. Por eso ni siquiera se generó el reporte de cobertura.

![Error cannot find symbol](https://raw.githubusercontent.com/wiki/lauraro18/DYAS-Integracion_continua/imagenes/05-paso3-rojo-error.png)

**Verde.** Después escribimos el método `notaNecesariaTercerCorte`. Este método calcula qué nota necesita el estudiante en el tercer corte para pasar con 3.0, y si necesita más de 5.0 avisa que ya no puede pasar. El pipeline volvió a verde con una cobertura de 96 % (24 de 25 líneas).

![Paso 3 en verde](https://raw.githubusercontent.com/wiki/lauraro18/DYAS-Integracion_continua/imagenes/06-paso3-verde.png)

### Paso 4: rojo por cobertura

Agregamos el método `concepto` (dice si la nota es Excelente, Sobresaliente, Aprobado o Reprobado) sin hacerle pruebas. Todo compiló, pero la cobertura bajó a 72,7 % (24 de 33 líneas) y el pipeline salió en rojo.

![Paso 4 en rojo](https://raw.githubusercontent.com/wiki/lauraro18/DYAS-Integracion_continua/imagenes/07-paso4-rojo.png)

En el log, JaCoCo dice que la cobertura es 0.72 y que el mínimo es 0.80.

![Log de JaCoCo](https://raw.githubusercontent.com/wiki/lauraro18/DYAS-Integracion_continua/imagenes/08-paso4-rojo-log.png)

Después hicimos las pruebas del método en `ConceptoTest`. Probamos los límites de cada concepto (por ejemplo, que 4.5 sea Excelente y 4.4 sea Sobresaliente) y que una nota mayor a 5.0 no se acepte. El pipeline volvió a verde con una cobertura de 97 % (32 de 33 líneas).

![Paso 4 en verde](https://raw.githubusercontent.com/wiki/lauraro18/DYAS-Integracion_continua/imagenes/09-paso4-verde.png)

También agregamos al README el badge del pipeline, que muestra si el último pipeline de main pasó.

![Badge en el README](https://raw.githubusercontent.com/wiki/lauraro18/DYAS-Integracion_continua/imagenes/10-badge.png)

---

## Cobertura

Descargamos el artefacto **reportes** de la última ejecución en verde y abrimos `target/site/jacoco/index.html`.

![Reporte de JaCoCo](https://raw.githubusercontent.com/wiki/lauraro18/DYAS-Integracion_continua/imagenes/11-jacoco.png)

El reporte muestra:

- **Instrucciones:** 98 % (faltan 2 de 165).
- **Ramas (if/else):** 93 % (falta 1 de 16).
- **Líneas:** falta 1 de 33.
- **Métodos:** se probaron los 7.

La cobertura dice qué parte del código se ejecutó durante las pruebas. La única línea que falta es un caso que nunca pasa con notas válidas: cuando la nota necesaria daría menos de 0.

---

## Rama protegida

Protegimos la rama main en **Settings → Rules → Rulesets** con esta configuración:

- Nombre: `proteger-main`
- Estado: **Active**
- Rama: **Include default branch** (main)
- **Require a pull request before merging**: todo cambio tiene que entrar por Pull Request.
- **Require status checks to pass**: el check `Build, pruebas y cobertura` tiene que salir en verde.

![Ruleset](https://raw.githubusercontent.com/wiki/lauraro18/DYAS-Integracion_continua/imagenes/12-ruleset.png)

Para comprobarlo, creamos la rama `prueba-rama-protegida` con una prueba dañada a propósito (le pusimos un resultado esperado equivocado) y abrimos un Pull Request hacia main. El check `Build, pruebas y cobertura` salió en rojo (marcado como Required) y el botón de merge quedó deshabilitado, así que GitHub no dejó hacer el merge. Después cerramos el Pull Request sin hacer el merge.

![Pull Request bloqueado](https://raw.githubusercontent.com/wiki/lauraro18/DYAS-Integracion_continua/imagenes/13-pr-bloqueado.png)

---

## Reflexión final

**¿Qué diferencia hay entre un pipeline en rojo por compilación, por pruebas que fallan y por cobertura?**

- **Por compilación:** el código ni siquiera se puede construir, así que no se alcanzan a correr las pruebas. Nos pasó en el paso 3, cuando la prueba llamaba a un método que no existía.
- **Por pruebas:** el código compila, pero hace algo diferente a lo esperado. Nos pasó con el Pull Request de la rama protegida.
- **Por cobertura:** compila y todas las pruebas pasan, pero hay código que ninguna prueba revisa. Nos pasó en el paso 4 con el método `concepto`.

**¿Qué garantiza y qué no garantiza tener 80 % de cobertura?**

Garantiza que el 80 % del código se ejecutó en las pruebas, o sea, que no se puede subir código nuevo sin probarlo. Lo que no garantiza es que las pruebas estén bien hechas: una prueba sin `assert` también cuenta para la cobertura aunque no revise nada. Por eso, además de la cobertura, hay que revisar que las pruebas comprueben los resultados correctos.

**¿Por qué el mínimo de cobertura está en el `pom.xml` y no en el archivo del pipeline?**

Porque así el mínimo hace parte del proyecto y no de GitHub. Si corremos `mvn verify` en nuestro computador nos da el mismo resultado que en GitHub, y si algún día cambiamos de herramienta (por ejemplo a GitLab) el mínimo se mantiene.

**¿Qué le falta a este pipeline para la entrega 3 de nuestro proyecto?**

Nuestro proyecto, WHEELS, está hecho en Node.js. Entonces el pipeline tendría que instalar Node en vez de Java y correr las pruebas con `node --test`. Además le falta:

- correr también las pruebas de integración del Corte 2;
- poner un mínimo de cobertura de 70 % que haga fallar el pipeline;
- guardar los reportes;
- proteger main pidiendo Pull Request y que otro compañero lo apruebe;
- poner el badge del pipeline en el README.
