# 🧬 Sesión 14: Elementos de la Sintaxis de Shell Scripting V
## Condicionales: if, elif y else

**Docentes:** Frank Guzmán Escudero, Manuel Ramírez Sáenz
**Universidad:** UPC - Facultad de Ciencias de la Salud - Programa de Biología
**Horario:** 1:00 pm - 5:00 pm (Descanso: 2:45 pm - 3:00 pm)

---

## 🎯 Logro de la Sesión

Al finalizar esta sesión, el estudiante:
- Escribe decisiones simples con `if`, `then` y `fi`
- Usa `else` y `elif` para elegir entre varias opciones
- Compara números, textos y archivos con operadores de prueba
- Combina `&&` y `||` para ejecutar comandos según el resultado anterior
- Usa un condicional dentro de un bucle `for` para clasificar datos

**Palabras clave:** Condicional, `if`, `then`, `else`, `elif`, `fi`, operador de comparación, prueba de archivo, `&&`, `||`

---

## 📋 Pre-requisitos

- Haber completado las Sesiones 11 a 13
- Usar `grep -q` y `$?` (Sesión 12)
- Usar arrays y bucles `for` (Sesión 13)
- Tener los archivos `frases.txt` (Sesión 12) y `muestras.fasta` (Sesión 13)

---

## 🧠 1. Repaso Rápido

```bash
grep -q "mecA" frases.txt
echo "Código: $?"              # → 0 si encontró mecA, 1 si no

ARRAY=(8 10 8)
for L in "${ARRAY[@]}"
do
    echo "Longitud: $L"
done
```

Hasta ahora los scripts ejecutaban los mismos comandos siempre. Hoy aprendemos a decidir qué ejecutar según una condición.

---

## 🔀 2. ¿Qué es un condicional?

Un **condicional** revisa si algo es verdadero o falso y ejecuta un bloque de comandos según el resultado.

```
¿La concentración es mayor o igual a 50?
        │
   ┌────┴────┐
  Sí         No
   │          │
"Adecuada"  "Diluida"
```

En Bash, la condición se escribe entre corchetes `[ ]` y los bloques se cierran con `fi` (`if` al revés).

---

## ✅ 3. if: ejecutar algo si se cumple una condición

### Sintaxis

```bash
if condición
then
    comandos
fi
```

### 🔬 Pruébalo en tu terminal

```bash
GEN="mecA"

if grep -q "$GEN" frases.txt
then
    echo "$GEN encontrado en frases.txt"
fi
```

**Salida esperada:**
```
mecA encontrado en frases.txt
```

> 💡 `grep -q` es la condición: si `grep` encuentra el patrón, devuelve `0` y el bloque se ejecuta. Si no lo encuentra, no hace nada y el script sigue.

---

## ↔️ 4. else: elegir entre dos opciones

### 🔬 Pruébalo en tu terminal

```bash
CONCENTRACION=26

if [ $CONCENTRACION -ge 50 ]
then
    echo "Concentración adecuada"
else
    echo "Muestra diluida"
fi
```

**Salida esperada:**
```
Muestra diluida
```

---

## 🔢 5. Operadores numéricos

Para comparar números usamos abreviaciones de inglés.

| Operador | Significado | Ejemplo | Resultado |
|----------|-------------|---------|-----------|
| `-eq` | igual a | `[ 5 -eq 5 ]` | verdadero |
| `-ne` | distinto de | `[ 5 -ne 5 ]` | falso |
| `-lt` | menor que | `[ 3 -lt 10 ]` | verdadero |
| `-gt` | mayor que | `[ 3 -gt 10 ]` | falso |
| `-le` | menor o igual que | `[ 10 -le 10 ]` | verdadero |
| `-ge` | mayor o igual que | `[ 10 -ge 10 ]` | verdadero |

### 🔬 Pruébalo en tu terminal

```bash
LONGITUD=150

[ $LONGITUD -gt 100 ] && echo "Secuencia larga"
[ $LONGITUD -eq 150 ] && echo "Longitud exacta"
[ $LONGITUD -lt 100 ] || echo "No es menor que 100"
```

**Salida esperada:**
```
Secuencia larga
Longitud exacta
No es menor que 100
```

> 💡 Las letras vienen del inglés: **l**ess **t**han (menor que), **g**reater **t**han (mayor que), **e**qual (igual). Recuerda que los números se comparan con `-eq`, `-gt`, etc., no con `=`.

---

## 🔤 6. Operadores de texto

### 🔬 Pruébalo en tu terminal

Verificamos si una secuencia empieza con el codón de inicio `ATG`:

```bash
SEQ="ATGCGTAA"

if [ "${SEQ:0:3}" = "ATG" ]
then
    echo "Inicia con codón ATG"
else
    echo "No inicia con ATG"
fi
```

**Salida esperada:**
```
Inicia con codón ATG
```

| Operador | Significado | Ejemplo |
|----------|-------------|---------|
| `=` | textos iguales | `[ "$A" = "ATG" ]` |
| `!=` | textos distintos | `[ "$A" != "ATG" ]` |
| `-z` | cadena vacía | `[ -z "$A" ]` |
| `-n` | cadena no vacía | `[ -n "$A" ]` |

> ⚠️ Usa siempre comillas dobles alrededor de la variable: `"$SEQ"`. Si la variable está vacía, sin comillas la comparación puede fallar.

---

## 📁 7. Operadores de archivo

### 🔬 Pruébalo en tu terminal

```bash
ARCHIVO="muestras.fasta"

if [ -f "$ARCHIVO" ]
then
    echo "El archivo existe"
else
    echo "Falta el archivo"
fi
```

**Salida esperada** (si creaste `muestras.fasta` en la Sesión 13):
```
El archivo existe
```

| Operador | Significado |
|----------|-------------|
| `-e` | existe (archivo o carpeta) |
| `-f` | existe y es un archivo |
| `-d` | existe y es una carpeta |
| `-s` | existe y no está vacío |

---

## 🪜 8. elif: varias opciones

Cuando hay más de dos casos, usamos `elif` (*else if*).

### 🔬 Pruébalo en tu terminal

Clasificamos muestras por concentración de ADN (ng/µL):

```bash
CONC=35

if [ $CONC -lt 20 ]
then
    echo "Concentración baja"
elif [ $CONC -le 50 ]
then
    echo "Concentración media"
else
    echo "Concentración alta"
fi
```

**Salida esperada:**
```
Concentración media
```

**Pregunta de control:** ¿qué resultado daría `CONC=12`? ¿Y `CONC=50`? Predice antes de ejecutar.

---

## 🔗 9. && y ||: encadenar comandos

- `comando1 && comando2`: ejecuta `comando2` solo si `comando1` tuvo éxito.
- `comando1 || comando2`: ejecuta `comando2` solo si `comando1` falló.

### 🔬 Pruébalo en tu terminal

```bash
[ -f muestras.fasta ] && echo "Listo para analizar"
[ -f faltante.fasta ] || echo "Falta faltante.fasta"
```

**Salida esperada:**
```
Listo para analizar
Falta faltante.fasta
```

> 💡 Para bloques largos usa `if`. Para una acción corta, `&&` y `||` son más compactos.

---

## 🔁 10. Combinando for e if

Un condicional dentro de un bucle permite clasificar cada elemento de un array.

### 🔬 Pruébalo en tu terminal

```bash
LONGITUDES=(8 10 8)

for L in "${LONGITUDES[@]}"
do
    if [ $L -lt 9 ]
    then
        echo "$L bp → corta"
    else
        echo "$L bp → larga"
    fi
done
```

**Salida esperada:**
```
8 bp → corta
10 bp → larga
8 bp → corta
```

---

## 🧪 11. Ejercicios

### Ejercicio 1: verificar archivos del expediente

Crea `ejercicio1_verifica.sh`:

```bash
#!/bin/bash
# ejercicio1_verifica.sh
# Revisa si los archivos del expediente existen y no están vacíos

ARCHIVOS=("muestras.fasta" "vacio.fasta" "faltante.fasta")
touch vacio.fasta

for A in "${ARCHIVOS[@]}"
do
    if [ -f "$A" ] && [ -s "$A" ]
    then
        echo "$A: OK"
    elif [ -f "$A" ]
    then
        echo "$A: VACÍO"
    else
        echo "$A: FALTA"
    fi
done
```

**Salida esperada:**
```
muestras.fasta: OK
vacio.fasta: VACÍO
faltante.fasta: FALTA
```

### Ejercicio 2: clasificar concentraciones

Crea `ejercicio2_concentracion.sh`:

```bash
#!/bin/bash
# ejercicio2_concentracion.sh
# Clasifica muestras por concentración: baja (<20), media (20-50), alta (>50)

MUESTRAS=("M01" "M02" "M03" "M04")
CONC=(45 12 88 30)

for I in "${!MUESTRAS[@]}"
do
    if [ ${CONC[$I]} -lt 20 ]
    then
        echo "${MUESTRAS[$I]}: ${CONC[$I]} ng/µL → baja"
    elif [ ${CONC[$I]} -le 50 ]
    then
        echo "${MUESTRAS[$I]}: ${CONC[$I]} ng/µL → media"
    else
        echo "${MUESTRAS[$I]}: ${CONC[$I]} ng/µL → alta"
    fi
done
```

**Salida esperada:**
```
M01: 45 ng/µL → media
M02: 12 ng/µL → baja
M03: 88 ng/µL → alta
M04: 30 ng/µL → media
```

### Ejercicio 3: detectar el codón de inicio

Crea `ejercicio3_atg.sh`:

```bash
#!/bin/bash
# ejercicio3_atg.sh
# Revisa qué secuencias empiezan con ATG

IDS=("seq1" "seq2" "seq3" "seq4")
SECUENCIAS=("ATGCGTAA" "GGCCTAAT" "ATGAAACC" "TTAGCAGT")

for I in "${!SECUENCIAS[@]}"
do
    if [ "${SECUENCIAS[$I]:0:3}" = "ATG" ]
    then
        echo "${IDS[$I]}: inicia con ATG"
    else
        echo "${IDS[$I]}: no inicia con ATG"
    fi
done
```

**Salida esperada:**
```
seq1: inicia con ATG
seq2: no inicia con ATG
seq3: inicia con ATG
seq4: no inicia con ATG
```

---

## 📝 12. Elaboración del README

### ¿Qué es un README?

Un **README** es un archivo de texto, normalmente llamado `README.md`, que explica qué hace un proyecto y cómo usarlo. Está escrito en **Markdown**, un formato con símbolos sencillos (`#` para títulos, `**` para negrita, `` ` `` para código). GitHub muestra automáticamente el `README.md` en la página principal del repositorio, así que es lo primero que lee quien llega a tu trabajo.

### ¿Para qué se usa?

- Explica qué hace el proyecto y para quién es.
- Permite que otra persona ejecute tus scripts sin preguntarte.
- Documenta los requisitos y los pasos de instalación.
- Hace posible **reproducir** un análisis, que es una exigencia central en bioinformática.

### ¿Qué debe contener?

| Sección | Qué incluye | Ejemplo |
|---------|-------------|---------|
| Título y descripción | nombre del proyecto y qué hace en una o dos oraciones | "Verifica archivos FASTA de un expediente" |
| Requisitos | herramientas y versiones necesarias | Bash 4.3 o superior, `grep` |
| Uso | el comando exacto para ejecutar | `bash verificador.sh muestras.fasta` |
| Entrada y salida | qué archivos recibe y qué produce | recibe un `.fasta`, imprime el estado |
| Estructura | árbol de carpetas y archivos | `Sesion_14/` con sus scripts |
| Ejemplo de ejecución | la salida real del script | las líneas de `OK`, `VACÍO`, `FALTA` |
| Autor | nombre y contacto | nombre y clave de agente |

### Plantilla mínima

```markdown
# Nombre del proyecto

Descripción breve de lo que hace el script.

## Requisitos

- Bash 4.3 o superior
- `grep` (GNU)

## Uso

```bash
bash verificador.sh muestras.fasta
```

## Entrada

Un archivo FASTA (`.fasta`).

## Salida

Una línea por archivo con su estado.

## Estructura

```
Sesion_14/
├── verificador.sh
└── README.md
```

## Autor

Nombre del estudiante · Clave de agente: XXX
```

> 💡 Los bloques de código van entre tres acentos graves (```) al inicio y al final. Sin ellos, Markdown no sabe dónde empieza y dónde termina el código.

### 🔬 Pruébalo: crear un README mínimo

```bash
cat > README.md << 'EOF'
# Verificador de expediente

Revisa si los archivos del expediente existen y no están vacíos.

## Uso

```bash
bash ejercicio1_verifica.sh
```

## Autor

Tu nombre · Clave de agente: XXX
EOF

grep -c '^#' README.md      # → número de títulos en el archivo
```

**Salida esperada:**
```
3
```

> 💡 `grep -c '^#'` cuenta las líneas que empiezan con `#`, es decir, los títulos. Es una forma rápida de verificar que tu README tiene la estructura esperada.

### ✅ Revisa tu README antes de entregar

- ¿Alguien que nunca vio tu trabajo entiende qué hace el proyecto en la primera línea?
- ¿El comando de uso se puede copiar y pegar y funciona?
- ¿Están todos los archivos mencionados en la estructura?
- ¿El ejemplo de salida coincide con lo que imprime tu script?

---

## 📸 13. Actividad Asincrónica

### 🕵️ Operación: EXPEDIENTE GENOMA (Fase 3)

> *Agente: el expediente llegó al laboratorio con datos mezclados. Tu trabajo es decidir qué muestras están completas, cuáles tienen problemas y cuáles merecen revisión. Las tres misiones usan condicionales sencillos. No hay respuestas únicas: cada script debe tomar decisiones claras y explicarlas.*

**Reglas de la operación:**
- Trabaja en la carpeta `Sesion_14/`, con un archivo por misión.
- Cada script empieza con `#!/bin/bash` y un comentario con tu nombre y tu clave de agente.
- Usa comillas dobles en todas las variables dentro de `[ ]`.

---

### 📁 Misión 8: Verificador de expediente *(Obligatoria)*

**Objetivo:** revisar tres archivos y clasificarlos como OK, VACÍO o FALTA.

**Requisitos:**
- Crea `vacio.fasta` vacío con `touch`
- Usa un array con `muestras.fasta`, `vacio.fasta` y `faltante.fasta`
- Con `for` y `if`/`elif`/`else`, imprime el estado de cada archivo
- Usa `[ -f ]` y `[ -s ]` en la misma condición con `&&`

**Salida esperada:**
```
muestras.fasta: OK
vacio.fasta: VACÍO
faltante.fasta: FALTA
```

---

### 🧫 Misión 9: Clasificador de concentraciones *(Obligatoria)*

**Objetivo:** clasificar cinco muestras y contar cuántas hay en cada categoría.

**Requisitos:**
- Arrays `MUESTRAS=(P01 P02 P03 P04 P05)` y `CONC=(12 25 50 51 8)`
- Clasificación: menor que 20 es **baja**, de 20 a 50 es **media**, mayor que 50 es **alta**
- Un contador por categoría, actualizado con `+=`
- Al final imprime los tres totales

**Salida esperada:**
```
P01: 12 ng/µL → baja
P02: 25 ng/µL → media
P03: 50 ng/µL → media
P04: 51 ng/µL → alta
P05: 8 ng/µL → baja
Baja: 2 | Media: 2 | Alta: 1
```

---

### 🧬 Misión 10: Detector de codón de inicio *(Obligatoria)*

**Objetivo:** revisar cinco secuencias y contar cuántas inician con `ATG`.

**Requisitos:**
- Arrays `IDS=(s1 s2 s3 s4 s5)` y `SECUENCIAS=(ATGAAA GGCTTA ATGCCC TTAGCA ATGGGG)`
- Usa `for` con índices y `if` con `"${SECUENCIAS[$I]:0:3}"`
- Cuenta las que inician con `ATG` y muéstralo al final

**Salida esperada:**
```
s1: inicia con ATG
s2: no inicia con ATG
s3: inicia con ATG
s4: no inicia con ATG
s5: inicia con ATG
Secuencias con ATG: 3
```

---

### 🏆 Bonus: Detector de genes de resistencia *(Opcional, nota extra)*

Crea `resistencias.txt` con estas tres líneas:

```
mecA presente en la muestra 1
vanA presente en la muestra 2
```

Escribe un script que recorra la lista `mecA vanA tetM` y, para cada gen, use `grep -q` dentro de un `if`. Debe imprimir si cada gen fue encontrado o no.

**Salida esperada:**
```
mecA: encontrado
vanA: encontrado
tetM: no encontrado
```

---

### ✅ Checklist de entrega

- [ ] Misiones 8, 9 y 10 en `Sesion_14/`
- [ ] Cada script empieza con `#!/bin/bash` y tiene nombre y clave de agente en un comentario
- [ ] Permisos de ejecución (`chmod +x`)
- [ ] Revisión de sintaxis con `bash -n`
- [ ] Las salidas coinciden con las esperadas
- [ ] Respondiste la pregunta de control de la sección 8
- [ ] Capturas de ejecución
- [ ] Bonus entregado (opcional)
- [ ] Commit: `git commit -m "Sesion 14: condicionales"`

---

## 🗂️ Resumen de Comandos de la Sesión

| Estructura | Sintaxis | Uso |
|-----------|----------|-----|
| `if` | `if [ cond ]; then ...; fi` | ejecutar si se cumple |
| `else` | `if ...; then ...; else ...; fi` | elegir entre dos |
| `elif` | `if ...; elif ...; else ...; fi` | varias opciones |
| `&&` | `cmd1 && cmd2` | ejecutar cmd2 si cmd1 tuvo éxito |
| `\|\|` | `cmd1 \|\| cmd2` | ejecutar cmd2 si cmd1 falló |

| Tipo | Operadores |
|------|------------|
| Número | `-eq` `-ne` `-lt` `-gt` `-le` `-ge` |
| Texto | `=` `!=` `-z` `-n` |
| Archivo | `-e` `-f` `-d` `-s` |

---

## 📚 Referencias Bibliográficas

1. Blum, R., & Bresnahan, C. (2021). *Linux Command Line and Shell Scripting Bible* (4th ed.). Wiley. Capítulo 11.
2. GNU Project. *Bash Reference Manual*: sección *Bash Conditional Expressions*.
   [https://www.gnu.org/software/bash/manual/bash.html#Bash-Conditional-Expressions](https://www.gnu.org/software/bash/manual/bash.html#Bash-Conditional-Expressions)
3. ShellCheck: validador de sintaxis Bash.
   [https://www.shellcheck.net/](https://www.shellcheck.net/)

---

> 🎓 *"Un condicional es la forma en que tu script hace una pregunta a los datos y actúa según la respuesta. Un buen análisis no solo procesa muestras: decide qué hacer con cada una."*

---

*Documento preparado para la Sesión 14 del curso Principios de Programación en Bioinformática. UPC exígete, innova.*
