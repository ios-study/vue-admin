<template>
  <div class="menu-2">
    <span class="the-tag green">menu-2</span>
  </div>
</template>
<script lang="ts" setup>
interface UserData {
  user?: {
    profile?: {
      age?: number;
    };
  };
}

// 修复了不严谨的判断，并增加了 TS 类型定义约束，避免 any 逃避类型检查
const testPrReview = (data?: UserData) => {
  const age = data?.user?.profile?.age;
  if (typeof age === 'number' && age > 18) {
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
