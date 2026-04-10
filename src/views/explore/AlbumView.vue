<script lang="ts" setup>
import { onMounted, ref } from 'vue'
import type { Ref } from 'vue'
import { NAvatar, NButton, useMessage } from 'naive-ui'
import { useRoute, useRouter } from 'vue-router'
import { getExploreAlbumsById, getExploreAlbumsByIdPhotos } from '@/api'
import { useConfigStore } from '@/stores/config'
import ExploreImage from '@/components/Explore/ExploreImage.vue'
import WaterfallLayout from '@/components/Common/WaterfallLayout.vue'
import Content from '@/components/Content.vue'
import Layout from '@/components/Layout.vue'
import Report from '@/components/Explore/Report.vue'
import app from '@/utils/app'

const route = useRoute()
const router = useRouter()
const message = useMessage()
const configStore = useConfigStore()

// 检查广场功能是否启用
if (configStore.configs && !configStore.configs?.app?.enable_explore) {
  router.replace('/404')
}

// 状态管理
const reportRef = ref<any>(null)
const album = ref<any>({})
const total = ref(0)
const photos: Ref<any[]> = ref([])
const q = ref('')
const page = ref(1)
const loading = ref(false)
const noMore = ref(false)

// 获取相册和照片数据
async function getData(query: any = {}) {
  if (loading.value || noMore.value) {
    return
  }
  
  loading.value = true

  try {
    // 获取相册信息
    const result = await getExploreAlbumsById({
      path: {
        id: Number(route.params.id)
      }
    })

    if (result.data?.status === 'error') {
      message.error(result.data?.message)
      loading.value = false
      return
    }

    album.value = result.data?.data

    // 获取相册照片
    const response = await getExploreAlbumsByIdPhotos({
      path: {
        id: Number(route.params.id),
      },
      query: {
        ...{ q: q.value, page: page.value, per_page: 20 },
        ...query,
      },
    })
    
    if (response.data?.status === 'error') {
      message.error(response.data?.message)
      loading.value = false
      return
    }

    const newData = response.data?.data.data || []
    photos.value.push(...newData)
    
    total.value = response.data?.data.meta.total || 0
    noMore.value = response.data?.data.meta.last_page === response.data?.data.meta.current_page
    
    // 只有成功加载数据后才递增页码
    if (newData.length > 0) {
      page.value++
    }
  } catch (error) {
    console.error('Error loading album photos:', error)
    message.error('加载失败，请重试。')
  } finally {
    loading.value = false
  }
}

// 滚动加载更多数据
function onScroll(event: Event) {
  const container = event.target as HTMLElement;
  const scrollTop = container.scrollTop;
  const clientHeight = container.clientHeight;
  const scrollHeight = container.scrollHeight;

  if (100 + scrollTop + clientHeight >= scrollHeight) {
    if (!loading.value && !noMore.value) {
      getData()
    }
  }
}


// 举报功能
function report() {
  reportRef.value?.open({
    path: {
      id: route.params.id
    }
  })
}

// 生命周期
onMounted(() => {
  getData()
})
</script>


<template>
  <Report ref="reportRef" type="album" />

  <Layout
    :toggle-header="false"
    :show-footer="true"
    :header-title="$t('Album Details')"
    :on-scroll="onScroll"
  >
    <Content>
      <div class="w-full">
        <div class="container mx-auto p-4 sm:p-8">
          <div class="flex flex-col sm:flex-row sm:justify-between mb-10 w-full">
            <div class="flex flex-col">
              <p class="text-2xl mb-4 font-bold">{{ album.name }}</p>
              <div class="flex items-center w-full">
                <NAvatar
                  class="shrink-0"
                  round
                  size="medium"
                  :src="app.getUserAvatar(album.user?.avatar_url)"
                />
                <div class="flex flex-col ml-2 w-full overflow-hidden">
                  {{ album.user?.name }}
                </div>
              </div>
              <p class="mt-4">{{ album.intro }}</p>
            </div>
            <div class="flex justify-end mt-2 sm:mt-0">
              <NButton secondary strong size="small" @click="report">{{ $t('Report') }}</NButton>
            </div>
          </div>

          <p class="my-4">{{ $t('Total {count} photos', {count: total}) }}</p>
        </div>

        <div style="padding-left: 6px; padding-right: 6px;">
          <WaterfallLayout
            :items="photos.map((photo: any) => ({ ...photo, id: photo.id }))"
            :column-width="200"
            :gap="6"
          >
            <template #default="{ item }">
              <ExploreImage :photo="item" />
            </template>
          </WaterfallLayout>
        </div>
      </div>
    </Content>
  </Layout>
</template>