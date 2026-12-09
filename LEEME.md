# Palmera Resort · cómo ponerlo online

Necesitas dos cuentas gratuitas: **Supabase** (guarda cuentas y partidas) y **Netlify** (publica la web). Unos 15 minutos.

## 1. Crear el proyecto en Supabase
1. Entra en https://supabase.com y pulsa **Start your project**. Regístrate (con GitHub o con tu correo).
2. Pulsa **New project**.
   - **Name:** `palmera-resort`
   - **Database Password:** inventa una y guárdala (no la usa el juego, pero Supabase la pide).
   - **Region:** la de Europa más cercana (por ejemplo *West EU (Ireland)* o *Central EU (Frankfurt)*).
   - Pulsa **Create new project** y espera un par de minutos a que termine.

## 2. Crear las tablas
1. En el menú de la izquierda, abre **SQL Editor** → **New query**.
2. Abre el archivo `supabase.sql` de esta carpeta, copia todo su contenido y pégalo.
3. Pulsa **Run**. Debe decir *Success. No rows returned*.

## 3. Permitir cuentas sin correo de confirmación
El juego usa nombre de jugador + contraseña, sin correo real, así que hay que quitar la confirmación por email:
1. Menú izquierdo → **Authentication** → **Sign In / Providers** (en algunas versiones: *Providers* → *Email*).
2. Desactiva **Confirm email** y pulsa **Save**.

## 4. Copiar tus claves al juego

> En tu caso este paso y los anteriores ya están hechos: `config.js` ya lleva tus claves.

1. Menú izquierdo → **Project Settings** (rueda dentada) → **API** (o *Data API*).
2. Copia **Project URL** y la clave **anon public**.
3. Abre `config.js` de esta carpeta con el Bloc de notas (o TextEdit) y sustituye los dos textos `PEGA_AQUI…` por esos valores, manteniendo las comillas. Guarda.

> La clave *anon public* está pensada para ir dentro de webs: la seguridad la ponen las reglas del paso 2. **Nunca** pegues la clave *service_role*.

## 5. Publicar la web en Netlify
1. Entra en https://app.netlify.com/drop (crea la cuenta si te la pide).
2. Arrastra **esta carpeta entera** (`palmera-online`) a la página.
3. En unos segundos tendrás un enlace del tipo `https://nombre-raro.netlify.app`.
4. Opcional: en **Site configuration → Change site name** puedes llamarla, por ejemplo, `palmera-resort` → `https://palmera-resort.netlify.app`.

¡Listo! Pasa ese enlace a tus amigos. Cada uno pulsa **Entrar → Crear una** y elige su nombre de jugador.

## Cómo se juega online
- Sin cuenta se puede jugar igual; la partida se guarda en ese navegador.
- Al crear la cuenta, la partida que tengas se sube a la nube y se guarda sola cada 30 segundos.
- Con la misma cuenta puedes seguir en el móvil o en otro ordenador.
- **Amigos:** clasificación, visitar islas y un regalo al día por amigo (2 conchas o 5 frutas).

## Para actualizar el juego más adelante
Cuando cambie algo, vuelve a Netlify → tu sitio → **Deploys** y arrastra la carpeta nueva. Recuerda copiar tu `config.js` con las claves a la carpeta nueva.
