<script setup>
import { computed, onMounted, ref } from 'vue'
import { apiRequest } from '../lib/api'
import { useAuthStore } from '../store/auth'
import { useCartStore } from '../store/cart'
import { isShowcaseMode } from '../lib/showcase'

const auth = useAuthStore()
const cart = useCartStore()
const recipientName = ref(auth.user?.name || '')
const recipientPhone = ref('')
const shippingAddress = ref('')
const pendingOrder = ref(null)
const notice = ref('')
const errorMessage = ref('')
const submitting = ref(false)
const couponCode = ref('')
const discountCents = ref(0)
const appliedCoupon = ref('')
const deliveryMethod = ref('home')
const paymentMethod = ref('home_cod')
const convenienceStore = ref('')
const convenienceProviders = ref([])
const convenienceProvider = ref('')
const convenienceStores = ref([])
const storeSearch = ref('')
const memberAddress = ref(auth.user?.address || '')
const manualStoreAddress = ref('')
const mapLocation = ref(null)
const money = (cents) =>
  new Intl.NumberFormat('zh-TW', {
    style: 'currency',
    currency: 'TWD',
    maximumFractionDigits: 0,
  }).format(cents / 100)
const canCheckout = computed(() => Boolean(auth.user))
const totalCents = computed(() => Math.max(0, cart.totalCents - discountCents.value))
const storeMapUrl = computed(() => {
  if (mapLocation.value) {
    const lat = mapLocation.value.lat
    const lng = mapLocation.value.lng
    return `https://www.openstreetmap.org/export/embed.html?bbox=${lng - 0.025},${lat - 0.018},${lng + 0.025},${lat + 0.018}&layer=mapnik&marker=${lat},${lng}`
  }
  return 'https://www.openstreetmap.org/export/embed.html?bbox=121.48,25.03,121.60,25.08&layer=mapnik&marker=25.0478,121.5170'
})

const selectDelivery = (method) => {
  deliveryMethod.value = method
  paymentMethod.value = method === 'convenience' ? 'convenience_cod' : 'home_cod'
}

const searchStoresByAddress = async () => {
  const address = memberAddress.value || manualStoreAddress.value
  if (!address) {
    errorMessage.value = '請輸入取貨地址。'
    return
  }
  try {
    const data = await apiRequest(`/api/maps/geocode?address=${encodeURIComponent(address)}`)
    mapLocation.value = data.location
    if (convenienceProvider.value) await loadConvenienceStores()
  } catch (error) {
    errorMessage.value = error instanceof Error ? error.message : '地址定位失敗。'
  }
}

const loadConvenienceStores = async () => {
  if (!convenienceProvider.value) {
    convenienceStores.value = []
    convenienceStore.value = ''
    return
  }
  const params = new URLSearchParams({ provider: convenienceProvider.value })
  if (storeSearch.value.trim()) params.set('search', storeSearch.value.trim())
  const lookupAddress = memberAddress.value || manualStoreAddress.value
  if (lookupAddress) params.set('address', lookupAddress)
  if (mapLocation.value) {
    params.set('lat', String(mapLocation.value.lat))
    params.set('lng', String(mapLocation.value.lng))
  }
  const data = await apiRequest(`/api/convenience/stores?${params}`)
  convenienceStores.value = data.stores
  if (!convenienceStores.value.some((store) => store.name === convenienceStore.value)) {
    convenienceStore.value = ''
  }
}

const applyCoupon = async () => {
  try {
    const result = await apiRequest('/api/coupons/validate', {
      method: 'POST',
      body: JSON.stringify({ code: couponCode.value }),
    })
    appliedCoupon.value = result.code
    discountCents.value = result.discountCents
    notice.value = `優惠序號 ${result.code} 已套用，折抵 ${money(result.discountCents)}。`
    errorMessage.value = ''
  } catch (error) {
    appliedCoupon.value = ''
    discountCents.value = 0
    errorMessage.value = error instanceof Error ? error.message : '優惠序號無效。'
    notice.value = ''
  }
}

onMounted(() => {
  cart.load().catch((error) => {
    errorMessage.value = error instanceof Error ? error.message : '無法載入購物車。'
  })
  apiRequest('/api/convenience/providers')
    .then((data) => {
      convenienceProviders.value = data.providers
    })
    .catch((error) => {
      errorMessage.value = error instanceof Error ? error.message : '無法載入合作超商。'
    })
  if (memberAddress.value) {
    apiRequest(`/api/maps/geocode?address=${encodeURIComponent(memberAddress.value)}`)
      .then((data) => {
        mapLocation.value = data.location
        if (convenienceProvider.value) loadConvenienceStores()
      })
      .catch(() => {})
  }
})

const setQuantity = async (item, quantity) => {
  try {
    if (quantity < 1) {
      await cart.remove(item.productId)
    } else {
      await cart.setQuantity(item.productId, quantity)
    }
    errorMessage.value = ''
  } catch (error) {
    errorMessage.value = error instanceof Error ? error.message : '更新商品數量失敗。'
  }
}

const checkout = async () => {
  if (!canCheckout.value) return
  submitting.value = true
  errorMessage.value = ''
  try {
    pendingOrder.value = await apiRequest('/api/checkout', {
      method: 'POST',
      body: JSON.stringify({
        recipientName: recipientName.value,
        recipientPhone: recipientPhone.value,
        shippingAddress: shippingAddress.value,
        couponCode: appliedCoupon.value,
        deliveryMethod: deliveryMethod.value,
        paymentMethod: paymentMethod.value,
        convenienceStore: convenienceStore.value,
      }),
    })
    await cart.load()
    notice.value = '訂單已建立，請完成測試付款。'
  } catch (error) {
    errorMessage.value = error instanceof Error ? error.message : '建立訂單失敗。'
  } finally {
    submitting.value = false
  }
}

const completePayment = async () => {
  if (!pendingOrder.value) return
  submitting.value = true
  try {
    await apiRequest(`/api/orders/${encodeURIComponent(pendingOrder.value.orderId)}/mock-pay`, {
      method: 'POST',
      body: JSON.stringify({}),
    })
    pendingOrder.value = null
    notice.value = '測試付款完成，訂單已成立。可至會員中心查詢訂單。'
    errorMessage.value = ''
  } catch (error) {
    errorMessage.value = error instanceof Error ? error.message : '付款失敗。'
  } finally {
    submitting.value = false
  }
}
</script>

<template>
  <main class="store-page">
    <header class="store-header">
      <router-link to="/" class="brand-lockup">
        <span class="brand-mark">日</span><span class="brand-name">好日生活 <small>GOODDAY STUDIO</small></span>
      </router-link>
      <nav class="store-nav" aria-label="商店導覽">
        <router-link to="/shop">繼續購物</router-link>
        <router-link to="/account">會員中心</router-link>
      </nav>
    </header>

    <section class="cart-main">
      <div class="shop-section-heading">
        <div><span class="section-kicker">YOUR SHOPPING BAG</span><h1>購物車</h1></div>
        <router-link to="/shop" class="text-link">繼續購物 <span>↗</span></router-link>
      </div>
      <div v-if="notice" class="notice-banner" role="status">{{ notice }}</div>
      <div v-if="errorMessage" class="error-banner" role="alert">{{ errorMessage }}</div>

      <section v-if="pendingOrder" class="payment-test-panel">
        <span class="section-kicker">TEST PAYMENT</span>
        <h2>訂單已建立</h2>
        <p>訂單編號：{{ pendingOrder.orderId }}</p>
        <p>金額：<strong>{{ money(pendingOrder.totalCents) }}</strong></p>
        <p class="payment-test-warning">目前為模擬測試金流，不會實際扣款。</p>
        <button class="store-primary-button" :disabled="submitting" @click="completePayment">
          {{ submitting ? '處理中…' : '模擬完成付款' }}
        </button>
      </section>

      <p v-else-if="cart.loading" class="shop-empty-state">正在載入購物車…</p>
      <section v-else-if="!cart.items.length" class="cart-empty">
        <span class="cart-empty-mark">日</span>
        <h2>購物車還沒有商品</h2>
        <p>去逛逛日常選物，找到喜歡的好物吧。</p>
        <router-link to="/shop" class="store-primary-button">前往選物商城 <span>→</span></router-link>
      </section>
      <div v-else class="cart-layout">
        <section class="cart-items" aria-label="購物車商品">
          <article v-for="item in cart.items" :key="item.productId" class="cart-item">
            <img :src="item.image" :alt="item.name" />
            <div class="cart-item-detail">
              <h2>{{ item.name }}</h2>
              <p>{{ money(item.priceCents) }}</p>
              <small>庫存 {{ item.stock }} 件</small>
            </div>
            <div class="cart-quantity">
              <button :aria-label="`減少${item.name}數量`" @click="setQuantity(item, item.quantity - 1)">−</button>
              <span>{{ item.quantity }}</span>
              <button :disabled="item.quantity >= item.stock" :aria-label="`增加${item.name}數量`" @click="setQuantity(item, item.quantity + 1)">＋</button>
            </div>
            <strong class="cart-item-total">{{ money(item.priceCents * item.quantity) }}</strong>
            <button class="cart-remove" :aria-label="`移除${item.name}`" @click="setQuantity(item, 0)">移除</button>
          </article>
        </section>

        <aside class="cart-summary">
          <span class="section-kicker">ORDER SUMMARY</span>
          <h2>訂單摘要</h2>
          <div class="cart-summary-row"><span>商品小計</span><strong>{{ money(cart.totalCents) }}</strong></div>
          <div v-if="discountCents" class="cart-summary-row"><span>優惠折抵</span><strong>-{{ money(discountCents) }}</strong></div>
          <div class="cart-summary-row"><span>運費</span><strong>免運</strong></div>
          <div class="cart-summary-total"><span>總計</span><strong>{{ money(totalCents) }}</strong></div>
          <template v-if="canCheckout">
            <form class="checkout-form" @submit.prevent="checkout">
              <div class="coupon-checkout-row">
                <label class="form-field"><span>優惠序號</span><input v-model.trim="couponCode" maxlength="40" placeholder="輸入序號" /></label>
                <button class="store-secondary-button" type="button" :disabled="!couponCode" @click="applyCoupon">套用</button>
              </div>
              <fieldset class="checkout-option-group">
                <legend>配送方式</legend>
                <label><input type="radio" name="delivery" value="home" :checked="deliveryMethod === 'home'" @change="selectDelivery('home')" /> 宅配到府</label>
                <label><input type="radio" name="delivery" value="convenience" :checked="deliveryMethod === 'convenience'" @change="selectDelivery('convenience')" /> 超商取貨</label>
              </fieldset>
              <fieldset v-if="deliveryMethod === 'convenience'" class="checkout-option-group">
                <legend>選擇超商</legend>
                <select v-model="convenienceProvider" required @change="loadConvenienceStores">
                  <option value="" disabled>請選擇超商</option>
                  <option v-for="provider in convenienceProviders" :key="provider.id" :value="provider.code">{{ provider.name }}</option>
                </select>
                <div v-if="!memberAddress" class="store-address-search">
                  <input v-model.trim="manualStoreAddress" placeholder="輸入取貨地址，例如台北市信義區..." maxlength="300" />
                  <button class="store-secondary-button" type="button" @click="searchStoresByAddress">搜尋附近門市</button>
                </div>
                <input v-model="storeSearch" placeholder="搜尋門市名稱或地址" @input="loadConvenienceStores" />
                <select v-model="convenienceStore" required :disabled="!convenienceProvider">
                  <option value="" disabled>請選擇取貨門市</option>
                  <option v-for="store in convenienceStores" :key="store.id" :value="store.name">{{ store.name }} — {{ store.address }}</option>
                </select>
                <div class="store-map-panel">
                  <iframe :src="storeMapUrl" title="附近超商分店地圖" loading="lazy" referrerpolicy="no-referrer" />
                  <small>{{ memberAddress ? `預設依會員地址：${memberAddress}` : (manualStoreAddress ? `依手動地址：${manualStoreAddress}` : '未填地址時請手動輸入取貨地址') }}</small>
                </div>
                <label class="checkout-payment-option"><input type="radio" name="payment" value="convenience_cod" v-model="paymentMethod" /> 超商貨到付款</label>
              </fieldset>
              <fieldset v-else class="checkout-option-group">
                <legend>付款方式</legend>
                <label><input type="radio" name="payment" value="credit_card" v-model="paymentMethod" /> 信用卡付款</label>
                <label><input type="radio" name="payment" value="home_cod" v-model="paymentMethod" /> 宅配貨到付款</label>
              </fieldset>
              <label class="form-field"><span>收件人</span><input v-model.trim="recipientName" required maxlength="60" autocomplete="name" /></label>
              <label class="form-field"><span>聯絡電話</span><input v-model.trim="recipientPhone" required maxlength="24" autocomplete="tel" /></label>
              <label v-if="deliveryMethod === 'home'" class="form-field"><span>配送地址</span><textarea v-model.trim="shippingAddress" required minlength="5" maxlength="300" rows="2" autocomplete="street-address" /></label>
              <button class="store-primary-button" type="submit" :disabled="submitting">
                {{ submitting ? '建立訂單中…' : '建立訂單並前往測試付款' }} <span>→</span>
              </button>
            </form>
          </template>
          <div v-else class="checkout-login-prompt">
            <p v-if="isShowcaseMode">這是前端展示版，購物車僅供瀏覽；登入、下單與付款功能未啟用。</p>
            <template v-else>
              <p>結帳前請先登入或註冊會員，購物車商品會保留。</p>
              <router-link :to="{ path: '/account', query: { redirect: '/cart' } }" class="store-primary-button">會員登入 / 註冊 <span>→</span></router-link>
            </template>
          </div>
          <p v-if="!isShowcaseMode" class="payment-test-warning">測試金流不會實際收款。正式金流尚未設定。</p>
        </aside>
      </div>
    </section>
  </main>
</template>
