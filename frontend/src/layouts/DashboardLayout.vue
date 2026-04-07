<script setup>
import { useAuthStore } from '@/stores/auth'
import { useRouter, useRoute } from 'vue-router'
import { computed, ref, onMounted } from 'vue'

const authStore = useAuthStore()
const router = useRouter()
const route = useRoute()

// 1. Logika Notifikasi
const showNotif = ref(false)
const lowStockItems = computed(() => {
  // Ganti .products menjadi .barangs sesuai nama di store lu
  // Gunakan Number() agar perbandingan angka presisi
  return authStore.barangs?.filter(item => Number(item.stock_saat_ini) <= 8) || []
})

// 2. Ambil data saat layout pertama kali dimuat
onMounted(async () => {
  // Sesuaikan nama fungsi 'getBarangs' dengan yang ada di store/auth.js lu
  if (authStore.getBarangs) {
    await authStore.getBarangs()
  } else if (authStore.fetchBarangs) {
    await authStore.fetchBarangs()
  }
})

const props = defineProps({
  navLinks: { type: Array, default: () => [] }
})

const userName = computed(() => authStore.user?.name || 'User')
const userRole = computed(() => authStore.userRole || '')

function handleLogout() {
  authStore.logout()
  router.push('/login')
}

function isActive(path) {
  return route.path === path
}
</script>

<template>
  <div class="app-shell">
    <nav class="topnav">
      <div class="nav-left">
        <span class="brand">📦 <strong>USKGudang</strong></span>
        <div class="nav-links">
          <router-link
            v-for="link in navLinks"
            :key="link.path"
            :to="link.path"
            class="nav-link"
            :class="{ active: isActive(link.path) }"
          >
            {{ link.label }}
          </router-link>
        </div>
      </div>

      <div class="nav-right">
        <div class="notif-box" style="position: relative;">
          <button @click="showNotif = !showNotif" class="btn-notif">
            🔔 
            <span v-if="lowStockItems.length > 0" class="badge">
              {{ lowStockItems.length }}
            </span>
          </button>
          
          <div v-if="showNotif" class="dropdown-notif">
            <div class="notif-title">Stok Menipis (≤ 8)</div>
            <div v-if="lowStockItems.length === 0" class="notif-empty">
              Semua stok aman ✅
            </div>
            <div v-for="item in lowStockItems" :key="item.id" class="notif-item">
              <span>{{ item.nama_barang }}</span> 
              <small>Sisa Stok: <strong>{{ item.stock_saat_ini }}</strong></small>
            </div>
          </div>
        </div>

        <span class="role-badge">{{ userRole }}</span>
        <span class="user-name">{{ userName }}</span>
        <button @click="handleLogout" class="btn-logout">Logout</button>
      </div>
    </nav>

    <main class="page-content">
      <slot />
    </main>
  </div>
</template>

<style scoped>
/* Style tetap sama, tidak ada yang dihapus */
.app-shell { min-height: 100vh; background: #13131f; }
.topnav { display: flex; align-items: center; justify-content: space-between; padding: 0 32px; height: 60px; background: #1e1e2e; border-bottom: 1px solid #2a2a3d; position: sticky; top: 0; z-index: 50; }
.nav-left { display: flex; align-items: center; gap: 32px; }
.brand { font-size: 16px; color: #e2e8f0; letter-spacing: -0.3px; }
.nav-links { display: flex; gap: 4px; }
.nav-link { padding: 6px 14px; border-radius: 8px; font-size: 13px; font-weight: 500; color: #94a3b8; text-decoration: none; transition: all 0.15s; }
.nav-link:hover { color: #e2e8f0; background: #2a2a3d; }
.nav-link.active { color: #fff; background: #6366f1; }
.nav-right { display: flex; align-items: center; gap: 12px; }
.role-badge { font-size: 11px; font-weight: 600; text-transform: uppercase; letter-spacing: 0.8px; color: #f59e0b; background: rgba(245, 158, 11, 0.12); padding: 4px 10px; border-radius: 6px; }
.user-name { font-size: 13px; color: #cbd5e1; text-transform: capitalize; }
.btn-logout { font-size: 12px; padding: 6px 14px; background: transparent; color: #f87171; border: 1px solid rgba(248,113,113,0.25); border-radius: 8px; cursor: pointer; transition: all 0.15s; }
.btn-logout:hover { background: rgba(248,113,113,0.1); }
.page-content { max-width: 1100px; margin: 0 auto; padding: 32px 24px; }

/* Notif Style */
.btn-notif { background: transparent; border: none; cursor: pointer; font-size: 18px; position: relative; padding: 4px; display: flex; align-items: center; }
.badge { position: absolute; top: 0; right: 0; background: #f87171; color: white; font-size: 9px; font-weight: bold; padding: 1px 4px; border-radius: 10px; border: 2px solid #1e1e2e; }
.dropdown-notif { position: absolute; top: 45px; right: 0; width: 240px; background: #1e1e2e; border: 1px solid #2a2a3d; border-radius: 8px; z-index: 100; box-shadow: 0 8px 16px rgba(0,0,0,0.5); }
.notif-title { padding: 10px 12px; font-size: 11px; font-weight: bold; color: #94a3b8; border-bottom: 1px solid #2a2a3d; text-transform: uppercase; }
.notif-item { padding: 10px 12px; display: flex; flex-direction: column; border-bottom: 1px solid #2a2a3d; gap: 2px; }
.notif-item span { font-size: 13px; color: #e2e8f0; }
.notif-item small { color: #f87171; font-size: 11px; }
.notif-empty { padding: 15px; font-size: 12px; color: #64748b; text-align: center; }

@media (max-width: 768px) {
  .topnav { padding: 12px 16px; flex-wrap: wrap; height: auto; gap: 8px; }
  .nav-links { flex-wrap: wrap; }
}
</style>