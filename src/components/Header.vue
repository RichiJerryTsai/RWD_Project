<script setup>
import { ref, onMounted, onUnmounted } from "vue";

const isSticky = ref(false);

const handleScroll = () => {
  isSticky.value = window.scrollY > 80;
};

const NAV_ITEMS = [
  { id: "news", label: "最新消息" },
  { id: "overview", label: "計劃概述" },
  { id: "proposal", label: "提案與徵件" },
  { id: "results", label: "活動成果" },
];

const scrollTo = (id) => {
  const element = document.getElementById(id);
  if (element) {
    element.scrollIntoView({ behavior: "smooth", block: "start" });
  }
};

onMounted(() => window.addEventListener("scroll", handleScroll));
onUnmounted(() => window.removeEventListener("scroll", handleScroll));
</script>

<template>
  <header :class="['app-header', { sticky: isSticky }]">
    <div class="header-inner">
      <div class="logos">
        <a
          href="https://www.twrr.ndc.gov.tw/index"
          target="_blank"
          rel="noopener noreferrer"
        >
          <img
            src="/Resources/images/logo_地方創生.svg"
            alt="地方創生"
            class="logo-icon"
          />
        </a>
        <a
          href="https://www.ndc.gov.tw/index"
          target="_blank"
          rel="noopener noreferrer"
        >
          <img
            src="/Resources/images/logo_國家發展委員會.svg"
            alt="國家發展委員會"
            class="logo-icon"
          />
        </a>
      </div>

      <nav class="nav-menu">
        <button
          v-for="item in NAV_ITEMS"
          :key="item.id"
          class="nav-item"
          @click="scrollTo(item.id)"
        >
          {{ item.label }}
        </button>
      </nav>
    </div>
  </header>
</template>


<style scoped>
.app-header {
  position: fixed;
  top: 8px;
  left: 8px;
  right: 8px;
  width: auto;
  z-index: 100;
  background: #ffffff;
  border: 1px solid #e5e4e7;
  border-bottom: 1px solid #e5e7eb;
  transition: background 0.3s ease, box-shadow 0.3s ease;
}

.app-header.sticky {
  background: #ffffff;
  border-bottom: none;
}

.header-inner {
  max-width: 100%;
  margin: 0 auto;
  height: 64px;
  padding: 0 32px;
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.logos {
  display: flex;
  align-items: center;
  gap: 16px;
}

.logo-icon {
  height: 40px;
  width: auto;
}

.nav-menu {
  display: flex;
  align-items: center;
  gap: 4px;
}

.nav-item {
  padding: 8px 14px;
  font-size: 14px;
  color: #374151;
  background: none;
  border: none;
  border-radius: 6px;
  cursor: pointer;
  transition: background 0.15s ease, color 0.15s ease;
}

.nav-item:hover {
  background: #f3f4f6;
  color: #1a3a5c;
}

.app-header.sticky .nav-item {
  color: #374151;
}

.app-header.sticky .nav-item:hover {
  background: #ffffff1a;
  color: #374151;
}
</style>
