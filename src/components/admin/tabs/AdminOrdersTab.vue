<script setup>
import { ref, computed, watch } from 'vue'
import { api } from '@/lib/api'
import { assetUrl } from '@/lib/assets'
import { shippingLabel } from '@/lib/shipping'
import { localizeApiError } from '@/lib/errors'
import { useStore } from '@/composables/useStore'
import { useOrderStatusSSE } from '@/composables/useOrderStatusSSE'
import StatusBadge from '@/components/StatusBadge.vue'

const props = defineProps({
  orders: {
    type: Array,
    default: () => [],
  },
  loading: {
    type: Boolean,
    default: false,
  },
  books: {
    type: Array,
    default: () => [],
  },
})

const emit = defineEmits(['refresh', 'downloadReport'])
const { showToast } = useStore()

const busy = ref({})
const isBusy = (key) => Boolean(busy.value[key])
const setBusy = (key, value) => {
  busy.value = { ...busy.value, [key]: value }
}

function apiErrorText(error, fallback) {
  return localizeApiError(error?.message, error?.status) || fallback
}

function formatRupiah(val) {
  return new Intl.NumberFormat('id-ID', {
    style: 'currency',
    currency: 'IDR',
    minimumFractionDigits: 0,
  }).format(val || 0)
}

function formatDateTime(value) {
  if (!value) return '—'
  const date = new Date(value)
  if (Number.isNaN(date.getTime())) return String(value)
  return new Intl.DateTimeFormat('id-ID', {
    dateStyle: 'medium',
    timeStyle: 'medium',
  }).format(date)
}

function maskEmail(email) {
  if (!email || typeof email !== 'string') return '—'
  const trimmed = email.trim()
  const parts = trimmed.split('@')
  if (parts.length !== 2) return trimmed
  const [name, domain] = parts
  if (name.length <= 2) {
    return `${name.charAt(0)}***@${domain}`
  }
  const maskedMiddle = '*'.repeat(Math.min(name.length - 2, 4))
  return `${name.charAt(0)}${maskedMiddle}${name.charAt(name.length - 1)}@${domain}`
}

function generatePagination(total, current) {
  if (total <= 7) {
    return Array.from({ length: total }, (_, i) => i + 1)
  }
  if (current <= 4) {
    return [1, 2, 3, 4, 5, '...', total]
  }
  if (current >= total - 3) {
    return [1, '...', total - 4, total - 3, total - 2, total - 1, total]
  }
  return [1, '...', current - 1, current, current + 1, '...', total]
}

const orderSearch = ref('')
const orderStatusFilter = ref('all')
const orderSortFilter = ref('newest')
const adminOrderPage = ref(1)
const adminOrdersPerPage = ref(10)

const adminOrderDetail = ref(null)
const adminOrderDetailLoading = ref(false)
const showAdminOrderModal = ref(false)
const copiedKey = ref('')

async function copyValue(text, key = 'default') {
  if (!text) return
  try {
    await navigator.clipboard.writeText(String(text))
    copiedKey.value = key
    setTimeout(() => {
      if (copiedKey.value === key) {
        copiedKey.value = ''
      }
    }, 1800)
  } catch {
    copiedKey.value = ''
  }
}

const filteredAdminOrders = computed(() => {
  const query = orderSearch.value.trim().toLowerCase()
  const status = orderStatusFilter.value

  const list = props.orders.filter((order) => {
    if (status !== 'all' && order.rawStatus !== status) {
      return false
    }
    if (query) {
      const matchInvoice = String(order.invoice || order.id || '').toLowerCase().includes(query)
      const matchCustomer = String(order.customerName || '').toLowerCase().includes(query)
      const matchEmail = String(order.customerEmail || '').toLowerCase().includes(query)
      if (!matchInvoice && !matchCustomer && !matchEmail) {
        return false
      }
    }
    return true
  })

  return list.sort((a, b) => {
    if (orderSortFilter.value === 'total-high') {
      const diff = (Number(b.total) || 0) - (Number(a.total) || 0)
      if (diff !== 0) return diff
      const timeA = a.createdAt ? new Date(a.createdAt).getTime() : 0
      const timeB = b.createdAt ? new Date(b.createdAt).getTime() : 0
      return timeB - timeA
    }
    if (orderSortFilter.value === 'total-low') {
      const diff = (Number(a.total) || 0) - (Number(b.total) || 0)
      if (diff !== 0) return diff
      const timeA = a.createdAt ? new Date(a.createdAt).getTime() : 0
      const timeB = b.createdAt ? new Date(b.createdAt).getTime() : 0
      return timeB - timeA
    }
        const timeA = a.createdAt ? new Date(a.createdAt).getTime() : 0
    const timeB = b.createdAt ? new Date(b.createdAt).getTime() : 0
    if (timeB !== timeA) return timeB - timeA
    return String(b.invoice || b.id || '').localeCompare(String(a.invoice || a.id || ''))
  })
})

const totalAdminOrderPages = computed(() =>
  Math.max(1, Math.ceil(filteredAdminOrders.value.length / adminOrdersPerPage.value)),
)

const paginatedAdminOrders = computed(() => {
  const start = (adminOrderPage.value - 1) * adminOrdersPerPage.value
  return filteredAdminOrders.value.slice(start, start + adminOrdersPerPage.value)
})

const adminOrdersMeta = computed(() => ({
  current_page: adminOrderPage.value,
  per_page: adminOrdersPerPage.value,
  total_items: filteredAdminOrders.value.length,
  total_pages: totalAdminOrderPages.value,
}))

const visibleAdminOrderPages = computed(() =>
  generatePagination(adminOrdersMeta.value.total_pages, adminOrderPage.value),
)

function changeAdminOrderPage(delta) {
  const next = adminOrderPage.value + delta
  if (next < 1 || next > adminOrdersMeta.value.total_pages) return
  adminOrderPage.value = next
}

function setAdminOrderPage(p) {
  if (p === '...' || p === adminOrderPage.value) return
  if (p < 1 || p > adminOrdersMeta.value.total_pages) return
  adminOrderPage.value = p
}

watch([orderSearch, orderStatusFilter, orderSortFilter], () => {
  adminOrderPage.value = 1
})

function adminOrderItemCover(item) {
  let url = item?.cover_image || item?.coverImage || item?.cover || ''
  if (!url && props.books?.length) {
    const found =
      props.books.find((b) => String(b.id) === String(item?.book_id || item?.id)) ||
      props.books.find((b) => b.title === item?.title)
    url = found?.coverImage || found?.cover || ''
  }
  return url ? assetUrl(url) : ''
}

async function openAdminOrder(order) {
  if (!order?.invoice) return
  showAdminOrderModal.value = true
  adminOrderDetail.value = null
  adminOrderDetailLoading.value = true
  try {
    const response = await api.adminOrder(order.invoice)
    adminOrderDetail.value = response.data || null
  } catch (error) {
    showToast(apiErrorText(error, 'Gagal memuat detail pesanan'), { type: 'error' })
    showAdminOrderModal.value = false
  } finally {
    adminOrderDetailLoading.value = false
  }
}

const showDispatchConfirm = ref(false)
const orderToDispatch = ref(null)
const dispatchNote = ref('')

async function confirmDispatch(order) {
  orderToDispatch.value = { ...order }
  dispatchNote.value = ''
  showDispatchConfirm.value = true

  // If courier is not yet set in order row, silently fetch from detail
  if ((!order.courier || !order.courierService) && (order.invoice || order.id)) {
    try {
      const res = await api.adminOrder(order.invoice || order.id)
      if (
        res?.data?.shipping &&
        orderToDispatch.value &&
        (orderToDispatch.value.invoice === order.invoice || orderToDispatch.value.id === order.id)
      ) {
        orderToDispatch.value.courier = res.data.shipping.courier
        orderToDispatch.value.courierService = res.data.shipping.courier_service
      }
    } catch {
      // ignore
    }
  }
}

async function executeDispatch() {
  if (!orderToDispatch.value) return
  const order = orderToDispatch.value
  const invoice = order.invoice || order.id
  const key = `dispatch-${invoice}`
  if (isBusy(key)) return
  setBusy(key, true)
  try {
    const note = dispatchNote.value.trim()
    await api.fulfillOrder(invoice, note)
    emit('refresh')
    if (adminOrderDetail.value && (adminOrderDetail.value.invoice_number === invoice || adminOrderDetail.value.id === invoice)) {
      adminOrderDetail.value.status = 'processing'
      if (adminOrderDetail.value.shipping) {
        adminOrderDetail.value.shipping.order_note = note || null
      }
    }
    showToast(`Pesanan #${invoice} berhasil diproses untuk pengiriman.`, { type: 'success' })
    showDispatchConfirm.value = false
    orderToDispatch.value = null
    dispatchNote.value = ''
  } catch (error) {
    const message = String(error?.message || '')
    showToast(
      /already (processed|fulfilled)/i.test(message)
        ? 'Pesanan ini sudah pernah diproses untuk pengiriman.'
        : message || 'Gagal memproses pengiriman pesanan',
      { type: 'error' },
    )
  } finally {
    setBusy(key, false)
  }
}

const showReturnConfirm = ref(false)
const orderToReturn = ref(null)
const returnReason = ref('')

function confirmReturn(order) {
  orderToReturn.value = order
  returnReason.value = ''
  showReturnConfirm.value = true
}

async function executeReturn() {
  if (!orderToReturn.value) return
  const order = orderToReturn.value
  const invoice = order.invoice || order.id
  const key = `return-${invoice}`
  if (isBusy(key)) return
  setBusy(key, true)
  try {
    const reason = returnReason.value.trim() || 'Retur pesanan oleh admin'
    await api.returnOrder(invoice, reason)
    emit('refresh')
    if (adminOrderDetail.value && (adminOrderDetail.value.invoice_number === invoice || adminOrderDetail.value.id === invoice)) {
      adminOrderDetail.value.status = 'returned'
    }
    showToast(`Pesanan #${invoice} berhasil diretur.`, { type: 'success' })
    showReturnConfirm.value = false
    orderToReturn.value = null
    returnReason.value = ''
  } catch (error) {
    const message = String(error?.message || '')
    showToast(
      /invalid return state|not shipped|already returned/i.test(message)
        ? 'Retur hanya bisa untuk pesanan yang sudah dikirim atau selesai.'
        : message || 'Gagal memproses retur',
      { type: 'error' },
    )
  } finally {
    setBusy(key, false)
  }
}

useOrderStatusSSE({
  onPaymentStatus: (data) => {
    if (!data?.invoice_number) return
    const inv = data.invoice_number
    if (adminOrderDetail.value && (adminOrderDetail.value.invoice_number === inv || adminOrderDetail.value.id === inv)) {
      if (data.order_status) adminOrderDetail.value.status = data.order_status
      if (!adminOrderDetail.value.payment) adminOrderDetail.value.payment = {}
      if (data.payment_status) adminOrderDetail.value.payment.status = data.payment_status
      if (data.paid_at) adminOrderDetail.value.payment.paid_at = data.paid_at
    }
  },
  onShippingStatus: (data) => {
    if (!data?.invoice_number) return
    const inv = data.invoice_number
    if (adminOrderDetail.value && (adminOrderDetail.value.invoice_number === inv || adminOrderDetail.value.id === inv)) {
      if (data.order_status) adminOrderDetail.value.status = data.order_status
      if (!adminOrderDetail.value.shipping) adminOrderDetail.value.shipping = {}
      if (data.waybill_number) adminOrderDetail.value.shipping.tracking_number = data.waybill_number
      if (data.shipping_status) adminOrderDetail.value.shipping.shipping_status = data.shipping_status
    }
  },
})
</script>

<template>
  <div class="space-y-6">
        <div
          class="bg-white border-2 sm:border-3 border-black p-3 sm:p-4 rounded-[2px] shadow-neo-sm flex flex-col md:flex-row md:items-center justify-between gap-3 sm:gap-4"
        >
          <div class="flex flex-col sm:flex-row sm:items-center gap-2.5 sm:gap-3 flex-1 min-w-0">
            <div class="relative w-full sm:flex-1 sm:max-w-md">
              <input
                v-model="orderSearch"
                type="text"
                placeholder="Cari Invoice, Pelanggan, atau Email..."
                class="w-full bg-background border-2 border-black p-2 pl-3 rounded-[2px] font-outfit font-bold text-xs outline-none shadow-neo-sm focus:border-black"
              />
            </div>

                        <div class="grid grid-cols-2 gap-2 w-full sm:w-auto sm:flex sm:items-center sm:gap-2">
              <div class="relative w-full sm:w-auto">
                <select
                  v-model="orderStatusFilter"
                  class="w-full appearance-none bg-white border-2 border-black rounded-[2px] pl-3 pr-8 py-2 font-outfit font-bold text-xs shadow-neo-sm hover:bg-neutral-50 focus:outline-none focus:border-black cursor-pointer transition-all"
                >
                  <option value="all" class="bg-white text-black">Semua Status</option>
                  <option value="waiting_payment" class="bg-white text-black">
                    Menunggu Pembayaran
                  </option>
                  <option value="paid" class="bg-white text-black">Dibayar</option>
                  <option value="processing" class="bg-white text-black">Diproses</option>
                  <option value="shipped" class="bg-white text-black">Dikirim</option>
                  <option value="completed" class="bg-white text-black">Selesai</option>
                  <option value="cancelled" class="bg-white text-black">Dibatalkan</option>
                  <option value="returned" class="bg-white text-black">Diretur</option>
                </select>
                <div class="pointer-events-none absolute right-2.5 top-1/2 -translate-y-1/2 text-black">
                  <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="m19.5 8.25-7.5 7.5-7.5-7.5" />
                  </svg>
                </div>
              </div>

                            <div class="relative w-full sm:w-auto">
                <select
                  v-model="orderSortFilter"
                  class="w-full appearance-none bg-white border-2 border-black rounded-[2px] pl-3 pr-8 py-2 font-outfit font-bold text-xs shadow-neo-sm hover:bg-neutral-50 focus:outline-none focus:border-black cursor-pointer transition-all"
                >
                  <option value="newest">Pesanan Terbaru</option>
                  <option value="total-high">Total: Terbesar</option>
                  <option value="total-low">Total: Terkecil</option>
                </select>
                <div class="pointer-events-none absolute right-2.5 top-1/2 -translate-y-1/2 text-black">
                  <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                    <path stroke-linecap="round" stroke-linejoin="round" d="m19.5 8.25-7.5 7.5-7.5-7.5" />
                  </svg>
                </div>
              </div>
            </div>
          </div>

          <button
            type="button"
            class="neubrutal-btn bg-neo-yellow border-2 border-black px-3.5 py-2 font-outfit font-black text-xs shadow-neo-sm hover:bg-yellow-300 flex items-center justify-center gap-1.5 cursor-pointer shrink-0"
            @click="emit('downloadReport')"
          >
            <svg class="w-4 h-4 text-black shrink-0" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
              <path stroke-linecap="round" stroke-linejoin="round" d="M3 16.5v2.25A2.25 2.25 0 0 0 5.25 21h13.5A2.25 2.25 0 0 0 21 18.75V16.5M16.5 12 12 16.5m0 0L7.5 12m4.5 4.5V3" />
            </svg>
            <span>Unduh Laporan PDF</span>
          </button>
        </div>

        <div class="bg-white border-2 sm:border-3 border-black rounded-[2px] shadow-neo-sm overflow-hidden">
          <div class="overflow-x-auto table-scrollbar">
            <table class="w-full min-w-[880px] text-xs font-sans border-collapse">
              <thead>
                <tr class="bg-black text-white font-outfit font-black text-left">
                  <th class="p-3 whitespace-nowrap min-w-[140px]">INVOICE & TANGGAL</th>
                  <th class="p-3 whitespace-nowrap min-w-[160px]">PELANGGAN</th>
                  <th class="p-3 whitespace-nowrap min-w-[130px]">PEMBAYARAN</th>
                  <th class="p-3 whitespace-nowrap min-w-[80px]">BUKU</th>
                  <th class="p-3 whitespace-nowrap min-w-[110px]">TOTAL</th>
                  <th class="p-3 whitespace-nowrap min-w-[120px]">STATUS PESANAN</th>
                  <th class="p-3 text-right whitespace-nowrap shrink-0">AKSI</th>
                </tr>
              </thead>
              <tbody>
                <tr v-if="loading">
                  <td colspan="7" class="p-8 text-center bg-gray-50/50">
                    <div class="inline-flex items-center justify-center gap-2.5">
                      <span
                        class="inline-block w-4 h-4 rounded-[2px] border-2 border-black border-t-transparent animate-spin shrink-0"
                      ></span>
                      <span class="font-outfit font-black text-sm text-black">
                        Memuat data pesanan...
                      </span>
                    </div>
                  </td>
                </tr>
                <tr v-else-if="!filteredAdminOrders.length">
                  <td colspan="7" class="p-8 text-center bg-gray-50/50">
                    <p class="font-outfit font-black text-sm text-black">Tidak Ada Pesanan</p>
                    <p class="font-sans text-xs text-muted-foreground mt-1">
                      Tidak ditemukan pesanan dengan status atau kriteria filter yang dipilih.
                    </p>
                  </td>
                </tr>
                <template v-else>
                  <tr
                    v-for="order in paginatedAdminOrders"
                    :key="order.id"
                    class="border-b border-black/10 hover:bg-gray-50"
                  >
                    <td class="p-3 whitespace-nowrap">
                      <span class="font-outfit font-black text-black block">#{{ order.id }}</span>
                      <span class="text-muted-foreground text-[10px]">{{ order.date }}</span>
                    </td>
                    <td class="p-3 min-w-[160px]">
                      <span class="font-outfit font-black text-black block">{{
                        order.customerName
                      }}</span>
                      <span class="text-muted-foreground text-[10px]">{{ maskEmail(order.customerEmail) }}</span>
                    </td>
                    <td class="p-3 max-w-xs whitespace-nowrap">
                      <span class="font-bold text-black block">{{ order.paymentMethod }}</span>
                    </td>
                    <td class="p-3 whitespace-nowrap">
                      <span class="text-neutral-800 font-semibold">
                        {{ order.totalQuantity }} item
                      </span>
                    </td>
                    <td class="p-3 whitespace-nowrap">
                      <span class="font-outfit font-black text-neo-violet text-sm block">
                        {{ formatRupiah(order.total) }}
                      </span>
                    </td>
                    <td class="p-3 whitespace-nowrap">
                      <StatusBadge :status="order.rawStatus" size="xs" />
                    </td>
                    <td class="p-3 text-right whitespace-nowrap shrink-0">
                      <div class="flex items-center justify-end gap-1.5 whitespace-nowrap">
                        <button
                          class="neubrutal-btn bg-white border border-black px-2 py-1 font-outfit font-black text-[10px] shadow-neo-sm hover:bg-gray-100 cursor-pointer"
                          @click="openAdminOrder(order)"
                        >
                          Detail
                        </button>
                        <button
                          v-if="order.rawStatus === 'paid'"
                          :disabled="isBusy(`dispatch-${order.invoice || order.id}`)"
                          class="neubrutal-btn bg-neo-yellow border border-black px-2 py-1 font-outfit font-black text-[10px] shadow-neo-sm hover:bg-yellow-300 disabled:opacity-50 cursor-pointer"
                          @click="confirmDispatch(order)"
                        >
                          {{ isBusy(`dispatch-${order.invoice || order.id}`) ? '...' : 'Proses Pengiriman' }}
                        </button>
                        <button
                          v-if="['shipped', 'completed'].includes(order.rawStatus)"
                          :disabled="isBusy(`return-${order.invoice || order.id}`)"
                          class="neubrutal-btn bg-white border border-black px-2 py-1 font-outfit font-black text-[10px] shadow-neo-sm hover:bg-red-50 disabled:opacity-50 cursor-pointer"
                          @click="confirmReturn(order)"
                        >
                          {{ isBusy(`return-${order.invoice || order.id}`) ? '...' : 'Retur' }}
                        </button>
                      </div>
                    </td>
                  </tr>
                </template>
              </tbody>
            </table>
          </div>

                    <div
            v-if="adminOrdersMeta.total_pages > 1 || adminOrdersMeta.total_items > 0"
            class="flex flex-col sm:flex-row sm:items-center justify-between gap-3 p-3.5 sm:p-4 border-t-2 border-black bg-neutral-50"
          >
            <div class="text-xs font-sans font-bold text-neutral-600 text-center sm:text-left">
              Halaman <span class="font-outfit font-black text-black">{{ adminOrdersMeta.current_page }}</span> dari
              <span class="font-outfit font-black text-black">{{ adminOrdersMeta.total_pages }}</span>
              <span class="text-neutral-400 mx-1">·</span>
              Total {{ adminOrdersMeta.total_items }} pesanan
            </div>

            <div v-if="adminOrdersMeta.total_pages > 1" class="flex flex-wrap items-center justify-center sm:justify-end gap-1.5">
              <button
                type="button"
                :disabled="adminOrdersMeta.current_page <= 1 || loading"
                class="neubrutal-btn px-2.5 sm:px-3 py-1.5 rounded-[2px] border-2 border-black font-outfit font-black text-xs transition-all flex items-center gap-1 cursor-pointer"
                :class="[
                  adminOrdersMeta.current_page <= 1 || loading
                    ? 'bg-neutral-100 text-neutral-400 border-neutral-300 cursor-not-allowed shadow-none'
                    : 'bg-white text-black hover:bg-neo-yellow shadow-neo-xs hover:shadow-neo-sm',
                ]"
                @click="changeAdminOrderPage(-1)"
              >
                <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="M15.75 19.5 8.25 12l7.5-7.5" />
                </svg>
                <span>Prev</span>
              </button>

              <button
                v-for="p in visibleAdminOrderPages"
                :key="`admin-order-page-${p}`"
                type="button"
                :disabled="p === '...' || loading"
                class="w-8 h-8 rounded-[2px] border-2 border-black font-outfit font-black text-xs transition-all flex items-center justify-center cursor-pointer"
                :class="[
                  p === adminOrdersMeta.current_page
                    ? 'bg-black text-white shadow-neo-xs'
                    : p === '...'
                      ? 'border-transparent text-neutral-400 cursor-default shadow-none'
                      : 'bg-white text-black hover:bg-neutral-100 shadow-neo-xs hover:shadow-neo-sm',
                ]"
                @click="p !== '...' && setAdminOrderPage(p)"
              >
                {{ p }}
              </button>

              <button
                type="button"
                :disabled="
                  adminOrdersMeta.current_page >= adminOrdersMeta.total_pages || loading
                "
                class="neubrutal-btn px-2.5 sm:px-3 py-1.5 rounded-[2px] border-2 border-black font-outfit font-black text-xs transition-all flex items-center gap-1 cursor-pointer"
                :class="[
                  adminOrdersMeta.current_page >= adminOrdersMeta.total_pages || loading
                    ? 'bg-neutral-100 text-neutral-400 border-neutral-300 cursor-not-allowed shadow-none'
                    : 'bg-white text-black hover:bg-neo-yellow shadow-neo-xs hover:shadow-neo-sm',
                ]"
                @click="changeAdminOrderPage(1)"
              >
                <span>Next</span>
                <svg class="w-3.5 h-3.5" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                  <path stroke-linecap="round" stroke-linejoin="round" d="m8.25 4.5 7.5 7.5-7.5 7.5" />
                </svg>
              </button>
            </div>
          </div>
        </div>

    <!-- Confirm Dispatch Modal -->
    <div
      v-if="showDispatchConfirm && orderToDispatch"
      class="fixed inset-0 z-50 flex items-center justify-center p-4 bg-black/60 backdrop-blur-xs"
      @click.self="showDispatchConfirm = false"
    >
      <div
        class="bg-white border-2 sm:border-3 border-black max-w-lg w-full rounded-[2px] shadow-neo-sm overflow-hidden animate-hero-entrance flex flex-col"
      >
        <!-- Modal Header -->
        <div class="bg-neo-yellow border-b-2 sm:border-b-3 border-black p-3.5 sm:p-4 flex items-center justify-between gap-3 shrink-0">
          <div class="min-w-0 flex-1">
            <h3 class="font-outfit font-black text-sm sm:text-base text-black uppercase tracking-wide">
              Proses Pengiriman
            </h3>
            <p class="font-sans text-[11px] text-black/70 truncate mt-0.5">
              Invoice: #{{ orderToDispatch.invoice || orderToDispatch.id }}
            </p>
          </div>
          <button
            type="button"
            class="w-8 h-8 shrink-0 aspect-square rounded-[2px] bg-white border-2 border-black flex items-center justify-center font-outfit font-black text-sm hover:bg-black hover:text-white transition-colors cursor-pointer"
            aria-label="Tutup modal"
            @click="showDispatchConfirm = false"
          >
            ✕
          </button>
        </div>

        <!-- Modal Body -->
        <div class="p-4 sm:p-5 space-y-4">
          <!-- Order Summary Card -->
          <div class="bg-neutral-50 border-2 border-black p-3 rounded-[2px] text-xs space-y-2">
            <div class="flex items-center justify-between gap-2 border-b border-black/10 pb-2">
              <span class="text-neutral-500 font-medium">Penerima / Pelanggan:</span>
              <span class="font-outfit font-black text-black text-right truncate">
                {{ orderToDispatch.customerName || 'Pelanggan' }}
              </span>
            </div>
            <div class="flex items-center justify-between gap-2">
              <span class="text-neutral-500 font-medium">Layanan Pengiriman:</span>
              <span class="font-outfit font-black text-black text-right uppercase">
                {{ shippingLabel(orderToDispatch.courier, orderToDispatch.courierService) || orderToDispatch.courier || 'Kurir Ekspedisi' }}
              </span>
            </div>
          </div>

          <!-- Description Text -->
          <p class="font-sans text-xs text-neutral-600 leading-relaxed">
            Pesanan akan diteruskan ke sistem logistik kurir untuk penjemputan paket (pickup) dan penerbitan nomor resi resmi.
          </p>

          <!-- Note Field -->
          <div class="space-y-1.5">
            <div class="flex items-center justify-between">
              <label for="dispatch-note" class="font-outfit font-black text-xs text-black uppercase tracking-wider">
                Catatan Pengiriman / Resi
              </label>
              <span class="px-1.5 py-0.5 bg-neutral-100 border border-black/40 rounded-[2px] font-outfit font-bold text-[10px] text-neutral-600 uppercase">
                Opsional
              </span>
            </div>
            <textarea
              id="dispatch-note"
              v-model="dispatchNote"
              rows="3"
              maxlength="200"
              placeholder="Contoh: Fragile / Jangan dibanting, titipkan di pos sekuriti, hubungi sebelum antar..."
              class="w-full bg-background border-2 border-black p-2.5 font-sans text-xs outline-none focus:border-black shadow-neo-sm rounded-[2px]"
            ></textarea>
            <div class="flex items-center justify-between text-[11px] text-neutral-500">
              <span>Catatan ini otomatis dicetak pada label resi paket.</span>
              <span class="font-mono text-[10px] text-neutral-400">{{ dispatchNote.length }}/200</span>
            </div>
          </div>
        </div>

        <!-- Modal Footer -->
        <div class="bg-neutral-50 border-t-2 sm:border-t-3 border-black p-3.5 sm:p-4 flex items-center justify-end gap-2.5 shrink-0">
          <button
            type="button"
            class="neubrutal-btn bg-white border-2 border-black px-4 py-2 font-outfit font-black text-xs shadow-neo-sm hover:bg-neutral-100 cursor-pointer"
            @click="showDispatchConfirm = false"
          >
            Batal
          </button>
          <button
            type="button"
            :disabled="isBusy(`dispatch-${orderToDispatch.invoice || orderToDispatch.id}`)"
            class="neubrutal-btn bg-neo-yellow text-black border-2 border-black px-5 py-2 font-outfit font-black text-xs shadow-neo-sm hover:bg-yellow-300 disabled:opacity-60 cursor-pointer flex items-center gap-1.5"
            @click="executeDispatch"
          >
            <svg
              v-if="isBusy(`dispatch-${orderToDispatch.invoice || orderToDispatch.id}`)"
              class="w-3.5 h-3.5 animate-spin"
              viewBox="0 0 24 24"
              fill="none"
            >
              <circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle>
              <path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8v8H4z"></path>
            </svg>
            <span>{{ isBusy(`dispatch-${orderToDispatch.invoice || orderToDispatch.id}`) ? 'Memproses...' : 'Ya, Proses Pengiriman' }}</span>
          </button>
        </div>
      </div>
    </div>

    <!-- Confirm Return Modal -->
    <div
      v-if="showReturnConfirm && orderToReturn"
      class="fixed inset-0 z-50 flex items-center justify-center p-4 bg-black/60 backdrop-blur-xs"
      @click.self="showReturnConfirm = false"
    >
      <div
        class="bg-white border-2 sm:border-3 border-black max-w-lg w-full rounded-[2px] shadow-neo-sm overflow-hidden animate-hero-entrance flex flex-col"
      >
        <!-- Modal Header -->
        <div class="bg-red-400 border-b-2 sm:border-b-3 border-black p-3.5 sm:p-4 flex items-center justify-between gap-3 shrink-0">
          <div class="min-w-0 flex-1">
            <h3 class="font-outfit font-black text-sm sm:text-base text-black uppercase tracking-wide">
              Konfirmasi Retur Pesanan
            </h3>
            <p class="font-sans text-[11px] text-black/70 truncate mt-0.5">
              Invoice: #{{ orderToReturn.invoice || orderToReturn.id }}
            </p>
          </div>
          <button
            type="button"
            class="w-8 h-8 shrink-0 aspect-square rounded-[2px] bg-white border-2 border-black flex items-center justify-center font-outfit font-black text-sm hover:bg-black hover:text-white transition-colors cursor-pointer"
            aria-label="Tutup modal"
            @click="showReturnConfirm = false"
          >
            ✕
          </button>
        </div>

        <!-- Modal Body -->
        <div class="p-4 sm:p-5 space-y-4">
          <div class="bg-neutral-50 border-2 border-black p-3 rounded-[2px] text-xs space-y-2">
            <div class="flex items-center justify-between gap-2 border-b border-black/10 pb-2">
              <span class="text-neutral-500 font-medium">Pelanggan:</span>
              <span class="font-outfit font-black text-black text-right truncate">
                {{ orderToReturn.customerName || 'Pelanggan' }}
              </span>
            </div>
            <div class="flex items-center justify-between gap-2">
              <span class="text-neutral-500 font-medium">Tindakan:</span>
              <span class="font-mono font-bold text-red-700 text-right">
                Tandai sebagai retur & pulihkan stok
              </span>
            </div>
          </div>

          <p class="font-sans text-xs text-neutral-600 leading-relaxed">
            Pesanan ini akan ditandai sebagai retur. Stok buku terkait akan otomatis dikembalikan ke sistem.
          </p>

          <!-- Return Reason Field -->
          <div class="space-y-1.5">
            <div class="flex items-center justify-between">
              <label for="return-reason" class="font-outfit font-black text-xs text-black uppercase tracking-wider">
                Alasan Retur
              </label>
              <span class="px-1.5 py-0.5 bg-neutral-100 border border-black/40 rounded-[2px] font-outfit font-bold text-[10px] text-neutral-600 uppercase">
                Opsional
              </span>
            </div>
            <input
              id="return-reason"
              v-model="returnReason"
              type="text"
              maxlength="200"
              placeholder="Contoh: Paket rusak saat pengiriman, penerima menolak, alamat salah..."
              class="w-full bg-background border-2 border-black p-2.5 font-sans text-xs outline-none focus:border-black shadow-neo-sm rounded-[2px]"
            />
            <div class="text-right font-mono text-[10px] text-neutral-400">
              {{ returnReason.length }}/200
            </div>
          </div>
        </div>

        <!-- Modal Footer -->
        <div class="bg-neutral-50 border-t-2 sm:border-t-3 border-black p-3.5 sm:p-4 flex items-center justify-end gap-2.5 shrink-0">
          <button
            type="button"
            class="neubrutal-btn bg-white border-2 border-black px-4 py-2 font-outfit font-black text-xs shadow-neo-sm hover:bg-neutral-100 cursor-pointer"
            @click="showReturnConfirm = false"
          >
            Batal
          </button>
          <button
            type="button"
            :disabled="isBusy(`return-${orderToReturn.invoice || orderToReturn.id}`)"
            class="neubrutal-btn bg-red-500 text-white border-2 border-black px-5 py-2 font-outfit font-black text-xs shadow-neo-sm hover:bg-red-600 disabled:opacity-60 cursor-pointer flex items-center gap-1.5"
            @click="executeReturn"
          >
            <svg
              v-if="isBusy(`return-${orderToReturn.invoice || orderToReturn.id}`)"
              class="w-3.5 h-3.5 animate-spin"
              viewBox="0 0 24 24"
              fill="none"
            >
              <circle class="opacity-25" cx="12" cy="12" r="10" stroke="currentColor" stroke-width="4"></circle>
              <path class="opacity-75" fill="currentColor" d="M4 12a8 8 0 018-8v8H4z"></path>
            </svg>
            <span>{{ isBusy(`return-${orderToReturn.invoice || orderToReturn.id}`) ? 'Memproses...' : 'Ya, Retur Pesanan' }}</span>
          </button>
        </div>
      </div>
    </div>

    <!-- Order Detail Modal -->
    <div
      v-if="showAdminOrderModal"
      class="fixed inset-0 z-50 flex items-center justify-center p-3 sm:p-4 bg-black/60 backdrop-blur-xs"
      @click.self="showAdminOrderModal = false"
    >
      <div
        class="bg-white border-2 sm:border-3 border-black max-w-3xl w-full rounded-[2px] shadow-neo-sm overflow-hidden max-h-[90vh] flex flex-col animate-hero-entrance"
      >
        <!-- Modal Header -->
        <div class="bg-neo-yellow border-b-2 sm:border-b-3 border-black p-3.5 sm:p-4 flex items-center justify-between gap-3 shrink-0">
          <div class="min-w-0 flex-1">
            <h3 class="font-outfit font-black text-sm sm:text-base text-black uppercase tracking-wide">
              Detail Pesanan
            </h3>
            <p class="font-sans text-[11px] text-black/70 truncate mt-0.5">
              {{ adminOrderDetail ? `#${adminOrderDetail.invoice_number}` : 'Memuat data pesanan...' }}
            </p>
          </div>
          <button
            type="button"
            class="w-8 h-8 shrink-0 aspect-square rounded-[2px] bg-white border-2 border-black flex items-center justify-center font-outfit font-black text-sm hover:bg-black hover:text-white transition-colors cursor-pointer"
            aria-label="Tutup modal detail pesanan"
            @click="showAdminOrderModal = false"
          >
            ✕
          </button>
        </div>

        <!-- Modal Body -->
        <div class="p-4 sm:p-5 overflow-y-auto space-y-4">
          <div
            v-if="adminOrderDetailLoading"
            class="py-16 flex flex-col items-center justify-center gap-3 text-center"
          >
            <div
              class="w-9 h-9 rounded-[2px] border-3 border-black border-t-transparent animate-spin"
            ></div>
            <p class="font-outfit font-black text-sm text-black">
              Memuat detail pesanan...
            </p>
            <p class="font-sans text-xs text-muted-foreground">
              Mengambil rincian transaksi dari server...
            </p>
          </div>

          <template v-else-if="adminOrderDetail">
            <!-- Top Status Bar -->
            <div class="bg-neutral-50 border-2 border-black p-3.5 rounded-[2px] flex flex-col sm:flex-row sm:items-center justify-between gap-3">
              <div>
                <div class="flex items-center gap-2">
                  <span class="font-outfit font-black text-base sm:text-lg text-black select-all">
                    #{{ adminOrderDetail.invoice_number }}
                  </span>
                  <button
                    type="button"
                    class="p-1 hover:bg-neutral-200 rounded transition-colors cursor-pointer inline-flex items-center justify-center"
                    :title="copiedKey === 'invoice' ? 'Nomor Invoice Disalin' : 'Salin Nomor Invoice'"
                    @click="copyValue(adminOrderDetail.invoice_number, 'invoice')"
                  >
                    <svg v-if="copiedKey === 'invoice'" class="w-4 h-4 text-emerald-600" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                      <path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7" />
                    </svg>
                    <svg v-else class="w-4 h-4 text-neutral-600 hover:text-black" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                      <rect width="13" height="13" x="9" y="9" rx="2" ry="2" />
                      <path d="M5 15H4a2 2 0 0 1-2-2V4a2 2 0 0 1 2-2h9a2 2 0 0 1 2 2v1" />
                    </svg>
                  </button>
                </div>
                <p class="font-sans text-[11px] text-muted-foreground mt-0.5">
                  Waktu Transaksi: <span class="font-semibold text-black">{{ formatDateTime(adminOrderDetail.created_at) }}</span>
                </p>
              </div>
              <div class="flex items-center gap-2 self-start sm:self-auto">
                <StatusBadge :status="adminOrderDetail.status" size="sm" />
              </div>
            </div>

            <!-- Two-Column Information Cards -->
            <div class="grid grid-cols-1 md:grid-cols-2 gap-3.5">
              <!-- Customer & Address Card -->
              <div class="border-2 border-black p-3.5 rounded-[2px] bg-white flex flex-col justify-between space-y-3">
                <div>
                  <div class="border-b-2 border-black/10 pb-1.5 mb-2">
                    <span class="font-outfit font-black text-xs text-black uppercase tracking-wider">
                      Pelanggan & Tujuan
                    </span>
                  </div>
                  <div class="space-y-2 text-xs">
                    <div>
                      <span class="text-[10px] font-outfit font-bold uppercase text-neutral-400 block">Akun Pembeli</span>
                      <span class="font-outfit font-bold text-black">{{ adminOrderDetail.customer?.name || '—' }}</span>
                      <span class="font-sans text-neutral-500 text-[11px] block">{{ maskEmail(adminOrderDetail.customer?.email) }}</span>
                    </div>
                    <div class="pt-2 border-t border-dashed border-black/10">
                      <span class="text-[10px] font-outfit font-bold uppercase text-neutral-400 block">Penerima & Alamat</span>
                      <span class="font-outfit font-black text-black">{{ adminOrderDetail.recipient?.name || '—' }}</span>
                      <span v-if="adminOrderDetail.recipient?.phone" class="font-mono text-[11px] text-neutral-600 block">
                        {{ adminOrderDetail.recipient?.phone }}
                      </span>
                      <p class="font-sans text-neutral-700 leading-relaxed text-[11.5px] mt-1">
                        {{ adminOrderDetail.recipient?.address }},
                        {{ adminOrderDetail.recipient?.subdistrict ? `${adminOrderDetail.recipient.subdistrict}, ` : '' }}
                        {{ adminOrderDetail.recipient?.district ? `${adminOrderDetail.recipient.district}, ` : '' }}
                        {{ adminOrderDetail.recipient?.city }},
                        {{ adminOrderDetail.recipient?.province }}
                        <span class="font-mono font-bold">{{ adminOrderDetail.recipient?.postal_code }}</span>
                      </p>
                    </div>
                  </div>
                </div>
              </div>

              <!-- Shipping & Payment Card -->
              <div class="border-2 border-black p-3.5 rounded-[2px] bg-white flex flex-col justify-between space-y-3">
                <div>
                  <div class="flex items-center justify-between border-b-2 border-black/10 pb-1.5 mb-2">
                    <span class="font-outfit font-black text-xs text-black uppercase tracking-wider">
                      Pengiriman & Pembayaran
                    </span>
                  </div>
                  <div class="space-y-2.5 text-xs">
                    <!-- Shipping -->
                    <div class="space-y-1">
                      <div class="flex justify-between items-center">
                        <span class="text-neutral-500 text-[11px]">Kurir:</span>
                        <span class="font-outfit font-black text-black uppercase text-xs">
                          {{ shippingLabel(adminOrderDetail.shipping?.courier, adminOrderDetail.shipping?.courier_service) || '-' }}
                        </span>
                      </div>
                      <div class="flex justify-between items-center">
                        <span class="text-neutral-500 text-[11px]">Nomor Resi:</span>
                        <div class="flex items-center gap-1.5">
                          <span class="font-mono font-bold text-xs" :class="adminOrderDetail.shipping?.tracking_number ? 'text-neo-violet' : 'text-neutral-400'">
                            {{ adminOrderDetail.shipping?.tracking_number || 'Belum diterbitkan' }}
                          </span>
                          <button
                            v-if="adminOrderDetail.shipping?.tracking_number"
                            type="button"
                            class="p-0.5 hover:bg-neutral-100 rounded transition-colors cursor-pointer inline-flex items-center justify-center"
                            :title="copiedKey === 'resi' ? 'Resi Disalin' : 'Salin Resi'"
                            @click="copyValue(adminOrderDetail.shipping?.tracking_number, 'resi')"
                          >
                            <svg v-if="copiedKey === 'resi'" class="w-3.5 h-3.5 text-emerald-600" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24">
                              <path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7" />
                            </svg>
                            <svg v-else class="w-3.5 h-3.5 text-neutral-600 hover:text-black" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24">
                              <rect width="13" height="13" x="9" y="9" rx="2" ry="2" />
                              <path d="M5 15H4a2 2 0 0 1-2-2V4a2 2 0 0 1 2-2h9a2 2 0 0 1 2 2v1" />
                            </svg>
                          </button>
                        </div>
                      </div>
                      <div v-if="adminOrderDetail.shipping?.status" class="flex justify-between items-center">
                        <span class="text-neutral-500 text-[11px]">Status Kurir:</span>
                        <span class="font-outfit font-bold text-black uppercase text-[11px]">
                          {{ adminOrderDetail.shipping.status }}
                        </span>
                      </div>
                      <div v-if="adminOrderDetail.shipping?.order_note" class="bg-amber-50 border border-black/30 p-2 rounded-[2px] mt-1.5 text-[11px]">
                        <span class="font-outfit font-bold text-amber-900 block text-[10px] uppercase">Catatan Resi:</span>
                        <span class="font-sans text-neutral-800">{{ adminOrderDetail.shipping.order_note }}</span>
                      </div>
                    </div>

                    <!-- Payment -->
                    <div class="pt-2 border-t border-dashed border-black/10 space-y-1">
                      <div class="flex justify-between items-center">
                        <span class="text-neutral-500 text-[11px]">Metode:</span>
                        <span class="font-outfit font-bold text-black">
                          {{ adminOrderDetail.payment?.payment_method_name || adminOrderDetail.payment?.payment_method || '—' }}
                        </span>
                      </div>
                      <div class="flex justify-between items-center">
                        <span class="text-neutral-500 text-[11px]">Status Bayar:</span>
                        <span
                          class="font-outfit font-bold uppercase text-[10px] px-1.5 py-0.5 rounded-[2px]"
                          :class="adminOrderDetail.paid_at || adminOrderDetail.payment?.status === 'settlement' || adminOrderDetail.payment?.status === 'capture' ? 'bg-emerald-100 text-emerald-800 border border-emerald-500' : 'bg-neutral-100 text-neutral-700 border border-neutral-300'"
                        >
                          {{ adminOrderDetail.paid_at ? 'Lunas' : (adminOrderDetail.payment?.status || 'Pending') }}
                        </span>
                      </div>
                      <div v-if="adminOrderDetail.paid_at" class="flex justify-between items-center text-[11px]">
                        <span class="text-neutral-500">Waktu Bayar:</span>
                        <span class="font-sans font-medium text-black">{{ formatDateTime(adminOrderDetail.paid_at) }}</span>
                      </div>
                      <div v-else-if="adminOrderDetail.payment_deadline" class="flex justify-between items-center text-[11px]">
                        <span class="text-neutral-500">Batas Bayar:</span>
                        <span class="font-sans font-medium text-amber-800">{{ formatDateTime(adminOrderDetail.payment_deadline) }}</span>
                      </div>

                      <!-- Payment codes if present -->
                      <div v-if="adminOrderDetail.payment?.va_number || adminOrderDetail.payment?.vaNumber" class="flex justify-between items-center text-[11px] pt-0.5">
                        <span class="text-neutral-500">No. Virtual Account:</span>
                        <div class="flex items-center gap-1 font-mono font-bold text-black">
                          <span>{{ adminOrderDetail.payment.va_number || adminOrderDetail.payment.vaNumber }}</span>
                          <button type="button" @click="copyValue(adminOrderDetail.payment.va_number || adminOrderDetail.payment.vaNumber, 'va')" class="p-0.5 hover:bg-neutral-100 rounded cursor-pointer">
                            <svg v-if="copiedKey === 'va'" class="w-3.5 h-3.5 text-emerald-600" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7" /></svg>
                            <svg v-else class="w-3.5 h-3.5 text-neutral-500" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><rect width="13" height="13" x="9" y="9" rx="2" ry="2" /><path d="M5 15H4a2 2 0 0 1-2-2V4a2 2 0 0 1 2-2h9a2 2 0 0 1 2 2v1" /></svg>
                          </button>
                        </div>
                      </div>

                      <div v-if="adminOrderDetail.payment?.payment_code || adminOrderDetail.payment?.paymentCode" class="flex justify-between items-center text-[11px] pt-0.5">
                        <span class="text-neutral-500">Kode Pembayaran:</span>
                        <div class="flex items-center gap-1 font-mono font-bold text-black">
                          <span>{{ adminOrderDetail.payment.payment_code || adminOrderDetail.payment.paymentCode }}</span>
                          <button type="button" @click="copyValue(adminOrderDetail.payment.payment_code || adminOrderDetail.payment.paymentCode, 'paymentCode')" class="p-0.5 hover:bg-neutral-100 rounded cursor-pointer">
                            <svg v-if="copiedKey === 'paymentCode'" class="w-3.5 h-3.5 text-emerald-600" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7" /></svg>
                            <svg v-else class="w-3.5 h-3.5 text-neutral-500" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><rect width="13" height="13" x="9" y="9" rx="2" ry="2" /><path d="M5 15H4a2 2 0 0 1-2-2V4a2 2 0 0 1 2-2h9a2 2 0 0 1 2 2v1" /></svg>
                          </button>
                        </div>
                      </div>

                      <div v-if="adminOrderDetail.payment?.biller_code || adminOrderDetail.payment?.billerCode" class="flex justify-between items-center text-[11px] pt-0.5">
                        <span class="text-neutral-500">Biller Code:</span>
                        <div class="flex items-center gap-1 font-mono font-bold text-black">
                          <span>{{ adminOrderDetail.payment.biller_code || adminOrderDetail.payment.billerCode }}</span>
                          <button type="button" @click="copyValue(adminOrderDetail.payment.biller_code || adminOrderDetail.payment.billerCode, 'billerCode')" class="p-0.5 hover:bg-neutral-100 rounded cursor-pointer">
                            <svg v-if="copiedKey === 'billerCode'" class="w-3.5 h-3.5 text-emerald-600" fill="none" stroke="currentColor" stroke-width="2.5" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7" /></svg>
                            <svg v-else class="w-3.5 h-3.5 text-neutral-500" fill="none" stroke="currentColor" stroke-width="2" viewBox="0 0 24 24"><rect width="13" height="13" x="9" y="9" rx="2" ry="2" /><path d="M5 15H4a2 2 0 0 1-2-2V4a2 2 0 0 1 2-2h9a2 2 0 0 1 2 2v1" /></svg>
                          </button>
                        </div>
                      </div>
                    </div>
                  </div>
                </div>
              </div>
            </div>

            <!-- Items Table -->
            <div class="border-2 border-black rounded-[2px] overflow-hidden">
              <div class="bg-neutral-100 border-b-2 border-black px-3.5 py-2 flex items-center justify-between">
                <span class="font-outfit font-black text-xs text-black uppercase tracking-wider">
                  Item Pesanan ({{ adminOrderDetail.items?.length || 0 }})
                </span>
                <span class="font-sans text-[11px] text-muted-foreground font-semibold">
                  Total {{ (adminOrderDetail.items || []).reduce((s, it) => s + (Number(it.quantity) || 1), 0) }} Eksemplar
                </span>
              </div>
              <div class="overflow-x-auto table-scrollbar bg-white">
                <table class="w-full min-w-[460px] text-xs font-sans border-collapse">
                  <thead>
                    <tr class="bg-neutral-900 text-white font-outfit font-black text-left text-[11px] uppercase tracking-wider">
                      <th class="p-2.5 whitespace-nowrap min-w-[180px]">Buku</th>
                      <th class="p-2.5 text-center whitespace-nowrap min-w-[60px]">Qty</th>
                      <th class="p-2.5 text-right whitespace-nowrap min-w-[110px]">Harga Satuan</th>
                      <th class="p-2.5 text-right whitespace-nowrap min-w-[120px]">Subtotal</th>
                    </tr>
                  </thead>
                  <tbody>
                    <tr
                      v-for="item in adminOrderDetail.items || []"
                      :key="item.book_id"
                      class="border-b border-black/10 hover:bg-neutral-50 transition-colors"
                    >
                      <td class="p-2.5 min-w-[180px]">
                        <div class="flex items-center gap-2.5">
                          <div class="w-9 h-12 shrink-0 border border-black bg-neutral-100 overflow-hidden flex items-center justify-center shadow-neo-xs rounded-[1px] relative">
                            <img
                              v-if="adminOrderItemCover(item)"
                              :src="adminOrderItemCover(item)"
                              :alt="item.title"
                              class="w-full h-full object-cover"
                              @error="(e) => (e.target.style.display = 'none')"
                            />
                            <span v-else class="text-[9px] font-bold text-neutral-400">Buku</span>
                          </div>
                          <div class="min-w-0">
                            <span class="font-outfit font-bold text-xs text-black line-clamp-2 leading-snug">
                              {{ item.title }}
                            </span>
                            <span v-if="item.weight_grams" class="font-mono text-[10px] text-muted-foreground">
                              {{ item.weight_grams }}g / eks
                            </span>
                          </div>
                        </div>
                      </td>
                      <td class="p-2.5 text-center font-mono font-bold whitespace-nowrap">{{ item.quantity }}</td>
                      <td class="p-2.5 text-right font-mono whitespace-nowrap">{{ formatRupiah(item.price) }}</td>
                      <td class="p-2.5 text-right font-outfit font-black text-black whitespace-nowrap">
                        {{ formatRupiah(item.subtotal || (item.price * item.quantity)) }}
                      </td>
                    </tr>
                  </tbody>
                </table>
              </div>
            </div>

            <!-- Pricing Summary -->
            <div class="bg-neutral-50 border-2 border-black p-3.5 rounded-[2px] font-sans text-xs space-y-1.5">
              <div class="flex justify-between">
                <span class="text-neutral-600">Subtotal Buku</span>
                <span class="font-mono font-bold text-black">
                  {{ formatRupiah(adminOrderDetail.pricing?.items_subtotal) }}
                </span>
              </div>
              <div v-if="Number(adminOrderDetail.pricing?.discount_amount) > 0" class="flex justify-between text-emerald-700">
                <span class="font-medium">Potongan Diskon</span>
                <span class="font-mono font-bold">
                  -{{ formatRupiah(adminOrderDetail.pricing?.discount_amount) }}
                </span>
              </div>
              <div class="flex justify-between">
                <span class="text-neutral-600">Biaya Pengiriman (Ongkir)</span>
                <span class="font-mono font-bold text-black">
                  {{ formatRupiah(adminOrderDetail.pricing?.shipping_cost) }}
                </span>
              </div>
              <div v-if="Number(adminOrderDetail.pricing?.admin_fee) > 0" class="flex justify-between">
                <span class="text-neutral-600">Biaya Admin</span>
                <span class="font-mono font-bold text-black">
                  {{ formatRupiah(adminOrderDetail.pricing?.admin_fee) }}
                </span>
              </div>
              <div class="flex justify-between items-baseline text-sm font-outfit font-black pt-2 border-t-2 border-black text-black">
                <span class="uppercase tracking-wider">Total Pembayaran</span>
                <span class="font-mono text-base text-neo-violet">
                  {{ formatRupiah(adminOrderDetail.pricing?.total_amount) }}
                </span>
              </div>
            </div>
          </template>

          <p v-else class="font-sans text-xs font-semibold text-muted-foreground">
            Detail pesanan tidak tersedia.
          </p>
        </div>
      </div>
    </div>


  </div>
</template>
