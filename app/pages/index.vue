<template>
  <main class="min-h-screen bg-[radial-gradient(circle_at_top,_#dff2f8,_#f8fbfd_60%)] px-5 py-10">
    <section class="mx-auto flex w-full max-w-md flex-col gap-6">
      <StepHeader :title="currentTitle" :subtitle="currentSubtitle" />

      <div class="space-y-4 rounded-3xl border border-slate-200 bg-white/80 p-5 shadow-xl shadow-slate-200/40 backdrop-blur">
        <PermissionsStep
          v-if="step === steps.permissions"
          :camera-granted="cameraGranted"
          :geo-granted="geoGranted"
          :message="permissionMessage"
          @request-camera="requestCameraPermission"
          @request-geo="requestGeoPermission"
          @continue="goToAction"
        />

        <ActionStep
          v-else-if="step === steps.action"
          :action="action"
          :disabled="!canProceed"
          :permission-message="permissionMessage"
          @select-action="action = $event"
          @continue="beginScan"
        />

        <ScanStep
          v-else-if="step === steps.scan"
          :set-video-ref="setQrVideoRef"
          :qr-error="qrError"
          :qr-detector-supported="qrDetectorSupported"
          :is-loading="isQrSubmitting"
          :manual-value="manualPhone"
          @manual-change="manualPhone = $event"
          @manual-submit="confirmPhoneManual"
          @back="backToAction"
        />

        <PreviewStep
          v-else-if="step === steps.preview"
          :collaborator="collaborator"
          :action="action"
          :submit-error="submitError"
          @rescan="rescan"
          @continue="continueToCapture"
        />

        <CaptureStep
          v-else-if="step === steps.capture"
          :set-video-ref="setEvidenceVideoRef"
          :flash="flash"
          @capture="captureSelfie"
          @back="backToPreview"
        />

        <ProcessingStep v-else-if="step === steps.processing" />

        <SuccessStep
          v-else-if="step === steps.success"
          :selfie-data-url="selfieDataUrl"
          @restart="restart"
        />
      </div>

      <p class="text-center text-xs text-slate-500"></p>
    </section>
  </main>
</template>

<script setup lang="ts">
import { computed, onMounted, ref } from 'vue'
import { useRoute } from 'vue-router'
import ActionStep from '~/components/steps/ActionStep.vue'
import CaptureStep from '~/components/steps/CaptureStep.vue'
import PermissionsStep from '~/components/steps/PermissionsStep.vue'
import PreviewStep from '~/components/steps/PreviewStep.vue'
import ProcessingStep from '~/components/steps/ProcessingStep.vue'
import ScanStep from '~/components/steps/ScanStep.vue'
import StepHeader from '~/components/StepHeader.vue'
import SuccessStep from '~/components/steps/SuccessStep.vue'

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
  phone?: string
}

const step = ref<Step>(steps.permissions)
const cameraGranted = ref(false)
const geoGranted = ref(false)
const cameraError = ref('')
const geoError = ref('')
const coords = ref<{ lat: number; lng: number } | null>(null)
const action = ref<'entrada' | 'salida' | null>(null)
const qrPayload = ref('')
const manualPhone = ref('')
const qrError = ref('')
const collaborator = ref<Collaborator | null>(null)
const selfieDataUrl = ref('')
const submitError = ref('')
const qrDetectorSupported = ref(false)
const isQrSubmitting = ref(false)
const tokenError = ref('')
const isTokenValidating = ref(false)
const token = ref('')
const route = useRoute()
const apiBaseUrl = 'https://kvx77qq671.execute-api.us-west-2.amazonaws.com/dev'

const qrVideoRef = ref<HTMLVideoElement | null>(null)
const evidenceVideoRef = ref<HTMLVideoElement | null>(null)
const setQrVideoRef = (el: HTMLVideoElement | null) => {
  qrVideoRef.value = el
}
const setEvidenceVideoRef = (el: HTMLVideoElement | null) => {
  evidenceVideoRef.value = el
}
let qrStream: MediaStream | null = null
let selfieStream: MediaStream | null = null
let qrScanFrame: number | null = null
let qrDetector: any = null
let zxingReader: any = null
let zxingControls: { stop: () => void } | null = null
const flash = ref(false)

const canProceed = computed(() => cameraGranted.value && geoGranted.value && !tokenError.value)

const permissionMessage = computed(() => {
  if (tokenError.value) return tokenError.value
  if (cameraError.value && geoError.value) return 'Permisos de cámara y ubicación denegados.'
  if (cameraError.value) return cameraError.value
  if (geoError.value) return geoError.value
  if (!cameraGranted.value || !geoGranted.value) {
    return 'Necesitas habilitar cámara y ubicación para continuar.'
  }
  return ''
})

const currentTitle = computed(() => {
  switch (step.value) {
    case steps.permissions:
      return 'Conceder permisos'
    case steps.action:
      return 'Seleccionar acción'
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
      return 'Para continuar necesitas habilitar la cámara y el GPS.'
    case steps.action:
      return 'Selecciona la acción antes de escanear.'
    case steps.scan:
      return 'Alinea el QR dentro del marco.'
    case steps.preview:
      return 'Verifica la información del colaborador.'
    case steps.capture:
      return 'Alinea el rostro y presiona iniciar.'
    case steps.processing:
      return 'Validando y registrando datos.'
    case steps.success:
      return 'Registro guardado con éxito.'
    default:
      return ''
  }
})

onMounted(() => {
  if (typeof route.query.token === 'string') {
    token.value = route.query.token
  }
  if (!token.value) {
    tokenError.value = 'Enlace expirado o inválido.'
  }
  validateToken()
  requestCameraPermission()
  requestGeoPermission()
})

async function requestCameraPermission() {
  if (!import.meta.client) return
  try {
    const stream = await navigator.mediaDevices.getUserMedia({ video: true })
    stream.getTracks().forEach((track) => track.stop())
    cameraGranted.value = true
    cameraError.value = ''
  } catch (error) {
    cameraGranted.value = false
    cameraError.value = 'Permiso de cámara denegado.'
  }
}

async function requestGeoPermission() {
  if (!import.meta.client) return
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
    geoError.value = ''
  } catch (error) {
    geoGranted.value = false
    geoError.value = 'Permiso de ubicación denegado.'
  }
}

async function startQrStream() {
  if (!import.meta.client) return
  stopQrStream()
  try {
    qrStream = await navigator.mediaDevices.getUserMedia({
      video: { facingMode: { ideal: 'environment' } },
    })
  } catch (error) {
    qrError.value = 'No se pudo acceder a la cámara.'
    return
  }
  if (qrVideoRef.value) {
    qrVideoRef.value.srcObject = qrStream
    await qrVideoRef.value.play()
    await startQrDetection()
  }
}

function stopQrStream() {
  qrStream?.getTracks().forEach((track) => track.stop())
  qrStream = null
  stopQrDetection()
}

async function startSelfieStream() {
  if (!import.meta.client) return
  stopSelfieStream()
  try {
    selfieStream = await navigator.mediaDevices.getUserMedia({
      video: { facingMode: { ideal: 'environment' } },
    })
  } catch (error) {
    submitError.value = 'No se pudo acceder a la cámara.'
    step.value = steps.preview
    return
  }
  if (evidenceVideoRef.value) {
    evidenceVideoRef.value.srcObject = selfieStream
    await evidenceVideoRef.value.play()
  }
}

function stopSelfieStream() {
  selfieStream?.getTracks().forEach((track) => track.stop())
  selfieStream = null
}

function beginScan() {
  if (!canProceed.value) return
  qrPayload.value = ''
  manualPhone.value = ''
  qrError.value = ''
  collaborator.value = null
  step.value = steps.scan
  startQrStream()
}

function backToAction() {
  stopQrStream()
  step.value = steps.action
}

function goToAction() {
  if (canProceed.value) {
    step.value = steps.action
  }
}

function rescan() {
  step.value = steps.scan
  startQrStream()
}

async function startQrDetection() {
  if (!import.meta.client || !qrVideoRef.value) return
  const detectorCtor = (window as any).BarcodeDetector
  if (!detectorCtor) {
    try {
      const { BrowserQRCodeReader } = await import('@zxing/browser')
      qrDetectorSupported.value = true
      zxingReader = new BrowserQRCodeReader()
      zxingControls = await zxingReader.decodeFromVideoDevice(
        undefined,
        qrVideoRef.value,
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
    if (!qrVideoRef.value || isQrSubmitting.value) return
    try {
      const results = await qrDetector.detect(qrVideoRef.value)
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

async function confirmQr(inputCode?: string) {
  qrError.value = ''
  const code = (inputCode ?? qrPayload.value).trim()
  if (!code) {
    qrError.value = 'Ingresa el código QR.'
    return
  }
  qrPayload.value = code
  if (tokenError.value) {
    qrError.value = tokenError.value
    return
  }
  if (isQrSubmitting.value) return
  isQrSubmitting.value = true
  try {
    const params = new URLSearchParams({ qr_code: code })
    const response = await fetch(`${apiBaseUrl}/api/employees/qr?${params.toString()}`, {
      method: 'GET',
      headers: {
        Authorization: `Bearer ${token.value}`,
      },
    })
    if (response.status === 401 || response.status === 403) {
      tokenError.value = 'Enlace expirado o inválido.'
      qrError.value = tokenError.value
      stopQrStream()
      step.value = steps.action
      isQrSubmitting.value = false
      return
    }
    if (response.status === 404) {
      qrError.value = 'QR no encontrado.'
      isQrSubmitting.value = false
      return
    }
    if (!response.ok) {
      qrError.value = 'No se encontró el colaborador.'
      isQrSubmitting.value = false
      return
    }
    const payload = (await response.json()) as {
      message?: string
      data?: {
        client_id?: string
        employee_id?: string
        name?: string
        phone?: string
      }
    }
    const data = payload.data
    if (!data?.employee_id) {
      qrError.value = 'Respuesta inválida del servidor.'
      isQrSubmitting.value = false
      return
    }
    collaborator.value = {
      name: data.name ?? data.employee_id,
      id: data.employee_id,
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

async function validateToken() {
  if (!token.value) return
  if (isTokenValidating.value) return
  isTokenValidating.value = true
  try {
    const params = new URLSearchParams({ qr_code: 'token_check' })
    const response = await fetch(`${apiBaseUrl}/api/employees/qr?${params.toString()}`, {
      method: 'GET',
      headers: {
        Authorization: `Bearer ${token.value}`,
      },
    })
    if (response.status === 401 || response.status === 403) {
      tokenError.value = 'Enlace expirado o inválido.'
    }
  } catch (error) {
    // no-op: fall back to validation on real request
  } finally {
    isTokenValidating.value = false
  }
}

function confirmPhoneManual(inputPhone: string) {
  const phone = inputPhone.trim()
  if (!phone) {
    qrError.value = 'Ingresa el teléfono para continuar.'
    return
  }
  qrError.value = ''
  stopQrStream()
  collaborator.value = {
    name: 'Sin nombre',
    id: 'Sin ID',
    phone,
  }
  step.value = steps.preview
}

function continueToCapture() {
  step.value = steps.capture
  startSelfieStream()
}

function backToPreview() {
  stopSelfieStream()
  step.value = steps.preview
}

function captureSelfie() {
  if (!evidenceVideoRef.value) return
  const canvas = document.createElement('canvas')
  canvas.width = evidenceVideoRef.value.videoWidth
  canvas.height = evidenceVideoRef.value.videoHeight
  const ctx = canvas.getContext('2d')
  if (!ctx) return
  ctx.drawImage(evidenceVideoRef.value, 0, 0, canvas.width, canvas.height)
  selfieDataUrl.value = canvas.toDataURL('image/jpeg', 0.9)
  flash.value = true
  setTimeout(() => (flash.value = false), 150)
  stopSelfieStream()
  step.value = steps.processing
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
  const commaIndex = dataUrl.indexOf(',')
  if (commaIndex === -1) {
    return new Blob([], { type: 'image/jpeg' })
  }
  const meta = dataUrl.slice(0, commaIndex)
  const content = dataUrl.slice(commaIndex + 1)
  const mimeMatch = meta.match(/data:(.*);base64/)
  const mime = mimeMatch?.[1] ?? 'image/jpeg'
  const binary = atob(content)
  const bytes = new Uint8Array(binary.length)
  for (let i = 0; i < binary.length; i += 1) {
    bytes[i] = binary.charCodeAt(i)
  }
  return new Blob([bytes], { type: mime })
}

const submitErrorMap: Record<string, string> = {
  'La imagen está vacía.': 'No se detectó la foto. Intenta de nuevo.',
  'La evidencia debe ser una imagen.': 'La evidencia debe ser una imagen válida.',
  'Acción inválida: usa entrada/checkin o salida/checkout':
    'Acción inválida. Selecciona Entrada o Salida e intenta de nuevo.',
  'No tienes un turno válido para registrarte hoy.':
    'No tienes un turno válido para registrarte hoy.',
  'Colaborador no activo. No puede registrar check-in.':
    'Colaborador no activo. No puede registrar check-in.',
  'Invalid location': 'Ubicación inválida. Activa el GPS e intenta de nuevo, verificando que estes dentro del área permitida.',
  'Error en el registro de coordenadas, favor de contactar a soporte':
    'No pudimos validar la ubicación. Contacta a soporte.',
  'Colaborador activo pero hizo check-in hace menos de 2 minutos':
    'Check-in ya registrado recientemente. Espera 2 minutos e intenta de nuevo.',
  'Colaborador activo pero hizo check-out hace menos de 2 minutos':
    'Check-out ya registrado recientemente. Espera 2 minutos e intenta de nuevo.',
}

function getFriendlySubmitError(detail?: string) {
  if (!detail) return 'No se pudo registrar. Intenta de nuevo.'
  const normalized = detail.trim()
  return submitErrorMap[normalized] ?? 'No se pudo registrar. Intenta de nuevo.'
}

async function submitRegistration() {
  submitError.value = ''
  if (!collaborator.value?.phone) {
    submitError.value = 'Falta el teléfono del colaborador.'
    step.value = steps.preview
    return
  }
  if (!coords.value) {
    submitError.value = 'No se pudo obtener la ubicación.'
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
        submitError.value = getFriendlySubmitError(errorPayload.detail)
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
