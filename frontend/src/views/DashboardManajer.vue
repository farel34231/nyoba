<script setup>
import { ref, computed, onMounted } from 'vue'
import api from '@/api'
import DashboardLayout from '@/layouts/DashboardLayout.vue'
import jsPDF from 'jspdf'
import autoTable from 'jspdf-autotable'

const navLinks = [
  { path: '/dashboard/Manajer', label: '🏠 Dashboard' },
]

const barangs = ref([])
const isLoading = ref(false)
const startDate = ref('')
const endDate = ref('')
const reportType = ref('semua')

async function fetchBarangs() {
  isLoading.value = true
  try {
    const res = await api.get('/barangs')
    barangs.value = res.data.data
  } catch (e) {
    console.error(e)
  } finally {
    isLoading.value = false
  }
}

const hasFilter = computed(() => !!(startDate.value || endDate.value || reportType.value !== 'semua'))

// Fungsi pembantu pengecekan range tanggal
const isDateInRange = (dateStr) => {
  if (!startDate.value && !endDate.value) return true
  if (!dateStr) return false
  const itemDate = new Date(dateStr).getTime()
  const start = startDate.value ? new Date(startDate.value).getTime() : 0
  let end = Number.MAX_SAFE_INTEGER
  if (endDate.value) {
    const e = new Date(endDate.value)
    e.setHours(23, 59, 59, 999)
    end = e.getTime()
  }
  return itemDate >= start && itemDate <= end
}

const reportData = computed(() => {
  if (reportType.value === 'semua' || reportType.value === 'menipis') {
    const mapped = barangs.value.map(p => {
      const filteredMasuk = (p.barang_masuks || []).filter(item => isDateInRange(item.created_at))
      const filteredKeluar = (p.barang_keluars || []).filter(item => isDateInRange(item.created_at))
      const filteredOpnames = (p.status_op_names || []).filter(item => isDateInRange(item.created_at))
      
      const totalMasuk = filteredMasuk.reduce((sum, item) => sum + item.stock, 0)
      const totalKeluar = filteredKeluar.reduce((sum, item) => sum + item.stock, 0)
      
      return { ...p, totalMasuk, totalKeluar, opnames: filteredOpnames }
    })

    if (reportType.value === 'menipis') {
      return mapped.filter(p => p.stock_saat_ini <= 5)
    }
    return mapped
  } else if (reportType.value === 'masuk' || reportType.value === 'keluar') {
    let list = []
    const key = reportType.value === 'masuk' ? 'barang_masuks' : 'barang_keluars'
    
    barangs.value.forEach(p => {
      const transactions = (p[key] || []).filter(item => isDateInRange(item.created_at))
      transactions.forEach(item => {
        list.push({ 
          id: item.id, 
          created_at: item.created_at, 
          name: p.name, 
          satuan: p.satuan, 
          jumlah: item.stock 
        })
      })
    })
    return list.sort((a, b) => new Date(b.created_at) - new Date(a.created_at))
  }
  return []
})

function resetFilter() {
  startDate.value = ''
  endDate.value = ''
  reportType.value = 'semua'
}

function cetakPDF() {
  const doc = new jsPDF(reportType.value === 'semua' ? 'landscape' : 'portrait')
  const title = `Laporan Inventori - ${reportType.value.toUpperCase()}`
  const period = (startDate.value || endDate.value) 
    ? `Periode: ${startDate.value || '...'} s/d ${endDate.value || '...'}`
    : 'Periode: Semua Waktu'

  doc.setFontSize(16)
  doc.text(title, 14, 15)
  doc.setFontSize(10)
  doc.text(period, 14, 22)
  doc.text(`Dicetak pada: ${new Date().toLocaleString()}`, 14, 27)

  let head = [];
  let body = [];

  if (reportType.value === 'semua' || reportType.value === 'menipis') {
    head = [['No', 'Nama Barang', 'Satuan', 'Stok Awal', 'Masuk', 'Keluar', 'Sisa Stok']]
    body = reportData.value.map((p, i) => [
      i + 1, p.name, p.satuan, p.stock_awal, p.totalMasuk, p.totalKeluar, p.stock_saat_ini
    ])
  } else {
    head = [['No', 'Tanggal', 'Nama Barang', 'Satuan', 'Jumlah']]
    body = reportData.value.map((p, i) => [
      i + 1, new Date(p.created_at).toLocaleDateString('id-ID'), p.name, p.satuan, p.jumlah
    ])
  }

  autoTable(doc, { 
    startY: 32, 
    head: head, 
    body: body,
    headStyles: { fillColor: reportType.value === 'menipis' ? [220, 38, 38] : [99, 102, 241] }
  })
  doc.save(`Laporan_${reportType.value}_${new Date().toISOString().split('T')[0]}.pdf`)
}

onMounted(() => { fetchBarangs() })
</script>

<template>
  <DashboardLayout :navLinks="navLinks">
    <div class="hero">
      <h1>Dashboard <span class="gradient-text">Manager</span> 📊</h1>
      <p>Laporan lengkap produk: stok, transaksi, dan opname.</p>
    </div>

    <div class="glass-card filter-card">
      <div class="filter-top">
        <div class="filter-title">
          <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><polygon points="22 3 2 3 10 12.46 10 19 14 21 14 12.46 22 3"/></svg>
          <strong>Filter Laporan</strong>
        </div>
        <button class="btn-ghost" @click="resetFilter" v-if="hasFilter">Reset</button>
      </div>
      <div class="filter-row">
        <div class="filter-group">
          <label>Jenis Laporan</label>
          <select v-model="reportType">
            <option value="semua">Semua (Agregat Produk)</option>
            <option value="masuk">Barang Masuk (Transaksi)</option>
            <option value="keluar">Barang Keluar (Transaksi)</option>
            <option value="menipis">Stok Menipis (&lt;= 5)</option>
          </select>
        </div>
        <div class="filter-group">
          <label>Dari Tanggal</label>
          <input type="date" v-model="startDate" />
        </div>
        <div class="filter-group">
          <label>Sampai Tanggal</label>
          <input type="date" v-model="endDate" />
        </div>
      </div>
    </div>

    <div class="export-row">
      <button class="btn-primary" @click="cetakPDF">
        📄 Cetak Laporan ke PDF
      </button>
    </div>

    <div v-if="isLoading" class="loading-state">Memuat data...</div>
    <div v-else class="glass-card table-card">
      <table>
        <thead>
          <tr v-if="reportType === 'semua' || reportType === 'menipis'">
            <th>No</th>
            <th>Nama Barang</th>
            <th>Satuan</th>
            <th>Stok Awal</th>
            <th>Masuk</th>
            <th>Keluar</th>
            <th>Opname</th>
            <th>Sisa Stok</th>
          </tr>
          <tr v-else>
            <th>No</th>
            <th>Tanggal</th>
            <th>Nama Barang</th>
            <th>Satuan</th>
            <th>Jumlah</th>
          </tr>
        </thead>
        <tbody>
          <template v-if="reportType === 'semua' || reportType === 'menipis'">
            <tr v-for="(p, i) in reportData" :key="p.id">
              <td>{{ i + 1 }}</td>
              <td class="name-cell">{{ p.name }}</td>
              <td>{{ p.satuan }}</td>
              <td>{{ p.stock_awal }}</td>
              <td class="ok">+{{ p.totalMasuk }}</td>
              <td class="err">-{{ p.totalKeluar }}</td>
              <td>
                <div v-if="p.opnames.length" class="opname-list">
                  <div v-for="op in p.opnames" :key="op.id" class="opname-chip">
                    <span :class="op.tipe === 'penambahan' ? 'ok' : 'err'">
                      {{ op.tipe === 'penambahan' ? '+' : '-' }}{{ op.stock }}
                    </span>
                    <span class="opname-ket">{{ op.keterangan }}</span>
                  </div>
                </div>
                <span v-else class="muted">-</span>
              </td>
              <td class="sisa" :class="p.stock_saat_ini <= 5 ? 'err' : 'ok'">{{ p.stock_saat_ini }}</td>
            </tr>
          </template>

          <template v-else>
            <tr v-for="(p, i) in reportData" :key="i">
              <td>{{ i + 1 }}</td>
              <td class="muted">{{ new Date(p.created_at).toLocaleDateString('id-ID') }}</td>
              <td class="name-cell">{{ p.name }}</td>
              <td>{{ p.satuan }}</td>
              <td :class="reportType === 'masuk' ? 'ok' : 'err'">
                {{ reportType === 'masuk' ? '+' : '-' }}{{ p.jumlah }}
              </td>
            </tr>
          </template>

          <tr v-if="!reportData.length">
            <td colspan="8" class="empty-cell">Tidak ada data ditemukan.</td>
          </tr>
        </tbody>
      </table>
    </div>
  </DashboardLayout>
</template>

<style scoped>
.hero { margin-bottom: 24px; }
.hero h1 { font-size: 26px; color: #f8fafc; margin-bottom: 4px; }
.gradient-text { background: linear-gradient(135deg, #6366f1, #f59e0b); -webkit-background-clip: text; -webkit-text-fill-color: transparent; }
.hero p { color: #94a3b8; font-size: 14px; }

.glass-card { background: #1e1e2e; border: 1px solid #2a2a3d; border-radius: 12px; }
.filter-card { padding: 20px; margin-bottom: 20px; }
.filter-top { display: flex; justify-content: space-between; align-items: center; margin-bottom: 16px; }
.filter-title { display: flex; align-items: center; gap: 8px; color: #f1f5f9; }
.filter-row { display: flex; gap: 16px; flex-wrap: wrap; }
.filter-group { display: flex; flex-direction: column; gap: 6px; }
.filter-group label { font-size: 11px; color: #64748b; font-weight: 700; text-transform: uppercase; }
.filter-group select, .filter-group input { 
  background: #13131f; border: 1px solid #2a2a3d; color: #fff; 
  padding: 8px 12px; border-radius: 6px; outline: none; font-size: 13px;
}

.btn-ghost { background: transparent; border: 1px solid #334155; color: #94a3b8; padding: 4px 12px; border-radius: 6px; cursor: pointer; font-size: 12px; }
.btn-primary { background: #6366f1; color: #fff; border: none; padding: 10px 20px; border-radius: 8px; font-weight: 600; cursor: pointer; margin-bottom: 20px; transition: 0.2s; }
.btn-primary:hover { background: #4f46e5; transform: translateY(-1px); }

.table-card { overflow-x: auto; }
table { width: 100%; border-collapse: collapse; min-width: 800px; }
th { background: #252538; text-align: left; padding: 12px 16px; font-size: 11px; color: #64748b; text-transform: uppercase; }
td { padding: 12px 16px; border-top: 1px solid #2a2a3d; font-size: 14px; color: #cbd5e1; }
.name-cell { font-weight: 600; color: #fff; }
.ok { color: #4ade80; }
.err { color: #f87171; }
.muted { color: #64748b; font-size: 12px; }
.empty-cell { text-align: center; padding: 40px; color: #64748b; }

.opname-list { display: flex; flex-direction: column; gap: 4px; }
.opname-chip { display: flex; align-items: center; gap: 6px; font-size: 11px; }
.opname-ket { background: rgba(255,255,255,0.05); padding: 1px 6px; border-radius: 4px; color: #94a3b8; }
.loading-state { padding: 40px; text-align: center; color: #64748b; }
</style>