# Mostrador Avocalia

Juego de estudio para el equipo de caja de Avocalia Green Grill. Se practica la toma de pedidos en el mostrador y se estudia la carta.

## Qué incluye

- **Turno en el mostrador:** llega un cliente, pide y hace preguntas. Se marcha el pedido en el POS y se suman puntos por:
  - facturar en menos de 2 minutos;
  - ofrecer el plan de fidelización;
  - rectificar el pedido;
  - responder bien sobre vinagretas, proteínas, acompañamientos y alérgenos.
- **Estudiar la carta:** toda la carta en orden, con íconos de alérgenos, fotos de cada plato, vinagretas, acompañamientos y guion de venta.
- **Tarjetas:** se voltean para memorizar cada plato. Cada tarjeta se marca con "Ya lo sé" o "Repasar".
- **Parejas:** concéntrese de 10 parejas. Hay que unir cada foto con el nombre de su plato.
- **Tutorial guiado** antes de empezar.

## Archivos

```
index.html   → todo el juego (HTML, CSS y JavaScript en un solo archivo)
img/         → fotos de los platos (.jpg)
.nojekyll    → para que GitHub Pages sirva los archivos tal cual
README.md    → este archivo
```

No necesita servidor, base de datos ni instalar nada. Lo único externo son las fuentes de Google Fonts (Baloo 2 y Nunito).

## Publicarlo en GitHub Pages

1. Cree un repositorio nuevo en GitHub, por ejemplo `mostrador-avocalia`. Puede ser público o privado. Si es privado, Pages exige un plan pago de GitHub.
2. Suba todo el contenido de esta carpeta a la raíz del repositorio. Hay dos formas:
   - **Desde la web:** "Add file" → "Upload files", y arrastre `index.html`, `README.md`, `.nojekyll` y la carpeta `img`.
   - **Desde la terminal:**
     ```bash
     git init
     git add .
     git commit -m "Mostrador Avocalia"
     git branch -M main
     git remote add origin https://github.com/USUARIO/mostrador-avocalia.git
     git push -u origin main
     ```
3. En el repositorio, vaya a **Settings → Pages**.
4. En "Build and deployment", elija **Source: Deploy from a branch**, la rama **main** y la carpeta **/ (root)**. Luego haga clic en **Save**.
5. Espere uno o dos minutos. El juego queda en:
   `https://USUARIO.github.io/mostrador-avocalia/`

Ese enlace lo puede abrir cualquiera, sin cuenta de GitHub ni de Claude.

## Probarlo en el computador

Puede abrir `index.html` con doble clic. Si alguna foto no carga, sirva la carpeta desde la terminal:

```bash
python3 -m http.server 8000
```

y abra `http://localhost:8000`.

## Cómo editar

Todo está en `index.html`.

- **Carta (precios, descripciones, alérgenos):** busque `const MENU=[`. Cada plato es un objeto con:
  - `id` (identificador corto);
  - `n` (nombre);
  - `p` (precio);
  - `d` (descripción);
  - `al` (alérgenos);
  - `rv` / `rp` (vinagreta y proteína sugeridas, solo en los bowls).
- **Fotos:** se guardan como `img/<id>.jpg`. Si un plato tiene varias, las siguientes van como `img/<id>-2.jpg`, `img/<id>-3.jpg`… Para activarlas, agregue el `id` a la lista que está junto a `const PHOTO={}`. Si son varias fotos, ponga `PHOTO.<id>=N`, donde N es la cantidad.
- **Vinagretas:** `VINS`, `VIN_D` (ingredientes) y `VIN_AL` (alérgenos).
- **Acompañamientos del Market Plate:** `GSIDES` y `SIDE_D`.
- **Plan de fidelización:** `FID` y `FID_TXT`.
- **Tiempos:** el cliente se va a los 120 s. La pausa para leer es `PAUSE` (20 s).

Después de editar, suba el archivo cambiado al repositorio. GitHub Pages se actualiza solo en uno o dos minutos.

## Datos guardados

El avance de las tarjetas, las mejores marcas de Parejas y la opción de saltar el tutorial se guardan en el `localStorage` del navegador de cada persona. Cada uno tiene su propio progreso, y si cambia de navegador o de equipo empieza de cero.

## Pendientes

- **Precios por confirmar:** Soda, Mocaccino y Té en sobres. Mientras no tengan precio, quedan desactivados en el POS.
- **Algunos precios** se tomaron de la carta en PDF y están marcados para verificar (`v:1`).
- **Productos sin foto:**
  - Sándwich Caprese, Sándwich Pollo habanero;
  - Pandewaffle, Pan de bono, Almojábana;
  - Helado de vainilla, Brownie con helado, Galleta al sartén;
  - Rollos de canela, Cuchareable;
  - Espresso doble, Matcha latte, Chocolate caliente;
  - Té chai, Té en sobres;
  - Iced latte, Iced coffee, Iced matcha latte.
- **Alérgenos:** se marcan según la carta y las recetas. Ante una alergia confirmada, verifique siempre con cocina.
