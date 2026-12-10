[우리동네 취미 대여소.html](https://github.com/user-attachments/files/36151032/default.html)
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8">
  <title>우리동네 취미 대여소 - 금지 품목 및 면책 고지</title>
  <style>
    body {
      font-family: 'Malgun Gothic', sans-serif;
      background-color: #f4f6f8;
      margin: 0;
      padding: 20px;
    }
    .header {
      background-color: #2563eb;
      color: white;
      padding: 24px;
      border-radius: 12px;
      text-align: center;
      margin-bottom: 20px;
    }
    .container {
      max-width: 800px;
      margin: 0 auto;
    }
    .filter-bar {
      display: flex;
      flex-wrap: wrap;
      gap: 8px;
      margin-bottom: 20px;
    }
    .filter-btn {
      background-color: white;
      color: #374151;
      border: 1px solid #d1d5db;
      padding: 9px 16px;
      border-radius: 999px;
      font-size: 14px;
      font-weight: bold;
      cursor: pointer;
    }
    .filter-btn:hover {
      background-color: #eff6ff;
      border-color: #93c5fd;
    }
    .filter-btn.active {
      background-color: #2563eb;
      color: white;
      border-color: #2563eb;
    }
    .item-card {
      background-color: white;
      padding: 20px;
      border-radius: 12px;
      box-shadow: 0 2px 6px rgba(0,0,0,0.08);
      margin-bottom: 16px;
    }
    .badge {
      display: inline-block;
      background-color: #dbeafe;
      color: #1d4ed8;
      font-size: 12px;
      font-weight: bold;
      padding: 4px 8px;
      border-radius: 6px;
      margin-bottom: 8px;
    }
    .price {
      font-size: 18px;
      font-weight: bold;
      color: #111827;
      margin: 8px 0;
    }
    .deposit {
      font-size: 13px;
      color: #6b7280;
      font-weight: normal;
    }
    .safety-box {
      background-color: #fffbeb;
      border: 1px solid #fde68a;
      border-radius: 10px;
      padding: 14px;
      margin-top: 14px;
    }
    .safety-title {
      font-size: 14px;
      font-weight: bold;
      color: #92400e;
      margin-bottom: 8px;
    }
    .checklist {
      list-style: none;
      padding: 0;
      margin: 0 0 10px 0;
    }
    .checklist li {
      margin-bottom: 6px;
      font-size: 13px;
      color: #374151;
    }
    .checklist label {
      display: flex;
      align-items: flex-start;
      gap: 8px;
      cursor: pointer;
    }
    .checklist input[type="checkbox"] {
      margin-top: 2px;
      cursor: pointer;
    }
    .deposit-note {
      font-size: 12px;
      color: #78350f;
      background-color: #fef3c7;
      padding: 8px 10px;
      border-radius: 8px;
      line-height: 1.5;
    }
    .rental-box {
      background-color: #f9fafb;
      border: 1px solid #e5e7eb;
      border-radius: 10px;
      padding: 14px;
      margin-top: 14px;
    }
    .date-row {
      display: flex;
      flex-wrap: wrap;
      align-items: center;
      gap: 12px;
      margin-bottom: 12px;
    }
    .date-field {
      display: flex;
      align-items: center;
      gap: 6px;
    }
    input[type="date"] {
      padding: 7px 10px;
      border-radius: 8px;
      border: 1px solid #cbd5e1;
      font-size: 14px;
      background-color: white;
      font-family: inherit;
    }
    .days-badge {
      background-color: #eff6ff;
      color: #1d4ed8;
      font-weight: bold;
      font-size: 13px;
      padding: 5px 10px;
      border-radius: 999px;
    }
    .summary {
      font-size: 14px;
      color: #1f2937;
      margin-bottom: 12px;
      line-height: 1.5;
    }
    .error-msg {
      font-size: 13px;
      color: #dc2626;
      font-weight: bold;
      margin-bottom: 10px;
    }
    .apply-btn {
      background-color: #2563eb;
      color: white;
      border: none;
      padding: 10px 18px;
      border-radius: 8px;
      font-size: 14px;
      font-weight: bold;
      cursor: pointer;
    }
    .apply-btn:hover {
      background-color: #1d4ed8;
    }
    .status-msg {
      margin-top: 10px;
      font-size: 13px;
      font-weight: bold;
      color: #059669;
    }
    .footer-notice {
      background-color: #ffffff;
      border: 1px solid #e5e7eb;
      border-radius: 12px;
      padding: 20px;
      margin-top: 24px;
      color: #4b5563;
      font-size: 13px;
      line-height: 1.6;
    }
    .footer-notice h3 {
      margin: 0 0 8px 0;
      font-size: 15px;
      color: #111827;
    }
    .prohibited-list {
      margin: 6px 0 14px 18px;
      padding: 0;
    }
    .prohibited-list li {
      margin-bottom: 4px;
    }
    .disclaimer-box {
      background-color: #f3f4f6;
      border-left: 4px solid #6b7280;
      padding: 10px 12px;
      border-radius: 6px;
      color: #374151;
      font-size: 12px;
    }
  </style>
</head>
<body>
  <div class="container">

    <div class="header">
      <h1>🎮 우리동네 취미 대여소</h1>
      <p>사기엔 비싸고 잠깐 쓰고 싶은 물건, 이웃에게 안전하게 빌려보세요!</p>
    </div>

    <!-- 상단 카테고리 필터 버튼 -->
    <div class="filter-bar">
      <button type="button" class="filter-btn active" data-filter="all" onclick="filterItems('all', this)">전체</button>
      <button type="button" class="filter-btn" data-filter="console" onclick="filterItems('console', this)">콘솔 게임기</button>
      <button type="button" class="filter-btn" data-filter="camping" onclick="filterItems('camping', this)">캠핑·레저</button>
    </div>

    <!-- 첫 번째 물품: 콘솔 게임기 -->
    <div class="item-card" data-category="console">
      <span class="badge">콘솔 게임기</span>
      <h2>닌텐도 스위치 OLED + 젤다의 전설</h2>
      <p class="price">1일 8,000원 <span class="deposit">(보증금 50,000원)</span></p>
      <p>구성품: 본체, 조이콘 1세트, 독, 충전기, 전용 파우치</p>

      <div class="safety-box">
        <div class="safety-title">🛡️ 거래 전후 상태 확인 체크리스트</div>
        <ul class="checklist">
          <li><label><input type="checkbox" class="check-1" onchange="clearStatus(1)"> [대여 전] 본체·조이콘·독·충전기·파우치 등 구성품 수량 및 외관 사진 촬영 완료</label></li>
          <li><label><input type="checkbox" class="check-1" onchange="clearStatus(1)"> [대여 전] 화면 기스·버튼 작동·전원 및 충전 정상 여부 상호 확인</label></li>
          <li><label><input type="checkbox" class="check-1" onchange="clearStatus(1)"> [반납 후] 동일 구성품 회수 및 반납 시점 외관·작동 상태 사진 기록 확인</label></li>
        </ul>
        <div class="deposit-note">
          <strong>보증금(50,000원) 반환 조건:</strong> 반납 예정 시각 준수 및 구성품 누락·심각한 파손이 없을 경우 반납 확인 후 전액 반환됩니다. (연체·파손·분실 발생 시 기준에 따라 차감 후 정산)
        </div>
      </div>

      <div class="rental-box">
        <div class="date-row">
          <div class="date-field">
            <label for="start-1"><strong>대여 시작일:</strong></label>
            <input type="date" id="start-1" oninput="updateRental(1)" onchange="updateRental(1)">
          </div>
          <div class="date-field">
            <label for="end-1"><strong>반납일:</strong></label>
            <input type="date" id="end-1" oninput="updateRental(1)" onchange="updateRental(1)">
          </div>
          <span class="days-badge" id="days-badge-1">1일 대여</span>
        </div>
        <div class="error-msg" id="error-1"></div>
        <div class="summary" id="summary-1"></div>
        <button type="button" class="apply-btn" onclick="applyRental(1, '닌텐도 스위치 OLED + 젤다의 전설')">대여 신청하기</button>
        <div class="status-msg" id="status-1"></div>
      </div>
    </div>

    <!-- 두 번째 물품: 캠핑·레저 -->
    <div class="item-card" data-category="camping">
      <span class="badge">캠핑·레저</span>
      <h2>원터치 3~4인용 팝업 텐트 세트</h2>
      <p class="price">1일 12,000원 <span class="deposit">(보증금 30,000원)</span></p>
      <p>구성품: 텐트 본체, 방수포, 팩 8개, 전용 가방</p>

      <div class="safety-box">
        <div class="safety-title">🛡️ 거래 전후 상태 확인 체크리스트</div>
        <ul class="checklist">
          <li><label><input type="checkbox" class="check-2" onchange="clearStatus(2)"> [대여 전] 텐트 본체·방수포·팩 8개·전용 가방 구성품 및 폴대·지퍼 상태 사진 촬영 완료</label></li>
          <li><label><input type="checkbox" class="check-2" onchange="clearStatus(2)"> [대여 전] 원단 찢어짐·오염 여부 및 수납 상태 상호 확인</label></li>
          <li><label><input type="checkbox" class="check-2" onchange="clearStatus(2)"> [반납 후] 팩 8개 포함 전 구성품 회수 및 건조·청결 상태 사진 기록 확인</label></li>
        </ul>
        <div class="deposit-note">
          <strong>보증금(30,000원) 반환 조건:</strong> 반납 기한 준수, 구성품(팩·가방 등) 완비 및 원단 훼손·극심한 오염이 없을 경우 반납 확인 후 전액 반환됩니다. (연체·파손·분실 발생 시 기준에 따라 차감 후 정산)
        </div>
      </div>

      <div class="rental-box">
        <div class="date-row">
          <div class="date-field">
            <label for="start-2"><strong>대여 시작일:</strong></label>
            <input type="date" id="start-2" oninput="updateRental(2)" onchange="updateRental(2)">
          </div>
          <div class="date-field">
            <label for="end-2"><strong>반납일:</strong></label>
            <input type="date" id="end-2" oninput="updateRental(2)" onchange="updateRental(2)">
          </div>
          <span class="days-badge" id="days-badge-2">1일 대여</span>
        </div>
        <div class="error-msg" id="error-2"></div>
        <div class="summary" id="summary-2"></div>
        <button type="button" class="apply-btn" onclick="applyRental(2, '원터치 3~4인용 팝업 텐트 세트')">대여 신청하기</button>
        <div class="status-msg" id="status-2"></div>
      </div>
    </div>

    <!-- 하단 금지 품목 안내 & 개인 간 대여 중개 면책 고지 -->
    <footer class="footer-notice">
      <h3>🚫 대여 금지 품목 안내</h3>
      <p>면허·등록·인허가가 필요하거나 위생·안전 위험이 높은 품목은 대여 대상에서 제외됩니다.</p>
      <ul class="prohibited-list">
        <li><strong>면허·등록·인허가 대상:</strong> 자동차, 이륜차(오토바이), 전동킥보드·전동기동장치, 드론, 무전기 등</li>
        <li><strong>안전·위생·법령 제한 품목:</strong> 의료기기·의약품, 화장품·피부밀착형 미용기기, 식품, 유아용 카시트·유모차, 불법·위험물품</li>
      </ul>
      <div class="disclaimer-box">
        <strong>개인 간(P2P) 대여 중개 면책 고지:</strong> 본 서비스(프로토타입)는 개인 소유 물품의 대여 정보 안내 및 중개 흐름을 시연하기 위한 것이며, 물품의 실제 소유권·하자·안전성 및 거래 당사자 간 발생하는 분쟁·손해에 대한 일차적 책임은 거래 당사자에게 있습니다.
      </div>
    </footer>

  </div>

  <script>
    const itemConfigs = {
      1: { dailyPrice: 8000, deposit: 50000 },
      2: { dailyPrice: 12000, deposit: 30000 }
    };

    function formatWon(num) {
      return num.toLocaleString('ko-KR') + '원';
    }

    function toInputDateString(dateObj) {
      const year = dateObj.getFullYear();
      const month = String(dateObj.getMonth() + 1).padStart(2, '0');
      const day = String(dateObj.getDate()).padStart(2, '0');
      return year + '-' + month + '-' + day;
    }

    function calculateDays(startStr, endStr) {
      if (!startStr || !endStr) return null;
      const start = new Date(startStr + 'T00:00:00');
      const end = new Date(endStr + 'T00:00:00');
      const diffDays = Math.round((end.getTime() - start.getTime()) / (1000 * 60 * 60 * 24));
      if (diffDays < 0) return -1;
      return diffDays + 1;
    }

    function filterItems(category, clickedBtn) {
      const buttons = document.querySelectorAll('.filter-btn');
      buttons.forEach(function (btn) {
        btn.classList.remove('active');
      });
      if (clickedBtn) {
        clickedBtn.classList.add('active');
      }

      const cards = document.querySelectorAll('.item-card');
      cards.forEach(function (card) {
        const cardCategory = card.getAttribute('data-category');
        if (category === 'all' || cardCategory === category) {
          card.style.display = 'block';
        } else {
          card.style.display = 'none';
        }
      });
    }

    function clearStatus(itemId) {
      document.getElementById('status-' + itemId).textContent = '';
    }

    function updateRental(itemId) {
      const config = itemConfigs[itemId];
      const startEl = document.getElementById('start-' + itemId);
      const endEl = document.getElementById('end-' + itemId);
      const badgeEl = document.getElementById('days-badge-' + itemId);
      const errorEl = document.getElementById('error-' + itemId);
      const summaryEl = document.getElementById('summary-' + itemId);
      const statusEl = document.getElementById('status-' + itemId);

      statusEl.textContent = '';

      const startStr = startEl.value;
      const endStr = endEl.value;
      const days = calculateDays(startStr, endStr);

      if (days === null) {
        badgeEl.textContent = '날짜 선택 필요';
        errorEl.textContent = '대여 시작일과 반납일을 모두 선택해 주세요.';
        summaryEl.innerHTML = '';
        return null;
      }

      if (days < 0) {
        badgeEl.textContent = '날짜 확인 필요';
        errorEl.textContent = '반납일은 대여 시작일보다 빠를 수 없습니다.';
        summaryEl.innerHTML = '';
        return null;
      }

      errorEl.textContent = '';
      badgeEl.textContent = days + '일 대여';

      const rentalFee = config.dailyPrice * days;
      const total = rentalFee + config.deposit;

      summaryEl.innerHTML =
        '대여료(' + days + '일): <strong>' + formatWon(rentalFee) + '</strong>' +
        ' + 보증금: <strong>' + formatWon(config.deposit) + '</strong>' +
        ' = <strong>총 ' + formatWon(total) + '</strong>';

      return { startStr, endStr, days, total };
    }

    function applyRental(itemId, itemName) {
      const info = updateRental(itemId);
      const errorEl = document.getElementById('error-' + itemId);
      const statusEl = document.getElementById('status-' + itemId);

      if (!info) {
        statusEl.textContent = '';
        return;
      }

      const checkboxes = Array.from(document.querySelectorAll('.check-' + itemId));
      const checkedCount = checkboxes.filter(function (cb) {
        return cb.checked;
      }).length;

      if (checkedCount < checkboxes.length) {
        statusEl.textContent = '';
        errorEl.textContent =
          '체크리스트 항목을 모두 체크해야 대여 신청이 가능합니다. (' +
          checkedCount + '/' + checkboxes.length + '개 확인됨)';
        return;
      }

      errorEl.textContent = '';
      statusEl.textContent =
        '✅ "' + itemName + '" (' + info.startStr + ' ~ ' + info.endStr + ', ' + info.days + '일 / 총 ' +
        formatWon(info.total) + ') 대여 신청이 접수되었습니다. [체크리스트 ' +
        checkedCount + '/' + checkboxes.length + '개 완료]';
    }

    window.addEventListener('DOMContentLoaded', function () {
      const today = new Date();
      const tomorrow = new Date();
      tomorrow.setDate(today.getDate() + 1);

      [1, 2].forEach(function (id) {
        document.getElementById('start-' + id).value = toInputDateString(today);
        document.getElementById('end-' + id).value = toInputDateString(tomorrow);
        updateRental(id);
      });
    });
  </script>
</body>
</html>
