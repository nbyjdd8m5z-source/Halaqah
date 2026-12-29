<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>نظام متابعة حلقة أنس بن مالك</title>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Tajawal:wght@400;500;700;800&display=swap" rel="stylesheet">
  <style>
    :root {
      --primary: #0f5132;
      --primary-dark: #0a3622;
      --primary-light: #e8f5ee;
      --gold: #c89b3c;
      --gold-light: #fbf6ea;
      --bg: #f4f6f5;
      --card: #ffffff;
      --text: #1c2822;
      --muted: #64746c;
      --border: #dfe6e2;
      --danger: #b42318;
      --danger-bg: #fef3f2;
      --warn: #b54708;
      --warn-bg: #fffaeb;
      --radius: 14px;
      --shadow: 0 4px 18px rgba(15, 81, 50, 0.06);
    }

    * { box-sizing: border-box; font-family: 'Tajawal', sans-serif; }
    body { margin: 0; background: var(--bg); color: var(--text); line-height: 1.6; }

    header {
      background: linear-gradient(135deg, var(--primary-dark), var(--primary));
      color: #fff;
      padding: 16px 20px;
      box-shadow: 0 3px 12px rgba(0,0,0,0.12);
    }
    .header-inner {
      max-width: 1200px;
      margin: 0 auto;
      display: flex;
      align-items: center;
      justify-content: space-between;
      gap: 16px;
      flex-wrap: wrap;
    }
    .brand { display: flex; align-items: center; gap: 12px; }
    .logo-box {
      width: 52px; height: 52px; border-radius: 12px;
      background: rgba(255,255,255,0.14); border: 1.5px solid var(--gold);
      display: flex; align-items: center; justify-content: center;
      overflow: hidden; font-weight: 800; font-size: 20px; color: var(--gold); flex-shrink: 0;
    }
    .logo-box img { width: 100%; height: 100%; object-fit: cover; }
    .brand h1 { margin: 0; font-size: 20px; font-weight: 800; }
    .brand p { margin: 0; font-size: 13px; color: #d6e9df; }

    .auth-status { display: flex; align-items: center; gap: 10px; flex-wrap: wrap; }
    .badge-user {
      background: rgba(200, 155, 60, 0.2); border: 1px solid var(--gold);
      color: #fff; padding: 6px 12px; border-radius: 999px; font-size: 13px; font-weight: 700;
    }
    .sync-pill {
      background: rgba(255,255,255,0.15); border: 1px solid rgba(255,255,255,0.35);
      color: #fff; padding: 5px 11px; border-radius: 999px; font-size: 12px; font-weight: 700;
    }

    nav { background: #fff; border-bottom: 1px solid var(--border); position: sticky; top: 0; z-index: 20; }
    .nav-inner { max-width: 1200px; margin: 0 auto; display: flex; gap: 6px; padding: 8px 16px; overflow-x: auto; }
    .nav-btn {
      border: none; background: transparent; color: var(--muted); padding: 10px 15px;
      border-radius: 10px; font-size: 14px; font-weight: 700; cursor: pointer; white-space: nowrap;
    }
    .nav-btn:hover { background: var(--primary-light); color: var(--primary); }
    .nav-btn.active { background: var(--primary); color: #fff; }

    main { max-width: 1200px; margin: 22px auto; padding: 0 16px 44px; }
    .page { display: none; }
    .page.active { display: block; animation: fadeIn 0.2s ease; }
    @keyframes fadeIn { from { opacity: 0; transform: translateY(4px); } to { opacity: 1; transform: translateY(0); } }

    .card {
      background: var(--card); border: 1px solid var(--border); border-radius: var(--radius);
      padding: 20px; box-shadow: var(--shadow); margin-bottom: 18px;
    }
    .card h2 { margin: 0 0 12px; font-size: 18px; color: var(--primary-dark); }
    .card h3 { margin: 0 0 10px; font-size: 16px; color: var(--primary); }

    .stats-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(190px, 1fr)); gap: 14px; margin-bottom: 18px; }
    .stat-card {
      background: #fff; border: 1px solid var(--border); border-top: 4px solid var(--primary);
      border-radius: var(--radius); padding: 16px; box-shadow: var(--shadow);
    }
    .stat-card.gold { border-top-color: var(--gold); }
    .stat-card.danger { border-top-color: var(--danger); }
    .stat-label { font-size: 13px; color: var(--muted); }
    .stat-value { font-size: 25px; font-weight: 800; color: var(--primary-dark); margin-top: 4px; }

    .podium { display: grid; grid-template-columns: repeat(auto-fit, minmax(200px, 1fr)); gap: 14px; margin-bottom: 18px; }
    .podium-item {
      background: linear-gradient(180deg, var(--gold-light), #fff); border: 1px solid #ead8ad;
      border-radius: var(--radius); padding: 16px; text-align: center;
    }
    .podium-rank { font-size: 24px; font-weight: 800; }
    .podium-name { font-size: 17px; font-weight: 800; color: var(--primary-dark); margin: 4px 0; }
    .podium-score { font-size: 20px; font-weight: 800; color: var(--gold); }

    .table-wrap { overflow-x: auto; }
    table { width: 100%; border-collapse: collapse; min-width: 720px; }
    th, td { padding: 11px 10px; border-bottom: 1px solid var(--border); text-align: center; font-size: 14px; }
    th { background: var(--primary-light); color: var(--primary-dark); font-weight: 700; }
    td.name-col, th.name-col { text-align: right; font-weight: 700; }
    tfoot td { background: #f0f5f2; font-weight: 800; color: var(--primary-dark); border-top: 2px solid var(--primary); }

    .pill { display: inline-block; padding: 3px 10px; border-radius: 999px; font-size: 12px; font-weight: 700; }
    .pill-green { background: var(--primary-light); color: var(--primary); }
    .pill-gold { background: var(--gold-light); color: #8c6a1c; }
    .pill-red { background: var(--danger-bg); color: var(--danger); }
    .pill-warn { background: var(--warn-bg); color: var(--warn); }

    .btn {
      border: none; padding: 9px 16px; border-radius: 10px; font-size: 14px; font-weight: 700;
      cursor: pointer; display: inline-flex; align-items: center; justify-content: center; gap: 6px; text-decoration: none;
    }
    .btn-primary { background: var(--primary); color: #fff; }
    .btn-gold { background: var(--gold); color: #fff; }
    .btn-outline { background: #fff; border: 1px solid var(--border); color: var(--text); }
    .btn-danger { background: var(--danger); color: #fff; }
    .btn-sm { padding: 6px 11px; font-size: 12px; border-radius: 8px; }

    input, select, textarea {
      width: 100%; padding: 10px 12px; border: 1px solid var(--border);
      border-radius: 10px; font-size: 14px; background: #fff; color: var(--text);
    }
    textarea { resize: vertical; min-height: 76px; }
    label { display: block; font-size: 13px; font-weight: 700; margin-bottom: 5px; color: var(--primary-dark); }

    .grid-2 { display: grid; grid-template-columns: repeat(auto-fit, minmax(260px, 1fr)); gap: 14px; }
    .grid-3 { display: grid; grid-template-columns: repeat(auto-fit, minmax(190px, 1fr)); gap: 12px; }
    .row-actions { display: flex; gap: 8px; align-items: center; flex-wrap: wrap; }

    .alert { padding: 12px 14px; border-radius: 10px; font-size: 14px; margin-bottom: 14px; }
    .alert-info { background: var(--primary-light); color: var(--primary-dark); border: 1px solid #c3e2d1; }
    .alert-warn { background: var(--warn-bg); color: var(--warn); border: 1px solid #f5d89e; }

    .benefit-item { border: 1px solid var(--border); border-radius: 12px; padding: 14px; margin-bottom: 10px; background: #fafcfb; }
    .benefit-head { display: flex; justify-content: space-between; align-items: center; gap: 8px; flex-wrap: wrap; margin-bottom: 6px; }
    .benefit-meta { font-size: 12px; color: var(--muted); }
    .admin-note { margin-top: 8px; padding: 8px 12px; background: var(--gold-light); border-right: 3px solid var(--gold); border-radius: 6px; font-size: 13px; }

    .stepper { display: grid; grid-template-columns: repeat(3, 1fr); gap: 8px; margin: 12px 0; }
    .step-chip { padding: 10px; border-radius: 10px; border: 1px solid var(--border); text-align: center; font-size: 13px; font-weight: 700; background: #f8faf9; }
    .step-chip.done { background: var(--primary-light); border-color: var(--primary); color: var(--primary-dark); }
    .step-chip.active { background: var(--gold-light); border-color: var(--gold); color: #7c5b12; }

    .status-group { display: inline-flex; gap: 4px; }
    .status-btn { border: 1px solid var(--border); background: #fff; color: var(--muted); padding: 5px 10px; border-radius: 8px; font-size: 12px; font-weight: 700; cursor: pointer; }
    .status-btn.present { background: var(--primary); color: #fff; border-color: var(--primary); }
    .status-btn.late { background: var(--gold); color: #fff; border-color: var(--gold); }
    .status-btn.absent { background: var(--danger); color: #fff; border-color: var(--danger); }

    .prog-toggle-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(180px, 1fr)); gap: 10px; margin-top: 10px; }
    .prog-toggle-item {
      border: 1px solid var(--border); border-radius: 12px; padding: 10px 12px;
      display: flex; align-items: center; justify-content: space-between; gap: 8px; background: #fafcfb;
    }
    .prog-toggle-item.disabled { background: var(--danger-bg); border-color: #f3c2be; opacity: 0.9; }

    tr.holiday-row { background: #fffaeb; }
    .hidden { display: none !important; }
    .toast {
      position: fixed; bottom: 20px; left: 50%; transform: translateX(-50%);
      background: var(--primary-dark); color: #fff; padding: 10px 20px; border-radius: 999px;
      font-size: 14px; font-weight: 700; box-shadow: 0 6px 20px rgba(0,0,0,0.2); z-index: 99; display: none;
    }
  </style>
</head>
<body>

<header>
  <div class="header-inner">
    <div class="brand">
      <div class="logo-box" id="headerLogo">ح</div>
      <div>
        <h1 id="siteTitle">حلقة أنس بن مالك</h1>
        <p>نظام متابعة الحضور والتبكير ومسموع مداد الأسبوعي</p>
      </div>
    </div>
    <div class="auth-status">
      <span id="syncBadge" class="sync-pill">محفوظ محلياً</span>
      <span id="userBadge" class="badge-user hidden"></span>
      <button id="logoutBtn" class="btn btn-outline btn-sm hidden" onclick="logout()">تسجيل خروج</button>
    </div>
  </div>
</header>

<nav>
  <div class="nav-inner" id="navBar">
    <button class="nav-btn active" data-page="leaderboard" onclick="showPage('leaderboard')">🏆 لوحة المتصدرين</button>
    <button class="nav-btn" data-page="student" onclick="showPage('student')">👤 بوابة الطالب</button>
    <button class="nav-btn admin-only hidden" data-page="attendance" onclick="showPage('attendance')">📋 التحضير الأسبوعي</button>
    <button class="nav-btn admin-only hidden" data-page="benefitsArchive" onclick="showPage('benefitsArchive')">📚 أرشيف الفوائد</button>
    <button class="nav-btn admin-only hidden" data-page="weeks" onclick="showPage('weeks')">📅 الأسابيع والإجازات</button>
    <button class="nav-btn admin-only hidden" data-page="students" onclick="showPage('students')">🔑 الطلاب والرموز</button>
    <button class="nav-btn admin-only hidden" data-page="deductions" onclick="showPage('deductions')">⚠️ الخصومات</button>
    <button class="nav-btn admin-only hidden" data-page="settings" onclick="showPage('settings')">⚙️ الإعدادات والمزامنة</button>
  </div>
</nav>

<main>
  <!-- 1. لوحة المتصدرين -->
  <section id="page-leaderboard" class="page active">
    <div id="resultsHiddenBox" class="card hidden" style="text-align:center; padding:36px;">
      <h2>🔒 النتائج مخفية مؤقتاً</h2>
      <p style="color:var(--muted); margin:0;">قام المشرف بإخفاء لوحة المتصدرين والنتائج حالياً، وسيتم إظهارها عند الاعتماد.</p>
    </div>

    <div id="resultsVisibleBox">
      <div class="stats-grid" id="summaryCards"></div>
      <div class="podium" id="podium"></div>
      <div class="card">
        <div class="row-actions" style="justify-content:space-between; margin-bottom:12px;">
          <h2 style="margin:0;">الترتيب العام للطلاب (توزيع تلقائي للبرامج المفعلة أسبوعياً)</h2>
          <input type="text" id="searchLeaderboard" placeholder="ابحث باسم الطالب..." style="max-width:240px;" oninput="renderLeaderboard()">
        </div>
        <div class="table-wrap">
          <table>
            <thead>
              <tr>
                <th>#</th>
                <th class="name-col">اسم الطالب</th>
                <th>الإثنين (مغرب)</th>
                <th>الإثنين (عشاء)</th>
                <th>الأربعاء</th>
                <th>التبكير</th>
                <th>مداد</th>
                <th>الخصم</th>
                <th>النسبة النهائية</th>
              </tr>
            </thead>
            <tbody id="leaderboardBody"></tbody>
            <tfoot id="leaderboardFoot"></tfoot>
          </table>
        </div>
      </div>
    </div>
  </section>

  <!-- 2. بوابة الطالب -->
  <section id="page-student" class="page">
    <div id="loginCard" class="card" style="max-width:480px; margin:20px auto;">
      <h2>تسجيل الدخول (طالب / مشرف)</h2>
      <p style="font-size:13px; color:var(--muted); margin-top:0;">أدخل رمزك السري لعرض إحصائياتك الخاصة أو الدخول إلى لوحة الإشراف.</p>
      <div style="margin-bottom:12px;">
        <label>الرمز السري</label>
        <input type="password" id="loginCode" placeholder="مثال: 1001" onkeydown="if(event.key==='Enter') loginByCode()">
      </div>
      <button class="btn btn-primary" style="width:100%;" onclick="loginByCode()">دخول</button>
    </div>

    <div id="studentPortal" class="hidden">
      <div class="card">
        <div class="row-actions" style="justify-content:space-between;">
          <div>
            <h2 id="stName" style="margin:0;"></h2>
            <p id="stRank" style="margin:4px 0 0; color:var(--muted); font-size:14px;"></p>
          </div>
          <div style="text-align:center;">
            <div style="font-size:12px; color:var(--muted);">نسبتك النهائية</div>
            <div id="stTotal" style="font-size:32px; font-weight:800; color:var(--primary);"></div>
          </div>
        </div>
      </div>

      <div class="stats-grid" id="stBreakdown"></div>

      <div class="card">
        <div class="row-actions" style="justify-content:space-between; margin-bottom:10px;">
          <h2 style="margin:0;">🎧 مسموع "مداد" الأسبوعي (15% سماع + 2% اختبار + 3% فائدة)</h2>
          <select id="stWeekSelect" style="width:auto;" onchange="renderStudentPortal()"></select>
        </div>

        <div class="stepper">
          <div id="stepListen" class="step-chip">1. تم السماع (15%)</div>
          <div id="stepQuiz" class="step-chip">2. الاختبار (2%)</div>
          <div id="stepBenefit" class="step-chip">3. الفائدة (3%)</div>
        </div>

        <div id="midadStatusBox"></div>

        <div id="midadFlowArea" class="hidden">
          <div id="listenBox" class="card" style="background:#fafcfb; margin-top:12px;">
            <button id="markListenedBtn" class="btn btn-primary" onclick="markListened()">✅ تم السماع (اعتماد 15%)</button>
            <span id="listenedBadge" class="pill pill-green hidden">تم تأكيد السماع</span>
          </div>

          <div id="quizBox" class="card hidden" style="background:#fafcfb;">
            <h3>الاختبار الخاص بك (سؤالان)</h3>
            <div id="quizQuestions"></div>
            <button class="btn btn-gold" style="margin-top:10px;" onclick="submitQuiz()">اعتماد إجابات الاختبار (2%)</button>
            <div id="quizResultText" style="margin-top:8px; font-weight:700;"></div>
          </div>

          <div id="benefitBox" class="card hidden" style="background:#fafcfb;">
            <h3>تدوين الفائدة (3%)</h3>
            <textarea id="benefitText" placeholder="اكتب أبرز ما استفدت منه من المقطع..."></textarea>
            <button class="btn btn-primary" style="margin-top:8px;" onclick="submitBenefit()">حفظ ومشاركة الفائدة</button>
          </div>
        </div>
      </div>

      <div class="card">
        <h3>✨ ساحة فوائد الطلاب لهذا الأسبوع</h3>
        <div id="studentBenefitsList"></div>
      </div>
    </div>
  </section>

  <!-- 3. التحضير الأسبوعي (مشرف فقط) -->
  <section id="page-attendance" class="page">
    <div id="attHolidayBanner" class="alert alert-warn hidden"></div>
    <div class="card">
      <div class="grid-3">
        <div>
          <label>الأسبوع الدراسي</label>
          <select id="attWeek" onchange="renderAttendance()"></select>
        </div>
        <div>
          <label>اختر العنصر</label>
          <select id="attCategory" onchange="renderAttendance()">
            <option value="monMaghrib">1. جلسة الإثنين (المغرب)</option>
            <option value="monIsha">2. جلسة الإثنين (العشاء)</option>
            <option value="wed">3. جلسة الأربعاء</option>
            <option value="early">4. التبكير</option>
            <option value="midad">5. مداد (15 سماع + 2 اختبار + 3 فائدة)</option>
          </select>
        </div>
        <div style="display:flex; align-items:flex-end; gap:8px;">
          <button class="btn btn-primary" onclick="markAll('present')">تحضير الكل</button>
          <button class="btn btn-outline" onclick="markAll('')">مسح الأسبوع</button>
        </div>
      </div>

      <div style="margin-top:14px;">
        <label>البرامج المفعّلة في هذا الأسبوع فقط (إلغاء أي برنامج يوزّع نسبته على الباقي في هذا الأسبوع)</label>
        <div id="weekProgramsToggles" class="prog-toggle-grid"></div>
      </div>
    </div>

    <div id="midadAdminCard" class="card hidden">
      <h3>إعدادات مسموع "مداد" وأسئلة الطلاب لهذا الأسبوع</h3>
      <div class="grid-2">
        <div>
          <label>عنوان الحلقة</label>
          <input type="text" id="midadTitle" placeholder="مثال: الحلقة الأولى - مداد">
        </div>
        <div>
          <label>رابط اليوتيوب</label>
          <input type="url" id="midadUrl" placeholder="https://www.youtube.com/watch?v=...">
        </div>
      </div>
      <div class="grid-2" style="margin-top:12px;">
        <div>
          <label>حالة فتح المقطع</label>
          <select id="midadLockMode">
            <option value="auto">تلقائي (الإثنين والثلاثاء فقط)</option>
            <option value="open">فتح استثنائي</option>
            <option value="closed">إغلاق يدوي</option>
          </select>
        </div>
        <div>
          <label>ملخص/محاور المقطع (لتوليد سؤالين مختلفين لكل طالب)</label>
          <input type="text" id="midadSummary" placeholder="اكتب فكرة أو موضوع المقطع...">
        </div>
      </div>
      <div class="row-actions" style="margin-top:12px;">
        <button class="btn btn-gold" onclick="saveMidadInfo()">حفظ إعدادات الحلقة</button>
        <button class="btn btn-outline" onclick="generateStudentQuizzes()">⚡ توليد سؤالين مختلفين لكل طالب</button>
      </div>
      <div id="quizEditorList" style="margin-top:14px;"></div>
    </div>

    <div class="card">
      <h2 id="attHeading">سجل التحضير</h2>
      <div class="table-wrap">
        <table>
          <thead>
            <tr>
              <th>#</th>
              <th class="name-col">اسم الطالب</th>
              <th>الحالة / درجة مداد التلقائية</th>
            </tr>
          </thead>
          <tbody id="attendanceBody"></tbody>
        </table>
      </div>
    </div>

    <div id="midadReviewCard" class="card hidden">
      <h3>📝 تقييم فوائد الطلاب لهذا الأسبوع</h3>
      <div id="adminBenefitsList"></div>
    </div>
  </section>

  <!-- 4. أرشيف الفوائد (مشرف فقط) -->
  <section id="page-benefitsArchive" class="page">
    <div class="card">
      <h2>📚 أرشيف الفوائد المحفوظة (مرجع دائم)</h2>
      <div class="grid-3" style="margin-bottom:12px;">
        <input type="text" id="archSearch" placeholder="ابحث باسم الطالب أو نص الفائدة..." oninput="renderBenefitsArchive()">
        <select id="archWeekFilter" onchange="renderBenefitsArchive()">
          <option value="all">كل الأسابيع</option>
        </select>
        <select id="archRatingFilter" onchange="renderBenefitsArchive()">
          <option value="all">كل التقييمات</option>
          <option value="rated">المقيّمة فقط</option>
          <option value="unrated">غير المقيّمة</option>
        </select>
      </div>
      <div id="benefitsArchiveList"></div>
    </div>
  </section>

  <!-- 5. الأسابيع والإجازات (مشرف فقط) -->
  <section id="page-weeks" class="page">
    <div class="card">
      <h2>📅 إدارة الأسابيع والإجازات</h2>
      <div class="stats-grid" id="weeksSummaryCards"></div>
      <div class="table-wrap">
        <table>
          <thead>
            <tr>
              <th>الأسبوع</th>
              <th>الحالة</th>
              <th class="name-col">ملاحظة / اسم الإجازة</th>
              <th>الإجراء</th>
            </tr>
          </thead>
          <tbody id="weeksBody"></tbody>
        </table>
      </div>
    </div>
  </section>

  <!-- 6. الطلاب والرموز (مشرف فقط) -->
  <section id="page-students" class="page">
    <div class="card">
      <h2>إضافة طالب جديد</h2>
      <div class="row-actions">
        <input type="text" id="newStudentName" placeholder="اسم الطالب الجديد" style="max-width:260px;">
        <input type="text" id="newStudentCode" placeholder="رمز سري (اختياري)" style="max-width:160px;">
        <button class="btn btn-primary" onclick="addStudent()">+ إضافة الطالب</button>
      </div>
    </div>
    <div class="card">
      <h2>قائمة الطلاب وتعديل الرموز</h2>
      <div class="table-wrap">
        <table>
          <thead>
            <tr>
              <th>#</th>
              <th class="name-col">اسم الطالب</th>
              <th>الرمز السري</th>
              <th>إجراء</th>
            </tr>
          </thead>
          <tbody id="studentsBody"></tbody>
        </table>
      </div>
    </div>
  </section>

  <!-- 7. الخصومات (مشرف فقط) -->
  <section id="page-deductions" class="page">
    <div class="card">
      <h2>إضافة خصم لطالب</h2>
      <div class="grid-3">
        <div><label>الطالب</label><select id="dedStudent"></select></div>
        <div><label>الخصم (%)</label><input type="number" id="dedAmount" min="0.5" max="100" step="0.5" value="2"></div>
        <div><label>السبب</label><input type="text" id="dedReason" placeholder="السبب"></div>
      </div>
      <button class="btn btn-danger" style="margin-top:12px;" onclick="addDeduction()">تسجيل الخصم</button>
    </div>
    <div class="card">
      <h2>سجل الخصومات</h2>
      <div class="table-wrap">
        <table>
          <thead><tr><th class="name-col">الطالب</th><th>الخصم</th><th>السبب</th><th>التاريخ</th><th>حذف</th></tr></thead>
          <tbody id="deductionsBody"></tbody>
        </table>
      </div>
    </div>
  </section>

  <!-- 8. الإعدادات والمزامنة (مشرف فقط) -->
  <section id="page-settings" class="page">
    <div class="card">
      <h2>👁️ التحكم في ظهور النتائج للطلاب</h2>
      <div class="row-actions">
        <button id="toggleResultsBtn" class="btn btn-gold" onclick="toggleResultsVisibility()">تبديل حالة النتائج</button>
        <span id="resultsStateText" class="pill pill-green">النتائج ظاهرة</span>
      </div>
    </div>

    <div class="card">
      <h2>☁️ المزامنة السحابية (حفظ فوري للجميع عبر Supabase REST)</h2>
      <p style="font-size:13px; color:var(--muted); margin-top:0;">اختياري: اربط جدول <code>halaqa_state(id text primary key, payload jsonb)</code> حتى يُحفظ تحديثك مرة واحدة ويظهر للجميع دون تكرار.</p>
      <div class="grid-2">
        <div><label>Supabase Project URL</label><input type="url" id="sbUrl" placeholder="https://xxxx.supabase.co"></div>
        <div><label>Supabase Anon Key</label><input type="text" id="sbKey" placeholder="eyJhbGciOi..."></div>
      </div>
      <div class="row-actions" style="margin-top:12px;">
        <button class="btn btn-primary" onclick="saveCloudConfig()">حفظ ومزامنة الآن</button>
        <button class="btn btn-outline" onclick="pullFromCloud()">سحب أحدث نسخة</button>
      </div>
    </div>

    <div class="card">
      <h2>المشرفون والهوية</h2>
      <div class="grid-2">
        <div><label>المشرف العام</label><input type="text" id="admin1Name"></div>
        <div><label>رمز المشرف العام</label><input type="text" id="admin1Code"></div>
        <div><label>المشرف الثاني</label><input type="text" id="admin2Name"></div>
        <div><label>رمز المشرف الثاني</label><input type="text" id="admin2Code"></div>
        <div><label>اسم الحلقة</label><input type="text" id="cfgSiteTitle"></div>
        <div><label>نسبة متأخر (%)</label><input type="number" id="cfgLatePct" min="0" max="99" value="50"></div>
      </div>
      <div class="row-actions" style="margin-top:12px;">
        <button class="btn btn-primary" onclick="saveAdmins()">حفظ المشرفين</button>
        <button class="btn btn-gold" onclick="saveSettings()">حفظ الإعدادات</button>
        <input type="file" accept="image/*" onchange="uploadLogo(event)" style="max-width:240px;">
        <button class="btn btn-danger" onclick="resetAllData()">إعادة ضبط</button>
      </div>
    </div>
  </section>
</main>

<div id="toast" class="toast"></div>

<script>
const STORAGE_KEY = 'anas_halaqa_v4';
const CATEGORIES = ['monMaghrib', 'monIsha', 'wed', 'early', 'midad'];
const CATEGORY_LABELS = {
  monMaghrib: 'الإثنين (مغرب)',
  monIsha: 'الإثنين (عشاء)',
  wed: 'الأربعاء',
  early: 'التبكير',
  midad: 'مداد'
};
const INITIAL_NAMES = [
  "إبراهيم الفوزان", "حكيم الباحوث", "أمين الخويلدي", "ماهر الشبرمي",
  "أصيل الحبيب", "باسل العليان", "عبدالله الفوزان", "أحمد الوليعي",
  "البراء المهنا", "محمد الحروب", "بسام الحمود", "أديب السديري",
  "محمد العبود", "ريان اليحيى", "عزام الرشودي", "عدنان الشبرمي",
  "عبدالله الحسين", "محمد العجلان", "فهد الروق", "بسام الحماد",
  "محمد الفريدي", "أديب النقيدان", "فيصل الفوزان"
];

function defaultState() {
  return {
    siteTitle: 'حلقة أنس بن مالك',
    logo: '',
    latePct: 50,
    hideResults: false,
    cloud: { url: '', key: '' },
    admins: [
      { name: 'أبو عمر السديري', code: '1111' },
      { name: 'إبراهيم أمريخي', code: '2222' }
    ],
    students: INITIAL_NAMES.map((name, idx) => ({ id: idx + 1, name, code: String(1001 + idx) })),
    attendance: {},
    disabledPrograms: {}, // { weekNum: { categoryKey: true } }
    deductions: [],
    midad: {},
    midadProgress: {},
    holidays: {},
    benefits: []
  };
}

let state = loadState();
let session = null;
let syncTimer = null;
let syncInFlight = false;
let syncPending = false;

function loadState() {
  try {
    const raw = localStorage.getItem(STORAGE_KEY);
    const parsed = raw ? { ...defaultState(), ...JSON.parse(raw) } : defaultState();
    if (!parsed.disabledPrograms) parsed.disabledPrograms = {};
    return parsed;
  } catch { return defaultState(); }
}

function setSyncBadge(text) {
  document.getElementById('syncBadge').textContent = text;
}

function saveState(immediateCloud = false) {
  try { localStorage.setItem(STORAGE_KEY, JSON.stringify(state)); } catch {}
  setSyncBadge('محفوظ محلياً');
  if (!state.cloud?.url || !state.cloud?.key) return;
  clearTimeout(syncTimer);

  const runSync = async () => {
    if (syncInFlight) { syncPending = true; return; }
    syncInFlight = true;
    setSyncBadge('جاري الحفظ...');
    try {
      const endpoint = `${state.cloud.url.replace(/\/$/, '')}/rest/v1/halaqa_state?on_conflict=id`;
      const res = await fetch(endpoint, {
        method: 'POST',
        headers: {
          'Content-Type': 'application/json',
          'apikey': state.cloud.key,
          'Authorization': `Bearer ${state.cloud.key}`,
          'Prefer': 'resolution=merge-duplicates'
        },
        body: JSON.stringify([{ id: 'main', payload: state, updated_at: new Date().toISOString() }])
      });
      setSyncBadge(res.ok ? 'مزامن سحابياً ✓' : 'خطأ مزامنة');
    } catch {
      setSyncBadge('تعذر المزامنة');
    } finally {
      syncInFlight = false;
      if (syncPending) { syncPending = false; runSync(); }
    }
  };

  if (immediateCloud) runSync();
  else syncTimer = setTimeout(runSync, 450);
}

async function pullFromCloud() {
  if (!state.cloud?.url || !state.cloud?.key) return toast('أدخل بيانات Supabase أولاً');
  setSyncBadge('جاري السحب...');
  try {
    const endpoint = `${state.cloud.url.replace(/\/$/, '')}/rest/v1/halaqa_state?id=eq.main&select=payload`;
    const res = await fetch(endpoint, {
      headers: { 'apikey': state.cloud.key, 'Authorization': `Bearer ${state.cloud.key}` }
    });
    const rows = await res.json();
    if (Array.isArray(rows) && rows[0]?.payload) {
      state = { ...defaultState(), ...rows[0].payload };
      localStorage.setItem(STORAGE_KEY, JSON.stringify(state));
      applyBranding(); populateWeekSelects(); renderLeaderboard();
      setSyncBadge('مزامن سحابياً ✓');
      toast('تم سحب أحدث نسخة بنجاح');
    }
  } catch { setSyncBadge('خطأ سحب'); toast('تعذر السحب من السحابة'); }
}

function toast(msg) {
  const el = document.getElementById('toast');
  el.textContent = msg; el.style.display = 'block';
  clearTimeout(toast._t);
  toast._t = setTimeout(() => el.style.display = 'none', 2500);
}

function isWeekHoliday(w) { return Boolean(state.holidays?.[w]?.isHoliday); }
function isProgramDisabled(week, cat) { return Boolean(state.disabledPrograms?.[week]?.[cat]); }

function populateWeekSelects() {
  const attSel = document.getElementById('attWeek');
  const stSel = document.getElementById('stWeekSelect');
  const archSel = document.getElementById('archWeekFilter');
  const prevAtt = attSel.value || '1';
  const prevSt = stSel.value || '1';
  const opts = Array.from({ length: 15 }, (_, i) => {
    const w = i + 1;
    return `<option value="${w}">الأسبوع ${w}${isWeekHoliday(w) ? ' (إجازة)' : ''}</option>`;
  }).join('');
  attSel.innerHTML = opts; stSel.innerHTML = opts;
  archSel.innerHTML = `<option value="all">كل الأسابيع</option>` + opts;
  attSel.value = prevAtt; stSel.value = prevSt;
}

function applyBranding() {
  document.getElementById('siteTitle').textContent = state.siteTitle;
  const logo = document.getElementById('headerLogo');
  logo.innerHTML = state.logo ? `<img src="${state.logo}" alt="شعار">` : (state.siteTitle.trim().charAt(0) || 'ح');
  const hidden = Boolean(state.hideResults);
  document.getElementById('resultsHiddenBox').classList.toggle('hidden', !hidden);
  document.getElementById('resultsVisibleBox').classList.toggle('hidden', hidden);
  const badge = document.getElementById('resultsStateText');
  badge.textContent = hidden ? 'النتائج مخفية' : 'النتائج ظاهرة';
  badge.className = `pill ${hidden ? 'pill-warn' : 'pill-green'}`;
}

function showPage(id) {
  const adminOnly = ['attendance', 'benefitsArchive', 'weeks', 'students', 'deductions', 'settings'];
  if (adminOnly.includes(id) && (!session || session.role !== 'admin')) return toast('هذه الصفحة للمشرفين فقط');
  document.querySelectorAll('.page').forEach(p => p.classList.remove('active'));
  document.getElementById('page-' + id).classList.add('active');
  document.querySelectorAll('.nav-btn').forEach(b => b.classList.toggle('active', b.dataset.page === id));
  if (id === 'leaderboard') renderLeaderboard();
  if (id === 'student') renderStudentPortal();
  if (id === 'attendance') renderAttendance();
  if (id === 'benefitsArchive') renderBenefitsArchive();
  if (id === 'weeks') renderWeeks();
  if (id === 'students') renderStudents();
  if (id === 'deductions') renderDeductions();
  if (id === 'settings') renderSettings();
}

function getWeekProgramScore(studentId, week, cat) {
  if (isWeekHoliday(week) || isProgramDisabled(week, cat)) return null;
  if (cat === 'midad') {
    const prog = state.midadProgress?.[week]?.[studentId];
    const hasBenefit = state.benefits.some(b => b.week === week && b.studentId === studentId);
    const manual = state.attendance?.[week]?.midad?.[studentId];
    if (!prog?.listened && !hasBenefit && !manual) return null;
    if (prog?.listened || hasBenefit) {
      return (prog?.listened ? 75 : 0) + (prog?.quizDone ? 10 : 0) + (hasBenefit ? 15 : 0);
    }
    if (manual === 'present') return 100;
    if (manual === 'late') return Number(state.latePct || 50);
    return 0;
  }
  const val = state.attendance?.[week]?.[cat]?.[studentId];
  if (!val) return null;
  if (val === 'present') return 100;
  if (val === 'late') return Number(state.latePct || 50);
  return 0;
}

function getStudentStats(student) {
  const catSums = { monMaghrib: 0, monIsha: 0, wed: 0, early: 0, midad: 0 };
  const catCounts = { monMaghrib: 0, monIsha: 0, wed: 0, early: 0, midad: 0 };
  let totalWeighted = 0;
  let activeWeeksCount = 0;

  for (let w = 1; w <= 15; w++) {
    if (isWeekHoliday(w)) continue;
    const activeCats = CATEGORIES.filter(c => !isProgramDisabled(w, c));
    if (!activeCats.length) continue;
    const weightPerCat = 100 / activeCats.length;
    let weekScore = 0;
    let hasAnyEntry = false;

    activeCats.forEach(c => {
      const score = getWeekProgramScore(student.id, w, c);
      if (score !== null) {
        hasAnyEntry = true;
        catSums[c] += score;
        catCounts[c]++;
        weekScore += (score / 100) * weightPerCat;
      }
    });

    if (hasAnyEntry) {
      activeWeeksCount++;
      totalWeighted += weekScore;
    }
  }

  const cats = {};
  CATEGORIES.forEach(c => {
    cats[c] = catCounts[c] ? (catSums[c] / catCounts[c]) * 0.2 : 0;
  });

  const rawFinal = activeWeeksCount ? (totalWeighted / activeWeeksCount) : 0;
  const ded = state.deductions.filter(d => d.studentId === student.id).reduce((s, d) => s + Number(d.amount || 0), 0);
  return { student, cats, ded, final: Math.max(0, rawFinal - ded) };
}

function getRankedList() {
  return state.students.map(getStudentStats).sort((a, b) => b.final - a.final || a.student.name.localeCompare(b.student.name, 'ar'));
}

function renderLeaderboard() {
  const ranked = getRankedList();
  const q = (document.getElementById('searchLeaderboard').value || '').trim();
  const filtered = q ? ranked.filter(r => r.student.name.includes(q)) : ranked;
  const total = ranked.length;
  const activeWeeks = Array.from({ length: 15 }, (_, i) => i + 1).filter(w => !isWeekHoliday(w)).length;
  const avgFinal = total ? ranked.reduce((s, r) => s + r.final, 0) / total : 0;
  const sumDed = ranked.reduce((s, r) => s + r.ded, 0);

  document.getElementById('summaryCards').innerHTML = `
    <div class="stat-card"><div class="stat-label">إجمالي الطلاب</div><div class="stat-value">${total}</div></div>
    <div class="stat-card gold"><div class="stat-label">متوسط النسبة</div><div class="stat-value">${avgFinal.toFixed(1)}%</div></div>
    <div class="stat-card"><div class="stat-label">الأسابيع المحتسبة</div><div class="stat-value">${activeWeeks} / 15</div></div>
    <div class="stat-card danger"><div class="stat-label">إجمالي الخصومات</div><div class="stat-value">${sumDed.toFixed(1)}%</div></div>
  `;

  const medals = ['🥇', '🥈', '🥉'];
  document.getElementById('podium').innerHTML = ranked.slice(0, 3).map((r, i) => `
    <div class="podium-item"><div class="podium-rank">${medals[i]} المركز ${i+1}</div><div class="podium-name">${r.student.name}</div><div class="podium-score">${r.final.toFixed(1)}%</div></div>
  `).join('');

  document.getElementById('leaderboardBody').innerHTML = filtered.map(r => {
    const rank = ranked.findIndex(x => x.student.id === r.student.id) + 1;
    return `<tr>
      <td><strong>${rank}</strong></td><td class="name-col">${r.student.name}</td>
      <td>${r.cats.monMaghrib.toFixed(1)}%</td><td>${r.cats.monIsha.toFixed(1)}%</td><td>${r.cats.wed.toFixed(1)}%</td>
      <td>${r.cats.early.toFixed(1)}%</td><td>${r.cats.midad.toFixed(1)}%</td>
      <td style="color:${r.ded ? 'var(--danger)' : 'var(--muted)'}">${r.ded ? '-' + r.ded.toFixed(1) + '%' : '0%'}</td>
      <td><span class="pill pill-green">${r.final.toFixed(1)}%</span></td>
    </tr>`;
  }).join('');

  const avgCat = c => total ? (ranked.reduce((s, r) => s + r.cats[c], 0) / total).toFixed(1) : '0.0';
  document.getElementById('leaderboardFoot').innerHTML = total ? `<tr><td>—</td><td class="name-col">المتوسط العام</td><td>${avgCat('monMaghrib')}%</td><td>${avgCat('monIsha')}%</td><td>${avgCat('wed')}%</td><td>${avgCat('early')}%</td><td>${avgCat('midad')}%</td><td>-${sumDed.toFixed(1)}%</td><td>${avgFinal.toFixed(1)}%</td></tr>` : '';
}

function loginByCode() {
  const code = document.getElementById('loginCode').value.trim();
  const admin = state.admins.find(a => a.code === code);
  if (admin) { session = { role: 'admin', name: admin.name }; updateAuthUI(); showPage('attendance'); return toast('مرحباً ' + admin.name); }
  const st = state.students.find(s => s.code === code);
  if (st) { session = { role: 'student', studentId: st.id, name: st.name }; updateAuthUI(); renderStudentPortal(); return toast('أهلاً ' + st.name); }
  toast('الرمز غير صحيح');
}

function logout() { session = null; document.getElementById('loginCode').value = ''; updateAuthUI(); showPage('leaderboard'); }

function updateAuthUI() {
  const isAdmin = session?.role === 'admin';
  document.querySelectorAll('.admin-only').forEach(el => el.classList.toggle('hidden', !isAdmin));
  const badge = document.getElementById('userBadge');
  const out = document.getElementById('logoutBtn');
  if (session) { badge.textContent = (isAdmin ? 'مشرف: ' : 'طالب: ') + session.name; badge.classList.remove('hidden'); out.classList.remove('hidden'); }
  else { badge.classList.add('hidden'); out.classList.add('hidden'); }
}

function isMidadOpen(week) {
  if (isWeekHoliday(week) || isProgramDisabled(week, 'midad')) return false;
  const mode = state.midad?.[week]?.lockMode || 'auto';
  if (mode === 'open') return true;
  if (mode === 'closed') return false;
  const d = new Date().getDay();
  return d === 1 || d === 2;
}

function getStudentQuestions(week, studentId) {
  const custom = state.midad?.[week]?.quizzes?.[studentId];
  if (Array.isArray(custom) && custom.length >= 2) return custom.slice(0, 2);
  const topic = state.midad?.[week]?.summary || state.midad?.[week]?.title || `الأسبوع ${week}`;
  const bank = [
    `ما أبرز فكرة وردت في (${topic})؟`,
    `كيف تطبق ما سمعته في (${topic}) خلال هذا الأسبوع؟`,
    `اذكر مثالاً أو قصة ذُكرت في (${topic}).`,
    `ما التنبيه الذي شدّك في (${topic})؟`
  ];
  return [bank[studentId % bank.length], bank[(studentId + 1) % bank.length]];
}

function renderStudentPortal() {
  const loginCard = document.getElementById('loginCard');
  const portal = document.getElementById('studentPortal');
  if (!session || session.role !== 'student') { loginCard.classList.remove('hidden'); portal.classList.add('hidden'); return; }
  loginCard.classList.add('hidden'); portal.classList.remove('hidden');

  const ranked = getRankedList();
  const idx = ranked.findIndex(r => r.student.id === session.studentId);
  const r = ranked[idx];
  document.getElementById('stName').textContent = r.student.name;
  document.getElementById('stRank').textContent = `المركز ${idx + 1} من ${ranked.length}`;
  document.getElementById('stTotal').textContent = r.final.toFixed(1) + '%';

  document.getElementById('stBreakdown').innerHTML = `
    <div class="stat-card"><div class="stat-label">الإثنين مغرب</div><div class="stat-value">${r.cats.monMaghrib.toFixed(1)}%</div></div>
    <div class="stat-card"><div class="stat-label">الإثنين عشاء</div><div class="stat-value">${r.cats.monIsha.toFixed(1)}%</div></div>
    <div class="stat-card"><div class="stat-label">الأربعاء</div><div class="stat-value">${r.cats.wed.toFixed(1)}%</div></div>
    <div class="stat-card gold"><div class="stat-label">التبكير</div><div class="stat-value">${r.cats.early.toFixed(1)}%</div></div>
    <div class="stat-card gold"><div class="stat-label">مداد</div><div class="stat-value">${r.cats.midad.toFixed(1)}%</div></div>
    <div class="stat-card danger"><div class="stat-label">الخصومات</div><div class="stat-value">-${r.ded.toFixed(1)}%</div></div>
  `;

  const week = Number(document.getElementById('stWeekSelect').value || 1);
  const info = state.midad?.[week] || {};
  const open = isMidadOpen(week);
  const prog = state.midadProgress?.[week]?.[session.studentId] || {};
  const hasBenefit = state.benefits.some(b => b.week === week && b.studentId === session.studentId);

  document.getElementById('stepListen').className = `step-chip ${prog.listened ? 'done' : 'active'}`;
  document.getElementById('stepQuiz').className = `step-chip ${prog.quizDone ? 'done' : (prog.listened ? 'active' : '')}`;
  document.getElementById('stepBenefit').className = `step-chip ${hasBenefit ? 'done' : (prog.quizDone ? 'active' : '')}`;

  const box = document.getElementById('midadStatusBox');
  const flow = document.getElementById('midadFlowArea');
  if (isWeekHoliday(week)) {
    box.innerHTML = `<div class="alert alert-warn">🌴 الأسبوع ${week} إجازة ولا يُحتسب.</div>`;
    flow.classList.add('hidden');
  } else if (isProgramDisabled(week, 'midad')) {
    box.innerHTML = `<div class="alert alert-warn">تم إلغاء برنامج مداد في الأسبوع ${week} وتوزيع نسبته على بقية البرامج.</div>`;
    flow.classList.add('hidden');
  } else if (!open) {
    box.innerHTML = `<div class="alert alert-warn">🔒 المقطع مغلق (متاح الإثنين والثلاثاء فقط).</div>`;
    flow.classList.add('hidden');
  } else {
    box.innerHTML = `<div class="alert alert-info"><strong>${escapeHtml(info.title || 'مسموع مداد')}</strong>${info.url ? `<div style="margin-top:6px;"><a href="${escapeAttr(info.url)}" target="_blank" class="btn btn-primary btn-sm">▶ فتح المقطع</a></div>` : ''}</div>`;
    flow.classList.remove('hidden');
    document.getElementById('listenedBadge').classList.toggle('hidden', !prog.listened);
    document.getElementById('markListenedBtn').classList.toggle('hidden', Boolean(prog.listened));

    const quizBox = document.getElementById('quizBox');
    quizBox.classList.toggle('hidden', !prog.listened);
    const qs = getStudentQuestions(week, session.studentId);
    document.getElementById('quizQuestions').innerHTML = qs.map((q, i) => `
      <div style="margin-bottom:8px;"><label>سؤال ${i+1}: ${escapeHtml(q)}</label><input type="text" id="qa_${i}" value="${escapeAttr(prog.quizAnswers?.[i] || '')}" placeholder="اكتب إجابتك..."></div>
    `).join('');
    document.getElementById('quizResultText').textContent = prog.quizDone ? '✓ تم اعتماد الاختبار (2%)' : '';

    document.getElementById('benefitBox').classList.toggle('hidden', !prog.quizDone);
  }

  const weekBenefits = state.benefits.filter(b => b.week === week);
  document.getElementById('studentBenefitsList').innerHTML = weekBenefits.length ? weekBenefits.map(b => {
    const st = state.students.find(s => s.id === b.studentId);
    return `<div class="benefit-item"><div class="benefit-head"><strong>${st ? escapeHtml(st.name) : 'طالب'}</strong><span class="benefit-meta">${b.date} ${b.rating ? `<span class="pill pill-gold">${b.rating}</span>` : ''}</span></div><div>${escapeHtml(b.text)}</div>${b.note ? `<div class="admin-note"><strong>ملاحظة المشرف:</strong> ${escapeHtml(b.note)}</div>` : ''}</div>`;
  }).join('') : `<p style="color:var(--muted);">لا توجد فوائد لهذا الأسبوع بعد.</p>`;
}

function markListened() {
  const week = Number(document.getElementById('stWeekSelect').value || 1);
  if (!state.midadProgress[week]) state.midadProgress[week] = {};
  state.midadProgress[week][session.studentId] = { ...(state.midadProgress[week][session.studentId] || {}), listened: true };
  saveState(true); renderStudentPortal(); toast('تم تأكيد السماع (15%) — انتقل للاختبار');
}

function submitQuiz() {
  const week = Number(document.getElementById('stWeekSelect').value || 1);
  const a0 = (document.getElementById('qa_0')?.value || '').trim();
  const a1 = (document.getElementById('qa_1')?.value || '').trim();
  if (!a0 || !a1) return toast('أجب عن السؤالين أولاً');
  if (!state.midadProgress[week]) state.midadProgress[week] = {};
  state.midadProgress[week][session.studentId] = { ...(state.midadProgress[week][session.studentId] || {}), listened: true, quizDone: true, quizAnswers: [a0, a1] };
  saveState(true); renderStudentPortal(); toast('تم اعتماد الاختبار (2%) — يمكنك الآن كتابة الفائدة');
}

function submitBenefit() {
  const week = Number(document.getElementById('stWeekSelect').value || 1);
  const prog = state.midadProgress?.[week]?.[session.studentId];
  if (!prog?.listened || !prog?.quizDone) return toast('أكمل السماع والاختبار أولاً');
  const text = document.getElementById('benefitText').value.trim();
  if (!text) return toast('اكتب الفائدة أولاً');
  state.benefits.unshift({ id: Date.now(), week, studentId: session.studentId, text, date: new Date().toLocaleDateString('ar-SA'), rating: '', note: '' });
  saveState(true); document.getElementById('benefitText').value = ''; renderStudentPortal(); toast('تم حفظ الفائدة ومشاركتها');
}

function renderWeekProgramToggles(week) {
  const activeCount = CATEGORIES.filter(c => !isProgramDisabled(week, c)).length || 1;
  const share = (100 / activeCount).toFixed(1);
  document.getElementById('weekProgramsToggles').innerHTML = CATEGORIES.map(cat => {
    const disabled = isProgramDisabled(week, cat);
    return `<div class="prog-toggle-item ${disabled ? 'disabled' : ''}">
      <div>
        <strong>${CATEGORY_LABELS[cat]}</strong>
        <div style="font-size:12px; color:var(--muted);">${disabled ? 'ملغى في هذا الأسبوع' : `نسبته في الأسبوع: ${share}%`}</div>
      </div>
      <button class="btn btn-sm ${disabled ? 'btn-primary' : 'btn-outline'}" onclick="toggleWeekProgram(${week}, '${cat}')">
        ${disabled ? 'تفعيل' : 'إلغاء'}
      </button>
    </div>`;
  }).join('');
}

function toggleWeekProgram(week, cat) {
  if (!state.disabledPrograms[week]) state.disabledPrograms[week] = {};
  state.disabledPrograms[week][cat] = !state.disabledPrograms[week][cat];
  saveState(true);
  renderAttendance();
  toast(state.disabledPrograms[week][cat] ? `تم إلغاء ${CATEGORY_LABELS[cat]} في الأسبوع ${week}` : `تمت إعادة ${CATEGORY_LABELS[cat]} في الأسبوع ${week}`);
}

function renderAttendance() {
  const week = Number(document.getElementById('attWeek').value || 1);
  const cat = document.getElementById('attCategory').value;
  const isMidad = cat === 'midad';
  const banner = document.getElementById('attHolidayBanner');
  banner.classList.toggle('hidden', !isWeekHoliday(week));
  if (isWeekHoliday(week)) banner.innerHTML = `🌴 الأسبوع ${week} إجازة ومستبعد من النتيجة.`;

  renderWeekProgramToggles(week);

  document.getElementById('midadAdminCard').classList.toggle('hidden', !isMidad);
  document.getElementById('midadReviewCard').classList.toggle('hidden', !isMidad);

  if (isMidad) {
    const info = state.midad?.[week] || {};
    document.getElementById('midadTitle').value = info.title || '';
    document.getElementById('midadUrl').value = info.url || '';
    document.getElementById('midadLockMode').value = info.lockMode || 'auto';
    document.getElementById('midadSummary').value = info.summary || '';
    renderQuizEditor(week);
    renderAdminBenefits(week);
  }

  const weekData = state.attendance?.[week]?.[cat] || {};
  document.getElementById('attendanceBody').innerHTML = state.students.map((st, i) => {
    if (isMidad) {
      const p = state.midadProgress?.[week]?.[st.id] || {};
      const b = state.benefits.some(x => x.week === week && x.studentId === st.id);
      const pts = (p.listened ? 15 : 0) + (p.quizDone ? 2 : 0) + (b ? 3 : 0);
      return `<tr><td>${i+1}</td><td class="name-col">${st.name}</td><td><span class="pill pill-green">${pts} / 20</span> (${p.listened?'سماع✓':'—'} | ${p.quizDone?'اختبار✓':'—'} | ${b?'فائدة✓':'—'})</td></tr>`;
    }
    const cur = weekData[st.id] || '';
    return `<tr><td>${i+1}</td><td class="name-col">${st.name}</td><td><div class="status-group">
      <button class="status-btn ${cur==='present'?'present':''}" onclick="setStatus(${week},'${cat}',${st.id},'present')">حاضر</button>
      <button class="status-btn ${cur==='late'?'late':''}" onclick="setStatus(${week},'${cat}',${st.id},'late')">متأخر</button>
      <button class="status-btn ${cur==='absent'?'absent':''}" onclick="setStatus(${week},'${cat}',${st.id},'absent')">غائب</button>
    </div></td></tr>`;
  }).join('');
}

function generateStudentQuizzes() {
  const week = Number(document.getElementById('attWeek').value || 1);
  if (!state.midad[week]) state.midad[week] = {};
  state.midad[week].summary = document.getElementById('midadSummary').value.trim();
  state.midad[week].quizzes = {};
  state.students.forEach(st => { state.midad[week].quizzes[st.id] = getStudentQuestions(week, st.id); });
  saveState(true); renderQuizEditor(week); toast('تم توليد سؤالين مختلفين لكل طالب');
}

function renderQuizEditor(week) {
  const el = document.getElementById('quizEditorList');
  el.innerHTML = state.students.map(st => {
    const qs = getStudentQuestions(week, st.id);
    return `<div class="benefit-item"><strong>${st.name}</strong><div class="grid-2" style="margin-top:6px;">
      <input type="text" value="${escapeAttr(qs[0])}" onchange="updateStudentQ(${week},${st.id},0,this.value)">
      <input type="text" value="${escapeAttr(qs[1])}" onchange="updateStudentQ(${week},${st.id},1,this.value)">
    </div></div>`;
  }).join('');
}

function updateStudentQ(week, studentId, idx, val) {
  if (!state.midad[week]) state.midad[week] = {};
  if (!state.midad[week].quizzes) state.midad[week].quizzes = {};
  const cur = getStudentQuestions(week, studentId);
  cur[idx] = val;
  state.midad[week].quizzes[studentId] = cur;
  saveState();
}

function setStatus(week, cat, studentId, status) {
  if (!state.attendance[week]) state.attendance[week] = {};
  if (!state.attendance[week][cat]) state.attendance[week][cat] = {};
  state.attendance[week][cat][studentId] = status;
  saveState(true); renderAttendance();
}

function markAll(status) {
  const week = Number(document.getElementById('attWeek').value || 1);
  const cat = document.getElementById('attCategory').value;
  if (!state.attendance[week]) state.attendance[week] = {};
  state.attendance[week][cat] = {};
  if (status) state.students.forEach(st => state.attendance[week][cat][st.id] = status);
  saveState(true); renderAttendance();
}

function saveMidadInfo() {
  const week = Number(document.getElementById('attWeek').value || 1);
  state.midad[week] = {
    ...(state.midad[week] || {}),
    title: document.getElementById('midadTitle').value.trim(),
    url: document.getElementById('midadUrl').value.trim(),
    lockMode: document.getElementById('midadLockMode').value,
    summary: document.getElementById('midadSummary').value.trim()
  };
  saveState(true); toast('تم حفظ إعدادات الحلقة');
}

function renderAdminBenefits(week) {
  const list = state.benefits.filter(b => b.week === week);
  document.getElementById('adminBenefitsList').innerHTML = list.length ? list.map(b => {
    const st = state.students.find(s => s.id === b.studentId);
    return `<div class="benefit-item"><div class="benefit-head"><strong>${st ? st.name : 'طالب'}</strong><span class="benefit-meta">${b.date}</span></div><div>${escapeHtml(b.text)}</div><div class="grid-3" style="margin-top:8px;">
      <select id="br_${b.id}"><option value="" ${!b.rating?'selected':''}>بدون تقييم</option><option value="⭐ ممتاز" ${b.rating==='⭐ ممتاز'?'selected':''}>⭐ ممتاز</option><option value="⭐⭐ متميز" ${b.rating==='⭐⭐ متميز'?'selected':''}>⭐⭐ متميز</option></select>
      <input type="text" id="bn_${b.id}" value="${escapeAttr(b.note || '')}" placeholder="ملاحظة...">
      <button class="btn btn-primary btn-sm" onclick="saveBenefitReview(${b.id})">حفظ</button>
    </div></div>`;
  }).join('') : `<p style="color:var(--muted);">لا توجد فوائد لهذا الأسبوع.</p>`;
}

function saveBenefitReview(id) {
  const b = state.benefits.find(x => x.id === id);
  if (!b) return;
  b.rating = document.getElementById('br_' + id).value;
  b.note = document.getElementById('bn_' + id).value.trim();
  saveState(true); toast('تم حفظ التقييم');
}

function renderBenefitsArchive() {
  const q = (document.getElementById('archSearch').value || '').trim();
  const wf = document.getElementById('archWeekFilter').value;
  const rf = document.getElementById('archRatingFilter').value;
  const items = state.benefits.filter(b => {
    const st = state.students.find(s => s.id === b.studentId);
    const name = st?.name || '';
    if (wf !== 'all' && String(b.week) !== wf) return false;
    if (rf === 'rated' && !b.rating) return false;
    if (rf === 'unrated' && b.rating) return false;
    if (q && !name.includes(q) && !b.text.includes(q)) return false;
    return true;
  });
  document.getElementById('benefitsArchiveList').innerHTML = items.length ? items.map(b => {
    const st = state.students.find(s => s.id === b.studentId);
    return `<div class="benefit-item"><div class="benefit-head"><strong>${escapeHtml(st?.name || 'طالب')} — الأسبوع ${b.week}</strong><span class="benefit-meta">${b.date} ${b.rating ? `<span class="pill pill-gold">${b.rating}</span>` : ''}</span></div><div>${escapeHtml(b.text)}</div>${b.note ? `<div class="admin-note">${escapeHtml(b.note)}</div>` : ''}</div>`;
  }).join('') : `<p style="color:var(--muted);">لا توجد فوائد مطابقة.</p>`;
}

function renderWeeks() {
  let holidays = 0;
  const rows = Array.from({ length: 15 }, (_, i) => {
    const w = i + 1;
    const info = state.holidays?.[w] || { isHoliday: false, note: '' };
    if (info.isHoliday) holidays++;
    return `<tr class="${info.isHoliday ? 'holiday-row' : ''}"><td><strong>الأسبوع ${w}</strong></td><td>${info.isHoliday ? '<span class="pill pill-warn">إجازة</span>' : '<span class="pill pill-green">محتسب</span>'}</td><td class="name-col"><input type="text" value="${escapeAttr(info.note || '')}" onchange="saveWeekNote(${w}, this.value)"></td><td><button class="btn ${info.isHoliday ? 'btn-primary' : 'btn-gold'} btn-sm" onclick="toggleWeekHoliday(${w})">${info.isHoliday ? 'إعادة للنتيجة' : 'تحويل لإجازة'}</button></td></tr>`;
  });
  document.getElementById('weeksSummaryCards').innerHTML = `<div class="stat-card"><div class="stat-label">محتسبة</div><div class="stat-value">${15-holidays}</div></div><div class="stat-card gold"><div class="stat-label">إجازات</div><div class="stat-value">${holidays}</div></div>`;
  document.getElementById('weeksBody').innerHTML = rows.join('');
}

function toggleWeekHoliday(w) {
  const cur = state.holidays?.[w] || { isHoliday: false, note: '' };
  state.holidays[w] = { ...cur, isHoliday: !cur.isHoliday };
  saveState(true); populateWeekSelects(); renderWeeks();
}

function saveWeekNote(w, note) {
  state.holidays[w] = { ...(state.holidays?.[w] || { isHoliday: false }), note: note.trim() };
  saveState();
}

function renderStudents() {
  document.getElementById('studentsBody').innerHTML = state.students.map((st, i) => `<tr><td>${i+1}</td><td class="name-col">${st.name}</td><td><input type="text" id="code_${st.id}" value="${escapeAttr(st.code)}" style="max-width:120px;"></td><td><button class="btn btn-primary btn-sm" onclick="updateStudentCode(${st.id})">حفظ</button> <button class="btn btn-danger btn-sm" onclick="deleteStudent(${st.id})">حذف</button></td></tr>`).join('');
}

function updateStudentCode(id) {
  const c = document.getElementById('code_' + id).value.trim();
  if (!c) return;
  state.students.find(s => s.id === id).code = c;
  saveState(true); toast('تم حفظ الرمز');
}

function addStudent() {
  const name = document.getElementById('newStudentName').value.trim();
  const code = document.getElementById('newStudentCode').value.trim() || String(1001 + state.students.length);
  if (!name) return;
  state.students.push({ id: Date.now(), name, code });
  saveState(true); document.getElementById('newStudentName').value = ''; renderStudents();
}

function deleteStudent(id) {
  if (!confirm('حذف الطالب؟')) return;
  state.students = state.students.filter(s => s.id !== id);
  saveState(true); renderStudents();
}

function renderDeductions() {
  document.getElementById('dedStudent').innerHTML = state.students.map(s => `<option value="${s.id}">${s.name}</option>`).join('');
  document.getElementById('deductionsBody').innerHTML = state.deductions.map(d => {
    const st = state.students.find(s => s.id === d.studentId);
    return `<tr><td class="name-col">${st?.name || 'محذوف'}</td><td>-${d.amount}%</td><td>${escapeHtml(d.reason || '—')}</td><td>${d.date}</td><td><button class="btn btn-danger btn-sm" onclick="deleteDeduction(${d.id})">حذف</button></td></tr>`;
  }).join('');
}

function addDeduction() {
  state.deductions.unshift({ id: Date.now(), studentId: Number(document.getElementById('dedStudent').value), amount: Number(document.getElementById('dedAmount').value), reason: document.getElementById('dedReason').value.trim(), date: new Date().toLocaleDateString('ar-SA') });
  saveState(true); renderDeductions();
}

function deleteDeduction(id) { state.deductions = state.deductions.filter(d => d.id !== id); saveState(true); renderDeductions(); }

function toggleResultsVisibility() {
  state.hideResults = !state.hideResults;
  saveState(true); applyBranding();
  toast(state.hideResults ? 'تم إخفاء النتائج عن الطلاب' : 'تم إظهار النتائج للطلاب');
}

function renderSettings() {
  document.getElementById('sbUrl').value = state.cloud?.url || '';
  document.getElementById('sbKey').value = state.cloud?.key || '';
  document.getElementById('admin1Name').value = state.admins[0].name;
  document.getElementById('admin1Code').value = state.admins[0].code;
  document.getElementById('admin2Name').value = state.admins[1].name;
  document.getElementById('admin2Code').value = state.admins[1].code;
  document.getElementById('cfgSiteTitle').value = state.siteTitle;
  document.getElementById('cfgLatePct').value = state.latePct;
}

function saveCloudConfig() {
  state.cloud = { url: document.getElementById('sbUrl').value.trim(), key: document.getElementById('sbKey').value.trim() };
  saveState(true);
}

function saveAdmins() {
  state.admins = [
    { name: document.getElementById('admin1Name').value.trim(), code: document.getElementById('admin1Code').value.trim() },
    { name: document.getElementById('admin2Name').value.trim(), code: document.getElementById('admin2Code').value.trim() }
  ];
  saveState(true); toast('تم حفظ المشرفين');
}

function saveSettings() {
  state.siteTitle = document.getElementById('cfgSiteTitle').value.trim() || 'حلقة أنس بن مالك';
  state.latePct = Number(document.getElementById('cfgLatePct').value || 50);
  saveState(true); applyBranding(); toast('تم حفظ الإعدادات');
}

function uploadLogo(e) {
  const f = e.target.files?.[0]; if (!f) return;
  const r = new FileReader(); r.onload = () => { state.logo = r.result; saveState(true); applyBranding(); }; r.readAsDataURL(f);
}

function resetAllData() {
  if (!confirm('مسح جميع البيانات؟')) return;
  state = defaultState(); saveState(true); populateWeekSelects(); applyBranding(); logout();
}

function escapeHtml(s) { return String(s).replace(/[&<>"']/g, m => ({ '&':'&amp;','<':'&lt;','>':'&gt;','"':'&quot;',"'":'&#39;' }[m])); }
function escapeAttr(s) { return escapeHtml(s); }

populateWeekSelects(); applyBranding(); renderLeaderboard();
if (state.cloud?.url && state.cloud?.key) pullFromCloud();
</script>
</body>
</html>
