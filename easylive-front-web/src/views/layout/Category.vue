<template>
  <div class="category" v-show="showType == 0">
    <router-link class="hot" to="/hot" target="_blank">
      <div class="iconfont icon-hot"></div>
      <div class="info">热门</div>
    </router-link>
    <div
      class="category-list"
      :style="{
        'grid-template-columns': `repeat(${proxy.rowCategoryCount}, 1fr)`,
      }"
    >
      <template v-for="(item, index) in categoryStore.categoryList.slice(0, showItemCount)" :key="item.categoryCode">
        <!-- 行数大于等于分类数-->
        <el-popover
          :width="187"
          trigger="hover"
          :show-arrow="false"
          :offset="5"
          :placement="index < rowCategoryCount ? 'top' : 'bottom'"
          v-if="item.children && item.children.length > 0"
        >
          <template #reference>
            <router-link
              :class="[
                'category-item',
                item.categoryCode == route.params.pCategoryCode ? 'active' : '',
              ]"
              :to="`/v/${item.categoryCode}`"
            >
              {{ item.categoryName }}
            </router-link>
          </template>
          <div class="child-list">
            <router-link
              class="child"
              v-for="sub in item.children"
              :key="sub.categoryCode"
              :title="sub.categoryName"
              :to="`/v/${item.categoryCode}/${sub.categoryCode}`"
            >
              {{ sub.categoryName }}
            </router-link>
          </div>
        </el-popover>
        <router-link
          :class="[
            'category-item',
            item.categoryCode == route.params.pCategoryCode ? 'active' : '',
          ]"
          v-else
          :to="`/v/${item.categoryCode}`"
        >
          {{ item.categoryName }}
        </router-link>
      </template>
      <!--行数 小于分类数，余数量展示更多-->
      <template
        v-if="categoryStore.categoryList.length > proxy.rowCategoryCount * 2"
      >
        <el-popover
          :width="187"
          trigger="hover"
          :show-arrow="false"
          :offset="5"
          placement="bottom-end"
        >
          <template #reference>
            <div class="category-item btn-category-more">
              更多
              <span class="iconfont icon-more"></span>
            </div>
          </template>
          <div class="child-list">
            <router-link
              class="child"
              v-for="item in categoryStore.categoryList.slice(
                proxy.rowCategoryCount * 2 - 1,
                categoryStore.categoryList.length
              )"
              :key="item.categoryCode"
              :to="`/v/${item.categoryCode}`"
              target="_blank"
            >
              {{ item.categoryName }}
            </router-link>
          </div>
        </el-popover>
      </template>
    </div>
  </div>
  <!--滚动固定在顶部-->
  <div
    :class="['category', mouseOver ? '' : 'category-out']"
    v-show="showType == 1"
  >
    <router-link class="hot hot-out" to="/hot" target="_blank">
      <div class="iconfont icon-hot"></div>
      <div class="info">热门</div>
    </router-link>
    <div
      class="category-list"
      :style="{
        'grid-template-columns': `repeat(${proxy.rowCategoryCount}, 1fr)`,
      }"
    >
      <template v-for="item in categoryStore.categoryList" :key="item.categoryCode">
        <router-link class="category-item" :to="`/v/${item.categoryCode}`">
          {{ item.categoryName }}
        </router-link>
      </template>
    </div>
    <div
      :class="['category-op iconfont', mouseOver ? 'icon-up' : 'icon-down']"
      v-show="categoryStore.categoryList.length > proxy.rowCategoryCount"
    ></div>
  </div>
</template>

<script setup>
import { useCategoryStore } from "@/stores/categoryStore.js";
const categoryStore = useCategoryStore();

import {
  ref,
  reactive,
  getCurrentInstance,
  nextTick,
  computed,
  provide,
  inject,
} from "vue";
import { useRoute, useRouter } from "vue-router";
const { proxy } = getCurrentInstance();
const router = useRouter();
const route = useRoute();

const props = defineProps({
  showType: {
    type: Number,
    default: 0,
  },
  mouseOver: {
    type: Boolean,
    default: false,
  },
});

const showItemCount = computed(() => {
  //总数量大于 行数*2 就去行数-1，增加更多按钮
  let count = categoryStore.categoryList.length;
  if (categoryStore.categoryList.length > proxy.rowCategoryCount * 2) {
    count = proxy.rowCategoryCount * 2 - 1;
  }
  return count;
});

const extendClass = computed(() => {
  if (props.showType == 0) {
    return "";
  }
  return props.mouseOver ? "" : "category-list-out";
});
</script>

<style lang="scss" scoped>
.category {
  display: flex;
  align-items: flex-start;
  .hot {
    text-align: center;
    margin-right: 40px;
    text-decoration: none;
    color: var(--text-primary);
    .icon-hot {
      width: 46px;
      height: 46px;
      background: var(--secondary);
      color: #fff;
      font-size: 20px;
      border-radius: 50%;
      display: flex;
      align-items: center;
      justify-content: center;
    }
    .info {
      margin-top: 8px;
      font-size: var(--font-size-base);
    }
  }
  .category-list {
    width: 100%;
    display: grid;
    grid-gap: 8px;
    .category-item {
      line-height: 30px;
      padding: 0px 5px;
      overflow: hidden;
      text-overflow: ellipsis;
      white-space: nowrap;
      letter-spacing: 1px;
      border: 1px solid var(--border);
      border-radius: var(--radius-md);
      background-color: var(--bg-secondary);
      color: var(--text-secondary);
      text-align: center;
      font-weight: 400;
      text-decoration: none;
      transition: all 0.3s ease;
      &:hover {
        background: var(--bg-tertiary);
        border-color: var(--primary-light);
        color: var(--primary);
        transform: translateY(-2px);
        box-shadow: var(--shadow);
      }
    }
    .active {
      background: var(--primary);
      color: white;
      border-color: var(--primary);
      &:hover {
        background: var(--primary-hover);
        border-color: var(--primary-hover);
      }
    }
    .btn-category-more {
      .iconfont {
        font-size: 12px;
      }
      .icon-up {
        display: none;
      }
    }
    //展示更多
    .category-more {
      margin-left: 5px;
    }
  }
  .category-op {
    float: right;
    margin-left: 5px;
    margin-top: 7px;
  }
  //鼠标移除只展示一行
  .hot-out {
    width: 80px;
    height: 30px;
    display: flex;
    align-items: center;
    .icon-hot {
      width: 30px;
      font-size: 25px;
      height: auto;
      background: none;
      color: var(--text-secondary);
    }
    .info {
      margin-top: 0px;
      font-size: var(--font-size-base);
      color: var(--text-secondary);
    }
  }
}

.category-out {
  overflow: hidden;
  height: 32px;
}

.child-list {
  display: flex;
  flex-wrap: wrap;
  .child {
    text-decoration: none;
    color: var(--text-secondary);
    padding: 5px;
    width: 80px;
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
    border-radius: var(--radius-sm);
    &:hover {
      background: var(--bg-tertiary);
      color: var(--primary);
    }
  }
}
</style>