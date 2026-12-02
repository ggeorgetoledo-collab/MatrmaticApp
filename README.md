# MatematicApp

Página web y app Android para hacer matemática con el teléfono (iPhone y Android): medir el mundo real y llevar esos datos a un modelo matemático. Es la app hermana de [FisicApp](https://github.com/ggeorgetoledo-collab/FisicApp).

**Geometría y medición**
- **Alturas** (trigonometría, con la cámara): se apunta la cruz del visor a la punta de un árbol o edificio. *Con distancia*: h = h₀ + d · tan α. *Dos ángulos* (cuando no se llega a la base): h = h₀ + s · tan α₁ · tan α₂ / (tan α₁ − tan α₂). Cada registro guarda el desarrollo del cálculo y una foto del visor.
- **Pendientes** (función afín): con el teléfono apoyado en una rampa entrega el ángulo θ, la pendiente m = tan θ, el porcentaje y la razón 1 : n, comparado con la referencia de accesibilidad (8 %).
- **Sombras y Tales** (semejanza): altura de un objeto con el método de las sombras (h₂ = h₁ · s₂ / s₁) o del espejo (h₂ = h₁ · d₂ / d₁), con dibujo a escala, razón de semejanza y ángulo de elevación del Sol.
- **Área del terreno** (GPS): se recorre el borde marcando cada esquina (promedio de 5 s de lecturas) y se obtienen el perímetro y el área con la fórmula del zapato, con la tabla de coordenadas en metros. También acepta coordenadas escritas a mano.

**Funciones**
- **Funciones en fotos**: sobre una foto (un puente, un arco, el chorro de agua) se marcan puntos con lupa, se fija el origen y la escala, y se ajusta un modelo **lineal**, **cuadrático** o **exponencial** con R². Entrega pendiente y coeficiente de posición, vértice, eje de simetría, discriminante y ceros, o valor inicial y factor de crecimiento.

**Datos y azar**
- **Tabla y cálculos** (hoja de cálculo con palabras): tabla de datos que se escribe, se pega desde Excel o se importa desde CSV. Los cálculos se piden con lenguaje casi natural, por ejemplo `contar donde nota >= 4`, `promedio de nota donde curso es 2A`, `porcentaje donde nota entre 4 y 5`, `contar donde curso es 2A y sexo es F`, o con funciones de Excel: `CONTAR.SI`, `CONTAR.SI.CONJUNTO`, `PROMEDIO.SI`, `SUMA.SI`, `PROMEDIO.SI.CONJUNTO`… Muestra cómo entendió el cálculo, cuántas filas cumplen la condición y las destaca en la tabla. Permite columnas calculadas con fórmulas por fila (por ejemplo, la escala de notas al 60 % a partir del puntaje) y guardar cálculos que se actualizan solos.
- **Encuesta del curso** (estadística): variables cuantitativas (tabla de frecuencias con o sin intervalos, histograma, diagrama de cajón, media, mediana, moda, cuartiles, rango, RIC, varianza, desviación estándar y CV) o cualitativas (tabla, gráfico de barras y circular con ángulos, moda).
- **Tiempo de reacción** (estadística): cada estudiante toca cuando la pantalla cambia a verde o cuando suena un pitido; con los datos de todo el curso se obtienen las mismas medidas y gráficos, con curva normal, y se compara el estímulo visual con el sonoro.
- **Dados y monedas** (probabilidad): moneda, dado o suma de dos dados, simulados o registrando lanzamientos reales. Tabla de frecuencias, gráfico de frecuencia relativa frente a probabilidad teórica (regla de Laplace) y gráfico de convergencia (ley de los grandes números).

**Finanzas**
- **Caja NFC** (banco ficticio con dinero ficticio): tres modos. *Caja*: terminal de pago genérico a pantalla completa, con teclado (1 Venta, 2 Giro con tarjeta o con código, 3 Consulta de saldo), PIN de tarjeta y comprobante marcado como simulación. *Mi cuenta*: app del estudiante con saldo, movimientos, transferencias y giro sin tarjeta; en el primer uso crea su clave de acceso (4 dígitos), el PIN de la tarjeta (4) y la clave de aprobación (6), y puede cambiarlas en Seguridad; tres errores seguidos bloquean la cuenta. *Profesor* (protegido con clave de 4 dígitos que crea el profesor): cuentas, abonos, vincular tarjetas, desbloquear, restablecer claves, modo práctica (calcular el saldo que queda) y movimientos de todos. Se pueden vincular tarjetas existentes (Bip!, TNE, credenciales): solo se lee el número del chip. En el APK el NFC usa el modo lector nativo de Android (`apk/NfcLector.java`); en el navegador, Web NFC de Chrome para Android.

Todo queda en **Datos**: tablas con CSV, fotos, terrenos, tablas, encuestas, sesiones y experimentos guardados.

Ábrela en: https://ggeorgetoledo-collab.github.io/MatrmaticApp/

**App Android (APK):** https://github.com/ggeorgetoledo-collab/MatrmaticApp/releases/download/apk/MatematicApp.apk

El APK se compila solo con GitHub Actions (`.github/workflows/apk.yml`) usando Capacitor: `apk/preparar.sh` arma el proyecto Android desde `index.html`, con permisos de cámara, ubicación y NFC, ícono propio y pantalla siempre encendida. `apk/iconos.py` genera los íconos de `apk/res`.

Profesor Gonzalo George Toledo
