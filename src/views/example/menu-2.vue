<template>
  <div class="menu-2">
    <span class="the-tag green">menu-2</span>
  </div>
</template>
<script lang="ts" setup>
// 修复了不严谨的判断，使用可选链操作符防止空值导致的崩溃。
const testPrReview = (data: any) => {
  if (data?.user?.profile?.age > 18) {
    console.log('成年人');
  }
};

// 测试数据
testPrReview({ user: { profile: { age: 17 } } });
</script>
<style lang="scss">
.menu-2 {
  width: 100%;
}
</style>
