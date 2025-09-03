<template>
  <div class="p-6 space-y-4">
    <h1 class="text-2xl font-bold">📅 TUI Calendar + Vue + Tailwind</h1>

    <!-- 네비게이션 헤더: 좌/중앙/우 -->
    <div class="relative flex items-center justify-between">
      <!-- 이전달: 왼쪽 -->
      <button
        type="button"
        class="w-7 h-7 flex items-center justify-center rounded-full bg-white border shadow hover:bg-blue-100 active:scale-95 transition absolute left-0"
        @click="goPrev"
        aria-label="이전달"
      >
        ←
      </button>

      <!-- 오늘: 가운데 -->
      <button
        type="button"
        class="px-3 py-1 rounded-full bg-sky-500 text-white shadow hover:bg-blue-500 active:scale-95 transition absolute left-1/2 -translate-x-1/2"
        @click="goToday"
        aria-label="Today"
      >
        Today
      </button>

      <!-- 다음달: 오른쪽 -->
      <button
        type="button"
        class="w-7 h-7 flex items-center justify-center rounded-full bg-white border shadow hover:bg-blue-100 active:scale-95 transition absolute right-0"
        @click="goNext"
        aria-label="다음달"
      >
        →
      </button>
    </div>

    <!-- 현재 년월 -->
    <div class="text-center text-xl font-semibold mt-12">
      {{ currentYM }}
    </div>

    <!-- 캘린더 -->
    <div ref="calendarEl" class="border rounded-lg shadow-lg mt-4"></div>
  </div>
</template>

<script lang="ts">
import { onMounted, ref } from "vue";
import Calendar from "tui-calendar";
import "tui-calendar/dist/tui-calendar.css";

type CalAny = any;

export default {
  name: "MyCalendar",
  setup() {
    const calendarEl = ref<HTMLElement | null>(null);
    const calendarRef = ref<CalAny>(null);
    const currentYM = ref<string>("");

    const formatYM = (d: Date) => `${d.getFullYear()}년 ${d.getMonth() + 1}월`;

    // 현재 보이는 날짜 얻기(Toast UI Calendar 버전별 안전 처리)
    const getCalendarDate = (): Date => {
      if (!calendarRef.value) return new Date();
      const d = calendarRef.value.getDate?.();
      // @ts-ignore
      if (d?.toDate) return d.toDate();
      if (d instanceof Date) return d;
      return new Date(d);
    };

    const refreshYM = () => {
      currentYM.value = formatYM(getCalendarDate());
    };

    // 목업 데이터 생성
    const addDays = (d: Date, n: number) => {
      const x = new Date(d);
      x.setDate(x.getDate() + n);
      return x;
    };

    const makeMockSchedules = (base: Date) => {
      const y = base.getFullYear();
      const m = base.getMonth(); // 0-11
      const d1 = new Date(y, m, 3, 10, 0);
      const d2 = new Date(y, m, 5, 14, 0);
      const d3 = new Date(y, m, 6, 16, 0);
      const d4 = new Date(y, m, 1, 19, 0);
      const d5 = new Date(y, m, 12, 0, 0);
      const d6 = new Date(y, m, 20, 9, 30);
      const d7 = new Date(y, m, 22, 13, 0);
      const d8 = new Date(y, m, 25, 11, 0);
      const d9 = new Date(y, m, 27, 18, 0);
      const d10 = new Date(y, m, 28, 9, 0);

      return [
        {
          id: "s1",
          calendarId: "work",
          title: "스프린트 계획",
          category: "time",
          start: d1,
          end: addDays(d1, 0 + 0.0417), // 약 1시간(1/24일) → 시간 단위도 Date로 OK
        },
        {
          id: "s2",
          calendarId: "work",
          title: "코드 리뷰",
          category: "time",
          start: d2,
          end: new Date(y, m, 5, 15, 30),
        },
        {
          id: "s3",
          calendarId: "work",
          title: "데모",
          category: "time",
          start: d3,
          end: new Date(y, m, 6, 17, 0),
        },
        {
          id: "s4",
          calendarId: "personal",
          title: "헬스",
          category: "time",
          start: d4,
          end: new Date(y, m, 1, 20, 0),
        },
        {
          id: "s5",
          calendarId: "travel",
          title: "주말 여행",
          category: "allday",
          isAllDay: true,
          start: d5,
          end: addDays(d5, 2), // 2일짜리
        },
        {
          id: "s6",
          calendarId: "work",
          title: "스펙 협의",
          category: "time",
          start: d6,
          end: new Date(y, m, 20, 11, 0),
        },
        {
          id: "s7",
          calendarId: "personal",
          title: "치과",
          category: "time",
          start: d7,
          end: new Date(y, m, 22, 14, 0),
        },
        {
          id: "s8",
          calendarId: "work",
          title: "디자인 리뷰",
          category: "time",
          start: d8,
          end: new Date(y, m, 25, 12, 0),
        },
        {
          id: "s9",
          calendarId: "personal",
          title: "친구 모임",
          category: "time",
          start: d9,
          end: new Date(y, m, 27, 20, 0),
        },
        {
          id: "s10",
          calendarId: "work",
          title: "스탠드업",
          category: "time",
          start: d10,
          end: new Date(y, m, 28, 9, 30),
          isReadOnly: false,
        },
      ];
    };

    onMounted(() => {
      if (!calendarEl.value) return;

      const calendar = new Calendar(calendarEl.value, {
        defaultView: "month",
        taskView: true,
        scheduleView: ["time"], // 시간형 일정 보이기
        useCreationPopup: false,
        useDetailPopup: true,
        isReadOnly: false, // 드래그&드롭/리사이즈 허용
        template: {
          monthDayname: (dayname: any) =>
            `<span class="text-blue-600">${dayname.label}</span>`,
        },
      });

      // 캘린더 그룹 색상(선택 사항) — 일정의 calendarId와 연결
      const calendars = [
        {
          id: "work",
          name: "업무",
          color: "#fff",
          bgColor: "#9c27b0",
          dragBgColor: "#9c27b0",
          borderColor: "#7b1fa2",
        },
        {
          id: "personal",
          name: "개인",
          color: "#fff",
          bgColor: "#2196f3",
          dragBgColor: "#2196f3",
          borderColor: "#1e88e5",
        },
        {
          id: "travel",
          name: "여행",
          color: "#fff",
          bgColor: "#4caf50",
          dragBgColor: "#4caf50",
          borderColor: "#388e3c",
        },
      ];
      // v1에서는 setCalendars로 등록
      calendar.setCalendars?.(calendars);

      // 현재 보이는 달 기준으로 목업 주입
      const base = getCalendarDate();
      calendar.createSchedules(makeMockSchedules(base));

      // 드래그/리사이즈로 이동·수정되기 직전 이벤트 → 실제 업데이트 수행
      calendar.on("beforeUpdateSchedule", (e: CalAny) => {
        const { schedule, changes } = e;
        calendar.updateSchedule(schedule.id, schedule.calendarId, changes);
        // 필요시 서버 저장 API 호출 위치
      });

      // (옵션) 우클릭/버튼 등으로 삭제를 트리거할 경우
      calendar.on?.("beforeDeleteSchedule", (e: CalAny) => {
        const { schedule } = e;
        calendar.deleteSchedule(schedule.id, schedule.calendarId);
      });

      calendarRef.value = calendar;
      refreshYM();
    });

    const goPrev = () => {
      calendarRef.value?.prev();
      refreshYM();
    };
    const goNext = () => {
      calendarRef.value?.next();
      refreshYM();
    };
    const goToday = () => {
      calendarRef.value?.today();
      refreshYM();
    };

    return { calendarEl, currentYM, goPrev, goNext, goToday };
  },
};
</script>
