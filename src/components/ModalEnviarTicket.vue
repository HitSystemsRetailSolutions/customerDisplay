<template>
  <div v-if="visible" class="modal-overlay">
    <div class="modal-content">
      <h2>{{ $t('tpv.enviarTicketCliente', '¿Desea enviar el ticket al cliente?') }}</h2>
      
      <div class="options">
        <button @click="wantSend = true" :class="{ active: wantSend === true }">
          {{ $t('common.yes', 'Sí') }}
        </button>
        <button @click="wantSend = false; closeModal()" :class="{ active: wantSend === false }">
          {{ $t('common.no', 'No') }}
        </button>
      </div>

      <div v-if="wantSend" class="email-input-section">
        <label>{{ $t('tpv.emailDestinatario', 'Dirección de correo electrónico del destinatario') }}</label>
        <input
          type="email"
          v-model="email"
          @input="onEmailInput"
          placeholder="correo@ejemplo.com"
          autofocus
        />
        <p class="hint">{{ $t('tpv.previewHint', 'El correo se mostrará en tiempo real en el visor del cliente.') }}</p>
      </div>

      <div class="actions">
        <button @click="closeModal" class="btn-cancel">
          {{ $t('common.cancel', 'Cancelar') }}
        </button>
        <button 
          v-if="wantSend" 
          @click="confirmSend" 
          :disabled="!isValidEmail || sending"
          class="btn-confirm"
        >
          {{ sending ? $t('common.sending', 'Enviando...') : $t('tpv.enviar', 'Enviar') }}
        </button>
      </div>

      <p v-if="error" class="error">{{ error }}</p>
      <p v-if="success" class="success">{{ $t('tpv.ticketEnviado', 'Ticket enviado correctamente') }}</p>
    </div>
  </div>
</template>

<script>
import { ref, computed, watch } from 'vue'
import { io } from 'socket.io-client'
import axios from 'axios'

export default {
  name: 'ModalEnviarTicket',
  props: {
    visible: {
      type: Boolean,
      default: false
    },
    idTicket: {
      type: [Number, String],
      required: true
    },
    flagEnabled: {
      type: Boolean,
      default: false
    }
  },
  emits: ['close', 'sent', 'email-updated'],
  setup(props, { emit }) {
    const wantSend = ref(null)
    const email = ref('')
    const sending = ref(false)
    const error = ref('')
    const success = ref(false)

    let socket = null
    let socketReady = false

    const isValidEmail = computed(() => {
      const re = /^[^\s@]+@[^\s@]+\.[^\s@]+$/
      return re.test(email.value.trim())
    })

    const getSocket = () => {
      if (socket) return socket
      const socketUrl = `http://${window.location.hostname}:5051`
      socket = io(socketUrl, {
        transports: ['websocket', 'polling'],
        reconnection: true,
        reconnectionAttempts: 5
      })
      socket.on('connect', () => {
        socketReady = true
      })
      socket.on('disconnect', () => {
        socketReady = false
      })
      return socket
    }

    const emitToVisor = (event, data) => {
      const s = getSocket()
      if (s && socketReady) {
        s.emit(event, data)
      } else if (s) {
        s.once('connect', () => s.emit(event, data))
      }
    }

    const onEmailInput = () => {
      const cleanEmail = email.value.trim()
      emitToVisor('actualizarCorreoVisor', { destinatario: cleanEmail })
      emitToVisor('actualizarCorreo', cleanEmail)
      emitToVisor('escribirCorreo', cleanEmail)
      emit('email-updated', cleanEmail)
    }

    const openModal = () => {
      wantSend.value = null
      email.value = ''
      error.value = ''
      success.value = false
      emitToVisor('abrirModalCorreo', { idTicket: props.idTicket, destinatario: '' })
    }

    const closeModal = () => {
      emitToVisor('cerrarModalCorreo', { enviado: false })
      emit('close')
    }

    const confirmSend = async () => {
      if (!isValidEmail.value) return
      sending.value = true
      error.value = ''

      try {
        const response = await axios.post('/tickets/enviarComprobante', {
          canal: 'correo',
          idTicket: props.idTicket,
          destinatario: email.value.trim()
        })

        if (response.data && !response.data.error) {
          success.value = true
          emitToVisor('cerrarModalCorreo', { enviado: true })
          emit('sent', { destinatario: email.value.trim() })
          setTimeout(() => {
            emit('close')
          }, 1500)
        } else {
          error.value = response.data?.msg || 'Error al enviar el ticket'
        }
      } catch (err) {
        error.value = err.response?.data?.msg || err.message || 'Error de conexión'
      } finally {
        sending.value = false
      }
    }

    watch(() => props.visible, (newVal) => {
      if (newVal && props.flagEnabled) {
        openModal()
      }
    })

    return {
      wantSend,
      email,
      sending,
      error,
      success,
      isValidEmail,
      onEmailInput,
      closeModal,
      confirmSend
    }
  }
}
</script>

<style scoped>
.modal-overlay {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.5);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
}

.modal-content {
  background: white;
  padding: 2rem;
  border-radius: 16px;
  width: 90%;
  max-width: 480px;
  box-shadow: 0 20px 40px rgba(0,0,0,0.2);
  text-align: center;
}

h2 {
  margin-top: 0;
  color: #aa4d17;
}

.options {
  display: flex;
  gap: 1rem;
  justify-content: center;
  margin: 1.5rem 0;
}

.options button {
  padding: 0.75rem 2rem;
  border: 2px solid #e5e7eb;
  background: white;
  border-radius: 12px;
  font-weight: 600;
  cursor: pointer;
}

.options button.active,
.options button:hover {
  border-color: #0ea5e9;
  background: #f0f9ff;
}

.email-input-section {
  margin: 1.5rem 0;
  text-align: left;
}

.email-input-section label {
  display: block;
  margin-bottom: 0.5rem;
  font-weight: 600;
}

.email-input-section input {
  width: 100%;
  padding: 0.85rem 1rem;
  font-size: 1.1rem;
  border: 2px solid #0ea5e9;
  border-radius: 12px;
  box-sizing: border-box;
}

.hint {
  font-size: 0.9rem;
  color: #64748b;
  margin-top: 0.5rem;
}

.actions {
  display: flex;
  gap: 1rem;
  justify-content: center;
  margin-top: 1.5rem;
}

.btn-cancel, .btn-confirm {
  padding: 0.75rem 1.5rem;
  border-radius: 12px;
  font-weight: 600;
  cursor: pointer;
  border: none;
}

.btn-cancel {
  background: #f1f5f9;
  color: #475569;
}

.btn-confirm {
  background: #0ea5e9;
  color: white;
}

.btn-confirm:disabled {
  opacity: 0.5;
  cursor: not-allowed;
}

.error {
  color: #ef4444;
  margin-top: 1rem;
}

.success {
  color: #16a34a;
  margin-top: 1rem;
  font-weight: 600;
}
</style>