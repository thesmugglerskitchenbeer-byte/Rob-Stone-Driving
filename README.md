<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <title>AutoCoach – Learner Syllabus (Automatic)</title>
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <style>
    * {
      box-sizing: border-box;
      font-family: system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
    }
    body {
      margin: 0;
      background: #f4f5f7;
      color: #222;
    }
    header {
      padding: 12px 16px;
      background: #111827;
      color: white;
      display: flex;
      align-items: center;
      justify-content: space-between;
    }
    header h1 {
      margin: 0;
      font-size: 18px;
    }
    header small {
      opacity: 0.7;
      font-size: 12px;
    }

    .app {
      display: flex;
      min-height: calc(100vh - 52px);
    }
    .sidebar {
      width: 260px;
      background: #111827;
      color: white;
      padding: 16px;
    }
    .sidebar h2 {
      font-size: 14px;
      margin: 0 0 8px;
      text-transform: uppercase;
      letter-spacing: .04em;
      opacity: 0.7;
    }
    .pupil-list {
      max-height: calc(100vh - 180px);
      overflow-y: auto;
      margin-bottom: 16px;
    }
    .pupil-item {
      padding: 8px 10px;
      border-radius: 8px;
      margin-bottom: 6px;
      background: #1f2937;
      cursor: pointer;
      font-size: 14px;
      display: flex;
      justify-content: space-between;
      align-items: center;
    }
    .pupil-item.active {
      background: #2563eb;
    }
    .pupil-item span {
      pointer-events: none;
    }
    .pupil-progress {
      font-size: 11px;
      opacity: 0.8;
    }

    .sidebar form {
      margin-top: 12px;
      display: flex;
      gap: 6px;
    }
    .sidebar input[type="text"] {
      flex: 1;
      padding: 6px 8px;
      border-radius: 6px;
      border: none;
      font-size: 13px;
    }
    .sidebar button {
      border: none;
      border-radius: 6px;
      padding: 6px 8px;
      background: #10b981;
      color: #022c22;
      font-size: 13px;
      cursor: pointer;
    }

    .main {
      flex: 1;
      padding: 16px;
      overflow-y: auto;
    }
    .main-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      margin-bottom: 12px;
      flex-wrap: wrap;
      gap: 8px;
    }
    .main-header h2 {
      margin: 0;
      font-size: 18px;
    }
    .tagline {
      font-size: 12px;
      color: #4b5563;
    }
    .pill-row {
      display: flex;
      gap: 6px;
      flex-wrap: wrap;
      font-size: 11px;
    }
    .pill {
      background: #e5e7eb;
      padding: 3px 8px;
      border-radius: 999px;
    }

    .card {
      background: white;
      border-radius: 12px;
      padding: 12px 14px;
      margin-bottom: 12px;
      box-shadow: 0 1px 3px rgba(15, 23, 42, 0.15);
    }
    .card h3 {
      margin: 0 0 8px;
      font-size: 15px;
    }
    .card h4 {
      margin: 8px 0 6px;
      font-size: 13px;
      color: #4b5563;
      text-transform: uppercase;
      letter-spacing: .04em;
    }
    .card small {
      font-size: 11px;
      color: #6b7280;
    }

    .topic-header {
      display: flex;
      justify-content: space-between;
      align-items: center;
      cursor: pointer;
    }
    .topic-title {
      font-weight: 600;
      font-size: 14px;
    }
    .topic-skill-tags {
      display: flex;
      gap: 4px;
      flex-wrap: wrap;
      font-size: 10px;
    }
    .topic-skill-tags span {
      background: #eff6ff;
      color: #1d4ed8;
      padding: 2px 6px;
      border-radius: 999px;
    }
    .topic-toggle {
      font-size: 18px;
      color: #9ca3af;
    }

    .topic-body {
      margin-top: 8px;
      border-top: 1px solid #e5e7eb;
      padding-top: 8px;
      display: none;
    }
    .topic-body.open {
      display: block;
    }

    .outcome-row {
      display: flex;
      justify-content: space-between;
      align-items: center;
      padding: 4px 0;
      gap: 8px;
    }
    .outcome-text {
      font-size: 13px;
      flex: 1;
    }
    .outcome-controls {
      display: flex;
      flex-direction: column;
      align-items: flex-end;
      gap: 2px;
    }
    .status-select {
      font-size: 11px;
      padding: 3px 5px;
    }
    .status-badge {
      font-size: 10px;
      padding: 2px 6px;
      border-radius: 999px;
      background: #e5e7eb;
      color: #374151;
    }
    .status-badge.in-progress {
      background: #fef3c7;
      color: #92400e;
    }
    .status-badge.independent {
      background: #dcfce7;
      color: #166534;
    }

    .small-label {
      font-size: 11px;
      color: #6b7280;
    }

    .lesson-log {
      font-size: 12px;
    }
    .lesson-entry {
      border-left: 3px solid #e5e7eb;
      padding-left: 8px;
      margin-bottom: 8px;
    }
    .lesson-entry strong {
      font-size: 12px;
    }
    .lesson-meta {
      color: #6b7280;
      font-size: 11px;
    }

    .button {
      border-radius: 999px;
      padding: 6px 10px;
      border: none;
      font-size: 12px;
      cursor: pointer;
      display: inline-flex;
      align-items: center;
      gap: 4px;
    }
    .button.primary {
      background: #2563eb;
      color: white;
    }
    .button.secondary {
      background: #e5e7eb;
      color: #111827;
    }

    textarea,
    input[type="date"] {
      width: 100%;
      padding: 6px 8px;
      border-radius: 6px;
      border: 1px solid #d1d5db;
      font-size: 12px;
    }
    textarea {
      min-height: 60px;
      resize: vertical;
    }

    /* Modal */
    .modal-backdrop {
      position: fixed;
      inset: 0;
      background: rgba(15, 23, 42, 0.5);
      display: none;
      align-items: center;
      justify-content: center;
      z-index: 50;
    }
    .modal {
      background: white;
      border-radius: 12px;
      padding: 16px;
      width: 100%;
      max-width: 480px;
      box-shadow: 0 10px 40px rgba(15, 23, 42, 0.4);
    }
    .modal h3 {
      margin-top: 0;
    }
    .modal-actions {
      display: flex;
      justify-content: flex-end;
      gap: 8px;
      margin-top: 10px;
    }

    @media (max-width: 768px) {
      .app {
        flex-direction: column;
      }
      .sidebar {
        width: 100%;
        min-height: auto;
      }
    }
  </style>
</head>
<body>
  <header>
    <div>
      <h1>AutoCoach – Learner Syllabus</h1>
      <small>Automatic | Client-centred progress tracker</small>
    </div>
    <div class="tagline">Focus: Car Control • Awareness • Forward Planning • Judgement • Anticipation</div>
  </header>

  <div class="app">
    <aside class="sidebar">
      <h2>Pupils</h2>
      <div class="pupil-list" id="pupilList"></div>

      <form id="addPupilForm">
        <input type="text" id="pupilNameInput" placeholder="Add new pupil…" required />
        <button type="submit">Add</button>
      </form>
      <p style="font-size:11px; opacity:0.75; margin-top:8px;">
        Data is saved on this device using your browser (no login needed).
      </p>
    </aside>

    <main class="main">
      <div class="main-header">
        <div>
          <h2 id="currentPupilName">No pupil selected</h2>
          <div id="currentPupilSummary" class="tagline">
            Select or add a pupil to begin tracking their progress.
          </div>
        </div>
        <div>
          <button id="newLessonButton" class="button primary" disabled>
            + New lesson note
          </button>
        </div>
      </div>

      <div class="card">
        <h3>Syllabus (skills before subjects)</h3>
        <small>
          For each topic, use the “I can…” statements to coach, not just instruct.
          Set status based on this pupil’s performance.
        </small>

        <div id="topicsContainer"></div>
      </div>

      <div class="card">
        <h3>Lesson reflections (this pupil)</h3>
        <div id="lessonLog" class="lesson-log">
          <p style="font-size:12px; color:#6b7280;">No lessons logged yet.</p>
        </div>
      </div>
    </main>
  </div>

  <!-- Modal for new lesson -->
  <div class="modal-backdrop" id="lessonModalBackdrop">
    <div class="modal">
      <h3>New lesson reflection</h3>
      <div style="font-size:12px; color:#6b7280; margin-bottom:8px;">
        Capture the pupil's goal, what went well, challenges and next focus.
      </div>
      <label class="small-label">Date</label>
      <input type="date" id="lessonDate" />

      <label class="small-label" style="margin-top:6px;">Primary topic / focus</label>
      <select id="lessonTopic" style="width:100%; padding:6px 8px; border-radius:6px; border:1px solid #d1d5db; font-size:12px;"></select>

      <label class="small-label" style="margin-top:6px;">Pupil's goal (in their words)</label>
      <textarea id="lessonGoal" placeholder="What do you want to get out of today's lesson?"></textarea>

      <label class="small-label" style="margin-top:6px;">What went well?</label>
      <textarea id="lessonWentWell"></textarea>

      <label class="small-label" style="margin-top:6px;">What to improve / next time?</label>
      <textarea id="lessonToImprove"></textarea>

      <div class="modal-actions">
        <button class="button secondary" type="button" id="cancelLessonBtn">Cancel</button>
        <button class="button primary" type="button" id="saveLessonBtn">Save</button>
      </div>
    </div>
  </div>

  <script>
    // ---------- Basic syllabus data (you can extend this with your full document) ----------
    const CORE_SKILLS = ["Car Control", "Awareness", "Forward Planning", "Judgement", "Anticipation"];

    const SYLLABUS = [
      {
        id: "using-mirrors",
        title: "Using mirrors",
        coreSkills: ["Awareness", "Judgement"],
        description: "Effective mirror use before changing speed, position or direction.",
        outcomes: [
          {
            id: "mirrors-1",
            text: "I can use my interior and door mirrors effectively before changing speed or position."
          },
          {
            id: "mirrors-2",
            text: "I can use my mirrors to assess following traffic and react appropriately."
          },
          {
            id: "mirrors-3",
            text: "I can link my mirror use with signalling and changing position."
          }
        ]
      },
      {
        id: "pre-start-prep",
        title: "Pre-start preparation & checks",
        coreSkills: ["Car Control", "Awareness"],
        description: "Cockpit drill, auxiliary controls and basic safety checks.",
        outcomes: [
          {
            id: "prep-1",
            text: "I can complete a full cockpit drill without help."
          },
          {
            id: "prep-2",
            text: "I can adjust my seating, mirrors and steering for good control and visibility."
          },
          {
            id: "prep-3",
            text: "I can explain the basic safety checks before starting the car."
          }
        ]
      },
      {
        id: "moving-off",
        title: "Moving off from the side of the road",
        coreSkills: ["Car Control", "Awareness", "Judgement"],
        description: "Prepare, observe, move – safely joining the normal driving position.",
        outcomes: [
          {
            id: "moveoff-1",
            text: "I can prepare the car correctly, selecting Drive and holding the footbrake."
          },
          {
            id: "moveoff-2",
            text: "I can use effective all-round observations to decide whether it is safe to move off."
          },
          {
            id: "moveoff-3",
            text: "I can signal when it is appropriate and necessary – without confusing others."
          },
          {
            id: "moveoff-4",
            text: "I can move off under control and steer smoothly into the normal driving position."
          }
        ]
      },
      {
        id: "meeting-traffic",
        title: "Meeting traffic",
        coreSkills: ["Awareness", "Forward Planning", "Judgement", "Anticipation"],
        description: "Dealing with parked vehicles and oncoming traffic on narrower roads.",
        outcomes: [
          {
            id: "meet-1",
            text: "I can scan the road ahead and spot meeting situations in good time."
          },
          {
            id: "meet-2",
            text: "I can decide when to hold back to allow oncoming traffic to continue."
          },
          {
            id: "meet-3",
            text: "I can choose safe, legal and convenient places to wait."
          },
          {
            id: "meet-4",
            text: "I can move off again smoothly, checking mirrors and blind spots as needed."
          }
        ]
      }
      // 👉 Add more topics from your syllabus here following the same structure
    ];

    // ---------- Storage & state ----------
    const STORAGE_KEY = "autocoach-data-v1";

    let appState = {
      pupils: [],
      pupilData: {}, // pupilId -> { outcomes: { outcomeId -> status }, lessons: [] }
      currentPupilId: null
    };

    function loadState() {
      const saved = localStorage.getItem(STORAGE_KEY);
      if (saved) {
        try {
          appState = JSON.parse(saved);
        } catch (e) {
          console.warn("Could not parse saved state", e);
        }
      }
    }

    function saveState() {
      localStorage.setItem(STORAGE_KEY, JSON.stringify(appState));
    }

    function createIdFromName(name) {
      return (
        "p_" +
        name
          .toLowerCase()
          .replace(/[^a-z0-9]+/g, "-")
          .replace(/(^-|-$)/g, "") +
        "_" +
        Date.now().toString(36)
      );
    }

    // ---------- UI rendering ----------
    const pupilListEl = document.getElementById("pupilList");
    const topicsContainer = document.getElementById("topicsContainer");
    const currentPupilNameEl = document.getElementById("currentPupilName");
    const currentPupilSummaryEl = document.getElementById("currentPupilSummary");
    const lessonLogEl = document.getElementById("lessonLog");
    const newLessonButton = document.getElementById("newLessonButton");

    function computePupilProgress(pupilId) {
      const pdata = appState.pupilData[pupilId];
      if (!pdata) return { total: 0, independent: 0 };
      let total = 0;
      let independent = 0;
      SYLLABUS.forEach(topic => {
        topic.outcomes.forEach(o => {
          total++;
          const status = pdata.outcomes?.[o.id];
          if (status === "independent") independent++;
        });
      });
      return { total, independent };
    }

    function renderPupilList() {
      pupilListEl.innerHTML = "";
      appState.pupils.forEach(p => {
        const div = document.createElement("div");
        div.className = "pupil-item" + (p.id === appState.currentPupilId ? " active" : "");
        div.dataset.id = p.id;

        const spanName = document.createElement("span");
        spanName.textContent = p.name;

        const progressSpan = document.createElement("span");
        const progress = computePupilProgress(p.id);
        const pct = progress.total ? Math.round((progress.independent / progress.total) * 100) : 0;
        progressSpan.className = "pupil-progress";
        progressSpan.textContent = pct + "%";

        div.appendChild(spanName);
        div.appendChild(progressSpan);

        div.addEventListener("click", () => {
          appState.currentPupilId = p.id;
          saveState();
          updateMainForCurrentPupil();
          renderPupilList();
        });

        pupilListEl.appendChild(div);
      });
    }

    function getCurrentPupil() {
      return appState.pupils.find(p => p.id === appState.currentPupilId) || null;
    }

    function renderTopics() {
      topicsContainer.innerHTML = "";
      if (!getCurrentPupil()) {
        topicsContainer.innerHTML =
          '<p style="font-size:12px; color:#6b7280;">Select a pupil to start using the syllabus.</p>';
        return;
      }

      SYLLABUS.forEach(topic => {
        const card = document.createElement("div");
        card.className = "card";

        const header = document.createElement("div");
        header.className = "topic-header";

        const titleDiv = document.createElement("div");
        const titleSpan = document.createElement("div");
        titleSpan.className = "topic-title";
        titleSpan.textContent = topic.title;

        const descSmall = document.createElement("small");
        descSmall.textContent = topic.description;

        titleDiv.appendChild(titleSpan);
        titleDiv.appendChild(descSmall);

        const rightDiv = document.createElement("div");
        rightDiv.style.textAlign = "right";

        const skillTags = document.createElement("div");
        skillTags.className = "topic-skill-tags";
        topic.coreSkills.forEach(skill => {
          const s = document.createElement("span");
          s.textContent = skill;
          skillTags.appendChild(s);
        });

        const toggleSpan = document.createElement("div");
        toggleSpan.className = "topic-toggle";
        toggleSpan.textContent = "+";

        rightDiv.appendChild(skillTags);
        rightDiv.appendChild(toggleSpan);

        header.appendChild(titleDiv);
        header.appendChild(rightDiv);

        const body = document.createElement("div");
        body.className = "topic-body";

        const outcomesTitle = document.createElement("h4");
        outcomesTitle.textContent = "I can… statements";
        body.appendChild(outcomesTitle);

        const pdata = appState.pupilData[appState.currentPupilId] || { outcomes: {}, lessons: [] };

        topic.outcomes.forEach(outcome => {
          const row = document.createElement("div");
          row.className = "outcome-row";

          const textDiv = document.createElement("div");
          textDiv.className = "outcome-text";
          textDiv.textContent = outcome.text;

          const controlsDiv = document.createElement("div");
          controlsDiv.className = "outcome-controls";

          const select = document.createElement("select");
          select.className = "status-select";
          select.dataset.outcomeId = outcome.id;

          ["not-started", "in-progress", "independent"].forEach(value => {
            const opt = document.createElement("option");
            opt.value = value;
            if (value === "not-started") opt.textContent = "Not started";
            if (value === "in-progress") opt.textContent = "Practising";
            if (value === "independent") opt.textContent = "Independent";
            select.appendChild(opt);
          });

          const currentStatus = pdata.outcomes?.[outcome.id] || "not-started";
          select.value = currentStatus;

          const badge = document.createElement("span");
          badge.className = "status-badge";
          updateStatusBadge(badge, currentStatus);

          select.addEventListener("change", () => {
            const newStatus = select.value;
            ensurePupilData(appState.currentPupilId);
            appState.pupilData[appState.currentPupilId].outcomes[outcome.id] = newStatus;
            saveState();
            updateStatusBadge(badge, newStatus);
            renderPupilList();
          });

          controlsDiv.appendChild(select);
          controlsDiv.appendChild(badge);

          row.appendChild(textDiv);
          row.appendChild(controlsDiv);
          body.appendChild(row);
        });

        header.addEventListener("click", () => {
          const isOpen = body.classList.contains("open");
          document.querySelectorAll(".topic-body").forEach(el => {
            el.classList.remove("open");
          });
          document.querySelectorAll(".topic-toggle").forEach(el => {
            el.textContent = "+";
          });
          if (!isOpen) {
            body.classList.add("open");
            toggleSpan.textContent = "−";
          }
        });

        card.appendChild(header);
        card.appendChild(body);
        topicsContainer.appendChild(card);
      });
    }

    function updateStatusBadge(badge, status) {
      badge.className = "status-badge";
      if (status === "in-progress") {
        badge.classList.add("in-progress");
        badge.textContent = "Practising";
      } else if (status === "independent") {
        badge.classList.add("independent");
        badge.textContent = "Independent";
      } else {
        badge.textContent = "Not started";
      }
    }

    function ensurePupilData(pupilId) {
      if (!appState.pupilData[pupilId]) {
        appState.pupilData[pupilId] = { outcomes: {}, lessons: [] };
      }
    }

    function renderLessonLog() {
      const pupil = getCurrentPupil();
      if (!pupil) {
        lessonLogEl.innerHTML =
          '<p style="font-size:12px; color:#6b7280;">Select a pupil to view lesson notes.</p>';
        return;
      }
      ensurePupilData(pupil.id);
      const lessons = appState.pupilData[pupil.id].lessons || [];
      if (lessons.length === 0) {
        lessonLogEl.innerHTML =
          '<p style="font-size:12px; color:#6b7280;">No lessons logged yet for this pupil.</p>';
        return;
      }
      lessonLogEl.innerHTML = "";
      lessons
        .slice()
        .reverse()
        .forEach(lesson => {
          const div = document.createElement("div");
          div.className = "lesson-entry";

          const title = document.createElement("strong");
          const topic = SYLLABUS.find(t => t.id === lesson.topicId);
          title.textContent = (lesson.date || "No date") + " – " + (topic ? topic.title : "Lesson");

          const meta = document.createElement("div");
          meta.className = "lesson-meta";
          meta.textContent = "Goal: " + (lesson.goal || "–");

          const pWell = document.createElement("p");
          pWell.innerHTML = "<strong>What went well:</strong> " + (lesson.wentWell || "–");

          const pImprove = document.createElement("p");
          pImprove.innerHTML = "<strong>To improve / next time:</strong> " + (lesson.toImprove || "–");

          div.appendChild(title);
          div.appendChild(meta);
          div.appendChild(pWell);
          div.appendChild(pImprove);

          lessonLogEl.appendChild(div);
        });
    }

    function updateMainForCurrentPupil() {
      const pupil = getCurrentPupil();
      if (!pupil) {
        currentPupilNameEl.textContent = "No pupil selected";
        currentPupilSummaryEl.textContent = "Select or add a pupil to begin.";
        newLessonButton.disabled = true;
        renderTopics();
        renderLessonLog();
        return;
      }

      currentPupilNameEl.textContent = pupil.name;
      const progress = computePupilProgress(pupil.id);
      const pct = progress.total ? Math.round((progress.independent / progress.total) * 100) : 0;
      currentPupilSummaryEl.textContent =
        "Independent on " + progress.independent + " of " + progress.total + " outcomes (" + pct + "%).";

      newLessonButton.disabled = false;
      renderTopics();
      renderLessonLog();
    }

    // ---------- Lesson modal ----------
    const modalBackdrop = document.getElementById("lessonModalBackdrop");
    const lessonDateInput = document.getElementById("lessonDate");
    const lessonTopicSelect = document.getElementById("lessonTopic");
    const lessonGoalInput = document.getElementById("lessonGoal");
    const lessonWentWellInput = document.getElementById("lessonWentWell");
    const lessonToImproveInput = document.getElementById("lessonToImprove");
    const cancelLessonBtn = document.getElementById("cancelLessonBtn");
    const saveLessonBtn = document.getElementById("saveLessonBtn");

    function populateLessonTopics() {
      lessonTopicSelect.innerHTML = "";
      SYLLABUS.forEach(topic => {
        const opt = document.createElement("option");
        opt.value = topic.id;
        opt.textContent = topic.title;
        lessonTopicSelect.appendChild(opt);
      });
    }

    function openLessonModal() {
      const today = new Date().toISOString().slice(0, 10);
      lessonDateInput.value = today;
      lessonGoalInput.value = "";
      lessonWentWellInput.value = "";
      lessonToImproveInput.value = "";
      populateLessonTopics();
      modalBackdrop.style.display = "flex";
    }

    function closeLessonModal() {
      modalBackdrop.style.display = "none";
    }

    newLessonButton.addEventListener("click", () => {
      if (!getCurrentPupil()) return;
      openLessonModal();
    });

    cancelLessonBtn.addEventListener("click", closeLessonModal);

    saveLessonBtn.addEventListener("click", () => {
      const pupil = getCurrentPupil();
      if (!pupil) return;
      ensurePupilData(pupil.id);
      const lessons = appState.pupilData[pupil.id].lessons;

      const lesson = {
        date: lessonDateInput.value,
        topicId: lessonTopicSelect.value,
        goal: lessonGoalInput.value.trim(),
        wentWell: lessonWentWellInput.value.trim(),
        toImprove: lessonToImproveInput.value.trim()
      };

      lessons.push(lesson);
      saveState();
      closeLessonModal();
      renderLessonLog();
    });

    // ---------- Add pupil form ----------
    const addPupilForm = document.getElementById("addPupilForm");
    const pupilNameInput = document.getElementById("pupilNameInput");

    addPupilForm.addEventListener("submit", e => {
      e.preventDefault();
      const name = pupilNameInput.value.trim();
      if (!name) return;
      const id = createIdFromName(name);

      appState.pupils.push({ id, name });
      appState.currentPupilId = id;
      ensurePupilData(id);
      saveState();
      pupilNameInput.value = "";
      renderPupilList();
      updateMainForCurrentPupil();
    });

    // ---------- Init ----------
    loadState();
    renderPupilList();
    updateMainForCurrentPupil();
  </script>
</body>
</html>

