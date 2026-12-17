<template>
  <div class="customer-display" :class="{ 'connected': connected }">
    <div class="bg-overlay"></div>
    
    <transition name="screen-fade">
      <WelcomeScreen
        v-if="uiState === 'WELCOME'"
        :logoTpv="logoTpv"
        :parametros="parametros"
        :currentTime="currentTime"
      />
    </transition>

    <transition name="screen-fade">
      <TicketScreen
        v-if="uiState === 'TICKET'"
        :logoTpv="logoTpv"
        :parametros="parametros"
        :connected="connected"
        :currentTime="currentTime"
        :totalUnidades="totalUnidades"
        :orderedList="orderedList"
        :totalPrecio="totalPrecio"
        :currentTicket="currentTicket"
      />
    </transition>

    <transition name="screen-fade">
      <PaymentScreen
        v-if="uiState === 'PAYMENT'"
        :logoTpv="logoTpv"
        :currentTime="currentTime"
        :modalPago="modalPago"
      />
    </transition>

    <transition name="screen-fade">
      <div v-if="uiState === 'EMAIL'" class="email-screen">
        <div class="email-content">
          <div class="email-modal-card">
            <div class="email-icon">
              <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round">
                <rect x="2" y="4" width="20" height="16" rx="2"/>
                <path d="m22 7-8.97 5.7a1.94 1.94 0 0 1-2.06 0L2 7"/>
              </svg>
            </div>
            <template v-if="modalCorreo.escribiendo">
              <h2 class="email-modal-title">{{ $t('visor.emailTicketTitle', 'Su ticket será enviado a') }}</h2>
              <p class="email-modal-subtitle">
                {{ $t('visor.checkEmailCorrect', 'Compruebe que la dirección sea correcta') }}
              </p>
              <div class="email-preview-box" :class="{ 'has-value': modalCorreo.destinatario }">
                <span>{{ modalCorreo.destinatario || '...' }}</span>
                <span v-if="!modalCorreo.enviado" class="typing-cursor">|</span>
              </div>
            </template>
            <h2 v-else class="email-modal-title">
              {{ $t('visor.emailTicketQuestion', '¿Desea recibir el ticket por correo electrónico?') }}
            </h2>
            <p v-if="modalCorreo.enviado" class="email-sent-badge">
              {{ $t('visor.ticketSentSuccess', '¡Ticket enviado correctamente!') }}
            </p>
          </div>
        </div>

        <div class="payment-footer">
          <div class="footer-clock">{{ currentTime }}</div>
          <div class="footer-branding">
            <span>{{ $t('visor.developedBy', 'Desarrollado por') }} hitsystems.es</span>
          </div>
        </div>
      </div>
    </transition>

    <transition name="screen-fade">
      <ThankYouScreen
        v-if="uiState === 'THANK_YOU'"
        :currentTime="currentTime"
        :logoTpv="logoTpv"
      />
    </transition>
  </div>
</template>

<script>
import { ref, computed, onMounted, onUnmounted } from 'vue'
import { io } from "socket.io-client"
import { useI18n } from 'vue-i18n'
import WelcomeScreen from './components/WelcomeScreen.vue'
import TicketScreen from './components/TicketScreen.vue'
import PaymentScreen from './components/PaymentScreen.vue'
import ThankYouScreen from './components/ThankYouScreen.vue'

export default {
  name: 'App',
  components: {
    WelcomeScreen,
    TicketScreen,
    PaymentScreen,
    ThankYouScreen
  },
  setup() {
    const { locale } = useI18n()
    const connected = ref(false)
    const currentTicket = ref({ lista: [] })
    const currentTime = ref('')
    const parametros = ref(null)
    const logoTpv = ref(null)

    const modalPago = ref({
      activo: false,
      total: 0,
      metodoPago: null,
      propina: 0
    })

    const modalCorreo = ref({
      activo: false,
      destinatario: '',
      idTicket: null,
      enviado: false,
      // false: se pregunta si quiere el ticket; true: se está escribiendo el correo.
      escribiendo: false
    })

    const uiState = ref('WELCOME')
    let thankYouTimeout = null
    let emailSentTimeout = null
    let emailIdleTimeout = null

    const EMAIL_IDLE_MS = 120000
    const armEmailTimeout = () => {
      if (emailIdleTimeout) clearTimeout(emailIdleTimeout)
      emailIdleTimeout = setTimeout(() => {
        emailIdleTimeout = null
        if (uiState.value === 'EMAIL') {
          modalCorreo.value = { activo: false, destinatario: '', idTicket: null, enviado: false, escribiendo: false }
          goToThankYou()
        }
      }, EMAIL_IDLE_MS)
    }

    const goToThankYou = () => {
      if (thankYouTimeout) {
        clearTimeout(thankYouTimeout)
        thankYouTimeout = null
      }
      uiState.value = 'THANK_YOU'
      thankYouTimeout = setTimeout(() => {
        if (uiState.value === 'THANK_YOU') {
          uiState.value = 'WELCOME'
          currentTicket.value = { lista: [] }
        }
        thankYouTimeout = null
      }, 5000)
    }

    const updateClock = () => {
      const now = new Date()
      currentTime.value = now.toLocaleTimeString([], { hour: '2-digit', minute: '2-digit', second: '2-digit' })
    }

    const totalPrecio = computed(() => {
      if (!currentTicket.value || !currentTicket.value.lista) return 0
      return currentTicket.value.lista.reduce((sum, item) => sum + (item.subtotal || 0), 0)
    })

    const orderedList = computed(() => {
      if (!currentTicket.value || !currentTicket.value.lista) return []
      return [...currentTicket.value.lista].reverse()
    })

    const totalUnidades = computed(() => {
      if (!currentTicket.value || !currentTicket.value.lista) return 0
      return currentTicket.value.lista.reduce((sum, item) => sum + (item.unidades || 0), 0)
    })

    let socket
    let clockInterval

    onMounted(() => {
      updateClock()
      clockInterval = setInterval(updateClock, 1000)

      const socketUrl = "ws://" + window.location.hostname + ":5051"
      socket = io(socketUrl, {
        reconnectionDelayMax: 10000,
        transports: ['websocket']
      })

      socket.on("connect", () => {
        connected.value = true
        socket.emit("cargarParametros")
        socket.emit("cargarLogoTpv")
      })

      socket.on("disconnect", () => {
        connected.value = false
      })

      socket.on("cargarParametros", (data) => {
        parametros.value = data
        if (data && data.idiomaTienda) {
          locale.value = data.idiomaTienda.toLowerCase()
        }
      })

      socket.on("cargarLogoTpv", (data) => {
        logoTpv.value = data
      })

      socket.on("cargarCestas", (arrayCestas) => {
        if (uiState.value === 'PAYMENT' || uiState.value === 'EMAIL') return

        if (!arrayCestas || arrayCestas.length === 0) {
          currentTicket.value = { lista: [] }
          if (uiState.value === 'TICKET') uiState.value = 'WELCOME'
          return
        }

        let targetCesta = null
        const firstCesta = arrayCestas[0]
        const idTrabajadorActivo = firstCesta ? firstCesta.idTrabajadorActivo : null

        if (idTrabajadorActivo !== null && idTrabajadorActivo !== undefined) {
          const cestasDelTrabajador = arrayCestas.filter(
            c => c.trabajador === idTrabajadorActivo && c.modo === 'VENTA'
          )
          const cestasDelTrabajadorConArticulos = cestasDelTrabajador
            .filter(c => c.lista && c.lista.length > 0)
            .sort((a, b) => (b.timestamp || 0) - (a.timestamp || 0))

          targetCesta = cestasDelTrabajadorConArticulos[0] || cestasDelTrabajador[0] || null

          if (!targetCesta) {
            const otrasCestasDelTrabajador = arrayCestas
              .filter(c => c.trabajador === idTrabajadorActivo)
              .sort((a, b) => {
                const aTieneArticulos = a.lista && a.lista.length > 0 ? 1 : 0
                const bTieneArticulos = b.lista && b.lista.length > 0 ? 1 : 0
                return bTieneArticulos - aTieneArticulos || (b.timestamp || 0) - (a.timestamp || 0)
              })
            targetCesta = otrasCestasDelTrabajador[0] || null
          }
        }

        if (!targetCesta) {
          const directSales = arrayCestas.filter(c => c.modo === 'VENTA' && (c.indexMesa === null || c.indexMesa === undefined) && c.lista && c.lista.length > 0)
          if (directSales.length > 0) {
            targetCesta = directSales.sort((a, b) => b.timestamp - a.timestamp)[0]
          } else {
            targetCesta = arrayCestas
              .filter(c => c.lista && c.lista.length > 0)
              .sort((a, b) => b.timestamp - a.timestamp)[0]
          }
        }

        if (targetCesta) {
          currentTicket.value = targetCesta
          if (targetCesta.lista && targetCesta.lista.length > 0) {
            if (thankYouTimeout) {
              clearTimeout(thankYouTimeout)
              thankYouTimeout = null
            }
            uiState.value = 'TICKET'
          } else if (uiState.value === 'TICKET') {
            uiState.value = 'WELCOME'
          }
        } else {
          currentTicket.value = { lista: [] }
          if (uiState.value === 'TICKET') uiState.value = 'WELCOME'
        }
      })

      socket.on("modalCobro", ({ total, metodoPago, propina } = {}) => {
        // Un cobro nuevo manda sobre una pantalla de correo pendiente.
        if (emailSentTimeout) {
          clearTimeout(emailSentTimeout)
          emailSentTimeout = null
        }
        if (emailIdleTimeout) {
          clearTimeout(emailIdleTimeout)
          emailIdleTimeout = null
        }
        modalCorreo.value = { activo: false, destinatario: '', idTicket: null, enviado: false, escribiendo: false }
        if (thankYouTimeout) {
          clearTimeout(thankYouTimeout)
          thankYouTimeout = null
        }
        uiState.value = 'PAYMENT'
        modalPago.value = {
          activo: true,
          total: typeof total === 'number' ? total : (parseFloat(total) || 0),
          metodoPago: metodoPago || null,
          propina: typeof propina === 'number' ? propina : (parseFloat(propina) || 0)
        }
      })

      socket.on("cerrarModalCobro", ({ pagado, envioComprobante } = {}) => {
        modalPago.value.activo = false
        // Pantalla del comprobante: el TPV la manda dentro de pagado
        // ({ envioComprobante: true, escribiendo, destinatario, enviado }) porque
        // el backend reenvía pagado tal cual. El "gracias" llega al responder,
        // con cerrarModalCobro { pagado: true }.
        if (pagado && typeof pagado === 'object' && pagado.envioComprobante) {
          mostrarComprobante(pagado)
        } else if (pagado === 'envioComprobante' || (pagado && envioComprobante)) {
          mostrarComprobante({})
        } else if (pagado) {
          if (emailIdleTimeout) {
            clearTimeout(emailIdleTimeout)
            emailIdleTimeout = null
          }
          if (emailSentTimeout) {
            clearTimeout(emailSentTimeout)
            emailSentTimeout = null
          }
          modalCorreo.value = { activo: false, destinatario: '', idTicket: null, enviado: false, escribiendo: false }
          goToThankYou()
        } else {
          uiState.value = (currentTicket.value.lista && currentTicket.value.lista.length > 0) ? 'TICKET' : 'WELCOME'
        }
      })

      function abrirPantallaCorreo({ destinatario = '', idTicket = null } = {}) {
        if (thankYouTimeout) {
          clearTimeout(thankYouTimeout)
          thankYouTimeout = null
        }
        if (emailSentTimeout) {
          clearTimeout(emailSentTimeout)
          emailSentTimeout = null
        }
        // Llega justo al terminar el cobro: sustituye a la pantalla de pago.
        modalPago.value.activo = false
        modalCorreo.value = { activo: true, destinatario, idTicket, enviado: false, escribiendo: !!destinatario }
        uiState.value = 'EMAIL'
        armEmailTimeout()
      }

      function mostrarComprobante({ escribiendo = false, destinatario = '', enviado = false } = {}) {
        if (enviado) {
          if (thankYouTimeout) {
            clearTimeout(thankYouTimeout)
            thankYouTimeout = null
          }
          modalCorreo.value = { ...modalCorreo.value, activo: true, escribiendo: true, destinatario, enviado: true }
          uiState.value = 'EMAIL'
          armEmailTimeout()
        } else if (escribiendo) {
          handleEmailTyping({ destinatario })
        } else if (!(uiState.value === 'EMAIL' && modalCorreo.value.escribiendo)) {
          // Si ya se está escribiendo el correo, no se vuelve a la pregunta.
          abrirPantallaCorreo()
        }
      }

      socket.on("abrirModalCorreo", (datos = {}) => {
        // Si ya se está escribiendo el correo, no se vuelve a la pregunta.
        if (uiState.value === 'EMAIL' && modalCorreo.value.escribiendo) return
        abrirPantallaCorreo(datos || {})
      })

      const handleEmailTyping = (payload) => {
        const emailText = typeof payload === 'string'
          ? payload
          : (payload?.destinatario ?? payload?.correo ?? payload?.email ?? '')

        if (thankYouTimeout) clearTimeout(thankYouTimeout)
        modalCorreo.value.activo = true
        modalCorreo.value.escribiendo = true
        modalCorreo.value.destinatario = emailText
        uiState.value = 'EMAIL'
        armEmailTimeout()
      }

      socket.on("actualizarCorreoVisor", handleEmailTyping)
      socket.on("actualizarCorreo", handleEmailTyping)
      socket.on("escribirCorreo", handleEmailTyping)

      socket.on("cerrarModalCorreo", ({ enviado = false } = {}) => {
        // Si la pantalla de correo ya se cerró (p. ej. por inactividad), no se repite el agradecimiento.
        if (!modalCorreo.value.activo) return
        if (emailIdleTimeout) clearTimeout(emailIdleTimeout)
        if (emailSentTimeout) clearTimeout(emailSentTimeout)

        if (enviado) {
          modalCorreo.value.enviado = true
          emailSentTimeout = setTimeout(() => {
            modalCorreo.value = { activo: false, destinatario: '', idTicket: null, enviado: false, escribiendo: false }
            goToThankYou()
          }, 1500)
        } else {
          modalCorreo.value = { activo: false, destinatario: '', idTicket: null, enviado: false, escribiendo: false }
          goToThankYou()
        }
      })
    })

    onUnmounted(() => {
      if (socket) socket.disconnect()
      if (clockInterval) clearInterval(clockInterval)
      if (thankYouTimeout) clearTimeout(thankYouTimeout)
      if (emailSentTimeout) clearTimeout(emailSentTimeout)
      if (emailIdleTimeout) clearTimeout(emailIdleTimeout)
    })

    return {
      connected,
      currentTicket,
      orderedList,
      totalPrecio,
      totalUnidades,
      currentTime,
      parametros,
      logoTpv,
      modalPago,
      modalCorreo,
      uiState
    }
  }
}
</script>

<style>
@import url('https://fonts.googleapis.com/css2?family=Outfit:wght@300;400;600;800&display=swap');

:root {
  --primary: #f59e0b;
  --secondary: #fbbf24;
  --accent: #ef4444;
  --bg: #fef3c7;
  --card-bg: rgba(255, 255, 255, 0.98);
  --glass-border: rgba(245, 158, 11, 0.2);
  --text-main: #aa4d17ff;
  --text-muted: #78350f;
  --hit-blue: #0ea5e9;
  --hit-blue-light: #38bdf8;
}

body {
  margin: 0;
  font-family: 'Outfit', sans-serif;
  background-color: var(--bg);
  color: var(--text-main);
  overflow: hidden;
  height: 100vh;
}

.customer-display {
  height: 100vh;
  display: flex;
  flex-direction: column;
  position: relative;
  z-index: 1;
}

.bg-overlay {
  position: absolute;
  inset: 0;
  background: var(--bg);
  z-index: -1;
}

.screen-fade-enter-active,
.screen-fade-leave-active {
  transition: opacity 0.4s ease;
}
.screen-fade-enter-from,
.screen-fade-leave-to {
  opacity: 0;
}

.email-screen {
  position: fixed;
  inset: 0;
  z-index: 250;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  background: var(--bg);
}

.email-content {
  flex: 1;
  display: flex;
  align-items: center;
  justify-content: center;
  padding: 2rem;
}

.email-modal-card {
  background: white;
  border-radius: 28px;
  padding: 3rem 3.5rem;
  max-width: 760px;
  width: 100%;
  text-align: center;
  box-shadow: 0 20px 45px rgba(170, 77, 23, 0.12);
  border: 2px solid var(--glass-border);
  display: flex;
  flex-direction: column;
  align-items: center;
  gap: 1.25rem;
}

.email-icon {
  width: 84px;
  height: 84px;
  border-radius: 22px;
  background: rgba(14, 165, 233, 0.12);
  color: var(--hit-blue);
  display: flex;
  align-items: center;
  justify-content: center;
}

.email-icon svg {
  width: 44px;
  height: 44px;
}

.email-modal-title {
  margin: 0;
  font-size: 2rem;
  font-weight: 800;
  color: var(--text-main);
}

.email-modal-subtitle {
  margin: 0;
  font-size: 1.25rem;
  color: var(--text-muted);
}

.email-preview-box {
  width: 100%;
  min-height: 78px;
  padding: 1.25rem 1.75rem;
  border-radius: 18px;
  background: #f8fafc;
  border: 2px solid var(--hit-blue);
  font-size: clamp(1.4rem, 3vw, 2.2rem);
  font-weight: 700;
  color: #94a3b8;
  display: flex;
  align-items: center;
  justify-content: center;
  word-break: break-all;
  box-sizing: border-box;
}

.email-preview-box.has-value {
  color: #0f172a;
  background: #f0f9ff;
}

.typing-cursor {
  color: var(--hit-blue);
  font-weight: 400;
  margin-left: 2px;
  animation: blinkCursor 1s infinite;
}

@keyframes blinkCursor {
  0%, 49% { opacity: 1; }
  50%, 100% { opacity: 0; }
}

.email-sent-badge {
  margin: 0.5rem 0 0;
  padding: 0.6rem 1.5rem;
  border-radius: 100px;
  background: rgba(34, 197, 94, 0.15);
  color: #16a34a;
  font-weight: 700;
  font-size: 1.15rem;
}

.email-screen .payment-footer {
  width: 100%;
  background: white;
  color: var(--text-muted);
  padding: 0.75rem 3rem;
  display: flex;
  justify-content: space-between;
  align-items: center;
  font-weight: 600;
  letter-spacing: 1px;
  box-shadow: 0 -4px 10px rgba(0, 0, 0, 0.05);
  box-sizing: border-box;
}

.email-screen .footer-clock {
  font-size: 1.25rem;
  color: var(--primary);
}

.email-screen .footer-branding {
  font-size: 0.9rem;
  opacity: 0.7;
}

@media (max-width: 900px) and (max-height: 600px) and (orientation: landscape) {
  .email-content { padding: 1rem; }
  .email-modal-card { padding: 1.5rem 2rem; gap: 0.75rem; }
  .email-icon { width: 52px; height: 52px; }
  .email-icon svg { width: 28px; height: 28px; }
  .email-modal-title { font-size: 1.45rem; }
  .email-modal-subtitle { font-size: 1rem; }
  .email-preview-box { min-height: 56px; padding: 0.75rem 1.25rem; font-size: 1.4rem; }
  .email-screen .payment-footer { padding: 0.5rem 1.5rem; }
}
</style>