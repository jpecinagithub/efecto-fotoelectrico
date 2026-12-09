# El efecto fotoeléctrico — laboratorio interactivo

Web app estática (un solo `index.html`, sin dependencias) para explicar gráficamente el efecto fotoeléctrico:

- Simulación animada del tubo fotoeléctrico: fotones que llegan, electrones que salen (o no), batería y amperímetro.
- Controles: metal (función de trabajo Φ), longitud de onda λ (100–1000 nm), intensidad y voltaje (−8…+8 V).
- Lecturas en vivo: frecuencia, energía del fotón, Kₘáₓ, voltaje de frenado y corriente.
- Gráficas: corriente frente a voltaje (con −V₀ marcado) y energía del electrón frente a frecuencia (la recta de Einstein, pendiente h).
- Explicación de Einstein (1905) y 3 ejercicios autocorregidos.

## Física (verificada)

- E = h·c/λ, con h = 6,62607015×10⁻³⁴ J·s y c = 299 792 458 m/s (exactos, SI 2019); h·c = 1239,84 eV·nm.
- Kₘáₓ = E − Φ si E > Φ; si no, no hay emisión a ninguna intensidad.
- V₀ = Kₘáₓ/e.
- Funciones de trabajo (eV): cesio 2,14 · potasio 2,29 · sodio 2,36 · calcio 2,87 · magnesio 3,66 · zinc 4,30 · cobre 4,70 · platino 5,65.
- Modelo de corriente didáctico: reparto uniforme de energías de los electrones entre 0 y Kₘáₓ.

## Uso

Abrir `index.html` en un navegador o visitar la página de GitHub Pages del repo.
