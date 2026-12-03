<script setup lang="ts">
type Paso = 'correo' | 'codigo' | 'contrasena'

interface ErrorApi {
  data?: { message?: string | string[] }
}

const config = useRuntimeConfig()
const paso = ref<Paso>('correo')
const correo = ref('')
const codigo = ref('')
const tokenRecuperacion = ref('')
const nuevaContrasena = ref('')
const confirmarContrasena = ref('')
const mensaje = ref('')
const error = ref('')
const cargando = ref(false)
const segundosReenvio = ref(0)
let temporizadorReenvio: ReturnType<typeof setInterval> | undefined

const titulos: Record<Paso, string> = {
  correo: 'Recupera tu cuenta',
  codigo: 'Revisa tu correo',
  contrasena: 'Crea una nueva contraseña',
}

const descripciones = computed<Record<Paso, string>>(() => ({
  correo: 'Te enviaremos un código de verificación para proteger tu cuenta.',
  codigo: `Ingresa el código de 6 dígitos enviado a ${correo.value}.`,
  contrasena: 'Elige una contraseña segura para volver a ingresar.',
}))

function iniciarEsperaReenvio() {
  segundosReenvio.value = 60
  if (temporizadorReenvio) clearInterval(temporizadorReenvio)
  temporizadorReenvio = setInterval(() => {
    segundosReenvio.value = Math.max(0, segundosReenvio.value - 1)
    if (segundosReenvio.value === 0 && temporizadorReenvio) {
      clearInterval(temporizadorReenvio)
      temporizadorReenvio = undefined
    }
  }, 1000)
}

onBeforeUnmount(() => {
  if (temporizadorReenvio) clearInterval(temporizadorReenvio)
})

function mensajeDeError(errorApi: unknown, predeterminado: string): string {
  if (typeof errorApi !== 'object' || errorApi === null || !('data' in errorApi)) {
    return predeterminado
  }

  const data = (errorApi as ErrorApi).data
  if (Array.isArray(data?.message)) return data.message.join('. ')
  return data?.message || predeterminado
}

async function solicitarCodigo() {
  error.value = ''
  mensaje.value = ''
  cargando.value = true

  try {
    await $fetch('/auth/forgot-password', {
      baseURL: config.public.apiBase,
      method: 'POST',
      body: { email: correo.value.trim() },
    })
    paso.value = 'codigo'
    mensaje.value = 'Si el correo está registrado, recibirás un código para continuar.'
    iniciarEsperaReenvio()
  } catch (errorApi: unknown) {
    error.value = mensajeDeError(errorApi, 'No se pudo solicitar el código. Inténtalo más tarde.')
  } finally {
    cargando.value = false
  }
}

async function verificarCodigo() {
  error.value = ''
  mensaje.value = ''
  cargando.value = true

  try {
    const respuesta = await $fetch<{ token: string }>('/auth/verify-reset-code', {
      baseURL: config.public.apiBase,
      method: 'POST',
      body: { email: correo.value.trim(), code: codigo.value.trim() },
    })
    tokenRecuperacion.value = respuesta.token
    paso.value = 'contrasena'
  } catch (errorApi: unknown) {
    error.value = mensajeDeError(errorApi, 'El código no es válido o expiró.')
  } finally {
    cargando.value = false
  }
}

async function cambiarContrasena() {
  error.value = ''
  mensaje.value = ''

  if (nuevaContrasena.value !== confirmarContrasena.value) {
    error.value = 'Las contraseñas no coinciden.'
    return
  }

  if (!/^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?=.*[^A-Za-z0-9]).{8,128}$/.test(nuevaContrasena.value)) {
    error.value = 'Usa entre 8 y 128 caracteres, con mayúscula, minúscula, número y símbolo.'
    return
  }

  cargando.value = true
  try {
    await $fetch('/auth/reset-password', {
      baseURL: config.public.apiBase,
      method: 'POST',
      body: { token: tokenRecuperacion.value, newPassword: nuevaContrasena.value },
    })
    await navigateTo('/login?passwordReset=exitoso', { replace: true })
  } catch (errorApi: unknown) {
    error.value = mensajeDeError(errorApi, 'No se pudo cambiar la contraseña. Solicita un nuevo código.')
  } finally {
    cargando.value = false
  }
}

function usarOtroCorreo() {
  paso.value = 'correo'
  codigo.value = ''
  tokenRecuperacion.value = ''
  nuevaContrasena.value = ''
  confirmarContrasena.value = ''
  mensaje.value = ''
  error.value = ''
}

async function enviarFormulario() {
  if (paso.value === 'correo') return solicitarCodigo()
  if (paso.value === 'codigo') return verificarCodigo()
  return cambiarContrasena()
}
</script>

<template>
  <main class="recuperacion-page">
    <section class="recuperacion-card" aria-labelledby="recuperacion-title">
      <NuxtLink class="recuperacion-volver" to="/login">
        <span aria-hidden="true">←</span> Volver al inicio de sesión
      </NuxtLink>

      <header class="recuperacion-cabecera">
        <BrandLogo size="large" />
        <span class="recuperacion-etiqueta">SEGURIDAD DAN’STAMP</span>
        <h1 id="recuperacion-title">{{ titulos[paso] }}</h1>
        <p>{{ descripciones[paso] }}</p>
      </header>

      <ol class="recuperacion-pasos" aria-label="Pasos para recuperar la cuenta">
        <li :class="{ actual: paso === 'correo', completado: paso !== 'correo' }">Correo</li>
        <li :class="{ actual: paso === 'codigo', completado: paso === 'contrasena' }">Código</li>
        <li :class="{ actual: paso === 'contrasena' }">Nueva contraseña</li>
      </ol>

      <form class="recuperacion-formulario" @submit.prevent="enviarFormulario">
        <label v-if="paso === 'correo'" for="correo-recuperacion">
          Correo electrónico
          <input
            id="correo-recuperacion"
            v-model="correo"
            type="email"
            autocomplete="email"
            placeholder="tunombre@correo.com"
            required
          />
        </label>

        <label v-else-if="paso === 'codigo'" for="codigo-recuperacion">
          Código de 6 dígitos
          <input
            id="codigo-recuperacion"
            v-model="codigo"
            type="text"
            inputmode="numeric"
            autocomplete="one-time-code"
            pattern="[0-9]{6}"
            maxlength="6"
            placeholder="000000"
            required
          />
        </label>

        <template v-else>
          <label for="nueva-contrasena">
            Nueva contraseña
            <input
              id="nueva-contrasena"
              v-model="nuevaContrasena"
              type="password"
              autocomplete="new-password"
              minlength="8"
              maxlength="128"
              placeholder="Escribe una contraseña segura"
              required
            />
          </label>
          <label for="confirmar-contrasena">
            Confirmar contraseña
            <input
              id="confirmar-contrasena"
              v-model="confirmarContrasena"
              type="password"
              autocomplete="new-password"
              minlength="8"
              maxlength="128"
              placeholder="Repite la contraseña"
              required
            />
          </label>
          <p class="recuperacion-ayuda">Debe incluir mayúscula, minúscula, número y símbolo.</p>
        </template>

        <p v-if="mensaje" class="recuperacion-mensaje" role="status">{{ mensaje }}</p>
        <p v-if="error" class="recuperacion-error" role="alert">{{ error }}</p>

        <button class="recuperacion-enviar" type="submit" :disabled="cargando">
          {{ cargando ? 'Procesando...' : paso === 'correo' ? 'Enviar código' : paso === 'codigo' ? 'Verificar código' : 'Cambiar contraseña' }}
          <span aria-hidden="true">→</span>
        </button>
      </form>

      <div v-if="paso === 'codigo'" class="recuperacion-acciones">
        <button type="button" :disabled="segundosReenvio > 0 || cargando" @click="solicitarCodigo">
          {{ segundosReenvio > 0 ? `Reenviar código en ${segundosReenvio}s` : 'Reenviar código' }}
        </button>
        <button type="button" @click="usarOtroCorreo">Cambiar correo</button>
      </div>
      <button v-else-if="paso === 'contrasena'" class="recuperacion-cambiar-correo" type="button" @click="usarOtroCorreo">
        Solicitar otro código
      </button>

      <p class="recuperacion-nota">
        <span class="mdi mdi-shield-check-outline" aria-hidden="true"></span>
        El código vence en 10 minutos y solo se puede usar una vez.
      </p>
    </section>
  </main>
</template>

<style>
@import url('https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;700&family=Space+Grotesk:wght@500;600;700&display=swap');
@import url('@mdi/font/css/materialdesignicons.css');

.recuperacion-page {
  min-height: 100vh;
  display: grid;
  place-items: center;
  padding: 24px;
  color: #30243a;
  background:
    radial-gradient(ellipse at 12% 10%, rgba(245, 196, 237, .8), transparent 34%),
    radial-gradient(ellipse at 90% 90%, rgba(220, 198, 246, .8), transparent 36%),
    #fbf7fc;
  font-family: 'DM Sans', sans-serif;
}

.recuperacion-card {
  width: min(100%, 520px);
  padding: clamp(26px, 6vw, 52px);
  border: 1px solid rgba(255, 255, 255, .9);
  border-radius: 28px;
  background: rgba(255, 255, 255, .94);
  box-shadow: 0 25px 80px rgba(81, 46, 95, .15);
}

.recuperacion-volver { display: inline-flex; align-items: center; gap: 8px; color: #8f3994; font-size: 13px; font-weight: 700; text-decoration: none; }
.recuperacion-volver:hover { color: #6f2879; }
.recuperacion-cabecera { display: grid; justify-items: center; margin: 30px 0 24px; text-align: center; }
.recuperacion-cabecera .brand-logo { width: 76px; height: 76px; margin-bottom: 16px; }
.recuperacion-etiqueta { color: #99549f; font-size: 10px; font-weight: 700; letter-spacing: .14em; }
.recuperacion-cabecera h1 { margin: 12px 0 0; color: #35243e; font-family: 'Space Grotesk', sans-serif; font-size: clamp(25px, 6vw, 34px); letter-spacing: -.05em; }
.recuperacion-cabecera > p { margin: 9px 0 0; color: #827587; font-size: 14px; line-height: 1.6; }
.recuperacion-pasos { display: grid; grid-template-columns: repeat(3, 1fr); gap: 8px; margin: 0 0 28px; padding: 0; list-style: none; }
.recuperacion-pasos li { padding: 9px 5px; border-bottom: 3px solid #eee7ef; color: #a194a5; font-size: 11px; text-align: center; transition: color .2s, border-color .2s; }
.recuperacion-pasos li.actual, .recuperacion-pasos li.completado { border-color: #bf59bd; color: #8e328f; font-weight: 700; }
.recuperacion-formulario { display: grid; gap: 17px; }
.recuperacion-formulario label { display: grid; gap: 8px; color: #514257; font-size: 13px; font-weight: 700; }
.recuperacion-formulario input { width: 100%; min-height: 52px; padding: 0 15px; border: 1px solid #e8dfe9; border-radius: 13px; outline: 0; color: #35243e; background: #fdfbfd; font: inherit; font-size: 14px; transition: border-color .2s, box-shadow .2s; }
.recuperacion-formulario input:focus { border-color: #c86bc6; background: white; box-shadow: 0 0 0 4px rgba(197, 99, 197, .13); }
#codigo-recuperacion { font-family: 'Space Grotesk', sans-serif; font-size: 24px; font-weight: 700; letter-spacing: .35em; text-align: center; }
.recuperacion-ayuda { margin: -7px 0 0; color: #887b8b; font-size: 12px; line-height: 1.5; }
.recuperacion-mensaje, .recuperacion-error { margin: 0; padding: 12px 14px; border: 1px solid #f0d7ef; border-radius: 12px; color: #8e328f; background: #fdf6fd; font-size: 12px; line-height: 1.5; }
.recuperacion-error { border-color: #f1d8dd; color: #9c2a52; background: #fff5f6; }
.recuperacion-enviar { min-height: 52px; display: flex; align-items: center; justify-content: space-between; padding: 0 18px; border: 0; border-radius: 13px; color: white; background: linear-gradient(105deg, #a443ac, #cb5cbf); box-shadow: 0 9px 20px rgba(175, 70, 177, .2); cursor: pointer; font: inherit; font-size: 14px; font-weight: 700; transition: transform .2s, box-shadow .2s; }
.recuperacion-enviar:hover:not(:disabled) { transform: translateY(-2px); box-shadow: 0 13px 25px rgba(175, 70, 177, .28); }
.recuperacion-enviar:disabled { cursor: wait; opacity: .7; }
.recuperacion-acciones { display: flex; justify-content: space-between; gap: 12px; margin-top: 16px; }
.recuperacion-acciones button, .recuperacion-cambiar-correo { padding: 5px 0; border: 0; color: #8f3994; background: transparent; cursor: pointer; font: inherit; font-size: 12px; font-weight: 700; }
.recuperacion-acciones button:hover:not(:disabled), .recuperacion-cambiar-correo:hover { text-decoration: underline; }
.recuperacion-acciones button:disabled { color: #a99cab; cursor: not-allowed; }
.recuperacion-cambiar-correo { display: block; margin: 16px auto 0; }
.recuperacion-nota { display: flex; align-items: center; justify-content: center; gap: 7px; margin: 25px 0 0; color: #998b9c; font-size: 11px; text-align: center; }
.recuperacion-nota .mdi { color: #9e6acb; font-size: 16px; }
.recuperacion-volver:focus-visible, .recuperacion-enviar:focus-visible, .recuperacion-acciones button:focus-visible, .recuperacion-cambiar-correo:focus-visible { outline: 3px solid rgba(197, 99, 197, .35); outline-offset: 3px; }

@media (max-width: 480px) {
  .recuperacion-page { padding: 14px; }
  .recuperacion-card { border-radius: 22px; }
  .recuperacion-acciones { align-items: flex-start; flex-direction: column; }
}
</style>
