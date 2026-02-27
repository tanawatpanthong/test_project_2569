<template>
  <v-container class="pa-4 pa-md-8 bg-grey-lighten-5" style="min-height: 100vh;" fluid>
    <v-overlay :model-value="loading" class="align-center justify-center" persistent>
      <v-progress-circular color="grey-darken-4" indeterminate size="64" width="2"></v-progress-circular>
    </v-overlay>

    <v-row align="end" class="mb-6 mb-md-8">
      <v-col cols="12" md="8">
        <div class="text-overline text-blue-grey-lighten-2 mb-1" style="letter-spacing: 2px !important;">Evidence Portal</div>
        <h1 class="text-h5 text-md-h4 font-weight-black text-grey-darken-4">ส่งผลงานการประเมิน</h1>
        <p class="text-body-2 text-grey-lighten-1 mt-1">
          รอบการประเมิน: <span class="font-weight-bold text-grey-darken-2">{{ currentPeriodName || 'กำลังโหลด...' }}</span>
        </p>
      </v-col>
      <v-col cols="12" md="4">
        <v-card border flat class="rounded-xl pa-2 pr-6 bg-white d-flex align-center w-100">
          <v-avatar color="grey-darken-4" class="mr-3" size="42">
            <span class="text-subtitle-2 text-white">{{ userInitials }}</span>
          </v-avatar>
          <div class="text-truncate" style="min-width: 0;">
            <div class="text-body-2 font-weight-black text-grey-darken-4 text-truncate">{{ currentUser.name_th }}</div>
            <div class="text-caption text-grey text-truncate">Department: {{ currentUser.dept_id || '-' }}</div>
          </div>
        </v-card>
      </v-col>
    </v-row>

    <div v-if="!loading">
      <v-expansion-panels multiple variant="accordion" class="custom-panels">
        <v-expansion-panel 
          v-for="(topic, tIndex) in evaluationData" 
          :key="topic.id" 
          border 
          flat 
          class="mb-3 rounded-xl overflow-hidden shadow-sm"
        >
          <v-expansion-panel-title class="py-3 py-md-5 bg-white">
            <template v-slot:default="{ expanded }">
              <div class="d-flex flex-wrap align-center w-100 pr-2">
                <div class="d-flex align-center flex-grow-1 mr-2" style="min-width: 0;">
                  <v-icon 
                    :icon="isTopicComplete(topic) ? 'mdi-check-circle' : 'mdi-circle-outline'" 
                    :color="isTopicComplete(topic) ? 'success' : 'grey-lighten-2'"
                    class="mr-3 mr-md-4 flex-shrink-0"
                  ></v-icon>
                  <span class="text-subtitle-1 text-md-h6 font-weight-bold text-grey-darken-3 text-truncate">
                    {{ topic.title_th }}
                  </span>
                </div>
                <div class="text-right flex-shrink-0 ml-auto pl-2">
                  <div class="d-none d-sm-block text-caption text-grey-lighten-1 font-weight-bold mb-1">PROGRESS</div>
                  <v-chip size="small" :color="isTopicComplete(topic) ? 'success' : 'blue-grey-lighten-5'" 
                    :class="isTopicComplete(topic) ? 'text-white' : 'text-blue-grey-darken-2'" 
                    variant="flat" class="font-weight-black">
                    {{ getTopicProgress(topic) }}
                  </v-chip>
                </div>
              </div>
            </template>
          </v-expansion-panel-title>

          <v-expansion-panel-text class="bg-grey-lighten-5 pa-2 pa-md-4">
            <v-card border flat class="rounded-lg overflow-hidden">
              <v-list lines="three" class="pa-0">
                <template v-for="(indicator, iIndex) in topic.indicators" :key="indicator.id">
                  <v-list-item class="pa-4 pa-md-6 bg-white">
                    <v-row align="start">
                      <v-col cols="12" md="6" class="pb-0 pb-md-3">
                        <div class="d-flex align-start">
                          <v-chip size="x-small" color="grey-darken-4" label class="mr-3 mt-1 font-weight-black flex-shrink-0">{{ indicator.code }}</v-chip>
                          <div style="min-width: 0;">
                            <div class="text-body-1 font-weight-bold text-grey-darken-4 mb-1" style="line-height: 1.4;">{{ indicator.name_th }}</div>
                            <div class="text-body-2 text-grey-darken-1">{{ indicator.description }}</div>
                            
                            <div v-if="indicator.uploaded_files?.length" class="d-flex flex-wrap ga-2 mt-4">
                              <v-chip 
                                v-for="file in indicator.uploaded_files" 
                                :key="file.id" 
                                color="grey-lighten-4" 
                                class="text-grey-darken-3 border"
                                size="small" 
                                closable 
                                style="max-width: 100%;"
                                @click:close="deleteFile(file.id, indicator)"
                              >
                                <template v-slot:prepend>
                                  <v-icon icon="mdi-file-document-outline" start size="14"></v-icon>
                                </template>
                                <span class="text-truncate">{{ file.file_name }}</span>
                              </v-chip>
                            </div>
                          </div>
                        </div>
                      </v-col>

                      <v-col cols="12" md="6">
                        <div class="d-flex flex-column align-md-end ga-3 mt-3 mt-md-0">
                          <div class="d-flex flex-column flex-sm-row align-stretch align-sm-center ga-3 w-100 justify-end input-group-responsive">
                            
                            <v-select 
                              v-if="indicator.allowed_evidence.length > 1" 
                              v-model="indicator.selectedEvidenceType"
                              :items="indicator.allowed_evidence" 
                              item-title="name_th" 
                              item-value="id" 
                              label="ประเภทหลักฐาน"
                              density="compact" 
                              variant="outlined" 
                              hide-details 
                              class="rounded-lg text-caption flex-grow-0"
                              style="min-width: 140px;"
                            ></v-select>
                            
                            <div v-else class="d-flex justify-space-between align-center d-sm-block text-sm-right mb-1 mb-sm-0">
                              <div class="text-caption text-grey-lighten-1 font-weight-bold d-inline mr-2 d-sm-block mr-sm-0 mb-sm-1">REQUIRED</div>
                              <v-chip size="x-small" color="blue-grey-lighten-5" class="text-blue-grey-darken-1" label>
                                {{ indicator.allowed_evidence[0]?.name_th || 'เอกสาร' }}
                              </v-chip>
                            </div>

                            <v-file-input 
                              v-model="indicator.tempFile" 
                              :loading="uploadingId === indicator.id"
                              placeholder="Click to upload"
                              prepend-icon=""
                              prepend-inner-icon="mdi-cloud-upload-outline" 
                              variant="outlined" 
                              density="compact" 
                              hide-details 
                              flat
                              @update:modelValue="handleFileUpload(indicator)"
                              class="rounded-lg flex-grow-1 custom-file-input"
                              style="min-width: 200px;"
                            ></v-file-input>
                          </div>
                        </div>
                      </v-col>
                    </v-row>
                  </v-list-item>
                  <v-divider v-if="iIndex < topic.indicators.length - 1" class="border-opacity-25"></v-divider>
                </template>
              </v-list>
            </v-card>
          </v-expansion-panel-text>
        </v-expansion-panel>
      </v-expansion-panels>

      <v-alert v-if="evaluationData.length === 0" border="start" color="grey-darken-4" variant="tonal" class="mt-4 rounded-lg">
        <template v-slot:prepend>
          <v-icon icon="mdi-information-outline"></v-icon>
        </template>
        ไม่พบรายการประเมินที่เปิดรับในขณะนี้
      </v-alert>
    </div>
  </v-container>
</template>

<script>
import axios from 'axios';

export default {
  name: "EvidenceSubmission",
  data() {
    return {
      currentUser: { name_th: 'User', role: '', dept_id: '', id: null },
      currentPeriodId: null, 
      currentPeriodName: '', 
      token: '',
      loading: true,
      uploadingId: null,
      evaluationData: []
    };
  },
  computed: {
    userInitials() {
      return this.currentUser.name_th ? this.currentUser.name_th.charAt(0) : 'U';
    }
  },
  mounted() {
    this.initPage();
  },
  methods: {
    getTopicProgress(topic) {
      if (!topic.indicators) return '0/0';
      const completed = topic.indicators.filter(i => i.uploaded_files && i.uploaded_files.length > 0).length;
      return `${completed} / ${topic.indicators.length}`;
    },
    isTopicComplete(topic) {
      if (!topic.indicators) return false;
      const completed = topic.indicators.filter(i => i.uploaded_files && i.uploaded_files.length > 0).length;
      return completed === topic.indicators.length && topic.indicators.length > 0;
    },
    parseJwt(token) {
      try {
        const base64Url = token.split('.')[1];
        const base64 = base64Url.replace(/-/g, '+').replace(/_/g, '/');
        const jsonPayload = decodeURIComponent(window.atob(base64).split('').map(function (c) {
          return '%' + ('00' + c.charCodeAt(0).toString(16)).slice(-2);
        }).join(''));
        return JSON.parse(jsonPayload);
      } catch (e) { return {}; }
    },
    async initPage() {
      const token = localStorage.getItem('token');
      if (!token) {
        this.$router.push('/login');
        return;
      }
      this.token = token;
      const userStr = localStorage.getItem('user_info');
      if (userStr) {
        try { this.currentUser = JSON.parse(userStr); } catch (e) { }
      }
      if (!this.currentUser.id) {
        const decoded = this.parseJwt(token);
        this.currentUser = {
          id: decoded.id || decoded.sub,
          name_th: decoded.name || decoded.username || 'ผู้ใช้งาน',
          dept_id: decoded.dept_id || '-',
          role: decoded.role || 'user'
        };
      }
      try {
        const periodRes = await axios.get('http://localhost:7000/api/evaluatee/current-period');
        this.currentPeriodId = periodRes.data.id;
        this.currentPeriodName = periodRes.data.period_name;
        await this.fetchEvaluationData();
      } catch (error) {
        console.error("Failed to get period:", error);
        this.loading = false;
      }
    },
    async fetchEvaluationData() {
      try {
        const response = await axios.get('http://localhost:7000/api/evaluatee/form-data', {
          headers: { Authorization: `Bearer ${this.token}` },
          params: { period_id: this.currentPeriodId } 
        });
        this.evaluationData = response.data;
        this.processEvaluationData();
      } catch (error) {
        console.error("Fetch Error:", error);
      } finally {
        this.loading = false;
      }
    },
    processEvaluationData() {
      this.evaluationData.forEach(topic => {
        topic.indicators.forEach(ind => {
          ind.tempFile = null;
          if (ind.allowed_evidence && ind.allowed_evidence.length === 1) {
            ind.selectedEvidenceType = ind.allowed_evidence[0].id;
          } else {
            ind.selectedEvidenceType = null;
          }
        });
      });
    },
    async handleFileUpload(indicator) {
      const file = Array.isArray(indicator.tempFile) ? indicator.tempFile[0] : indicator.tempFile;
      if (!file) return;
      if (!indicator.selectedEvidenceType) {
        alert('กรุณาเลือกประเภทเอกสารก่อน');
        indicator.tempFile = null;
        return;
      }
      this.uploadingId = indicator.id;
      const formData = new FormData();
      formData.append('file', file);
      formData.append('period_id', this.currentPeriodId); 
      formData.append('evaluatee_id', this.currentUser.id);
      formData.append('indicator_id', indicator.id);
      formData.append('evidence_type_id', indicator.selectedEvidenceType);
      try {
        const res = await axios.post('http://localhost:7000/api/upload/file', formData, {
          headers: {
            'Content-Type': 'multipart/form-data',
            'Authorization': `Bearer ${this.token}`
          }
        });
        if (!indicator.uploaded_files) indicator.uploaded_files = [];
        indicator.uploaded_files.push({
          id: res.data.attachment_id || res.data.id || res.data.insertId,
          file_name: file.name
        });
        indicator.tempFile = null;
      } catch (error) {
        alert('อัปโหลดล้มเหลว: ' + (error.response?.data?.message || error.message));
        indicator.tempFile = null;
      } finally {
        this.uploadingId = null;
      }
    },
    async deleteFile(fileId, indicator) {
      if (!confirm('ต้องการลบไฟล์นี้ใช่ไหม?')) return;
      try {
        await axios.delete(`http://localhost:7000/api/upload/file/${fileId}`, {
          headers: { Authorization: `Bearer ${this.token}` }
        });
        indicator.uploaded_files = indicator.uploaded_files.filter(f => f.id !== fileId);
      } catch (error) {
        alert('ลบไฟล์ไม่สำเร็จ');
      }
    }
  }
};
</script>

<style scoped>
.custom-panels :deep(.v-expansion-panel-title__overlay) {
  display: none;
}

.custom-panels :deep(.v-expansion-panel-title--active) {
  border-bottom: 1px solid #f5f5f5;
}

.custom-file-input :deep(.v-field__input) {
  font-size: 0.8rem;
  color: #757575;
}

.shadow-sm {
  box-shadow: 0 2px 10px rgba(0,0,0,0.03) !important;
}

:deep(.v-list-item) {
  transition: background-color 0.2s;
}
:deep(.v-list-item:hover) {
  background-color: #fafafa !important;
}

/* Responsive Helper Classes */
@media (min-width: 960px) {
  .input-group-responsive {
    max-width: 480px; 
  }
}

.text-truncate {
  white-space: nowrap;
  overflow: hidden;
  text-overflow: ellipsis;
}
</style>