<template>
  <div class="pa-8 bg-white" style="min-height: 100vh;">
    
    <v-row align="center" class="mb-8">
      <v-col>
        <div class="text-overline text-blue-grey-lighten-2 mb-1" style="letter-spacing: 2px !important;">Administration</div>
        <h1 class="text-h4 font-weight-bold text-grey-darken-4">Vocational Categories</h1>
        <p class="text-body-2 text-grey-lighten-1 mt-1">จัดการหมวดหมู่วิชาชีพและกลุ่มงานต่างๆ ในระบบ</p>
      </v-col>
      <v-col cols="auto">
        <div class="d-flex ga-2">
          <v-btn 
            color="grey-darken-4" 
            variant="flat" 
            prepend-icon="mdi-plus" 
            class="text-none px-6 rounded-lg font-weight-bold"
            size="large"
            @click="add"
          >
            เพิ่มหมวดหมู่ใหม่
          </v-btn>
          <v-btn 
            color="red-lighten-4" 
            variant="flat" 
            icon="mdi-logout" 
            class="rounded-lg text-red-darken-2"
            size="large"
            @click="logout"
          ></v-btn>
        </div>
      </v-col>
    </v-row>

    <v-card border flat class="rounded-xl overflow-hidden">
      <v-data-table 
        :headers="headers" 
        :items="categories" 
        :search="search"
        :loading="loading" 
        hover 
        class="custom-table"
      >
        <template v-slot:top>
          <v-toolbar flat color="white" class="border-b px-4">
             <v-text-field
                v-model="search"
                density="compact"
                variant="outlined"
                placeholder="ค้นหาชื่อ หรือ รหัส..."
                prepend-inner-icon="mdi-magnify"
                hide-details
                style="max-width: 300px;"
                color="grey"
                class="rounded-lg"
              ></v-text-field>
              <v-spacer></v-spacer>
          </v-toolbar>
        </template>

        <template v-slot:item.code="{ value }">
           <v-chip color="blue-grey-lighten-5" class="text-blue-grey-darken-2 font-weight-bold" size="small" label>
             {{ value }}
           </v-chip>
        </template>
        
        <template v-slot:item.name_th="{ value }">
           <span class="text-body-2 font-weight-bold text-grey-darken-3">{{ value }}</span>
        </template>

        <template v-slot:item.created_at="{ value }">
           <span class="text-caption text-grey">{{ new Date(value).toLocaleDateString('th-TH', { day: '2-digit', month: 'short', year: 'numeric' }) }}</span>
        </template>

        <template v-slot:item.actions="{ item }">
          <div class="d-flex justify-end ga-1">
             <v-btn icon="mdi-pencil-outline" variant="text" color="blue-grey-lighten-2" size="small" @click="edit(item.id)"></v-btn>
             <v-btn icon="mdi-trash-can-outline" variant="text" color="red-lighten-3" size="small" @click="remove(item.id)"></v-btn>
          </div>
        </template>

        <template v-slot:no-data>
           <div class="pa-12 text-center">
             <v-icon size="64" color="grey-lighten-4" class="mb-4">mdi-folder-open-outline</v-icon>
             <div class="text-grey-lighten-1">ไม่พบข้อมูลหมวดหมู่</div>
             <v-btn variant="text" color="grey" class="mt-2" @click="fetchData">Refresh</v-btn>
           </div>
        </template>
      </v-data-table>
    </v-card>

    <v-dialog v-model="dialog" max-width="500px" transition="fade-transition">
      <v-card rounded="xl" border flat class="pa-4">
        <v-card-title class="px-4 pt-4 text-h5 font-weight-black text-grey-darken-4">
          {{ isEditing ? 'Edit Category' : 'New Category' }}
        </v-card-title>
        
        <v-card-text class="pa-4 mt-2">
           <v-row dense>
             <v-col cols="12">
               <v-label class="text-caption font-weight-bold text-grey-darken-1 mb-1">รหัสหมวดหมู่</v-label>
               <v-text-field
                 v-model="formModel.code"
                 placeholder="CAT-001"
                 variant="underlined"
                 color="grey-darken-4"
               ></v-text-field>
             </v-col>
             
             <v-col cols="12" class="mt-4">
               <v-label class="text-caption font-weight-bold text-grey-darken-1 mb-1">ชื่อหมวดหมู่ (ภาษาไทย)</v-label>
               <v-text-field
                 v-model="formModel.name_th"
                 placeholder="ระบุชื่อหมวดหมู่..."
                 variant="underlined"
                 color="grey-darken-4"
               ></v-text-field>
             </v-col>
           </v-row>
        </v-card-text>

        <v-card-actions class="pa-4">
          <v-btn variant="text" color="grey" @click="dialog = false" class="text-none">Cancel</v-btn>
          <v-spacer></v-spacer>
          <v-btn
            color="grey-darken-4"
            variant="flat"
            class="text-none px-8 rounded-lg font-weight-bold"
            @click="save"
          >
            {{ isEditing ? 'Update Category' : 'Save Category' }}
          </v-btn>
        </v-card-actions>
      </v-card>
    </v-dialog>
  </div>
</template>

<script setup>
import { onMounted, ref, shallowRef, toRef } from 'vue'
import { useRouter } from 'vue-router' 
import axios from 'axios'

const router = useRouter()
const search = ref('') 
const loading = ref(false) 

function createNewRecord() {
  return { code: '', name_th: '' }
}

const formModel = ref(createNewRecord())
const dialog = shallowRef(false)
const isEditing = toRef(() => !!formModel.value.id)
const categories = ref([]); 

const headers = [
  { title: 'ID', key: 'id', width: '80px' },
  { title: 'CODE', key: 'code', width: '120px' },
  { title: 'CATEGORY NAME', key: 'name_th' },
  { title: 'DATE CREATED', key: 'created_at', align: 'end', width: '180px' },
  { title: '', key: 'actions', align: 'end', sortable: false, width: '120px' },
]

const fetchData = async () => {
  loading.value = true
  try {
    const { data } = await axios.get("http://localhost:7000/api/users/list_all");
    categories.value = data.list; 
  } catch (error) {
    console.error(error);
  } finally {
    loading.value = false
  }
}

onMounted(async () => {
  const token = localStorage.getItem('token')
  if (!token) {
    router.push('/login')
    return
  }
  await fetchData(); 
})

function add() {
  formModel.value = createNewRecord()
  dialog.value = true
}

async function edit(id) {
  const found = categories.value.find(c => c.id === id)
  if(found) {
    formModel.value = { ...found }
    dialog.value = true
  }
}

const logout = () => {
  localStorage.removeItem('token')
  router.push('/login')
}

async function remove(id) {
  if (!confirm("Confirm deletion?")) return
  loading.value = true
  try {
    await axios.delete(`http://localhost:7000/api/cat/catdelete/${id}`)
    await fetchData(); 
  } catch (error) {
    console.error(error)
  } finally {
    loading.value = false
  }
}

async function save() {
  try {
    if (isEditing.value) {
        await axios.put("http://localhost:7000/api/cat/updateCatigory", formModel.value)
    } else {
        await axios.post("http://localhost:7000/api/cat/createCatigory", formModel.value)
    }
    await fetchData();
    dialog.value = false
  } catch (error) {
    console.error(error)
  }
}
</script>

<style scoped>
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

.custom-table {
  border-radius: 0 !important;
}
</style>