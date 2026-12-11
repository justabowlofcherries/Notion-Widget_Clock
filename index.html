<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Notion Clock & Date Widget</title>

  <!-- Tailwind CSS CDN -->
  <script src="https://cdn.tailwindcss.com"></script>

  <!-- Pretendard Font CDN (Black 900 지원) -->
  <link
    rel="stylesheet"
    as="style"
    crossorigin
    href="https://cdn.jsdelivr.net/gh/orioncactus/pretendard@v1.3.9/dist/web/static/pretendard.min.css"
  />

  <script>
    tailwind.config = {
      theme: {
        extend: {
          fontFamily: {
            pretendard: [
              'Pretendard',
              '-apple-system',
              'BlinkMacSystemFont',
              'system-ui',
              'Roboto',
              'sans-serif',
            ],
          },
          colors: {
            widgetBg: '#F6F6F6',
            bubbleDark: '#140908',
            clockCharcoal: '#333030',
          },
        },
      },
    };
  </script>

  <style>
    /* 기본 여백 제거 및 노션 임베드 최적화 */
    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
      user-select: none;
      -webkit-user-select: none;
    }

    html,
    body {
      width: 100%;
      height: 100%;
      overflow: hidden;
      background-color: #f6f6f6;
      font-family: 'Pretendard', -apple-system, BlinkMacSystemFont, sans-serif;
      font-weight: 900;
    }

    /* 숫자 변경 시 자간 흔들림 방지 (고정폭 숫자) */
    .tabular-clock {
      font-variant-numeric: tabular-nums;
      font-feature-settings: "tnum" 1;
    }

    /* 말풍선 하단 꼬리 SVG 위치 및 크기 반응형 스케일링 */
    .bubble-tail {
      position: absolute;
      left: 8.5%;
      bottom: -15px;
      width: clamp(16px, 2.2vw, 28px);
      height: auto;
      pointer-events: none;
    }
  </style>
</head>
<body class="bg-widgetBg text-clockCharcoal flex items-center justify-center relative w-screen h-screen">

  <!-- 좌측 대칭 장식 패턴 컬럼 -->
  <aside
    aria-hidden="true"
    class="fixed left-[3.2%] top-0 bottom-0 py-[6vh] flex flex-col justify-between items-center pointer-events-none z-10"
  >
    <!-- 상단 그룹: 별 -> 점 -> 십자 -->
    <div class="flex flex-col items-center gap-[clamp(14px,3.2vh,34px)]">
      <!-- 4-point star -->
      <svg class="w-[clamp(14px,1.7vw,24px)] h-[clamp(14px,1.7vw,24px)] text-clockCharcoal" viewBox="0 0 24 24" fill="currentColor">
        <path d="M12 0C12.8 7.6 16.4 11.2 24 12C16.4 12.8 12.8 16.4 12 24C11.2 16.4 7.6 12.8 0 12C7.6 11.2 11.2 7.6 12 0Z" />
      </svg>
      <!-- small dot -->
      <span class="block w-[clamp(2.5px,0.3vw,4px)] h-[clamp(2.5px,0.3vw,4px)] rounded-full bg-clockCharcoal"></span>
      <!-- small plus -->
      <svg class="w-[clamp(7px,0.8vw,11px)] h-[clamp(7px,0.8vw,11px)] text-clockCharcoal" viewBox="0 0 12 12" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="square">
        <path d="M6 1V11M1 6H11" />
      </svg>
    </div>

    <!-- 중단 그룹: 점 -> 별 -> 점 -> 십자 -->
    <div class="flex flex-col items-center gap-[clamp(14px,3.2vh,34px)]">
      <!-- small dot -->
      <span class="block w-[clamp(2.5px,0.3vw,4px)] h-[clamp(2.5px,0.3vw,4px)] rounded-full bg-clockCharcoal"></span>
      <!-- 4-point star -->
      <svg class="w-[clamp(14px,1.7vw,24px)] h-[clamp(14px,1.7vw,24px)] text-clockCharcoal" viewBox="0 0 24 24" fill="currentColor">
        <path d="M12 0C12.8 7.6 16.4 11.2 24 12C16.4 12.8 12.8 16.4 12 24C11.2 16.4 7.6 12.8 0 12C7.6 11.2 11.2 7.6 12 0Z" />
      </svg>
      <!-- small dot -->
      <span class="block w-[clamp(2.5px,0.3vw,4px)] h-[clamp(2.5px,0.3vw,4px)] rounded-full bg-clockCharcoal"></span>
      <!-- small plus -->
      <svg class="w-[clamp(7px,0.8vw,11px)] h-[clamp(7px,0.8vw,11px)] text-clockCharcoal" viewBox="0 0 12 12" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="square">
        <path d="M6 1V11M1 6H11" />
      </svg>
    </div>

    <!-- 하단 그룹: 점 -> 별 -->
    <div class="flex flex-col items-center gap-[clamp(14px,3.2vh,34px)]">
      <!-- small dot -->
      <span class="block w-[clamp(2.5px,0.3vw,4px)] h-[clamp(2.5px,0.3vw,4px)] rounded-full bg-clockCharcoal"></span>
      <!-- 4-point star -->
      <svg class="w-[clamp(14px,1.7vw,24px)] h-[clamp(14px,1.7vw,24px)] text-clockCharcoal" viewBox="0 0 24 24" fill="currentColor">
        <path d="M12 0C12.8 7.6 16.4 11.2 24 12C16.4 12.8 12.8 16.4 12 24C11.2 16.4 7.6 12.8 0 12C7.6 11.2 11.2 7.6 12 0Z" />
      </svg>
    </div>
  </aside>

  <!-- 메인 콘텐츠 컨테이너 (말풍선 날짜 배지 + 대형 디지털 시계) -->
  <main class="flex flex-col items-center justify-center w-full max-w-[88vw] px-4 z-20">

    <!-- 상단 말풍선 날짜 필(Pill) -->
    <div
      class="relative bg-bubbleDark text-white rounded-full flex items-center justify-between shadow-sm
             px-[clamp(24px,4.8vw,64px)] py-[clamp(10px,1.8vh,22px)]
             gap-[clamp(20px,4.5vw,64px)] mb-[clamp(26px,5.2vh,58px)]"
    >
      <span class="text-[clamp(13px,2.2vw,30px)] font-black tracking-[0.02em] leading-none whitespace-nowrap">
        TODAY IS
      </span>

      <span
        id="date-display"
        class="tabular-clock text-[clamp(13px,2.2vw,30px)] font-black tracking-[0.02em] leading-none whitespace-nowrap"
      >
        2026.12.11
      </span>

      <span
        id="day-display"
        class="text-[clamp(13px,2.2vw,30px)] font-black tracking-[0.02em] leading-none whitespace-nowrap"
      >
        FRI
      </span>

      <!-- 말풍선 하단 좌측 곡선 꼬리 -->
      <svg
        class="bubble-tail text-bubbleDark"
        style="bottom: calc(-1 * clamp(10px, 1.4vw, 18px)); height: clamp(11px, 1.5vw, 19px);"
        viewBox="0 0 26 20"
        fill="currentColor"
        aria-hidden="true"
      >
        <path d="M0 0 H24 C17 4, 13 11, 13 20 C9 12, 4 5, 0 0 Z" />
      </svg>
    </div>

    <!-- 하단 대형 디지털 시간 표시 -->
    <div
      id="time-display"
      class="tabular-clock text-clockCharcoal font-black leading-[0.92] tracking-[-0.02em] text-center whitespace-nowrap
             text-[clamp(48px,14.8vw,210px)]"
      aria-live="polite"
    >
      12:59:28
    </div>

  </main>

  <!-- 우측 대칭 장식 패턴 컬럼 -->
  <aside
    aria-hidden="true"
    class="fixed right-[3.2%] top-0 bottom-0 py-[6vh] flex flex-col justify-between items-center pointer-events-none z-10"
  >
    <!-- 상단 그룹: 별 -> 점 -> 십자 -->
    <div class="flex flex-col items-center gap-[clamp(14px,3.2vh,34px)]">
      <!-- 4-point star -->
      <svg class="w-[clamp(14px,1.7vw,24px)] h-[clamp(14px,1.7vw,24px)] text-clockCharcoal" viewBox="0 0 24 24" fill="currentColor">
        <path d="M12 0C12.8 7.6 16.4 11.2 24 12C16.4 12.8 12.8 16.4 12 24C11.2 16.4 7.6 12.8 0 12C7.6 11.2 11.2 7.6 12 0Z" />
      </svg>
      <!-- small dot -->
      <span class="block w-[clamp(2.5px,0.3vw,4px)] h-[clamp(2.5px,0.3vw,4px)] rounded-full bg-clockCharcoal"></span>
      <!-- small plus -->
      <svg class="w-[clamp(7px,0.8vw,11px)] h-[clamp(7px,0.8vw,11px)] text-clockCharcoal" viewBox="0 0 12 12" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="square">
        <path d="M6 1V11M1 6H11" />
      </svg>
    </div>

    <!-- 중단 그룹: 점 -> 별 -> 점 -> 십자 -->
    <div class="flex flex-col items-center gap-[clamp(14px,3.2vh,34px)]">
      <!-- small dot -->
      <span class="block w-[clamp(2.5px,0.3vw,4px)] h-[clamp(2.5px,0.3vw,4px)] rounded-full bg-clockCharcoal"></span>
      <!-- 4-point star -->
      <svg class="w-[clamp(14px,1.7vw,24px)] h-[clamp(14px,1.7vw,24px)] text-clockCharcoal" viewBox="0 0 24 24" fill="currentColor">
        <path d="M12 0C12.8 7.6 16.4 11.2 24 12C16.4 12.8 12.8 16.4 12 24C11.2 16.4 7.6 12.8 0 12C7.6 11.2 11.2 7.6 12 0Z" />
      </svg>
      <!-- small dot -->
      <span class="block w-[clamp(2.5px,0.3vw,4px)] h-[clamp(2.5px,0.3vw,4px)] rounded-full bg-clockCharcoal"></span>
      <!-- small plus -->
      <svg class="w-[clamp(7px,0.8vw,11px)] h-[clamp(7px,0.8vw,11px)] text-clockCharcoal" viewBox="0 0 12 12" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="square">
        <path d="M6 1V11M1 6H11" />
      </svg>
    </div>

    <!-- 하단 그룹: 점 -> 별 -->
    <div class="flex flex-col items-center gap-[clamp(14px,3.2vh,34px)]">
      <!-- small dot -->
      <span class="block w-[clamp(2.5px,0.3vw,4px)] h-[clamp(2.5px,0.3vw,4px)] rounded-full bg-clockCharcoal"></span>
      <!-- 4-point star -->
      <svg class="w-[clamp(14px,1.7vw,24px)] h-[clamp(14px,1.7vw,24px)] text-clockCharcoal" viewBox="0 0 24 24" fill="currentColor">
        <path d="M12 0C12.8 7.6 16.4 11.2 24 12C16.4 12.8 12.8 16.4 12 24C11.2 16.4 7.6 12.8 0 12C7.6 11.2 11.2 7.6 12 0Z" />
      </svg>
    </div>
  </aside>

  <script>
    (function () {
      const dateEl = document.getElementById('date-display');
      const dayEl = document.getElementById('day-display');
      const timeEl = document.getElementById('time-display');

      const DAYS = ['SUN', 'MON', 'TUE', 'WED', 'THU', 'FRI', 'SAT'];

      /**
       * 한 자리 숫자를 두 자리(00) 문자열로 패딩합니다.
       * @param {number} num
       * @returns {string}
       */
      function padZero(num) {
        return String(num).padStart(2, '0');
      }

      /**
       * 현재 로컬 시각을 가져와 날짜, 요일, 시간(시:분:초) DOM을 즉시 업데이트합니다.
       */
      function updateClock() {
        try {
          const now = new Date();

          const year = now.getFullYear();
          const month = padZero(now.getMonth() + 1);
          const date = padZero(now.getDate());
          const day = DAYS[now.getDay()];

          const hours = padZero(now.getHours());
          const minutes = padZero(now.getMinutes());
          const seconds = padZero(now.getSeconds());

          const formattedDate = `${year}.${month}.${date}`;
          const formattedTime = `${hours}:${minutes}:${seconds}`;

          if (dateEl && dateEl.textContent !== formattedDate) {
            dateEl.textContent = formattedDate;
          }
          if (dayEl && dayEl.textContent !== day) {
            dayEl.textContent = day;
          }
          if (timeEl && timeEl.textContent !== formattedTime) {
            timeEl.textContent = formattedTime;
          }
        } catch (error) {
          console.error('Clock update failed:', error);
        }
      }

      // 초기 로드 시 1초 지연 없이 즉시 렌더링
      updateClock();

      // 정각(ms 단위)에 맞춰 오차 없이 1초마다 갱신
      function startSyncedTimer() {
        const now = new Date();
        const delayToNextSecond = 1000 - now.getMilliseconds();

        setTimeout(() => {
          updateClock();
          setInterval(updateClock, 1000);
        }, delayToNextSecond);
      }

      startSyncedTimer();
    })();
  </script>
</body>
</html>
