<script setup lang="ts">
interface HistorialPedido {
  id_historial: number
  estado_anterior: string
  estado_nuevo: string
  fecha: string
  comentario: string | null
}

interface PedidoCliente {
  id_pedido: number
  fecha_pedido: string
  fecha_entrega_estimada: string | null
  direccion_entrega: string
  total: string
  estado: string
  observaciones: string | null
  historial: HistorialPedido[]
}

interface UsuarioSesion {
  fullName?: string
  role?: string
}

type FiltroPedidos = 'todos' | 'en_curso' | 'finalizados'

const config = useRuntimeConfig()
const usuario = ref<UsuarioSesion | null>(null)
const tokenSesion = ref('')
const autorizado = ref(false)
const pedidos = ref<PedidoCliente[]>([])
const filtro = ref<FiltroPedidos>('todos')
const busqueda = ref('')
const cargando = ref(true)
const errorCarga = ref('')

const pedidosFiltrados = computed(() => {
  const consulta = busqueda.value.trim().toLocaleLowerCase()

  return pedidos.value.filter((pedido) => {
    const esFinalizado = ['entregado', 'cancelado', 'rechazado'].includes(pedido.estado)
    const coincideFiltro = filtro.value === 'todos'
      || (filtro.value === 'finalizados' && esFinalizado)
      || (filtro.value === 'en_curso' && !esFinalizado)
    const coincideBusqueda = !consulta
      || String(pedido.id_pedido).includes(consulta)
      || etiquetaEstado(pedido.estado).toLocaleLowerCase().includes(consulta)
      || pedido.direccion_entrega.toLocaleLowerCase().includes(consulta)

    return coincideFiltro && coincideBusqueda
  })
})

const pedidosEnCurso = computed(() =>
  pedidos.value.filter((pedido) => !['entregado', 'cancelado', 'rechazado'].includes(pedido.estado)).length,
)
const pedidosEntregados = computed(() =>
  pedidos.value.filter((pedido) => pedido.estado === 'entregado').length,
)

const etapasPedido = [
  { estado: 'pendiente', titulo: 'Recibido' },
  { estado: 'aprobado', titulo: 'Aprobado' },
  { estado: 'en_proceso', titulo: 'En proceso' },
  { estado: 'terminado', titulo: 'Listo' },
  { estado: 'entregado', titulo: 'Entregado' },
]

function indiceEtapa(estado: string): number {
  return etapasPedido.findIndex((etapa) => etapa.estado === estado)
}

function historialOrdenado(historial: HistorialPedido[]): HistorialPedido[] {
  return [...historial].sort(
    (anterior, siguiente) => new Date(anterior.fecha).getTime() - new Date(siguiente.fecha).getTime(),
  )
}

function etiquetaEstado(estado: string): string {
  const etiquetas: Record<string, string> = {
    pendiente: 'Pendiente',
    aprobado: 'Aprobado',
    rechazado: 'Rechazado',
    en_proceso: 'En proceso',
    terminado: 'Listo para entregar',
    entregado: 'Entregado',
    cancelado: 'Cancelado',
    cotizacion: 'Cotización solicitada',
    cotizacion_enviada: 'Cotización lista',
  }
  return etiquetas[estado] || estado.replaceAll('_', ' ')
}

function formatoFecha(fecha: string): string {
  const valor = /^\d{4}-\d{2}-\d{2}$/.test(fecha) ? `${fecha}T00:00:00` : fecha
  return new Date(valor).toLocaleDateString('es-CO', {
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

function mensajeDeError(error: unknown): string {
  const fetchError = error as {
    data?: { message?: string | string[] }
  }
  const mensaje = fetchError.data?.message
  if (Array.isArray(mensaje)) return mensaje.join('. ')
  return mensaje || 'No se pudieron cargar tus pedidos. Inténtalo de nuevo.'
}

async function cargarPedidos(): Promise<void> {
  cargando.value = true
  errorCarga.value = ''

  try {
    pedidos.value = await $fetch<PedidoCliente[]>('/pedidos', {
      baseURL: config.public.apiBase,
      headers: { Authorization: `Bearer ${tokenSesion.value}` },
    })
  } catch (error: unknown) {
    const fetchError = error as { statusCode?: number }
    if (fetchError.statusCode === 401 || fetchError.statusCode === 403) {
      localStorage.removeItem('authToken')
      localStorage.removeItem('authUser')
      await navigateTo('/login?redirect=/mis-pedidos', { replace: true })
      return
    }
    errorCarga.value = mensajeDeError(error)
  } finally {
    cargando.value = false
  }
}

onMounted(async () => {
  const token = localStorage.getItem('authToken')
  const storedUser = localStorage.getItem('authUser')

  if (!token || !storedUser) {
    await navigateTo('/login?redirect=/mis-pedidos', { replace: true })
    return
  }

  try {
    const parsedUser = JSON.parse(storedUser) as UsuarioSesion
    if (parsedUser.role?.trim().toLowerCase() !== 'cliente') {
      await navigateTo('/principal', { replace: true })
      return
    }
    usuario.value = parsedUser
  } catch {
    localStorage.removeItem('authToken')
    localStorage.removeItem('authUser')
    await navigateTo('/login?redirect=/mis-pedidos', { replace: true })
    return
  }

  tokenSesion.value = token
  autorizado.value = true
  await cargarPedidos()
})

</script>

<template>
  <main v-if="autorizado" class="mis-pedidos">
    <header class="barra-pedidos">
      <NuxtLink to="/catalogo" class="marca-pedidos" aria-label="Volver al catálogo">
        <BrandLogo size="large" />
      </NuxtLink>
      <nav aria-label="Navegación de cliente">
        <NuxtLink to="/catalogo">Catálogo</NuxtLink>
        <NuxtLink to="/mis-pedidos" aria-current="page">Mis pedidos</NuxtLink>
      </nav>
    </header>

    <section class="portada-pedidos">
      <p class="etiqueta-pedidos">TU ESPACIO DAN’STAMP</p>
      <h1>Mis pedidos,<br /><em>paso a paso.</em></h1>
      <p>Consulta tus compras y revisa cómo avanza cada una.</p>
    </section>

    <section class="contenido-pedidos" aria-label="Seguimiento de pedidos">
      <div class="resumen-pedidos">
        <article><span>Pedidos realizados</span><strong>{{ pedidos.length }}</strong></article>
        <article><span>En curso</span><strong>{{ pedidosEnCurso }}</strong></article>
        <article><span>Entregados</span><strong>{{ pedidosEntregados }}</strong></article>
      </div>

      <header class="encabezado-lista">
        <div>
          <p class="etiqueta-pedidos">TU HISTORIAL</p>
          <h2>Seguimiento</h2>
        </div>
        <label class="busqueda-pedidos">
          <span aria-hidden="true">⌕</span>
          <input v-model="busqueda" type="search" placeholder="Buscar por número o estado" aria-label="Buscar pedidos" />
        </label>
      </header>

      <div class="filtros-pedidos" role="group" aria-label="Filtrar pedidos">
        <button type="button" :class="{ seleccionado: filtro === 'todos' }" @click="filtro = 'todos'">Todos</button>
        <button type="button" :class="{ seleccionado: filtro === 'en_curso' }" @click="filtro = 'en_curso'">En curso</button>
        <button type="button" :class="{ seleccionado: filtro === 'finalizados' }" @click="filtro = 'finalizados'">Finalizados</button>
      </div>

      <p v-if="errorCarga" class="aviso-pedidos error-pedidos" role="alert">
        {{ errorCarga }}
        <button type="button" @click="cargarPedidos">Reintentar</button>
      </p>
      <div v-else-if="cargando" class="estado-pedidos" role="status">Cargando tus pedidos...</div>
      <div v-else-if="!pedidosFiltrados.length" class="estado-pedidos">
        <template v-if="pedidos.length">No hay pedidos que coincidan con el filtro o la búsqueda.</template>
        <template v-else>
          <strong>Aún no has realizado pedidos.</strong>
          <p>Cuando hagas tu primera compra, podrás seguir su avance desde aquí.</p>
          <NuxtLink to="/catalogo">Explorar catálogo <span aria-hidden="true">↗</span></NuxtLink>
        </template>
      </div>

      <div v-else class="lista-pedidos">
        <article v-for="pedido in pedidosFiltrados" :key="pedido.id_pedido" class="tarjeta-pedido">
          <header class="tarjeta-cabecera">
            <div>
              <p>Pedido <strong>#{{ pedido.id_pedido }}</strong></p>
              <span>Realizado el {{ formatoFecha(pedido.fecha_pedido) }}</span>
            </div>
            <span class="estado-insignia" :class="`estado-${pedido.estado}`">{{ etiquetaEstado(pedido.estado) }}</span>
          </header>

          <div class="datos-pedido">
            <div><span>Total</span><strong>{{ formatoMoneda(pedido.total) }}</strong></div>
            <div>
              <span>Entrega estimada</span>
              <strong>{{ pedido.fecha_entrega_estimada ? formatoFecha(pedido.fecha_entrega_estimada) : 'Por confirmar' }}</strong>
            </div>
            <div class="direccion-pedido"><span>Dirección de entrega</span><strong>{{ pedido.direccion_entrega }}</strong></div>
          </div>

          <div v-if="indiceEtapa(pedido.estado) >= 0" class="progreso-pedido" :aria-label="`Estado actual: ${etiquetaEstado(pedido.estado)}`">
            <div
              v-for="(etapa, indice) in etapasPedido"
              :key="etapa.estado"
              class="paso-pedido"
              :class="{
                completado: indice < indiceEtapa(pedido.estado),
                actual: indice === indiceEtapa(pedido.estado),
              }"
            >
              <span class="punto-pedido">{{ indice < indiceEtapa(pedido.estado) ? '✓' : indice + 1 }}</span>
              <span>{{ etapa.titulo }}</span>
            </div>
          </div>
          <p v-else-if="['cancelado', 'rechazado'].includes(pedido.estado)" class="nota-estado cancelado">
            {{ pedido.estado === 'rechazado' ? 'Este pedido fue rechazado.' : 'Este pedido fue cancelado.' }}
          </p>
          <p v-else class="nota-estado">
            {{ pedido.estado === 'cotizacion_enviada' ? 'La cotización está lista. Revisa las actualizaciones de abajo.' : 'Estamos preparando una cotización para ti.' }}
          </p>

          <section v-if="pedido.historial?.length" class="historial-pedido" :aria-label="`Actualizaciones del pedido ${pedido.id_pedido}`">
            <h3>Actualizaciones</h3>
            <ol>
              <li v-for="evento in historialOrdenado(pedido.historial)" :key="evento.id_historial">
                <span class="punto-historial" aria-hidden="true"></span>
                <div>
                  <strong>{{ etiquetaEstado(evento.estado_nuevo) }}</strong>
                  <time :datetime="evento.fecha">{{ formatoFecha(evento.fecha) }}</time>
                  <p v-if="evento.comentario">{{ evento.comentario }}</p>
                </div>
              </li>
            </ol>
          </section>

          <p v-if="pedido.observaciones" class="observaciones-pedido">
            <strong>Nota de tu pedido:</strong> {{ pedido.observaciones }}
          </p>
        </article>
      </div>
    </section>

    <footer class="pie-pedidos">
      <span>¿Quieres hacer otro pedido?</span>
      <NuxtLink to="/catalogo">Volver al catálogo <span aria-hidden="true">↗</span></NuxtLink>
    </footer>
  </main>
</template>

<style scoped>
@import url('https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;700&family=Space+Grotesk:wght@500;600;700&display=swap');

.mis-pedidos { --tinta: #211b20; --rosa: #ec4d9d; min-height: 100vh; color: var(--tinta); background: #fbf8f3; font-family: 'DM Sans', sans-serif; }
.barra-pedidos { display: flex; align-items: center; justify-content: space-between; min-height: 78px; padding: 12px 5vw; color: #fff; background: var(--tinta); }
.marca-pedidos { display: inline-flex; align-items: center; }
.barra-pedidos nav { display: flex; align-items: center; gap: 25px; font-size: 13px; font-weight: 700; }
.barra-pedidos nav a { color: #eee7eb; text-decoration: none; }
.barra-pedidos nav a:hover, .barra-pedidos nav a[aria-current="page"] { color: #ff9fce; }
.portada-pedidos { padding: 70px 8vw 65px; background: #f7d8e9; }
.etiqueta-pedidos { margin: 0 0 12px; color: #76646f; font-size: 10px; font-weight: 700; letter-spacing: .16em; }
.portada-pedidos h1 { margin: 0; font: 700 clamp(2.7rem, 6vw, 5rem)/.98 'Space Grotesk', sans-serif; letter-spacing: -.07em; }
.portada-pedidos h1 em { color: var(--rosa); font-style: normal; }
.portada-pedidos > p:last-child { margin: 18px 0 0; color: #564851; }
.contenido-pedidos { max-width: 1160px; margin: auto; padding: 44px 5vw 70px; }
.resumen-pedidos { display: grid; grid-template-columns: repeat(3, 1fr); gap: 14px; margin-bottom: 52px; }
.resumen-pedidos article { display: grid; gap: 9px; padding: 18px 20px; border: 1px solid #eee6eb; border-radius: 8px; background: white; }
.resumen-pedidos span, .datos-pedido span { color: #82727c; font-size: 11px; }
.resumen-pedidos strong { color: #a93171; font: 600 27px 'Space Grotesk', sans-serif; }
.encabezado-lista { display: flex; align-items: end; justify-content: space-between; gap: 20px; margin-bottom: 20px; }
.encabezado-lista .etiqueta-pedidos { margin-bottom: 6px; }
.encabezado-lista h2 { margin: 0; font: 600 32px 'Space Grotesk', sans-serif; letter-spacing: -.06em; }
.busqueda-pedidos { display: flex; align-items: center; gap: 8px; width: min(300px, 100%); min-height: 42px; padding: 0 13px; border: 1px solid #ded5db; border-radius: 24px; color: #887b84; background: white; }
.busqueda-pedidos > span { font-size: 21px; }
.busqueda-pedidos input { width: 100%; border: 0; outline: 0; color: var(--tinta); background: transparent; font: inherit; font-size: 12px; }
.filtros-pedidos { display: flex; gap: 8px; margin-bottom: 18px; }
.filtros-pedidos button { border: 1px solid #e7dce2; border-radius: 22px; padding: 8px 14px; color: #665761; background: white; cursor: pointer; font: inherit; font-size: 11px; }
.filtros-pedidos button.seleccionado { border-color: var(--tinta); color: white; background: var(--tinta); }
.lista-pedidos { display: grid; gap: 16px; }
.tarjeta-pedido { overflow: hidden; border: 1px solid #eee6eb; border-radius: 9px; background: white; box-shadow: 0 8px 24px rgba(48, 29, 42, .04); }
.tarjeta-cabecera { display: flex; align-items: center; justify-content: space-between; gap: 15px; padding: 18px 21px; border-bottom: 1px solid #f0e9ed; }
.tarjeta-cabecera p { margin: 0; font-size: 14px; }.tarjeta-cabecera p strong { font-family: 'Space Grotesk', sans-serif; }
.tarjeta-cabecera > div > span { display: block; margin-top: 5px; color: #82727c; font-size: 11px; }
.estado-insignia { border-radius: 20px; padding: 7px 11px; color: #765879; background: #f1e8f2; font-size: 10px; font-weight: 700; white-space: nowrap; }
.estado-pendiente, .estado-cotizacion { color: #88611e; background: #fff1d6; }
.estado-aprobado { color: #237b57; background: #e2f5e9; }
.estado-rechazado { color: #9c2a52; background: #fde7eb; }
.estado-en_proceso, .estado-cotizacion_enviada { color: #236896; background: #e2f2fc; }
.estado-terminado { color: #644993; background: #eee7fa; }
.estado-entregado { color: #237b57; background: #e2f5e9; }
.estado-cancelado { color: #9c2a52; background: #fde7eb; }
.datos-pedido { display: grid; grid-template-columns: 1fr 1.2fr 1.8fr; gap: 14px; padding: 18px 21px; }
.datos-pedido > div { display: grid; align-content: start; gap: 5px; }
.datos-pedido strong { overflow-wrap: anywhere; font-size: 12px; }
.progreso-pedido { position: relative; display: grid; grid-template-columns: repeat(4, 1fr); padding: 12px 22px 23px; }
.progreso-pedido::before { position: absolute; top: 24px; right: 10%; left: 10%; height: 2px; content: ''; background: #e8dfe5; }
.paso-pedido { z-index: 1; display: grid; justify-items: center; gap: 7px; color: #9c8d96; font-size: 10px; text-align: center; }
.punto-pedido { display: grid; width: 25px; height: 25px; place-items: center; border: 2px solid #e8dfe5; border-radius: 50%; color: #9c8d96; background: white; font-size: 10px; font-weight: 700; }
.paso-pedido.completado, .paso-pedido.actual { color: #8d326f; font-weight: 700; }
.paso-pedido.completado .punto-pedido, .paso-pedido.actual .punto-pedido { border-color: var(--rosa); color: white; background: var(--rosa); }
.paso-pedido.completado .punto-pedido { border-color: #3a9b70; background: #3a9b70; }
.nota-estado { margin: 0 21px 19px; border-radius: 6px; padding: 11px 13px; color: #72527c; background: #f7eff8; font-size: 11px; }
.nota-estado.cancelado { color: #9c2a52; background: #fff0f3; }
.historial-pedido { margin: 0 21px 17px; border-top: 1px solid #f0e9ed; padding-top: 15px; }
.historial-pedido h3 { margin: 0 0 13px; font: 600 14px 'Space Grotesk', sans-serif; }
.historial-pedido ol { display: grid; gap: 12px; margin: 0; padding: 0; list-style: none; }
.historial-pedido li { display: grid; grid-template-columns: 12px minmax(0, 1fr); gap: 10px; }
.punto-historial { width: 9px; height: 9px; margin-top: 4px; border-radius: 50%; background: var(--rosa); box-shadow: 0 0 0 3px #fce7f1; }
.historial-pedido li strong { font-size: 11px; }
.historial-pedido time { margin-left: 9px; color: #8a7b84; font-size: 10px; }
.historial-pedido li p { margin: 4px 0 0; color: #766870; font-size: 11px; line-height: 1.45; }
.observaciones-pedido { margin: 0 21px 18px; color: #766870; font-size: 11px; line-height: 1.5; }
.observaciones-pedido strong { color: var(--tinta); }
.estado-pedidos { padding: 35px 20px; border: 1px dashed #d4c6cf; border-radius: 8px; color: #6f6069; background: white; text-align: center; }
.estado-pedidos strong { display: block; color: var(--tinta); font: 600 18px 'Space Grotesk', sans-serif; }
.estado-pedidos p { margin: 9px 0 16px; font-size: 12px; }
.estado-pedidos a, .pie-pedidos a { color: #a93171; font-size: 12px; font-weight: 700; text-decoration: none; }
.aviso-pedidos { padding: 14px; border-radius: 8px; font-size: 12px; }
.error-pedidos { color: #842e38; background: #fbe4e4; }
.error-pedidos button { margin-left: 8px; border: 0; color: #842e38; background: transparent; cursor: pointer; font: inherit; font-weight: 700; text-decoration: underline; }
.pie-pedidos { display: flex; justify-content: space-between; gap: 12px; padding: 22px 5vw; border-top: 1px solid #eee6eb; color: #766870; font-size: 11px; }
@media (max-width: 700px) {
  .barra-pedidos { min-height: 68px; padding: 10px 18px; }
  .barra-pedidos nav { gap: 12px; font-size: 11px; }
  .portada-pedidos { padding: 52px 24px; }
  .contenido-pedidos { padding: 32px 18px 52px; }
  .resumen-pedidos { gap: 8px; margin-bottom: 38px; }
  .resumen-pedidos article { padding: 13px 10px; }
  .resumen-pedidos span { font-size: 9px; }
  .resumen-pedidos strong { font-size: 23px; }
  .encabezado-lista { align-items: stretch; flex-direction: column; }
  .busqueda-pedidos { width: 100%; }
  .datos-pedido { grid-template-columns: 1fr 1fr; }
  .direccion-pedido { grid-column: 1 / -1; }
  .tarjeta-cabecera { align-items: flex-start; }
  .estado-insignia { max-width: 48%; white-space: normal; text-align: center; }
  .progreso-pedido { padding-right: 12px; padding-left: 12px; }
  .paso-pedido { font-size: 9px; }
  .historial-pedido, .observaciones-pedido { margin-right: 15px; margin-left: 15px; }
  .pie-pedidos { padding-right: 18px; padding-left: 18px; }
}
@media (max-width: 380px) {
  .barra-pedidos nav { gap: 8px; font-size: 10px; }
  .marca-pedidos :deep(.brand-logo) { width: 40px; }
  .filtros-pedidos button { padding: 8px 10px; }
  .punto-pedido { width: 21px; height: 21px; }
  .progreso-pedido::before { top: 22px; }
}
</style>
