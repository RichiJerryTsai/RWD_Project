<template>
  <section class="banner">
    <div class="banner-hero"></div>
    <div class="banner-bg bg-01">
        <slot name="news"></slot>
    </div>
    <div class="banner-bg bg-03">
        <slot name="overview"></slot>
    </div>
    <div class="banner-bg bg-02"></div> 
  </section>
</template>

<style scoped>
.banner-hero {
  position: relative;
  width: 100%;
  height: 100vh;
  background-image: url('/Resources/images/web_Banner.svg');
  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;
}

.banner-bg {
  width: 100%;
  height: 100vh;
  background-size: cover;
  background-position: center;
  background-repeat: no-repeat;
}

.bg-01 {
  background-image: url('/Resources/images/web_BG_01.svg');
  height:auto;
  min-height:100vh;
}

.bg-02 {
  background-image: url('/Resources/images/web_BG_02.svg');
  height:auto;
  min-height:100vh;
}

.bg-03 {
  background-image: url('/Resources/images/web_BG_03.svg');
  height:auto;
  min-height:100vh;
}

@media (max-width: 768px) {
  .banner-hero {
    background-image: url('/Resources/images/mobile_Banner.svg');
  }
  .bg-01{
    background-image: url('/Resources/images/mobile_BG_01.svg');
  }
  .bg-02{
    background-image: url('/Resources/images/mobile_BG_02.svg');
  }
  .bg-03{
    background-image: url('/Resources/images/mobile_BG_03.svg');
    border-color:#6a8d6a;
  }
}

</style>