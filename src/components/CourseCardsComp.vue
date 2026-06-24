<template>
  <section class="catalogue">
    <div class="catalogue-header">
      <div>
        <h2>Classes</h2>
      </div>
    </div>

    <div class="course-grid">
      <article
        v-for="course in courses"
        :key="course.id"
        class="course-card"
        :class="{ 'sold-out': course.soldOut }"
      >
        <div class="card-visual" :style="{ background: course.accent }">
          <img :src="course.image" :alt="course.title" />
        </div>

        <div class="card-content">
          <div class="title-row">
            <h3>{{ course.title }}</h3>
          </div>

          <p class="chef-name">Chef {{ course.chef }}</p>
          <p class="description">{{ course.description }}</p>

          <div class="meta">
            <div class="meta-group">
              <span>{{ course.duration }}</span>
              <span class="price">{{ formatPrice(course.price) }}</span>
            </div>
          </div>

          <button
            class="save-btn"
            :disabled="course.soldOut || isSaved(course.id)"
            @click="saveCourse(course.id)"
          >
            {{ isSaved(course.id) ? "Add to Wishlist" : "Add to Wishlist" }}
          </button>
        </div>
      </article>
    </div>
  </section>
</template>

<script>
import kalamarTava from "@/assets/course-images/kalamar-tava.jpg";
import kaisendon from "@/assets/course-images/kaisendon.jpg";
import butadon from "@/assets/course-images/butadon.jpg";
import kareUdon from "@/assets/course-images/kare-udon.jpg";
import tempuraUdon from "@/assets/course-images/tempura-udon.jpg";
import hakataRamen from "@/assets/course-images/hakata-ramen.jpg";

export default {
  name: "CourseCardsComp",
  props: {
    savedCourseIds: {
      type: Array,
      default: () => [],
    },
  },
  emits: ["save-course"],
  data() {
    return {
      courses: [
        {
          id: 1,
          title: "Kalamar Tava",
          chef: "John Orios",
          price: 400,
          duration: "90 min",
          soldOut: false,
          description:
            "A crowd-favourite coastal starter made with crisp squid and a bright citrus finish.",
          accent: "linear-gradient(135deg, #f8b195 0%, #f67280 100%)",
          image: kalamarTava,
        },
        {
          id: 2,
          title: "Kaisendon",
          chef: "Bruno Maris",
          price: 600,
          duration: "2 hrs",
          soldOut: false,
          description:
            "Build a colourful sushi bowl with perfectly seasoned rice and premium seafood toppings.",
          accent: "linear-gradient(135deg, #6f9f8d 0%, #3f6b5a 100%)",
          image: kaisendon,
        },
        {
          id: 3,
          title: "Butadon",
          chef: "Fernando Cane",
          price: 750,
          duration: "75 min",
          soldOut: true,
          description:
            "Learn the balance of umami and sweetness in this rich pork rice bowl.",
          accent: "linear-gradient(135deg, #e8a56e 0%, #c66f3e 100%)",
          image: butadon,
        },
        {
          id: 4,
          title: "Kare Udon",
          chef: "Alice Lee",
          price: 550,
          duration: "60 min",
          soldOut: false,
          description:
            "Create a comforting curry noodle bowl with depth and a silky broth.",
          accent: "linear-gradient(135deg, #b46257 0%, #7f3940 100%)",
          image: kareUdon,
        },
        {
          id: 5,
          title: "Tempura Udon",
          chef: "Ace Fernandez",
          price: 800,
          duration: "2.5 hrs",
          soldOut: false,
          description:
            "Master light, crisp batter and layered flavours in this signature noodle dish.",
          accent: "linear-gradient(135deg, #4d72a1 0%, #2a4d6e 100%)",
          image: tempuraUdon,
        },
        {
          id: 6,
          title: "Hakata Ramen",
          chef: "Ace Fernandez",
          price: 300,
          duration: "1.5 hrs",
          soldOut: true,
          description:
            "Discover the art of rich broth, springy noodles, and delicate toppings.",
          accent: "linear-gradient(135deg, #9f6c4b 0%, #6b3d28 100%)",
          image: hakataRamen,
        },
      ],
    };
  },
  methods: {
    formatPrice(value) {
      return new Intl.NumberFormat("en-ZA", {
        style: "currency",
        currency: "ZAR",
        maximumFractionDigits: 0,
      }).format(value);
    },
    isSaved(id) {
      return this.savedCourseIds.includes(id);
    },
    saveCourse(id) {
      if (!this.isSaved(id)) {
        this.$emit("save-course", id);
      }
    },
  },
};
</script>

<style scoped>
.catalogue {
  display: flex;
  flex-direction: column;
  gap: 1.5rem;
}

.catalogue-header {
  display: flex;
  justify-content: space-between;
  align-items: flex-end;
  gap: 1rem;
  flex-wrap: wrap;
}

.catalogue-header h2 {
  margin: 0;
  font-size: clamp(1.35rem, 2vw, 1.8rem);
}

.course-grid {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 1rem;
}

.course-card {
  display: flex;
  flex-direction: column;
  height: 100%;
  min-height: 380px;
  overflow: hidden;
  border: 1px solid #f1e4da;
  border-radius: 1.25rem;
  background: #fff;
  box-shadow: 0 18px 35px rgba(109, 74, 46, 0.08);
}

.card-visual {
  height: 150px;
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  color: #fff;
  overflow: hidden;
  flex-shrink: 0;
}

.card-visual img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  display: block;
}

.card-content {
  display: flex;
  flex-direction: column;
  gap: 0.7rem;
  flex: 1;
  padding: 0.9rem 1rem 1rem;
}

.title-row {
  display: flex;
  justify-content: space-between;
  align-items: flex-start;
  gap: 0.5rem;
}

.title-row h3 {
  margin: 0;
  font-size: 1rem;
}

.price {
  color: #b15b38;
  font-weight: 700;
  white-space: nowrap;
}

.chef-name {
  margin: 0;
  color: #7a6b60;
  font-weight: 600;
}

.description {
  margin: 0;
  color: #645c56;
  line-height: 1.4;
  flex: 1;
  font-size: 0.92rem;
}

.meta {
  display: flex;
  flex-wrap: wrap;
  font-size: 0.85rem;
  color: #8b7f76;
}

.meta-group {
  display: flex;
  flex-direction: column;
  gap: 0.35rem;
}

.meta span {
  padding: 0.3rem 0.55rem;
  border-radius: 999px;
  background: #f7efe9;
}

.save-btn {
  margin-top: auto;
  border: 0;
  border-radius: 999px;
  padding: 0.7rem 0.9rem;
  background: #2f4b3d;
  color: #fff;
  font-weight: 700;
  cursor: pointer;
  transition:
    transform 0.2s ease,
    opacity 0.2s ease;
  font-size: 0.9rem;
}

.save-btn:hover:not(:disabled) {
  transform: translateY(-1px);
}

.save-btn:disabled {
  opacity: 0.75;
  cursor: not-allowed;
  background: #9c8e82;
}

@media (max-width: 900px) {
  .course-grid {
    grid-template-columns: repeat(2, minmax(0, 1fr));
  }
}

@media (max-width: 700px) {
  .course-grid {
    grid-template-columns: 1fr;
  }
}

.course-card.sold-out .save-btn {
  background: #b85c4f;
}
</style>
