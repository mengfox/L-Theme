<template>
  <div class="image-uploader">
    <!-- 上传触发器 -->
    <input
      ref="fileInputRef"
      type="file"
      multiple
      accept="image/*"
      class="hidden"
      @change="handleFileSelect"
    />

    <!-- 队列浮窗 -->
    <NDrawer
      v-model:show="showQueue"
      :width="queueWidth"
      :height="deviceStore.isMobile ? '80%' : ''"
      :placement="deviceStore.isMobile ? 'bottom' : 'right'"
      :mask-closable="false"
      class="upload-queue-drawer"
    >
      <NDrawerContent closable :native-scrollbar="false" class="overflow-hidden">
        <template #header>
          <div class="flex items-center gap-2">
            <span>{{ $t('Upload Queue') }}</span>
            <span v-if="hasFiles" class="text-sm font-normal text-gray-500">
              ({{ successCount }}/{{ fileQueue.length }})
            </span>
          </div>
        </template>
        <!-- 批量操作按钮 -->
        <div class="flex justify-between mb-4">
          <div class="space-x-2">
            <NTooltip placement="bottom" trigger="hover">
              <template #trigger>
                <NButton 
                  type="default" 
                  size="small" 
                  @click="selectFiles"
                >
                  <template #icon>
                    <NIcon><folder-outline /></NIcon>
                  </template>
                </NButton>
              </template>
              {{ $t('Select') }}
            </NTooltip>
            
            <NTooltip placement="bottom" trigger="hover">
              <template #trigger>
                <NButton 
                  type="default" 
                  size="small" 
                  @click="showRemoteDownload = !showRemoteDownload"
                >
                  <template #icon>
                    <NIcon><download-outline /></NIcon>
                  </template>
                </NButton>
              </template>
              {{ $t('Remote Download') }}
            </NTooltip>
            
            <NTooltip placement="bottom" trigger="hover">
              <template #trigger>
                <NButton 
                  type="primary" 
                  size="small" 
                  :disabled="!hasFiles || isUploading" 
                  @click="uploadAll"
                >
                  <template #icon>
                    <NIcon><cloud-upload-outline /></NIcon>
                  </template>
                </NButton>
              </template>
              {{ $t('All Upload') }}
            </NTooltip>
            
            <NTooltip placement="bottom" trigger="hover">
              <template #trigger>
                <NButton 
                  type="error" 
                  size="small" 
                  :disabled="!hasFiles" 
                  @click="removeAll"
                >
                  <template #icon>
                    <NIcon><trash-outline /></NIcon>
                  </template>
                </NButton>
              </template>
              {{ $t('All Delete') }}
            </NTooltip>
            
            <NTooltip placement="bottom" trigger="hover">
              <template #trigger>
                <NButton 
                  type="warning" 
                  size="small" 
                  :disabled="!isUploading" 
                  @click="cancelAllUploads"
                >
                  <template #icon>
                    <NIcon><close-circle-outline /></NIcon>
                  </template>
                </NButton>
              </template>
              {{ $t('All Cancel') }}
            </NTooltip>
            
            <NButtonGroup v-if="hasUploadedFiles" size="small">
              <NTooltip placement="bottom" trigger="hover">
                <template #trigger>
                  <NButton
                    type="info"
                    @click="copyAllInFormat(copyFormat)"
                  >
                    <template #icon>
                      <NIcon><copy-outline /></NIcon>
                    </template>
                  </NButton>
                </template>
                {{ $t('Copy All Links') }} ({{ copyFormatLabel }})
              </NTooltip>
              <NDropdown
                :options="copyFormatOptions"
                @select="handleCopyFormatSelect"
                placement="bottom-end"
              >
                <NButton type="info">
                  <template #icon>
                    <NIcon size="14"><chevron-down-outline /></NIcon>
                  </template>
                </NButton>
              </NDropdown>
            </NButtonGroup>
          </div>
          <div>
            <NTooltip placement="bottom" trigger="hover">
              <template #trigger>
                <NButton 
                  type="info" 
                  size="small" 
                  @click="openGlobalForm"
                >
                  <template #icon>
                    <NIcon><settings-outline /></NIcon>
                  </template>
                </NButton>
              </template>
              {{ $t('Global Settings') }}
            </NTooltip>
          </div>
        </div>

        <!-- 远程下载区域 -->
        <div v-if="showRemoteDownload" class="mb-4 p-4 bg-gray-50 dark:bg-gray-800 rounded-lg">
          <div class="mb-3">
            <NText class="text-sm font-medium">{{ $t('Remote Download') }}</NText>
          </div>
          <NInput
            v-model:value="remoteUrls"
            type="textarea"
            :placeholder="$t('Please enter image URLs, one per line')"
            :autosize="{ minRows: 3, maxRows: 8 }"
            class="mb-3"
          />
          <div class="flex space-x-2">
            <NButton 
              type="primary" 
              size="small" 
              :loading="isDownloading"
              :disabled="!remoteUrls.trim()"
              @click="startRemoteDownload"
            >
              {{ $t('Start Download') }}
            </NButton>
            <NButton 
              type="default" 
              size="small" 
              @click="showRemoteDownload = false"
            >
              {{ $t('Collapse') }}
            </NButton>
          </div>
          <div v-if="downloadStatus.length > 0" class="mt-3">
            <NText class="text-sm text-gray-600">{{ $t('Download Progress') }}:</NText>
            <div class="mt-2 space-y-1">
              <div v-for="(status, index) in downloadStatus" :key="index" class="text-xs">
                <span :class="getStatusColor(status.status)">{{ status.url }}</span>
                <span class="ml-2 text-gray-500">{{ getStatusText(status.status) }}</span>
              </div>
            </div>
          </div>
        </div>

        <!-- 上传限制提示 -->
        <div v-if="props.tip" class="mb-4 text-sm text-gray-500">
          {{ props.tip }}
        </div>

        <!-- 文件列表容器 -->
        <div class="files-container" :style="filesContainerStyle">
          <!-- PC和移动端统一使用滚动条组件 -->
          <NScrollbar>
            <div v-if="!hasFiles" class="py-4 text-center text-gray-500">
              {{ $t('No files, please select files to upload') }}
            </div>
            <div 
              v-for="(file, index) in fileQueue" 
              :key="file.id" 
              class="file-item mb-4 p-3 rounded-lg bg-gray-50 dark:bg-gray-800"
            >
              <div class="flex items-center">
                <!-- 缩略图 -->
                <div class="w-16 h-16 mr-3 overflow-hidden rounded-md bg-gray-200 dark:bg-gray-700 flex items-center justify-center">
                  <img 
                    v-if="file.thumbnail" 
                    :src="file.thumbnail" 
                    :alt="file.file.name" 
                    class="w-full h-full object-cover"
                  />
                  <NIcon v-else size="24" class="text-gray-400">
                    <image-outline />
                  </NIcon>
                </div>

                <!-- 文件信息 -->
                <div class="flex-1 min-w-0">
                  <div class="text-sm font-medium truncate">{{ file.file.name }}</div>
                  <div class="text-xs text-gray-500">{{ numberUtils.fileSize(file.file.size) }}</div>
                  
                  <!-- 统一高度的状态区域 -->
                  <div class="mt-1 h-6 flex items-center">
                    <!-- 上传进度 -->
                    <div v-if="file.status === 'uploading'" class="w-full">
                      <NProgress 
                        :percentage="file.progress" 
                        :show-indicator="false" 
                        :height="4" 
                        processing
                      />
                    </div>
                    
                    <!-- 状态提示 -->
                    <div v-if="file.status === 'error'" class="text-xs text-red-500 truncate">
                      <!-- 短错误信息用tooltip显示 -->
                      <NTooltip 
                        v-if="file.error && file.error.length <= 100"
                        trigger="hover" 
                        placement="top" 
                        style="max-width: 300px;"
                      >
                        <template #trigger>
                          <span class="cursor-help">{{ file.error }}</span>
                        </template>
                        <div class="tooltip-content">{{ file.error }}</div>
                      </NTooltip>
                      
                      <!-- 长错误信息用modal显示 -->
                      <span 
                        v-else-if="file.error"
                        class="cursor-pointer underline"
                        @click="showErrorDetails(file.error)"
                      >
                        {{ file.error.substring(0, 50) + '...' }}
                      </span>
                      
                      <span v-else>{{ $t('Upload Failed') }}</span>
                    </div>
                    <div v-if="file.status === 'success'" class="text-xs text-green-500 flex items-center">
                      {{ $t('Upload Successful') }}
                    </div>
                    <div v-if="file.status === 'pending'" class="text-xs text-gray-500 flex items-center">
                      <NIcon size="14" class="mr-1"><time-outline /></NIcon>
                      {{ $t('Waiting for upload') }}
                    </div>
                  </div>
                </div>
              </div>

             <div class="flex justify-between mt-2">
               <div>
                 <!-- 添加复制链接和嵌入代码的按钮 -->
                 <div v-if="file.status === 'success'" class="flex space-x-1">
                   <NButton
                     quaternary
                     circle
                     size="small"
                     :title="$t('Copy URL')"
                     @click.stop="copyImageUrl(file)"
                   >
                     <template #icon><NIcon><copy-outline /></NIcon></template>
                   </NButton>
                   <NButton
                     quaternary
                     circle
                     size="small"
                     :title="$t('Embed Codes')"
                     @click.stop="showEmbedCodes(file)"
                   >
                     <template #icon><NIcon><code-outline /></NIcon></template>
                   </NButton>
                 </div>
               </div>
               <!-- 操作按钮 -->
               <div class="flex space-x-1">
                 <NButton
                   quaternary
                   circle
                   size="small"
                   :title="$t('Edit')"
                   :disabled="file.status === 'uploading'"
                   @click="editImage(index)"
                 >
                   <template #icon><NIcon><edit-outline /></NIcon></template>
                 </NButton>
                 <NButton
                   quaternary
                   circle
                   size="small"
                   :title="$t('Settings')"
                   :disabled="file.status === 'uploading' || (file.status === 'success' && !userStore.isLoggedIn)"
                   @click="openFileForm(index)"
                 >
                   <template #icon><NIcon><settings-outline /></NIcon></template>
                 </NButton>
                 <NButton
                   quaternary
                   circle
                   size="small"
                   :title="$t('Upload')"
                   :disabled="file.status === 'uploading' || file.status === 'success'"
                   @click="file.status === 'error' ? retryUpload(index) : uploadFile(index)"
                 >
                   <template #icon><NIcon><cloud-upload-outline /></NIcon></template>
                 </NButton>
                 <NButton
                   quaternary
                   circle
                   size="small"
                   :title="$t('Cancel')"
                   :disabled="file.status !== 'uploading'"
                   @click="cancelUpload(index)"
                 >
                   <template #icon><NIcon><close-circle-outline /></NIcon></template>
                 </NButton>
                 <NButton
                   quaternary
                   circle
                   size="small"
                   :title="$t('Delete')"
                   :disabled="file.status === 'uploading'"
                   @click="removeFile(index)"
                 >
                   <template #icon><NIcon><trash-outline /></NIcon></template>
                 </NButton>
               </div>
             </div>

            </div>
                      </NScrollbar>
          </div>
      </NDrawerContent>
    </NDrawer>

    <!-- 悬浮队列按钮 - 使用Teleport将其移动到body下，确保最高层级 -->
    <Teleport to="body">
      <div 
        v-if="hasFiles && !showQueue" 
        class="floating-queue-button" 
        @mousedown.stop.prevent="openFloatingQueue"
        @click.stop.prevent="openFloatingQueue"
      >
        <NBadge :value="uploadingCount > 0 ? uploadingCount : undefined" :processing="isUploading">
          <NButton circle type="primary">
            <template #icon>
              <NIcon>
                <cloud-upload-outline />
              </NIcon>
            </template>
          </NButton>
        </NBadge>
        <div v-if="isUploading" class="upload-indicator">
          <div class="upload-indicator-text">{{ $t('Uploading') }}</div>
          <NProgress 
            :percentage="overallProgress" 
            :show-indicator="false" 
            processing
            :height="4"
          />
        </div>
      </div>
    </Teleport>

    <!-- 图片编辑组件 -->
    <ImageEditor
      v-model:visible="showEditor" 
      :image-src="currentEditingFile?.objectUrl || ''" 
      @cancel="cancelEdit" 
      @confirm="handleEditorConfirm"
    />

    <!-- 全局设置模态框 -->
    <NModal
      v-model:show="globalFormVisible"
      preset="card"
      style="width: 90%; max-width: 600px;"
      :title="$t('Upload Global Settings')"
      :mask-closable="false"
    >
      <NForm
        ref="formRef"
        :model="globalForm"
        label-placement="left"
        label-width="auto"
        require-mark-placement="right-hanging"
      >
        <NFormItem :label="$t('Storage Location')" path="storage_id">
          <NSelect
            v-model:value="globalForm.storage_id"
            :options="storages"
            :placeholder="$t('Please select storage location')"
            label-field="name"
            value-field="id"
            filterable
          />
        </NFormItem>
        <NFormItem :label="$t('Album')" path="album_id" v-if="userStore.isLoggedIn">
          <NSelect
            v-model:value="globalForm.album_id"
            :options="albums"
            :placeholder="$t('Please select album')"
            label-field="name"
            value-field="id"
            filterable
            clearable
          />
        </NFormItem>
        <NFormItem :label="$t('Expiration Time')" path="expired_at">
          <NDatePicker
            v-model:formatted-value="globalForm.expired_at"
            type="datetime"
            :placeholder="$t('Select expiration time')"
            :is-date-disabled="(timestamp: number) => timestamp < Date.now()"
            value-format="yyyy-MM-dd HH:mm:ss"
            clearable
            style="width: 100%"
          />
        </NFormItem>
        <NFormItem :label="$t('Description')" path="intro">
          <NInput 
            v-model:value="globalForm.intro"
            type="textarea"
            :placeholder="$t('Please enter description')"
            resizable
          />
        </NFormItem>
        <NFormItem :label="$t('Tags')" path="tags[]">
          <NDynamicTags v-model:value="globalForm['tags[]']" />
        </NFormItem>
        <NFormItem v-if="configStore.group?.group?.options?.allow_public_upload" :label="$t('Is Public')" path="is_public">
          <NSwitch
            v-model:value="globalForm.is_public"
          />
        </NFormItem>
      </NForm>
      <div class="flex justify-end mt-4">
        <NButton @click="globalFormVisible = false">{{ $t('Cancel') }}</NButton>
        <NButton type="primary" class="ml-2" @click="confirmGlobalForm">{{ $t('Confirm') }}</NButton>
      </div>
    </NModal>

    <!-- 文件设置模态框 -->
    <NModal
      v-model:show="fileFormVisible"
      preset="card"
      style="width: 90%; max-width: 600px;"
      :title="$t('File Settings')"
      :mask-closable="false"
    >
      <NForm
        ref="fileFormRef"
        :model="fileForm"
        label-placement="left"
        label-width="auto"
        require-mark-placement="right-hanging"
      >
        <NFormItem 
          v-if="currentFileIndex !== null && fileQueue[currentFileIndex]?.status === 'success'"
          :label="$t('Custom Name')" 
          path="name"
        >
          <NInput 
            v-model:value="fileForm.name" 
            :placeholder="$t('Please enter custom name')"
          />
        </NFormItem>
        
        <NFormItem 
          v-if="currentFileIndex !== null && fileQueue[currentFileIndex]?.status === 'success'"
          :label="$t('Description')" 
          path="intro"
        >
          <NInput 
            v-model:value="fileForm.intro"
            type="textarea"
            :placeholder="$t('Please enter description')"
            resizable
          />
        </NFormItem>
        
        <NFormItem 
          v-if="currentFileIndex === null || fileQueue[currentFileIndex]?.status !== 'success'"
          :label="$t('Storage Location')" 
          path="storage_id"
        >
          <NSelect
            v-model:value="fileForm.storage_id"
            :options="storages"
            :placeholder="$t('Please select storage location')"
            label-field="name"
            value-field="id"
            filterable
          />
        </NFormItem>
        
        <NFormItem 
          v-if="userStore.isLoggedIn && (currentFileIndex === null || fileQueue[currentFileIndex]?.status !== 'success')"
          :label="$t('Album')" 
          path="album_id"
        >
          <NSelect
            v-model:value="fileForm.album_id"
            :options="albums"
            :placeholder="$t('Please select album')"
            label-field="name"
            value-field="id"
            filterable
            clearable
          />
        </NFormItem>
        
        <NFormItem 
          v-if="currentFileIndex === null || fileQueue[currentFileIndex]?.status !== 'success'"
          :label="$t('Expiration Time')" 
          path="expired_at"
        >
          <NDatePicker
            v-model:formatted-value="fileForm.expired_at"
            type="datetime"
            :placeholder="$t('Select expiration time')"
            :is-date-disabled="(timestamp: number) => timestamp < Date.now()"
            value-format="yyyy-MM-dd HH:mm:ss"
            clearable
            style="width: 100%"
          />
        </NFormItem>
        
        <NFormItem 
          v-if="currentFileIndex === null || fileQueue[currentFileIndex]?.status !== 'success'"
          :label="$t('Description')" 
          path="intro"
        >
          <NInput 
            v-model:value="fileForm.intro"
            type="textarea"
            :placeholder="$t('Please enter description')"
            resizable
          />
        </NFormItem>
        
        <NFormItem :label="$t('Tags')" path="tags[]">
          <NDynamicTags v-model:value="fileForm['tags[]']" />
        </NFormItem>
        <NFormItem v-if="configStore.group?.group?.options?.allow_public_upload" :label="$t('Is Public')" path="is_public">
          <NSwitch
            v-model:value="fileForm.is_public"
          />
        </NFormItem>
      </NForm>
      <div class="flex justify-end mt-4">
        <NButton @click="fileFormVisible = false">{{ $t('Cancel') }}</NButton>
        <NButton type="primary" class="ml-2" @click="confirmFileForm">{{ $t('Confirm') }}</NButton>
      </div>
    </NModal>

    <!-- 添加嵌入代码模态框 -->
    <NModal
      v-model:show="embedCodesVisible"
      preset="card"
      style="width: 90%; max-width: 600px;"
      :title="$t('Embed Codes')"
    >
      <div v-if="currentEmbedFile">
        <div class="mb-4">
          <p class="text-sm text-gray-500 mb-2">{{ $t('Image') }}: {{ currentEmbedFile.file.name }}</p>
          <NImage
            v-if="currentEmbedFile.response && currentEmbedFile.response.data && currentEmbedFile.response.data.public_url"
            :src="currentEmbedFile.response.data.public_url"
            object-fit="contain"
            :width="150"
            class="rounded mb-3"
          />
        </div>

        <NTabs type="line">
          <NTabPane name="html" :tab="$t('HTML')">
            <NInputGroup>
              <NInput
                :value="getEmbedCode('html')"
                readonly
                type="textarea"
              />
              <NButton
                type="primary"
                ghost
                @click="copyText(getEmbedCode('html'))"
              >
                {{ $t('Copy') }}
              </NButton>
            </NInputGroup>
          </NTabPane>
          
          <NTabPane name="markdown" :tab="$t('Markdown')">
            <NInputGroup>
              <NInput
                :value="getEmbedCode('markdown')"
                readonly
                type="textarea"
              />
              <NButton
                type="primary"
                ghost
                @click="copyText(getEmbedCode('markdown'))"
              >
                {{ $t('Copy') }}
              </NButton>
            </NInputGroup>
          </NTabPane>
          
          <NTabPane name="markdown_with_link" :tab="$t('Markdown with Link')">
            <NInputGroup>
              <NInput
                :value="getEmbedCode('markdown_with_link')"
                readonly
                type="textarea"
              />
              <NButton
                type="primary"
                ghost
                @click="copyText(getEmbedCode('markdown_with_link'))"
              >
                {{ $t('Copy') }}
              </NButton>
            </NInputGroup>
          </NTabPane>
          
          <NTabPane name="bbcode" :tab="$t('BBCode')">
            <NInputGroup>
              <NInput
                :value="getEmbedCode('bbcode')"
                readonly
                type="textarea"
              />
              <NButton
                type="primary"
                ghost
                @click="copyText(getEmbedCode('bbcode'))"
              >
                {{ $t('Copy') }}
              </NButton>
            </NInputGroup>
          </NTabPane>
          
          <NTabPane name="url" :tab="$t('URL')">
            <NInputGroup>
              <NInput
                :value="getEmbedCode('url')"
                readonly
              />
              <NButton
                type="primary"
                ghost
                @click="copyText(getEmbedCode('url'))"
              >
                {{ $t('Copy') }}
              </NButton>
            </NInputGroup>
          </NTabPane>
        </NTabs>
      </div>
      
      <div class="flex justify-end mt-4">
        <NButton @click="embedCodesVisible = false">{{ $t('Close') }}</NButton>
      </div>
    </NModal>

    <!-- 错误详情模态框 -->
    <NModal
      v-model:show="errorModalVisible"
      preset="dialog"
      :title="$t('Upload Error Details')"
      :close-on-esc="true"
      style="width: 90%; max-width: 600px;"
    >
      <div class="error-details-content">
        <div class="text-red-500 mb-2">{{ $t('Error Message') }}:</div>
        <div class="bg-gray-100 dark:bg-gray-800 p-3 rounded overflow-auto max-h-80 whitespace-pre-wrap break-all text-sm">
          {{ currentErrorMessage }}
        </div>
      </div>
    </NModal>
  </div>
</template>

<script lang="ts" setup>
// Vue
import { ref, computed, onBeforeUnmount, onMounted, Teleport, watch } from 'vue'

// Components
import ImageEditor from '../ImageEditor/ImageEditor.vue'

// Naive UI
import { 
  NDrawer, 
  NDrawerContent, 
  NButton, 
  NProgress, 
  NScrollbar, 
  NModal, 
  NIcon,
  NTooltip,
  NForm,
  NFormItem,
  NSelect,
  NDynamicTags,
  NSwitch,
  NDatePicker,
  NBadge,
  NInput,
  NInputGroup,
  NTabs,
  NTabPane,
  NImage,
  NText,
  NButtonGroup,
  NDropdown,
  useMessage,
  type FormInst
} from 'naive-ui'
import { 
  ImageOutline, 
  CloseCircleOutline, 
  TrashOutline, 
  CloudUploadOutline,
  PencilOutline as EditOutline,
  TimeOutline,
  SettingsOutline,
  CopyOutline,
  CodeOutline,
  FolderOutline,
  DownloadOutline,
  ChevronDownOutline
} from '@vicons/ionicons5'
// Router and i18n
import { useI18n } from 'vue-i18n'

// API
import { getUserAlbums, putUserPhotosUpdate } from '@/api'
import axios from 'axios'
import { v4 as uuidv4 } from 'uuid'

// Stores
import { useDeviceStore } from '@/stores/device'
import { useUserStore } from '@/stores/user'
import { useConfigStore } from '@/stores/config'
import { useUploadQueueStore, type UploadFile } from '@/stores/uploadQueue'

// Utils
import pasteService from '@/utils/pasteService'
import dragDropService from '@/utils/dragDropService'
import numberUtils from '@/utils/number'

const props = defineProps({
  endpoint: { type: String, default: `${import.meta.env.VITE_APP_API_URL}/upload` },
  maxFileSize: { type: Number, default: 5242880 },
  minFileSize: { type: Number, default: 0 },
  maxTotalFileSize: { type: Number, default: 0 },
  maxNumberOfFiles: { type: Number, default: 0 },
  minNumberOfFiles: { type: Number, default: 0 },
  allowedFileTypes: { type: Array, default: () => ['.jpg', '.jpeg', '.png', '.gif', '.bmp', '.webp', '.tif'] },
  concurrency: { type: Number, default: 3 },
  formData: { type: Object, default: () => ({}) },
  headers: { type: Object, default: () => ({}) },
  tip: { type: String, default: '' },
  defaultStorage: { type: String, default: '' },
  continueQueue: { type: Boolean, default: true }
})

// 定义事件
const emit = defineEmits(['upload-success', 'upload-error', 'upload-progress', 'queue-change'])

// Stores and composables
const deviceStore = useDeviceStore()
const userStore = useUserStore()
const configStore = useConfigStore()
const uploadQueueStore = useUploadQueueStore()
const message = useMessage()
const i18n = useI18n()

// ===== Refs =====

// Template refs
const fileInputRef = ref<HTMLInputElement | null>(null)
const formRef = ref<FormInst | null>(null)
const fileFormRef = ref<FormInst | null>(null)

// ===== Computed Properties =====

// Queue related
const showQueue = computed({
  get: () => uploadQueueStore.showQueue,
  set: (value) => uploadQueueStore.showQueue = value
})
const queueWidth = computed(() => deviceStore.isMobile ? '100%' : '450px')
const fileQueue = computed(() => uploadQueueStore.fileQueue)
const hasFiles = computed(() => uploadQueueStore.hasFiles())
const isUploading = computed(() => uploadQueueStore.isUploading())
const uploadingCount = computed(() => uploadQueueStore.uploadingCount())
const overallProgress = computed(() => uploadQueueStore.overallProgress())
const hasUploadedFiles = computed(() => fileQueue.value.some(file => file.status === 'success'))
const successCount = computed(() => fileQueue.value.filter(f => f.status === 'success').length)

// Copy format
const copyFormat = ref<string>('url')
const copyFormatOptions = [
  { label: 'URL', key: 'url' },
  { label: 'HTML', key: 'html' },
  { label: 'Markdown', key: 'markdown' },
  { label: 'Markdown with Link', key: 'markdown_with_link' },
  { label: 'BBCode', key: 'bbcode' }
]
const copyFormatLabel = computed(() => copyFormatOptions.find(o => o.key === copyFormat.value)?.label || 'URL')

// ===== Reactive Variables =====

// Upload related
const uploadCancelTokens = ref<Record<string, any>>({})

// Remote download
const showRemoteDownload = ref(false)
const remoteUrls = ref('')
const isDownloading = ref(false)
const downloadStatus = ref<Array<{url: string, status: 'pending' | 'downloading' | 'success' | 'error', error?: string}>>([])
const downloadCancelTokens = ref<Record<string, any>>({})

// Image editing
const showEditor = ref(false)
const currentEditingIndex = ref<number | null>(null)
const currentEditingFile = ref<UploadFile | null>(null)
const selectedAspectRatio = ref<string>('free')


// 表单相关
const globalFormVisible = ref(false)
const fileFormVisible = ref(false)
const currentFileIndex = ref<number | null>(null)
const embedCodesVisible = ref(false)
const currentEmbedFile = ref<UploadFile | null>(null)
const errorModalVisible = ref(false)
const currentErrorMessage = ref('')

// 存储策略和相册
const storages = computed(() => configStore.group?.storages || [])
const albums = ref<any>([])

// 文件列表容器样式计算
const filesContainerStyle = computed(() => {
  const baseHeight = deviceStore.isMobile ? '80vh' : '100vh'
  const baseOffset = deviceStore.isMobile ? 160 : 190
  const remoteDownloadOffset = showRemoteDownload.value ? (deviceStore.isMobile ? 120 : 160) : 0
  const totalOffset = baseOffset + remoteDownloadOffset
  
  return {
    height: deviceStore.isMobile 
      ? `calc(${baseHeight} - ${totalOffset}px)` 
      : `calc(${baseHeight} - ${totalOffset}px)`
  }
})

// Forms
const getInitialStorageId = () => {
  if (props.defaultStorage) return props.defaultStorage
  const userDefaultStorageId = (userStore.profile?.options as any)?.default_storage_id
  if (userDefaultStorageId) {
    const storages = configStore.group?.storages || []
    const storageExists = storages.some(s => s.id === userDefaultStorageId)
    if (storageExists) return userDefaultStorageId
  }
  const storages = configStore.group?.storages || []
  return storages.length > 0 ? storages[0].id : null
}

const globalForm = ref<any>({
  storage_id: getInitialStorageId(),
  album_id: null,
  expired_at: null,
  intro: '',
  'tags[]': [],
  is_public: false
})

const fileForm = ref<any>(createDefaultFormData())

// Lifecycle
onMounted(async () => {
  await fetchUserAlbums()
  
  // 绑定粘贴和拖放事件
  if (typeof window !== 'undefined') {
    pasteService.register(handlePaste)
    dragDropService.register(handleDragDrop)
  }
})

onBeforeUnmount(() => {
  if (typeof window !== 'undefined') {
    pasteService.unregister()
    dragDropService.unregister()
  }
  
  // 清理对象URL
  fileQueue.value.forEach(file => {
    if (file.objectUrl) {
      URL.revokeObjectURL(file.objectUrl)
    }
  })
})

// Watchers
watch(() => userStore.profile?.options, () => {
  const newStorageId = getInitialStorageId()
  globalForm.value.storage_id = newStorageId
  fileForm.value.storage_id = newStorageId
})

// 监听用户登录状态变化，获取相册列表
watch(() => userStore.isLoggedIn, (isLoggedIn) => {
  if (isLoggedIn && albums.value.length === 0) {
    fetchUserAlbums()
  }
})

watch(() => configStore.group?.storages, () => {
  const currentStorageId = globalForm.value.storage_id
  if (currentStorageId) {
    const storages = configStore.group?.storages || []
    const storageExists = storages.some(s => s.id === currentStorageId)
    if (!storageExists) {
      const newStorageId = getInitialStorageId()
      globalForm.value.storage_id = newStorageId
      fileForm.value.storage_id = newStorageId
    }
  }
})

// ===== 表单数据处理辅助函数 =====

/**
 * 创建默认的表单数据结构
 */
function createDefaultFormData() {
  return {
    name: '',
    storage_id: getInitialStorageId(),
    album_id: null,
    expired_at: null,
    intro: '',
    'tags[]': [],
    is_public: false
  }
}

/**
 * 从服务器响应中解析标签数组
 */
function parseTagsFromResponse(tags: any): string[] {
  if (!tags || !Array.isArray(tags)) return []
  
  return tags.map((tag: any) => {
    if (typeof tag === 'string') return tag
    if (tag && typeof tag === 'object' && tag.name) return tag.name
    return null
  }).filter((tag: any) => tag !== null)
}

/**
 * 清理标签数组，过滤无效值
 */
function sanitizeTags(tags: any): string[] {
  if (!Array.isArray(tags)) return []
  return tags.filter((tag: any) => tag !== null && tag !== undefined && tag !== '')
}

/**
 * 获取文件的表单数据
 * 数据优先级：服务器数据 > 表单数据 > 默认值
 */
function getFileFormData(file: UploadFile): Record<string, any> {
  const serverData = file.response?.data || {}
  const formData = file.formData || {}
  
  // 处理标签数据，优先使用服务器数据，如果没有或为空则使用表单数据
  let tags: string[] = []
  if (serverData.tags && Array.isArray(serverData.tags) && serverData.tags.length > 0) {
    tags = parseTagsFromResponse(serverData.tags)
  } else if (formData['tags[]'] && Array.isArray(formData['tags[]']) && formData['tags[]'].length > 0) {
    tags = sanitizeTags(formData['tags[]'])
  }
  
  return {
    name: serverData.name || formData.name || file.file.name,
    storage_id: serverData.storage_id || formData.storage_id || getInitialStorageId(),
    album_id: serverData.album_id || formData.album_id || null,
    expired_at: serverData.expired_at || formData.expired_at || null,
    intro: serverData.intro !== undefined ? serverData.intro : (formData.intro || ''),
    'tags[]': tags,
    is_public: serverData.is_public !== undefined ? Boolean(serverData.is_public) : 
               (formData.is_public !== undefined ? Boolean(formData.is_public) : false)
  }
}

/**
 * 更新文件数据，同时更新服务器数据和表单数据，保持一致性
 */
function updateFileData(file: UploadFile, newData: Record<string, any>) {
  if (file.response?.data) {
    file.response.data = {
      ...file.response.data,
      ...newData,
      tags: newData.tags ? newData.tags.map((tag: string) => ({ name: tag })) : file.response.data.tags
    }
  }
  
  file.formData = {
    ...file.formData,
    ...newData,
    'tags[]': newData.tags || newData['tags[]'] || file.formData?.['tags[]'] || []
  }
}

// ===== 主要方法 =====

// Album management
async function fetchUserAlbums() {
  if (!userStore.isLoggedIn) return
  
  try {
    const response = await getUserAlbums({
      query: {
        page: 1,
        per_page: 100
      }
    })
    const albumsData = response.data?.data?.data || response.data?.data || response.data || []
    albums.value = Array.isArray(albumsData) ? albumsData : []
  } catch (error) {
    albums.value = []
  }
}

function selectFiles() {
  fileInputRef.value?.click()
}

function handleFileSelect(event: Event) {
  const input = event.target as HTMLInputElement
  if (!input.files || input.files.length === 0) return

  const files = Array.from(input.files)
  input.value = ''
  
  processFiles(files)
}

function processFiles(files: File[]) {
  // 验证文件类型
  const invalidFiles = files.filter(file => {
    const ext = '.' + file.name.split('.').pop()?.toLowerCase()
    return !props.allowedFileTypes.includes(ext)
  })

  if (invalidFiles.length > 0) {
    message.error(`不支持的文件类型: ${invalidFiles.map(f => f.name).join(', ')}`)
    return
  }

  const validFiles = files.filter(file => !invalidFiles.includes(file))
  if (validFiles.length === 0) return

  const uploadFiles: UploadFile[] = []
  
  validFiles.forEach(file => {
    if (props.maxFileSize > 0 && file.size > props.maxFileSize) {
      message.error(`文件 ${file.name} 大小超过限制 ${numberUtils.fileSize(props.maxFileSize)}`)
      return
    }

    if (props.minFileSize > 0 && file.size < props.minFileSize) {
      message.error(`文件 ${file.name} 大小低于最小限制 ${numberUtils.fileSize(props.minFileSize)}`)
      return
    }

    const objectUrl = URL.createObjectURL(file)
    const uploadFile: UploadFile = {
      id: uuidv4(),
      file,
      objectUrl,
      thumbnail: null,
      status: 'pending',
      progress: 0,
      error: null,
      response: null,
      formData: {}
    }

    createThumbnail(uploadFile)
    uploadFiles.push(uploadFile)
  })

  // 添加到队列
  uploadQueueStore.addFiles(uploadFiles)
  uploadQueueStore.showQueue = true
  
  emit('queue-change', fileQueue.value)
}

function createThumbnail(file: UploadFile) {
  const img = new Image()
  img.onload = () => {
    const canvas = document.createElement('canvas')
    const ctx = canvas.getContext('2d')
    
    const MAX_WIDTH = 160
    const MAX_HEIGHT = 160
    let width = img.width
    let height = img.height
    
    if (width > height) {
      if (width > MAX_WIDTH) {
        height *= MAX_WIDTH / width
        width = MAX_WIDTH
      }
    } else {
      if (height > MAX_HEIGHT) {
        width *= MAX_HEIGHT / height
        height = MAX_HEIGHT
      }
    }
    
    canvas.width = width
    canvas.height = height
    
    if (ctx) {
      ctx.drawImage(img, 0, 0, width, height)
      file.thumbnail = canvas.toDataURL('image/jpeg')
      
      // 使用专门的方法更新缩略图，确保视图更新
      uploadQueueStore.updateFileThumbnail(file.id, file.thumbnail)
    }
  }
  
  img.onerror = () => {
    // 缩略图生成失败，不打印错误信息
  }
  
  img.src = file.objectUrl
}

function removeFile(index: number) {
  const file = fileQueue.value[index]
  if (file.status === 'uploading') {
    cancelUpload(index)
  }
  
  if (file.objectUrl) {
    URL.revokeObjectURL(file.objectUrl)
  }
  
  uploadQueueStore.removeFile(file.id)
  emit('queue-change', fileQueue.value)
}

function removeAll() {
  fileQueue.value.forEach(file => {
    if (file.status === 'uploading') {
      const token = uploadCancelTokens.value[file.id]
      if (token) {
        token.cancel('用户取消上传')
        delete uploadCancelTokens.value[file.id]
      }
    }
    if (file.objectUrl) {
      URL.revokeObjectURL(file.objectUrl)
    }
  })
  
  uploadQueueStore.clearQueue()
  emit('queue-change', fileQueue.value)
}

// 检查并重新创建无效的blob URL
async function ensureValidBlobUrl(file: UploadFile): Promise<string> {
  return new Promise((resolve) => {
    const img = new Image()
    
    img.onload = () => {
      resolve(file.objectUrl)
    }
    
    img.onerror = () => {
      if (file.objectUrl) {
        URL.revokeObjectURL(file.objectUrl)
      }
      const newObjectUrl = URL.createObjectURL(file.file)
      file.objectUrl = newObjectUrl
      
      const queueIndex = fileQueue.value.findIndex(f => f.id === file.id)
      if (queueIndex !== -1) {
        fileQueue.value[queueIndex].objectUrl = newObjectUrl
        createThumbnail(fileQueue.value[queueIndex])
      }
      
      resolve(newObjectUrl)
    }
    
    img.src = file.objectUrl
  })
}

async function editImage(index: number) {
  currentEditingIndex.value = index
  const originalFile = fileQueue.value[index]
  
  // 确保blob URL有效
  const validObjectUrl = await ensureValidBlobUrl(originalFile)
  
  currentEditingFile.value = { 
    ...originalFile,
    objectUrl: validObjectUrl
  }
  showEditor.value = true
  
  selectedAspectRatio.value = 'free'
}

function cancelEdit() {
  showEditor.value = false
  currentEditingIndex.value = null
  currentEditingFile.value = null
}

// 处理ImageEditor确认事件
function handleEditorConfirm(result: { canvas: HTMLCanvasElement, filters: any }) {
  if (!result.canvas || !currentEditingFile.value || currentEditingIndex.value === null) return

  result.canvas.toBlob((blob) => {
    if (!blob || !currentEditingFile.value || currentEditingIndex.value === null) return

    const originalFileName = currentEditingFile.value.file.name
    const fileExt = originalFileName.split('.').pop() || 'jpg'
    const newFile = new File([blob], originalFileName, { type: `image/${fileExt}` })

    const index = currentEditingIndex.value
    const oldFile = fileQueue.value[index]
    const oldObjectUrl = oldFile.objectUrl

    const objectUrl = URL.createObjectURL(newFile)
    
    const updatedFile: UploadFile = {
      ...oldFile,
      file: newFile,
      objectUrl,
      thumbnail: null,
      status: 'pending',
      progress: 0,
      error: null,
      response: null
    }

    fileQueue.value[index] = updatedFile
    createThumbnail(updatedFile)
    
    showEditor.value = false
    currentEditingIndex.value = null
    currentEditingFile.value = null
    
    setTimeout(() => {
      if (oldObjectUrl) {
        URL.revokeObjectURL(oldObjectUrl)
      }
    }, 100)
    
    emit('queue-change', fileQueue.value)
  }, 'image/jpeg', 0.9)
}

function uploadFile(index: number, continueQueue = false) {
  const file = fileQueue.value[index]
  if (file.status === 'uploading') return

  uploadQueueStore.updateFileStatus(file.id, 'uploading', 0, null)

  const formData = new FormData()
  formData.append('file', file.file)

  // 合并表单数据
  const mergedData = prepareFormData(file)
  Object.entries(mergedData).forEach(([key, value]) => {
    if (value !== null && value !== undefined && value !== '') {
      if (Array.isArray(value)) {
        const appendKey = key.endsWith('[]') ? key : `${key}[]`
        value.forEach(item => formData.append(appendKey, item))
      } else {
        formData.append(key, value)
      }
    }
  })

  const cancelToken = axios.CancelToken.source()
  uploadCancelTokens.value[file.id] = cancelToken

  axios.post(props.endpoint, formData, {
    headers: {
      'Content-Type': 'multipart/form-data',
      ...props.headers
    },
    cancelToken: cancelToken.token,
    onUploadProgress: (progressEvent) => {
      if (progressEvent.total) {
        const percentCompleted = Math.round((progressEvent.loaded * 100) / progressEvent.total)
        uploadQueueStore.updateFileStatus(file.id, 'uploading', percentCompleted, null)
        emit('upload-progress', { file, progress: percentCompleted })
      }
    }
  })
  .then(response => {
    const responseData = response.data
    
    // 检查响应体中的status字段，而不仅仅依赖HTTP状态码
    if (responseData.status === 'error') {
      // 后端返回错误状态，作为失败处理
      const errorMessage = responseData.message || '上传失败'
      uploadQueueStore.updateFileStatus(file.id, 'error', 0, errorMessage)
      emit('upload-error', { file, error: errorMessage })
    } else {
      // 成功状态
      uploadQueueStore.updateFileStatus(file.id, 'success', 100, null, responseData)
      emit('upload-success', { file, response: responseData })
    }
    
    delete uploadCancelTokens.value[file.id]
    
    if (continueQueue) {
      processQueue()
    }
  })
  .catch(error => {
    delete uploadCancelTokens.value[file.id]
    
    if (axios.isCancel(error)) {
      uploadQueueStore.updateFileStatus(file.id, 'pending', 0, null)
      return
    }

    let errorMessage = '上传失败'
    if (error.response) {
      const responseData = error.response.data
      if (responseData.message) {
        errorMessage = responseData.message
      } else if (responseData.data && responseData.data.errors) {
        const firstErrorKey = Object.keys(responseData.data.errors)[0]
        const firstError = responseData.data.errors[firstErrorKey]
        errorMessage = Array.isArray(firstError) ? firstError[0] : firstError
      }
    } else if (error.message) {
      errorMessage = error.message
    }

    uploadQueueStore.updateFileStatus(file.id, 'error', 0, errorMessage)
    emit('upload-error', { file, error: errorMessage })
    
    if (continueQueue) {
      processQueue()
    }
  })
}

function prepareFormData(file: UploadFile): Record<string, any> {
  const baseFormData = { ...props.formData }
  const globalSettings = { ...globalForm.value }
  const fileSettings = file.formData || {}

  const mergedData = { ...baseFormData, ...globalSettings, ...fileSettings }
  
  // 转换is_public为API期望的格式
  if (mergedData.is_public !== undefined) {
    mergedData.is_public = mergedData.is_public ? 1 : 0
  }
  
  // 过滤空值
  Object.keys(mergedData).forEach(key => {
    if (mergedData[key] === null || mergedData[key] === undefined || mergedData[key] === '') {
      delete mergedData[key]
    }
  })

  return mergedData
}

function cancelUpload(index: number) {
  const file = fileQueue.value[index]
  const token = uploadCancelTokens.value[file.id]
  
  if (token) {
    token.cancel('用户取消上传')
    delete uploadCancelTokens.value[file.id]
  }
  
  uploadQueueStore.updateFileStatus(file.id, 'pending', 0, null)
}

function cancelAllUploads() {
  Object.values(uploadCancelTokens.value).forEach(token => {
    token.cancel('用户取消所有上传')
  })
  uploadCancelTokens.value = {}
  
  fileQueue.value.forEach((file) => {
    if (file.status === 'uploading') {
      uploadQueueStore.updateFileStatus(file.id, 'pending', 0, null)
    }
  })
}

function uploadAll() {
  const pendingFiles = fileQueue.value.filter(file => file.status === 'pending')
  
  if (pendingFiles.length === 0) {
    message.info('没有待上传的文件')
    return
  }

  const initialUploads = Math.min(props.concurrency, pendingFiles.length)
  
  for (let i = 0; i < initialUploads; i++) {
    const index = fileQueue.value.findIndex(file => file.status === 'pending')
    if (index !== -1) {
      uploadFile(index, true)
    }
  }
}

function processQueue() {
  if (uploadQueueStore.uploadingCount() >= props.concurrency) return
  
  const index = fileQueue.value.findIndex(file => file.status === 'pending')
  if (index !== -1) {
    uploadFile(index, true)
  }
}

function retryUpload(index: number) {
  const file = fileQueue.value[index]
  uploadQueueStore.updateFileStatus(file.id, 'pending', 0, null)
  uploadFile(index)
}

function openFloatingQueue(event: Event) {
  event.preventDefault()
  uploadQueueStore.showQueue = true
}

function copyImageUrl(file: UploadFile) {
  const url = file.response.data.public_url
  
  if (navigator.clipboard && navigator.clipboard.writeText) {
    navigator.clipboard.writeText(url).then(() => {
      message.success('链接已复制到剪贴板')
    }).catch(() => {
      fallbackCopyTextToClipboard(url)
    })
  } else {
    fallbackCopyTextToClipboard(url)
  }
}

function fallbackCopyTextToClipboard(text: string) {
  const textArea = document.createElement('textarea')
  textArea.value = text
  textArea.style.position = 'fixed'
  textArea.style.left = '-999999px'
  textArea.style.top = '-999999px'
  document.body.appendChild(textArea)
  textArea.focus()
  textArea.select()
  
  try {
    const successful = document.execCommand('copy')
    if (successful) {
      message.success('链接已复制到剪贴板')
    } else {
      message.error('复制失败')
    }
  } catch (err) {
    message.error('复制失败')
  } finally {
    document.body.removeChild(textArea)
  }
}


function showEmbedCodes(file: UploadFile) {
  currentEmbedFile.value = file
  embedCodesVisible.value = true
}

function showErrorDetails(errorMessage: string) {
  currentErrorMessage.value = errorMessage
  errorModalVisible.value = true
}

function openGlobalForm() {
  // 如果相册为空，尝试重新获取
  if (userStore.isLoggedIn && albums.value.length === 0) {
    fetchUserAlbums()
  }
  
  globalFormVisible.value = true
}

function confirmGlobalForm() {
  if (!formRef.value) return
  
  formRef.value.validate((errors) => {
    if (!errors) {
      // 应用全局设置到所有文件
      applyGlobalSettingsToAllFiles()
      globalFormVisible.value = false
      message.success('全局设置已保存并应用到未上传的文件')
    }
  })
}

/**
 * 将全局设置应用到所有未上传的文件
 */
function applyGlobalSettingsToAllFiles() {
  // 准备要应用的全局设置数据
  const globalSettings = {
    storage_id: globalForm.value.storage_id,
    album_id: globalForm.value.album_id,
    expired_at: globalForm.value.expired_at,
    intro: globalForm.value.intro,
    'tags[]': sanitizeTags(globalForm.value['tags[]']),
    is_public: globalForm.value.is_public
  }

  // 只应用到未上传成功的文件
  fileQueue.value.forEach(file => {
    if (file.status !== 'success') {
      // 未上传或上传失败的文件，更新其 formData
      file.formData = {
        ...file.formData,
        ...globalSettings
      }
    }
  })
}

function openFileForm(index: number) {
  // 如果相册为空，尝试重新获取
  if (userStore.isLoggedIn && albums.value.length === 0) {
    fetchUserAlbums()
  }
  
  currentFileIndex.value = index
  const file = fileQueue.value[index]
  
  // 使用统一的数据获取逻辑
  fileForm.value = getFileFormData(file)
  fileFormVisible.value = true
}

async function confirmFileForm() {
  if (!fileFormRef.value || currentFileIndex.value === null) return
  
  const index = currentFileIndex.value
  const file = fileQueue.value[index]
  
  if (file.status === 'success' && file.response?.data?.id) {
    // 已上传成功的文件，调用更新接口
    try {
      const updateData: any = {
        ids: [file.response.data.id],
        name: fileForm.value.name,
        album_id: fileForm.value.album_id || null,
        is_public: fileForm.value.is_public ? 1 : 0,
        intro: fileForm.value.intro || '',
        expired_at: fileForm.value.expired_at,
        tags: sanitizeTags(fileForm.value['tags[]'])
      }

      await putUserPhotosUpdate({ body: updateData })
      
      // 使用统一的数据更新函数
      updateFileData(file, {
        name: updateData.name,
        album_id: updateData.album_id,
        is_public: Boolean(updateData.is_public),
        intro: updateData.intro,
        expired_at: updateData.expired_at,
        tags: updateData.tags
      })
      
      message.success('文件信息已更新')
      fileFormVisible.value = false
    } catch (error: any) {
      message.error(error.response?.data?.message || '更新失败')
    }
  } else {
    // 未上传或上传失败的文件，保存表单数据
    file.formData = {
      name: fileForm.value.name,
      storage_id: fileForm.value.storage_id,
      album_id: fileForm.value.album_id,
      is_public: fileForm.value.is_public,
      intro: fileForm.value.intro || '',
      expired_at: fileForm.value.expired_at,
      'tags[]': sanitizeTags(fileForm.value['tags[]'])
    }
    
    message.success('文件设置已保存，将在上传时应用')
    fileFormVisible.value = false
  }
}

function handlePaste(event: Event) {
  const clipboardEvent = event as ClipboardEvent
  if (!clipboardEvent.clipboardData) return

  const items = clipboardEvent.clipboardData.items
  const files: File[] = []

  for (let i = 0; i < items.length; i++) {
    const item = items[i]
    
    if (item.type.indexOf('image') !== -1) {
      const file = item.getAsFile()
      if (file) {
        files.push(file)
      }
    }
  }

  if (files.length > 0) {
    processFiles(files)
  }
}

function handleDragDrop(files: FileList) {
  if (files.length === 0) return
  processFiles(Array.from(files))
}

// 根据格式生成单个文件的链接文本
function formatFileLink(file: UploadFile, format: string): string {
  const url = file.response.data.public_url
  const name = file.response.data.name || file.file.name
  switch (format) {
    case 'html':
      return `<img src="${url}" alt="${name}" />`
    case 'markdown':
      return `![${name}](${url})`
    case 'markdown_with_link':
      return `[![${name}](${url})](${url})`
    case 'bbcode':
      return `[img]${url}[/img]`
    case 'url':
    default:
      return url
  }
}

// 复制所有图片链接（指定格式）
function copyAllInFormat(format: string) {
  const uploadedFiles = fileQueue.value.filter(file => file.status === 'success')
  if (uploadedFiles.length === 0) {
    message.info('没有已上传的文件')
    return
  }

  const text = uploadedFiles.map(file => formatFileLink(file, format)).join('\n')
  copyText(text)
}

// 下拉选择格式后复制
function handleCopyFormatSelect(key: string) {
  copyFormat.value = key
  copyAllInFormat(key)
}

// 获取嵌入代码
function getEmbedCode(type: string): string {
  if (!currentEmbedFile.value || !currentEmbedFile.value.response || !currentEmbedFile.value.response.data) {
    return ''
  }
  
  const url = currentEmbedFile.value.response.data.public_url
  const name = currentEmbedFile.value.response.data.name || currentEmbedFile.value.file.name
  
  switch (type) {
    case 'html':
      return `<img src="${url}" alt="${name}" />`
    case 'markdown':
      return `![${name}](${url})`
    case 'markdown_with_link':
      return `[![${name}](${url})](${url})`
    case 'bbcode':
      return `[img]${url}[/img]`
    case 'url':
    default:
      return url
  }
}

// 复制文本到剪贴板
function copyText(text: string) {
  if (navigator.clipboard && navigator.clipboard.writeText) {
    navigator.clipboard.writeText(text).then(() => {
      message.success('复制成功')
    }).catch(() => {
      fallbackCopyTextToClipboard(text)
    })
  } else {
    fallbackCopyTextToClipboard(text)
  }
}

// 获取下载状态文本
function getStatusText(status: string): string {
  switch (status) {
    case 'pending':
      return i18n.t('Waiting')
    case 'downloading':
      return i18n.t('Downloading')
    case 'success':
      return i18n.t('Success')
    case 'error':
      return i18n.t('Failed')
    default:
      return ''
  }
}

// 获取下载状态颜色
function getStatusColor(status: string): string {
  switch (status) {
    case 'pending':
      return 'text-gray-500'
    case 'downloading':
      return 'text-blue-500'
    case 'success':
      return 'text-green-500'
    case 'error':
      return 'text-red-500'
    default:
      return 'text-gray-500'
  }
}

function startRemoteDownload() {
  if (!remoteUrls.value.trim()) {
    message.error(i18n.t('Please enter image URLs'))
    return
  }

  const urls = remoteUrls.value
    .split('\n')
    .map(url => url.trim())
    .filter(url => url.length > 0)

  if (urls.length === 0) {
    message.error(i18n.t('No valid URLs found'))
    return
  }

  isDownloading.value = true
  downloadStatus.value = urls.map(url => ({ url, status: 'pending' }))
  
  // 并发下载图片
  const downloadPromises = urls.map((url, index) => downloadRemoteImage(url, index))
  
  Promise.allSettled(downloadPromises).finally(() => {
    isDownloading.value = false
    Object.values(downloadCancelTokens.value).forEach(token => token.cancel())
    downloadCancelTokens.value = {}
  })
}

async function downloadRemoteImage(url: string, index: number) {
  downloadStatus.value[index].status = 'downloading'
  
  try {
    const cancelToken = axios.CancelToken.source()
    downloadCancelTokens.value[url] = cancelToken

    // 验证URL格式
    const urlPattern = /^https?:\/\/.+\.(jpg|jpeg|png|gif|bmp|webp|tif)(\?.*)?$/i
    if (!urlPattern.test(url)) {
      throw new Error('不支持的图片格式或无效的URL')
    }

    const response = await axios.get(url, {
      responseType: 'blob',
      timeout: 30000,
      cancelToken: cancelToken.token
    })

    // 生成文件名
    let filename = 'remote-image'
    try {
      const urlParts = new URL(url)
      filename = urlParts.pathname.split('/').pop() || 'remote-image'
      
      if (!filename.includes('.')) {
        const mimeType = response.data.type
        const extension = mimeType.split('/')[1] || 'jpg'
        filename += `.${extension}`
      }
    } catch {
      filename = 'remote-image.jpg'
    }

    const file = new File([response.data], filename, { type: response.data.type })
    
    if (file.size === 0) {
      throw new Error('文件大小为0，可能是无效的图片')
    }

    downloadStatus.value[index].status = 'success'
    
    // 添加到上传队列
    const objectUrl = URL.createObjectURL(file)
    const uploadFile: UploadFile = {
      id: uuidv4(),
      file,
      objectUrl,
      thumbnail: null,
      status: 'pending',
      progress: 0,
      error: null,
      response: null,
      formData: {}
    }

    createThumbnail(uploadFile)
    uploadQueueStore.addFiles([uploadFile])
    
    delete downloadCancelTokens.value[url]
  } catch (error: any) {
    delete downloadCancelTokens.value[url]
    
    if (axios.isCancel(error)) {
      downloadStatus.value[index].status = 'pending'
      return
    }

    downloadStatus.value[index] = {
      ...downloadStatus.value[index],
      status: 'error',
      error: error.message || '下载失败'
    }
  }
}

// 暴露方法供外部调用
defineExpose({
  selectFiles,
  uploadAll,
  cancelAllUploads,
  removeAll: () => uploadQueueStore.clearQueue(),
  getFiles: () => fileQueue.value,
  showUploadQueue: () => { uploadQueueStore.showQueue = true },
  getUploadingCount: () => fileQueue.value.filter(file => file.status === 'uploading').length,
  isUploading: () => fileQueue.value.some(file => file.status === 'uploading')
})
</script>

<style scoped>
.image-uploader {
  position: relative;
}

.upload-queue-drawer :deep(.n-drawer-content) {
  padding: 16px;
}

.files-container {
  overflow: hidden;
}

/* 悬浮队列按钮样式 */
.floating-queue-button {
  @apply fixed right-4 bottom-4 z-50 cursor-pointer transition-all duration-300 select-none;
  background: rgba(255, 255, 255, 0.9);
  border-radius: 50px;
  padding: 8px;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
  backdrop-filter: blur(10px);
  pointer-events: auto;
}

.upload-indicator {
  @apply mt-2 bg-black/60 dark:bg-white/20 text-white px-2 py-1 rounded-full text-xs whitespace-nowrap w-24 text-center;
}

.upload-indicator-text {
  @apply mb-1;
}

/* 移动端适配 */
@media (max-width: 768px) {
  .floating-queue-button {
    @apply right-2 bottom-24 top-auto;
  }
}

/* 为队列drawer增加层级 */
.upload-queue-drawer {
  z-index: 100000 !important;
}

/* 确保按钮内部元素也能接收点击事件 */
.floating-queue-button * {
  pointer-events: all !important;
}

/* 黑暗模式适配 */
.dark .floating-queue-button {
  background-color: rgba(50, 50, 50, 0.8) !important;
  box-shadow: 0 2px 10px rgba(0, 0, 0, 0.4) !important;
}

/* 悬浮效果 */
.floating-queue-button:hover {
  transform: translateY(-3px) !important;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.3) !important;
}

/* 为抽屉内的滚动区域增加自定义样式 */
:deep(.n-drawer-content-wrapper) {
  overflow: hidden !important;
}

:deep(.n-drawer-body.NScrollbar>.NScrollbar-container) {
  overflow: hidden !important;
}

/* 确保文件列表容器内的滚动条正常工作 */
.files-container :deep(.NScrollbar) {
  height: 100% !important;
}

.files-container :deep(.NScrollbar-container) {
  height: 100% !important;
}

.files-container :deep(.NScrollbar-content) {
  min-height: 100% !important;
}

/* 添加错误提示 tooltip 相关样式 */
:deep(.tooltip-content) {
  white-space: pre-wrap;
  word-break: break-all;
  font-size: 12px;
  line-height: 1.5;
  text-align: left;
}

</style>