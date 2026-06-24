<script>
import CourseCardsComp from "./components/CourseCardsComp.vue";

export default {
  name: "App",
  components: {
    CourseCardsComp,
  },
  data() {
    return {
      savedCourseIds: [],
    };
  },
  computed: {
    wishlistCount() {
      return this.savedCourseIds.length;
    },
  },
  methods: {
    saveCourse(id) {
      if (!this.savedCourseIds.includes(id)) {
        this.savedCourseIds = [...this.savedCourseIds, id];
      }
    },
  },
};
</script>

<template>
  <div class="app-shell">
    <header class="page-header">
      <div class="brand-block">
        <p class="eyebrow">Cooking Masterclass</p>
      </div>

      <div class="wishlist-pill">
        <span>Wishlist</span>
        <strong>{{ wishlistCount }}</strong>
      </div>
    </header>

    <main>
      <CourseCardsComp
        :saved-course-ids="savedCourseIds"
        @save-course="saveCourse"
      />
    </main>
  </div>
</template>

<style scoped>
.app-shell {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

.page-header {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 1rem;
  padding: 1.5rem 1.75rem;
  border: 1px solid #f0e4da;
  border-radius: 1.5rem;
  background: #fff;
  box-shadow: 0 15px 35px rgba(109, 74, 46, 0.08);
}

.brand-block {
  display: flex;
  align-items: center;
}

.eyebrow {
  margin: 0;
  text-transform: uppercase;
  letter-spacing: 0.2em;
  color: #b15b38;
  font-size: 0.75rem;
  font-weight: 700;
}

.wishlist-pill {
  display: flex;
  align-items: center;
  justify-content: center;
  min-width: 120px;
  gap: 0.75rem;
  padding: 0.9rem 1rem;
  border-radius: 999px;
  background: #fff5eb;
  color: #7a4523;
  font-weight: 700;
}

.wishlist-pill strong {
  display: grid;
  place-items: center;
  width: 2rem;
  height: 2rem;
  border-radius: 50%;
  background: #b15b38;
  color: #fff;
}

@media (max-width: 700px) {
  .page-header {
    flex-direction: column;
    align-items: flex-start;
  }

  .wishlist-pill {
    align-self: flex-start;
  }
}
</style>
