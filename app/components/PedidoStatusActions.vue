<script setup lang="ts">
interface Props {
  pedidoId: number
  estado: string
  puedeGestionar?: boolean
}

interface AccionEstado {
  estado: string
  etiqueta: string
}

const props = withDefaults(defineProps<Props>(), { puedeGestionar: true })
const emit = defineEmits<{ actualizado: [estado: string] }>()
const config = useRuntimeConfig()
const guardando = ref(false)
const error = ref('')

const acciones: Record<string, AccionEstado[]> = {
  pendiente: [
    { estado: 'aprobado', etiqueta: 'Aprobar' },
    { estado: 'rechazado', etiqueta: 'Rechazar' },
  ],
  aprobado: [{ estado: 'en_proceso', etiqueta: 'Iniciar producción' }],
  en_proceso: [{ estado: 'terminado', etiqueta: 'Marcar terminado' }],
  terminado: [{ estado: 'entregado', etiqueta: 'Marcar entregado' }],
}

const opciones = computed(() => acciones[props.estado] || [])

function mensajeDeError(fetchError: unknown): string {
  const apiError = fetchError as {
    data?: { message?: string | string[] }
  }
  const mensaje = apiError.data?.message
  if (Array.isArray(mensaje)) return mensaje.join('. ')
  return mensaje || 'No se pudo actualizar el estado del pedido.'
}

async function cambiarEstado(estado: string): Promise<void> {
  if (
    estado === 'rechazado' &&
    !window.confirm('¿Confirmas que quieres rechazar este pedido? Si reservó inventario, será devuelto.')
  ) {
    return
  }

  const token = localStorage.getItem('authToken')
  if (!token) {
    await navigateTo('/login', { replace: true })
    return
  }

  error.value = ''
  guardando.value = true
  try {
    const pedido = await $fetch<{ estado: string }>(`/pedidos/${props.pedidoId}`, {
      baseURL: config.public.apiBase,
      method: 'PATCH',
      headers: { Authorization: `Bearer ${token}` },
      body: { estado },
    })
    emit('actualizado', pedido.estado)
  } catch (fetchError: unknown) {
    const apiError = fetchError as { statusCode?: number }
    if (apiError.statusCode === 401) {
      localStorage.removeItem('authToken')
      localStorage.removeItem('authUser')
      await navigateTo('/login', { replace: true })
      return
    }
    error.value = mensajeDeError(fetchError)
  } finally {
    guardando.value = false
  }
}
</script>

<template>
  <div v-if="puedeGestionar && opciones.length" class="acciones-estado">
    <button
      v-for="accion in opciones"
      :key="accion.estado"
      type="button"
      :class="`accion-${accion.estado}`"
      :disabled="guardando"
      @click="cambiarEstado(accion.estado)"
    >
      {{ guardando ? 'Actualizando...' : accion.etiqueta }}
    </button>
    <p v-if="error" class="error-estado" role="alert">{{ error }}</p>
  </div>
</template>

<style scoped>
.acciones-estado { display: flex; flex-wrap: wrap; gap: 5px; margin-top: 7px; }
.acciones-estado button { min-height: 27px; border: 1px solid #d9c9de; border-radius: 6px; padding: 3px 8px; color: #63306b; background: #fff; cursor: pointer; font: inherit; font-size: 9px; font-weight: 700; }
.acciones-estado button:hover:not(:disabled) { background: #f7eef8; }
.acciones-estado .accion-aprobado, .acciones-estado .accion-en_proceso, .acciones-estado .accion-terminado, .acciones-estado .accion-entregado { border-color: #b6dfc7; color: #226b49; background: #eff9f2; }
.acciones-estado .accion-rechazado { border-color: #f0c7cf; color: #9c2a52; background: #fff5f6; }
.acciones-estado button:disabled { cursor: wait; opacity: .6; }
.error-estado { flex-basis: 100%; margin: 2px 0 0; color: #9c2a52; font-size: 9px; white-space: normal; }
</style>
