<script setup>
import { ref, computed } from 'vue'
import { useRoute, useRouter } from 'vue-router'
import { useAuthStore } from '~/stores/auth'

const route = useRoute()
const router = useRouter()
const config = useRuntimeConfig()
const authStore = useAuthStore()

const assignmentId = route.query.id 
const evidenceDialog = ref(false)
const currentIndicator = ref(null)
const currentFile = ref(null)

// เริ่มต้นแบบปิดทุก Panel
const openPanels = ref([]) 

const { data: apiResponse, pending, refresh } = await useFetch(
    `${config.public.apiBase}/api/evaluator/assessments/${assignmentId}`, 
    { headers: { Authorization: `Bearer ${authStore.token}` } }
)

const assignmentInfo = computed(() => apiResponse.value?.assignment_info || {})
const evaluationForm = computed(() => apiResponse.value?.form_data || [])

const progress = computed(() => {
    if (!evaluationForm.value.length) return 0
    let total = 0, filled = 0
    evaluationForm.value.forEach(t => t.indicators.forEach(i => {
        total++
        if ((i.type === 'score_1_4' && i.score) || (i.type === 'yes_no' && i.yes_no_val !== null)) filled++
    }))
    return total === 0 ? 0 : Math.round((filled / total) * 100)
})

const openEvidence = (indicator) => {
  currentIndicator.value = indicator
  currentFile.value = null
  evidenceDialog.value = true
}

const submitEvaluation = async () => {
    try {
        const results = []
        evaluationForm.value.forEach(topic => {
            topic.indicators.forEach(item => {
                if (item.score || item.yes_no_val !== null || item.note) {
                    results.push({
                        indicator_id: item.id,
                        score: item.score,
                        value_yes_no: item.yes_no_val,
                        notes: item.note
                    })
                }
            })
        })

        const payload = {
            assignment_id: assignmentId,
            results: results,
            status: progress.value === 100 ? 'completed' : 'in_progress'
        }

        await $fetch(`${config.public.apiBase}/api/evaluator/submit`, {
            method: 'POST',
            headers: { Authorization: `Bearer ${authStore.token}` },
            body: payload
        })

        alert('บันทึกข้อมูลเรียบร้อย!')
        router.push('/assess-hybrid') 
    } catch (err) {
        console.error(err)
        alert('เกิดข้อผิดพลาด: ' + (err.data?.message || err.message))
    }
}
</script>

<template>
    <div v-if="pending" class="d-flex flex-column justify-center align-center h-screen bg-grey-lighten-5">
        <v-progress-circular indeterminate color="grey-darken-4" size="64" width="2"></v-progress-circular>
        <div class="mt-4 text-overline text-grey">Loading Assessment Form</div>
    </div>

    <v-container v-else class="pa-4 pa-md-8 bg-grey-lighten-5" fluid style="min-height: 100vh;">
        
        <v-card border flat class="mb-6 mb-md-8 rounded-xl overflow-hidden bg-white shadow-sm">
            <v-card-text class="pa-4 pa-md-6">
                <v-row align="center">
                    <v-col cols="12" md="6" class="d-flex align-center">
                        <v-avatar color="grey-darken-4" size="56" size-md="70" class="mr-4 mr-md-6 elevation-2">
                            <span class="text-h5 text-md-h4 font-weight-bold text-white">
                                {{ assignmentInfo.evaluatee?.charAt(0) }}
                            </span>
                        </v-avatar>
                        <div class="text-truncate">
                            <div class="text-overline text-blue-grey-lighten-2 mb-n1" style="letter-spacing: 2px !important;">Evaluatee</div>
                            <div class="text-h6 text-md-h5 font-weight-black text-grey-darken-4 text-truncate">{{ assignmentInfo.evaluatee }}</div>
                            <div class="text-caption text-md-body-2 text-grey text-truncate">
                                {{ assignmentInfo.position }} <span class="mx-1 text-grey-lighten-2">|</span> {{ assignmentInfo.department }}
                            </div>
                        </div>
                    </v-col>
                    
                    <v-col cols="12" md="6">
                        <div class="d-flex flex-column align-md-end mt-2 mt-md-0">
                            <div class="text-overline text-blue-grey-lighten-2 mb-1">Overall Progress</div>
                            <div class="d-flex align-center w-100 justify-md-end ga-3 ga-md-4">
                                <v-progress-linear 
                                    :model-value="progress" 
                                    color="grey-darken-4" 
                                    height="8" 
                                    rounded 
                                    class="flex-grow-1"
                                    style="max-width: 300px;"
                                ></v-progress-linear>
                                <span class="text-h6 text-md-h5 font-weight-black text-grey-darken-4">{{ progress }}%</span>
                            </div>
                        </div>
                    </v-col>
                </v-row>
            </v-card-text>
        </v-card>

        <v-expansion-panels v-model="openPanels" multiple variant="accordion" class="custom-panels">
            <v-expansion-panel 
                v-for="topic in evaluationForm" 
                :key="topic.id" 
                border 
                flat 
                class="mb-3 rounded-xl overflow-hidden shadow-sm"
            >
                <v-expansion-panel-title class="py-4 py-md-5 bg-white">
                    <div class="d-flex align-center text-truncate">
                        <v-chip size="x-small" variant="flat" color="grey-lighten-4" class="font-weight-black text-grey mr-3">{{ topic.code }}</v-chip>
                        <span class="text-subtitle-2 text-md-subtitle-1 font-weight-bold text-grey-darken-3 text-truncate">{{ topic.title }}</span>
                    </div>
                </v-expansion-panel-title>

                <v-expansion-panel-text class="bg-grey-lighten-5 pa-1 pa-md-2" eager>
                    <div v-for="(item, idx) in topic.indicators" :key="item.id" 
                         class="bg-white rounded-lg mb-4 border pa-4 pa-md-6 transition-hover">
                        <v-row>
                            <v-col cols="12" md="7">
                                <div class="d-flex align-start">
                                    <v-chip size="x-small" color="grey-darken-4" label class="mr-3 mt-1 font-weight-black flex-shrink-0">
                                        {{ item.code }}
                                    </v-chip>
                                    <div>
                                        <div class="text-body-2 text-md-body-1 font-weight-bold text-grey-darken-4 mb-1">{{ item.name }}</div>
                                        <div class="text-caption text-md-body-2 text-grey-darken-1 mb-4">{{ item.desc }}</div>

                                        <v-btn 
                                            v-if="item.files?.length > 0" 
                                            variant="outlined" 
                                            color="grey-darken-2" 
                                            size="small"
                                            prepend-icon="mdi-attachment-lock" 
                                            class="rounded-lg text-none"
                                            @click="openEvidence(item)"
                                        >
                                            ตรวจสอบหลักฐาน ({{ item.files.length }})
                                        </v-btn>
                                        <div v-else class="text-caption text-grey-lighten-1 d-flex align-center ga-1">
                                            <v-icon icon="mdi-information-outline" size="14"></v-icon>
                                            ไม่มีการแนบหลักฐาน
                                        </div>
                                    </div>
                                </div>
                            </v-col>

                            <v-col cols="12" md="5">
                                <v-card flat border class="pa-4 pa-md-5 rounded-lg bg-grey-lighten-5">
                                    <div v-if="item.type === 'score_1_4'">
                                        <div class="d-flex justify-space-between align-center mb-4">
                                            <span class="text-caption font-weight-black text-grey-darken-1">QUALITY SCORE</span>
                                            <v-chip size="small" color="grey-darken-4" class="font-weight-black" variant="flat">
                                                {{ item.score || 0 }} / 4
                                            </v-chip>
                                        </div>
                                        <v-slider 
                                            v-model="item.score" :min="1" :max="4" :step="1" 
                                            show-ticks="always" step-size="1"
                                            color="grey-darken-4" hide-details
                                            track-color="grey-lighten-2"
                                            class="px-2"
                                        ></v-slider>
                                    </div>

                                    <div v-else-if="item.type === 'yes_no'">
                                        <span class="text-caption font-weight-black text-grey-darken-1 d-block mb-3">ASSESSMENT RESULT</span>
                                        <v-btn-toggle v-model="item.yes_no_val" density="compact" rounded="lg" mandatory class="w-100 custom-toggle">
                                            <v-btn :value="1" color="grey-darken-4" class="flex-grow-1 border-e" variant="outlined">ผ่าน</v-btn>
                                            <v-btn :value="0" color="grey-darken-4" class="flex-grow-1" variant="outlined">ไม่ผ่าน</v-btn>
                                        </v-btn-toggle>
                                    </div>

                                    <v-divider class="my-4 border-opacity-25"></v-divider>

                                    <v-textarea 
                                        v-model="item.note" 
                                        label="ข้อเสนอแนะเพิ่มเติม (ถ้ามี)" 
                                        variant="plain" 
                                        density="compact"
                                        hide-details 
                                        rows="2"
                                        auto-grow
                                        class="text-body-2 custom-textarea"
                                    ></v-textarea>
                                </v-card>
                            </v-col>
                        </v-row>
                    </div>
                </v-expansion-panel-text>
            </v-expansion-panel>
        </v-expansion-panels>

        <v-dialog v-model="evidenceDialog" fullscreen-on-mobile max-width="1100" transition="dialog-bottom-transition">
             <v-card v-if="currentIndicator" class="rounded-xl-md overflow-hidden shadow-lg d-flex flex-column" style="height: 90vh;">
                <v-toolbar flat density="comfortable" class="bg-white border-b px-2 px-md-4 flex-shrink-0">
                    <v-icon icon="mdi-file-document-multiple-outline" color="grey-darken-4" class="mr-2 mr-md-3"></v-icon>
                    <v-toolbar-title class="text-caption text-md-body-1 font-weight-black">
                        {{ currentIndicator.code }} <span class="text-grey mx-1">/</span> Evidence Viewer
                    </v-toolbar-title>
                    <v-spacer></v-spacer>
                    <v-btn icon="mdi-close" variant="text" size="small" @click="evidenceDialog = false"></v-btn>
                </v-toolbar>

                <div class="d-flex flex-column flex-md-row flex-grow-1 overflow-hidden">
                    <div class="border-e bg-grey-lighten-5 sidebar-files" :style="$vuetify.display.mdAndUp ? 'width: 280px;' : 'height: 120px; width: 100%;'">
                        <div class="pa-3 pa-md-4 text-overline text-grey-darken-1 font-weight-bold">Attachments ({{ currentIndicator.files.length }})</div>
                        <v-list bg-color="transparent" class="px-2 overflow-y-auto" style="max-height: calc(100% - 40px);">
                            <v-list-item 
                                v-for="(file, i) in currentIndicator.files" 
                                :key="i" 
                                :active="currentFile === file"
                                rounded="lg" 
                                class="mb-1"
                                @click="currentFile = file"
                            >
                                <template v-slot:prepend>
                                    <v-icon :icon="file.type === 'pdf' ? 'mdi-file-pdf-box' : 'mdi-image'" 
                                            :color="currentFile === file ? 'grey-darken-4' : 'grey'"></v-icon>
                                </template>
                                <v-list-item-title class="text-caption font-weight-bold">{{ file.name }}</v-list-item-title>
                            </v-list-item>
                        </v-list>
                    </div>

                    <div class="flex-grow-1 bg-grey-darken-4 d-flex align-center justify-center relative overflow-hidden">
                        <div v-if="!currentFile" class="text-center pa-4">
                            <v-icon size="48" color="grey-darken-2">mdi-gesture-tap-button</v-icon>
                            <div class="mt-2 text-caption text-grey">โปรดเลือกไฟล์จากรายการเพื่อดูตัวอย่าง</div>
                        </div>
                        <template v-else>
                            <v-btn 
                                :href="currentFile.url" 
                                target="_blank" 
                                icon="mdi-open-in-new" 
                                position="absolute" 
                                location="top right" 
                                class="ma-2 ma-md-4 z-index-2 bg-white" 
                                size="small"
                                elevation="2"
                            ></v-btn>
                            <v-img v-if="currentFile.type === 'image'" :src="currentFile.url" contain class="w-100 h-100 pa-2 pa-md-4"></v-img>
                            <iframe v-else-if="currentFile.type === 'pdf'" :src="currentFile.url" width="100%" height="100%" style="border: none;"></iframe>
                        </template>
                    </div>
                </div>
            </v-card>
        </v-dialog>

        <v-footer app border flat class="bg-white/80 backdrop-blur-md py-3 py-md-4 px-4 px-md-8 justify-center justify-md-end">
            <div class="mr-6 text-right d-none d-md-block">
                <div class="text-overline text-grey-lighten-1 mb-n1">Ready to submit?</div>
                <div class="text-caption font-weight-black text-grey-darken-2">PROGRESS: {{ progress }}%</div>
            </div>
            <v-btn 
                color="grey-darken-4" 
                size="large" 
                :block="$vuetify.display.xs"
                min-width="240" 
                elevation="4" 
                class="rounded-pill font-weight-black"
                prepend-icon="mdi-check-all"
                @click="submitEvaluation"
            >
                SAVE EVALUATION
            </v-btn>
        </v-footer>

    </v-container>
</template>

<style scoped>
.custom-panels :deep(.v-expansion-panel-title__overlay) { display: none; }
.transition-hover { transition: all 0.2s; }
.transition-hover:hover { border-color: #212121 !important; }

.custom-toggle :deep(.v-btn--active) {
    background-color: #212121 !important;
    color: white !important;
}

.custom-textarea :deep(textarea) {
    font-size: 0.875rem;
    line-height: 1.5;
}

.shadow-sm { box-shadow: 0 2px 12px rgba(0,0,0,0.04) !important; }
.backdrop-blur-md { backdrop-filter: blur(12px); -webkit-backdrop-filter: blur(12px); }

/* ป้องกันตัวอักษรยาวเกินใน Header */
.text-truncate {
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}

/* Sidebar behavior สำหรับ Dialog */
.sidebar-files {
    overflow-y: auto;
}

@media (max-width: 959px) {
    .sidebar-files {
        border-bottom: 1px solid #e0e0e0;
        border-right: none !important;
    }
}
</style>