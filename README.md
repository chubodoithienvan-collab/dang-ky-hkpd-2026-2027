<!DOCTYPE html>
<html lang="vi">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Cổng Đăng Ký Thi Đấu HKPĐ & Hội Thao QP-AN 2026 - 2027 | THPT Phạm Ngũ Lão</title>
  <style>
    :root {
      --primary: #1b365d;
      --primary-light: #2c5282;
      --accent: #d97706;
      --bg: #f1f5f9;
      --card: #ffffff;
      --text: #1e293b;
      --muted: #64748b;
      --border: #cbd5e1;
      --success: #15803d;
      --success-bg: #dcfce7;
      --danger: #b91c1c;
      --danger-bg: #fee2e2;
      --warn-bg: #fef3c7;
    }
    * { box-sizing: border-box; }
    body {
      margin: 0;
      font-family: 'Segoe UI', Roboto, Helvetica, Arial, sans-serif;
      background: var(--bg);
      color: var(--text);
      line-height: 1.5;
    }
    .header {
      background: linear-gradient(135deg, var(--primary) 0%, var(--primary-light) 100%);
      color: #fff;
      padding: 22px 16px;
      text-align: center;
      box-shadow: 0 2px 10px rgba(0,0,0,0.12);
    }
    .header .org {
      font-size: 13px;
      letter-spacing: 0.6px;
      text-transform: uppercase;
      opacity: 0.9;
      margin-bottom: 4px;
    }
    .header h1 {
      margin: 4px 0;
      font-size: 20px;
      font-weight: 700;
      text-transform: uppercase;
    }
    .header .sub {
      font-size: 14px;
      opacity: 0.95;
    }
    .deadline-badge {
      display: inline-block;
      margin-top: 10px;
      background: rgba(255,255,255,0.16);
      border: 1px solid rgba(255,255,255,0.35);
      padding: 5px 14px;
      border-radius: 999px;
      font-size: 13px;
      font-weight: 600;
    }
    .container {
      max-width: 900px;
      margin: 20px auto 48px;
      padding: 0 14px;
    }
    .card {
      background: var(--card);
      border-radius: 12px;
      padding: 20px;
      margin-bottom: 18px;
      box-shadow: 0 1px 4px rgba(15, 23, 42, 0.08);
      border: 1px solid #e2e8f0;
    }
    .card-title {
      font-size: 16px;
      font-weight: 700;
      color: var(--primary);
      margin: 0 0 14px;
      padding-bottom: 8px;
      border-bottom: 2px solid #e2e8f0;
      display: flex;
      align-items: center;
      justify-content: space-between;
      flex-wrap: wrap;
      gap: 8px;
    }
    .badge-khoi {
      font-size: 12px;
      background: #e0e7ff;
      color: #1e40af;
      padding: 3px 10px;
      border-radius: 999px;
      font-weight: 600;
    }
    .grid-2 {
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 14px;
    }
    .grid-3 {
      display: grid;
      grid-template-columns: 1fr 1fr 1fr;
      gap: 12px;
    }
    @media (max-width: 680px) {
      .grid-2, .grid-3 { grid-template-columns: 1fr; }
    }
    label {
      display: block;
      font-size: 13px;
      font-weight: 600;
      margin-bottom: 5px;
      color: #334155;
    }
    input[type="text"], select {
      width: 100%;
      padding: 9px 11px;
      border: 1px solid var(--border);
      border-radius: 8px;
      font-size: 14px;
      background: #fff;
      transition: border-color 0.2s, box-shadow 0.2s;
    }
    input[type="text"]:focus, select:focus {
      outline: none;
      border-color: var(--primary-light);
      box-shadow: 0 0 0 3px rgba(44, 82, 130, 0.15);
    }
    .event-box {
      border: 1px solid #e2e8f0;
      border-radius: 10px;
      padding: 14px;
      margin-bottom: 12px;
      background: #f8fafc;
    }
    .event-box h4 {
      margin: 0 0 10px;
      font-size: 14px;
      color: var(--primary);
    }
    .note-box {
      background: var(--warn-bg);
      border-left: 4px solid var(--accent);
      padding: 10px 14px;
      border-radius: 6px;
      font-size: 13px;
      margin-bottom: 14px;
      color: #78350f;
    }
    table {
      width: 100%;
      border-collapse: collapse;
      font-size: 14px;
    }
    th, td {
      border: 1px solid var(--border);
      padding: 8px 10px;
      text-align: left;
    }
    th {
      background: #e2e8f0;
      color: var(--primary);
      font-weight: 700;
      text-align: center;
    }
    td.center { text-align: center; }
    .alert {
      padding: 12px 14px;
      border-radius: 8px;
      font-size: 14px;
      margin-bottom: 14px;
      display: none;
    }
    .alert.error {
      background: var(--danger-bg);
      color: var(--danger);
      border: 1px solid #fca5a5;
      display: block;
    }
    .alert.success {
      background: var(--success-bg);
      color: var(--success);
      border: 1px solid #86efac;
      display: block;
    }
    .btn-row {
      display: flex;
      gap: 12px;
      flex-wrap: wrap;
      justify-content: flex-end;
      margin-top: 16px;
    }
    button {
      border: none;
      border-radius: 8px;
      padding: 11px 20px;
      font-size: 14px;
      font-weight: 700;
      cursor: pointer;
      transition: transform 0.08s, opacity 0.2s;
    }
    button:active { transform: scale(0.98); }
    .btn-primary {
      background: var(--primary);
      color: #fff;
    }
    .btn-primary:hover { background: var(--primary-light); }
    .btn-secondary {
      background: #e2e8f0;
      color: #1e293b;
    }
    .btn-secondary:hover { background: #cbd5e1; }
    .btn-print {
      background: #0f766e;
      color: #fff;
    }
    .btn-print:hover { background: #115e59; }
    button:disabled { opacity: 0.6; cursor: not-allowed; }
    .hidden { display: none; }
    .footer {
      text-align: center;
      font-size: 12px;
      color: var(--muted);
      margin-top: 24px;
    }
    @media print {
      body { background: #fff; }
      .header { background: #fff; color: #000; border-bottom: 2px solid #000; box-shadow: none; padding: 10px 0; }
      .deadline-badge, .btn-row, .note-box, .footer, #alertBox { display: none !important; }
      .card { box-shadow: none; border: none; padding: 6px 0; margin-bottom: 10px; }
      input, select { border: none; border-bottom: 1px dotted #000; border-radius: 0; padding: 2px 4px; }
    }
  </style>
</head>
<body>
  <div class="header">
    <div class="org">Đoàn Phường Bạch Đằng – BCH Đoàn Trường THPT Phạm Ngũ Lão</div>
    <h1>Đăng Ký Hội Khỏe Phù Đổng & Hội Thao QP-AN</h1>
    <div class="sub">Năm học 2026 – 2027 (Dành cho 39 Chi đoàn / Lớp)</div>
    <div class="deadline-badge">⏰ Hạn cuối nộp: Hết tiết 1 sáng Thứ Hai, ngày 07/12/2026</div>
  </div>

  <div class="container">
    <div id="alertBox" class="alert"></div>

    <!-- BƯỚC 1: THÔNG TIN CHUNG CỦA LỚP -->
    <div class="card">
      <div class="card-title">
        <span>I. THÔNG TIN CHI ĐOÀN / LỚP ĐĂNG KÝ</span>
        <span id="khoiBadge" class="badge-khoi">Chưa chọn lớp</span>
      </div>
      <div class="grid-3">
        <div>
          <label for="lopSelect">Chọn Lớp *</label>
          <select id="lopSelect" onchange="onClassChange()">
            <option value="">-- Chọn lớp (39 lớp) --</option>
          </select>
        </div>
        <div>
          <label for="gvcnInput">Họ tên Giáo viên chủ nhiệm *</label>
          <input type="text" id="gvcnInput" placeholder="VD: Nguyễn Thị Lan" />
        </div>
        <div>
          <label for="biThuInput">Họ tên Bí thư Chi đoàn / Người nộp *</label>
          <input type="text" id="biThuInput" placeholder="VD: Trần Minh Quân" />
        </div>
      </div>
    </div>

    <!-- BƯỚC 2: HỘI KHỎE PHÙ ĐỔNG -->
    <div class="card">
      <div class="card-title"><span>II. NỘI DUNG HỘI KHỎE PHÙ ĐỔNG</span></div>
      <div class="note-box">
        <strong>Quy định:</strong> Môn <b>Điền kinh</b> mỗi học sinh đăng ký tối đa <b>02 nội dung</b>. Môn <b>Cầu lông</b> và <b>Cờ vua</b> thi đấu vòng loại theo khối, chọn đại diện xuất sắc vào Chung kết toàn trường.
      </div>

      <div class="event-box">
        <h4>1. Môn Điền kinh (Sân Tiểu đoàn 158)</h4>
        <div class="grid-2">
          <div>
            <label>Chạy 100m (Nam)</label>
            <input type="text" id="dk_100_nam" placeholder="Họ và tên VĐV Nam..." />
          </div>
          <div>
            <label>Chạy 1500m (Nam)</label>
            <input type="text" id="dk_1500_nam" placeholder="Họ và tên VĐV Nam..." />
          </div>
          <div>
            <label>Chạy 100m (Nữ)</label>
            <input type="text" id="dk_100_nu" placeholder="Họ và tên VĐV Nữ..." />
          </div>
          <div>
            <label>Chạy 800m (Nữ)</label>
            <input type="text" id="dk_800_nu" placeholder="Họ và tên VĐV Nữ..." />
          </div>
        </div>
      </div>

      <div class="event-box">
        <h4>2. Môn Cầu lông (Nhà Đa năng)</h4>
        <div class="grid-2">
          <div>
            <label>Đôi nam – VĐV 1</label>
            <input type="text" id="cl_nam_1" placeholder="Họ tên VĐV 1..." />
          </div>
          <div>
            <label>Đôi nam – VĐV 2</label>
            <input type="text" id="cl_nam_2" placeholder="Họ tên VĐV 2..." />
          </div>
          <div>
            <label>Đôi nữ – VĐV 1</label>
            <input type="text" id="cl_nu_1" placeholder="Họ tên VĐV 1..." />
          </div>
          <div>
            <label>Đôi nữ – VĐV 2</label>
            <input type="text" id="cl_nu_2" placeholder="Họ tên VĐV 2..." />
          </div>
        </div>
      </div>

      <div class="event-box" style="margin-bottom:0;">
        <h4>3. Môn Cờ vua (Phòng 16: Nam | Phòng 17: Nữ)</h4>
        <div class="grid-2">
          <div>
            <label>Cá nhân Nam</label>
            <input type="text" id="cv_nam" placeholder="Họ và tên VĐV Nam..." />
          </div>
          <div>
            <label>Cá nhân Nữ</label>
            <input type="text" id="cv_nu" placeholder="Họ và tên VĐV Nữ..." />
          </div>
        </div>
      </div>
    </div>

    <!-- BƯỚC 3: HỘI THAO QUỐC PHÒNG - AN NINH (TỰ ĐỘNG ĐỔI THEO KHỐI) -->
    <div class="card">
      <div class="card-title">
        <span>III. NỘI DUNG HỘI THAO QUỐC PHÒNG – AN NINH</span>
        <span id="qpanSubtitle" class="badge-khoi">Vui lòng chọn lớp ở mục I</span>
      </div>

      <div id="qpanPlaceholder" style="color: var(--muted); font-size: 14px;">
        Hãy chọn <b>Lớp</b> ở mục I để hệ thống hiển thị đúng biểu mẫu Hội thao QP-AN của Khối 10, Khối 11 hoặc Khối 12.
      </div>

      <!-- KHỐI 10: ĐIỀU LỆNH ĐỘI NGŨ (10 HS) -->
      <div id="qpanK10" class="hidden">
        <div class="note-box">
          <strong>Khối 10 – Điều lệnh đội ngũ từng người không súng và đội ngũ tiểu đội:</strong> Gồm <b>10 học sinh</b> (01 Tiểu đội trưởng, 08 Chiến sĩ chính thức và 01 Chiến sĩ dự bị).
        </div>
        <table>
          <thead>
            <tr>
              <th style="width:55px;">TT</th>
              <th>Họ và tên học sinh</th>
              <th style="width:120px;">Giới tính</th>
              <th style="width:200px;">Vị trí / Nhiệm vụ</th>
            </tr>
          </thead>
          <tbody id="k10Body"></tbody>
        </table>
      </div>

      <!-- KHỐI 11 & KHỐI 12: 05 HS (ÍT NHẤT 01 NỮ) -->
      <div id="qpanK11_12" class="hidden">
        <div id="qpanRuleText" class="note-box"></div>
        <table>
          <thead>
            <tr>
              <th style="width:55px;">TT</th>
              <th style="width:130px;">Giới tính *</th>
              <th>Họ và tên học sinh *</th>
              <th style="width:190px;">Ghi chú</th>
            </tr>
          </thead>
          <tbody id="k11_12Body"></tbody>
        </table>
      </div>
    </div>

    <div class="btn-row">
      <button type="button" class="btn-secondary" onclick="resetForm()">Làm mới</button>
      <button type="button" class="btn-print" onclick="window.print()">🖨️ In phiếu nộp Đoàn trường</button>
      <button type="button" id="submitBtn" class="btn-primary" onclick="submitRegistration()">📤 Gửi đăng ký trực tuyến</button>
    </div>

    <div class="footer">
      BCH Đoàn Trường THPT Phạm Ngũ Lão – Hải Phòng | Hệ thống đăng ký tự động HKPĐ & Hội thao QP-AN 2026 – 2027
    </div>
  </div>

  <script>
    // =========================================================================
    // CẤU HÌNH ĐƯỜNG DẪN WEB APP GOOGLE APPS SCRIPT (DÁN URL TRIỂN KHAI VÀO ĐÂY)
    // =========================================================================
    const APPS_SCRIPT_URL = "https://script.google.com/macros/s/AKfycbxpwuUJowYPVgFE6rr4TofpZtpmEPkw8HQWPHfj46F8DuSGmiLcOJBWQqu9K6499sju/exec";

    // Khởi tạo danh sách 39 lớp: 10C1..10C14, 11B1..11B13, 12A1..12A12
    const lopSelect = document.getElementById("lopSelect");
    const groups = [
      { label: "Khối 10 (10C1 – 10C14)", prefix: "10C", count: 14 },
      { label: "Khối 11 (11B1 – 11B13)", prefix: "11B", count: 13 },
      { label: "Khối 12 (12A1 – 12A12)", prefix: "12A", count: 12 }
    ];
    groups.forEach(g => {
      const optGroup = document.createElement("optgroup");
      optGroup.label = g.label;
      for (let i = 1; i <= g.count; i++) {
        const opt = document.createElement("option");
        opt.value = `${g.prefix}${i}`;
        opt.textContent = `Lớp ${g.prefix}${i}`;
        optGroup.appendChild(opt);
      }
      lopSelect.appendChild(optGroup);
    });

    // Render sẵn 10 dòng cho Khối 10
    const k10Roles = [
      "Tiểu đội trưởng", "Chiến sĩ", "Chiến sĩ", "Chiến sĩ", "Chiến sĩ",
      "Chiến sĩ", "Chiến sĩ", "Chiến sĩ", "Chiến sĩ", "Chiến sĩ (Dự bị)"
    ];
    const k10Body = document.getElementById("k10Body");
    k10Roles.forEach((role, idx) => {
      const tr = document.createElement("tr");
      tr.innerHTML = `
        <td class="center">${idx + 1}</td>
        <td><input type="text" id="k10_name_${idx}" placeholder="Họ và tên..." /></td>
        <td>
          <select id="k10_gender_${idx}">
            <option value="Nam">Nam</option>
            <option value="Nữ">Nữ</option>
          </select>
        </td>
        <td class="center"><b>${role}</b></td>
      `;
      k10Body.appendChild(tr);
    });

    // Render sẵn 5 dòng cho Khối 11 & 12
    const k11_12Body = document.getElementById("k11_12Body");
    for (let i = 0; i < 5; i++) {
      const tr = document.createElement("tr");
      tr.innerHTML = `
        <td class="center">${i + 1}</td>
        <td>
          <select id="k112_gender_${i}">
            <option value="">-- Chọn --</option>
            <option value="Nam">Nam</option>
            <option value="Nữ">Nữ</option>
          </select>
        </td>
        <td><input type="text" id="k112_name_${i}" placeholder="Họ và tên học sinh ${i + 1}..." /></td>
        <td><input type="text" id="k112_note_${i}" placeholder="${i === 4 ? 'Ít nhất 01 Nữ...' : ''}" /></td>
      `;
      k11_12Body.appendChild(tr);
    }

    function getKhoi(lop) {
      if (!lop) return "";
      if (lop.startsWith("10")) return "Khối 10";
      if (lop.startsWith("11")) return "Khối 11";
      if (lop.startsWith("12")) return "Khối 12";
      return "";
    }

    function onClassChange() {
      const lop = lopSelect.value;
      const khoi = getKhoi(lop);
      const badge = document.getElementById("khoiBadge");
      const sub = document.getElementById("qpanSubtitle");
      const placeholder = document.getElementById("qpanPlaceholder");
      const box10 = document.getElementById("qpanK10");
      const box112 = document.getElementById("qpanK11_12");
      const ruleText = document.getElementById("qpanRuleText");

      hideAlert();
      if (!lop) {
        badge.textContent = "Chưa chọn lớp";
        sub.textContent = "Vui lòng chọn lớp ở mục I";
        placeholder.classList.remove("hidden");
        box10.classList.add("hidden");
        box112.classList.add("hidden");
        return;
      }

      badge.textContent = `${lop} • ${khoi}`;
      placeholder.classList.add("hidden");

      if (khoi === "Khối 10") {
        sub.textContent = "Khối 10: Điều lệnh đội ngũ (10 HS)";
        box10.classList.remove("hidden");
        box112.classList.add("hidden");
      } else if (khoi === "Khối 11") {
        sub.textContent = "Khối 11: Tháo lắp súng AK (05 HS)";
        box10.classList.add("hidden");
        box112.classList.remove("hidden");
        ruleText.innerHTML = "<strong>Khối 11 – Tháo lắp thông thường súng tiểu liên AK ban ngày:</strong> Mỗi lớp cử <b>05 học sinh</b>, trong đó có <b>ít nhất 01 học sinh Nữ</b> tham gia.";
      } else {
        sub.textContent = "Khối 12: Chạy vũ trang (05 HS)";
        box10.classList.add("hidden");
        box112.classList.remove("hidden");
        ruleText.innerHTML = "<strong>Khối 12 – Chạy vũ trang:</strong> Mỗi lớp cử <b>05 học sinh</b>, trong đó có <b>ít nhất 01 học sinh Nữ</b> tham gia.";
      }
    }

    function showAlert(msg, type) {
      const box = document.getElementById("alertBox");
      box.className = `alert ${type}`;
      box.innerHTML = msg;
      window.scrollTo({ top: 0, behavior: "smooth" });
    }

    function hideAlert() {
      const box = document.getElementById("alertBox");
      box.className = "alert";
      box.innerHTML = "";
    }

    function normalizeName(s) {
      return s.trim().replace(/\s+/g, " ");
    }

    function validateAndBuildPayload() {
      const lop = lopSelect.value;
      const khoi = getKhoi(lop);
      const gvcn = normalizeName(document.getElementById("gvcnInput").value);
      const biThu = normalizeName(document.getElementById("biThuInput").value);

      if (!lop) return { error: "Vui lòng chọn <b>Lớp</b> trước khi gửi đăng ký." };
      if (!gvcn || !biThu) return { error: "Vui lòng nhập đầy đủ họ tên <b>Giáo viên chủ nhiệm</b> và <b>Bí thư Chi đoàn</b>." };

      const entries = [];
      const errors = [];

      // 1. Kiểm tra Điền kinh (tối đa 2 nội dung / 1 HS)
      const dkFields = [
        { id: "dk_100_nam", label: "Điền kinh - 100m Nam", gender: "Nam" },
        { id: "dk_1500_nam", label: "Điền kinh - 1500m Nam", gender: "Nam" },
        { id: "dk_100_nu", label: "Điền kinh - 100m Nữ", gender: "Nữ" },
        { id: "dk_800_nu", label: "Điền kinh - 800m Nữ", gender: "Nữ" }
      ];
      const dkCount = {};
      dkFields.forEach(f => {
        const val = normalizeName(document.getElementById(f.id).value);
        if (val) {
          const key = val.toLowerCase();
          dkCount[key] = (dkCount[key] || 0) + 1;
          if (dkCount[key] > 2) {
            errors.push(`Học sinh <b>${val}</b> đăng ký quá 02 nội dung Điền kinh.`);
          }
          entries.push({
            lop, khoi, phanMon: "Hội khỏe Phù Đổng",
            noiDung: f.label, hoTen: val, gioiTinh: f.gender, ghiChu: "VĐV chính thức"
          });
        }
      });

      // 2. Cầu lông
      const clPairs = [
        { ids: ["cl_nam_1", "cl_nam_2"], label: "Cầu lông - Đôi nam", gender: "Nam" },
        { ids: ["cl_nu_1", "cl_nu_2"], label: "Cầu lông - Đôi nữ", gender: "Nữ" }
      ];
      clPairs.forEach(p => {
        const n1 = normalizeName(document.getElementById(p.ids[0]).value);
        const n2 = normalizeName(document.getElementById(p.ids[1]).value);
        if ((n1 && !n2) || (!n1 && n2)) {
          errors.push(`Nội dung <b>${p.label}</b> phải nhập đủ cả 02 VĐV trong một đôi.`);
        } else if (n1 && n2) {
          if (n1.toLowerCase() === n2.toLowerCase()) {
            errors.push(`Nội dung <b>${p.label}</b> bị trùng tên hai VĐV.`);
          }
          entries.push({ lop, khoi, phanMon: "Hội khỏe Phù Đổng", noiDung: p.label, hoTen: n1, gioiTinh: p.gender, ghiChu: "VĐV 1" });
          entries.push({ lop, khoi, phanMon: "Hội khỏe Phù Đổng", noiDung: p.label, hoTen: n2, gioiTinh: p.gender, ghiChu: "VĐV 2" });
        }
      });

      // 3. Cờ vua
      const cvNam = normalizeName(document.getElementById("cv_nam").value);
      const cvNu = normalizeName(document.getElementById("cv_nu").value);
      if (cvNam) entries.push({ lop, khoi, phanMon: "Hội khỏe Phù Đổng", noiDung: "Cờ vua - Cá nhân nam", hoTen: cvNam, gioiTinh: "Nam", ghiChu: "" });
      if (cvNu) entries.push({ lop, khoi, phanMon: "Hội khỏe Phù Đổng", noiDung: "Cờ vua - Cá nhân nữ", hoTen: cvNu, gioiTinh: "Nữ", ghiChu: "" });

      // 4. Hội thao QP-AN theo khối
      if (khoi === "Khối 10") {
        let filled = 0;
        for (let i = 0; i < 10; i++) {
          const name = normalizeName(document.getElementById(`k10_name_${i}`).value);
          const gender = document.getElementById(`k10_gender_${i}`).value;
          if (name) {
            filled++;
            entries.push({
              lop, khoi, phanMon: "Hội thao QP-AN",
              noiDung: "Điều lệnh đội ngũ (K10)",
              hoTen: name, gioiTinh: gender, ghiChu: k10Roles[i]
            });
          }
        }
        if (filled > 0 && filled < 10) {
          errors.push(`Khối 10 nội dung <b>Điều lệnh đội ngũ</b> cần nhập đủ 10 học sinh (hiện mới nhập ${filled}/10).`);
        }
      } else {
        const eventName = khoi === "Khối 11" ? "Tháo lắp súng AK (K11)" : "Chạy vũ trang (K12)";
        let filled = 0;
        let femaleCount = 0;
        for (let i = 0; i < 5; i++) {
          const name = normalizeName(document.getElementById(`k112_name_${i}`).value);
          const gender = document.getElementById(`k112_gender_${i}`).value;
          const note = normalizeName(document.getElementById(`k112_note_${i}`).value);
          if (name || gender) {
            if (!name || !gender) {
              errors.push(`Hội thao QP-AN dòng ${i + 1}: Vui lòng nhập đủ cả <b>Giới tính</b> và <b>Họ và tên</b>.`);
            } else {
              filled++;
              if (gender === "Nữ") femaleCount++;
              entries.push({
                lop, khoi, phanMon: "Hội thao QP-AN",
                noiDung: eventName, hoTen: name, gioiTinh: gender, ghiChu: note
              });
            }
          }
        }
        if (filled > 0) {
          if (filled !== 5) {
            errors.push(`${khoi} nội dung <b>${eventName}</b> yêu cầu đúng <b>05 học sinh</b> (hiện có ${filled}/5).`);
          }
          if (femaleCount < 1) {
            errors.push(`${khoi} nội dung <b>${eventName}</b> bắt buộc có <b>ít nhất 01 học sinh Nữ</b> tham gia.`);
          }
        }
      }

      if (entries.length === 0) {
        errors.push("Lớp chưa nhập thông tin vận động viên nào để gửi.");
      }

      if (errors.length > 0) {
        return { error: "<strong>Vui lòng kiểm tra lại các lỗi sau:</strong><ul style='margin:6px 0 0 18px;'><li>" + errors.join("</li><li>") + "</li></ul>" };
      }

      return {
        payload: {
          lop,
          khoi,
          gvcn,
          biThu,
          submittedAt: new Date().toLocaleString("vi-VN"),
          entries
        }
      };
    }

    async function submitRegistration() {
      hideAlert();
      const result = validateAndBuildPayload();
      if (result.error) {
        showAlert(result.error, "error");
        return;
      }

      if (!APPS_SCRIPT_URL || APPS_SCRIPT_URL.includes("DAN_URL_WEB_APP")) {
        showAlert(
          "✅ <b>Kiểm tra dữ liệu hợp lệ (100% đúng điều lệ)!</b><br/>" +
          "Hệ thống đã sẵn sàng gửi <b>" + result.payload.entries.length + " lượt VĐV</b> của <b>Lớp " + result.payload.lop + "</b>. " +
          "Anh chỉ cần dán URL Web App Google Apps Script vào biến <code>APPS_SCRIPT_URL</code> trong file <code>index.html</code> là dữ liệu sẽ tự động ghi thẳng vào Google Sheets.",
          "success"
        );
        return;
      }

      const btn = document.getElementById("submitBtn");
      btn.disabled = true;
      btn.textContent = "⏳ Đang gửi dữ liệu...";

      try {
        await fetch(APPS_SCRIPT_URL, {
          method: "POST",
          mode: "no-cors",
          headers: { "Content-Type": "text/plain;charset=utf-8" },
          body: JSON.stringify(result.payload)
        });
        showAlert(
          `🎉 <b>Đăng ký thành công cho Lớp ${result.payload.lop}!</b><br/>` +
          `Đã ghi nhận <b>${result.payload.entries.length} lượt đăng ký</b> lên hệ thống Đoàn trường. Anh/chị có thể bấm nút <b>"In phiếu nộp Đoàn trường"</b> để ký xác nhận nộp bản cứng.`,
          "success"
        );
      } catch (err) {
        showAlert("❌ Có lỗi kết nối mạng khi gửi dữ liệu. Vui lòng thử lại sau ít giây.", "error");
      } finally {
        btn.disabled = false;
        btn.textContent = "📤 Gửi đăng ký trực tuyến";
      }
    }

    function resetForm() {
      if (!confirm("Bạn có chắc muốn xóa toàn bộ thông tin đang nhập trên biểu mẫu?")) return;
      document.querySelectorAll("input[type='text']").forEach(el => el.value = "");
      document.querySelectorAll("select").forEach(el => {
        if (el.id !== "lopSelect") el.selectedIndex = 0;
      });
      hideAlert();
    }
  </script>
</body>
</html>
