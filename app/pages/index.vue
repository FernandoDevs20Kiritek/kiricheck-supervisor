<template>
  <main class="min-h-screen bg-[radial-gradient(circle_at_top,_#dff2f8,_#f8fbfd_60%)] px-5 py-10">
    <section class="mx-auto flex w-full max-w-md flex-col gap-6">
      <header class="space-y-2 text-center">
        <img src="/logo.png" alt="KiriCheck" class="mx-auto h-16 w-auto" />
        <h1 class="text-2xl font-semibold text-slate-900">
          {{ currentTitle }}
        </h1>
        <p class="text-sm text-slate-600">
          {{ currentSubtitle }}
        </p>
      </header>

      <div class="space-y-4 rounded-3xl border border-slate-200 bg-white/80 p-5 shadow-xl shadow-slate-200/40 backdrop-blur">
        <div v-if="step === steps.permissions" class="space-y-3">
          <button
            class="flex w-full items-center justify-between rounded-2xl border border-slate-200 bg-white px-4 py-4 text-left text-sm font-semibold text-slate-700"
            @click="requestCameraPermission"
          >
            <span>Permitir camara</span>
            <span :class="cameraGranted ? 'text-[#1c3cc4]' : 'text-slate-400'">
              {{ cameraGranted ? 'Concedido' : 'Pendiente' }}
            </span>
          </button>
          <button
            class="flex w-full items-center justify-between rounded-2xl border border-slate-200 bg-white px-4 py-4 text-left text-sm font-semibold text-slate-700"
            @click="requestGeoPermission"
          >
            <span>Permitir GPS</span>
            <span :class="geoGranted ? 'text-[#1c3cc4]' : 'text-slate-400'">
              {{ geoGranted ? 'Concedido' : 'Pendiente' }}
            </span>
          </button>
          <button
            class="w-full rounded-2xl bg-[#1c3cc4] px-4 py-3 text-sm font-semibold text-white disabled:cursor-not-allowed disabled:opacity-50"
            :disabled="!cameraGranted || !geoGranted"
            @click="goToAction"
          >
            Continuar
          </button>
        </div>

        <div v-else-if="step === steps.action" class="space-y-3">
          <button
            class="w-full rounded-2xl border px-4 py-4 text-sm font-semibold"
            :class="action === 'entrada' ? 'border-[#1c3cc4] bg-[#1c3cc4] text-white' : 'border-[#1c3cc4] bg-white text-[#1c3cc4]'"
            @click="action = 'entrada'"
          >
            Entrada
          </button>
          <button
            class="w-full rounded-2xl border px-4 py-4 text-sm font-semibold"
            :class="action === 'salida' ? 'border-[#1c3cc4] bg-[#1c3cc4] text-white' : 'border-[#1c3cc4] bg-white text-[#1c3cc4]'"
            @click="action = 'salida'"
          >
            Salida
          </button>
          <button
            class="w-full rounded-2xl bg-[#1c3cc4] px-4 py-3 text-sm font-semibold text-white disabled:cursor-not-allowed disabled:opacity-50"
            :disabled="!action"
            @click="beginScan"
          >
            Continuar
          </button>
        </div>

        <div v-else-if="step === steps.scan" class="space-y-3">
          <div class="relative overflow-hidden rounded-2xl border border-slate-200 bg-slate-950/90">
            <video ref="videoQr" class="h-56 w-full object-cover opacity-90" muted playsinline></video>
            <div class="pointer-events-none absolute inset-0 flex items-center justify-center">
              <div class="h-36 w-36 rounded-2xl border-2 border-white/70"></div>
            </div>
            <div class="absolute inset-x-8 top-1/2 h-[2px] animate-pulse bg-[#1c3cc4]"></div>
          </div>
          <p v-if="!qrDetectorSupported" class="text-xs text-slate-500">
            Escaneo automatico no soportado en este navegador. Usa el campo manual.
          </p>
          <textarea
            v-model="qrPayload"
            class="h-24 w-full resize-none rounded-2xl border border-slate-200 bg-white px-3 py-2 text-xs text-slate-700"
            placeholder="Pega aqui el codigo del QR"
          ></textarea>
          <p v-if="qrError" class="text-xs text-rose-500">{{ qrError }}</p>
          <div class="flex gap-2">
            <button
              class="flex-1 rounded-2xl border border-slate-200 bg-white px-3 py-2 text-xs font-semibold text-slate-600"
              @click="qrPayload = sampleQr"
            >
              Demo QR
            </button>
            <button
              class="flex-1 rounded-2xl border border-slate-200 bg-white px-3 py-2 text-xs font-semibold text-slate-600"
              @click="confirmQr"
            >
              Validar
            </button>
          </div>
          <button
            class="w-full rounded-2xl border border-slate-200 bg-white px-4 py-3 text-sm font-semibold text-slate-600"
            @click="backToAction"
          >
            Volver
          </button>
        </div>

        <div v-else-if="step === steps.preview" class="space-y-3">
          <div class="rounded-2xl border border-slate-200 bg-slate-50 p-4 text-sm text-slate-700">
            <p class="font-semibold text-slate-900">{{ collaborator?.name }}</p>
            <p>ID: {{ collaborator?.id }}</p>
            <p>{{ collaborator?.department }} · {{ collaborator?.role }}</p>
            <p>Accion: {{ action }}</p>
          </div>
          <p v-if="submitError" class="text-xs text-rose-500">
            {{ submitError }}
          </p>
          <button
            class="w-full rounded-2xl border border-slate-200 bg-white px-4 py-3 text-sm font-semibold text-slate-600"
            @click="rescan"
          >
            Volver a escanear
          </button>
          <button
            class="w-full rounded-2xl bg-[#1c3cc4] px-4 py-3 text-sm font-semibold text-white"
            @click="continueToCapture"
          >
            Tomar foto
          </button>
        </div>

        <div v-else-if="step === steps.capture" class="space-y-3">
          <div class="relative overflow-hidden rounded-2xl border border-slate-200 bg-slate-900">
            <video ref="videoSelfie" class="h-64 w-full object-cover" muted playsinline></video>
            <div class="pointer-events-none absolute inset-0 flex items-center justify-center">
              <div class="h-40 w-28 rounded-full border-2 border-white/70"></div>
            </div>
            <div v-if="flash" class="absolute inset-0 bg-white/80"></div>
          </div>
          <div class="flex items-center justify-between text-sm text-slate-600">
            <span>Cuenta regresiva: {{ isCountingDown ? countdown : 'lista' }}</span>
            <button
              class="rounded-full bg-[#1c3cc4] px-4 py-2 text-xs font-semibold text-white"
              @click="startCountdown"
            >
              Iniciar
            </button>
          </div>
          <button
            class="w-full rounded-2xl border border-slate-200 bg-white px-4 py-3 text-sm font-semibold text-slate-600"
            @click="backToPreview"
          >
            Volver
          </button>
        </div>

        <div v-else-if="step === steps.processing" class="space-y-3 text-center">
          <div class="mx-auto h-12 w-12 animate-spin rounded-full border-4 border-slate-200 border-t-[#1c3cc4]"></div>
          <p class="text-sm text-slate-600">Procesando registro...</p>
        </div>

        <div v-else-if="step === steps.success" class="space-y-3">
          <div class="text-center text-sm font-semibold text-emerald-600">Registro exitoso</div>
          <div class="rounded-2xl border border-slate-200 bg-white p-3">
            <img v-if="selfieDataUrl" :src="selfieDataUrl" alt="Foto" class="h-28 w-full rounded-xl object-cover" />
          </div>
          <button
            class="w-full rounded-2xl bg-[#1c3cc4] px-4 py-3 text-sm font-semibold text-white"
            @click="restart"
          >
            Registrar otro
          </button>
        </div>
      </div>

      <p class="text-center text-xs text-slate-500">Flujo mobile-first optimizado para uso rapido.</p>
    </section>
  </main>
</template>

<script setup lang="ts">
import { computed, ref } from 'vue'
import { useRoute } from 'vue-router'

const steps = {
  permissions: 'permissions',
  action: 'action',
  scan: 'scan',
  preview: 'preview',
  capture: 'capture',
  processing: 'processing',
  success: 'success',
} as const

type Step = (typeof steps)[keyof typeof steps]

type Collaborator = {
  name: string
  id: string
  department: string
  role: string
  expiresAt?: string
  phone?: string
}

const step = ref<Step>(steps.permissions)
const cameraGranted = ref(false)
const geoGranted = ref(false)
const coords = ref<{ lat: number; lng: number } | null>(null)
const action = ref<'entrada' | 'salida' | null>(null)
const qrPayload = ref('')
const qrError = ref('')
const collaborator = ref<Collaborator | null>(null)
const selfieDataUrl = ref('')
const submitError = ref('')
const qrDetectorSupported = ref(false)
const isQrSubmitting = ref(false)
const route = useRoute()

const videoQr = ref<HTMLVideoElement | null>(null)
const videoSelfie = ref<HTMLVideoElement | null>(null)
const flash = ref(false)
const countdown = ref(3)
const isCountingDown = ref(false)
let qrStream: MediaStream | null = null
let selfieStream: MediaStream | null = null
let qrScanFrame: number | null = null
let qrDetector: any = null
let zxingReader: any = null
let zxingControls: { stop: () => void } | null = null

const currentTitle = computed(() => {
  switch (step.value) {
    case steps.permissions:
      return 'Conceder permisos'
    case steps.action:
      return 'Seleccionar accion'
    case steps.scan:
      return 'Escanear QR'
    case steps.preview:
      return 'Confirmar datos'
    case steps.capture:
      return 'Captura facial'
    case steps.processing:
      return 'Procesando'
    case steps.success:
      return 'Registro listo'
    default:
      return 'KiriCheck'
  }
})

const currentSubtitle = computed(() => {
  switch (step.value) {
    case steps.permissions:
      return 'Para continuar necesitas habilitar la camara y el GPS.'
    case steps.action:
      return 'Selecciona la accion antes de escanear.'
    case steps.scan:
      return 'Alinea el QR dentro del marco.'
    case steps.preview:
      return 'Verifica la informacion del colaborador.'
    case steps.capture:
      return 'Alinea tu rostro y presiona iniciar.'
    case steps.processing:
      return 'Validando y registrando datos.'
    case steps.success:
      return 'Registro guardado con exito.'
    default:
      return ''
  }
})

const sampleQr = 'df50bd8a44cb49299d8ecab3c9a657c6'

async function requestCameraPermission() {
  if (!process.client) return
  try {
    const stream = await navigator.mediaDevices.getUserMedia({ video: true })
    stream.getTracks().forEach((track) => track.stop())
    cameraGranted.value = true
  } catch (error) {
    cameraGranted.value = false
  }
}

async function requestGeoPermission() {
  if (!process.client) return
  try {
    const position = await new Promise<GeolocationPosition>((resolve, reject) => {
      navigator.geolocation.getCurrentPosition(resolve, reject, {
        enableHighAccuracy: true,
        timeout: 10000,
      })
    })
    coords.value = {
      lat: position.coords.latitude,
      lng: position.coords.longitude,
    }
    geoGranted.value = true
  } catch (error) {
    geoGranted.value = false
  }
}

function goToAction() {
  if (cameraGranted.value && geoGranted.value) {
    step.value = steps.action
  }
}

async function startQrStream() {
  if (!process.client) return
  stopQrStream()
  qrStream = await navigator.mediaDevices.getUserMedia({
    video: { facingMode: { ideal: 'user' } },
  })
  if (videoQr.value) {
    videoQr.value.srcObject = qrStream
    await videoQr.value.play()
    await startQrDetection()
  }
}

function stopQrStream() {
  qrStream?.getTracks().forEach((track) => track.stop())
  qrStream = null
  stopQrDetection()
}

async function startSelfieStream() {
  if (!process.client) return
  stopSelfieStream()
  selfieStream = await navigator.mediaDevices.getUserMedia({
    video: { facingMode: { ideal: 'environment' } },
  })
  if (videoSelfie.value) {
    videoSelfie.value.srcObject = selfieStream
    await videoSelfie.value.play()
  }
}

function stopSelfieStream() {
  selfieStream?.getTracks().forEach((track) => track.stop())
  selfieStream = null
}

function beginScan() {
  qrPayload.value = ''
  qrError.value = ''
  collaborator.value = null
  step.value = steps.scan
  startQrStream()
}

function backToAction() {
  stopQrStream()
  step.value = steps.action
}

function rescan() {
  step.value = steps.scan
  startQrStream()
}

async function startQrDetection() {
  if (!process.client || !videoQr.value) return
  const detectorCtor = (window as any).BarcodeDetector
  if (!detectorCtor) {
    try {
      const { BrowserQRCodeReader } = await import('@zxing/browser')
      qrDetectorSupported.value = true
      zxingReader = new BrowserQRCodeReader()
      zxingControls = await zxingReader.decodeFromVideoDevice(
        undefined,
        videoQr.value,
        (result: any) => {
          if (result?.text && !isQrSubmitting.value) {
            qrPayload.value = result.text
            confirmQr()
          }
        },
      )
    } catch (error) {
      qrDetectorSupported.value = false
    }
    return
  }
  qrDetectorSupported.value = true
  qrDetector = new detectorCtor({ formats: ['qr_code'] })
  const scan = async () => {
    if (!videoQr.value || isQrSubmitting.value) return
    try {
      const results = await qrDetector.detect(videoQr.value)
      if (results?.length) {
        const code = results[0]?.rawValue
        if (code) {
          qrPayload.value = code
          confirmQr()
          return
        }
      }
    } catch (error) {
      qrDetectorSupported.value = false
      return
    }
    qrScanFrame = requestAnimationFrame(scan)
  }
  qrScanFrame = requestAnimationFrame(scan)
}

function stopQrDetection() {
  if (qrScanFrame) {
    cancelAnimationFrame(qrScanFrame)
    qrScanFrame = null
  }
  qrDetector = null
  if (zxingControls) {
    zxingControls.stop()
    zxingControls = null
  }
  if (zxingReader?.reset) {
    zxingReader.reset()
  }
  zxingReader = null
}

async function confirmQr() {
  qrError.value = ''
  const code = qrPayload.value.trim()
  if (!code) {
    qrError.value = 'Ingresa el codigo QR.'
    return
  }
  if (isQrSubmitting.value) return
  isQrSubmitting.value = true
  try {
    const token = typeof route.query.token === 'string' ? route.query.token : ''
    if (!token) {
      qrError.value = 'Falta el token en la URL.'
      isQrSubmitting.value = false
      return
    }
    const params = new URLSearchParams({ qr_code: code })
    const response = await fetch(
      `https://kvx77qq671.execute-api.us-west-2.amazonaws.com/dev/api/employees/qr?${params.toString()}`,
      {
        method: 'GET',
        headers: {
          Authorization: `Bearer ${token}`,
        },
      },
    )
    if (!response.ok) {
      qrError.value = 'No se encontro el colaborador.'
      isQrSubmitting.value = false
      return
    }
    const payload = (await response.json()) as {
      message?: string
      data?: {
        client_id?: string
        employee_id?: string
        phone?: string
      }
    }
    const data = payload.data
    if (!data?.employee_id) {
      qrError.value = 'Respuesta invalida del servidor.'
      isQrSubmitting.value = false
      return
    }
    collaborator.value = {
      name: data.employee_id,
      id: data.employee_id,
      department: data.client_id ?? 'Sin cliente',
      role: data.phone ?? 'Sin telefono',
      phone: data.phone ?? '',
    }
    stopQrStream()
    step.value = steps.preview
    isQrSubmitting.value = false
  } catch (error) {
    qrError.value = 'Error al consultar el colaborador.'
    isQrSubmitting.value = false
  }
}

function continueToCapture() {
  step.value = steps.capture
  startSelfieStream()
}

function backToPreview() {
  stopSelfieStream()
  step.value = steps.preview
}

function startCountdown() {
  if (isCountingDown.value) return
  isCountingDown.value = true
  countdown.value = 3
  const timer = window.setInterval(() => {
    countdown.value -= 1
    if (countdown.value <= 0) {
      window.clearInterval(timer)
      captureSelfie()
    }
  }, 1000)
}

function captureSelfie() {
  if (!videoSelfie.value) return
  const canvas = document.createElement('canvas')
  canvas.width = videoSelfie.value.videoWidth
  canvas.height = videoSelfie.value.videoHeight
  const ctx = canvas.getContext('2d')
  if (!ctx) return
  ctx.drawImage(videoSelfie.value, 0, 0, canvas.width, canvas.height)
  selfieDataUrl.value = canvas.toDataURL('image/jpeg', 0.9)
  flash.value = true
  setTimeout(() => (flash.value = false), 150)
  stopSelfieStream()
  step.value = steps.processing
  isCountingDown.value = false
  submitRegistration()
}

function restart() {
  action.value = null
  collaborator.value = null
  selfieDataUrl.value = ''
  submitError.value = ''
  step.value = steps.action
}

function dataUrlToBlob(dataUrl: string) {
  const [meta, content] = dataUrl.split(',')
  const mimeMatch = meta.match(/data:(.*);base64/)
  const mime = mimeMatch ? mimeMatch[1] : 'image/jpeg'
  const binary = atob(content)
  const bytes = new Uint8Array(binary.length)
  for (let i = 0; i < binary.length; i += 1) {
    bytes[i] = binary.charCodeAt(i)
  }
  return new Blob([bytes], { type: mime })
}

async function submitRegistration() {
  submitError.value = ''
  if (!collaborator.value?.phone) {
    submitError.value = 'Falta el telefono del colaborador.'
    step.value = steps.preview
    return
  }
  if (!coords.value) {
    submitError.value = 'No se pudo obtener la ubicacion.'
    step.value = steps.permissions
    return
  }
  const imageBlob = dataUrlToBlob(selfieDataUrl.value)
  const payload = new FormData()
  payload.append('phone', collaborator.value.phone)
  payload.append('longitude', String(coords.value.lng))
  payload.append('latitude', String(coords.value.lat))
  payload.append('action', action.value === 'salida' ? 'checkout' : 'checkin')
  payload.append('image', imageBlob, 'evidence.jpg')
  try {
    const response = await fetch(
      'https://l921625znj.execute-api.us-west-2.amazonaws.com/dev/api/ft/dynamo/checkin-location_with_action-evidence',
      {
        method: 'POST',
        body: payload,
      },
    )
    if (!response.ok) {
      try {
        const errorPayload = (await response.json()) as { detail?: string }
        submitError.value = errorPayload.detail ?? 'No se pudo registrar. Intenta de nuevo.'
      } catch (error) {
        submitError.value = 'No se pudo registrar. Intenta de nuevo.'
      }
      step.value = steps.preview
      return
    }
    step.value = steps.success
  } catch (error) {
    submitError.value = 'Error de red al registrar.'
    step.value = steps.preview
  }
}
</script>
