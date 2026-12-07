<template>
  <v-container fluid class="py-6 photo-print-page">
    <div class="d-flex align-center justify-space-between flex-wrap ga-3 mb-5">
      <div>
        <h1 class="text-h4 font-weight-bold">Print Activity Photos</h1>
        <div class="text-body-2 text-medium-emphasis mt-2">
          Choose up to 10 photos from one child's activity posts.
        </div>
      </div>
      <v-btn variant="outlined" prepend-icon="mdi-arrow-left" to="/activity">Back to Activity</v-btn>
    </div>

    <v-card rounded="lg">
      <v-card-text>
        <v-row align="center">
          <v-col cols="12" sm="12" md="4">
            <v-autocomplete
              v-model="childId"
              :items="children"
              item-title="name"
              item-value="id"
              label="Child"
              placeholder="Choose a child"
              variant="outlined"
              density="comfortable"
              clearable
              :loading="childrenLoading"
              hide-details
            />
          </v-col>
          <v-col cols="12" sm="6" md="4">
            <v-text-field v-model="dateFrom" label="From date" type="date" variant="outlined" density="comfortable" hide-details />
          </v-col>
          <v-col cols="12" sm="6" md="4">
            <v-text-field v-model="dateTo" label="To date" type="date" variant="outlined" density="comfortable" hide-details />
          </v-col>
        </v-row>

        <div class="d-flex align-center justify-space-between flex-wrap ga-3 mt-5 mb-3">
          <div class="text-body-2 text-medium-emphasis">
            <template v-if="childId">
              Select photos from different posts. The printed pages contain photos only.
            </template>
            <template v-else>Choose a child to see their activity photos.</template>
          </div>
          <div class="d-flex align-center flex-wrap ga-2">
            <v-chip color="success" variant="tonal">{{ selectedPhotos.size }} / 10 selected</v-chip>
            <v-btn variant="text" :disabled="!childId || photosLoading" @click="resetFilters">Reset filters</v-btn>
            <v-btn color="primary" :disabled="!childId || photosLoading" :loading="photosLoading" @click="applyFilters">
              Apply
            </v-btn>
          </div>
        </div>

        <v-alert v-if="pageError" type="error" variant="tonal" class="mb-4">{{ pageError }}</v-alert>

        <v-card v-if="selectedPhotos.size" variant="tonal" color="primary" class="mb-5">
          <v-card-text class="d-flex align-center flex-wrap ga-2">
            <strong class="mr-2">Selected photos</strong>
            <v-chip
              v-for="photo in selectedPhotoList"
              :key="photo.id"
              closable
              size="small"
              @click:close="removeSelectedPhoto(photo.id)"
            >
              {{ selectedPhotoLabel(photo) }}
            </v-chip>
            <v-spacer />
            <v-btn size="small" variant="text" @click="selectedPhotos.clear()">Clear selection</v-btn>
          </v-card-text>
        </v-card>

        <div v-if="photosLoading && !photos.length" class="d-flex justify-center py-10">
          <v-progress-circular indeterminate color="primary" />
        </div>

        <template v-else-if="childId && groupedPhotos.length">
          <section v-for="group in groupedPhotos" :key="group.activityId" class="activity-photo-group mb-5">
            <div class="text-subtitle-1 font-weight-bold mb-3">
              {{ formatDate(group.activity.date) }}
              <span v-if="groupContext(group.activity)" class="text-medium-emphasis font-weight-regular">
                · {{ groupContext(group.activity) }}
              </span>
            </div>

            <v-row>
              <v-col v-for="photo in group.photos" :key="photo.id" cols="12" sm="6" md="4" lg="3">
                <v-card
                  class="photo-choice"
                  :class="{ 'photo-choice-selected': selectedPhotos.has(photo.id) }"
                  variant="outlined"
                  @click="togglePhoto(photo, !selectedPhotos.has(photo.id))"
                >
                  <div class="photo-choice-toggle" @click.stop>
                    <v-checkbox-btn
                      :model-value="selectedPhotos.has(photo.id)"
                      :aria-label="selectedPhotos.has(photo.id) ? 'Remove photo from selection' : 'Select photo'"
                      @update:model-value="(checked) => togglePhoto(photo, checked)"
                    />
                  </div>
                  <v-img :src="storageUrl(photo.file_path)" :aspect-ratio="3 / 4" class="photo-thumbnail" />
                </v-card>
              </v-col>
            </v-row>
          </section>

          <div v-if="lastPage > 1" class="d-flex align-center justify-center mt-5">
            <v-pagination v-model="page" :length="lastPage" :disabled="photosLoading" @update:model-value="fetchPhotos" />
          </div>
        </template>

        <v-alert v-else-if="childId && !photosLoading" type="info" variant="tonal" class="mt-5">
          No activity photos found for this child and date range.
        </v-alert>
      </v-card-text>

      <v-divider />
      <v-card-actions class="pa-4 flex-wrap ga-2">
        <v-spacer />
        <v-btn
          variant="outlined"
          prepend-icon="mdi-eye"
          :disabled="!selectedPhotos.size || pdfLoading"
          :loading="pdfLoading && pdfAction === 'preview'"
          @click="previewPdf"
        >
          Preview PDF
        </v-btn>
        <v-btn
          color="primary"
          prepend-icon="mdi-download"
          :disabled="!selectedPhotos.size || pdfLoading"
          :loading="pdfLoading && pdfAction === 'download'"
          @click="downloadPdf"
        >
          Download PDF
        </v-btn>
      </v-card-actions>
    </v-card>

    <v-dialog v-model="previewDialog" max-width="1100" fullscreen>
      <v-card class="pdf-preview-card">
        <v-card-title class="d-flex align-center justify-space-between">
          <span>Photo Print Preview</span>
          <v-btn icon="mdi-close" variant="text" aria-label="Close PDF preview" @click="closePreview" />
        </v-card-title>
        <v-divider />
        <iframe v-if="pdfPreviewUrl" :src="pdfPreviewUrl" title="Activity photo print preview" class="pdf-preview-frame" />
      </v-card>
    </v-dialog>

    <v-snackbar v-model="snackbar" location="top right" :color="snackbarColor" timeout="4000">
      {{ snackbarText }}
    </v-snackbar>
  </v-container>
</template>

<script setup>
import { computed, onBeforeUnmount, onMounted, reactive, ref, watch } from 'vue'
import api from '@/services/api'

const children = ref([])
const childId = ref(null)
const childrenLoading = ref(false)

const photos = ref([])
const photosLoading = ref(false)
const pageError = ref('')
const page = ref(1)
const lastPage = ref(1)
const dateFrom = ref('')
const dateTo = ref('')
const selectedPhotos = reactive(new Map())

const pdfLoading = ref(false)
const pdfAction = ref('')
const pdfPreviewUrl = ref('')
const previewDialog = ref(false)

const snackbar = ref(false)
const snackbarText = ref('')
const snackbarColor = ref('success')

const selectedPhotoList = computed(() => Array.from(selectedPhotos.values()))

const groupedPhotos = computed(() => {
  const groups = new Map()

  for (const photo of photos.value) {
    const activityId = photo.activity?.id ?? photo.activity_id

    if (!groups.has(activityId)) {
      groups.set(activityId, {
        activityId,
        activity: photo.activity ?? {},
        photos: [],
      })
    }

    groups.get(activityId).photos.push(photo)
  }

  return Array.from(groups.values())
})

watch(childId, async (newChildId, oldChildId) => {
  page.value = 1
  photos.value = []
  pageError.value = ''

  if (oldChildId && oldChildId !== newChildId) {
    selectedPhotos.clear()
  }

  if (newChildId) {
    await fetchPhotos()
  }
})

watch(previewDialog, (isOpen) => {
  if (!isOpen && pdfPreviewUrl.value) {
    const previousUrl = pdfPreviewUrl.value
    pdfPreviewUrl.value = ''
    window.setTimeout(() => URL.revokeObjectURL(previousUrl), 1000)
  }
})

function notify(message, color = 'success') {
  snackbarText.value = message
  snackbarColor.value = color
  snackbar.value = true
}

function storageUrl(path) {
  if (!path) return ''

  const baseUrl = (import.meta.env.VITE_STORAGE_URL ?? '').replace(/\/$/, '')
  return `${baseUrl}/${String(path).replace(/^\/+/, '')}`
}

function formatDate(value) {
  if (!value) return 'Date not available'

  const date = new Date(`${value}T00:00:00`)
  if (Number.isNaN(date.getTime())) return value

  return new Intl.DateTimeFormat('en-GB', {
    day: '2-digit',
    month: 'long',
    year: 'numeric',
  }).format(date)
}

function groupContext(activity) {
  return [activity.program_category, activity.content_type].filter(Boolean).join(' · ')
}

function selectedPhotoLabel(photo) {
  return `${formatDate(photo.activity?.date)} · Photo ${photo.sort_order ?? ''}`.trim()
}

function togglePhoto(photo, checked) {
  if (checked) {
    if (selectedPhotos.has(photo.id)) return

    if (selectedPhotos.size >= 10) {
      notify('You can select up to 10 photos per PDF.', 'error')
      return
    }

    selectedPhotos.set(photo.id, photo)
    return
  }

  selectedPhotos.delete(photo.id)
}

function removeSelectedPhoto(photoId) {
  selectedPhotos.delete(photoId)
}

async function fetchChildren() {
  childrenLoading.value = true

  try {
    const response = await api.get('/activity-photo-print/children')
    children.value = response.data.data ?? []
  } catch (error) {
    console.error(error)
    notify(error.response?.data?.message ?? 'Failed to load children.', 'error')
  } finally {
    childrenLoading.value = false
  }
}

async function fetchPhotos(targetPage = page.value) {
  if (!childId.value) return

  photosLoading.value = true
  pageError.value = ''
  page.value = targetPage

  try {
    const response = await api.get('/activity-photo-print/photos', {
      params: {
        child_id: childId.value,
        date_from: dateFrom.value || undefined,
        date_to: dateTo.value || undefined,
        page: targetPage,
        per_page: 20,
      },
    })

    photos.value = response.data.data ?? []
    lastPage.value = response.data.last_page ?? 1
  } catch (error) {
    console.error(error)
    pageError.value = error.response?.data?.message ?? 'Failed to load activity photos.'
    photos.value = []
  } finally {
    photosLoading.value = false
  }
}

function applyFilters() {
  if (dateFrom.value && dateTo.value && dateFrom.value > dateTo.value) {
    notify('The start date must be before or equal to the end date.', 'error')
    return
  }

  page.value = 1
  fetchPhotos(1)
}

function resetFilters() {
  dateFrom.value = ''
  dateTo.value = ''
  page.value = 1
  fetchPhotos(1)
}

async function requestPdfBlob() {
  const response = await api.post(
    '/activity-photo-print/pdf',
    {
      child_id: childId.value,
      photo_ids: selectedPhotoList.value.map((photo) => photo.id),
    },
    { responseType: 'blob' },
  )

  return response.data
}

async function getErrorMessage(error) {
  const responseData = error.response?.data

  if (responseData instanceof Blob) {
    try {
      const parsed = JSON.parse(await responseData.text())
      return parsed.message ?? Object.values(parsed.errors ?? {}).flat()[0] ?? 'Failed to create the photo PDF.'
    } catch {
      return 'Failed to create the photo PDF.'
    }
  }

  return responseData?.message ?? 'Failed to create the photo PDF.'
}

async function previewPdf() {
  pdfLoading.value = true
  pdfAction.value = 'preview'

  try {
    const blob = await requestPdfBlob()
    pdfPreviewUrl.value = URL.createObjectURL(new Blob([blob], { type: 'application/pdf' }))
    previewDialog.value = true
  } catch (error) {
    console.error(error)
    notify(await getErrorMessage(error), 'error')
  } finally {
    pdfLoading.value = false
    pdfAction.value = ''
  }
}

async function downloadPdf() {
  pdfLoading.value = true
  pdfAction.value = 'download'

  try {
    const blob = await requestPdfBlob()
    const url = URL.createObjectURL(new Blob([blob], { type: 'application/pdf' }))
    const link = document.createElement('a')
    link.href = url
    link.download = 'activity-photos.pdf'
    document.body.appendChild(link)
    link.click()
    link.remove()
    window.setTimeout(() => URL.revokeObjectURL(url), 1000)
  } catch (error) {
    console.error(error)
    notify(await getErrorMessage(error), 'error')
  } finally {
    pdfLoading.value = false
    pdfAction.value = ''
  }
}

function closePreview() {
  previewDialog.value = false
}

onMounted(fetchChildren)

onBeforeUnmount(() => {
  if (pdfPreviewUrl.value) URL.revokeObjectURL(pdfPreviewUrl.value)
})
</script>

<style scoped>
.photo-print-page {
  max-width: 1500px;
}

.activity-photo-group {
  border-top: 1px solid #e5e7eb;
  padding-top: 18px;
}

.photo-choice {
  position: relative;
  overflow: hidden;
  cursor: pointer;
  transition: border-color 0.15s ease, box-shadow 0.15s ease;
}

.photo-choice-selected {
  border: 2px solid rgb(var(--v-theme-primary));
  box-shadow: 0 0 0 2px rgba(var(--v-theme-primary), 0.12);
}

.photo-choice-toggle {
  position: absolute;
  top: 6px;
  left: 6px;
  z-index: 2;
  border-radius: 50%;
  background: rgba(255, 255, 255, 0.92);
}

.photo-thumbnail {
  background: #f4f4f4;
}

.pdf-preview-card {
  display: flex;
  flex-direction: column;
  height: 100%;
}

.pdf-preview-frame {
  width: 100%;
  flex: 1;
  border: 0;
  background: #f2f2f2;
}
</style>
