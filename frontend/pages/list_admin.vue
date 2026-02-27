<template>
  <v-container fluid class="pa-4 bg-white" style="min-height:100vh">

    <!-- HEADER -->
    <div class="mb-4">
      <div class="text-overline text-blue-grey-lighten-2">Administration</div>
      <h1 class="text-h5 font-weight-bold">User Management</h1>
      <p class="text-caption text-grey-lighten-1">
        จัดการข้อมูลผู้ใช้งาน กำหนดสิทธิ์ และหน่วยงาน
      </p>

      <v-btn
        block
        color="grey-darken-4"
        prepend-icon="mdi-plus"
        class="mt-3 rounded-lg text-none font-weight-bold"
        @click="add"
      >
        Add New User
      </v-btn>
    </div>

    <!-- MOBILE LIST -->
    <div class="d-sm-none">
      <v-card
        v-for="u in users"
        :key="u.id"
        class="mb-3 rounded-xl"
        variant="outlined"
      >
        <v-card-text>
          <div class="font-weight-bold">{{ u.name_th }}</div>
          <div class="text-caption text-grey">{{ u.email }}</div>

          <div class="d-flex align-center mt-2">
            <v-chip
              size="x-small"
              label
              :color="u.status === 'active' ? 'blue-grey-darken-1' : 'grey-lighten-3'"
              :class="u.status === 'active' ? 'text-white' : 'text-grey'"
            >
              {{ u.status }}
            </v-chip>

            <v-spacer />

            <v-btn icon size="small" variant="text" @click="edit(u)">
              <v-icon size="18">mdi-pencil-outline</v-icon>
            </v-btn>
            <v-btn icon size="small" variant="text" @click="remove(u.id)">
              <v-icon size="18" color="red">mdi-trash-can-outline</v-icon>
            </v-btn>
          </div>
        </v-card-text>
      </v-card>
    </div>

    <!-- DESKTOP TABLE -->
    <v-card class="d-none d-sm-block rounded-xl" variant="outlined">
      <v-data-table
        :headers="headers"
        :items="users"
        :loading="loading"
        hover
      >
        <template #item.status="{ value }">
          <v-chip
            size="x-small"
            label
            :color="value === 'active' ? 'blue-grey-darken-1' : 'grey-lighten-3'"
            :class="value === 'active' ? 'text-white' : 'text-grey'"
          >
            {{ value }}
          </v-chip>
        </template>

        <template #item.actions="{ item }">
          <v-btn icon size="small" variant="text" @click="edit(item)">
            <v-icon>mdi-pencil-outline</v-icon>
          </v-btn>
          <v-btn icon size="small" variant="text" @click="remove(item.id)">
            <v-icon color="red">mdi-trash-can-outline</v-icon>
          </v-btn>
        </template>
      </v-data-table>
    </v-card>

    <!-- DIALOG -->
    <v-dialog v-model="dialog" max-width="420">
      <v-card rounded="xl" class="pa-4">
        <v-card-title class="font-weight-bold">
          {{ isEditing ? 'Edit User' : 'New User' }}
        </v-card-title>

        <v-card-text>
          <v-text-field v-model="formModel.email" label="Email" />
          <v-text-field v-model="formModel.name_th" label="Full Name" />

          <v-select
            v-model="formModel.role"
            label="Role"
            :items="['admin','evaluatee','evaluator']"
          />

          <v-select
            v-model="formModel.status"
            label="Status"
            :items="['active','disabled']"
          />

          <v-text-field
            v-model="formModel.password_hash"
            label="Password"
            :type="visible ? 'text' : 'password'"
            :append-inner-icon="visible ? 'mdi-eye-off' : 'mdi-eye'"
            @click:append-inner="visible = !visible"
          />
        </v-card-text>

        <v-card-actions>
          <v-btn block color="grey-darken-4" @click="save">
            {{ isEditing ? 'Update' : 'Create' }}
          </v-btn>
        </v-card-actions>
      </v-card>
    </v-dialog>

  </v-container>
</template>

<script setup>
import { ref, computed, onMounted } from 'vue'
import axios from 'axios'

const users = ref([])
const loading = ref(false)
const dialog = ref(false)
const visible = ref(false)

const headers = [
  { title:'ID', key:'id', width:80 },
  { title:'EMAIL', key:'email' },
  { title:'NAME', key:'name_th' },
  { title:'ROLE', key:'role' },
  { title:'STATUS', key:'status' },
  { title:'', key:'actions', sortable:false }
]

const formModel = ref({
  id:null,
  email:'',
  name_th:'',
  role:'evaluatee',
  status:'active',
  password_hash:''
})

const isEditing = computed(() => !!formModel.value.id)

const fetchData = async () => {
  loading.value = true
  const token = localStorage.getItem('token')
  const { data } = await axios.get(
    'http://localhost:7000/api/admin/users',
    { headers:{ Authorization:`Bearer ${token}` } }
  )
  users.value = data
  loading.value = false
}

const add = () => {
  formModel.value = { id:null,email:'',name_th:'',role:'evaluatee',status:'active',password_hash:'' }
  dialog.value = true
}

const edit = (u) => {
  formModel.value = { ...u, password_hash:'' }
  dialog.value = true
}

const save = async () => {
  const token = localStorage.getItem('token')
  const headers = { Authorization:`Bearer ${token}` }
  const url = 'http://localhost:7000/api/admin/users'

  if (isEditing.value)
    await axios.put(`${url}/${formModel.value.id}`, formModel.value, { headers })
  else
    await axios.post(url, formModel.value, { headers })

  dialog.value = false
  fetchData()
}

const remove = async (id) => {
  if (!confirm('Delete user?')) return
  const token = localStorage.getItem('token')
  await axios.delete(
    `http://localhost:7000/api/admin/users/${id}`,
    { headers:{ Authorization:`Bearer ${token}` } }
  )
  fetchData()
}

onMounted(fetchData)
</script>

<style scoped>
.text-overline {
  letter-spacing: 2px;
}
</style>