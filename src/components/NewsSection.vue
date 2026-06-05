<template>
  <section class="news-section" id="news">
    <div class="news-inner">
      <h2 class="news-title">最新消息</h2>

      <div class="news-grid">
        <div v-for="item in NEWS_ITEMS" :key="item.id" class="news-card">
          <div class="card-top">
            <span
              class="card-category"
              :style="getCategoryColor(item.category)"
            >
              {{ item.category }}
            </span>
            <span v-if="item.isPinned" class="card-pinned">
              <img
                src="/Resources/images/icon_置頂.svg"
                alt="置頂"
                class="pinned-icon"
              />
            </span>
            <span class="card-date">{{ item.date }}</span>
          </div>
          <p class="card-title">{{ item.title }}</p>
        </div>
      </div>

      <div class="news-more">
        <button class="more-btn">更多最新消息 +</button>
      </div>
    </div>
  </section>
</template>

<script setup>
const CATEGORY_COLORS = {
  重要公告: "#9A2D31",
  課程公告: "#669625",
  參訪公告: "#297EA7",
  媒合活動: "#7A58A2",
  市集公告: "#8D5E2F",
  發表會公告: "#C6790D",
};

const getCategoryColor = (category) => {
  const color = CATEGORY_COLORS[category] ?? "#888888";
  return {
    color: color,
    borderColor: color,
    backgroundColor: "transparent",
  };
};

const NEWS_ITEMS = [
  {
    id: 1,
    category: "重要公告",
    date: "2025-01-01",
    isPinned: true,
    title: "重要公告標題文字範例",
  },
  {
    id: 2,
    category: "課程公告",
    date: "2025-01-02",
    isPinned: false,
    title: "課程公告標題文字範例",
  },
  {
    id: 3,
    category: "參訪公告",
    date: "2025-01-03",
    isPinned: false,
    title: "參訪公告標題文字範例",
  },
  {
    id: 4,
    category: "媒合活動",
    date: "2025-01-04",
    isPinned: false,
    title: "媒合活動標題文字範例",
  },
  {
    id: 5,
    category: "市集公告",
    date: "2025-01-05",
    isPinned: false,
    title: "市集公告標題文字範例",
  },
  {
    id: 6,
    category: "發表會公告",
    date: "2025-01-06",
    isPinned: false,
    title: "發表會公告標題文字範例",
  },
];
</script>

<style scoped>
.news-section {
  width: 100%;
  padding: 80px 32px;
}

.news-inner {
  max-width: 1200px;
  margin: 0 auto;
}

.news-title {
  font-size: 32px;
  font-weight: 700;
  margin-bottom: 40px;
  color: #08060d;
  display: inline-block;
  border-bottom: 2px solid #08060d;
  padding-bottom: 8px;
}

.news-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 24px;
}

.news-card {
  background: #ffffff;
  border: hsl(257, 37%, 4%) 1px solid;
  box-shadow: 0 2px 8px rgba(0, 0, 0, 0.1);
  padding: 20px;
  cursor: pointer;
  min-height: 160px;
  display: flex;
  flex-direction: column;
  gap: 12px;
}

.card-top {
  display: flex;
  align-items: center;
  gap: 8px;
  margin-bottom: 12px;
}

.card-category {
  font-size: 16px;
  padding: 3px 10px;
  border-radius: 16px;
  white-space: nowrap;
  background: transparent;
  border: 1px solid;
}

.card-pinned {
  font-size: 14px;
}

.card-date {
  font-size: 16px;
  color: #6b6375;
  margin-left: auto;
}

.card-title {
  font-size: 20px;
  color: #08060d;
  line-height: 1.6;
  text-align: center;
  transition: color 0.15s ease;
}

.news-card:hover .card-title {
  color: #435e44;
  text-decoration: underline;
}

.news-more {
  margin-top: 40px;
  text-align: center;
}

.more-btn {
  font-size: 20px;
  color: #30720a;
  background: none;
  border: 1px solid #30720a;
  padding: 10px 24px;
  cursor: default;
  transition: background 0.15s ease;
}

.more-btn:hover {
  background: #f3f4f6;
}

@media (max-width: 1024px) {
  .news-grid {
    grid-template-columns: repeat(2, 1fr);
  }
}

@media (max-width: 600px) {
  .news-grid {
    grid-template-columns: 1fr;
  }
}
</style>
