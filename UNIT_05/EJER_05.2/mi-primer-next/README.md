This is a [Next.js](https://nextjs.org) project bootstrapped with [`create-next-app`](https://nextjs.org/docs/app/api-reference/cli/create-next-app).

## Getting Started

First, run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing the page by modifying `app/page.tsx`. The page auto-updates as you edit the file.

This project uses [`next/font`](https://nextjs.org/docs/app/building-your-application/optimizing/fonts) to automatically optimize and load [Geist](https://vercel.com/font), a new font family for Vercel.

## Learn More

To learn more about Next.js, take a look at the following resources:

- [Next.js Documentation](https://nextjs.org/docs) - learn about Next.js features and API.
- [Learn Next.js](https://nextjs.org/learn) - an interactive Next.js tutorial.

You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js) - your feedback and contributions are welcome!

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.


Nombre y grupo: Jorge Camblor de Dios           ICS-IA            2º DAW

**Tabla 1 · El proyecto por dentro (parte 1).** Escribe para qué sirve cada elemento.

| Elemento          | Para qué sirve                        |
| ----------------- | ------------------------------------- |
| `app/`            | carpeta donde estan los archivos      |
| `app/page.tsx`    | la pagina principal                   |
| `app/layout.tsx`  | como se va a ver la pagina principal  |
| `app/globals.css` | el .css de toda la pagina             |
| `public/`         | donde esatn archivos adicionales      |
| `package.json`    | como se comporta la pagina            |
| `next.config.ts`  | la configuracion del servidor next    |
| `node_modules/`   | donde estan las bibliotecas           |

**Tabla 2 · Carpetas y rutas (parte 2).** Indica qué dirección crea cada archivo, o escribe «no es ruta» y explica por qué.

| Archivo                                               | Dirección o «no es ruta»                  | Explicación                                       |
| ----------------------------------------------------- | ----------------------------------------- | ------------------------------------------------- |
| `app/page.tsx`                                        | dirige a la pagina principal              | funciona como debe                                |
| `app/sobre/page.tsx`                                  | dirige a la pagina principal de sobre     | funciona como debe                                |
| `app/aulas/page.tsx`                                  | dirige a la pagina principal de sobre     | funciona como debe                                |
| `app/materiales/lista.tsx`                            | da error                                  | ya que la pagina no se llama page, no funcionara  |
| `app/aulas/horario/page.tsx` (imagina que lo creas)   | dirige a la pagina principal de horario   | funciona como debe                                |

**Pregunta 1 (parte 3).** Quieres mostrar un aviso en todas las páginas de la aplicación. ¿En qué archivo lo pondrías y por qué?

    lo pondria en el layout porque lo que ponga aqui se mostrara en todas las paginas

**Pregunta 2 (parte 4).** Primera frase del error que apareció y qué te dice Next.js:

    Basicamente next no es capaz de cargar el useState porque es solo de cliente

**Pregunta 3 (parte 4).** El nombre «Taller de informática» aparece en el código fuente de la página. ¿Qué te indica sobre cómo se ha generado `TarjetaAula`?

    Que es un children

**Pregunta 4 (parte 4).** `TarjetaAula` contiene a `BotonFavorita`, que es de cliente. ¿Por qué `TarjetaAula` no necesita `"use client"`?

    Porque el boton maneja lo que hace el cliente, mientras que TarjetaAula solo enseña, no requiere del cliente

**Tabla 3 · Resultado de `npm run build` (parte 5).**

| Ruta      | ○ o ƒ |
| --------- | ----- |
| `/`       | ○     |
| `/aulas`  | ○     |
| `/sobre`  | ○     |

**Tabla 4 · ¿Servidor o cliente? (parte 5).** Escribe «servidor» o «cliente» y justifícalo en una frase.

| Elemento                                                          | Servidor o cliente    | Justificación                                                     |
| ----------------------------------------------------------------- | --------------------- | ----------------------------------------------------------------- |
| `app/layout.tsx`                                                  | servidor              | Es lo que simpre se ve en la pagina, no requiere del cliente      |
| `TarjetaAula`                                                     | Serbidor              | Enseña informacion al cliente, no lo necesita                     |
| `BotonFavorita`                                                   | cliente               | Es un boton que pulsa el cliente, se requiere que este en el      |
| Un pie de página con texto fijo                                   | servidor              | Es algo del servidor que solo vee el cliente                      |
| Una lista de aulas leída de un array                              | servidor              | Es informacion dels ervidor                                       |
| Un campo de búsqueda que filtra mientras escribes (`onChange`)    | cliente               | En esto interactua el cliente, por lo que se requiere a el        |
| Un menú que se abre y se cierra al pulsar un botón                | cliente               | Es algo que interactua el cliente                                 |


## Hoja de respuestas EJER_05.2

**A. Direcciones del navegador (partes 2 y 3)**

| URL                               | Qué se ve                 | Código HTTP   |
| --------------------------------- | ------------------------- | ------------- |
| `/aulas/3`                        | Tallener de informatica   | 200           |
| `/aulas/99`                       | Pagina no encontrada      | 404           |
| `/aulas/abc`                      | Pagina no encontrada      | 404           |
| `/materiales`                     | Pagina no encontrada      | 404           |
| `/aulas?tipo=taller`              | Taller de informatica     | 200           | salio 1
| `/aulas?tipo=otra`                | Todas                     | 200           | salio 5
| `/aulas?tipo=taller&tipo=aula`    | Todas                     | 200           | salio 5

**B. Peticiones con curl (parte 5)**

| Orden                     | Código | Cuerpo de la respuesta |
| ------------------------- | ------ | ---------------------- |
| `/api/aulas`              |  |  |
| `/api/aulas?tipo=taller`  |  |  |
| `/api/aulas?tipo=otra`    |  |  |
| `/api/aulas/2`            |  |  |
| `/api/aulas/99`           |  |  |

**C. Predicción de ○ / ƒ (parte 6)**

| Ruta              | Predicción | Real | Motivo |
| ----------------- | ---------- | ---- | ------ |
| `/`               |  |  |  |
| `/sobre`          |  |  |  |
| `/aulas`          |  |  |  |
| `/aulas/[id]`     |  |  |  |
| `/api/aulas`      |  |  |  |
| `/api/aulas/[id]` |  |  |  |

**D. Lighthouse, accesibilidad (parte 4)**

| Página        | Puntuación inicial | Qué corregiste | Puntuación final |
| ------------- | ------------------ | -------------- | ---------------- |
| `/aulas`      |  |  |  |
| `/aulas/3`    |  |  |  |

**E. Preguntas**

1. Al cambiar el desplegable, ¿por qué el filtro se guarda en la URL en lugar de en un `useState`? Da dos ventajas.



2. ¿Por qué `FiltroTipo` necesita `"use client"` y `PaginaAulas` no? ¿Sigue siendo `PaginaAulas` de servidor aunque contenga a `FiltroTipo`?



3. En el experimento 4.3, ¿qué ocurrió con las etiquetas y por qué? ¿Por qué resuelve el problema un `Record<TipoAula, string>` con las clases escritas enteras?

Cambio como se aplica el color a las paginas y realmente no hubo ningun cambio. porque de la otra forma tiene que cargar las diferentes funciones siempre, con esto ya carga individualmente lo que tiene que cargar


4. Si añadieras un cuarto tipo, `"sala"`, a `TIPOS`, ¿qué te avisaría el compilador de que falta en `EtiquetaTipo` y en `ETIQUETAS_TIPO`?



5. ¿Por qué `esTipo` es mejor que escribir `tipo as TipoAula`?



6. ¿Qué diferencia ves entre `<Link>` y `<a>` al navegar entre aulas?



7. ¿Por qué `PaginaAulas` no hace `fetch("/api/aulas")` a la API que has creado?



8. ¿Qué aporta el enlace «Saltar al contenido» y a quién beneficia?



9. ¿Por qué `/aulas/99` devuelve un 404 de verdad y no una página con el texto «no existe» y código 200?

