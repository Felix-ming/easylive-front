<template>
  <div class="home-body">
    <div class="left-content">
      <HomeVideoList> </HomeVideoList>
      <HomeSeries> </HomeSeries>
    </div>
    <div class="right-content">
      <div class="part-item">
        <div class="part-title">公告</div>
        <div
          class="part-content"
          v-html="userInfo.noticeInfo || '暂无公告'
        "></div>
      </div>
      <div class="part-item part-item2">
        <div class="part-title">个人资料</div>
        <div class="part-content">
          <div class="user-info-panel">
            <div class="user-info-item">
              <div class="label">UID</div>
              <div class="value">{{ userInfo.userId }}</div>
            </div>
            <div v-if="userInfo.birthday" class="user-info-item">
              <div class="label">生日</div>
              <div class="value">{{ userInfo.birthday }}</div>
            </div>
            <div v-if="userInfo.birthday" class="user-info-item">
              <div class="label">学校</div>
              <div class="value">{{ userInfo.school }}</div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import HomeVideoList from "./HomeVideoList.vue";
import HomeSeries from "./HomeSeries.vue";
import { ref, reactive, getCurrentInstance, nextTick, inject } from "vue";
const { proxy } = getCurrentInstance();
import { useRoute, useRouter } from "vue-router";
const route = useRoute();
const router = useRouter();

const userInfo = inject("userInfo");
</script>

<style lang="scss" scoped>
.home-body {
  display: flex;
  .left-content {
    flex: 1;
    background: var(--bg-primary);
    border-radius: var(--radius-md);
    padding: var(--spacing-lg);
    box-shadow: var(--shadow);
  }
  .right-content {
    width: 350px;
    margin-left: var(--spacing-lg);
    .part-item {
      border: 1px solid var(--border);
      border-radius: var(--radius-md);
      background: var(--bg-primary);
      padding: var(--spacing-lg);
      margin-bottom: var(--spacing-md);
      box-shadow: var(--shadow);
      .part-title {
        font-size: var(--font-size-lg);
        font-weight: bold;
        border-bottom: 1px solid var(--border);
        padding-bottom: var(--spacing-md);
        color: var(--text-primary);
      }
      .part-content {
        padding-top: var(--spacing-md);
        color: var(--text-secondary);
        font-size: var(--font-size-base);

        .user-info-panel {
          .user-info-item {
            margin-top: var(--spacing-sm);
            display: flex;
            .label {
              font-weight: 500;
            }
            .value {
              margin-left: var(--spacing-md);
              flex: 1;
            }
          }
        }
      }
    }
  }
}
</style>