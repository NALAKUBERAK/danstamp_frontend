<script setup lang="ts">
interface TipoDocumento {
  id_tipo_documento: number
  nombre: string
}

interface PerfilUsuario {
  id_usuario: number
  nombres: string
  apellidos: string
  email: string
  telefono: number
  direccion: string
  numero_documento: number
  isActive: boolean
  createdAt: string
  tipoDocumento: TipoDocumento
  role: { id_role: number; nombre: string }
}

interface PedidoResumen {
  id_pedido: number
  fecha_pedido: string
  total: string
  estado: string
}

interface DatosPerfil {
  nombres: string
  apellidos: string
  email: string
  telefono: string
  direccion: string
  numero_documento: string
  id_tipo_documento: string
}

const config = useRuntimeConfig()
const perfil = ref<PerfilUsuario | null>(null)
const token = ref('')
const tiposDocumento = ref<TipoDocumento[]>([])
const pedidos = ref<PedidoResumen[]>([])
const datos = ref<DatosPerfil>({
  nombres: '',
  apellidos: '',
  email: '',
  telefono: '',
  direccion: '',
  numero_documento: '',
  id_tipo_documento: '',
})
const cargando = ref(true)
const guardandoPerfil = ref(false)
const guardandoPassword = ref(false)
const editandoPerfil = ref(false)
const errorPerfil = ref('')
const errorTipos = ref('')
const errorPedidos = ref('')
const mensajePerfil = ref('')
const mensajePassword = ref('')
const errorPassword = ref('')
const passwordActual = ref('')
const passwordNueva = ref('')
const confirmarPassword = ref('')

const nombreCompleto = computed(() =>
  perfil.value ? `${perfil.value.nombres} ${perfil.value.apellidos}` : 'Mi perfil',
)
const iniciales = computed(() =>
  perfil.value
    ? `${perfil.value.nombres.charAt(0)}${perfil.value.apellidos.charAt(0)}`.toUpperCase()
    : 'DS',
)
const rol = computed(() => {
  const roles: Record<string, string> = {
    admin: 'Administrador',
    empleado: 'Empleado',
    cliente: 'Cliente',
  }
  return roles[perfil.value?.role.nombre || ''] || perfil.value?.role.nombre || 'Usuario'
})
const rutaPortal = computed(() => {
  if (perfil.value?.role.nombre === 'admin') return '/admin'
  if (perfil.value?.role.nombre === 'empleado') return '/empleado'
  return '/catalogo'
})
const textoPortal = computed(() => {
  if (perfil.value?.role.nombre === 'admin') return 'Panel de administración'
  if (perfil.value?.role.nombre === 'empleado') return 'Espacio de trabajo'
  return 'Explorar catálogo'
})
const rutaPedidos = computed(() => {
  if (perfil.value?.role.nombre === 'admin') return '/admin/pedidos'
  if (perfil.value?.role.nombre === 'empleado') return '/empleado'
  return '/mis-pedidos'
})
const tituloPedidos = computed(() => {
  if (perfil.value?.role.nombre === 'admin') return 'Pedidos del sistema'
  if (perfil.value?.role.nombre === 'empleado') return 'Pedidos asignados'
  return 'Mis pedidos'
})
const pedidosRecientes = computed(() =>
  [...pedidos.value]
    .sort((a, b) => new Date(b.fecha_pedido).getTime() - new Date(a.fecha_pedido).getTime())
    .slice(0, 3),
)

function cargarDatosFormulario(usuario: PerfilUsuario): void {
  datos.value = {
    nombres: usuario.nombres,
    apellidos: usuario.apellidos,
    email: usuario.email,
    telefono: String(usuario.telefono),
    direccion: usuario.direccion,
    numero_documento: String(usuario.numero_documento),
    id_tipo_documento: String(usuario.tipoDocumento.id_tipo_documento),
  }
}

function limpiarSesion(): void {
  localStorage.removeItem('authToken')
  localStorage.removeItem('authUser')
  window.dispatchEvent(new Event('danstamp-session-change'))
}

function mensajeDeError(error: unknown, predeterminado: string): string {
  const fetchError = error as {
    data?: { message?: string | string[] }
  }
  const mensaje = fetchError.data?.message
  if (Array.isArray(mensaje)) return mensaje.join('. ')
  return mensaje || predeterminado
}

async function cargarPerfil(): Promise<void> {
  const respuesta = await $fetch<{ user: PerfilUsuario }>('/auth/profile', {
    baseURL: config.public.apiBase,
    headers: { Authorization: `Bearer ${token.value}` },
  })
  perfil.value = respuesta.user
  cargarDatosFormulario(respuesta.user)

  const usuarioActual = JSON.parse(localStorage.getItem('authUser') || '{}') as Record<string, unknown>
  localStorage.setItem('authUser', JSON.stringify({
    ...usuarioActual,
    id: respuesta.user.id_usuario,
    fullName: `${respuesta.user.nombres} ${respuesta.user.apellidos}`,
    email: respuesta.user.email,
    role: respuesta.user.role.nombre,
  }))
  window.dispatchEvent(new Event('danstamp-session-change'))
}

async function cargarTiposDocumento(): Promise<void> {
  try {
    tiposDocumento.value = await $fetch<TipoDocumento[]>('/tipos-documento', {
      baseURL: config.public.apiBase,
    })
  } catch (error: unknown) {
    errorTipos.value = mensajeDeError(error, 'No se pudieron cargar los tipos de documento.')
    if (perfil.value) tiposDocumento.value = [perfil.value.tipoDocumento]
  }
}

async function cargarPedidos(): Promise<void> {
  try {
    pedidos.value = await $fetch<PedidoResumen[]>('/pedidos', {
      baseURL: config.public.apiBase,
      headers: { Authorization: `Bearer ${token.value}` },
    })
  } catch (error: unknown) {
    errorPedidos.value = mensajeDeError(error, 'No se pudo cargar el resumen de pedidos.')
  }
}

async function iniciarVista(): Promise<void> {
  token.value = localStorage.getItem('authToken') || ''
  if (!token.value) {
    await navigateTo('/login?redirect=/perfil', { replace: true })
    return
  }

  try {
    await cargarPerfil()
  } catch (error: unknown) {
    const fetchError = error as { statusCode?: number }
    if (fetchError.statusCode === 401 || fetchError.statusCode === 403) {
      limpiarSesion()
      await navigateTo('/login?redirect=/perfil', { replace: true })
      return
    }
    errorPerfil.value = mensajeDeError(error, 'No se pudo cargar tu perfil.')
  } finally {
    cargando.value = false
  }

  if (perfil.value) await Promise.all([cargarTiposDocumento(), cargarPedidos()])
}

async function guardarPerfil(): Promise<void> {
  errorPerfil.value = ''
  mensajePerfil.value = ''
  const telefono = Number(datos.value.telefono)
  const numeroDocumento = Number(datos.value.numero_documento)
  const idTipoDocumento = Number(datos.value.id_tipo_documento)

  if (!Number.isInteger(telefono) || telefono < 1 || !Number.isInteger(numeroDocumento) || numeroDocumento < 1) {
    errorPerfil.value = 'El teléfono y el número de documento deben ser números enteros válidos.'
    return
  }

  guardandoPerfil.value = true
  try {
    await $fetch('/auth/profile', {
      baseURL: config.public.apiBase,
      method: 'PATCH',
      headers: { Authorization: `Bearer ${token.value}` },
      body: {
        nombres: datos.value.nombres.trim(),
        apellidos: datos.value.apellidos.trim(),
        email: datos.value.email.trim(),
        telefono,
        direccion: datos.value.direccion.trim(),
        numero_documento: numeroDocumento,
        id_tipo_documento: idTipoDocumento,
      },
    })
    await cargarPerfil()
    editandoPerfil.value = false
    mensajePerfil.value = 'Tus datos se actualizaron correctamente.'
  } catch (error: unknown) {
    const fetchError = error as { statusCode?: number }
    if (fetchError.statusCode === 401) {
      limpiarSesion()
      await navigateTo('/login?redirect=/perfil', { replace: true })
      return
    }
    errorPerfil.value = mensajeDeError(error, 'No se pudieron guardar tus datos.')
  } finally {
    guardandoPerfil.value = false
  }
}

async function cambiarPassword(): Promise<void> {
  errorPassword.value = ''
  mensajePassword.value = ''
  if (passwordNueva.value !== confirmarPassword.value) {
    errorPassword.value = 'La confirmación no coincide con la nueva contraseña.'
    return
  }

  guardandoPassword.value = true
  try {
    await $fetch('/auth/change-password', {
      baseURL: config.public.apiBase,
      method: 'PATCH',
      headers: { Authorization: `Bearer ${token.value}` },
      body: {
        currentPassword: passwordActual.value,
        newPassword: passwordNueva.value,
      },
    })
    passwordActual.value = ''
    passwordNueva.value = ''
    confirmarPassword.value = ''
    mensajePassword.value = 'Tu contraseña se cambió correctamente.'
  } catch (error: unknown) {
    const fetchError = error as { statusCode?: number }
    if (fetchError.statusCode === 401) {
      limpiarSesion()
      await navigateTo('/login?redirect=/perfil', { replace: true })
      return
    }
    errorPassword.value = mensajeDeError(error, 'No se pudo cambiar la contraseña.')
  } finally {
    guardandoPassword.value = false
  }
}

function cancelarEdicion(): void {
  editandoPerfil.value = false
  errorPerfil.value = ''
  if (perfil.value) cargarDatosFormulario(perfil.value)
}

function etiquetaEstado(estado: string): string {
  const etiquetas: Record<string, string> = {
    pendiente: 'Pendiente',
    aprobado: 'Aprobado',
    rechazado: 'Rechazado',
    en_proceso: 'En proceso',
    terminado: 'Terminado',
    entregado: 'Entregado',
    cancelado: 'Cancelado',
    cotizacion: 'Cotización',
    cotizacion_enviada: 'Cotización enviada',
  }
  return etiquetas[estado] || estado.replaceAll('_', ' ')
}

function formatoFecha(fecha: string): string {
  return new Date(fecha).toLocaleDateString('es-CO', {
    day: '2-digit',
    month: 'short',
    year: 'numeric',
  })
}

function formatoMoneda(valor: string): string {
  return Number(valor).toLocaleString('es-CO', {
    style: 'currency',
    currency: 'COP',
    maximumFractionDigits: 0,
  })
}

onMounted(iniciarVista)
</script>

<template>
  <main class="perfil-page">
    <aside class="perfil-sidebar">
      <NuxtLink to="/principal" class="perfil-brand" aria-label="Ir al inicio"><BrandLogo size="medium" /></NuxtLink>
      <nav aria-label="Navegación de cuenta">
        <NuxtLink to="/principal"><span>⌂</span> Inicio</NuxtLink>
        <NuxtLink v-if="perfil?.role.nombre === 'cliente'" to="/catalogo"><span>▣</span> Catálogo</NuxtLink>
        <NuxtLink :to="rutaPedidos"><span>▤</span> {{ tituloPedidos }}</NuxtLink>
        <NuxtLink to="/perfil" class="activo"><span>♙</span> Mi perfil</NuxtLink>
      </nav>
      <div v-if="perfil" class="perfil-sidebar-user">
        <span class="avatar-mini">{{ iniciales }}</span>
        <span><strong>{{ nombreCompleto }}</strong><small>{{ rol }}</small></span>
      </div>
    </aside>

    <section class="perfil-main">
      <header class="perfil-topbar">
        <div><span class="ruta-perfil">MI ESPACIO</span><span class="separador">/</span><strong>Perfil</strong></div>
        <NuxtLink :to="rutaPortal">{{ textoPortal }} <span aria-hidden="true">↗</span></NuxtLink>
      </header>

      <div class="perfil-contenido">
        <header class="perfil-titulo">
          <div><p class="perfil-eyebrow">TU CUENTA DAN’STAMP</p><h1>Tu perfil</h1></div>
          <span v-if="perfil" class="estado-cuenta" :class="{ inactiva: !perfil.isActive }">
            <i></i>{{ perfil.isActive ? 'Cuenta activa' : 'Cuenta inactiva' }}
          </span>
        </header>

        <p v-if="cargando" class="estado-carga" role="status">Cargando tu perfil...</p>
        <p v-else-if="errorPerfil" class="mensaje-perfil error" role="alert">{{ errorPerfil }}</p>

        <div v-else-if="perfil" class="perfil-grid">
          <div class="perfil-columna-principal">
            <section class="tarjeta-identidad">
              <div class="portada-perfil"></div>
              <div class="identidad-contenido">
                <div class="avatar-perfil" aria-hidden="true">{{ iniciales }}</div>
                <div class="identidad-detalle">
                  <div><h2>{{ nombreCompleto }}</h2><p>{{ perfil.email }}</p></div>
                  <span class="rol-perfil">{{ rol }}</span>
                </div>
                <p class="fecha-registro">Miembro desde {{ formatoFecha(perfil.createdAt) }}</p>
              </div>
            </section>

            <section class="tarjeta-seccion datos-personales">
              <header class="seccion-cabecera">
                <div><p class="perfil-eyebrow">INFORMACIÓN DE CUENTA</p><h2>Datos personales</h2></div>
                <button v-if="!editandoPerfil" type="button" class="boton-secundario" @click="editandoPerfil = true">Editar perfil</button>
              </header>

              <p v-if="errorPerfil" class="mensaje-perfil error" role="alert">{{ errorPerfil }}</p>
              <p v-if="mensajePerfil" class="mensaje-perfil exito" role="status">{{ mensajePerfil }}</p>

              <form v-if="editandoPerfil" class="formulario-perfil" @submit.prevent="guardarPerfil">
                <label>Nombres<input v-model="datos.nombres" type="text" maxlength="80" autocomplete="given-name" required /></label>
                <label>Apellidos<input v-model="datos.apellidos" type="text" maxlength="80" autocomplete="family-name" required /></label>
                <label>Correo electrónico<input v-model="datos.email" type="email" autocomplete="email" required /></label>
                <label>Teléfono<input v-model="datos.telefono" type="number" min="1" autocomplete="tel" required /></label>
                <label>Tipo de documento
                  <select v-model="datos.id_tipo_documento" required>
                    <option value="" disabled>Selecciona un tipo</option>
                    <option v-for="tipo in tiposDocumento" :key="tipo.id_tipo_documento" :value="String(tipo.id_tipo_documento)">{{ tipo.nombre }}</option>
                  </select>
                </label>
                <label>Número de documento<input v-model="datos.numero_documento" type="number" min="1" required /></label>
                <label class="campo-completo">Dirección<input v-model="datos.direccion" type="text" maxlength="200" autocomplete="street-address" required /></label>
                <p v-if="errorTipos" class="formulario-ayuda error-tipos">{{ errorTipos }}</p>
                <div class="acciones-formulario campo-completo">
                  <button type="button" class="boton-secundario" @click="cancelarEdicion">Cancelar</button>
                  <button type="submit" class="boton-principal" :disabled="guardandoPerfil || !tiposDocumento.length">
                    {{ guardandoPerfil ? 'Guardando...' : 'Guardar cambios' }}
                  </button>
                </div>
              </form>

              <dl v-else class="datos-grid">
                <div><dt>Nombre completo</dt><dd>{{ nombreCompleto }}</dd></div>
                <div><dt>Correo electrónico</dt><dd>{{ perfil.email }}</dd></div>
                <div><dt>Teléfono</dt><dd>{{ perfil.telefono }}</dd></div>
                <div><dt>Documento</dt><dd>{{ perfil.tipoDocumento.nombre }} · {{ perfil.numero_documento }}</dd></div>
                <div class="dato-direccion"><dt>Dirección</dt><dd>{{ perfil.direccion }}</dd></div>
              </dl>
            </section>

            <section class="tarjeta-seccion tarjeta-seguridad">
              <header class="seccion-cabecera">
                <div><p class="perfil-eyebrow">PROTEGE TU CUENTA</p><h2>Seguridad</h2></div>
              </header>
              <form class="formulario-password" @submit.prevent="cambiarPassword">
                <label>Contraseña actual<input v-model="passwordActual" type="password" autocomplete="current-password" required /></label>
                <label>Nueva contraseña<input v-model="passwordNueva" type="password" minlength="8" autocomplete="new-password" required /></label>
                <label>Confirmar nueva contraseña<input v-model="confirmarPassword" type="password" minlength="8" autocomplete="new-password" required /></label>
                <p class="ayuda-password">Debe tener 8 caracteres como mínimo e incluir mayúscula, minúscula, número y símbolo.</p>
                <p v-if="errorPassword" class="mensaje-perfil error" role="alert">{{ errorPassword }}</p>
                <p v-if="mensajePassword" class="mensaje-perfil exito" role="status">{{ mensajePassword }}</p>
                <button type="submit" class="boton-principal" :disabled="guardandoPassword">
                  {{ guardandoPassword ? 'Actualizando...' : 'Cambiar contraseña' }}
                </button>
              </form>
            </section>
          </div>

          <aside class="perfil-columna-lateral">
            <section class="tarjeta-seccion resumen-cuenta">
              <p class="perfil-eyebrow">TU ACTIVIDAD</p>
              <h2>Resumen</h2>
              <div class="resumen-linea"><span>Pedidos asociados</span><strong>{{ pedidos.length }}</strong></div>
              <div class="resumen-linea"><span>Rol en DAN’STAMP</span><strong>{{ rol }}</strong></div>
              <p v-if="errorPedidos" class="error-lateral" role="status">{{ errorPedidos }}</p>
              <NuxtLink class="enlace-panel" :to="rutaPedidos">Ver {{ tituloPedidos.toLocaleLowerCase() }} <span aria-hidden="true">↗</span></NuxtLink>
            </section>

            <section class="tarjeta-seccion actividad-reciente">
              <div class="actividad-cabecera"><h2>Actividad reciente</h2><NuxtLink :to="rutaPedidos" aria-label="Ver todos los pedidos">Ver todo</NuxtLink></div>
              <p v-if="!pedidosRecientes.length && !errorPedidos" class="actividad-vacia">Todavía no hay pedidos asociados a tu cuenta.</p>
              <p v-else-if="errorPedidos" class="actividad-vacia">{{ errorPedidos }}</p>
              <NuxtLink v-for="pedido in pedidosRecientes" :key="pedido.id_pedido" class="actividad-pedido" :to="rutaPedidos">
                <span class="actividad-icono">▤</span>
                <span class="actividad-detalle"><strong>Pedido #{{ pedido.id_pedido }}</strong><small>{{ etiquetaEstado(pedido.estado) }} · {{ formatoFecha(pedido.fecha_pedido) }}</small></span>
                <strong class="actividad-total">{{ formatoMoneda(pedido.total) }}</strong>
              </NuxtLink>
            </section>

            <NuxtLink v-if="perfil.role.nombre === 'cliente'" to="/catalogo" class="tarjeta-catalogo">
              <span>¿Una nueva idea?</span><strong>Encuentra algo para personalizar <i aria-hidden="true">↗</i></strong>
            </NuxtLink>
          </aside>
        </div>
      </div>
    </section>
  </main>
</template>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;700&family=Space+Grotesk:wght@500;600;700&display=swap');

.perfil-page { --tinta: #29212c; --rosa: #a83caf; --lila: #f3e8f4; min-height: calc(100vh - 48px); display: grid; grid-template-columns: 220px minmax(0, 1fr); color: var(--tinta); background: #faf8fb; font-family: 'DM Sans', sans-serif; }
.perfil-sidebar { position: sticky; top: 0; display: flex; flex-direction: column; min-height: calc(100vh - 48px); padding: 22px 15px; border-right: 1px solid #eee6ef; background: white; }
.perfil-brand { display: flex; align-items: center; padding: 0 7px; }
.perfil-sidebar nav { display: grid; gap: 7px; margin-top: 40px; }
.perfil-sidebar nav a { display: flex; align-items: center; gap: 11px; min-height: 42px; padding: 0 12px; border-radius: 8px; color: #675a6c; font-size: 12px; font-weight: 500; text-decoration: none; }
.perfil-sidebar nav a span { width: 17px; color: #9c85a0; font-size: 16px; text-align: center; }
.perfil-sidebar nav a:hover, .perfil-sidebar nav a.activo { color: #842e8c; background: #f7eef8; font-weight: 700; }
.perfil-sidebar nav a.activo span { color: var(--rosa); }
.perfil-sidebar-user { display: flex; align-items: center; gap: 10px; margin-top: auto; padding: 12px 4px 2px; border-top: 1px solid #f0e9f1; }
.avatar-mini { display: grid; flex: 0 0 36px; width: 36px; height: 36px; place-items: center; border-radius: 50%; color: white; background: linear-gradient(135deg, #a83caf, #e17acb); font-size: 12px; font-weight: 700; }
.perfil-sidebar-user strong, .perfil-sidebar-user small { display: block; max-width: 135px; overflow: hidden; text-overflow: ellipsis; white-space: nowrap; }
.perfil-sidebar-user strong { font-size: 10px; }.perfil-sidebar-user small { margin-top: 4px; color: #897a8c; font-size: 9px; }
.perfil-main { min-width: 0; }
.perfil-topbar { display: flex; justify-content: space-between; align-items: center; min-height: 53px; padding: 0 32px; border-bottom: 1px solid #eee6ef; background: white; font-size: 11px; }
.perfil-topbar > div { display: flex; align-items: center; gap: 9px; }.ruta-perfil { color: #9a8b9e; font-size: 9px; font-weight: 700; letter-spacing: .12em; }.separador { color: #c4b8c7; }
.perfil-topbar > a { color: #85358e; font-weight: 700; text-decoration: none; }.perfil-topbar > a:hover { text-decoration: underline; }
.perfil-contenido { max-width: 1320px; margin: auto; padding: 30px 32px 55px; }
.perfil-titulo { display: flex; justify-content: space-between; align-items: end; gap: 15px; margin-bottom: 22px; }.perfil-eyebrow { margin: 0 0 6px; color: #957c99; font-size: 9px; font-weight: 700; letter-spacing: .13em; }
.perfil-titulo h1 { margin: 0; font: 600 30px 'Space Grotesk', sans-serif; letter-spacing: -.05em; }
.estado-cuenta { display: flex; align-items: center; gap: 7px; color: #26734f; font-size: 10px; font-weight: 700; }.estado-cuenta i { width: 7px; height: 7px; border-radius: 50%; background: #49a878; }.estado-cuenta.inactiva { color: #a13a54; }.estado-cuenta.inactiva i { background: #c95168; }
.perfil-grid { display: grid; grid-template-columns: minmax(0, 1.65fr) minmax(240px, .9fr); align-items: start; gap: 18px; }
.perfil-columna-principal, .perfil-columna-lateral { display: grid; gap: 16px; min-width: 0; }
.tarjeta-identidad, .tarjeta-seccion { overflow: hidden; border: 1px solid #eee6ef; border-radius: 10px; background: white; box-shadow: 0 7px 22px rgba(62, 40, 67, .035); }
.portada-perfil { height: 112px; background: radial-gradient(circle at 85% 20%, rgba(255,255,255,.5), transparent 25%), linear-gradient(110deg, #f3d9f0, #d8c3f4 52%, #d7eff3); }
.identidad-contenido { position: relative; padding: 0 22px 19px; }
.avatar-perfil { position: absolute; top: -42px; display: grid; width: 82px; height: 82px; place-items: center; border: 5px solid white; border-radius: 50%; color: white; background: linear-gradient(135deg, #9351a1, #ce70b8); font: 600 23px 'Space Grotesk', sans-serif; box-shadow: 0 5px 16px rgba(71, 39, 78, .15); }
.identidad-detalle { display: flex; justify-content: space-between; align-items: end; gap: 12px; min-height: 61px; padding-left: 96px; }
.identidad-detalle h2 { margin: 0; font: 600 21px 'Space Grotesk', sans-serif; letter-spacing: -.04em; }.identidad-detalle p { margin: 4px 0 0; color: #87798a; font-size: 11px; }
.rol-perfil { border-radius: 20px; padding: 6px 10px; color: #7d3885; background: #f5eafa; font-size: 9px; font-weight: 700; white-space: nowrap; }
.fecha-registro { margin: 13px 0 0; color: #887b8d; font-size: 10px; }
.tarjeta-seccion { padding: 19px 21px; }
.seccion-cabecera { display: flex; justify-content: space-between; align-items: center; gap: 10px; margin-bottom: 17px; }.seccion-cabecera .perfil-eyebrow { margin-bottom: 5px; }
.seccion-cabecera h2, .resumen-cuenta h2 { margin: 0; font: 600 18px 'Space Grotesk', sans-serif; letter-spacing: -.035em; }
.boton-secundario, .boton-principal { min-height: 35px; border: 1px solid #dfcfe3; border-radius: 7px; padding: 0 12px; color: #783c83; background: white; cursor: pointer; font: inherit; font-size: 10px; font-weight: 700; }
.boton-secundario:hover { background: #faf5fb; }.boton-principal { border-color: #963da0; color: white; background: #963da0; }.boton-principal:hover:not(:disabled) { background: #7c2d87; }.boton-principal:disabled { cursor: wait; opacity: .6; }
.datos-grid { display: grid; grid-template-columns: 1fr 1fr; gap: 17px 22px; margin: 0; }
.datos-grid div { min-width: 0; }.datos-grid dt { margin-bottom: 5px; color: #897c8e; font-size: 10px; }.datos-grid dd { overflow-wrap: anywhere; margin: 0; font-size: 12px; font-weight: 700; }.datos-grid .dato-direccion { grid-column: 1 / -1; }
.formulario-perfil { display: grid; grid-template-columns: 1fr 1fr; gap: 13px 15px; }.formulario-perfil label, .formulario-password label { display: grid; gap: 6px; color: #66586c; font-size: 10px; font-weight: 700; }
.formulario-perfil input, .formulario-perfil select, .formulario-password input { width: 100%; min-height: 38px; border: 1px solid #e6dce8; border-radius: 6px; padding: 0 10px; outline: 0; color: var(--tinta); background: #fff; font: inherit; font-size: 11px; }.formulario-perfil input:focus, .formulario-perfil select:focus, .formulario-password input:focus { border-color: #bd73c6; box-shadow: 0 0 0 3px rgba(168,60,175,.1); }
.campo-completo { grid-column: 1 / -1; }.acciones-formulario { display: flex; justify-content: flex-end; gap: 8px; margin-top: 2px; }.formulario-ayuda { grid-column: 1 / -1; margin: 0; color: #a13a54; font-size: 10px; }
.formulario-password { display: grid; gap: 12px; }.ayuda-password { margin: -2px 0 0; color: #897c8e; font-size: 10px; line-height: 1.5; }
.mensaje-perfil { margin: 0 0 13px; border-radius: 6px; padding: 10px 12px; font-size: 10px; line-height: 1.5; }.mensaje-perfil.error { color: #9b354b; background: #fff0f2; }.mensaje-perfil.exito { color: #276c4b; background: #e9f7ef; }
.resumen-cuenta .perfil-eyebrow { margin-bottom: 6px; }.resumen-linea { display: flex; justify-content: space-between; gap: 10px; margin-top: 15px; padding-bottom: 12px; border-bottom: 1px solid #f0e9f1; color: #827587; font-size: 10px; }.resumen-linea strong { color: var(--tinta); text-align: right; }
.enlace-panel { display: flex; justify-content: space-between; margin-top: 14px; color: #913b98; font-size: 10px; font-weight: 700; text-decoration: none; }.enlace-panel:hover { text-decoration: underline; }.error-lateral { color: #a13a54; font-size: 10px; }
.actividad-reciente { padding: 18px 17px; }.actividad-cabecera { display: flex; justify-content: space-between; align-items: center; gap: 8px; margin-bottom: 11px; }.actividad-cabecera h2 { margin: 0; font: 600 15px 'Space Grotesk', sans-serif; }.actividad-cabecera a { color: #913b98; font-size: 9px; font-weight: 700; text-decoration: none; white-space: nowrap; }
.actividad-pedido { display: grid; grid-template-columns: 29px minmax(0, 1fr); align-items: center; gap: 8px; padding: 11px 0; border-top: 1px solid #f0e9f1; color: inherit; text-decoration: none; }.actividad-pedido:hover .actividad-detalle strong { color: #913b98; }
.actividad-icono { display: grid; width: 28px; height: 28px; place-items: center; border-radius: 8px; color: #913b98; background: #f6eafa; font-size: 14px; }
.actividad-detalle { display: grid; gap: 4px; min-width: 0; }.actividad-detalle strong { font-size: 10px; }.actividad-detalle small { overflow: hidden; color: #897c8e; font-size: 9px; text-overflow: ellipsis; white-space: nowrap; }.actividad-total { grid-column: 2; justify-self: end; margin-top: -3px; font-size: 10px; }
.actividad-vacia { margin: 0; padding: 13px 0 3px; border-top: 1px solid #f0e9f1; color: #897c8e; font-size: 10px; line-height: 1.5; }
.tarjeta-catalogo { display: grid; gap: 8px; border: 1px solid #e7d8ec; border-radius: 9px; padding: 16px; color: #fff; background: linear-gradient(130deg, #8b3c91, #ba62b4); text-decoration: none; }.tarjeta-catalogo span { color: #f5d8f1; font-size: 9px; text-transform: uppercase; letter-spacing: .1em; }.tarjeta-catalogo strong { font: 600 14px 'Space Grotesk', sans-serif; }.tarjeta-catalogo i { float: right; color: #ffe3f9; font-style: normal; }
.estado-carga, .mensaje-perfil.error { max-width: 700px; }.estado-carga { padding: 20px; border-radius: 8px; color: #66586c; background: white; font-size: 12px; }
@media (max-width: 950px) { .perfil-grid { grid-template-columns: minmax(0, 1.35fr) minmax(220px, .85fr); gap: 12px; }.perfil-contenido { padding-right: 20px; padding-left: 20px; }.perfil-topbar { padding-right: 20px; padding-left: 20px; } }
@media (max-width: 760px) { .perfil-page { display: block; }.perfil-sidebar { position: static; min-height: auto; padding: 10px 16px; border-right: 0; border-bottom: 1px solid #eee6ef; }.perfil-brand { display: none; }.perfil-sidebar nav { display: flex; gap: 5px; overflow-x: auto; margin: 0; }.perfil-sidebar nav a { flex: 0 0 auto; min-height: 35px; padding: 0 9px; font-size: 10px; }.perfil-sidebar nav a span { display: none; }.perfil-sidebar-user { display: none; }.perfil-grid { grid-template-columns: 1fr; }.perfil-columna-lateral { grid-template-columns: 1fr 1fr; }.tarjeta-catalogo { grid-column: 1 / -1; }.perfil-contenido { padding-top: 23px; } }
@media (max-width: 520px) { .perfil-contenido { padding-right: 13px; padding-left: 13px; }.perfil-topbar { padding-right: 13px; padding-left: 13px; font-size: 10px; }.perfil-topbar > a { font-size: 9px; }.perfil-columna-lateral { grid-template-columns: 1fr; }.tarjeta-catalogo { grid-column: auto; }.identidad-contenido { padding-right: 14px; padding-left: 14px; }.identidad-detalle { align-items: flex-start; flex-direction: column; justify-content: flex-end; gap: 7px; padding-top: 14px; padding-left: 0; }.avatar-perfil { top: -39px; width: 73px; height: 73px; font-size: 20px; }.identidad-detalle h2 { font-size: 18px; }.identidad-detalle p { font-size: 10px; }.fecha-registro { margin-top: 10px; }.tarjeta-seccion { padding: 16px 14px; }.datos-grid { gap: 14px; }.formulario-perfil { gap: 11px; }.formulario-perfil label { font-size: 9px; }.perfil-titulo h1 { font-size: 26px; } }
</style>
