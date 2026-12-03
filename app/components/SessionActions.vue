<script setup lang="ts">
interface UsuarioCache {
  fullName?: string
  nombres?: string
  apellidos?: string
}

const route = useRoute()
const nombreUsuario = ref('')
const sesionActiva = ref(false)

function cargarSesion(): void {
  const token = localStorage.getItem('authToken')
  const usuarioGuardado = localStorage.getItem('authUser')

  if (!token || !usuarioGuardado) {
    sesionActiva.value = false
    nombreUsuario.value = ''
    return
  }

  try {
    const usuario = JSON.parse(usuarioGuardado) as UsuarioCache
    nombreUsuario.value = usuario.fullName
      || [usuario.nombres, usuario.apellidos].filter(Boolean).join(' ')
      || 'Mi perfil'
    sesionActiva.value = true
  } catch {
    sesionActiva.value = false
    nombreUsuario.value = ''
  }
}

function actualizarSesion(): void {
  cargarSesion()
}

async function cerrarSesion(): Promise<void> {
  localStorage.removeItem('authToken')
  localStorage.removeItem('authUser')
  sesionActiva.value = false
  nombreUsuario.value = ''
  await navigateTo('/login', { replace: true })
}

watch(() => route.fullPath, cargarSesion)

onMounted(() => {
  cargarSesion()
  window.addEventListener('storage', actualizarSesion)
  window.addEventListener('danstamp-session-change', actualizarSesion)
})

onUnmounted(() => {
  window.removeEventListener('storage', actualizarSesion)
  window.removeEventListener('danstamp-session-change', actualizarSesion)
})
</script>

<template>
  <header v-if="sesionActiva" class="session-bar">
    <div class="session-bar-content">
      <NuxtLink to="/perfil" class="session-name" aria-label="Abrir mi perfil">
        {{ nombreUsuario }}
      </NuxtLink>
      <button class="session-logout" type="button" @click="cerrarSesion">Salir</button>
    </div>
  </header>
</template>

<style scoped>
.session-bar { min-height: 48px; color: #fff; background: #211b20; }
.session-bar-content { display: flex; align-items: center; justify-content: flex-end; gap: 14px; max-width: 1440px; min-height: 48px; margin: auto; padding: 5px 5vw; }
.session-name { overflow: hidden; max-width: min(45vw, 260px); color: #f4c7df; font-size: 12px; font-weight: 700; text-overflow: ellipsis; text-decoration: none; white-space: nowrap; }
.session-name:hover { color: #ff9fce; }
.session-logout { min-height: 34px; border: 1px solid #735c6b; border-radius: 22px; padding: 0 15px; color: white; background: transparent; cursor: pointer; font: inherit; font-size: 12px; font-weight: 700; transition: background .2s, border-color .2s; }
.session-logout:hover { border-color: #f4c7df; background: rgba(255,255,255,.08); }
@media (max-width: 480px) { .session-bar-content { padding-right: 18px; padding-left: 18px; } }
</style>
