<template>
  <div class="commend-panel" ref="commendPanelRef">
    <div class="carousel-panel" :style="{
        width: carouselWidth + 'px',
        height: carouselWidth * 0.6 + 'px',
      }">
      <el-carousel :height="carouselWidth * 0.6 + 'px'" indicator-position="none" arrow="never" ref="elCarouselRef"
        @change="carouselChange">
        <el-carousel-item v-for="item in carouselVideoList" :key="item.videoId">
          <div class="roll-image">
            <router-link :to="`/video/${carouselVideoList[carouselIndex].videoId}`" target="_blank">
              <img :src="`${proxy.Api.sourcePath}${item.videoCover}`" />
            </router-link>
          </div>
        </el-carousel-item>
      </el-carousel>
      <div class="carousel-bottom" v-if="carouselVideoList.length > 0">
        <div class="name-op">
          <router-link class="video-name" :to="`/video/${carouselVideoList[carouselIndex].videoId}`"
            target="_blank">{{ carouselVideoList[carouselIndex].videoName }}</router-link>
          <div class="change-btn">
            <span class="iconfont icon-right" @click="preCarousel"></span>
            <span class="iconfont icon-left" @click="nextCarousel"></span>
          </div>
        </div>
        <div class="dtos">
          <div :class="['dto-item', carouselIndex == item - 1 ? 'active' : '']" v-for="item in carouselVideoList.length" :key="item"
            @click="setCarousel(item)"></div>
        </div>
      </div>
    </div>
    <div class="video-list">
      <VideoItem v-for="item in commendVideoList" :key="item.videoId" :data="item"></VideoItem>
    </div>
  </div>
  <VideoList></VideoList>
</template>

<script setup>
import { mitter } from '@/eventbus/eventBus.js'
import VideoList from '@/views/videoList/VideoList.vue'
import { useNavAction } from '@/stores/navActionStore'
const navActionStore = useNavAction()
import {
  ref,
  reactive,
  getCurrentInstance,
  nextTick,
  onMounted,
  provide,
  onUnmounted,
} from 'vue'
import { useRouter } from 'vue-router'
const { proxy } = getCurrentInstance()
const router = useRouter()

const commendPanelRef = ref()
const carouselWidth = ref()

const resetCarouselWidth = () => {
  let width =
    (document.documentElement.clientWidth - proxy.bodyPadding * 2 - 8) * 0.4218
  if (width < 400) {
    width = 400
  }
  carouselWidth.value = width
}

onMounted(() => {
  mitter.on('windowResize', () => {
    resetCarouselWidth()
  })

  resetCarouselWidth()
  navActionStore.setShowHeader(true)
  navActionStore.setFixedHeader(true)
  navActionStore.setFixedCategory(true)
  navActionStore.setShowCategory(true)
  navActionStore.setForceFixedHeader(false)
})

onUnmounted(() => {
  mitter.off('windowResize')
})

//轮播最多显示的视频数
const carouselMaxCount = proxy.carouselMaxCount
const carouselVideoList = ref([])
const commendVideoList = ref([])
const loadRecommendVideo = async () => {
  let result = await proxy.Request({
    url: proxy.Api.loadRecommendVideo,
  })
  if (!result) {
    return
  }
  const allCommendVideoList = result.data
  if (allCommendVideoList.length > carouselMaxCount) {
    carouselVideoList.value = allCommendVideoList.slice(0, carouselMaxCount)
    commendVideoList.value = allCommendVideoList.slice(
      carouselMaxCount,
      carouselMaxCount + 6
    )
  } else {
    carouselVideoList.value = allCommendVideoList
  }
}
loadRecommendVideo()

const carouselIndex = ref(0)
const carouselChange = (e) => {
  carouselIndex.value = e
}

const elCarouselRef = ref()
const preCarousel = () => {
  elCarouselRef.value.prev()
}

const nextCarousel = () => {
  elCarouselRef.value.next()
}

const setCarousel = (index) => {
  elCarouselRef.value.setActiveItem(index - 1 + '')
}
</script>

<style lang="scss" scoped>
.commend-panel {
  display: flex;
  margin-top: 20px;
  .carousel-panel {
    border-radius: var(--radius-lg);
    overflow: hidden;
    position: relative;
    box-shadow: var(--shadow);
    .roll-image {
      position: relative;
      background: var(--bg-tertiary);
      text-align: center;
      a {
        display: block;
      }
      img {
        max-width: 100%;
        transition: transform 0.3s ease;
        &:hover {
          transform: scale(1.05);
        }
      }
    }
    .carousel-bottom {
      position: absolute;
      bottom: 0px;
      width: 100%;
      height: 65px;
      background: rgba(0, 0, 0, 0.6);
      padding: 10px;
      .name-op {
        display: flex;
        justify-content: space-between;
        align-items: center;
        .video-name {
          flex: 1;
          color: #ffff;
          text-overflow: ellipsis;
          overflow: hidden;
          white-space: nowrap;
          text-decoration: none;
          display: inline-block;
          font-size: var(--font-size-lg);
        }
        .change-btn {
          margin-left: 10px;
          width: 60px;
          display: flex;
          justify-content: space-between;
          .iconfont {
            cursor: pointer;
            text-align: center;
            width: 25px;
            line-height: 25px;
            font-size: 20px;
            background-color: rgba(255, 255, 255, 0.1);
            border-radius: 50%;
            color: #fff;
            transition: all 0.3s ease;
            &:hover {
              background-color: var(--primary);
              transform: scale(1.1);
            }
          }
        }
      }
      .dtos {
        display: flex;
        margin-top: 5px;
        align-items: center;
        .dto-item {
          width: 10px;
          height: 10px;
          border-radius: 50%;
          background: #b0b0b0;
          cursor: pointer;
          margin-right: 10px;
          transition: all 0.3s ease;
        }
        .active {
          width: 15px;
          height: 15px;
          background: var(--primary);
        }
      }
    }
  }
  .video-list {
    margin-left: 20px;
    flex: 1;
    display: grid;
    grid-gap: 20px;
    grid-template-columns: repeat(3, 1fr);
  }
}
</style>