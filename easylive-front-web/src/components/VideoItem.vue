<template>
  <div ref="videoItemRef" :class="['video-item', layoutType == 1 ? 'video-item2' : '']"
    :style="{ 'margin-top': marginTop + 'px' }">
    <router-link :to="`/video/${data.videoId}`" target="_blank">
      <div class="cover">
        <Cover :source="data.videoCover"></Cover>
        <div class="shade">
          <div class="play-count" v-show="layoutType == 0">
            <div class="iconfont icon-play2">{{ data.playCount }}</div>
            <div class="iconfont icon-danmu">{{ data.danmuCount }}</div>
          </div>
          <div class="play-time">{{ data.playTime }}</div>
        </div>
      </div>
    </router-link>
    <div class="video-info">
      <!--高亮html展示-->
      <div class="title" v-html="data.videoName" @click="goToVideo"></div>
      <router-link class="user-name" :to="`/user/${data.userId}`" target="_blank">
        <span class="iconfont icon-upzhu">{{ data.nickName }} · </span>
        <span>{{ proxy.Utils.formatDate(data.createTime) }}</span>
      </router-link>
      <div class="play-count" v-show="layoutType == 1">
        <div class="iconfont icon-play2">{{ data.playCount }}</div>
        <div class="iconfont icon-danmu">{{ data.danmuCount }}</div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, reactive, getCurrentInstance, nextTick, onMounted } from 'vue'
import { useRouter } from 'vue-router'
const { proxy } = getCurrentInstance()
const router = useRouter()

const props = defineProps({
  //数据
  data: {
    type: Object,
    default: {},
  },
  //距离顶部距离
  marginTop: {
    type: Number,
    default: 0,
  },
  //布局类型 0:上下布局 1:左右布局
  layoutType: {
    type: Number,
    default: 0,
  },
})

const goToVideo = () => {
  router.push(`/video/${props.data.videoId}`)
}
</script>

<style lang="scss" scoped>
.video-item {
  width: 100%;
  overflow: hidden;
  border-radius: var(--radius-md);
  background: var(--bg-primary);
  box-shadow: var(--shadow);
  transition: all 0.3s ease;
  &:hover {
    transform: translateY(-5px);
    box-shadow: var(--shadow-hover);
  }
  .cover {
    cursor: pointer;
    position: relative;
    overflow: hidden;
    .image-style {
      width: 100%;
      height: 100%;
      overflow: hidden;
      border-radius: var(--radius-md) var(--radius-md) 0 0;
    }
    .shade {
      position: absolute;
      bottom: 0;
      left: 0;
      z-index: 1;
      box-sizing: border-box;
      padding: 8px 8px 6px;
      width: 100%;
      height: 38px;
      border-bottom-right-radius: var(--radius-md);
      border-bottom-left-radius: var(--radius-md);
      background-image: linear-gradient(
        180deg,
        rgba(0, 0, 0, 0) 0%,
        rgba(0, 0, 0, 0.8) 100%
      );
      color: #fff;
      opacity: 1;
      display: -webkit-flex;
      display: flex;
      align-items: center;
      justify-content: space-between;
      .play-count {
        display: flex;
        .iconfont {
          font-size: 13px;
          &::before {
            font-size: 16px;
            margin-right: 2px;
          }
        }
        .icon-danmu {
          margin-left: 15px;
        }
      }
    }
  }
  .video-info {
    cursor: pointer;
    padding: var(--spacing-md);
    .title {
      height: 40px;
      color: var(--text-primary);
      font-size: var(--font-size-base);
      margin-top: var(--spacing-sm);
      display: -webkit-box;
      overflow: hidden;
      -webkit-box-orient: vertical;
      text-overflow: -o-ellipsis-lastline;
      text-overflow: ellipsis;
      word-break: break-word !important;
      word-break: break-all;
      line-break: anywhere;
      -webkit-line-clamp: 2;
      cursor: pointer;
      font-weight: 500;
      &:hover {
        color: var(--primary);
      }
      :deep(.highlight) {
        color: var(--accent) !important;
      }
    }
    .user-name {
      margin-top: var(--spacing-sm);
      color: var(--text-light);
      font-size: var(--font-size-sm);
      cursor: pointer;
      text-decoration: none;
      &:hover {
        color: var(--primary);
      }
      .iconfont {
        &::before {
          font-size: 18px;
          margin-right: 3px;
          float: left;
        }
        font-size: var(--font-size-sm);
      }
    }
  }
}

.video-item2 {
  display: flex;
  border-radius: var(--radius-md);
  .cover {
    width: 190px;
    .shade {
      justify-content: end;
    }
  }
  .video-info {
    flex: 1;
    margin-left: var(--spacing-md);
    padding: var(--spacing-md) 0;
    .title {
      margin-top: 0px;
    }
    .play-count {
      display: flex;
      width: 100%;
      margin-top: 5px;
      color: var(--text-light);
      .iconfont {
        font-size: 14px;
        &::before {
          font-size: 16px;
          margin-right: 2px;
        }
      }
      .icon-danmu {
        margin-left: 15px;
      }
    }
  }
}
</style>