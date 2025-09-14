<template>
  <div class="test-container">
    <h1>FormTable 功能验证</h1>
    
    <!-- 基础功能测试 -->
    <div class="test-section">
      <h2>1. 基础功能测试</h2>
      <div class="toolbar">
        <el-button type="primary" @click="handleBasicAdd">
          <el-icon><Plus /></el-icon>
          新增用户
        </el-button>
        <el-button 
          type="danger" 
          @click="handleBatchDelete" 
          :disabled="selectedRows.length === 0"
        >
          <el-icon><Delete /></el-icon>
          批量删除 ({{ selectedRows.length }})
        </el-button>
        <el-button @click="toggleLoading">
          <el-icon><Loading /></el-icon>
          切换加载状态
        </el-button>
        <el-button @click="handleExport">
          <el-icon><Download /></el-icon>
          导出数据
        </el-button>
        <el-button @click="handleRefresh">
          <el-icon><Refresh /></el-icon>
          刷新数据
        </el-button>
      </div>
      
      <FormTable
        ref="basicTableRef"
        :columns="basicColumns"
        v-model:data="basicData"
        v-model:edit-index="basicEditIndex"
        :rules="basicRules"
        :loading="basicLoading"
        stripe
        border
        height="400"
        @edit="handleBasicEdit"
        @save="handleBasicSave"
        @cancel="handleBasicCancel"
        @delete="handleBasicDelete"
        @row-click="handleRowClick"
        @selection-change="handleSelectionChange"
      >

        <!-- 姓名编辑 -->
        <template #name-edit="{ row }">
          <el-input 
            v-model="row.name" 
            placeholder="请输入姓名" 
            clearable
            @blur="validateField('name', row.name)"
          />
        </template>

        <!-- 年龄编辑 -->
        <template #age-edit="{ row }">
          <el-input-number 
            v-model="row.age" 
            :min="0" 
            :max="120" 
            placeholder="请输入年龄"
            controls-position="right"
          />
        </template>

        <!-- 邮箱编辑 -->
        <template #email-edit="{ row }">
          <el-input 
            v-model="row.email" 
            placeholder="请输入邮箱" 
            type="email"
            clearable
          />
        </template>

        <!-- 状态编辑 -->
        <template #status-edit="{ row }">
          <el-select v-model="row.status" placeholder="请选择状态" clearable>
            <el-option label="启用" value="active" />
            <el-option label="禁用" value="inactive" />
            <el-option label="待审核" value="pending" />
          </el-select>
        </template>

        <!-- 状态显示 -->
        <template #status-cell="{ row }">
          <el-tag 
            :type="getStatusType(row.status)" 
            :effect="row.status === 'active' ? 'dark' : 'light'"
          >
            {{ getStatusText(row.status) }}
          </el-tag>
        </template>

        <!-- 创建时间显示 -->
        <template #createdAt-cell="{ row }">
          <span>{{ formatDate(row.createdAt) }}</span>
        </template>

        <!-- 操作列 -->
        <template #operation="{ scope, editIndex }">
          <div class="operation-buttons">
            <template v-if="editIndex === scope.$index">
              <el-button 
                type="primary" 
                size="small" 
                @click="handleBasicSave(scope.row, scope.$index)"
                :loading="saving"
              >
                保存
              </el-button>
              <el-button 
                size="small" 
                @click="handleBasicCancel(scope.row, scope.$index)"
              >
                取消
              </el-button>
            </template>
            <template v-else>
              <el-button 
                type="primary" 
                size="small" 
                @click="handleBasicEdit(scope.row, scope.$index)"
              >
                编辑
              </el-button>
              <el-button 
                type="info" 
                size="small" 
                @click="handleView(scope.row)"
              >
                查看
              </el-button>
              <el-button 
                type="danger" 
                size="small" 
                @click="handleBasicDelete(scope.row, scope.$index)"
              >
                删除
              </el-button>
            </template>
          </div>
        </template>

      </FormTable>
    </div>

    <!-- 高级功能测试 -->
    <div class="test-section">
      <h2>2. 高级功能测试 - 树形表格</h2>
      <div class="toolbar">
        <el-button type="primary" @click="handleTreeAdd">
          <el-icon><Plus /></el-icon>
          新增部门
        </el-button>
      </div>
      
      <FormTable
        ref="treeTableRef"
        :columns="treeColumns"
        v-model:data="treeData"
        v-model:edit-index="treeEditIndex"
        :rules="treeRules"
        :tree-props="{ children: 'children', hasChildren: 'hasChildren' }"
        :default-expand-all="true"
        stripe
        border
        height="300"
        @edit="handleTreeEdit"
        @save="handleTreeSave"
        @cancel="handleTreeCancel"
        @delete="handleTreeDelete"
      >

        <template #name-edit="{ row }">
          <el-input v-model="row.name" placeholder="请输入部门名称" />
        </template>

        <template #manager-edit="{ row }">
          <el-input v-model="row.manager" placeholder="请输入负责人" />
        </template>


        <template #operation="{ scope, editIndex }">
          <template v-if="editIndex === scope.$index">
            <el-button type="primary" size="small" @click="handleTreeSave(scope.row, scope.$index)">
              保存
            </el-button>
            <el-button size="small" @click="handleTreeCancel(scope.row, scope.$index)">
              取消
            </el-button>
          </template>
          <template v-else>
            <el-button type="primary" size="small" @click="handleTreeEdit(scope.row, scope.$index)">
              编辑
            </el-button>
            <el-button type="danger" size="small" @click="handleTreeDelete(scope.row, scope.$index)">
              删除
            </el-button>
          </template>
        </template>
      </FormTable>
    </div>

    <!-- 功能测试结果 -->
    <div class="test-section">
      <h2>3. 测试结果</h2>
      <el-card>
        <template #header>
          <div class="card-header">
            <span>操作日志</span>
            <el-button type="text" @click="clearLogs">清空日志</el-button>
          </div>
        </template>
        <div class="log-container">
          <div v-for="(log, index) in logs" :key="index" class="log-item">
            <span class="log-time">{{ log.time }}</span>
            <span class="log-type" :class="log.type">{{ log.type }}</span>
            <span class="log-message">{{ log.message }}</span>
          </div>
          <div v-if="logs.length === 0" class="no-logs">暂无操作日志</div>
        </div>
      </el-card>
    </div>

    <!-- 数据统计 -->
    <div class="test-section">
      <h2>4. 数据统计</h2>
      <el-row :gutter="20">
        <el-col :span="6">
          <el-card class="stat-card">
            <div class="stat-content">
              <div class="stat-value">{{ basicData.length }}</div>
              <div class="stat-label">用户总数</div>
            </div>
          </el-card>
        </el-col>
        <el-col :span="6">
          <el-card class="stat-card">
            <div class="stat-content">
              <div class="stat-value">{{ activeUsers }}</div>
              <div class="stat-label">活跃用户</div>
            </div>
          </el-card>
        </el-col>
        <el-col :span="6">
          <el-card class="stat-card">
            <div class="stat-content">
              <div class="stat-value">{{ selectedRows.length }}</div>
              <div class="stat-label">已选择</div>
            </div>
          </el-card>
        </el-col>
        <el-col :span="6">
          <el-card class="stat-card">
            <div class="stat-content">
              <div class="stat-value">{{ treeData.length }}</div>
              <div class="stat-label">部门数量</div>
            </div>
          </el-card>
        </el-col>
      </el-row>
    </div>
  </div>
</template>

<script setup lang="ts">
import { ref, computed, onMounted } from 'vue'
import { ElMessage, ElMessageBox } from 'element-plus'
import { 
  Plus, 
  Delete, 
  Download, 
  Refresh, 
  Loading
} from '@element-plus/icons-vue'
import FormTable from './FormTable.vue'

// 基础表格数据
const basicData = ref([
  { 
    id: 1, 
    name: '张三', 
    age: 25, 
    email: 'zhangsan@example.com', 
    status: 'active',
    createdAt: new Date('2024-01-15')
  },
  { 
    id: 2, 
    name: '李四', 
    age: 30, 
    email: 'lisi@example.com', 
    status: 'inactive',
    createdAt: new Date('2024-01-20')
  },
  { 
    id: 3, 
    name: '王五', 
    age: 28, 
    email: 'wangwu@example.com', 
    status: 'pending',
    createdAt: new Date('2024-01-25')
  },
  { 
    id: 4, 
    name: '赵六', 
    age: 35, 
    email: 'zhaoliu@example.com', 
    status: 'active',
    createdAt: new Date('2024-02-01')
  },
  { 
    id: 5, 
    name: '钱七', 
    age: 22, 
    email: 'qianqi@example.com', 
    status: 'active',
    createdAt: new Date('2024-02-05')
  }
])

const basicEditIndex = ref<number | null>(null)
const selectedRows = ref<any[]>([])
const basicLoading = ref(false)
const saving = ref(false)

const basicColumns = [
  { prop: 'name', label: '姓名', width: 120, sortable: true },
  { prop: 'age', label: '年龄', width: 100, sortable: true },
  { prop: 'email', label: '邮箱', width: 200 },
  { prop: 'status', label: '状态', width: 120 },
  { prop: 'createdAt', label: '创建时间', width: 150, sortable: true }
]

const basicRules = {
  name: [
    { required: true, message: '请输入姓名', trigger: 'blur' },
    { min: 2, max: 10, message: '长度在 2 到 10 个字符', trigger: 'blur' }
  ],
  age: [
    { required: true, message: '请输入年龄', trigger: 'blur' },
    { type: 'number', min: 1, max: 120, message: '年龄必须在 1-120 之间', trigger: 'blur' }
  ],
  email: [
    { required: true, message: '请输入邮箱', trigger: 'blur' },
    { type: 'email', message: '请输入正确的邮箱格式', trigger: 'blur' }
  ],
  status: [{ required: true, message: '请选择状态', trigger: 'change' }]
}


// 树形表格数据
const treeData = ref([
  {
    id: 1,
    name: '技术部',
    manager: '张经理',
    description: '负责公司技术研发工作',
    employeeCount: 15,
    createdAt: new Date('2024-01-01'),
    children: [
      { 
        id: 11, 
        name: '前端组', 
        manager: '李组长',
        description: '负责前端开发工作',
        employeeCount: 8,
        createdAt: new Date('2024-01-05')
      },
      { 
        id: 12, 
        name: '后端组', 
        manager: '王组长',
        description: '负责后端开发工作',
        employeeCount: 7,
        createdAt: new Date('2024-01-05')
      }
    ]
  },
  {
    id: 2,
    name: '产品部',
    manager: '赵经理',
    description: '负责产品设计和规划',
    employeeCount: 12,
    createdAt: new Date('2024-01-02'),
    children: [
      { 
        id: 21, 
        name: '产品组', 
        manager: '孙组长',
        description: '负责产品设计',
        employeeCount: 6,
        createdAt: new Date('2024-01-06')
      },
      { 
        id: 22, 
        name: '设计组', 
        manager: '周组长',
        description: '负责UI/UX设计',
        employeeCount: 6,
        createdAt: new Date('2024-01-06')
      }
    ]
  }
])

const treeEditIndex = ref<number | null>(null)

const treeColumns = [
  { prop: 'name', label: '部门名称', width: 200 },
  { prop: 'manager', label: '负责人', width: 150 },
  { prop: 'employeeCount', label: '员工数量', width: 120 }
]

const treeRules = {
  name: [{ required: true, message: '请输入部门名称', trigger: 'blur' }],
  manager: [{ required: true, message: '请输入负责人', trigger: 'blur' }]
}

// 操作日志
const logs = ref<Array<{ time: string; type: string; message: string }>>([])

// 计算属性
const activeUsers = computed(() => {
  return basicData.value.filter(user => user.status === 'active').length
})

// 方法
const addLog = (type: string, message: string) => {
  logs.value.unshift({
    time: new Date().toLocaleTimeString(),
    type,
    message
  })
  // 限制日志数量
  if (logs.value.length > 50) {
    logs.value = logs.value.slice(0, 50)
  }
}

const clearLogs = () => {
  logs.value = []
  addLog('INFO', '日志已清空')
}

const getStatusType = (status: string) => {
  const statusMap: Record<string, string> = {
    active: 'success',
    inactive: 'danger',
    pending: 'warning'
  }
  return statusMap[status] || 'info'
}

const getStatusText = (status: string) => {
  const statusMap: Record<string, string> = {
    active: '启用',
    inactive: '禁用',
    pending: '待审核'
  }
  return statusMap[status] || '未知'
}

const formatDate = (date: Date) => {
  return date.toLocaleDateString('zh-CN', {
    year: 'numeric',
    month: '2-digit',
    day: '2-digit',
    hour: '2-digit',
    minute: '2-digit'
  })
}

const validateField = (field: string, value: any) => {
  if (!value) {
    addLog('WARNING', `字段 ${field} 验证失败：不能为空`)
  } else {
    addLog('SUCCESS', `字段 ${field} 验证通过`)
  }
}

// 基础表格方法
const handleBasicAdd = () => {
  const newRow = {
    id: Date.now(),
    name: '',
    age: 0,
    email: '',
    status: 'active',
    createdAt: new Date()
  }
  basicData.value.push(newRow)
  basicEditIndex.value = basicData.value.length - 1
  addLog('INFO', '新增用户行')
}

const handleBasicEdit = (row: any, _index: number) => {
  basicEditIndex.value = _index
  addLog('INFO', `开始编辑用户：${row.name || '新用户'}`)
}

const handleBasicSave = async (row: any, _index: number) => {
  saving.value = true
  try {
    // 模拟保存延迟
    await new Promise(resolve => setTimeout(resolve, 1000))
    
    basicEditIndex.value = null
    addLog('SUCCESS', `保存用户成功：${row.name}`)
    ElMessage.success('保存成功')
  } catch (error) {
    addLog('ERROR', `保存用户失败：${error}`)
    ElMessage.error('保存失败')
  } finally {
    saving.value = false
  }
}

const handleBasicCancel = (_row: any, _index: number) => {
  basicEditIndex.value = null
  addLog('INFO', '取消编辑')
}

const handleBasicDelete = (row: any, index: number) => {
  ElMessageBox.confirm('确定要删除这条记录吗？', '提示', {
    confirmButtonText: '确定',
    cancelButtonText: '取消',
    type: 'warning'
  }).then(() => {
    basicData.value.splice(index, 1)
    addLog('WARNING', `删除用户：${row.name}`)
    ElMessage.success('删除成功')
  }).catch(() => {
    addLog('INFO', '取消删除操作')
  })
}

const handleView = (row: any) => {
  addLog('INFO', `查看用户详情：${row.name}`)
  ElMessage.info(`查看用户：${row.name}`)
}

const handleBatchDelete = () => {
  ElMessageBox.confirm(`确定要删除选中的 ${selectedRows.value.length} 条记录吗？`, '提示', {
    confirmButtonText: '确定',
    cancelButtonText: '取消',
    type: 'warning'
  }).then(() => {
    addLog('WARNING', `批量删除 ${selectedRows.value.length} 条记录`)
    ElMessage.success('批量删除成功')
  })
}

const handleExport = () => {
  addLog('INFO', '导出数据')
  ElMessage.success('数据导出成功')
}

const handleRefresh = () => {
  basicLoading.value = true
  setTimeout(() => {
    basicLoading.value = false
    addLog('INFO', '数据刷新完成')
    ElMessage.success('数据刷新成功')
  }, 2000)
}

const toggleLoading = () => {
  basicLoading.value = !basicLoading.value
  addLog('INFO', `切换加载状态：${basicLoading.value ? '开启' : '关闭'}`)
}

const handleRowClick = (row: any, _column: any, _event: Event) => {
  addLog('INFO', `点击行：${row.name}`)
}

const handleSelectionChange = (selection: any[]) => {
  selectedRows.value = selection
  addLog('INFO', `选择变化：${selection.length} 条记录被选中`)
}


// 树形表格方法
const handleTreeAdd = () => {
  const newRow = {
    id: Date.now(),
    name: '',
    manager: '',
    description: '',
    employeeCount: 0,
    createdAt: new Date(),
    children: []
  }
  treeData.value.push(newRow)
  treeEditIndex.value = treeData.value.length - 1
  addLog('INFO', '新增部门')
}

const handleTreeEdit = (row: any, _index: number) => {
  treeEditIndex.value = _index
  addLog('INFO', `开始编辑部门：${row.name || '新部门'}`)
}

const handleTreeSave = (row: any, _index: number) => {
  treeEditIndex.value = null
  addLog('SUCCESS', `保存部门成功：${row.name}`)
  ElMessage.success('保存成功')
}

const handleTreeCancel = (_row: any, _index: number) => {
  treeEditIndex.value = null
  addLog('INFO', '取消编辑部门')
}

const handleTreeDelete = (row: any, index: number) => {
  ElMessageBox.confirm('确定要删除这条记录吗？', '提示', {
    confirmButtonText: '确定',
    cancelButtonText: '取消',
    type: 'warning'
  }).then(() => {
    treeData.value.splice(index, 1)
    addLog('WARNING', `删除部门：${row.name}`)
    ElMessage.success('删除成功')
  })
}

// 组件挂载
onMounted(() => {
  addLog('SUCCESS', 'FormTable 功能验证页面加载完成')
  addLog('INFO', `初始数据：${basicData.value.length} 个用户，${treeData.value.length} 个部门`)
})
</script>

<style scoped>
.test-container {
  padding: 20px;
  max-width: 1200px;
  margin: 0 auto;
}

.test-container h1 {
  text-align: center;
  color: #303133;
  margin-bottom: 30px;
  font-size: 28px;
  font-weight: 600;
}

.test-section {
  margin-bottom: 40px;
}

.test-section h2 {
  color: #409eff;
  margin-bottom: 20px;
  font-size: 20px;
  font-weight: 600;
  border-left: 4px solid #409eff;
  padding-left: 12px;
}

.toolbar {
  display: flex;
  gap: 12px;
  margin-bottom: 20px;
  padding: 16px;
  background: #f5f7fa;
  border-radius: 8px;
  flex-wrap: wrap;
}

.operation-buttons {
  display: flex;
  gap: 8px;
  flex-wrap: wrap;
}

.custom-empty {
  text-align: center;
  padding: 40px 20px;
  color: #909399;
}

.custom-empty .empty-icon {
  font-size: 48px;
  margin-bottom: 16px;
  color: #c0c4cc;
}

.custom-empty p {
  margin: 0 0 16px 0;
  font-size: 14px;
}

.expand-content {
  padding: 16px;
  background: #f5f7fa;
  border-radius: 4px;
  margin: 8px 0;
}

.expand-content p {
  margin: 8px 0;
  color: #606266;
}

.card-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.log-container {
  max-height: 300px;
  overflow-y: auto;
}

.log-item {
  display: flex;
  align-items: center;
  padding: 8px 0;
  border-bottom: 1px solid #f0f0f0;
  font-size: 14px;
}

.log-item:last-child {
  border-bottom: none;
}

.log-time {
  color: #909399;
  margin-right: 12px;
  min-width: 80px;
  font-family: monospace;
}

.log-type {
  padding: 2px 8px;
  border-radius: 4px;
  font-size: 12px;
  font-weight: 500;
  margin-right: 12px;
  min-width: 60px;
  text-align: center;
}

.log-type.SUCCESS {
  background: #f0f9ff;
  color: #67c23a;
  border: 1px solid #b3e19d;
}

.log-type.ERROR {
  background: #fef0f0;
  color: #f56c6c;
  border: 1px solid #fbc4c4;
}

.log-type.WARNING {
  background: #fdf6ec;
  color: #e6a23c;
  border: 1px solid #f5dab1;
}

.log-type.INFO {
  background: #f4f4f5;
  color: #909399;
  border: 1px solid #d3d4d6;
}

.log-message {
  color: #303133;
  flex: 1;
}

.no-logs {
  text-align: center;
  color: #c0c4cc;
  padding: 40px 0;
}

.stat-card {
  text-align: center;
}

.stat-content {
  padding: 20px;
}

.stat-value {
  font-size: 32px;
  font-weight: 600;
  color: #409eff;
  margin-bottom: 8px;
}

.stat-label {
  color: #909399;
  font-size: 14px;
}

/* 响应式设计 */
@media (max-width: 768px) {
  .test-container {
    padding: 12px;
  }
  
  .test-container h1 {
    font-size: 24px;
  }
  
  .test-section h2 {
    font-size: 18px;
  }
  
  .operation-buttons {
    flex-direction: column;
  }
  
  .log-item {
    flex-direction: column;
    align-items: flex-start;
    gap: 4px;
  }
  
  .log-time {
    min-width: auto;
  }
  
  .log-type {
    min-width: auto;
  }
}

/* 深色模式支持 */
@media (prefers-color-scheme: dark) {
  .test-container h1 {
    color: #e4e7ed;
  }
  
  .test-section h2 {
    color: #409eff;
  }
  
  .expand-content {
    background: #2a2a2a;
  }
  
  .expand-content p {
    color: #c0c4cc;
  }
  
  .log-item {
    border-bottom-color: #333;
  }
  
  .log-message {
    color: #e4e7ed;
  }
  
  .no-logs {
    color: #606266;
  }
  
  .stat-label {
    color: #c0c4cc;
  }
}
</style>
