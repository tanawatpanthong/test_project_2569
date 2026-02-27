<template>
  <div class="pa-8 bg-white" style="min-height: 100vh;">
    
    <v-row align="center" class="mb-8">
      <v-col>
        <div class="text-overline text-blue-grey-lighten-2 mb-1" style="letter-spacing: 2px !important;">Administration</div>
        <h1 class="text-h4 font-weight-bold text-grey-darken-4">Evaluation Assignments</h1>
        <p class="text-body-2 text-grey-lighten-1 mt-1">จับคู่ความสัมพันธ์ระหว่างกรรมการผู้ประเมินและผู้รับการประเมิน</p>
      </v-col>
    </v-row>

    <v-row>
      <v-col cols="12" md="4">
        <v-card border flat class="rounded-xl pa-2">
          <v-card-item class="pb-0">
            <v-card-title class="text-h6 font-weight-bold text-grey-darken-3">
              <v-icon :icon="isEditing ? 'mdi-pencil-circle' : 'mdi-plus-circle-outline'" class="me-2" :color="isEditing ? 'amber-darken-2' : 'grey-darken-4'"></v-icon>
              {{ isEditing ? 'Edit Assignment' : 'New Assignment' }}
            </v-card-title>
          </v-card-item>

          <v-card-text class="pt-4">
            <v-label class="text-caption font-weight-bold text-grey-darken-1 mb-2">เลือกรอบการประเมิน</v-label>
            <v-select
              v-model="selectedPeriod"
              :items="periods"
              item-title="name_th"
              item-value="id"
              variant="outlined"
              density="comfortable"
              color="grey-darken-3"
              class="mb-2"
              :loading="loading"
              rounded="lg"
            ></v-select>

            <v-divider class="my-6"></v-divider>

            <v-label class="text-caption font-weight-bold text-grey-darken-1 mb-2">กรรมการ (Evaluator)</v-label>
            <v-autocomplete
              v-model="form.evaluator_id"
              :items="evaluators"
              item-title="name_th"
              item-value="id"
              placeholder="ค้นหาชื่อกรรมการ..."
              variant="outlined"
              density="comfortable"
              color="blue-grey-darken-3"
              rounded="lg"
              class="mb-2"
              clearable
            >
              <template v-slot:item="{ props, item }">
                <v-list-item v-bind="props" :subtitle="item.raw.role"></v-list-item>
              </template>
            </v-autocomplete>

            <v-label class="text-caption font-weight-bold text-grey-darken-1 mb-2">ผู้รับการประเมิน (Evaluatee)</v-label>
            <v-autocomplete
              v-model="form.evaluatee_id"
              :items="evaluatees"
              item-title="name_th"
              item-value="id"
              placeholder="ค้นหาชื่อ หรือ แผนก..."
              variant="outlined"
              density="comfortable"
              color="blue-grey-darken-3"
              rounded="lg"
              clearable
              :custom-filter="filterByDept"
            >
              <template v-slot:item="{ props, item }">
                <v-list-item v-bind="props" :subtitle="item.raw.dept_name || 'ไม่ระบุแผนก'"></v-list-item>
              </template>
            </v-autocomplete>

            <div class="mt-8">
              <v-btn
                block
                :color="isEditing ? 'amber-darken-2' : 'grey-darken-4'"
                size="large"
                elevation="0"
                class="text-none font-weight-bold rounded-lg mb-2"
                :disabled="!isValidForm || loading"
                :loading="submitting"
                @click="saveAssignment"
              >
                {{ isEditing ? 'Update Connection' : 'Confirm Assignment' }}
              </v-btn>

              <v-btn
                v-if="isEditing"
                block
                variant="text"
                color="grey"
                class="text-none"
                @click="cancelEdit"
              >
                Cancel Edit
              </v-btn>
            </div>
          </v-card-text>
        </v-card>
      </v-col>

      <v-col cols="12" md="8">
        <v-card border flat class="rounded-xl overflow-hidden">
          <v-data-table
            :headers="headers"
            :items="filteredAssignments"
            :search="search"
            hover
            class="assignment-table"
          >
            <template v-slot:top>
              <v-toolbar flat color="white" class="border-b">
                <v-toolbar-title class="text-body-1 font-weight-bold">
                  Matched Pairs ({{ filteredAssignments.length }})
                </v-toolbar-title>
                <v-spacer></v-spacer>
                <v-text-field
                  v-model="search"
                  prepend-inner-icon="mdi-magnify"
                  placeholder="ค้นหาคู่ที่จับไว้..."
                  hide-details
                  density="compact"
                  variant="outlined"
                  class="max-width-search me-4"
                  color="grey"
                ></v-text-field>
              </v-toolbar>
            </template>

            <template v-slot:item.evaluator="{ item }">
              <div class="d-flex align-center py-3">
                <v-avatar size="32" color="grey-lighten-4" class="me-3">
                  <v-icon size="18" color="grey-darken-1">mdi-account-tie-outline</v-icon>
                </v-avatar>
                <div>
                  <div class="text-body-2 font-weight-bold text-grey-darken-3">{{ item.evaluator_name }}</div>
                  <div class="text-caption text-grey">{{ item.evaluator_role }}</div>
                </div>
              </div>
            </template>

            <template v-slot:item.arrow>
              <v-icon color="grey-lighten-3">mdi-chevron-right</v-icon>
            </template>

            <template v-slot:item.evaluatee="{ item }">
              <div class="d-flex align-center py-3">
                <v-avatar size="32" color="blue-grey-lighten-5" class="me-3">
                  <v-icon size="18" color="blue-grey-darken-1">mdi-account-outline</v-icon>
                </v-avatar>
                <div>
                  <div class="text-body-2 font-weight-bold text-grey-darken-3">{{ item.evaluatee_name }}</div>
                  <div class="text-caption text-grey">{{ item.evaluatee_dept || '—' }}</div>
                </div>
              </div>
            </template>

            <template v-slot:item.actions="{ item }">
              <div class="d-flex justify-end">
                <v-btn
                  icon="mdi-pencil-outline"
                  variant="text"
                  color="blue-grey-lighten-2"
                  size="small"
                  class="me-1"
                  @click="editAssignment(item)"
                ></v-btn>
                <v-btn
                  icon="mdi-trash-can-outline"
                  variant="text"
                  color="red-lighten-3"
                  size="small"
                  @click="removeAssignment(item.id)"
                ></v-btn>
              </div>
            </template>

            <template v-slot:no-data>
              <div class="pa-10 text-center text-grey-lighten-1">
                <v-icon size="48" class="mb-2">mdi-link-variant-off</v-icon>
                <div>ไม่มีข้อมูลการจับคู่ในปีนี้</div>
              </div>
            </template>
          </v-data-table>
        </v-card>
      </v-col>
    </v-row>

    <v-snackbar v-model="snackbar" :color="snackbarColor === 'success' ? 'grey-darken-4' : 'red-darken-2'" rounded="lg">
      <div class="text-center w-100 font-weight-medium">{{ snackbarText }}</div>
    </v-snackbar>
  </div>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue';
import axios from 'axios';

definePageMeta({
  middleware: 'auth'
})

// --- State ---
const periods = ref([]);
const evaluators = ref([]);
const evaluatees = ref([]);
const assignments = ref([]);

const selectedPeriod = ref(null);
const form = ref({ evaluator_id: null, evaluatee_id: null });
const search = ref('');
const loading = ref(false);
const submitting = ref(false);

const isEditing = ref(false);
const editingId = ref(null);

const snackbar = ref(false);
const snackbarText = ref('');
const snackbarColor = ref('success');

const headers = [
  { title: 'EVALUATOR', key: 'evaluator', width: '38%' },
  { title: '', key: 'arrow', align: 'center', sortable: false, width: '40px' },
  { title: 'EVALUATEE', key: 'evaluatee', width: '38%' },
  { title: '', key: 'actions', align: 'end', sortable: false },
];

// --- Computed ---
const filteredAssignments = computed(() => {
  if (!selectedPeriod.value) return [];
  return assignments.value.filter(a => a.period_id === selectedPeriod.value);
});

const isValidForm = computed(() => {
  return selectedPeriod.value && form.value.evaluator_id && form.value.evaluatee_id;
});

const filterByDept = (itemTitle, queryText, item) => {
    const textName = item.raw.name_th ? item.raw.name_th.toLowerCase() : '';
    const textDept = item.raw.dept_name ? item.raw.dept_name.toLowerCase() : '';
    const searchText = queryText.toLowerCase();
    return textName.indexOf(searchText) > -1 || textDept.indexOf(searchText) > -1;
};

// --- API Helpers ---
const getAuthHeader = () => ({ headers: { Authorization: `Bearer ${localStorage.getItem('token')}` } });

const fetchData = async () => {
  loading.value = true;
  try {
    const header = getAuthHeader();
    const [resPeriods, resEvaluators, resEvaluatees, resAssignments] = await Promise.all([
        axios.get('http://localhost:7000/api/admin/periods', header),
        axios.get('http://localhost:7000/api/admin/users/evaluators', header),
        axios.get('http://localhost:7000/api/admin/users/evaluatees', header),
        axios.get('http://localhost:7000/api/admin/assignments', header)
    ]);

    periods.value = resPeriods.data;
    evaluators.value = resEvaluators.data;
    evaluatees.value = resEvaluatees.data;
    assignments.value = resAssignments.data;

    const activePeriod = periods.value.find(p => p.is_active === 1 || p.active === 1);
    if (activePeriod && !selectedPeriod.value) {
        selectedPeriod.value = activePeriod.id;
    }

  } catch (error) {
    showSnackbar('โหลดข้อมูลไม่สำเร็จ', 'error');
  } finally {
    loading.value = false;
  }
};

const saveAssignment = async () => {
  if (!isValidForm.value) return;
  submitting.value = true;
  try {
    const payload = {
        period_id: selectedPeriod.value,
        evaluator_id: form.value.evaluator_id,
        evaluatee_id: form.value.evaluatee_id
    };

    if (isEditing.value) {
        await axios.put(`http://localhost:7000/api/admin/assignments/${editingId.value}`, payload, getAuthHeader());
        showSnackbar('อัปเดตข้อมูลสำเร็จ');
    } else {
        await axios.post('http://localhost:7000/api/admin/assignments', payload, getAuthHeader());
        showSnackbar('จับคู่สำเร็จ');
    }
    
    const res = await axios.get('http://localhost:7000/api/admin/assignments', getAuthHeader());
    assignments.value = res.data;
    cancelEdit(); 
  } catch (error) {
    showSnackbar(error.response?.data?.message || 'เกิดข้อผิดพลาด', 'error');
  } finally {
    submitting.value = false;
  }
};

const editAssignment = (item) => {
    isEditing.value = true;
    editingId.value = item.id;
    form.value = { evaluator_id: item.evaluator_id, evaluatee_id: item.evaluatee_id };
    selectedPeriod.value = item.period_id;
};

const cancelEdit = () => {
    isEditing.value = false;
    editingId.value = null;
    form.value = { evaluator_id: null, evaluatee_id: null };
};

const removeAssignment = async (id) => {
  if (!confirm('ยืนยันลบการจับคู่?')) return;
  try {
    await axios.delete(`http://localhost:7000/api/admin/assignments/${id}`, getAuthHeader());
    assignments.value = assignments.value.filter(a => a.id !== id);
    showSnackbar('ลบข้อมูลแล้ว');
    if (editingId.value === id) cancelEdit();
  } catch (error) {
    showSnackbar('ลบไม่สำเร็จ', 'error');
  }
};

const showSnackbar = (text, color = 'success') => {
  snackbarText.value = text;
  snackbarColor.value = color;
  snackbar.value = true;
};

onMounted(() => fetchData());
</script>

<style scoped>
.max-width-search {
  max-width: 280px;
}

:deep(.v-data-table-header th) {
  background-color: #ffffff !important;
  font-size: 0.7rem !important;
  font-weight: 800 !important;
  color: #9e9e9e !important;
  letter-spacing: 1px;
  text-transform: uppercase;
  border-bottom: 1px solid #f5f5f5 !important;
}

:deep(.v-data-table td) {
  border-bottom: 1px solid #fafafa !important;
}

.assignment-table {
  border-radius: 0 !important;
}
</style>