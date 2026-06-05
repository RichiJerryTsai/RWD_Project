<template>
  <section class="overview-section" id="overview">
    <img src="/Resources/images/插畫_電線桿.svg" alt="" class="illust illust-left" />
    <img src="/Resources/images/插畫_小貓.svg" alt="" class="illust illust-right" />
    <div class="overview-container">
      <h2 class="overview-title">計劃概述</h2>
      <div class="overview-inner">
        <h3 class="overview-subtitle">我們正在尋找符合永續、公益、共好之計畫構想，能夠付諸實際行動的地方新能量！</h3>
        <div class="overview-text">
          <p>
            國家發展委員會整合各部會地方創生資源，協助地方政府、民間團體、青年團隊等推動地方創生事業，發展地方新經濟，點燃全國地方創生之動能。
            為加速落實推動地方創生工作，110年起於「前瞻基礎建設計畫」規劃辦理「加速推動地方創生計畫」，透過補助地方政府及民間團體推動創生事業，
            設置青年培力工作站，建立青年返鄉創生支持系統，並強化城鎮機能及環境整備等地方基礎建設，有助於促進地方產業發展，加速達成地方創生目標。
          </p>
          <p>
            在前述計畫基礎下，國家發展委員會進一步推動獎勵地方創生青年行動所需資金，並搭配專業輔導培力課程，幫助各地有意投入地方創生行動之青年團隊，
            將各種具實驗性或創新性的構想付諸行動，期望藉此培育更多種籽人才，蓄積未來地方創生、持續深耕發展的動力。
          </p>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.overview-section {
  position:relative;
  width: 100%;
  min-height: 100vh;
  padding: 80px 32px;
  z-index: 1;
}

.illust {
  position: absolute;
  pointer-events: none;
}

.illust-left {
  position: absolute;
  left: 5%;
  bottom: 40%;
  width: 20vw;
  z-index: 0;
}

.illust-right {
  position: absolute;
  right: 10%;
  bottom: 30%;
  width: 5vw;
  z-index: 0;
}

.overview-container {
  position: relative;
  max-width: 1200px;
  margin: 0 auto;
  z-index: 1;
}

.overview-title {
  color: #ffffff;
  display: inline-block;
  border-bottom: 2px solid #ffffff;
  padding-bottom: 8px;
  font-size: 32px;
  font-weight: 700;
  margin-bottom: 32px;
  text-align: left;
}

.overview-inner {
  position: relative;
  background: #ffffff;
  border-radius: 8px;
  padding: 40px 48px;
  z-index: 1;
}

.overview-subtitle {
  font-size: 18px;
  font-weight: 700;
  color: #6a8d6a;
  line-height: 1.8;
  margin-bottom: 24px;
  text-align: left;
}

.overview-text p {
  font-size: 16px;
  color: #374151;
  line-height: 2;
  margin-bottom: 16px;
  text-align: left;
}
</style>
