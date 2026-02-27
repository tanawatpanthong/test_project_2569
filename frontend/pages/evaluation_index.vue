<script setup>
import { useRouter } from 'vue-router'
import { useAuthStore } from '~/stores/auth'
import { computed } from 'vue'

const router = useRouter()
const config = useRuntimeConfig()
const authStore = useAuthStore()

const { data: assignments, pending, error, refresh } = await useFetch(
  `${config.public.apiBase}/api/evaluator/assignments`,
  { headers: { Authorization: `Bearer ${authStore.token}` } }
)

const items = computed(() => assignments.value || [])

const selectEvaluatee = (id) => {
  router.push(`/assess-hybrid?id=${id}`)
}

const getStatusDetails = (status) => {
  switch (status) {
    case 'completed':
      return { color: 'green-darken-1', bg: 'green-lighten-5', text: 'ประเมินแล้ว' }
    case 'in_progress':
      return { color: 'amber-darken-2', bg: 'amber-lighten-5', text: 'กำลังดำเนินการ' }
    default:
      return { color: 'blue-grey-darken-1', bg: 'grey-lighten-4', text: 'รอดำเนินการ' }
  }
}
</script>

<template>
  <v-container fluid class="pa-4 bg-grey-lighten-5" style="min-height:100vh">

    <!-- HEADER -->
    <div class="mb-4">
      <div class="d-flex align-center justify-space-between">
        <div>
          <div class="text-overline text-blue-grey-lighten-2">
            Evaluation
          </div>
          <h1 class="text-h6 font-weight-black text-grey-darken-4">
            รายการประเมินบุคลากร
          </h1>
        </div>

        <v-btn
          icon
          size="small"
          variant="text"
          color="grey"
          @click="refresh"
        >
          <v-icon>mdi-refresh</v-icon>
        </v-btn>
      </div>

      <p class="text-caption text-grey-lighten-1 mt-1">
        เลือกรายชื่อเพื่อดำเนินการประเมิน
      </p>
    </div>

    <!-- LOADING -->
    <div v-if="pending" class="text-center mt-12">
      <v-progress-circular indeterminate color="grey-darken-4" />
      <div class="text-caption text-grey mt-3">
        กำลังโหลดข้อมูล...
      </div>
    </div>

    <!-- ERROR -->
    <v-alert
      v-else-if="error"
      color="red-lighten-2"
      variant="tonal"
      class="rounded-xl"
    >
      ไม่สามารถโหลดข้อมูลได้
    </v-alert>

    <!-- EMPTY -->
    <div v-else-if="items.length === 0" class="text-center mt-12">
      <v-icon size="72" color="grey-lighten-3">
        mdi-account-search-outline
      </v-icon>
      <div class="text-body-2 text-grey mt-3">
        ไม่มีรายการที่ต้องประเมิน
      </div>
    </div>

    <!-- LIST (MOBILE FIRST) -->
    <div v-else>
      <v-card
        v-for="item in items"
        :key="item.id"
        class="mb-4 rounded-xl evaluation-card"
        variant="outlined"
        @click="selectEvaluatee(item.id)"
      >
        <!-- STATUS -->
        <div :class="`bg-${getStatusDetails(item.status).bg} pa-2 d-flex justify-end`">
          <v-chip
            size="x-small"
            label
            class="font-weight-bold"
            :color="getStatusDetails(item.status).color"
          >
            {{ getStatusDetails(item.status).text }}
          </v-chip>
        </div>

        <!-- CONTENT -->
        <v-card-text class="pt-5 pb-4 text-center">
          <v-avatar size="88" color="grey-lighten-4" class="mb-3 border">
            <span class="text-h5 font-weight-black text-grey-darken-3">
              {{ item.evaluatee_name?.charAt(0) }}
            </span>
          </v-avatar>

          <div class="font-weight-black text-grey-darken-4">
            {{ item.evaluatee_name }}
          </div>

          <div class="text-caption text-grey-darken-1 mb-3">
            {{ item.position }}
          </div>

          <v-divider class="my-3"></v-divider>

          <div class="text-caption text-grey d-flex justify-center ga-2">
            <v-icon size="14">mdi-domain</v-icon>
            {{ item.department }}
          </div>

          <div class="text-caption text-grey d-flex justify-center ga-2 mt-1">
            <v-icon size="14">mdi-calendar-range</v-icon>
            {{ item.period_name }}
          </div>
        </v-card-text>

        <!-- ACTION -->
        <v-divider></v-divider>
        <v-btn
          block
          height="48"
          variant="text"
          class="text-none font-weight-bold text-grey-darken-3"
        >
          ดำเนินการประเมิน
          <v-icon end size="16">mdi-arrow-right</v-icon>
        </v-btn>
      </v-card>
    </div>

  </v-container>
</template>

<style scoped>
.evaluation-card {
  cursor: pointer;
}

:deep(.v-avatar.border) {
  border: 2px solid #f5f5f5 !important;
}
</style>
