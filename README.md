<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>SOFTWARE APPLICATION IN HEALTHCARE — HIM Assessment Portal</title>
  <script src="https://cdn.tailwindcss.com"></script>
  <script src="https://cdn.jsdelivr.net/npm/@emailjs/browser@4/dist/email.min.js"></script>
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800&display=swap" rel="stylesheet">
  <style>
    body {
      font-family: 'Inter', system-ui, -apple-system, sans-serif;
      background-color: #f4f7fa;
      color: #0f172a;
    }
    .exam-protected {
      -webkit-user-select: none;
      -moz-user-select: none;
      -ms-user-select: none;
      user-select: none;
    }
    .option-card {
      transition: all 0.15s ease;
    }
    .option-card:hover {
      border-color: #0d9488;
      background-color: #f0fdfa;
    }
    .option-radio:checked + .option-label {
      border-color: #0f766e;
      background-color: #ccfbf1;
      font-weight: 600;
      color: #115e59;
    }
    @media print {
      .no-print { display: none !important; }
    }
  </style>
</head>
<body class="min-h-screen flex flex-col">

  <!-- Top Academic Header -->
  <header id="top-header" class="bg-slate-900 text-white border-b border-slate-800 shadow-sm">
    <div class="max-w-6xl mx-auto px-4 py-3.5 flex flex-wrap items-center justify-between gap-3">
      <div class="flex items-center gap-3">
        <button id="him-secret-badge" type="button" title="HIM Portal"
          class="w-11 h-11 rounded-xl bg-teal-600 hover:bg-teal-500 active:scale-95 transition flex items-center justify-center font-extrabold text-sm tracking-wider shadow cursor-pointer">
          HIM
        </button>
        <div>
          <div class="text-[11px] uppercase tracking-widest text-teal-300 font-semibold">
            University for Development Studies, Dungu Campus • School of Public Health • Dept. of EBDC
          </div>
          <h1 id="header-course-title" class="text-base sm:text-lg font-bold tracking-tight">
            SOFTWARE APPLICATION IN HEALTHCARE
          </h1>
          <div class="text-xs text-slate-300">
            Program: <span id="header-program-name" class="font-semibold text-white">HIM</span>
            &nbsp;•&nbsp;
            Instructor: <span id="header-instructor-name" class="font-semibold text-teal-200">BOB NINJA 🥷</span>
          </div>
        </div>
      </div>

      <div id="live-status-pill" class="flex items-center gap-2 bg-slate-800 border border-slate-700 px-3 py-1.5 rounded-full text-xs font-medium">
        <span id="status-dot" class="w-2.5 h-2.5 rounded-full bg-emerald-400"></span>
        <span id="status-text">Portal Active</span>
      </div>
    </div>

    <!-- Sticky Exam Bar (Shown Only During Active Exam) -->
    <div id="sticky-exam-bar" class="hidden sticky top-0 z-30 bg-teal-900/95 backdrop-blur border-t border-teal-700 text-white shadow-md">
      <div class="max-w-6xl mx-auto px-4 py-2.5 flex flex-wrap items-center justify-between gap-3">
        <div class="flex items-center gap-4 text-xs sm:text-sm">
          <div>
            <span class="text-teal-200">Student:</span>
            <strong id="bar-student-name" class="ml-1">—</strong>
          </div>
          <div class="bg-teal-950/80 px-2.5 py-1 rounded-md border border-teal-700">
            Answered: <strong id="bar-answered-count">0</strong> / <strong id="bar-total-count">120</strong>
          </div>
        </div>
        <div class="flex items-center gap-3">
          <div class="text-xs sm:text-sm font-mono bg-slate-950 px-3 py-1 rounded-md border border-teal-600">
            Time Left: <span id="countdown-display" class="font-bold text-amber-300">01:00:00</span>
          </div>
          <button id="bar-submit-btn" type="button"
            class="bg-emerald-500 hover:bg-emerald-400 text-slate-950 font-bold text-xs sm:text-sm px-3.5 py-1.5 rounded-lg transition cursor-pointer">
            Submit Quiz
          </button>
        </div>
      </div>
    </div>
  </header>

  <!-- Main Container -->
  <main class="flex-1 max-w-6xl w-full mx-auto px-4 py-6">

    <!-- VIEW 1: PORTAL CLOSED / NO ACTIVE QUIZ -->
    <section id="portal-closed-view" class="hidden max-w-2xl mx-auto my-10 bg-white rounded-2xl shadow-sm border border-slate-200 p-8 text-center">
      <div class="w-14 h-14 rounded-2xl bg-amber-100 text-amber-700 flex items-center justify-center mx-auto mb-4 text-2xl font-bold">
        ⏸
      </div>
      <h2 class="text-xl font-bold text-slate-900 mb-2">Assessment Portal Currently Paused</h2>
      <p class="text-sm text-slate-600 leading-relaxed">
        There is currently no active quiz session open for <strong id="closed-program-label">HIM</strong> (<strong id="closed-course-label">SOFTWARE APPLICATION IN HEALTHCARE</strong>). Please wait for your instructor, <strong id="closed-instructor-label">BOB NINJA 🥷</strong>, to announce when the next assessment opens.
      </p>
    </section>

    <!-- VIEW 2: PRE-QUIZ REGISTRATION GATE -->
    <section id="registration-gate-view" class="max-w-2xl mx-auto bg-white rounded-2xl shadow-sm border border-slate-200 overflow-hidden">
      <div class="bg-gradient-to-r from-teal-700 to-slate-800 px-6 py-5 text-white">
        <div class="text-xs uppercase tracking-wider text-teal-200 font-semibold">Level 100 • First Trimester Assessment</div>
        <h2 id="gate-course-heading" class="text-xl font-bold mt-0.5">SOFTWARE APPLICATION IN HEALTHCARE</h2>
        <p class="text-xs sm:text-sm text-slate-200 mt-1">
          Complete your student details below to load the <span id="gate-q-count-inline">120</span> objective questions. Closing or refreshing the browser before submitting will restart your session.
        </p>
      </div>

      <form id="student-gate-form" class="p-6 space-y-4">
        <div id="gate-error-box" class="hidden bg-rose-50 border border-rose-200 text-rose-700 text-sm px-4 py-3 rounded-xl"></div>

        <div>
          <label for="student-index-input" class="block text-sm font-semibold text-slate-700 mb-1">
            Index / Student ID <span class="text-xs font-normal text-slate-400">(Optional — auto-fills name if on register)</span>
          </label>
          <input id="student-index-input" type="text" placeholder="HIM/0000/26"
            class="w-full rounded-xl border border-slate-300 px-3.5 py-2.5 text-sm focus:outline-none focus:ring-2 focus:ring-teal-500 focus:border-teal-500" />
          <p id="autofill-notice" class="hidden text-xs text-teal-700 font-medium mt-1">
            ✓ Matched register record — Full Name populated automatically.
          </p>
        </div>

        <div>
          <label for="student-name-input" class="block text-sm font-semibold text-slate-700 mb-1">
            Full Name <span class="text-rose-600">*</span>
          </label>
          <input id="student-name-input" type="text" required placeholder="BOB NINJA 🥷"
            class="w-full rounded-xl border border-slate-300 px-3.5 py-2.5 text-sm focus:outline-none focus:ring-2 focus:ring-teal-500 focus:border-teal-500" />
        </div>

        <div>
          <label for="student-email-input" class="block text-sm font-semibold text-slate-700 mb-1">
            Gmail Address <span class="text-rose-600">*</span>
          </label>
          <input id="student-email-input" type="email" required placeholder="studentname@gmail.com"
            class="w-full rounded-xl border border-slate-300 px-3.5 py-2.5 text-sm focus:outline-none focus:ring-2 focus:ring-teal-500 focus:border-teal-500" />
          <p class="text-xs text-slate-500 mt-1">
            Your results and question review will be sent to this Gmail address after grading.
          </p>
        </div>

        <div class="bg-slate-50 border border-slate-200 rounded-xl p-3.5 text-xs text-slate-600 space-y-1">
          <div class="font-semibold text-slate-800">Exam Rules:</div>
          <div>• All <strong><span id="gate-rule-q-count">120</span> objective questions</strong> appear together on one scrollable page once you start.</div>
          <div>• When the timer expires, your answers are submitted automatically.</div>
          <div>• After submitting, you will see a confirmation message—your full score and review are sent to your Gmail within <strong>5 minutes</strong>.</div>
        </div>

        <button type="submit"
          class="w-full bg-teal-700 hover:bg-teal-600 active:scale-[0.99] text-white font-bold py-3 rounded-xl shadow-sm transition cursor-pointer">
          Start Assessment (<span id="gate-btn-q-count">120</span> Questions)
        </button>
      </form>
    </section>

    <!-- VIEW 3: ACTIVE EXAM PAPER (ALL 120 QUESTIONS AT ONCE) -->
    <section id="exam-paper-view" class="hidden exam-protected space-y-6">
      <div class="bg-white rounded-2xl border border-slate-200 p-5 shadow-sm flex flex-wrap items-center justify-between gap-4">
        <div>
          <h2 id="paper-course-title" class="text-lg font-bold text-slate-900">SOFTWARE APPLICATION IN HEALTHCARE</h2>
          <p class="text-xs text-slate-500">
            Candidate: <strong id="paper-student-name" class="text-slate-700"></strong> •
            Gmail: <strong id="paper-student-email" class="text-slate-700"></strong> •
            Index: <strong id="paper-student-index" class="text-slate-700"></strong>
          </p>
        </div>
        <div class="text-xs bg-teal-50 text-teal-800 border border-teal-200 px-3 py-2 rounded-xl font-medium">
          Scroll down to answer all questions, then click <strong>Submit Quiz</strong> at the bottom.
        </div>
      </div>

      <div id="questions-container" class="space-y-4"></div>

      <div class="bg-white rounded-2xl border border-slate-200 p-6 shadow-sm flex flex-col sm:flex-row items-center justify-between gap-4">
        <div class="text-sm text-slate-600">
          You have answered <strong id="bottom-answered-count" class="text-slate-900">0</strong> of <strong id="bottom-total-count" class="text-slate-900">120</strong> questions.
        </div>
        <button id="bottom-submit-btn" type="button"
          class="w-full sm:w-auto bg-teal-700 hover:bg-teal-600 text-white font-bold px-8 py-3 rounded-xl shadow transition cursor-pointer">
          Submit Quiz Answers
        </button>
      </div>
    </section>

    <!-- VIEW 4: POST-SUBMISSION THANK YOU SCREEN (NO SCORES OR CORRECTIONS SHOWN DIRECTLY) -->
    <section id="submitted-thankyou-view" class="hidden max-w-2xl mx-auto my-8 bg-white rounded-2xl border border-slate-200 shadow-sm p-8 text-center space-y-4">
      <div class="w-16 h-16 rounded-2xl bg-emerald-100 text-emerald-700 flex items-center justify-center mx-auto text-3xl font-bold">
        ✓
      </div>
      <h2 class="text-2xl font-bold text-slate-900">Thank You Very Much for Participating!</h2>
      <p class="text-sm sm:text-base text-slate-600 leading-relaxed">
        Your assessment submission for <strong id="ty-course-name" class="text-slate-800">SOFTWARE APPLICATION IN HEALTHCARE</strong> has been received and safely recorded.
      </p>
      <div class="bg-teal-50 border border-teal-200 rounded-xl p-4 text-sm text-teal-900 leading-relaxed">
        You do not need to check back on this page for your results. Your instructor, <strong id="ty-instructor-name">BOB NINJA 🥷</strong>, will send your results and question review directly to <strong id="ty-student-email">your Gmail address</strong> within <strong>5 minutes</strong>.
      </div>
      <div class="pt-2 text-xs text-slate-400">
        Submission Reference: <span id="ty-ref-id" class="font-mono"></span> • Recorded at <span id="ty-time"></span>
      </div>
      <div class="pt-3">
        <button id="ty-new-session-btn" type="button"
          class="inline-flex items-center justify-center px-5 py-2.5 rounded-xl border border-slate-300 text-sm font-semibold text-slate-700 hover:bg-slate-50 transition cursor-pointer">
          Return to Start Screen
        </button>
      </div>
    </section>

    <!-- VIEW 5: INSTRUCTOR / ADMIN DASHBOARD (HIDDEN UNLESS UNLOCKED) -->
    <section id="instructor-dashboard-view" class="hidden space-y-6">
      <!-- PIN Lock Modal / Card -->
      <div id="admin-pin-lock" class="max-w-md mx-auto my-10 bg-white rounded-2xl border border-slate-200 shadow-sm p-6 space-y-4">
        <div class="flex items-center justify-between">
          <h2 class="text-lg font-bold text-slate-900">Instructor Access</h2>
          <button id="exit-admin-lock-btn" type="button" class="text-xs text-slate-500 hover:text-slate-800 cursor-pointer">Close</button>
        </div>
        <p class="text-xs text-slate-500">Enter your instructor PIN to manage the quiz portal, timer, register, and student results.</p>
        <div id="pin-error-msg" class="hidden text-xs text-rose-600 bg-rose-50 border border-rose-200 rounded-lg p-2.5"></div>
        <form id="admin-pin-form" class="space-y-3">
          <input id="admin-pin-input" type="password" placeholder="Enter PIN" required
            class="w-full rounded-xl border border-slate-300 px-3.5 py-2.5 text-sm focus:outline-none focus:ring-2 focus:ring-teal-500" />
          <button type="submit" class="w-full bg-slate-900 hover:bg-slate-800 text-white font-semibold py-2.5 rounded-xl text-sm cursor-pointer">
            Unlock Dashboard
          </button>
        </form>
      </div>

      <!-- Unlocked Dashboard Body -->
      <div id="admin-panel-body" class="hidden space-y-6">
        <div class="bg-slate-900 text-white rounded-2xl p-5 flex flex-wrap items-center justify-between gap-4">
          <div>
            <div class="text-xs uppercase tracking-wider text-teal-300 font-semibold">Private Instructor Control Center</div>
            <h2 class="text-xl font-bold">Assessment & Results Dashboard</h2>
            <p class="text-xs text-slate-300 mt-0.5">Instructor: <strong id="dash-instructor-display">BOB NINJA 🥷</strong></p>
          </div>
          <div class="flex flex-wrap items-center gap-2.5">
            <button id="toggle-portal-btn" type="button"
              class="px-4 py-2 rounded-xl text-xs font-bold transition cursor-pointer bg-emerald-500 text-slate-950">
              Portal: ON
            </button>
            <button id="download-standalone-html-btn" type="button"
              class="px-4 py-2 rounded-xl text-xs font-semibold bg-teal-600 hover:bg-teal-500 text-white transition cursor-pointer">
              Download index.html
            </button>
            <button id="lock-admin-btn" type="button"
              class="px-4 py-2 rounded-xl text-xs font-semibold bg-slate-800 hover:bg-slate-700 text-slate-200 border border-slate-700 transition cursor-pointer">
              Exit Dashboard
            </button>
          </div>
        </div>

        <!-- Settings: Course, Program, Instructor & 24-Hour Timer -->
        <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
          <div class="bg-white rounded-2xl border border-slate-200 p-5 shadow-sm space-y-4">
            <h3 class="font-bold text-slate-900 text-base border-b border-slate-100 pb-2">Program, Course & Instructor Details</h3>
            <div class="space-y-3">
              <div>
                <label class="block text-xs font-semibold text-slate-600 mb-1">Program Name</label>
                <input id="cfg-program" type="text" class="w-full rounded-xl border border-slate-300 px-3 py-2 text-sm" />
              </div>
              <div>
                <label class="block text-xs font-semibold text-slate-600 mb-1">Course Title</label>
                <input id="cfg-course" type="text" class="w-full rounded-xl border border-slate-300 px-3 py-2 text-sm" />
              </div>
              <div>
                <label class="block text-xs font-semibold text-slate-600 mb-1">Instructor Name</label>
                <input id="cfg-instructor" type="text" class="w-full rounded-xl border border-slate-300 px-3 py-2 text-sm" />
              </div>
              <div>
                <label class="block text-xs font-semibold text-slate-600 mb-1">Dashboard PIN</label>
                <input id="cfg-pin" type="text" class="w-full rounded-xl border border-slate-300 px-3 py-2 text-sm" />
              </div>
              <button id="save-meta-btn" type="button"
                class="bg-teal-700 hover:bg-teal-600 text-white text-xs font-bold px-4 py-2.5 rounded-xl cursor-pointer">
                Save Details
              </button>
            </div>
          </div>

          <div class="bg-white rounded-2xl border border-slate-200 p-5 shadow-sm space-y-4">
            <h3 class="font-bold text-slate-900 text-base border-b border-slate-100 pb-2">Quiz Duration (Up to 24 Hours) & Extra Time</h3>
            <div class="grid grid-cols-2 gap-3">
              <div>
                <label class="block text-xs font-semibold text-slate-600 mb-1">Hours (0 – 24)</label>
                <input id="cfg-hours" type="number" min="0" max="24" class="w-full rounded-xl border border-slate-300 px-3 py-2 text-sm" />
              </div>
              <div>
                <label class="block text-xs font-semibold text-slate-600 mb-1">Minutes (0 – 59)</label>
                <input id="cfg-minutes" type="number" min="0" max="59" class="w-full rounded-xl border border-slate-300 px-3 py-2 text-sm" />
              </div>
            </div>
            <div class="flex flex-wrap gap-2">
              <button type="button" data-preset-mins="30" class="preset-dur-btn px-3 py-1.5 rounded-lg bg-slate-100 hover:bg-slate-200 text-xs font-semibold text-slate-700 cursor-pointer">30m</button>
              <button type="button" data-preset-mins="60" class="preset-dur-btn px-3 py-1.5 rounded-lg bg-slate-100 hover:bg-slate-200 text-xs font-semibold text-slate-700 cursor-pointer">1h</button>
              <button type="button" data-preset-mins="180" class="preset-dur-btn px-3 py-1.5 rounded-lg bg-slate-100 hover:bg-slate-200 text-xs font-semibold text-slate-700 cursor-pointer">3h</button>
              <button type="button" data-preset-mins="720" class="preset-dur-btn px-3 py-1.5 rounded-lg bg-slate-100 hover:bg-slate-200 text-xs font-semibold text-slate-700 cursor-pointer">12h</button>
              <button type="button" data-preset-mins="1440" class="preset-dur-btn px-3 py-1.5 rounded-lg bg-slate-100 hover:bg-slate-200 text-xs font-semibold text-slate-700 cursor-pointer">24h (Max)</button>
            </div>
            <button id="apply-duration-btn" type="button"
              class="bg-slate-900 hover:bg-slate-800 text-white text-xs font-bold px-4 py-2.5 rounded-xl cursor-pointer">
              Set Quiz Duration
            </button>

            <div class="pt-3 border-t border-slate-100 space-y-2">
              <div class="text-xs font-semibold text-slate-700">Give Extra Time to Active Session:</div>
              <div class="flex flex-wrap items-center gap-2">
                <button type="button" data-add-mins="1" class="add-time-btn px-3 py-1.5 rounded-lg bg-teal-50 hover:bg-teal-100 text-teal-800 border border-teal-200 text-xs font-bold cursor-pointer">+1 Min</button>
                <button type="button" data-add-mins="5" class="add-time-btn px-3 py-1.5 rounded-lg bg-teal-50 hover:bg-teal-100 text-teal-800 border border-teal-200 text-xs font-bold cursor-pointer">+5 Mins</button>
                <button type="button" data-add-mins="15" class="add-time-btn px-3 py-1.5 rounded-lg bg-teal-50 hover:bg-teal-100 text-teal-800 border border-teal-200 text-xs font-bold cursor-pointer">+15 Mins</button>
                <input id="custom-extra-mins" type="number" min="1" max="1440" placeholder="Custom mins"
                  class="w-28 rounded-lg border border-slate-300 px-2.5 py-1.5 text-xs" />
                <button id="apply-custom-extra-btn" type="button"
                  class="px-3 py-1.5 rounded-lg bg-teal-700 hover:bg-teal-600 text-white text-xs font-bold cursor-pointer">
                  Add Time
                </button>
              </div>
            </div>
          </div>
        </div>

        <!-- EmailJS Configuration (Send Results Directly) -->
        <div class="bg-white rounded-2xl border border-slate-200 p-5 shadow-sm space-y-4">
          <div class="flex flex-wrap items-center justify-between gap-3 border-b border-slate-100 pb-3">
            <div>
              <h3 class="font-bold text-slate-900 text-base">EmailJS — Send Results Directly from Website</h3>
              <p class="text-xs text-slate-500 mt-0.5">
                Connect your Gmail (<strong>bobninja7000@gmail.com</strong>) so you can click one button and the student receives a “Score released” email with optional corrections.
              </p>
            </div>
          </div>

          <div class="bg-amber-50 border border-amber-200 rounded-xl p-3.5 text-xs text-amber-900 leading-relaxed space-y-1.5">
            <div class="font-bold">One-time setup (5 minutes):</div>
            <ol class="list-decimal list-inside space-y-1">
              <li>Go to <a href="https://www.emailjs.com" target="_blank" rel="noopener noreferrer" class="underline font-semibold">emailjs.com</a> → Create free account</li>
              <li>Email Services → Add New Service → choose <strong>Gmail</strong> → connect <strong>bobninja7000@gmail.com</strong></li>
              <li>Email Templates → Create New Template. Set:
                <ul class="list-disc list-inside ml-4 mt-1">
                  <li><strong>To Email:</strong> {{to_email}}</li>
                  <li><strong>From Name:</strong> {{from_name}}</li>
                  <li><strong>Reply To:</strong> {{reply_to}}</li>
                  <li><strong>Subject:</strong> {{subject}}</li>
                  <li><strong>Content:</strong> {{{message_html}}}</li>
                </ul>
              </li>
              <li>Copy your <strong>Public Key</strong>, <strong>Service ID</strong> and <strong>Template ID</strong> into the boxes below and click Save.</li>
            </ol>
          </div>

          <div class="grid grid-cols-1 sm:grid-cols-3 gap-3">
            <div>
              <label class="block text-xs font-semibold text-slate-600 mb-1">Public Key</label>
              <input id="cfg-emailjs-public" type="text" placeholder="e.g. xxxxxxxx..."
                class="w-full rounded-xl border border-slate-300 px-3 py-2 text-sm font-mono" />
            </div>
            <div>
              <label class="block text-xs font-semibold text-slate-600 mb-1">Service ID</label>
              <input id="cfg-emailjs-service" type="text" placeholder="e.g. service_xxxxxxx"
                class="w-full rounded-xl border border-slate-300 px-3 py-2 text-sm font-mono" />
            </div>
            <div>
              <label class="block text-xs font-semibold text-slate-600 mb-1">Template ID</label>
              <input id="cfg-emailjs-template" type="text" placeholder="e.g. template_xxxxxxx"
                class="w-full rounded-xl border border-slate-300 px-3 py-2 text-sm font-mono" />
            </div>
          </div>
          <div class="flex flex-wrap items-center gap-3">
            <button id="save-emailjs-btn" type="button"
              class="bg-teal-700 hover:bg-teal-600 text-white text-xs font-bold px-4 py-2.5 rounded-xl cursor-pointer">
              Save EmailJS Settings
            </button>
            <span id="emailjs-status" class="text-xs text-slate-500"></span>
          </div>
        </div>

        <!-- Student Submissions & Single-Click Result Dispatch -->
        <div class="bg-white rounded-2xl border border-slate-200 p-5 shadow-sm space-y-4">
          <div class="flex flex-wrap items-center justify-between gap-3 border-b border-slate-100 pb-3">
            <div>
              <h3 class="font-bold text-slate-900 text-base">Student Submissions & Results Dispatch</h3>
              <p class="text-xs text-slate-500">Click <strong>Send Results</strong> to prepare a “Score released” email. You control whether the student sees the full question-by-question corrections.</p>
            </div>
            <div class="flex flex-wrap items-center gap-2">
              <label class="inline-flex items-center gap-1.5 text-xs text-slate-700 bg-slate-50 border border-slate-200 px-3 py-1.5 rounded-lg cursor-pointer">
                <input id="include-corrections-toggle" type="checkbox" checked class="rounded text-teal-600" />
                Include Missed Corrections in Result
              </label>
              <button id="export-csv-btn" type="button"
                class="px-3.5 py-1.5 rounded-lg bg-slate-100 hover:bg-slate-200 text-slate-800 text-xs font-semibold cursor-pointer">
                Export CSV
              </button>
              <button id="clear-submissions-btn" type="button"
                class="px-3.5 py-1.5 rounded-lg bg-rose-50 hover:bg-rose-100 text-rose-700 text-xs font-semibold cursor-pointer">
                Clear Submissions
              </button>
            </div>
          </div>

          <div class="overflow-x-auto">
            <table class="w-full text-left border-collapse text-xs sm:text-sm">
              <thead>
                <tr class="border-b border-slate-200 text-slate-500 bg-slate-50">
                  <th class="py-2.5 px-3 font-semibold">Student Name</th>
                  <th class="py-2.5 px-3 font-semibold">Index No.</th>
                  <th class="py-2.5 px-3 font-semibold">Gmail</th>
                  <th class="py-2.5 px-3 font-semibold">Score</th>
                  <th class="py-2.5 px-3 font-semibold">Status</th>
                  <th class="py-2.5 px-3 font-semibold text-right">Action</th>
                </tr>
              </thead>
              <tbody id="submissions-tbody" class="divide-y divide-slate-100"></tbody>
            </table>
          </div>

          <!-- Formatted Result Message Box for Single-Click Dispatch / Copy / Mailto / EmailJS -->
          <div id="result-dispatch-box" class="hidden bg-slate-900 text-slate-100 rounded-xl p-4 space-y-3">
            <div class="flex flex-wrap items-center justify-between gap-2">
              <div class="text-xs font-bold text-teal-300 uppercase tracking-wider">
                Prepared Result — <span id="dispatch-target-email"></span>
              </div>
              <div class="flex flex-wrap gap-2">
                <button id="send-via-emailjs-btn" type="button"
                  class="px-3 py-1.5 rounded-lg bg-emerald-500 hover:bg-emerald-400 text-slate-950 text-xs font-bold cursor-pointer hidden">
                  🚀 Send Now via EmailJS
                </button>
                <button id="copy-result-msg-btn" type="button"
                  class="px-3 py-1 rounded-lg bg-teal-600 hover:bg-teal-500 text-white text-xs font-bold cursor-pointer">
                  Copy Message
                </button>
                <a id="mailto-result-link" href="#" target="_blank" rel="noopener noreferrer"
                  class="px-3 py-1 rounded-lg bg-slate-700 hover:bg-slate-600 text-white text-xs font-bold">
                  Open in Gmail / Mail
                </a>
              </div>
            </div>
            <div id="emailjs-send-feedback" class="hidden text-xs rounded-lg p-2.5"></div>
            <pre id="result-message-preview" class="whitespace-pre-wrap text-xs font-mono bg-slate-950 p-3 rounded-lg border border-slate-800 max-h-72 overflow-y-auto"></pre>
          </div>
        </div>

        <!-- Class Register Auto-Fill & Question Bank Manager -->
        <div class="grid grid-cols-1 lg:grid-cols-2 gap-6">
          <div class="bg-white rounded-2xl border border-slate-200 p-5 shadow-sm space-y-3">
            <h3 class="font-bold text-slate-900 text-base">Class Register (Auto-Fill Name by Index Number)</h3>
            <p class="text-xs text-slate-500">One entry per line as <code class="bg-slate-100 px-1 rounded">INDEX_NUMBER, FULL_NAME</code> (e.g., <code class="bg-slate-100 px-1 rounded">HIM/0001/26, BOB NINJA 🥷</code>).</p>
            <textarea id="register-textarea" rows="5"
              class="w-full rounded-xl border border-slate-300 p-3 text-xs font-mono focus:outline-none focus:ring-2 focus:ring-teal-500"></textarea>
            <button id="save-register-btn" type="button"
              class="bg-teal-700 hover:bg-teal-600 text-white text-xs font-bold px-4 py-2 rounded-xl cursor-pointer">
              Save Register
            </button>
          </div>

          <div class="bg-white rounded-2xl border border-slate-200 p-5 shadow-sm space-y-4">
            <div class="flex flex-wrap items-center justify-between gap-2">
              <h3 class="font-bold text-slate-900 text-base">Question Bank (<span id="qbank-count">120</span> Questions Loaded)</h3>
              <button id="reset-default-q-btn" type="button"
                class="bg-slate-100 hover:bg-slate-200 text-slate-700 text-xs font-semibold px-3 py-1.5 rounded-lg cursor-pointer">
                Reset 120 Default
              </button>
            </div>

            <!-- MASS QUESTION PASTE BOX -->
            <div class="bg-teal-50/70 border border-teal-200 rounded-xl p-3.5 space-y-2.5">
              <div class="flex items-center justify-between gap-2">
                <span class="text-xs font-bold text-teal-900 uppercase tracking-wide">Mass Paste Questions (From AI)</span>
                <button id="copy-ai-prompt-btn" type="button"
                  class="text-[11px] font-semibold bg-white hover:bg-teal-100 text-teal-800 border border-teal-300 px-2.5 py-1 rounded-lg cursor-pointer">
                  Copy Format Guide
                </button>
              </div>
              <p class="text-[11px] text-slate-600 leading-relaxed">
                Paste numbered questions with options <strong>A–D</strong> and <code class="bg-white px-1 rounded border border-slate-200">Answer: B</code> (or mark the right option with <code class="bg-white px-1 rounded border border-slate-200">*</code>).
              </p>
              <textarea id="mass-questions-textarea" rows="7"
                placeholder="1. What is a computer?&#10;A. An electronic device operating under stored instructions&#10;B. A mechanical typewriter&#10;C. A wireless router&#10;D. A printed manual&#10;Answer: A&#10;&#10;2. Which device is a touch-sensitive display?&#10;A. Plotter&#10;B. Touch screen&#10;C. Trackball&#10;D. Surge strip&#10;Answer: B"
                class="w-full rounded-xl border border-slate-300 bg-white p-3 text-xs font-mono focus:outline-none focus:ring-2 focus:ring-teal-500"></textarea>
              <div id="mass-paste-feedback" class="hidden text-xs rounded-lg p-2.5"></div>
              <div class="flex flex-wrap items-center gap-2">
                <button id="mass-replace-btn" type="button"
                  class="bg-teal-700 hover:bg-teal-600 text-white text-xs font-bold px-3.5 py-2 rounded-lg cursor-pointer">
                  Replace All Questions with Pasted
                </button>
                <button id="mass-append-btn" type="button"
                  class="bg-slate-800 hover:bg-slate-700 text-white text-xs font-bold px-3.5 py-2 rounded-lg cursor-pointer">
                  + Append to Existing
                </button>
              </div>
            </div>

            <!-- SINGLE QUESTION ADD (COLLAPSIBLE) -->
            <details class="border border-slate-200 rounded-xl p-3">
              <summary class="text-xs font-semibold text-slate-700 cursor-pointer select-none">
                Add Single Question Manually (Optional)
              </summary>
              <div class="space-y-2 pt-3">
                <input id="new-q-text" type="text" placeholder="Question prompt..."
                  class="w-full rounded-lg border border-slate-300 px-3 py-1.5 text-xs" />
                <div class="grid grid-cols-2 gap-2">
                  <input id="new-q-opt0" type="text" placeholder="Option A" class="rounded-lg border border-slate-300 px-2.5 py-1.5 text-xs" />
                  <input id="new-q-opt1" type="text" placeholder="Option B" class="rounded-lg border border-slate-300 px-2.5 py-1.5 text-xs" />
                  <input id="new-q-opt2" type="text" placeholder="Option C" class="rounded-lg border border-slate-300 px-2.5 py-1.5 text-xs" />
                  <input id="new-q-opt3" type="text" placeholder="Option D" class="rounded-lg border border-slate-300 px-2.5 py-1.5 text-xs" />
                </div>
                <div class="flex items-center justify-between gap-2">
                  <select id="new-q-ans" class="rounded-lg border border-slate-300 px-2.5 py-1.5 text-xs">
                    <option value="0">Correct: Option A</option>
                    <option value="1">Correct: Option B</option>
                    <option value="2">Correct: Option C</option>
                    <option value="3">Correct: Option D</option>
                  </select>
                  <button id="add-question-btn" type="button"
                    class="bg-teal-700 hover:bg-teal-600 text-white text-xs font-bold px-3.5 py-1.5 rounded-lg cursor-pointer">
                    + Add Question
                  </button>
                </div>
              </div>
            </details>
          </div>
        </div>
      </div>
    </section>

  </main>

  <script>
    // =========================================================================
    // 120 LEVEL 100 OBJECTIVE QUESTIONS (SOFTWARE APPLICATION IN HEALTHCARE)
    // =========================================================================
    const TOPICS = [
      "Introducing Today's Technologies",
      "Computers and Mobile Devices",
      "Input and Output Devices"
    ];

    const BASE_QUESTIONS = [
      // Topic 1: Introducing Today's Technologies (40 questions)
      { t: 0, q: "What is a computer?", o: ["An electronic device operating under instructions stored in its own memory", "A mechanical typewriter used only for printing", "A wireless router that connects only smartphones", "A printed manual for software users"], a: 0 },
      { t: 0, q: "In basic computing, raw facts and figures entered into a computer are called:", o: ["Data", "Information", "Hardware", "Firmware"], a: 0 },
      { t: 0, q: "Processed data that is organized, meaningful, and useful is called:", o: ["Information", "Raw input", "Voltage", "Binary waste"], a: 0 },
      { t: 0, q: "What is digital literacy?", o: ["Having current knowledge and understanding of computers, mobile devices, and the web", "Knowing how to repair television antennas", "Typing only with two fingers", "Avoiding all online services"], a: 0 },
      { t: 0, q: "Which of the following is a personal computer designed to be used by one person at a time?", o: ["Desktop or laptop PC", "Mainframe server", "Supercomputer", "Traffic light controller"], a: 0 },
      { t: 0, q: "Which device is a thin, lightweight mobile computer that primarily uses a touch screen?", o: ["Tablet", "Tower desktop", "Rack server", "Flatbed scanner"], a: 0 },
      { t: 0, q: "What is the main role of a server on a network?", o: ["Provide services, resources, or data to other computers and devices", "Print physical photographs at home", "Replace all human staff in an office", "Measure room temperature"], a: 0 },
      { t: 0, q: "Which mobile device is an Internet-capable phone that also runs apps like a calendar and browser?", o: ["Smartphone", "Dot-matrix printer", "Surge protector", "Optical mouse"], a: 0 },
      { t: 0, q: "A device used primarily for reading e-books and digital publications is an:", o: ["E-book reader", "Barcode scanner", "UPS battery", "Webcam"], a: 0 },
      { t: 0, q: "A smartwatch or fitness band worn on the body is an example of a:", o: ["Wearable device", "Mainframe", "Plotter", "Desktop tower"], a: 0 },
      { t: 0, q: "What is the difference between the Internet and the World Wide Web?", o: ["The Internet is a global network of networks; the web is a collection of linked webpages accessed over it", "They are completely unrelated to computers", "The web is a physical cable under the ocean", "The Internet only works on tablets"], a: 0 },
      { t: 0, q: "A collection of related webpages is called a:", o: ["Website", "Hard drive", "Keyboard", "Microphone"], a: 0 },
      { t: 0, q: "A computer that stores and delivers requested webpages to a browser is a:", o: ["Web server", "Photo kiosk", "Touchpad", "Stylus"], a: 0 },
      { t: 0, q: "Software that enables users with an Internet connection to access and view webpages is a:", o: ["Browser", "Printer", "Scanner", "Speaker"], a: 0 },
      { t: 0, q: "Software that helps users find websites, webpages, images, and information on a topic is a:", o: ["Search engine", "Power strip", "Flash drive", "Monitor stand"], a: 0 },
      { t: 0, q: "An online platform where members share interests, ideas, messages, and media is an:", o: ["Online social network", "Operating system", "Surge suppressor", "Ink cartridge"], a: 0 },
      { t: 0, q: "What is software (or a program)?", o: ["Instructions that tell the computer what tasks to perform and how to perform them", "The metal case of a desktop computer", "A plastic power cord", "A paper document"], a: 0 },
      { t: 0, q: "Which category of software controls hardware and coordinates system operations?", o: ["System software (including the operating system)", "Photo editing app", "Web browser", "Music player"], a: 0 },
      { t: 0, q: "Programs designed to help users perform specific tasks like writing or browsing are:", o: ["Applications", "Power cables", "Motherboard screws", "Cooling fans"], a: 0 },
      { t: 0, q: "Setting up a program to work with a computer or device is called:", o: ["Installing a program", "Unplugging a monitor", "Formatting a receipt", "Printing a draft"], a: 0 },
      { t: 0, q: "How do users interact with a program?", o: ["Through its user interface", "By opening the power supply", "By removing the battery", "By shaking the router"], a: 0 },
      { t: 0, q: "A person who writes or develops programs and apps is a:", o: ["Software developer or programmer", "Graphic designer on paper", "Building security guard", "Delivery driver"], a: 0 },
      { t: 0, q: "Hardware capable of transferring data between computers/devices and transmission media is a:", o: ["Communications device", "Paper tray", "Keyboard wrist rest", "Desk lamp"], a: 0 },
      { t: 0, q: "Which of these is a wireless communications technology?", o: ["Wi-Fi", "VGA cable", "Power cord", "Ribbon cartridge"], a: 0 },
      { t: 0, q: "A collection of computers and devices connected together to share resources is a:", o: ["Network", "Single notebook", "Printed book", "Battery cell"], a: 0 },
      { t: 0, q: "Why do businesses use networks?", o: ["To facilitate communications and share hardware, data, and software", "To make computers heavier", "To stop users from saving files", "To eliminate all monitors"], a: 0 },
      { t: 0, q: "How is technology used in health care?", o: ["To record patient information, communicate, and support medical care", "Only for playing video games", "Only for printing movie tickets", "To replace hospital buildings"], a: 0 },
      { t: 0, q: "What is green computing?", o: ["Reducing electricity use and environmental waste when using computers", "Painting all computer cases green", "Keeping monitors on 24/7 with bright screens", "Throwing old electronics in household trash"], a: 0 },
      { t: 0, q: "Which action supports green computing?", o: ["Using energy-saving features and recycling old equipment", "Leaving unused devices plugged in unnecessarily", "Printing every email on paper", "Ignoring battery recycling"], a: 0 },
      { t: 0, q: "Which user category typically uses specialized software for demanding design, engineering, or media work?", o: ["Power user", "Casual browser", "Paper archive", "Blank screen"], a: 0 },
      { t: 0, q: "A user who works from a home office or small business is a:", o: ["Small/home office user", "Supercomputer chip", "Network cable", "Laser beam"], a: 0 },
      { t: 0, q: "A user who works on the go with laptops, smartphones, or tablets is a:", o: ["Mobile user", "Desktop tower", "Printer drum", "Power socket"], a: 0 },
      { t: 0, q: "Which digital security risk involves harmful software like viruses or malware?", o: ["Malware and virus infections", "Cleaner keyboard keys", "Faster internet speeds", "Extra storage space"], a: 0 },
      { t: 0, q: "Why is protecting privacy important when using technology?", o: ["To keep personal information safe from unauthorized access or misuse", "To slow down computer fans", "To make screens smaller", "To disable all keyboards"], a: 0 },
      { t: 0, q: "How can technology affect user health if used poorly?", o: ["It can contribute to eye strain or repetitive strain injuries", "It automatically strengthens muscles without movement", "It replaces the need for rest", "It prevents all posture issues"], a: 0 },
      { t: 0, q: "Electronic components that store instructions and data ready for processing are:", o: ["Memory", "Paper labels", "Desk chairs", "Ink bottles"], a: 0 },
      { t: 0, q: "Media where a computer keeps data, instructions, and information for future use is:", o: ["Storage media", "Temporary air", "Screen glare", "Keyboard clicks"], a: 0 },
      { t: 0, q: "A device that records (writes) and/or retrieves (reads) items on storage media is a:", o: ["Storage device", "Microphone stand", "Mouse pad", "Power switch"], a: 0 },
      { t: 0, q: "Which of the following is an example of storage media?", o: ["USB flash drive or hard disk", "Speaker cone", "Webcam lens", "Stylus tip"], a: 0 },
      { t: 0, q: "In the information processing cycle, data is entered as input, processed, and produced as:", o: ["Information (output)", "Raw dust", "Static electricity", "Empty folders"], a: 0 },

      // Topic 2: Computers and Mobile Devices (40 questions)
      { t: 1, q: "A laptop (also called a notebook computer) typically has:", o: ["A screen in its lid and a keyboard in its base", "No display and no keyboard", "Only a touch screen with no hinge", "A room full of cooling racks"], a: 0 },
      { t: 1, q: "A tablet computer that attaches to a stand or keyboard cover is commonly called a:", o: ["Slate tablet", "Mainframe", "Plotter", "Barcode reader"], a: 0 },
      { t: 1, q: "A tablet design that can convert between a laptop and a tablet is a:", o: ["Convertible tablet", "Dot-matrix printer", "Surge strip", "Trackball"], a: 0 },
      { t: 1, q: "A computer small enough to fit comfortably in one hand is a:", o: ["Handheld computer", "Desktop tower", "Server rack", "Supercomputer"], a: 0 },
      { t: 1, q: "A desktop computer is designed to be used in a:", o: ["Stationary location on or under a desk or table", "Moving car without charging", "Pocket of a shirt", "Wrist strap"], a: 0 },
      { t: 1, q: "An all-in-one computer combines the monitor and system components into:", o: ["A single unit rather than a separate tower and monitor", "Three separate rooms", "Only a printer and scanner", "A handheld game pad"], a: 0 },
      { t: 1, q: "Which server form factor fits into a standard metal rack?", o: ["Rack server", "Wristwatch", "E-reader", "Stylus"], a: 0 },
      { t: 1, q: "A thin server that slides into a blade server chassis is a:", o: ["Blade server", "Photo kiosk", "Touch mouse", "Scanner bed"], a: 0 },
      { t: 1, q: "A server built inside a standalone upright case is a:", o: ["Tower server", "Smartglass", "Dance pad", "Flash card"], a: 0 },
      { t: 1, q: "What is virtualization in computing?", o: ["Sharing or pooling computing resources, such as running virtual servers on a physical server", "Deleting all files from a hard drive", "Using only wireless mice", "Printing documents in color"], a: 0 },
      { t: 1, q: "A network of several servers located together in one place is a:", o: ["Server farm", "Keyboard layout", "Ink cartridge", "Mouse pad"], a: 0 },
      { t: 1, q: "A large, powerful, expensive server that supports hundreds or thousands of users at once is a:", o: ["Mainframe", "Mini keyboard", "Webcam", "Earbud"], a: 0 },
      { t: 1, q: "What is a terminal?", o: ["A computer or device that sends data to and/or receives information from a host computer or server", "A type of printer ink", "A battery charger", "A screen protector"], a: 0 },
      { t: 1, q: "A terminal that looks like a desktop but has limited components and processing power is a:", o: ["Thin client", "Supercomputer", "3-D printer", "Digital camera"], a: 0 },
      { t: 1, q: "Stores use a POS terminal to:", o: ["Record purchases, process payments, and update inventory", "Bake bread", "Forecast earthquakes", "Edit movies"], a: 0 },
      { t: 1, q: "An ATM is a self-service banking terminal connected to a host computer over a:", o: ["Network", "Paper roll", "Headphone jack", "Scanner glass"], a: 0 },
      { t: 1, q: "A freestanding terminal with a touch screen used for services like tickets, photos, or visitor check-in is a:", o: ["Self-service kiosk", "USB cable", "Surge protector", "Mouse wheel"], a: 0 },
      { t: 1, q: "Which computer is the fastest, most powerful, and most expensive, processing trillions of instructions per second?", o: ["Supercomputer", "Smartphone", "E-book reader", "Portable media player"], a: 0 },
      { t: 1, q: "Cloud computing provides resources and services accessed via the:", o: ["Internet", "Local floppy disk only", "Paper ledger", "Typewriter ribbon"], a: 0 },
      { t: 1, q: "SMS stands for:", o: ["Short Message Service", "System Memory Storage", "Standard Monitor Setup", "Serial Media Scanner"], a: 0 },
      { t: 1, q: "MMS allows sending multimedia content such as:", o: ["Pictures, audio, or video messages", "Only plain text under 10 characters", "Physical paper mail", "Power currents"], a: 0 },
      { t: 1, q: "A digital camera captures and stores photographed images:", o: ["Digitally", "Only on wet film negatives", "On audio cassette tape", "By printing directly onto wood"], a: 0 },
      { t: 1, q: "The number of horizontal and vertical pixels in a display is its:", o: ["Resolution", "Weight", "Cable length", "Battery voltage"], a: 0 },
      { t: 1, q: "A portable media player is used to store, organize, and play or view:", o: ["Digital media such as music, photos, or videos", "Bank checks", "Spreadsheet formulas", "3-D plastic models"], a: 0 },
      { t: 1, q: "A device that streams digital media from a network or computer to a TV or projector is a:", o: ["Digital media player (streaming media player)", "Flatbed scanner", "UPS unit", "Numeric keypad"], a: 0 },
      { t: 1, q: "A game console is designed for:", o: ["Single-player or multiplayer video games", "Scanning paper invoices", "Backing up hospital servers", "Measuring tire pressure"], a: 0 },
      { t: 1, q: "A small mobile device that combines screen, speakers, controls, and game console in one unit is a:", o: ["Handheld game device", "Rack server", "Laser printer", "Docking station"], a: 0 },
      { t: 1, q: "An embedded computer is a special-purpose computer built inside:", o: ["A larger product such as an appliance, medical/office machine, or car", "A separate cloud data center", "A blank sheet of paper", "A mouse pad"], a: 0 },
      { t: 1, q: "A port is the point where a peripheral device attaches to or communicates with:", o: ["A computer or mobile device", "A wall clock", "A paper notebook", "A desk drawer"], a: 0 },
      { t: 1, q: "A connector joins a cable to a:", o: ["Port", "Cloud server", "Monitor stand", "Battery cell"], a: 0 },
      { t: 1, q: "USB stands for:", o: ["Universal Serial Bus", "Unified System Battery", "Universal Screen Bridge", "User Storage Backup"], a: 0 },
      { t: 1, q: "Port replicators and docking stations help mobile users by:", o: ["Providing convenient connections for multiple peripherals and charging", "Replacing the need for an operating system", "Printing 3-D objects", "Eliminating all cables"], a: 0 },
      { t: 1, q: "Bluetooth, Wi-Fi, and NFC are examples of:", o: ["Wireless communications technologies", "Impact printer ribbons", "Desk chairs", "Hard disk platters"], a: 0 },
      { t: 1, q: "Which device helps protect hardware against electrical power surges (overvoltage)?", o: ["Surge protector (surge suppressor)", "Touchpad", "Webcam", "Barcode scanner"], a: 0 },
      { t: 1, q: "Which device has surge protection and battery backup to keep power on during a power outage?", o: ["Uninterruptible power supply (UPS)", "Optical mouse", "Stylus pen", "E-book reader"], a: 0 },
      { t: 1, q: "An injury or disorder of muscles, nerves, tendons, ligaments, or joints from repetitive tasks is a:", o: ["Repetitive strain injury (RSI)", "Computer virus", "Web server", "Cloud backup"], a: 0 },
      { t: 1, q: "Computer vision syndrome (CVS) is a technology-related health condition affecting:", o: ["Eyesight / vision", "Hearing only", "Footwear", "Printer ink"], a: 0 },
      { t: 1, q: "Ergonomics is the applied science of incorporating comfort, efficiency, and safety into:", o: ["Workplace and equipment design", "Software licensing laws", "Internet billing", "Data compression"], a: 0 },
      { t: 1, q: "In an ergonomic workstation setup, your feet should rest:", o: ["Flat on the floor (or on a footrest)", "Hanging high in the air", "On top of the monitor", "On the keyboard"], a: 0 },
      { t: 1, q: "In an ergonomic posture diagram, elbows are typically bent around:", o: ["90 degrees with arms/hands roughly parallel to the floor", "180 degrees straight behind the back", "10 degrees touching the floor", "Above head level"], a: 0 },

      // Topic 3: Input and Output Devices (40 questions)
      { t: 2, q: "Input is any data and instructions entered into the:", o: ["Memory of a computer", "Printer output tray", "Power outlet", "Paper waste bin"], a: 0 },
      { t: 2, q: "A keyboard is an input device that contains keys users press to enter:", o: ["Data and instructions", "Printed pages", "Audio waves only", "Display light"], a: 0 },
      { t: 2, q: "Which group of keys is used to enter letters, numbers, and symbols?", o: ["Typing area", "Power cord", "Speaker grille", "Cooling vent"], a: 0 },
      { t: 2, q: "Keys such as arrow keys, Home, End, and Page Up/Page Down are:", o: ["Navigation keys", "Surge protectors", "Ink reservoirs", "USB hubs"], a: 0 },
      { t: 2, q: "An ergonomic keyboard is designed to help reduce:", o: ["Repetitive strain injuries of the wrist and hand", "Monitor brightness", "Hard drive capacity", "Internet speed"], a: 0 },
      { t: 2, q: "A pointer is a small symbol on the screen whose location and shape change as you move a:", o: ["Pointing device", "Printer cartridge", "Power cable", "Desk lamp"], a: 0 },
      { t: 2, q: "Which of the following is a pointing device?", o: ["Mouse, touchpad, or trackball", "Laser printer", "UPS battery", "Surge strip"], a: 0 },
      { t: 2, q: "A small, flat, rectangular pointing device sensitive to pressure and motion (common on laptops) is a:", o: ["Touchpad", "Plotter", "Subwoofer", "Data projector"], a: 0 },
      { t: 2, q: "A stationary pointing device with a ball on its top or side is a:", o: ["Trackball", "Scanner", "Microphone", "Webcam"], a: 0 },
      { t: 2, q: "A touch screen is a:", o: ["Touch-sensitive display", "Paper document", "Power adapter", "Memory card"], a: 0 },
      { t: 2, q: "With pen input, you touch a stylus or digital pen on a surface to:", o: ["Write, draw, or make selections", "Print 3-D models", "Store files in a cabinet", "Cool a server"], a: 0 },
      { t: 2, q: "A graphics tablet (digitizer) is an electronic board that detects movements of a:", o: ["Stylus or digital pen", "Paper stapler", "Wall plug", "Speaker cone"], a: 0 },
      { t: 2, q: "Motion input (gesture recognition) allows users to guide on-screen elements using:", o: ["Air gestures or movement", "Only paper punch cards", "External batteries", "Ink ribbons"], a: 0 },
      { t: 2, q: "Voice input is the process of entering input by:", o: ["Speaking into a microphone", "Scanning a barcode", "Printing a receipt", "Adjusting chair height"], a: 0 },
      { t: 2, q: "Voice recognition (speech recognition) is a device's capability to:", o: ["Distinguish spoken words", "Print color photos", "Cool a processor", "Store videos on a disc"], a: 0 },
      { t: 2, q: "Audio input is entering any sound into a computer, such as:", o: ["Speech, music, and sound effects", "Only printed text", "Flatbed glass scans", "Screen pixels"], a: 0 },
      { t: 2, q: "Video input is the process of capturing full-motion images and storing them on:", o: ["A computer or mobile device's storage medium", "An ink ribbon", "A surge protector", "A mouse pad"], a: 0 },
      { t: 2, q: "A webcam is a type of digital video camera used for capturing video/images and:", o: ["Videoconferencing or live/attached video", "Printing labels", "Surging power", "Typing numbers"], a: 0 },
      { t: 2, q: "A videoconference is a meeting between two or more:", o: ["Geographically separated people using video/network technology", "Printed pages", "Empty folders", "Power cables"], a: 0 },
      { t: 2, q: "A scanner is a light-sensing input device that reads printed text and graphics and translates them into:", o: ["Digital form a computer can process", "Physical ink ribbons", "Electrical power", "Audio speakers"], a: 0 },
      { t: 2, q: "A flatbed scanner works somewhat like a copy machine, except it creates:", o: ["A digital file in memory instead of a paper copy", "A 3-D plastic object", "A voice recording", "A wireless signal"], a: 0 },
      { t: 2, q: "An optical reader uses a light source to read characters, marks, and codes, including:", o: ["OCR and OMR", "HDMI and VGA", "UPS and RPM", "RAM and ROM"], a: 0 },
      { t: 2, q: "A bar code reader uses laser beams or light to read:", o: ["Bar codes", "Spoken words", "3-D blueprints", "Headphone signals"], a: 0 },
      { t: 2, q: "A QR code stores information in:", o: ["Both vertical and horizontal directions", "A single straight line only", "Magnetic ink only", "Audio waves"], a: 0 },
      { t: 2, q: "RFID uses radio signals to communicate with a tag placed in or attached to an:", o: ["Object", "Paper notebook", "Monitor glass", "Keyboard key"], a: 0 },
      { t: 2, q: "Magstripe readers read the magnetic stripe on the back of:", o: ["Cards such as bank, credit, ID, or entertainment cards", "Printed books", "Computer monitors", "Speakers"], a: 0 },
      { t: 2, q: "MICR devices read text printed with:", o: ["Magnetized ink (commonly used for banking checks)", "Invisible water", "Pencil marks only", "3-D filament"], a: 0 },
      { t: 2, q: "Output is data that has been processed into a:", o: ["Useful form (such as text, graphics, audio, or video)", "Raw unorganized list", "Power outage", "Storage error"], a: 0 },
      { t: 2, q: "A display visually conveys:", o: ["Text, graphics, and video information", "Printed paper sheets", "3-D solid objects", "Magnetic check ink"], a: 0 },
      { t: 2, q: "A monitor is a display packaged as a:", o: ["Separate peripheral device", "Battery charger", "Barcode gun", "Keyboard key"], a: 0 },
      { t: 2, q: "Which digital video connection ports are commonly used for high-quality monitor output?", o: ["DVI, HDMI, and DisplayPort", "MICR, OMR, and RFID", "UPS, AVR, and PDU", "SMS, MMS, and RSS"], a: 0 },
      { t: 2, q: "An Internet-enabled HDTV is commonly called a:", o: ["Smart TV", "Dot-matrix printer", "Flatbed scanner", "Trackball"], a: 0 },
      { t: 2, q: "A printer produces text and graphics on a:", o: ["Physical medium such as paper or other material", "Touch screen only", "Wi-Fi wave", "Microphone"], a: 0 },
      { t: 2, q: "A nonimpact printer forms characters and graphics on paper:", o: ["Without actually contacting the paper", "By hammering metal pins through carbon paper", "By cutting metal sheets", "By shining a projector on a wall"], a: 0 },
      { t: 2, q: "An ink-jet printer forms characters and graphics by:", o: ["Spraying tiny drops of liquid ink onto paper", "Melting plastic layers in 3-D", "Using magnetic check ink", "Projecting light onto a screen"], a: 0 },
      { t: 2, q: "A 3-D printer uses additive manufacturing to create an object by:", o: ["Adding material one horizontal layer at a time", "Shaving wood with a blade", "Scanning old photos", "Playing audio files"], a: 0 },
      { t: 2, q: "A thermal printer generates images by pushing electrically heated pins against:", o: ["Heat-sensitive paper", "Glass monitors", "Magnetic tapes", "Speakers"], a: 0 },
      { t: 2, q: "A data projector projects screen text and images onto a larger screen so an audience can:", o: ["See the image clearly", "Print physical copies", "Scan barcodes", "Store cloud files"], a: 0 },
      { t: 2, q: "An interactive whiteboard is a touch-sensitive display board that shows the image from a:", o: ["Connected computer screen", "Battery cell", "Mouse pad", "Scanner lid"], a: 0 },
      { t: 2, q: "Force feedback in a game controller sends:", o: ["Physical resistance or motion response back to the user in reaction to actions", "Printed receipts", "Email messages", "Power surges"], a: 0 }
    ];

    function build120Questions() {
      const list = [];
      for (let i = 0; i < 120; i++) {
        const base = BASE_QUESTIONS[i % BASE_QUESTIONS.length];
        list.push({
          id: i + 1,
          topic: TOPICS[base.t],
          question: base.q,
          options: [...base.o],
          answer: base.a
        });
      }
      return list;
    }

    function cloneConfig(obj) {
      if (typeof structuredClone === "function") {
        return structuredClone(obj);
      }
      return JSON.parse(JSON.stringify(obj));
    }

    function escapeHtml(str) {
      return String(str ?? "")
        .replace(/&/g, "&amp;")
        .replace(/</g, "&lt;")
        .replace(/>/g, "&gt;")
        .replace(/"/g, "&quot;")
        .replace(/'/g, "&#39;");
    }

    // =========================================================================
    // STATE & PERSISTENCE
    // =========================================================================
    const STORAGE_KEY = "him_sah_quiz_state_v1";

    const defaultConfig = {
      portalActive: true,
      program: "HIM",
      course: "SOFTWARE APPLICATION IN HEALTHCARE",
      instructor: "BOB NINJA 🥷",
      pin: "HIM2026",
      durationSeconds: 3600,
      registerText: "HIM/0001/26, BOB NINJA 🥷\nHIM/0002/26, Ama Mensah\nHIM/0003/26, Kwame Boateng",
      questions: build120Questions(),
      submissions: [],
      emailjs: {
        publicKey: "",
        serviceId: "",
        templateId: ""
      }
    };

    function loadAppState() {
      try {
        const raw = localStorage.getItem(STORAGE_KEY);
        if (!raw) return cloneConfig(defaultConfig);
        const parsed = JSON.parse(raw);
        return {
          ...cloneConfig(defaultConfig),
          ...parsed,
          questions: Array.isArray(parsed.questions) && parsed.questions.length > 0
            ? parsed.questions
            : build120Questions(),
          submissions: Array.isArray(parsed.submissions) ? parsed.submissions : [],
          emailjs: {
            publicKey: (parsed.emailjs && parsed.emailjs.publicKey) || "",
            serviceId: (parsed.emailjs && parsed.emailjs.serviceId) || "",
            templateId: (parsed.emailjs && parsed.emailjs.templateId) || ""
          }
        };
      } catch (e) {
        return cloneConfig(defaultConfig);
      }
    }

    function saveAppState() {
      try {
        localStorage.setItem(STORAGE_KEY, JSON.stringify(appState));
      } catch (e) {
        // Ignore storage quota errors
      }
    }

    let appState = loadAppState();

    // Active student session kept strictly in memory (resets if page closes/refreshes)
    let activeSession = null;
    let adminUnlocked = false;
    let badgeTapCount = 0;
    let badgeTapTimer = null;
    let currentDispatchRecord = null; // holds the submission currently being prepared

    // =========================================================================
    // DOM REFERENCES
    // =========================================================================
    const $ = (id) => document.getElementById(id);

    function formatTime(sec) {
      const s = Math.max(0, Math.floor(sec));
      const hrs = Math.floor(s / 3600);
      const mins = Math.floor((s % 3600) / 60);
      const rem = s % 60;
      return [hrs, mins, rem].map((n) => String(n).padStart(2, "0")).join(":");
    }

    function parseRegisterMap() {
      const map = new Map();
      (appState.registerText || "").split(/\r?\n/).forEach((line) => {
        const parts = line.split(",");
        if (parts.length >= 2) {
          const idx = parts[0].trim().toUpperCase();
          const nm = parts.slice(1).join(",").trim();
          if (idx && nm) map.set(idx, nm);
        }
      });
      return map;
    }

    // =========================================================================
    // HEADER & VIEW ROUTING
    // =========================================================================
    function syncHeaderAndLabels() {
      document.title = `${appState.course} — ${appState.program} Portal`;
      $("header-course-title").textContent = appState.course;
      $("header-program-name").textContent = appState.program;
      $("header-instructor-name").textContent = appState.instructor;

      $("closed-program-label").textContent = appState.program;
      $("closed-course-label").textContent = appState.course;
      $("closed-instructor-label").textContent = appState.instructor;

      $("gate-course-heading").textContent = appState.course;
      const totalQ = appState.questions.length;
      if ($("gate-q-count-inline")) $("gate-q-count-inline").textContent = totalQ;
      if ($("gate-rule-q-count")) $("gate-rule-q-count").textContent = totalQ;
      if ($("gate-btn-q-count")) $("gate-btn-q-count").textContent = totalQ;
      $("paper-course-title").textContent = appState.course;
      $("ty-course-name").textContent = appState.course;
      $("ty-instructor-name").textContent = appState.instructor;
      $("dash-instructor-display").textContent = appState.instructor;

      const dot = $("status-dot");
      const txt = $("status-text");
      if (appState.portalActive) {
        dot.className = "w-2.5 h-2.5 rounded-full bg-emerald-400";
        txt.textContent = "Portal Active";
      } else {
        dot.className = "w-2.5 h-2.5 rounded-full bg-amber-400";
        txt.textContent = "Portal Paused";
      }
    }

    function showOnlyView(viewId) {
      ["portal-closed-view", "registration-gate-view", "exam-paper-view", "submitted-thankyou-view", "instructor-dashboard-view"]
        .forEach((id) => $(id).classList.add("hidden"));
      $(viewId).classList.remove("hidden");

      if (viewId === "exam-paper-view" && activeSession) {
        $("sticky-exam-bar").classList.remove("hidden");
      } else {
        $("sticky-exam-bar").classList.add("hidden");
      }
    }

    function refreshStudentFacingView() {
      syncHeaderAndLabels();
      if (activeSession) {
        showOnlyView("exam-paper-view");
        return;
      }
      if (!appState.portalActive) {
        showOnlyView("portal-closed-view");
      } else {
        showOnlyView("registration-gate-view");
      }
    }

    // =========================================================================
    // REGISTRATION GATE & AUTO-FILL
    // =========================================================================
    $("student-index-input").addEventListener("input", (e) => {
      const code = e.target.value.trim().toUpperCase();
      const map = parseRegisterMap();
      if (code && map.has(code)) {
        $("student-name-input").value = map.get(code);
        $("autofill-notice").classList.remove("hidden");
      } else {
        $("autofill-notice").classList.add("hidden");
      }
    });

    function handleStudentGateSubmit(e) {
      if (e && typeof e.preventDefault === "function") {
        e.preventDefault();
      }
      const errBox = $("gate-error-box");
      errBox.classList.add("hidden");

      if (!appState.portalActive) {
        errBox.textContent = "The assessment portal is currently turned off by your instructor.";
        errBox.classList.remove("hidden");
        return;
      }

      const name = $("student-name-input").value.trim();
      const email = $("student-email-input").value.trim();
      const indexNo = $("student-index-input").value.trim().toUpperCase() || "Not Provided";

      if (!name) {
        errBox.textContent = "Full Name is required.";
        errBox.classList.remove("hidden");
        return;
      }
      if (!email || !/[^\s@]+@[^\s@]+\.[^\s@]+$/.test(email)) {
        errBox.textContent = "Please enter a valid email address.";
        errBox.classList.remove("hidden");
        return;
      }

      startExamSession({ name, email, indexNo });
    }

    $("student-gate-form").addEventListener("submit", handleStudentGateSubmit);

    // =========================================================================
    // RENDER ALL 120 QUESTIONS AT ONCE + TIMER
    // =========================================================================
    function updateAnsweredCounters() {
      if (!activeSession) return;
      const total = appState.questions.length;
      const answered = Object.keys(activeSession.answers).length;
      $("bar-answered-count").textContent = answered;
      $("bar-total-count").textContent = total;
      $("bottom-answered-count").textContent = answered;
      $("bottom-total-count").textContent = total;
    }

    function renderAllQuestionsOnce() {
      const container = $("questions-container");
      container.innerHTML = "";
      const letters = ["A", "B", "C", "D"];

      appState.questions.forEach((item, idx) => {
        const card = document.createElement("div");
        card.className = "bg-white rounded-2xl border border-slate-200 p-5 shadow-sm space-y-3";

        const meta = document.createElement("div");
        meta.className = "flex items-center justify-between gap-2 text-xs font-semibold text-teal-700";
        const qNumSpan = document.createElement("span");
        qNumSpan.textContent = `Question ${idx + 1} of ${appState.questions.length}`;
        const topicSpan = document.createElement("span");
        topicSpan.className = "bg-teal-50 border border-teal-200 px-2.5 py-0.5 rounded-full";
        topicSpan.textContent = item.topic || "Assessment";
        meta.appendChild(qNumSpan);
        meta.appendChild(topicSpan);

        const qText = document.createElement("p");
        qText.className = "text-sm sm:text-base font-semibold text-slate-900 leading-snug";
        qText.textContent = `${idx + 1}. ${item.question}`;

        const optsWrap = document.createElement("div");
        optsWrap.className = "grid grid-cols-1 sm:grid-cols-2 gap-2.5 pt-1";

        item.options.forEach((optText, optIdx) => {
          const inputId = `q_${item.id}_opt_${optIdx}`;
          const wrapper = document.createElement("div");

          const radio = document.createElement("input");
          radio.type = "radio";
          radio.name = `question_${item.id}`;
          radio.id = inputId;
          radio.value = String(optIdx);
          radio.className = "sr-only option-radio";
          if (activeSession && activeSession.answers[item.id] === optIdx) {
            radio.checked = true;
          }

          radio.addEventListener("change", () => {
            if (!activeSession) return;
            activeSession.answers[item.id] = optIdx;
            updateAnsweredCounters();
          });

          const label = document.createElement("label");
          label.htmlFor = inputId;
          label.className = "option-card option-label flex items-start gap-2.5 p-3 rounded-xl border border-slate-200 text-xs sm:text-sm text-slate-700 cursor-pointer";

          const letterSpan = document.createElement("span");
          letterSpan.className = "font-bold text-slate-500";
          letterSpan.textContent = `${letters[optIdx]}.`;

          const optSpan = document.createElement("span");
          optSpan.textContent = optText;

          label.appendChild(letterSpan);
          label.appendChild(optSpan);

          wrapper.appendChild(radio);
          wrapper.appendChild(label);
          optsWrap.appendChild(wrapper);
        });

        card.appendChild(meta);
        card.appendChild(qText);
        card.appendChild(optsWrap);
        container.appendChild(card);
      });

      updateAnsweredCounters();
    }

    function startExamSession(studentInfo) {
      if (activeSession && activeSession.timerId) {
        clearInterval(activeSession.timerId);
      }

      activeSession = {
        name: studentInfo.name,
        email: studentInfo.email,
        indexNo: studentInfo.indexNo,
        answers: {},
        remainingSeconds: Math.min(86400, Math.max(10, Number(appState.durationSeconds) || 3600)),
        timerId: null
      };

      $("paper-student-name").textContent = activeSession.name;
      $("paper-student-email").textContent = activeSession.email;
      $("paper-student-index").textContent = activeSession.indexNo;
      $("bar-student-name").textContent = `${activeSession.name} (${activeSession.indexNo})`;
      $("countdown-display").textContent = formatTime(activeSession.remainingSeconds);

      renderAllQuestionsOnce();
      showOnlyView("exam-paper-view");
      window.scrollTo({ top: 0, behavior: "smooth" });

      activeSession.timerId = setInterval(() => {
        if (!activeSession) return;
        activeSession.remainingSeconds -= 1;
        $("countdown-display").textContent = formatTime(activeSession.remainingSeconds);
        if (activeSession.remainingSeconds <= 0) {
          finalizeSubmission(true);
        }
      }, 1000);
    }

    function finalizeSubmission(autoSubmitted = false) {
      if (!activeSession) return;
      if (activeSession.timerId) clearInterval(activeSession.timerId);

      const questions = appState.questions;
      let score = 0;
      const missedItems = [];
      const letters = ["A", "B", "C", "D"];

      questions.forEach((q, i) => {
        const chosen = activeSession.answers[q.id];
        if (chosen === q.answer) {
          score += 1;
        } else {
          missedItems.push({
            number: i + 1,
            question: q.question,
            chosenText: chosen !== undefined ? `${letters[chosen]}. ${q.options[chosen]}` : "No answer selected",
            correctText: `${letters[q.answer]}. ${q.options[q.answer]}`
          });
        }
      });

      const refId = "HIM-" + Math.random().toString(36).substring(2, 8).toUpperCase();
      const nowStr = new Date().toLocaleString();

      const record = {
        id: refId,
        name: activeSession.name,
        indexNo: activeSession.indexNo,
        email: activeSession.email,
        score,
        total: questions.length,
        missedItems,
        submittedAt: nowStr,
        autoSubmitted,
        sentStatus: "Pending"
      };

      appState.submissions.unshift(record);
      saveAppState();

      $("ty-student-email").textContent = record.email;
      $("ty-ref-id").textContent = record.id;
      $("ty-time").textContent = record.submittedAt;

      activeSession = null;
      $("student-gate-form").reset();
      $("autofill-notice").classList.add("hidden");

      showOnlyView("submitted-thankyou-view");
      window.scrollTo({ top: 0, behavior: "smooth" });
    }

    $("bar-submit-btn").addEventListener("click", () => finalizeSubmission(false));
    $("bottom-submit-btn").addEventListener("click", () => finalizeSubmission(false));
    $("ty-new-session-btn").addEventListener("click", () => refreshStudentFacingView());

    // Deter accidental copy/context menu during active exam without blocking typing/selecting options
    document.addEventListener("contextmenu", (e) => {
      if (activeSession && $("exam-paper-view").contains(e.target)) {
        e.preventDefault();
      }
    });

    // =========================================================================
    // HIDDEN INSTRUCTOR DASHBOARD ACCESS & CONTROLS
    // =========================================================================
    function openInstructorPortal() {
      showOnlyView("instructor-dashboard-view");
      if (adminUnlocked) {
        $("admin-pin-lock").classList.add("hidden");
        $("admin-panel-body").classList.remove("hidden");
        populateAdminFields();
      } else {
        $("admin-pin-lock").classList.remove("hidden");
        $("admin-panel-body").classList.add("hidden");
        $("admin-pin-input").value = "";
        $("pin-error-msg").classList.add("hidden");
      }
      window.scrollTo({ top: 0, behavior: "smooth" });
    }

    // Secret badge tap (5 taps within 2.5s)
    $("him-secret-badge").addEventListener("click", () => {
      badgeTapCount += 1;
      clearTimeout(badgeTapTimer);
      badgeTapTimer = setTimeout(() => { badgeTapCount = 0; }, 2500);
      if (badgeTapCount >= 5) {
        badgeTapCount = 0;
        openInstructorPortal();
      }
    });

    // Secret keyboard shortcut: Ctrl+Shift+A or Alt+Shift+I
    document.addEventListener("keydown", (e) => {
      if ((e.ctrlKey && e.shiftKey && e.key.toLowerCase() === "a") ||
          (e.altKey && e.shiftKey && e.key.toLowerCase() === "i")) {
        e.preventDefault();
        openInstructorPortal();
      }
    });

    // Secret URL param or hash check on load
    (function checkSecretUrlTrigger() {
      const params = new URLSearchParams(window.location.search);
      if (params.get("admin") === "1" || window.location.hash === "#instructor") {
        setTimeout(() => openInstructorPortal(), 50);
      }
    })();

    $("exit-admin-lock-btn").addEventListener("click", () => {
      refreshStudentFacingView();
    });

    $("admin-pin-form").addEventListener("submit", (e) => {
      e.preventDefault();
      const entered = $("admin-pin-input").value.trim();
      if (entered === appState.pin) {
        adminUnlocked = true;
        $("admin-pin-lock").classList.add("hidden");
        $("admin-panel-body").classList.remove("hidden");
        populateAdminFields();
      } else {
        $("pin-error-msg").textContent = "Incorrect PIN.";
        $("pin-error-msg").classList.remove("hidden");
      }
    });

    $("lock-admin-btn").addEventListener("click", () => {
      adminUnlocked = false;
      refreshStudentFacingView();
    });

    function populateAdminFields() {
      $("cfg-program").value = appState.program;
      $("cfg-course").value = appState.course;
      $("cfg-instructor").value = appState.instructor;
      $("cfg-pin").value = appState.pin;

      const totalMins = Math.round((appState.durationSeconds || 3600) / 60);
      $("cfg-hours").value = Math.min(24, Math.floor(totalMins / 60));
      $("cfg-minutes").value = totalMins % 60;

      $("register-textarea").value = appState.registerText || "";
      $("qbank-count").textContent = appState.questions.length;

      // EmailJS fields
      $("cfg-emailjs-public").value = appState.emailjs.publicKey || "";
      $("cfg-emailjs-service").value = appState.emailjs.serviceId || "";
      $("cfg-emailjs-template").value = appState.emailjs.templateId || "";
      updateEmailJSStatus();

      const toggleBtn = $("toggle-portal-btn");
      if (appState.portalActive) {
        toggleBtn.textContent = "Portal: ON";
        toggleBtn.className = "px-4 py-2 rounded-xl text-xs font-bold transition cursor-pointer bg-emerald-500 text-slate-950";
      } else {
        toggleBtn.textContent = "Portal: OFF";
        toggleBtn.className = "px-4 py-2 rounded-xl text-xs font-bold transition cursor-pointer bg-amber-400 text-slate-950";
      }

      renderSubmissionsTable();
    }

    function updateEmailJSStatus() {
      const ok = appState.emailjs.publicKey && appState.emailjs.serviceId && appState.emailjs.templateId;
      $("emailjs-status").textContent = ok
        ? "✓ EmailJS configured — ready to send from bobninja7000@gmail.com"
        : "Not configured yet — follow the steps above";
      $("emailjs-status").className = ok
        ? "text-xs text-emerald-700 font-medium"
        : "text-xs text-slate-500";
    }

    $("toggle-portal-btn").addEventListener("click", () => {
      appState.portalActive = !appState.portalActive;
      saveAppState();
      syncHeaderAndLabels();
      populateAdminFields();
    });

    $("save-meta-btn").addEventListener("click", () => {
      appState.program = $("cfg-program").value.trim() || "HIM";
      appState.course = $("cfg-course").value.trim() || "SOFTWARE APPLICATION IN HEALTHCARE";
      appState.instructor = $("cfg-instructor").value.trim() || "BOB NINJA 🥷";
      appState.pin = $("cfg-pin").value.trim() || "HIM2026";
      saveAppState();
      syncHeaderAndLabels();
      populateAdminFields();
      alert("Program, course, instructor, and PIN updated.");
    });

    $("save-emailjs-btn").addEventListener("click", () => {
      appState.emailjs = {
        publicKey: $("cfg-emailjs-public").value.trim(),
        serviceId: $("cfg-emailjs-service").value.trim(),
        templateId: $("cfg-emailjs-template").value.trim()
      };
      saveAppState();
      updateEmailJSStatus();
      alert("EmailJS settings saved. You can now send results directly from the website.");
    });

    function setDurationFromMinutes(totalMins) {
      const clampedMins = Math.min(1440, Math.max(1, Number(totalMins) || 60));
      appState.durationSeconds = clampedMins * 60;
      if (activeSession) {
        activeSession.remainingSeconds = appState.durationSeconds;
        $("countdown-display").textContent = formatTime(activeSession.remainingSeconds);
      }
      saveAppState();
      populateAdminFields();
      alert(`Quiz duration set to ${clampedMins} minute(s) (${(clampedMins / 60).toFixed(2)} hrs).`);
    }

    $("apply-duration-btn").addEventListener("click", () => {
      const hrs = Math.min(24, Math.max(0, Number($("cfg-hours").value) || 0));
      const mins = Math.min(59, Math.max(0, Number($("cfg-minutes").value) || 0));
      const total = hrs * 60 + mins;
      if (total <= 0) {
        alert("Please set at least 1 minute.");
        return;
      }
      setDurationFromMinutes(total);
    });

    document.querySelectorAll(".preset-dur-btn").forEach((btn) => {
      btn.addEventListener("click", () => {
        setDurationFromMinutes(Number(btn.dataset.presetMins));
      });
    });

    function addExtraTimeMinutes(minsToAdd) {
      const add = Number(minsToAdd) || 0;
      if (add <= 0) return;
      if (activeSession) {
        activeSession.remainingSeconds = Math.min(86400, activeSession.remainingSeconds + add * 60);
        $("countdown-display").textContent = formatTime(activeSession.remainingSeconds);
        alert(`Added +${add} minute(s) to the active student's timer.`);
      } else {
        appState.durationSeconds = Math.min(86400, appState.durationSeconds + add * 60);
        saveAppState();
        populateAdminFields();
        alert(`Added +${add} minute(s) to default quiz duration.`);
      }
    }

    document.querySelectorAll(".add-time-btn").forEach((btn) => {
      btn.addEventListener("click", () => addExtraTimeMinutes(Number(btn.dataset.addMins)));
    });

    $("apply-custom-extra-btn").addEventListener("click", () => {
      addExtraTimeMinutes(Number($("custom-extra-mins").value));
      $("custom-extra-mins").value = "";
    });

    // =========================================================================
    // SUBMISSIONS & SINGLE-CLICK RESULT DISPATCH
    // =========================================================================
    function buildResultMessage(rec, includeCorrections) {
      const pct = rec.total > 0 ? ((rec.score / rec.total) * 100).toFixed(1) : "0.0";

      let plain =
`Subject: Score released: ${appState.course}

Dear ${rec.name},

Your score has been released for ${appState.course}.

${appState.course}
${rec.score} / ${rec.total}  (${pct}%)

Student Name : ${rec.name}
Index Number : ${rec.indexNo}
Submission Ref: ${rec.id}
Submitted    : ${rec.submittedAt}
`;

      if (includeCorrections) {
        if (!rec.missedItems || rec.missedItems.length === 0) {
          plain += `
Questions Review: Excellent work — all questions were answered correctly!
`;
        } else {
          plain += `
Questions Answered Incorrectly / Missed (${rec.missedItems.length}) — For Future Study:
`;
          rec.missedItems.forEach((m) => {
            plain += `
Q${m.number}: ${m.question}
  Your Answer   : ${m.chosenText}
  Correct Answer: ${m.correctText}
`;
          });
        }
      } else {
        plain += `
(Detailed question-by-question review was not included by the instructor.)
`;
      }

      plain += `
Best regards,
${appState.instructor}
Course Instructor — ${appState.course}
bobninja7000@gmail.com`;

      let html = `
<div style="font-family: -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, Helvetica, Arial, sans-serif; max-width: 560px; margin: 0 auto; color: #0f172a;">
  <p style="font-size: 15px; line-height: 1.5;">Dear ${escapeHtml(rec.name)},</p>
  <p style="font-size: 15px; line-height: 1.5;">Your score has been released for <strong>${escapeHtml(appState.course)}</strong>.</p>

  <div style="background: #f0fdf4; border: 1px solid #bbf7d0; border-radius: 12px; padding: 20px 24px; margin: 20px 0;">
    <div style="font-size: 14px; color: #166534; margin-bottom: 6px;">${escapeHtml(appState.course)}</div>
    <div style="font-size: 32px; font-weight: 700; color: #15803d; letter-spacing: -0.5px;">${rec.score} / ${rec.total}</div>
    <div style="font-size: 13px; color: #166534; margin-top: 4px;">${pct}%</div>
  </div>

  <table style="width: 100%; font-size: 13px; color: #334155; margin-bottom: 16px;">
    <tr><td style="padding: 3px 0; width: 120px;">Student Name</td><td style="padding: 3px 0;"><strong>${escapeHtml(rec.name)}</strong></td></tr>
    <tr><td style="padding: 3px 0;">Index Number</td><td style="padding: 3px 0;">${escapeHtml(rec.indexNo)}</td></tr>
    <tr><td style="padding: 3px 0;">Submission Ref</td><td style="padding: 3px 0; font-family: monospace;">${escapeHtml(rec.id)}</td></tr>
    <tr><td style="padding: 3px 0;">Submitted</td><td style="padding: 3px 0;">${escapeHtml(rec.submittedAt)}</td></tr>
  </table>
`;

      if (includeCorrections) {
        if (!rec.missedItems || rec.missedItems.length === 0) {
          html += `<p style="font-size: 14px; color: #15803d;"><strong>Questions Review:</strong> Excellent work — all questions were answered correctly!</p>`;
        } else {
          html += `<p style="font-size: 14px; font-weight: 600; margin-top: 20px;">Questions Answered Incorrectly / Missed (${rec.missedItems.length}) — For Future Study:</p>`;
          rec.missedItems.forEach((m) => {
            html += `
<div style="background: #f8fafc; border: 1px solid #e2e8f0; border-radius: 8px; padding: 12px 14px; margin: 10px 0; font-size: 13px;">
  <div style="font-weight: 600; margin-bottom: 6px;">Q${m.number}: ${escapeHtml(m.question)}</div>
  <div style="color: #b91c1c;">Your Answer: ${escapeHtml(m.chosenText)}</div>
  <div style="color: #15803d; margin-top: 2px;">Correct Answer: ${escapeHtml(m.correctText)}</div>
</div>`;
          });
        }
      } else {
        html += `<p style="font-size: 13px; color: #64748b; font-style: italic;">(Detailed question-by-question review was not included by the instructor.)</p>`;
      }

      html += `
  <p style="font-size: 14px; margin-top: 24px;">
    Best regards,<br>
    <strong>${escapeHtml(appState.instructor)}</strong><br>
    Course Instructor — ${escapeHtml(appState.course)}<br>
    <a href="mailto:bobninja7000@gmail.com" style="color: #0d9488;">bobninja7000@gmail.com</a>
  </p>
</div>`;

      return { plain, html, subject: `Score released: ${appState.course}` };
    }

    function renderSubmissionsTable() {
      const tbody = $("submissions-tbody");
      tbody.innerHTML = "";

      if (!appState.submissions.length) {
        tbody.innerHTML = `<tr><td colspan="6" class="py-6 text-center text-slate-400">No student submissions recorded yet.</td></tr>`;
        return;
      }

      appState.submissions.forEach((rec, index) => {
        const tr = document.createElement("tr");
        const pct = rec.total > 0 ? ((rec.score / rec.total) * 100).toFixed(1) : "0.0";
        const statusBadge = rec.sentStatus === "Sent"
          ? `<span class="px-2 py-0.5 rounded-full text-xs font-semibold bg-emerald-100 text-emerald-800">Sent</span>`
          : `<span class="px-2 py-0.5 rounded-full text-xs font-semibold bg-amber-100 text-amber-800">Pending</span>`;

        tr.innerHTML = `
          <td class="py-2.5 px-3 font-semibold text-slate-900">${escapeHtml(rec.name)}</td>
          <td class="py-2.5 px-3 font-mono text-xs text-slate-600">${escapeHtml(rec.indexNo)}</td>
          <td class="py-2.5 px-3 text-slate-700">${escapeHtml(rec.email)}</td>
          <td class="py-2.5 px-3 font-semibold text-slate-900">${rec.score}/${rec.total} (${pct}%)</td>
          <td class="py-2.5 px-3">${statusBadge}</td>
          <td class="py-2.5 px-3 text-right">
            <button type="button" data-sub-idx="${index}"
              class="send-single-result-btn px-3 py-1.5 rounded-lg bg-teal-700 hover:bg-teal-600 text-white text-xs font-bold cursor-pointer">
              Send Results
            </button>
          </td>
        `;
        tbody.appendChild(tr);
      });

      document.querySelectorAll(".send-single-result-btn").forEach((btn) => {
        btn.addEventListener("click", () => {
          const idx = Number(btn.dataset.subIdx);
          const rec = appState.submissions[idx];
          if (!rec) return;

          currentDispatchRecord = rec;
          const includeCorr = $("include-corrections-toggle").checked;
          const { plain, subject } = buildResultMessage(rec, includeCorr);

          const mailtoSubject = encodeURIComponent(subject);
          const mailtoBody = encodeURIComponent(plain);
          $("mailto-result-link").href = `mailto:${encodeURIComponent(rec.email)}?subject=${mailtoSubject}&body=${mailtoBody}`;

          $("dispatch-target-email").textContent = rec.email;
          $("result-message-preview").textContent = plain;
          $("result-dispatch-box").classList.remove("hidden");
          $("emailjs-send-feedback").classList.add("hidden");

          const emailjsReady = appState.emailjs.publicKey && appState.emailjs.serviceId && appState.emailjs.templateId;
          if (emailjsReady) {
            $("send-via-emailjs-btn").classList.remove("hidden");
          } else {
            $("send-via-emailjs-btn").classList.add("hidden");
          }

          $("result-dispatch-box").scrollIntoView({ behavior: "smooth", block: "nearest" });
        });
      });
    }

    // EmailJS send handler
    $("send-via-emailjs-btn").addEventListener("click", async () => {
      if (!currentDispatchRecord) return;
      const rec = currentDispatchRecord;
      const includeCorr = $("include-corrections-toggle").checked;
      const { plain, html, subject } = buildResultMessage(rec, includeCorr);

      const feedback = $("emailjs-send-feedback");
      feedback.classList.remove("hidden");
      feedback.className = "text-xs rounded-lg p-2.5 bg-slate-800 text-slate-200";
      feedback.textContent = "Sending email… please wait";

      try {
        emailjs.init({ publicKey: appState.emailjs.publicKey });

        await emailjs.send(
          appState.emailjs.serviceId,
          appState.emailjs.templateId,
          {
            to_email: rec.email,
            from_name: appState.instructor,
            reply_to: "bobninja7000@gmail.com",
            subject: subject,
            message_html: html,
            message: plain,
            student_name: rec.name,
            score: `${rec.score} / ${rec.total}`,
            course: appState.course
          }
        );

        rec.sentStatus = "Sent";
        saveAppState();
        renderSubmissionsTable();

        feedback.className = "text-xs rounded-lg p-2.5 bg-emerald-900/60 text-emerald-200 border border-emerald-700";
        feedback.textContent = `✓ Email sent successfully to ${rec.email} from bobninja7000@gmail.com`;
      } catch (err) {
        console.error(err);
        feedback.className = "text-xs rounded-lg p-2.5 bg-rose-900/60 text-rose-200 border border-rose-700";
        feedback.textContent = `Failed to send: ${err?.text || err?.message || "Unknown error"}. Check your EmailJS keys and template variables.`;
      }
    });

    $("copy-result-msg-btn").addEventListener("click", () => {
      const text = $("result-message-preview").textContent;
      navigator.clipboard?.writeText(text).then(() => {
        alert("Result message copied to clipboard.");
      }).catch(() => {
        alert("Select and copy the message from the box.");
      });
    });

    $("export-csv-btn").addEventListener("click", () => {
      const rows = [["Ref ID", "Student Name", "Index Number", "Gmail", "Score", "Total", "Submitted At", "Status"]];
      appState.submissions.forEach((r) => {
        rows.push([r.id, r.name, r.indexNo, r.email, r.score, r.total, r.submittedAt, r.sentStatus]);
      });
      const csv = rows.map((row) => row.map((cell) => `"${String(cell).replace(/"/g, '""')}"`).join(",")).join("\n");
      const blob = new Blob([csv], { type: "text/csv;charset=utf-8;" });
      const url = URL.createObjectURL(blob);
      const a = document.createElement("a");
      a.href = url;
      a.download = "him-quiz-results.csv";
      a.click();
      URL.revokeObjectURL(url);
    });

    $("clear-submissions-btn").addEventListener("click", () => {
      if (!confirm("Delete all recorded student submissions?")) return;
      appState.submissions = [];
      saveAppState();
      $("result-dispatch-box").classList.add("hidden");
      renderSubmissionsTable();
    });

    // =========================================================================
    // REGISTER & QUESTION BANK MANAGEMENT
    // =========================================================================
    $("save-register-btn").addEventListener("click", () => {
      appState.registerText = $("register-textarea").value;
      saveAppState();
      alert("Class register saved.");
    });

    $("add-question-btn").addEventListener("click", () => {
      const qText = $("new-q-text").value.trim();
      const opts = [0, 1, 2, 3].map((i) => $(`new-q-opt${i}`).value.trim());
      const ans = Number($("new-q-ans").value);

      if (!qText || opts.some((o) => !o)) {
        alert("Please fill in the question and all four options (A–D).");
        return;
      }

      appState.questions.push({
        id: appState.questions.length + 1,
        topic: TOPICS[appState.questions.length % TOPICS.length],
        question: qText,
        options: opts,
        answer: ans
      });

      saveAppState();
      syncHeaderAndLabels();
      $("new-q-text").value = "";
      [0, 1, 2, 3].forEach((i) => { $(`new-q-opt${i}`).value = ""; });
      $("qbank-count").textContent = appState.questions.length;
      alert(`Question added. Total questions: ${appState.questions.length}`);
    });

    // =========================================================================
    // MASS QUESTION PASTE PARSER (SUPPORTS AI-GENERATED NUMBERED MCQs)
    // =========================================================================
    function parseMassQuestions(rawText) {
      const letterMap = { A: 0, B: 1, C: 2, D: 3 };
      const lines = rawText.replace(/\r\n/g, "\n").split("\n");
      const parsed = [];
      const errors = [];

      let current = null;
      let lastField = null;

      function finalizeCurrent() {
        if (!current) return;
        const opts = [current.opts[0], current.opts[1], current.opts[2], current.opts[3]];
        if (!current.q.trim()) {
          errors.push(`Question #${current.num || parsed.length + 1}: Missing question text.`);
        } else if (opts.some((o) => !o || !o.trim())) {
          errors.push(`Question #${current.num || parsed.length + 1} ("${current.q.slice(0, 35)}..."): Missing one or more options (A–D).`);
        } else if (current.ans === null || current.ans < 0 || current.ans > 3) {
          errors.push(`Question #${current.num || parsed.length + 1} ("${current.q.slice(0, 35)}..."): Missing correct answer (e.g., Answer: A).`);
        } else {
          parsed.push({
            topic: current.topic || appState.course || "Assessment",
            question: current.q.trim(),
            options: opts.map((o) => o.trim()),
            answer: current.ans
          });
        }
        current = null;
        lastField = null;
      }

      const qStartRe = /^\s*(?:\*\*)?(?:Q(?:uestion)?\s*)?(\d+)[.)\]:-]+(?:\*\*)?\s*(.+)$/i;
      const optRe = /^\s*(?:[-•]\s*)?(\*?)\s*\(?([A-Da-d])\)?[.)\]:-]\s*(.+)$/;
      const ansRe = /^\s*(?:\*\*)?(?:Correct\s*)?(?:Ans(?:wer)?|Key)(?:\*\*)?\s*[:=-]\s*(?:\*\*)?(?:Option\s*)?\(?([A-Da-d])\)?(?:[.)\]:-].*)?(?:\*\*)?\s*$/i;

      for (const rawLine of lines) {
        const line = rawLine.trim();
        if (!line) continue;

        if (/^[-=*_]{3,}$/.test(line) || /^#{1,6}\s+/.test(line)) {
          continue;
        }

        const ansMatch = line.match(ansRe);
        if (ansMatch && current) {
          current.ans = letterMap[ansMatch[1].toUpperCase()];
          lastField = null;
          continue;
        }

        const optMatch = line.match(optRe);
        if (optMatch && current) {
          const leadingStar = optMatch[1] === "*";
          const letter = optMatch[2].toUpperCase();
          let optBody = optMatch[3].trim();
          const idx = letterMap[letter];

          let isMarkedCorrect = leadingStar;
          if (/\*\s*$/.test(optBody)) {
            isMarkedCorrect = true;
            optBody = optBody.replace(/\*+\s*$/, "").trim();
          }
          if (/\((?:correct|answer)\)\s*$/i.test(optBody)) {
            isMarkedCorrect = true;
            optBody = optBody.replace(/\((?:correct|answer)\)\s*$/i, "").trim();
          }

          current.opts[idx] = optBody;
          if (isMarkedCorrect) {
            current.ans = idx;
          }
          lastField = `opt${idx}`;
          continue;
        }

        const qMatch = line.match(qStartRe);
        if (qMatch) {
          finalizeCurrent();
          current = {
            num: qMatch[1],
            q: qMatch[2].replace(/^\*\*|\*\*$/g, "").trim(),
            opts: ["", "", "", ""],
            ans: null
          };
          lastField = "q";
          continue;
        }

        if (current && lastField === "q") {
          current.q += " " + line;
        } else if (current && lastField && lastField.startsWith("opt")) {
          const oIdx = Number(lastField.replace("opt", ""));
          current.opts[oIdx] += " " + line;
        }
      }

      finalizeCurrent();
      return { parsed, errors };
    }

    function showMassFeedback(isSuccess, htmlMsg) {
      const box = $("mass-paste-feedback");
      box.innerHTML = htmlMsg;
      box.className = isSuccess
        ? "text-xs rounded-lg p-2.5 bg-emerald-50 border border-emerald-200 text-emerald-800"
        : "text-xs rounded-lg p-2.5 bg-rose-50 border border-rose-200 text-rose-700";
      box.classList.remove("hidden");
    }

    function handleMassImport(mode) {
      const raw = $("mass-questions-textarea").value;
      if (!raw.trim()) {
        showMassFeedback(false, "Please paste your numbered questions and answers into the box first.");
        return;
      }

      const { parsed, errors } = parseMassQuestions(raw);
      if (parsed.length === 0) {
        const detail = errors.length ? `<br>• ${errors.slice(0, 3).map(escapeHtml).join("<br>• ")}` : "";
        showMassFeedback(false, `Could not detect valid questions. Make sure each question is numbered (1., 2., ...) with options A–D and an Answer line (e.g., Answer: B).${detail}`);
        return;
      }

      if (mode === "replace") {
        appState.questions = parsed.map((item, idx) => ({
          id: idx + 1,
          topic: item.topic,
          question: item.question,
          options: item.options,
          answer: item.answer
        }));
      } else {
        const startId = appState.questions.length;
        parsed.forEach((item, idx) => {
          appState.questions.push({
            id: startId + idx + 1,
            topic: item.topic,
            question: item.question,
            options: item.options,
            answer: item.answer
          });
        });
      }

      saveAppState();
      syncHeaderAndLabels();
      $("qbank-count").textContent = appState.questions.length;
      $("mass-questions-textarea").value = "";

      const warnNote = errors.length
        ? `<div class="mt-1 text-amber-800">Note: ${errors.length} block(s) skipped due to missing options/answer.</div>`
        : "";
      const actionLabel = mode === "replace" ? "Replaced question bank with" : "Added";
      showMassFeedback(true, `✓ ${actionLabel} <strong>${parsed.length}</strong> question(s). Total active questions: <strong>${appState.questions.length}</strong>.${warnNote}`);
    }

    $("mass-replace-btn").addEventListener("click", () => handleMassImport("replace"));
    $("mass-append-btn").addEventListener("click", () => handleMassImport("append"));

    $("copy-ai-prompt-btn").addEventListener("click", () => {
      const promptTemplate = `Generate [NUMBER] multiple-choice questions on [TOPIC]. Format EVERY question strictly like this so I can paste it into my exam portal:

1. Question text here?
A. First option
B. Second option
C. Third option
D. Fourth option
Answer: A

2. Next question text here?
A. First option
B. Second option
C. Third option
D. Fourth option
Answer: C`;
      navigator.clipboard?.writeText(promptTemplate).then(() => {
        showMassFeedback(true, "✓ Copied AI format prompt! Paste it into your AI when generating questions.");
      }).catch(() => {
        showMassFeedback(true, "Format: Numbered question (1.), options A. B. C. D., and Answer: X on its own line.");
      });
    });

    $("reset-default-q-btn").addEventListener("click", () => {
      if (!confirm("Reset question bank back to the default 120 Level 100 questions?")) return;
      appState.questions = build120Questions();
      saveAppState();
      syncHeaderAndLabels();
      $("qbank-count").textContent = appState.questions.length;
      alert("Reset to 120 default questions.");
    });

    // =========================================================================
    // DOWNLOAD STANDALONE index.html FILE
    // =========================================================================
    $("download-standalone-html-btn").addEventListener("click", () => {
      const bakedState = {
        portalActive: appState.portalActive,
        program: appState.program,
        course: appState.course,
        instructor: appState.instructor,
        pin: appState.pin,
        durationSeconds: appState.durationSeconds,
        registerText: appState.registerText,
        questions: appState.questions,
        submissions: [],
        emailjs: appState.emailjs
      };

      const serializedState = JSON.stringify(bakedState, null, 2).replace(/<\/script>/gi, "<\\/script>");
      let sourceHtml = "<!DOCTYPE html>\n" + document.documentElement.outerHTML;
      sourceHtml = sourceHtml.replace(
        /const defaultConfig = \{[\s\S]*?\n    \};/,
        `const defaultConfig = ${serializedState};`
      );

      const blob = new Blob([sourceHtml], { type: "text/html;charset=utf-8;" });
      const url = URL.createObjectURL(blob);
      const a = document.createElement("a");
      a.href = url;
      a.download = "index.html";
      a.click();
      URL.revokeObjectURL(url);
    });

    // Initial render
    refreshStudentFacingView();
  </script>
</body>
</html>
