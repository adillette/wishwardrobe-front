<template>
  <main class="home">
    <!-- // 수채화 필터 정의: 한 번만 선언하고 아래 SVG들이 url(#ww-watercolor)로 재사용 -->
    <svg class="svg-defs" aria-hidden="true" width="0" height="0">
      <defs>
        <filter id="ww-watercolor" x="-20%" y="-20%" width="140%" height="140%">
          <!-- // 노이즈로 가장자리를 번지게 만들어 물감이 퍼진 느낌을 냄 -->
          <feTurbulence type="fractalNoise" baseFrequency="0.018" numOctaves="3" seed="7" result="noise" />
          <feDisplacementMap in="SourceGraphic" in2="noise" scale="38" />
          <feGaussianBlur stdDeviation="3" />
        </filter>
      </defs>
    </svg>

    <!-- Hero -->
    <section class="hero">
      <!-- // 배경 수채화: 해, 구름, 나뭇잎 번짐 -->
      <svg class="hero-paint" viewBox="0 0 1200 700" preserveAspectRatio="xMidYMid slice" aria-hidden="true">
        <g filter="url(#ww-watercolor)">
          <circle cx="1010" cy="140" r="120" fill="#F7C86B" opacity="0.45" />
          <ellipse cx="190" cy="180" rx="210" ry="110" fill="#A9C9EF" opacity="0.35" />
          <ellipse cx="300" cy="140" rx="140" ry="80" fill="#C9DDF5" opacity="0.45" />
          <ellipse cx="120" cy="620" rx="260" ry="120" fill="#9FCFAE" opacity="0.35" />
          <ellipse cx="1080" cy="600" rx="220" ry="110" fill="#B7DCC0" opacity="0.35" />
          <ellipse cx="640" cy="40" rx="260" ry="70" fill="#EFE4BE" opacity="0.5" />
        </g>
      </svg>

      <div class="hero-inner reveal">
        <p class="tagline">날씨 맞춤 옷장 · WishWardrobe</p>
        <h1>
          아침마다 날씨에 맞는 옷,<br />
          <span>아직도 찾고 있나요?</span>
        </h1>
        <p class="desc">
          갑자기 추워진 날씨에 내 옷장에 뭐가 있는지<br class="br-pc" />
          출근할 때마다 씨름하는 사람을 위한 어플리케이션입니다.<br />
          <strong>아침 7시에 진짜 내 옷장에 있는 옷을 날씨에 맞게 추천받으세요.</strong>
        </p>
        <div class="btn-group">
          <button v-if="!isLoggedIn" class="btn-main" @click="router.push('/login')">
            시작하기
          </button>
          <button class="btn-sub" @click="scrollToFeatures">둘러보기</button>
        </div>
      </div>

      <div class="hero-devices reveal">
        <figure class="device device-side">
          <div class="device-bar"><i></i><i></i><i></i></div>
          <img :src="screens.wardrobe" alt="내 옷장 화면" loading="lazy" />
        </figure>
        <figure class="device device-center">
          <div class="device-bar"><i></i><i></i><i></i></div>
          <img :src="screens.main" alt="메인 화면 - 오늘의 날씨와 추천 옷" />
        </figure>
        <figure class="device device-side">
          <div class="device-bar"><i></i><i></i><i></i></div>
          <img :src="screens.alarm" alt="알림 화면 - 시간대별 추천" loading="lazy" />
        </figure>
      </div>
    </section>

    <!-- 기능 카드 -->
    <section class="features" id="features">
      <h2 class="reveal">이렇게 사용해요</h2>
      <p class="subtitle reveal">실제 화면으로 미리 둘러보세요</p>

      <!-- //  처음 마지막 카드는 가로로 넓게 가운데 2장은 반반 -->
      <div class="feature-box">
        <article
          v-for="(f, i) in features"
          :key="i"
          class="feature reveal"
          :class="[`feature--${f.theme}`, { 'feature--wide': i === 0 || i === 3, 'feature--reverse': i === 3 }]"
        >
          <div class="feature-text">
            <p class="feature-label">{{ f.label }}</p>
            <h3 v-html="f.title"></h3>
            <p>{{ f.desc }}</p>
          </div>
          <div class="feature-shot">
            <img :src="f.image" :alt="f.label + ' 화면'" loading="lazy" />
          </div>
        </article>
      </div>
    </section>

    <!-- 통계 -->
    <section class="stats">
      <svg class="stats-paint" viewBox="0 0 1200 300" preserveAspectRatio="none" aria-hidden="true">
        <g filter="url(#ww-watercolor)">
          <ellipse cx="200" cy="150" rx="260" ry="120" fill="#CFE6D6" opacity="0.6" />
          <ellipse cx="1000" cy="160" rx="260" ry="110" fill="#E8DDB5" opacity="0.55" />
        </g>
      </svg>
      <div v-for="(s, i) in stats" :key="i" class="stat reveal">
        <span class="stat-icon" v-html="s.icon"></span>
        <h4>{{ s.number }}</h4>
        <p>{{ s.label }}</p>
      </div>
    </section>

    <!-- 단계 -->
    <section class="steps">
      <h2 class="reveal">이렇게 시작하세요</h2>
      <p class="subtitle reveal">간단한 3단계면 내일 아침부터 추천을 받아요</p>
      <div class="step-list">
        <div v-for="(s, i) in steps" :key="i" class="step reveal">
          <p class="num">{{ s.num }}</p>
          <h3>{{ s.title }}</h3>
          <p>{{ s.desc }}</p>
        </div>
      </div>
    </section>

    <!-- CTA -->
    <section class="cta">
      <svg class="cta-paint" viewBox="0 0 1200 400" preserveAspectRatio="xMidYMid slice" aria-hidden="true">
        <g filter="url(#ww-watercolor)">
          <circle cx="160" cy="90" r="110" fill="#F7C86B" opacity="0.18" />
          <ellipse cx="1040" cy="320" rx="240" ry="110" fill="#8FC7A4" opacity="0.2" />
        </g>
      </svg>
      <h2>나만의 옷장, 지금 바로 시작하세요</h2>
      <p>내일 아침 7시에 오늘 날씨에 맞는 내 옷이 먼저 찾아옵니다</p>

      <div class="btn-group">
        <button v-if="!isLoggedIn" class="btn-main" @click="router.push('/login')">
          시작하기
        </button>
        <button class="btn-sub btn-sub--light" @click="scrollToFeatures">더 알아보기</button>
      </div>

      <p class="footer">© 2026 WishWardrobe | 오늘의 날씨, 오늘의 옷장</p>
    </section>
  </main>
</template>

<script setup>
import { useRouter } from 'vue-router';
import { useStore } from 'vuex';
import { computed, onMounted, onBeforeUnmount } from 'vue';

// // 실제 화면 캡처 4장. src/assets/intro/ 에 넣어두면 Vite가 빌드 시 해시된 경로로 바꿔줌
import mainImg from '@/assets/intro/main.webp';
import weatherImg from '@/assets/intro/weather.webp';
import wardrobeImg from '@/assets/intro/wardrobe.webp';
import alarmImg from '@/assets/intro/alarm.webp';

const router = useRouter();
const store = useStore();

// 로그인 여부
// // 첨부 파일과 같은 getter를 썼음. 오늘의 옷장 store의 getter 이름이 다르면 여기만 바꾸면 됨
const isLoggedIn = computed(() => store.getters["user/userInfo"]);

const screens = {
  main: mainImg,
  weather: weatherImg,
  wardrobe: wardrobeImg,
  alarm: alarmImg,
};

const scrollToFeatures = () => {
  const el = document.getElementById('features')
  if (el) {
    el.scrollIntoView({ behavior: 'smooth' }) // 부드럽게 스크롤
  }
}

// // 스크롤 시 .reveal 요소가 화면에 들어오면 is-visible 클래스를 붙여 서서히 나타나게 함
let observer = null;
onMounted(() => {
  const targets = document.querySelectorAll('.home .reveal');
  if (!('IntersectionObserver' in window)) {
    targets.forEach((el) => el.classList.add('is-visible')); // // 구형 브라우저는 그냥 다 보여줌
    return;
  }
  observer = new IntersectionObserver(
    (entries) => {
      entries.forEach((entry) => {
        if (entry.isIntersecting) {
          entry.target.classList.add('is-visible');
          observer.unobserve(entry.target); // // 한 번 나타나면 더 감시하지 않음
        }
      });
    },
    { threshold: 0.15 }
  );
  targets.forEach((el) => observer.observe(el));
});

onBeforeUnmount(() => {
  if (observer) observer.disconnect(); // // 페이지 이동 시 옵저버 정리 (메모리 누수 방지)
});

const features = [
  {
    theme: "blue",
    label: "메인",
    title: "오늘 날씨와<br />추천 옷을 한눈에",
    desc: "현재 위치 기온과 최고·최저 기온 그리고 그제/어제/오늘 입은 옷을 함께 보여줘요.",
    image: mainImg,
  },
  {
    theme: "green",
    label: "옷장",
    title: "계절별로 정리된<br />나만의 옷장",
    desc: "상의/하의/아우터/액세서리로 나눠 옷을 등록하고 어떤 기온에 입을 옷인지 직접 정해요.",
    image: wardrobeImg,
  },
  {
    theme: "cream",
    label: "날씨",
    title: "기상청 예보 기반<br />상세 날씨",
    desc: "기상청 단기예보로 기온, 습도, 풍향, 자외선 지수를 지도와 함께 확인해요.",
    image: weatherImg,
  },
  {
    theme: "beige",
    label: "알림",
    title: "아침 7시에는 <br />오늘 입을 옷 도착",
    desc: "알림을 켜두면 그날 기온에 맞는 내 옷이 사진과 함께 알림으로 와요.",
    image: alarmImg,
  },
];

// // remixicon 같은 아이콘 폰트 의존성을 없애려고 인라인 SVG를 씀
const stats = [
  {
    icon: '<svg viewBox="0 0 24 24" width="40" height="40" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round"><circle cx="12" cy="12" r="4.5"/><path d="M12 2.5v2M12 19.5v2M2.5 12h2M19.5 12h2M5.3 5.3l1.4 1.4M17.3 17.3l1.4 1.4M5.3 18.7l1.4-1.4M17.3 6.7l1.4-1.4"/></svg>',
    number: "더 가벼운 아침",
    label: "기온 검색 없이 바로 옷 고르기"
  },
  {
    icon: '<svg viewBox="0 0 24 24" width="40" height="40" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"><path d="M12 6.5a1.8 1.8 0 1 1 1.8 1.8c-.9 0-1.8.6-1.8 1.5v.7"/><path d="M12 10.5 3 16.5a1 1 0 0 0 .6 1.8h16.8a1 1 0 0 0 .6-1.8z"/></svg>',
    number: "내 옷장 그대로",
    label: "쇼핑 추천이 아닌 내가 진짜 옷장으로"
  },
  {
    icon: '<svg viewBox="0 0 24 24" width="40" height="40" fill="none" stroke="currentColor" stroke-width="1.6" stroke-linecap="round" stroke-linejoin="round"><path d="M7 18a4.5 4.5 0 1 1 .9-8.9A5.5 5.5 0 0 1 18.5 11 3.5 3.5 0 0 1 17.5 18z"/></svg>',
    number: "기상청 예보 기반",
    label: "기상청 API로 정확한 기온 반영"
  }
];

const steps = [
  { num: "01", title: "옷 등록", desc: "가진 옷을 사진으로 등록하고 어울리는 계절과 기온을 골라주세요." },
  { num: "02", title: "알림 켜기", desc: "PC나 모바일에서 알림을 허용하고 위치를 설정하세요." },
  { num: "03", title: "아침 7시 추천 알림", desc: "매일 아침 그날 날씨에 맞는 내 옷을 알림으로 받아보세요." },
];
</script>

<style scoped>
/* // 첨부 파일은 전역 :root + 전역 클래스(.hero, .btn-main)라 다른 페이지와 충돌 위험이 있어 scoped로 바꿈 */
.home {
  /* 홈페이지에서 뽑은 컬러 */
  --cream: #fffbef;
  --cream-deep: #fbf3dc;
  --beige: #e6dbb0;
  --green-dark: #0e4d3f;
  --green: #3fa46e;
  --green-light: #dcefe2;
  --blue: #4a8fe7;
  --blue-light: #e3eefc;
  --ink: #1d2422;
  --gray: #6b716e;
  --white: #ffffff;
  font-family: "Pretendard", -apple-system, BlinkMacSystemFont, sans-serif;
  color: var(--ink);
  background: var(--cream);
  overflow-x: hidden; /* // 모바일에서 가로 스크롤 생기는 것 방지 */
  word-break: keep-all; /* // 한글이 단어 중간에서 끊기지 않게 */
}

.svg-defs {
  position: absolute;
  width: 0;
  height: 0;
}

/* 스크롤 등장 애니메이션 */
.reveal {
  opacity: 0;
  transform: translateY(28px);
  transition: opacity 0.8s ease, transform 0.8s ease;
}
.reveal.is-visible {
  opacity: 1;
  transform: none;
}
@media (prefers-reduced-motion: reduce) {
  .reveal {
    opacity: 1;
    transform: none;
    transition: none;
  }
}

/* 공통 버튼 */
.btn-group {
  display: flex;
  justify-content: center;
  flex-wrap: wrap;
  gap: 12px;
}

.btn-main {
  background-color: var(--green-dark);
  border: none;
  color: var(--white);
  padding: 13px 38px;
  border-radius: 50px;
  font-weight: 600;
  font-size: 1rem;
  cursor: pointer;
  transition: background-color 0.2s, transform 0.2s;
}
.btn-main:hover {
  background-color: var(--green);
  transform: translateY(-2px);
}

.btn-sub {
  background: var(--white);
  border: 1.5px solid var(--beige);
  color: var(--green-dark);
  padding: 13px 36px;
  border-radius: 50px;
  font-weight: 600;
  font-size: 1rem;
  cursor: pointer;
  transition: border-color 0.2s, transform 0.2s;
}
.btn-sub:hover {
  border-color: var(--green-dark);
  transform: translateY(-2px);
}

/* Hero */
.hero {
  position: relative;
  text-align: center;
  padding: 120px 20px 0;
  overflow: hidden;
}

.hero-paint {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  z-index: 0;
}

.hero-inner {
  position: relative;
  z-index: 1;
  max-width: 780px;
  margin: 0 auto;
}

.tagline {
  display: inline-block;
  color: var(--green-dark);
  background: rgba(255, 255, 255, 0.7);
  border: 1px solid var(--beige);
  border-radius: 50px;
  padding: 6px 16px;
  font-weight: 600;
  font-size: 0.9rem;
  margin-bottom: 20px;
}

.hero h1 {
  font-size: clamp(1.9rem, 5vw, 3rem); /* // 화면 폭에 따라 글자 크기가 자연스럽게 줄어듦 */
  font-weight: 800;
  line-height: 1.3;
  margin: 0 0 20px;
}

.hero h1 span {
  color: var(--green-dark);
}

.hero .desc {
  color: var(--gray);
  font-size: clamp(0.95rem, 2.4vw, 1.05rem);
  line-height: 1.8;
  margin: 0 0 36px;
}

.hero .desc strong {
  color: var(--ink);
}

/* 화면 목업 */
.hero-devices {
  position: relative;
  z-index: 1;
  display: flex;
  justify-content: center;
  align-items: flex-end;
  max-width: 1100px;
  margin: 64px auto 0;
}

.device {
  margin: 0;
  background: var(--white);
  border-radius: 14px 14px 0 0;
  box-shadow: 0 -10px 40px rgba(14, 77, 63, 0.12);
  overflow: hidden;
}

.device img {
  display: block;
  width: 100%;
  height: auto;
}

.device-bar {
  display: flex;
  gap: 6px;
  padding: 10px 12px;
  background: #f4f1e8;
}
.device-bar i {
  width: 9px;
  height: 9px;
  border-radius: 50%;
  background: #e0d8c0;
}

.device-center {
  width: 56%;
  z-index: 2;
}

.device-side {
  width: 34%;
  margin-bottom: 0;
  opacity: 0.95;
}
.device-side:first-child {
  margin-right: -6%;
  transform: translateY(-24px) rotate(-3deg);
}
.device-side:last-child {
  margin-left: -6%;
  transform: translateY(-24px) rotate(3deg);
}

/* 기능 카드 */
.features {
  background-color: var(--white);
  text-align: center;
  padding: 100px 20px;
}

.features h2,
.steps h2 {
  font-size: clamp(1.6rem, 4vw, 2rem);
  font-weight: 700;
  color: var(--ink);
  margin: 0;
}

.subtitle {
  color: var(--gray);
  margin: 10px 0 50px;
}

.feature-box {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  gap: 20px;
  max-width: 1040px;
  margin: 0 auto;
}

.feature {
  display: flex;
  flex-direction: column;
  text-align: left;
  border-radius: 22px;
  padding: 36px 32px 0;
  overflow: hidden;
  transition: box-shadow 0.3s, transform 0.3s;
}
.feature:hover {
  box-shadow: 0 12px 28px rgba(0, 0, 0, 0.08);
}

.feature--wide {
  grid-column: 1 / -1;
  flex-direction: row;
  align-items: center;
  gap: 32px;
  padding: 40px 0 0 48px;
}
.feature--wide .feature-text {
  flex: 0 0 34%;
  padding-bottom: 40px;
}
.feature--wide .feature-shot {
  flex: 1;
  margin-top: 0;
  border-radius: 14px 0 0 0;
}
/* // 마지막 카드는 이미지 왼쪽, 글 오른쪽으로 뒤집어 단조로움을 줄임 */
.feature--reverse {
  flex-direction: row-reverse;
  padding: 40px 48px 0 0;
}
.feature--reverse .feature-shot {
  border-radius: 0 14px 0 0;
}

.feature-label {
  font-size: 0.85rem;
  font-weight: 700;
  letter-spacing: 0.04em;
  margin: 0 0 10px;
  opacity: 0.75;
}

.feature h3 {
  font-size: clamp(1.25rem, 3vw, 1.55rem);
  font-weight: 700;
  line-height: 1.4;
  margin: 0 0 12px;
}

.feature p {
  font-size: 0.95rem;
  line-height: 1.7;
  margin: 0;
}

.feature-shot {
  margin-top: 28px;
  border-radius: 14px 14px 0 0;
  overflow: hidden;
  box-shadow: 0 -6px 24px rgba(0, 0, 0, 0.1);
  background: var(--white);
}
.feature-shot img {
  display: block;
  width: 100%;
  height: auto;
}

/* 카드 테마: 홈페이지 색 기반 */
.feature--blue {
  background: var(--blue);
  color: var(--white);
}
.feature--green {
  background: var(--green-dark);
  color: var(--white);
}
.feature--cream {
  background: var(--cream-deep);
  color: var(--ink);
}
.feature--beige {
  background: var(--blue-light);
  color: var(--ink);
}

/* 통계 */
.stats {
  position: relative;
  background-color: var(--cream);
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 60px 100px;
  padding: 100px 20px;
  text-align: center;
  overflow: hidden;
}

.stats-paint {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  z-index: 0;
}

.stat {
  position: relative;
  z-index: 1;
}

.stat-icon {
  display: inline-flex;
  color: var(--green-dark);
  margin-bottom: 10px;
}

.stat h4 {
  font-size: 1.5rem;
  font-weight: 700;
  margin: 0 0 5px;
}

.stat p {
  color: var(--gray);
  margin: 0;
}

/* 단계 */
.steps {
  text-align: center;
  padding: 100px 20px;
  background-color: var(--white);
}

.step-list {
  display: flex;
  flex-wrap: wrap;
  justify-content: center;
  gap: 40px 60px;
  margin-top: 60px;
}

.step {
  width: 220px;
}

.step .num {
  color: var(--green);
  font-size: 3rem;
  font-weight: 800;
  margin: 0 0 10px;
}

.step h3 {
  font-weight: 600;
  font-size: 1.05rem;
  margin: 0 0 8px;
}

.step p {
  color: var(--gray);
  font-size: 0.92rem;
  line-height: 1.6;
  margin: 0;
}

/* CTA */
.cta {
  position: relative;
  background-color: var(--green-dark);
  color: var(--white);
  text-align: center;
  padding: 120px 20px 60px;
  overflow: hidden;
}

.cta-paint {
  position: absolute;
  inset: 0;
  width: 100%;
  height: 100%;
  z-index: 0;
}

.cta > *:not(.cta-paint) {
  position: relative;
  z-index: 1;
}

.cta h2 {
  font-size: clamp(1.5rem, 4vw, 2rem);
  font-weight: 700;
  margin: 0 0 12px;
}

.cta p {
  color: #cfe3d8;
  margin: 0 0 40px;
  font-size: 0.95rem;
}

.cta .btn-main {
  background: var(--cream);
  color: var(--green-dark);
}
.cta .btn-main:hover {
  background: var(--white);
}

.btn-sub--light {
  background: transparent;
  border-color: rgba(255, 255, 255, 0.5);
  color: var(--white);
}
.btn-sub--light:hover {
  border-color: var(--white);
}

.footer {
  color: #8fb3a4 !important;
  font-size: 0.8rem !important;
  margin: 80px 0 0 !important;
}

/* 태블릿 */
@media (max-width: 900px) {
  .feature--wide {
    flex-direction: column;
    align-items: stretch;
    gap: 0;
    padding: 36px 32px 0;
  }
  .feature--wide .feature-text {
    padding-bottom: 0;
  }
  .feature--reverse {
    flex-direction: column;
  }
  .feature--wide .feature-shot {
    margin-top: 28px;
    border-radius: 14px 14px 0 0;
  }
}

/* 모바일 */
@media (max-width: 640px) {
  .hero {
    padding-top: 80px;
  }
  .br-pc {
    display: none; /* // 좁은 화면에서는 강제 줄바꿈 제거 */
  }
  .btn-group button {
    flex: 1 1 140px; /* // 버튼이 화면 폭을 나눠 가짐 */
  }
  .device-side {
    display: none; /* // 옆 화면은 숨기고 가운데 1장만 */
  }
  .device-center {
    width: 100%;
  }
  .hero-devices {
    margin-top: 44px;
  }
  .features,
  .steps {
    padding: 72px 16px;
  }
  .feature-box {
    grid-template-columns: 1fr; /* // 카드 1열 */
  }
  .feature,
  .feature--wide {
    padding: 28px 22px 0;
  }
  .stats {
    padding: 72px 16px;
    gap: 44px;
  }
  .cta {
    padding: 90px 16px 48px;
  }
}
</style>
