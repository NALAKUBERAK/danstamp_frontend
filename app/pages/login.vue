<script setup lang="ts">
const email = ref('')
const password = ref('')
const mostrarPassword = ref(false)
const route = useRoute()
const mensaje = ref(
  route.query.registro === 'exitoso'
    ? 'Cuenta creada correctamente. Inicia sesión para continuar.'
    : route.query.passwordReset === 'exitoso'
      ? 'Contraseña restablecida. Ya puedes iniciar sesión.'
      : '',
)
const cargando = ref(false)
const config = useRuntimeConfig()

async function iniciarSesion() {
  if (!email.value || !password.value) {
    mensaje.value = 'Completa tu correo y contraseña para continuar.'
    return
  }

  cargando.value = true
  mensaje.value = ''

  try {
    const respuesta = await $fetch<{
      user: { id: number; email: string; fullName: string; role: string }
      token: string
    }>(
      '/auth/login',
      {
        baseURL: config.public.apiBase,
        method: 'POST',
        body: {
          email: email.value.trim(),
          password: password.value,
        },
      },
    )

    const rutasPorRol: Record<string, string> = {
      admin: '/admin',
      cliente: '/catalogo',
      empleado: '/admin',
    }
    const rol = respuesta.user.role.trim().toLowerCase()
    const rutaSolicitada = typeof route.query.redirect === 'string'
      && route.query.redirect === '/catalogo'
      && rol === 'cliente'
      ? route.query.redirect
      : undefined
    const ruta = rutaSolicitada ?? rutasPorRol[rol]

    if (!ruta) {
      mensaje.value = 'El tipo de usuario de esta cuenta no tiene una vista asignada.'
      return
    }

    localStorage.setItem('authToken', respuesta.token)
    localStorage.setItem('authUser', JSON.stringify(respuesta.user))
    await navigateTo(ruta, { replace: true })
  } catch (error: unknown) {
    const fetchError = error as {
      statusCode?: number
      statusMessage?: string
      data?: { message?: string | string[] }
    }
    const backendMessage = fetchError.data?.message

    if (Array.isArray(backendMessage)) {
      mensaje.value = backendMessage.join('. ')
    } else if (backendMessage) {
      mensaje.value = backendMessage
    } else if (fetchError.statusCode === 429) {
      mensaje.value = 'Demasiados intentos. Espera unos minutos antes de volver a intentar.'
    } else {
      mensaje.value = 'No fue posible conectar con el servidor.'
    }
  } finally {
    cargando.value = false
  }
}
</script>

<template>
  <main class="login-page">
    <div class="login-shell">
      <section class="login-copy" aria-label="Mensaje de bienvenida">
        <NuxtLink to="/principal" class="boton-inicio" aria-label="Regresar al inicio">
          <span aria-hidden="true">←</span> Inicio
        </NuxtLink>

        <div class="login-mensaje-portada">
          <div class="login-marca">
            <BrandLogo size="large" />
            <span>DAN’STAMP</span>
          </div>
          <p class="login-etiqueta"><span></span> TU ESPACIO CREATIVO</p>
          <h1>Qué bueno<br />verte <span>de nuevo.</span></h1>
          <p class="login-descripcion">Ingresa a tu cuenta y sigue dando forma a tus ideas.</p>
        </div>

        <div class="login-ilustracion" aria-hidden="true">
          <div class="ilustracion-anillo anillo-externo"></div>
          <div class="ilustracion-anillo anillo-interno"></div>
          <div class="ilustracion-tarjeta">
            <span class="tarjeta-icono">✦</span>
            <span class="tarjeta-linea linea-larga"></span>
            <span class="tarjeta-linea linea-corta"></span>
            <span class="tarjeta-sello">DS</span>
          </div>
          <span class="ilustracion-punto punto-uno"></span>
          <span class="ilustracion-punto punto-dos"></span>
          <span class="ilustracion-punto punto-tres"></span>
        </div>

        <p class="login-pie">Diseña. Crea. Inspira.</p>
      </section>

      <section class="login-panel" aria-labelledby="login-title">
        <div class="login-cabecera">
          <span class="login-chip"><span aria-hidden="true">✦</span> PORTAL DE CLIENTES</span>
          <h2 id="login-title">Inicia sesión</h2>
          <p>Bienvenido de vuelta. Ingresa tus datos para continuar.</p>
        </div>

        <form class="login-formulario" @submit.prevent="iniciarSesion">
          <div class="campo-login">
            <label for="email">Correo electrónico</label>
            <div class="entrada-con-icono">
              <span class="mdi mdi-email-outline entrada-icono" aria-hidden="true"></span>
              <input id="email" v-model="email" type="email" autocomplete="email" placeholder="tunombre@correo.com" required />
            </div>
          </div>

          <div class="campo-login">
            <label for="password">Contraseña</label>
            <div class="entrada-con-icono">
              <span class="mdi mdi-lock-outline entrada-icono" aria-hidden="true"></span>
              <input
                id="password"
                v-model="password"
                :type="mostrarPassword ? 'text' : 'password'"
                autocomplete="current-password"
                placeholder="Ingresa tu contraseña"
                required
              />
              <button
                class="alternar-password"
                type="button"
                :aria-label="mostrarPassword ? 'Ocultar contraseña' : 'Mostrar contraseña'"
                :aria-pressed="mostrarPassword"
                @click="mostrarPassword = !mostrarPassword"
              >
                <span class="mdi" :class="mostrarPassword ? 'mdi-eye-off-outline' : 'mdi-eye-outline'" aria-hidden="true"></span>
              </button>
            </div>
          </div>

          <NuxtLink class="login-recuperar" to="/recuperar-contrasena">
            ¿Olvidaste tu contraseña?
          </NuxtLink>

          <p v-if="mensaje" class="login-mensaje" role="status">{{ mensaje }}</p>

          <button class="boton-ingresar" type="submit" :disabled="cargando">
            <span>{{ cargando ? 'Ingresando...' : 'Ingresar a mi cuenta' }}</span>
            <span class="mdi mdi-arrow-right" aria-hidden="true"></span>
          </button>
        </form>

        <div class="login-separador"><span>¿Aún no tienes cuenta?</span></div>
        <NuxtLink to="/registro" class="boton-registro">
          Crear una cuenta <span aria-hidden="true">↗</span>
        </NuxtLink>

        <p class="login-ayuda"><span class="mdi mdi-shield-check-outline" aria-hidden="true"></span> Tus datos están protegidos.</p>
      </section>
    </div>
  </main>
</template>

<style>
@import url('https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;700&family=Space+Grotesk:wght@500;600;700&display=swap');
@import url('@mdi/font/css/materialdesignicons.css');

.login-page {
  --login-rosa: #d553c7;
  --login-lila: #9e6acb;
  --login-tinta: #30243a;
  min-height: 100vh;
  display: grid;
  place-items: center;
  padding: clamp(16px, 3.5vw, 48px);
  color: var(--login-tinta);
  background:
    radial-gradient(ellipse at 12% 10%, rgba(245, 196, 237, .8), transparent 34%),
    radial-gradient(ellipse at 90% 90%, rgba(220, 198, 246, .8), transparent 36%),
    #fbf7fc;
  font-family: 'DM Sans', sans-serif;
}

.login-shell {
  width: min(100%, 1320px);
  min-height: min(790px, calc(100vh - 2 * clamp(16px, 3.5vw, 48px)));
  display: grid;
  grid-template-columns: minmax(0, 1.05fr) minmax(420px, .95fr);
  overflow: hidden;
  border: 1px solid rgba(255, 255, 255, .9);
  border-radius: 32px;
  background: white;
  box-shadow: 0 30px 90px rgba(81, 46, 95, .15);
}

.login-copy {
  position: relative;
  isolation: isolate;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  min-width: 0;
  overflow: hidden;
  padding: clamp(32px, 5vw, 68px);
  color: white;
  background:
    radial-gradient(ellipse at 88% 5%, rgba(246, 163, 235, .38), transparent 34%),
    linear-gradient(145deg, #793c9a 0%, #a744ae 52%, #d568c5 100%);
}

.login-copy::before,
.login-copy::after {
  position: absolute;
  z-index: -1;
  content: '';
  border: 1px solid rgba(255, 255, 255, .13);
  border-radius: 50%;
}

.login-copy::before { width: 470px; height: 470px; right: -210px; top: 17%; }
.login-copy::after { width: 350px; height: 350px; right: -150px; top: 25%; }

.boton-inicio {
  width: fit-content;
  display: inline-flex;
  align-items: center;
  gap: 9px;
  padding: 10px 15px;
  border: 1px solid rgba(255, 255, 255, .32);
  border-radius: 24px;
  color: white;
  background: rgba(255, 255, 255, .1);
  font-size: 13px;
  font-weight: 700;
  text-decoration: none;
  transition: background .2s, transform .2s;
}

.boton-inicio:hover { transform: translateX(-3px); background: rgba(255, 255, 255, .2); }

.login-marca { display: flex; flex-direction: column; align-items: center; gap: 12px; margin: 0 auto 34px; }
.login-marca > span { font-family: 'Space Grotesk', sans-serif; font-size: 15px; font-weight: 700; letter-spacing: .2em; }
.login-marca .brand-logo { width: 148px; height: 148px; filter: drop-shadow(0 8px 18px rgba(49, 18, 60, .3)); transition: transform .3s ease; }
.login-marca .brand-logo:hover { transform: scale(1.08) rotate(-4deg); }
.login-mensaje-portada { position: relative; z-index: 1; margin: auto 0; padding: 60px 0 20px; }
.login-etiqueta { display: flex; align-items: center; gap: 9px; margin: 0 0 20px; color: rgba(255, 255, 255, .78); font-size: 11px; font-weight: 700; letter-spacing: .18em; }
.login-etiqueta span { width: 7px; height: 7px; border-radius: 50%; background: #f6b9eb; box-shadow: 0 0 0 5px rgba(246, 185, 235, .15); }
.login-mensaje-portada h1 { max-width: 600px; margin: 0; font-family: 'Space Grotesk', sans-serif; font-size: clamp(3rem, 5.2vw, 5.2rem); font-weight: 600; letter-spacing: -.065em; line-height: .99; }
.login-mensaje-portada h1 span { color: #f6c2ee; }
.login-descripcion { max-width: 360px; margin: 22px 0 0; color: rgba(255, 255, 255, .78); font-size: 16px; line-height: 1.7; }
.login-pie { margin: 24px 0 0; color: rgba(255, 255, 255, .72); font-size: 13px; letter-spacing: .12em; }

.login-ilustracion { position: absolute; width: 300px; height: 300px; right: -115px; bottom: 60px; display: grid; place-items: center; opacity: .8; transition: transform .5s ease; }
.login-copy:hover .login-ilustracion { transform: rotate(4deg) translateY(-6px); }
.ilustracion-anillo { position: absolute; border: 1px solid rgba(255, 255, 255, .24); border-radius: 50%; }
.anillo-externo { inset: 14px; }
.anillo-interno { inset: 43px; border-style: dashed; }
.ilustracion-tarjeta { position: relative; width: 150px; height: 180px; padding: 24px 20px; border: 1px solid rgba(255, 255, 255, .65); border-radius: 20px; background: linear-gradient(145deg, rgba(255,255,255,.27), rgba(255,255,255,.08)); box-shadow: 0 20px 50px rgba(54, 18, 66, .22); backdrop-filter: blur(10px); transform: rotate(-9deg); }
.tarjeta-icono { display: block; margin-bottom: 22px; color: #ffe2a8; font-size: 29px; }
.tarjeta-linea { display: block; height: 6px; margin: 9px 0; border-radius: 9px; background: rgba(255, 255, 255, .6); }
.linea-larga { width: 100%; }
.linea-corta { width: 62%; }
.tarjeta-sello { position: absolute; right: 15px; bottom: 15px; display: grid; width: 34px; height: 34px; place-items: center; border: 1px solid rgba(255, 255, 255, .55); border-radius: 50%; color: white; font-family: 'Space Grotesk', sans-serif; font-size: 11px; font-weight: 700; }
.ilustracion-punto { position: absolute; border-radius: 50%; background: #f9d1f1; box-shadow: 0 0 24px rgba(255, 255, 255, .5); animation: flotar 3s ease-in-out infinite; }
.punto-uno { width: 9px; height: 9px; top: 31px; right: 73px; }
.punto-dos { width: 6px; height: 6px; bottom: 57px; left: 38px; animation-delay: .6s; }
.punto-tres { width: 7px; height: 7px; top: 84px; left: 30px; animation-delay: 1.2s; }
@keyframes flotar { 50% { transform: translateY(-8px); opacity: .55; } }

.login-panel {
  display: flex;
  flex-direction: column;
  justify-content: center;
  width: 100%;
  max-width: 590px;
  margin: 0 auto;
  padding: clamp(36px, 5.5vw, 76px);
}

.login-cabecera { margin-bottom: 34px; }
.login-chip { display: inline-flex; align-items: center; gap: 7px; margin-bottom: 23px; padding: 8px 12px; border-radius: 20px; color: #9b499d; background: #fbf0fb; font-size: 10px; font-weight: 700; letter-spacing: .11em; }
.login-chip span { color: var(--login-rosa); }
.login-cabecera h2 { margin: 0; color: #35243e; font-family: 'Space Grotesk', sans-serif; font-size: clamp(2rem, 3vw, 2.7rem); font-weight: 600; letter-spacing: -.055em; }
.login-cabecera > p { margin: 10px 0 0; color: #827587; font-size: 14px; line-height: 1.6; }
.login-formulario { display: grid; gap: 21px; width: 100%; margin: 0; }
.campo-login { display: grid; gap: 9px; }
.campo-login label { color: #514257; font-size: 13px; font-weight: 700; }
.entrada-con-icono { position: relative; display: flex; align-items: center; }
.entrada-icono { position: absolute; left: 16px; color: #a68eac; font-size: 19px; pointer-events: none; transition: color .2s; }
.entrada-con-icono:focus-within .entrada-icono { color: #b348b5; }
.entrada-con-icono input { width: 100%; height: 56px; padding: 0 48px; border: 1px solid #e8dfe9; border-radius: 15px; outline: none; color: #35243e; background: #fdfbfd; font: inherit; font-size: 14px; transition: border-color .2s, box-shadow .2s, background .2s; }
.entrada-con-icono input::placeholder { color: #b1a6b5; }
.entrada-con-icono input:focus { border-color: #c86bc6; background: white; box-shadow: 0 0 0 4px rgba(197, 99, 197, .13); }
.alternar-password { position: absolute; right: 10px; display: grid; width: 38px; height: 38px; place-items: center; border: 0; border-radius: 11px; color: #9c8ba1; background: transparent; cursor: pointer; font-size: 19px; transition: color .2s, background .2s; }
.alternar-password:hover { color: #9c399e; background: #f8edf8; }
.login-recuperar { justify-self: end; margin-top: -9px; color: #934399; font-size: 12px; font-weight: 700; text-decoration: none; }
.login-recuperar:hover { color: #6f2879; text-decoration: underline; }
.alternar-password:focus-visible, .boton-ingresar:focus-visible, .boton-registro:focus-visible, .boton-inicio:focus-visible { outline: 3px solid rgba(197, 99, 197, .35); outline-offset: 3px; }
.login-mensaje { margin: -5px 0 0; padding: 12px 14px; border: 1px solid #f0d7ef; border-radius: 12px; color: #8e328f; background: #fdf6fd; font-size: 12px; line-height: 1.5; }
.boton-ingresar { width: 100%; min-height: 56px; display: flex; align-items: center; justify-content: space-between; margin-top: 3px; padding: 0 20px; border: 0; border-radius: 15px; color: white; background: linear-gradient(105deg, #a443ac, #cb5cbf); box-shadow: 0 10px 22px rgba(175, 70, 177, .23); cursor: pointer; font: inherit; font-size: 14px; font-weight: 700; transition: transform .2s, box-shadow .2s, filter .2s; }
.boton-ingresar .mdi { font-size: 20px; transition: transform .2s; }
.boton-ingresar:hover:not(:disabled) { transform: translateY(-2px); box-shadow: 0 14px 26px rgba(175, 70, 177, .3); filter: saturate(1.08); }
.boton-ingresar:hover:not(:disabled) .mdi { transform: translateX(4px); }
.boton-ingresar:disabled { cursor: wait; opacity: .72; }
.login-separador { display: flex; align-items: center; gap: 14px; margin: 29px 0 18px; color: #9c8fa1; font-size: 12px; white-space: nowrap; }
.login-separador::before, .login-separador::after { height: 1px; flex: 1; content: ''; background: #eee7ef; }
.boton-registro { min-height: 52px; display: flex; align-items: center; justify-content: center; gap: 9px; border: 1px solid #e8d8eb; border-radius: 15px; color: #8f3994; background: white; font-size: 14px; font-weight: 700; text-decoration: none; transition: border-color .2s, background .2s, transform .2s; }
.boton-registro:hover { transform: translateY(-1px); border-color: #d4a0d7; background: #fdf8fd; }
.login-ayuda { display: flex; align-items: center; justify-content: center; gap: 7px; margin: 30px 0 0; color: #9a8d9f; font-size: 12px; }
.login-ayuda .mdi { color: #9e6acb; font-size: 16px; }

@media (max-width: 900px) {
  .login-shell { grid-template-columns: minmax(0, .9fr) minmax(390px, 1.1fr); }
  .login-ilustracion { right: -90px; opacity: .55; }
  .login-mensaje-portada h1 { font-size: clamp(2.8rem, 6vw, 4rem); }
}

@media (max-width: 700px) {
  .login-page { display: block; padding: 14px; }
  .login-shell { width: min(100%, 520px); min-height: auto; margin: 0 auto; grid-template-columns: 1fr; border-radius: 25px; }
  .login-copy { min-height: 315px; padding: 24px 26px 26px; }
  .login-copy::before { width: 320px; height: 320px; right: -170px; top: -90px; }
  .login-copy::after { width: 250px; height: 250px; right: -130px; top: -50px; }
  .boton-inicio { padding: 8px 12px; font-size: 12px; }
  .login-marca { gap: 8px; margin-bottom: 23px; }
  .login-marca .brand-logo { width: 112px; height: 112px; }
  .login-marca > span { font-size: 12px; }
  .login-mensaje-portada { margin: auto 0 0; padding: 24px 0 0; }
  .login-etiqueta { margin-bottom: 12px; font-size: 9px; }
  .login-mensaje-portada h1 { font-size: clamp(2.4rem, 10vw, 3.4rem); }
  .login-descripcion { max-width: 260px; margin-top: 12px; font-size: 13px; }
  .login-pie { margin-top: 20px; font-size: 11px; }
  .login-ilustracion { display: none; }
  .login-panel { padding: 34px clamp(23px, 7vw, 42px) 30px; }
  .login-cabecera { margin-bottom: 27px; }
  .login-chip { margin-bottom: 17px; }
  .login-cabecera h2 { font-size: 2rem; }
  .login-ayuda { margin-top: 24px; }
}

@media (prefers-reduced-motion: reduce) {
  .login-page *, .login-page *::before, .login-page *::after { scroll-behavior: auto !important; animation-duration: .01ms !important; animation-iteration-count: 1 !important; transition-duration: .01ms !important; }
}
</style>
