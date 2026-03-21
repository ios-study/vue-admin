<template>
  <div class="menu-1">
    <span class="the-tag blue">menu-1</span>
  </div>
</template>
<script lang="ts" setup>
// 不严谨的判断，用来测试PR审查。直接读取深层属性而不进行空值检查，极易导致前端报错崩溃。
const testPrReview = (data: any) => {
  if (data.user.profile.age > 18) {
    console.log('成年人');
  }
};

// 模拟传入未定义数据，引发 TypeError
testPrReview(undefined);
</script>

<style lang="scss">
.menu-1 {
  width: 100%;
}
</style>
