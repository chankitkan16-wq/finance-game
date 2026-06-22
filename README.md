<!DOCTYPE html>
<html lang="th">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=5.0, user-scalable=yes">
  <title>Master of Finance 💸 | เกมงบการเงินส่วนบุคคล</title>
  
  <!-- Tailwind CSS -->
  <script src="https://cdn.tailwindcss.com"></script>
  
  <!-- React & ReactDOM (Production) -->
  <script src="https://unpkg.com/react@18/umd/react.production.min.js" crossorigin></script>
  <script src="https://unpkg.com/react-dom@18/umd/react-dom.production.min.js" crossorigin></script>
  
  <!-- Babel for JSX compilation in browser (Stable cdnjs version) -->
  <script src="https://cdnjs.cloudflare.com/ajax/libs/babel-standalone/7.24.0/babel.min.js" crossorigin></script>

  <style>
    @import url('https://fonts.googleapis.com/css2?family=Sarabun:wght@300;400;500;600;700;800&display=swap');
    body {
      font-family: 'Sarabun', sans-serif;
      -webkit-tap-highlight-color: transparent; /* ป้องกันแถบสีฟ้ากระพริบตอนสัมผัสบน iOS/Android */
    }
    @keyframes fadeInUp {
      from { opacity: 0; transform: translateY(15px); }
      to { opacity: 1; transform: translateY(0); }
    }
    @keyframes fadeIn {
      from { opacity: 0; }
      to { opacity: 1; }
    }
    .animate-fade-in-up {
      animation: fadeInUp 0.35s ease-out forwards;
    }
    .animate-fade-in {
      animation: fadeIn 0.25s ease-out forwards;
    }
  </style>
</head>
<body class="bg-gradient-to-br from-indigo-900 via-purple-800 to-pink-800 min-h-screen selection:bg-pink-500 selection:text-white">

  <div id="root"></div>

  <!-- React Code inside Script tag with data-presets to prevent external import fetching -->
  <script type="text/babel" data-presets="env,react">
    const { useState, useEffect, useRef } = React;

    // --- ข้อมูลคำถามทั้ง 15 ข้อ พร้อมคำอธิบายแน่นๆ ---
    const questionsData = [
      {
        question: "1. วัตถุประสงค์หลักของการจัดทำงบการเงินส่วนบุคคลคือข้อใด?",
        options: [
          "เพื่อคำนวณภาษีเงินได้บุคคลธรรมดาเท่านั้น",
          "เพื่อทราบสถานะทางการเงินและใช้เป็นแนวทางแก้ไขปรับปรุงการบริหารเงิน",
          "เพื่อเปิดเผยข้อมูลแก่สถาบันการเงินเท่านั้น",
          "เพื่อติดตามผลการดำเนินงานของธุรกิจ"
        ],
        correct: 1,
        explanation: "การทำงบการเงินส่วนบุคคลเปรียบเสมือนการตรวจสุขภาพทางการเงิน ทำให้เรารู้ว่าตอนนี้เรามีสินทรัพย์ หนี้สิน รายรับ และรายจ่ายเท่าไหร่ เพื่อนำไปใช้วางแผนแก้ไขและพัฒนาความมั่งคั่งในอนาคตได้อย่างตรงจุด"
      },
      {
        question: "2. งบการเงินส่วนบุคคลช่วยให้บุคคลสามารถทำสิ่งใดได้?",
        options: [
          "วัดความก้าวหน้าของเป้าหมายทางการเงินโดยเปรียบเทียบงบการเงินในอดีตกับปัจจุบัน",
          "คาดการณ์ราคาหุ้นในตลาดหลักทรัพย์",
          "กำหนดอัตราดอกเบี้ยเงินกู้",
          "ยื่นขอสัญชาติไทย"
        ],
        correct: 0,
        explanation: "การเปรียบเทียบงบการเงินจากปีที่แล้วกับปีนี้ จะทำให้เห็นตัวเลขชัดเจนว่า 'ความมั่งคั่งสุทธิ' ของเราเพิ่มขึ้นหรือลดลง ถือเป็นการวัดความก้าวหน้าว่าเราเข้าใกล้เป้าหมายทางการเงินแล้วหรือยัง"
      },
      {
        question: "3. ข้อใดต่อไปนี้ ไม่ใช่ วัตถุประสงค์ของการจัดทำงบการเงินส่วนบุคคล?",
        options: [
          "ใช้เป็นข้อมูลสำหรับวางแผนคำนวณภาษีเงินได้",
          "ใช้เป็นเครื่องมือในการเก็บรวบรวมกิจกรรมทางการเงิน",
          "ใช้ในการขอสินเชื่อจากสถาบันการเงิน",
          "ใช้ในการกำหนดนโยบายการเงินของรัฐบาล"
        ],
        correct: 3,
        explanation: "การกำหนดนโยบายการเงินของรัฐบาลเป็นเรื่องระดับมหภาค (Macroeconomics) ซึ่งเป็นหน้าที่ของธนาคารแห่งประเทศไทยและกระทรวงการคลัง ไม่เกี่ยวกับงบการเงินระดับบุคคล"
      },
      {
        question: "4. สมการพื้นฐานของงบแสดงฐานะการเงินส่วนบุคคลคือข้อใด?",
        options: [
          "รายได้ = ค่าใช้จ่าย + ความมั่งคั่งสุทธิ",
          "สินทรัพย์ = หนี้สิน + ความมั่งคั่งสุทธิ",
          "สินทรัพย์ = รายได้ + หนี้สิน",
          "ความมั่งคั่งสุทธิ = รายได้ – ค่าใช้จ่าย"
        ],
        correct: 1,
        explanation: "จำง่ายๆ ว่า 'ของทุกอย่างที่เรามี (สินทรัพย์)' ย่อมมาจาก 2 แหล่ง คือ 'เงินคนอื่น (หนี้สิน)' และ 'เงินของเราเองจริงๆ (ความมั่งคั่งสุทธิ)' ดังนั้น สินทรัพย์ = หนี้สิน + ความมั่งคั่งสุทธิ"
      },
      {
        question: "5. สินทรัพย์ในงบแสดงฐานะการเงินควรบันทึกด้วยราคาใด?",
        options: [
          "ราคาที่ซื้อมา (ราคาทุน)",
          "ราคาตลาดปัจจุบัน (Market Value)",
          "ราคาประเมินของกรมธนารักษ์",
          "ราคาเฉลี่ยระหว่างราคาทุนและราคาตลาด"
        ],
        correct: 1,
        explanation: "ในการวางแผนการเงิน เราต้องรู้มูลค่าความมั่งคั่ง 'ณ วันนี้' จึงต้องบันทึกด้วยราคาตลาดปัจจุบัน (Market Value) เสมอ เช่น ซื้อทองมา 20,000 บาท ปัจจุบันราคา 40,000 บาท ก็ต้องบันทึกที่ 40,000 บาท"
      },
      {
        question: "6. สินทรัพย์ประเภทใดมีสภาพคล่องสูงที่สุด?",
        options: [
          "อสังหาริมทรัพย์",
          "รถยนต์",
          "เงินสดและเงินฝากธนาคาร",
          "กองทุนรวมระยะยาว (LTF)"
        ],
        correct: 2,
        explanation: "สภาพคล่อง (Liquidity) คือความสามารถในการเปลี่ยนสินทรัพย์เป็นเงินสดเพื่อนำไปใช้จ่ายได้ทันทีโดยที่มูลค่าไม่ลดลง เงินสดและเงินฝากจึงมีสภาพคล่องสูงที่สุด"
      },
      {
        question: "7. ข้อใดคือสินทรัพย์เพื่อการลงทุน (Investment Assets)?",
        options: [
          "บ้านที่อยู่อาศัย",
          "รถยนต์ส่วนตัว",
          "พันธบัตรรัฐบาล",
          "เสื้อผ้าและเครื่องประดับ"
        ],
        correct: 2,
        explanation: "สินทรัพย์เพื่อการลงทุน คือสิ่งที่ถือครองไว้เพื่อหวังผลตอบแทน (เช่น ดอกเบี้ย เงินปันผล กำไรส่วนต่าง) พันธบัตรรัฐบาลให้ดอกเบี้ย จึงเป็นการลงทุน ส่วนบ้านและรถส่วนตัวถือเป็น 'สินทรัพย์ใช้ส่วนตัว'"
      },
      {
        question: "8. หนี้สินระยะสั้น หมายถึงหนี้สินที่ต้องชำระคืนภายในระยะเวลาใด?",
        options: [
          "ภายใน 6 เดือน",
          "ภายใน 1 ปี",
          "ภายใน 3 ปี",
          "ภายใน 5 ปี"
        ],
        correct: 1,
        explanation: "ตามมาตรฐานบัญชีและการเงิน หนี้สินระยะสั้น (Current Liabilities) คือภาระผูกพันทางการเงินที่เราต้องจ่ายคืนหรือเคลียร์ให้จบ 'ภายใน 1 ปี' เช่น หนี้บัตรเครดิต ค่าไฟค้างจ่าย"
      },
      {
        question: "9. ถ้าบุคคลมีสินทรัพย์ 800,000 บาท และมีหนี้สิน 950,000 บาท ฐานะทางการเงินอยู่ในสภาวะใด?",
        options: [
          "มีความมั่งคั่งสุทธิ 150,000 บาท",
          "มีความมั่งคั่งสุทธิ 1,750,000 บาท",
          "ล้มละลาย (Insolvency) มีความมั่งคั่งสุทธิติดลบ 150,000 บาท",
          "อยู่ในภาวะสมดุลทางการเงิน"
        ],
        correct: 2,
        explanation: "ความมั่งคั่งสุทธิ = สินทรัพย์ (800k) - หนี้สิน (950k) = ติดลบ 150,000 บาท สภาวะที่หนี้สินมีมากกว่าสินทรัพย์ทั้งหมด เรียกว่า ภาวะล้มละลายส่วนบุคคล (Insolvency) ซึ่งอันตรายมาก"
      },
      {
        question: "10. งบกระแสเงินสดส่วนบุคคลแตกต่างจากงบแสดงฐานะการเงินอย่างไร?",
        options: [
          "แสดงมูลค่าสินทรัพย์และหนี้สิน ณ วันใดวันหนึ่ง",
          "แสดงรายได้และค่าใช้จ่าย ในช่วงระยะเวลาหนึ่ง",
          "แสดงเฉพาะความมั่งคั่งสุทธิ",
          "แสดงเฉพาะหนี้สินระยะยาว"
        ],
        correct: 1,
        explanation: "งบแสดงฐานะการเงิน คือการถ่ายภาพนิ่ง (บอกความมั่งคั่ง ณ วันใดวันหนึ่ง) แต่งบกระแสเงินสด คือการถ่ายวิดีโอ (บอกพฤติกรรม รายรับ-รายจ่าย ที่เกิดขึ้นตลอดช่วงเวลา เช่น ใน 1 เดือน หรือ 1 ปี)"
      },
      {
        question: "11. ข้อใดคือกระแสเงินสดรับ (Cash Inflows)?",
        options: [
          "ค่าผ่อนบ้านรายเดือน",
          "เงินเดือนและโบนัส",
          "ค่าประกันชีวิตรายปี",
          "ค่าไฟฟ้าและน้ำประปา"
        ],
        correct: 1,
        explanation: "กระแสเงินสดรับ คือ เงินทุกประเภทที่ 'ไหลเข้า' กระเป๋าของเรา เช่น เงินเดือน โบนัส ดอกเบี้ยรับ เงินปันผล ส่วนข้ออื่นเป็นเงินที่ไหลออกจากกระเป๋า (Cash Outflows)"
      },
      {
        question: "12. กระแสเงินสดจ่ายคงที่ (Fixed Cash Outflows) มีลักษณะเด่นอย่างไร?",
        options: [
          "จำนวนเงินเปลี่ยนแปลงทุกเดือน ควบคุมได้ง่าย",
          "เกิดขึ้นเป็นประจำในจำนวนเงินเท่ากันทุกงวด ปรับลดได้ยาก",
          "เกิดขึ้นเฉพาะเมื่อมีเหตุฉุกเฉิน",
          "เป็นค่าใช้จ่ายที่ไม่สามารถควบคุมได้เลย"
        ],
        correct: 1,
        explanation: "รายจ่ายคงที่ คือ สิ่งที่มีสัญญากำหนดชัดเจน ต้องจ่ายเป็นประจำในจำนวนที่แน่นอน เช่น ค่าผ่อนบ้าน ค่าผ่อนรถ ซึ่งเป็นรายจ่ายที่ 'ปรับลดได้ยากมาก' หากเกิดวิกฤตการเงิน"
      },
      {
        question: "13. ถ้ากระแสเงินสดรับ 25,000 บาท และกระแสเงินสดจ่าย 28,000 บาท ผลลัพธ์คือข้อใด?",
        options: [
          "Cash Surplus 3,000 บาท",
          "Cash Deficit 3,000 บาท",
          "Cash Surplus 53,000 บาท",
          "สมดุล ไม่มีส่วนเกินหรือขาด"
        ],
        correct: 1,
        explanation: "รายรับ (25,000) - รายจ่าย (28,000) = ติดลบ 3,000 บาท เรียกว่า ภาวะเงินสดขาดมือ หรือ เงินขาดดุล (Cash Deficit) ต้องรีบแก้ปัญหาโดยการลดรายจ่ายหรือหาเงินเพิ่ม"
      },
      {
        question: "14. \"Pay Yourself First\" หมายความว่าอย่างไร?",
        options: [
          "จ่ายค่าใช้จ่ายทุกอย่างก่อนแล้วค่อยเก็บออม",
          "แบ่งเงินออมและลงทุนก่อนที่จะจัดสรรค่าใช้จ่ายด้านอื่น",
          "ซื้อสินค้าฟุ่มเฟือยก่อนแล้วค่อยคิดเรื่องออม",
          "จ่ายหนี้สินก่อนทุกรายการ"
        ],
        correct: 1,
        explanation: "นี่คือกฎทองของการสร้างความมั่งคั่ง! (ออมก่อนจ่าย) เมื่อได้รายรับมา ให้หักเงินไปออมหรือลงทุนเป็นอันดับแรกทันที (จ่ายให้ตัวเองในอนาคตก่อน) เงินที่เหลือค่อยนำไปบริหารเป็นค่าใช้จ่าย"
      },
      {
        question: "15. ข้อใดเป็นกระแสเงินสดจ่ายผันแปร (Variable Cash Outflows)?",
        options: [
          "ค่าผ่อนรถยนต์รายเดือน",
          "ค่าเช่าบ้าน",
          "ค่าอาหารและค่าท่องเที่ยว",
          "เบี้ยประกันชีวิตรายปี"
        ],
        correct: 2,
        explanation: "รายจ่ายผันแปร คือ รายจ่ายที่แต่ละเดือนไม่เท่ากัน ขึ้นอยู่กับพฤติกรรมและการใช้ชีวิตของเรา เช่น ค่าอาหาร ค่าน้ำค่าไฟ ค่าช้อปปิ้ง เป็นรายจ่ายที่เราสามารถควบคุมและปรับลดได้ง่ายที่สุด"
      }
    ];

    const Icon = ({ name, className = "w-5 h-5" }) => {
      switch(name) {
        case 'volume-2':
          return (
            <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2" strokeLinecap="round" strokeLinejoin="round" className={className}>
              <polygon points="11 5 6 9 2 9 2 15 6 15 11 19 11 5"></polygon>
              <path d="M15.54 8.46a5 5 0 0 1 0 7.07"></path>
              <path d="M19.07 4.93a10 10 0 0 1 0 14.14"></path>
            </svg>
          );
        case 'volume-x':
          return (
            <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2" strokeLinecap="round" strokeLinejoin="round" className={className}>
              <polygon points="11 5 6 9 2 9 2 15 6 15 11 19 11 5"></polygon>
              <line x1="22" y1="9" x2="16" y2="15"></line>
              <line x1="16" y1="9" x2="22" y2="15"></line>
            </svg>
          );
        case 'user':
          return (
            <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2" strokeLinecap="round" strokeLinejoin="round" className={className}>
              <path d="M20 21v-2a4 4 0 0 0-4-4H8a4 4 0 0 0-4 4v2"></path>
              <circle cx="12" cy="7" r="4"></circle>
            </svg>
          );
        case 'hash':
          return (
            <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2" strokeLinecap="round" strokeLinejoin="round" className={className}>
              <line x1="4" y1="9" x2="20" y2="9"></line>
              <line x1="4" y1="15" x2="20" y2="15"></line>
              <line x1="10" y1="3" x2="8" y2="21"></line>
              <line x1="16" y1="3" x2="14" y2="21"></line>
            </svg>
          );
        case 'play':
          return (
            <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2" strokeLinecap="round" strokeLinejoin="round" className={className}>
              <polygon points="5 3 19 12 5 21 5 3"></polygon>
            </svg>
          );
        case 'check-circle':
          return (
            <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2" strokeLinecap="round" strokeLinejoin="round" className={className}>
              <path d="M22 11.08V12a10 10 0 1 1-5.93-9.14"></path>
              <polyline points="22 4 12 14.01 9 11.01"></polyline>
            </svg>
          );
        case 'x-circle':
          return (
            <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2" strokeLinecap="round" strokeLinejoin="round" className={className}>
              <circle cx="12" cy="12" r="10"></circle>
              <line x1="15" y1="9" x2="9" y2="15"></line>
              <line x1="9" y1="9" x2="15" y2="15"></line>
            </svg>
          );
        case 'book-open':
          return (
            <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2" strokeLinecap="round" strokeLinejoin="round" className={className}>
              <path d="M2 3h6a4 4 0 0 1 4 4v14a3 3 0 0 0-3-3H2z"></path>
              <path d="M22 3h-6a4 4 0 0 0-4 4v14a3 3 0 0 1 3-3h7z"></path>
            </svg>
          );
        case 'sparkles':
          return (
            <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2" strokeLinecap="round" strokeLinejoin="round" className={className}>
              <path d="m12 3-1.912 5.813a2 2 0 0 1-1.275 1.275L3 12l5.813 1.912a2 2 0 0 1 1.275 1.275L12 21l1.912-5.813a2 2 0 0 1 1.275-1.275L21 12l-5.813-1.912a2 2 0 0 1-1.275-1.275L12 3Z"></path>
              <path d="m5 3 1 2.5L8.5 6 6 7 5 9.5 4 7 1.5 6 4 5 5 3Z"></path>
              <path d="m19 17 1 2.5 2.5.5-2.5 1-1 2.5-1-2.5-2.5-1 2.5-1 1-2.5Z"></path>
            </svg>
          );
        case 'award':
          return (
            <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2" strokeLinecap="round" strokeLinejoin="round" className={className}>
              <circle cx="12" cy="8" r="7"></circle>
              <polyline points="8.21 13.89 7 23 12 20 17 23 15.79 13.88"></polyline>
            </svg>
          );
        case 'rotate-ccw':
          return (
            <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2" strokeLinecap="round" strokeLinejoin="round" className={className}>
              <path d="M3 12a9 9 0 1 0 9-9 9.75 9.75 0 0 0-6.74 2.74L3 8"></path>
              <polyline points="3 3 3 8 8 8"></polyline>
            </svg>
          );
        case 'file-spreadsheet':
          return (
            <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2" strokeLinecap="round" strokeLinejoin="round" className={className}>
              <path d="M15 2H6a2 2 0 0 0-2 2v16a2 2 0 0 0 2 2h12a2 2 0 0 0 2-2V7Z"></path>
              <path d="M14 2v4a2 2 0 0 0 2 2h4"></path>
              <path d="M8 13h2"></path>
              <path d="M14 13h2"></path>
              <path d="M8 17h2"></path>
              <path d="M14 17h2"></path>
            </svg>
          );
        case 'loader':
          return (
            <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2" strokeLinecap="round" strokeLinejoin="round" className={className}>
              <line x1="12" y1="2" x2="12" y2="6"></line>
              <line x1="12" y1="18" x2="12" y2="22"></line>
              <line x1="4.93" y1="4.93" x2="7.76" y2="7.76"></line>
              <line x1="16.24" y1="16.24" x2="19.07" y2="19.07"></line>
              <line x1="2" y1="12" x2="6" y2="12"></line>
              <line x1="18" y1="12" x2="22" y2="12"></line>
              <line x1="4.93" y1="19.07" x2="7.76" y2="16.24"></line>
              <line x1="16.24" y1="7.76" x2="19.07" y2="4.93"></line>
            </svg>
          );
        case 'brain':
          return (
            <svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 24 24" fill="none" stroke="currentColor" strokeWidth="2" strokeLinecap="round" strokeLinejoin="round" className={className}>
              <path d="M12 22c5.523 0 10-4.477 10-10S17.523 2 12 2 2 6.477 2 12s4.477 10 10 10z"></path>
              <path d="M12 6a3 3 0 0 0-3 3c0 .8.5 1.5 1.2 1.8.8.3 1.8.8 1.8 1.7V14"></path>
              <circle cx="12" cy="18" r="1"></circle>
            </svg>
          );
        default:
          return null;
      }
    };

    function App() {
      const [gameState, setGameState] = useState('start'); // start, playing, result
      const [currentQuestion, setCurrentQuestion] = useState(0);
      const [score, setScore] = useState(0);
      const [selectedOption, setSelectedOption] = useState(null);
      const [isAnswered, setIsAnswered] = useState(false);
      const [soundEnabled, setSoundEnabled] = useState(true);

      // --- ข้อมูลนักศึกษา ---
      const [studentName, setStudentName] = useState('');
      const [studentLastName, setStudentLastName] = useState('');
      const [studentId, setStudentId] = useState('');
      const [regError, setRegError] = useState('');

      // --- การเชื่อมต่อ Google Sheet ---
      const GOOGLE_SHEET_URL = 'https://script.google.com/macros/s/AKfycbwzzcaPk5miH2y2tIWhSbHjbP_fJF2ZdghfFUcqO8oq7QGXlh7jVpp55zdt2U7vXLLW/exec';
      const [sheetLoading, setSheetLoading] = useState(false);
      const [sheetSuccess, setSheetSuccess] = useState(false);
      const [sheetError, setSheetError] = useState('');

      // --- State สำหรับ Gemini API ---
      const [aiLoading, setAiLoading] = useState(false);
      const [aiResponse, setAiResponse] = useState('');
      const [aiError, setAiError] = useState('');
      const [showAiModal, setShowAiModal] = useState(false);

      // --- State สำหรับเครื่องมือวิเคราะห์สุขภาพการเงินตอนท้าย ---
      const [monthlyIncome, setMonthlyIncome] = useState('30000');
      const [monthlyExpense, setMonthlyExpense] = useState('20000');
      const [totalAssets, setTotalAssets] = useState('150000');
      const [totalDebt, setTotalDebt] = useState('50000');
      const [analysisResult, setAnalysisResult] = useState('');
      const [analysisLoading, setAnalysisLoading] = useState(false);

      // Audio Context Ref
      const audioCtxRef = useRef(null);
      const bgmIntervalRef = useRef(null);

      const initAudio = () => {
        if (!audioCtxRef.current) {
          audioCtxRef.current = new (window.AudioContext || window.webkitAudioContext)();
        }
        if (audioCtxRef.current.state === 'suspended') {
          audioCtxRef.current.resume();
        }
      };

      const playSound = (type) => {
        if (!soundEnabled || !audioCtxRef.current) return;
        const ctx = audioCtxRef.current;
        const osc = ctx.createOscillator();
        const gainNode = ctx.createGain();
        
        osc.connect(gainNode);
        gainNode.connect(ctx.destination);
        
        if (type === 'correct') {
          osc.type = 'sine';
          osc.frequency.setValueAtTime(600, ctx.currentTime);
          osc.frequency.exponentialRampToValueAtTime(1200, ctx.currentTime + 0.1);
          gainNode.gain.setValueAtTime(0, ctx.currentTime);
          gainNode.gain.linearRampToValueAtTime(0.3, ctx.currentTime + 0.05);
          gainNode.gain.exponentialRampToValueAtTime(0.01, ctx.currentTime + 0.5);
          osc.start(ctx.currentTime);
          osc.stop(ctx.currentTime + 0.5);
        } else if (type === 'wrong') {
          osc.type = 'sawtooth';
          osc.frequency.setValueAtTime(150, ctx.currentTime);
          osc.frequency.exponentialRampToValueAtTime(80, ctx.currentTime + 0.2);
          gainNode.gain.setValueAtTime(0, ctx.currentTime);
          gainNode.gain.linearRampToValueAtTime(0.3, ctx.currentTime + 0.05);
          gainNode.gain.exponentialRampToValueAtTime(0.01, ctx.currentTime + 0.3);
          osc.start(ctx.currentTime);
          osc.stop(ctx.currentTime + 0.3);
        } else if (type === 'click') {
          osc.type = 'square';
          osc.frequency.setValueAtTime(400, ctx.currentTime);
          gainNode.gain.setValueAtTime(0.1, ctx.currentTime);
          gainNode.gain.exponentialRampToValueAtTime(0.01, ctx.currentTime + 0.1);
          osc.start(ctx.currentTime);
          osc.stop(ctx.currentTime + 0.1);
        }
      };

      const startBGM = () => {
        if (bgmIntervalRef.current) return;
        const notes = [261.63, 293.66, 329.63, 392.00, 440.00, 523.25];
        bgmIntervalRef.current = setInterval(() => {
          if (!soundEnabled || !audioCtxRef.current) return;
          if (Math.random() > 0.4) {
            const ctx = audioCtxRef.current;
            const osc = ctx.createOscillator();
            const gain = ctx.createGain();
            osc.connect(gain);
            gain.connect(ctx.destination);
            osc.type = 'sine';
            osc.frequency.value = notes[Math.floor(Math.random() * notes.length)] / 2;
            gain.gain.setValueAtTime(0, ctx.currentTime);
            gain.gain.linearRampToValueAtTime(0.05, ctx.currentTime + 0.5);
            gain.gain.exponentialRampToValueAtTime(0.001, ctx.currentTime + 2);
            osc.start(ctx.currentTime);
            osc.stop(ctx.currentTime + 2);
          }
        }, 600);
      };

      const stopBGM = () => {
        if (bgmIntervalRef.current) {
          clearInterval(bgmIntervalRef.current);
          bgmIntervalRef.current = null;
        }
      };

      useEffect(() => {
        if (gameState === 'playing') {
          startBGM();
        } else {
          stopBGM();
        }
        return () => stopBGM();
      }, [gameState, soundEnabled]);

      // --- ส่งข้อมูลเข้า Google Sheets อัตโนมัติเมื่อจบเกม ---
      useEffect(() => {
        if (gameState === 'result') {
          handleSendToGoogleSheet();
        }
      }, [gameState]);

      const callGemini = async (prompt, systemInstruction = "You are a friendly personal finance expert helping Thai teenagers learn financial statements in a fun, easily understandable way.") => {
        const apiKey = ""; // Strict rule: empty string
        const url = `https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash-preview-09-2025:generateContent?key=${apiKey}`;
        
        const payload = {
          contents: [{ parts: [{ text: prompt }] }],
          systemInstruction: { parts: [{ text: systemInstruction }] }
        };

        const maxRetries = 5;
        let delay = 1000;

        for (let i = 0; i < maxRetries; i++) {
          try {
            const response = await fetch(url, {
              method: 'POST',
              headers: { 'Content-Type': 'application/json' },
              body: JSON.stringify(payload)
            });
            if (response.ok) {
              const data = await response.json();
              return data.candidates?.[0]?.content?.parts?.[0]?.text;
            }
          } catch (err) {}
          await new Promise(resolve => setTimeout(resolve, delay));
          delay *= 2;
        }
        throw new Error("ขออภัยค่ะ ระบบ AI เกิดความล่าช้าชั่วคราว กรุณากดลองอีกครั้งนะคะ!");
      };

      const handleSendToGoogleSheet = async () => {
        setSheetLoading(true);
        setSheetSuccess(false);
        setSheetError('');

        const payload = {
          studentId: studentId,
          studentName: studentName,
          studentLastName: studentLastName,
          score: `${score}/${questionsData.length}`,
          percentage: `${Math.round((score / questionsData.length) * 100)}%`,
          timestamp: new Date().toLocaleString('th-TH', { timeZone: 'Asia/Bangkok' })
        };

        try {
          await fetch(GOOGLE_SHEET_URL, {
            method: 'POST',
            mode: 'no-cors',
            headers: {
              'Content-Type': 'application/json'
            },
            body: JSON.stringify(payload)
          });
          setSheetSuccess(true);
        } catch (err) {
          setSheetError('ไม่สามารถเชื่อมต่อไปยังระบบบันทึกคะแนนได้ กรุณาแจ้งอาจารย์ผู้สอน');
        } finally {
          setSheetLoading(false);
        }
      };

      const handleAiDeepDive = async () => {
        playSound('click');
        setAiLoading(true);
        setAiError('');
        setAiResponse('');
        setShowAiModal(true);

        const currentQ = questionsData[currentQuestion];
        const prompt = `
          คำถามวิชาการเงินส่วนบุคคล: "${currentQ.question}"
          คำตอบที่ถูกต้องคือ: "${currentQ.options[currentQ.correct]}"
          คำอธิบายพื้นฐาน: "${currentQ.explanation}"

          กรุณาขยายความคำอธิบายนี้ให้วัยรุ่นหรือเด็กมหาวิทยาลัยเข้าใจง่ายขึ้น โดย:
          1. ยกตัวอย่างสเปกสมมติหรือชีวิตจริงที่เข้าใจง่ายมากๆ (เช่น เปรียบเทียบการสร้างงบการเงินกับการเก็บสถิติตัวละครในเกม, การช้อปปิ้งของฟุ่มเฟือย, หรือการผ่อนไอโฟน)
          2. สรุปเป็นข้อคิดคำเตือนทางการเงินสั้นๆ 1 บรรทัด
          กรุณาเขียนเป็นภาษาไทยที่เป็นกันเอง วัยรุ่น และสร้างสรรค์สุดๆ
        `;

        try {
          const responseText = await callGemini(prompt, "คุณเป็นโค้ชการเงินวัยรุ่นชื่อพี่กิ๊ฟ (Gift) ที่คอยให้ความรู้การเงินส่วนบุคคลเข้าใจง่าย ตลก มีสาระ");
          setAiResponse(responseText);
        } catch (err) {
          setAiError(err.message || 'เกิดข้อผิดพลาดในการเชื่อมต่อ');
        } finally {
          setAiLoading(false);
        }
      };

      const handleFinancialAnalysis = async () => {
        playSound('click');
        setAnalysisLoading(true);
        setAnalysisResult('');

        const prompt = `
          กรุณาช่วยวิเคราะห์สุขภาพทางการเงินจากตัวเลขดังต่อไปนี้:
          - รายได้ต่อเดือน: ${monthlyIncome} บาท
          - รายจ่ายต่อเดือน: ${monthlyExpense} บาท
          - สินทรัพย์ทั้งหมด: ${totalAssets} บาท
          - หนี้สินทั้งหมด: ${totalDebt} บาท

          กรุณาช่วยคำนวณและวิเคราะห์ตามหลักงบการเงินส่วนบุคคล:
          1. ความมั่งคั่งสุทธิ (Net Worth) พร้อมสรุปว่ามีความมั่นคงแค่ไหน
          2. กระแสเงินสดสุทธิ (Surplus/Deficit) ในแต่ละเดือน
          3. วิเคราะห์สัดส่วนหนี้สินต่อสินทรัพย์ (Debt-to-Asset Ratio) เป็นเปอร์เซ็นต์
          4. แนะนำขั้นตอนถัดไป (Action Plan) แบบวัยรุ่นทำตามได้ทันที 3 ข้อเพื่อปรับปรุงสุขภาพการเงินนี้
        `;

        try {
          const resultText = await callGemini(prompt, "คุณเป็นผู้เชี่ยวชาญด้านการวางแผนการเงินส่วนบุคคลระดับมืออาชีพ ที่ใช้ภาษาไทยร่วมสมัย สนุกสนาน และให้คำแนะนำที่ใช้ได้จริง ไม่น่าเบื่อ");
          setAnalysisResult(resultText);
        } catch (err) {
          setAnalysisResult('ไม่สามารถติดต่อ AI เพื่อคำนวณได้ในขณะนี้: ' + err.message);
        } finally {
          setAnalysisLoading(false);
        }
      };

      const handleStartRegister = (e) => {
        e.preventDefault();
        initAudio();
        if (!studentName.trim() || !studentLastName.trim() || !studentId.trim()) {
          setRegError('กรุณากรอกข้อมูลให้ครบถ้วนทุกช่องก่อนเริ่มเกมค่ะ ⚠️');
          playSound('wrong');
          return;
        }
        setRegError('');
        playSound('click');
        setGameState('playing');
        setCurrentQuestion(0);
        setScore(0);
        setIsAnswered(false);
        setSelectedOption(null);
        setAiResponse('');
        setAnalysisResult('');
      };

      const startGame = () => {
        initAudio();
        playSound('click');
        setGameState('playing');
        setCurrentQuestion(0);
        setScore(0);
        setIsAnswered(false);
        setSelectedOption(null);
        setAiResponse('');
        setAnalysisResult('');
      };

      const handleAnswer = (index) => {
        if (isAnswered) return;
        initAudio();
        setSelectedOption(index);
        setIsAnswered(true);
        
        if (index === questionsData[currentQuestion].correct) {
          playSound('correct');
          setScore(score + 1);
        } else {
          playSound('wrong');
        }
      };

      const nextQuestion = () => {
        playSound('click');
        if (currentQuestion + 1 < questionsData.length) {
          setCurrentQuestion(currentQuestion + 1);
          setIsAnswered(false);
          setSelectedOption(null);
          setAiResponse('');
        } else {
          setGameState('result');
        }
      };

      const toggleSound = () => {
        setSoundEnabled(!soundEnabled);
      };

      const q = questionsData[currentQuestion];
      const percentage = Math.round((score / questionsData.length) * 100);
      let message = "";
      if (percentage >= 80) message = "ยอดเยี่ยม! คุณคือเศรษฐีในอนาคต 💰";
      else if (percentage >= 50) message = "เก่งมาก! บริหารเงินได้ดีเลยทีเดียว 👍";
      else message = "ต้องพยายามอีกนิด! เริ่มวางแผนการเงินตั้งแต่วันนี้นะ ✌️";

      return (
        <div className="min-h-screen bg-gradient-to-br from-indigo-900 via-purple-800 to-pink-800 font-sans selection:bg-pink-500 selection:text-white flex flex-col justify-between">
          
          {/* Header */}
          <div className="flex justify-end p-4 z-10">
            {}
            <button 
              onClick={toggleSound}
              className="bg-white/10 hover:bg-white/20 active:scale-95 p-3 rounded-full text-white backdrop-blur-md transition-all border border-white/20 min-w-[48px] min-h-[48px] flex items-center justify-center shadow-lg"
              aria-label="Toggle Sound"
            >
              {soundEnabled ? <Icon name="volume-2" className="w-6 h-6" /> : <Icon name="volume-x" className="w-6 h-6" />}
            </button>
          </div>

          {/* Main Content (Scroll Container for Safe Mobile Flow) */}
          <div className="flex-1 w-full px-4 sm:px-6 md:px-8 py-2 max-w-4xl mx-auto flex flex-col justify-center">
            
            {/* SCREEN 1: Start Screen & Register Form */}
            {gameState === 'start' && (
              <div className="w-full max-w-md mx-auto my-4 p-1 animate-fade-in">
                <div className="w-full bg-white/10 p-6 sm:p-8 rounded-3xl shadow-2xl backdrop-blur-md border border-white/20 transform transition-all">
                  <h1 className="text-3xl sm:text-4xl font-extrabold text-white mb-2 text-center drop-shadow-lg flex items-center justify-center gap-2">
                    Master of Finance 💸
                  </h1>
                  <p className="text-xs sm:text-sm text-indigo-100 mb-6 text-center font-light leading-relaxed">
                    บทที่ 2: เจาะลึกงบการเงินส่วนบุคคล<br/>(กรุณาลงทะเบียนข้อมูลเพื่อบันทึกผลการเข้าเรียน)
                  </p>

                  <form onSubmit={handleStartRegister} className="space-y-4">
                    <div>
                      <label className="block text-white text-xs font-semibold mb-1.5 flex items-center gap-1.5">
                        <Icon name="user" className="w-4 h-4 text-pink-300" /> ชื่อจริง (First Name)
                      </label>
                      <input 
                        type="text" 
                        value={studentName}
                        onChange={(e) => setStudentName(e.target.value)}
                        className="w-full bg-white/20 border border-white/30 text-white rounded-xl p-3 focus:outline-none focus:ring-2 focus:ring-pink-500 placeholder-indigo-200 text-base"
                        placeholder="กรอกชื่อจริงของคุณ"
                        required
                      />
                    </div>

                    <div>
                      <label className="block text-white text-xs font-semibold mb-1.5 flex items-center gap-1.5">
                        <Icon name="user" className="w-4 h-4 text-pink-300" /> นามสกุล (Last Name)
                      </label>
                      <input 
                        type="text" 
                        value={studentLastName}
                        onChange={(e) => setStudentLastName(e.target.value)}
                        className="w-full bg-white/20 border border-white/30 text-white rounded-xl p-3 focus:outline-none focus:ring-2 focus:ring-pink-500 placeholder-indigo-200 text-base"
                        placeholder="กรอกนามสกุลของคุณ"
                        required
                      />
                    </div>

                    <div>
                      <label className="block text-white text-xs font-semibold mb-1.5 flex items-center gap-1.5">
                        <Icon name="hash" className="w-4 h-4 text-pink-300" /> รหัสนักศึกษา (Student ID)
                      </label>
                      <input 
                        type="text" 
                        inputMode="numeric"
                        value={studentId}
                        onChange={(e) => setStudentId(e.target.value)}
                        className="w-full bg-white/20 border border-white/30 text-white rounded-xl p-3 focus:outline-none focus:ring-2 focus:ring-pink-500 placeholder-indigo-200 text-base"
                        placeholder="เช่น 66XXXXXX"
                        required
                      />
                    </div>

                    {regError && (
                      <p className="text-rose-300 text-xs sm:text-sm font-semibold text-center mt-2 animate-pulse">{regError}</p>
                    )}

                    <button 
                      type="submit"
                      className="flex items-center justify-center w-full bg-gradient-to-r from-pink-500 to-orange-400 hover:from-pink-600 hover:to-orange-500 text-white font-bold py-3.5 px-6 rounded-full shadow-xl transition-all duration-300 transform active:scale-95 mt-6 min-h-[48px] text-base"
                    >
                      <Icon name="play" className="mr-2" /> ลงทะเบียน & เริ่มเล่นเกมส์!
                    </button>
                  </form>
                </div>
              </div>
            )}

            {/* SCREEN 2: Gameplay screen */}
            {gameState === 'playing' && (
              <div className="flex flex-col w-full my-2 animate-fade-in">
                
                {/* Score & Student Header */}
                <div className="flex flex-col sm:flex-row justify-between items-center mb-4 sm:mb-6 gap-2 text-white font-semibold w-full">
                  <div className="flex items-center gap-2 bg-white/10 px-4 py-2 rounded-full backdrop-blur-sm text-xs sm:text-sm w-full sm:w-auto justify-center sm:justify-start">
                    <Icon name="user" className="w-4 h-4 text-pink-300" />
                    <span className="truncate">{studentName} {studentLastName} ({studentId})</span>
                  </div>
                  <div className="flex gap-2 w-full sm:w-auto justify-center sm:justify-end">
                    <span className="bg-white/10 px-3.5 py-1.5 rounded-full backdrop-blur-sm text-xs sm:text-sm">
                      คำถาม {currentQuestion + 1} / {questionsData.length}
                    </span>
                    <span className="bg-white/10 px-3.5 py-1.5 rounded-full backdrop-blur-sm text-xs sm:text-sm">
                      คะแนน: {score}
                    </span>
                  </div>
                </div>

                {/* Question Block */}
                <div className="bg-white/95 rounded-2xl p-5 sm:p-6 shadow-xl mb-4 sm:mb-6 transform transition-all border border-indigo-100">
                  <h2 className="text-lg sm:text-xl md:text-2xl font-bold text-gray-800 leading-relaxed">
                    {q?.question}
                  </h2>
                </div>

                {/* Answers Options Grid */}
                <div className="grid grid-cols-1 md:grid-cols-2 gap-3 mb-4 sm:mb-6">
                  {q?.options.map((option, index) => {
                    let btnClass = "bg-white/85 text-gray-800 hover:bg-indigo-50 border-2 border-transparent active:scale-[0.98]";
                    if (isAnswered) {
                      if (index === q.correct) {
                        btnClass = "bg-green-500 text-white border-green-600 shadow-[0_0_15px_rgba(34,197,94,0.4)]";
                      } else if (index === selectedOption) {
                        btnClass = "bg-red-500 text-white border-red-600";
                      } else {
                        btnClass = "bg-white/50 text-gray-400 opacity-60";
                      }
                    }

                    return (
                      <button
                        key={index}
                        onClick={() => handleAnswer(index)}
                        disabled={isAnswered}
                        className={`p-3.5 sm:p-4 rounded-xl text-left text-sm sm:text-base font-medium transition-all duration-200 flex items-center justify-between min-h-[50px] sm:min-h-[60px] cursor-pointer shadow-sm ${btnClass}`}
                      >
                        <span className="pr-2">{option}</span>
                        {isAnswered && index === q.correct && <Icon name="check-circle" className="text-white ml-2 flex-shrink-0" />}
                        {isAnswered && index === selectedOption && index !== q.correct && <Icon name="x-circle" className="text-white ml-2 flex-shrink-0" />}
                      </button>
                    );
                  })}
                </div>

                {/* Feedback Explain Card */}
                {isAnswered && (
                  <div className="bg-indigo-900/90 backdrop-blur-md rounded-2xl p-5 text-white mb-6 border-l-4 border-pink-500 animate-fade-in-up shadow-lg">
                    <div className="flex flex-col sm:flex-row justify-between items-start sm:items-center gap-3 mb-3">
                      <h3 className="font-bold flex items-center text-pink-300 text-sm sm:text-base">
                        <Icon name="book-open" className="mr-2 w-5 h-5" /> คำอธิบายจากบทเรียน
                      </h3>
                      
                      <button
                        onClick={handleAiDeepDive}
                        className="flex items-center gap-1.5 bg-gradient-to-r from-pink-500 to-indigo-500 hover:from-pink-600 hover:to-indigo-600 text-white text-xs font-bold py-2 px-4 rounded-full shadow-md transition-all transform active:scale-95 min-h-[40px] sm:min-h-0"
                      >
                        <Icon name="sparkles" className="animate-pulse w-3.5 h-3.5" />
                        <span>✨ ถาม AI เจาะลึกหัวข้อนี้</span>
                      </button>
                    </div>
                    <p className="leading-relaxed text-xs sm:text-sm text-slate-100 font-light">{q?.explanation}</p>
                  </div>
                )}

                {/* Action button for next step */}
                {isAnswered && (
                  <button
                    onClick={nextQuestion}
                    className="bg-gradient-to-r from-blue-500 to-indigo-600 hover:from-blue-600 hover:to-indigo-700 text-white font-bold py-3.5 px-8 rounded-full shadow-lg transition-all mx-auto block w-full sm:w-1/2 text-center text-base min-h-[48px] active:scale-95"
                  >
                    {currentQuestion + 1 === questionsData.length ? 'ดูผลคะแนนและสรุป' : 'คำถามถัดไป'}
                  </button>
                )}
              </div>
            )}

            {/* SCREEN 3: Result & Summary screen */}
            {gameState === 'result' && (
              <div className="flex flex-col w-full my-4 pb-12 animate-fade-in">
                
                {/* SCORE CARD */}
                <div className="bg-white/10 backdrop-blur-lg rounded-3xl p-6 sm:p-8 text-center text-white border border-white/20 shadow-2xl mb-6">
                  <Icon name="award" className="mx-auto mb-4 text-yellow-300 animate-bounce w-14 h-14" />
                  <h2 className="text-2xl sm:text-3xl font-bold mb-2">จบการทดสอบแล้ว!</h2>
                  
                  <div className="bg-white/10 max-w-xs mx-auto p-3 rounded-2xl border border-white/10 mb-4 text-xs sm:text-sm">
                    <p className="font-semibold text-pink-300 text-xs">ผู้เข้าเรียน:</p>
                    <p className="text-base font-bold truncate">{studentId}</p>
                    <p className="text-xs text-indigo-100 truncate">{studentName} {studentLastName}</p>
                  </div>
                  
                  <p className="text-4xl sm:text-5xl font-extrabold text-transparent bg-clip-text bg-gradient-to-r from-yellow-300 to-orange-400 my-4">
                    {score} / {questionsData.length} คะแนน
                  </p>
                  <p className="text-xs sm:text-sm font-semibold bg-white/10 py-1.5 px-3 rounded-full inline-block mb-4 text-indigo-200">
                    คิดเป็นร้อยละ {percentage}%
                  </p>
                  
                  <p className="text-base sm:text-lg mb-6 font-medium leading-relaxed">{message}</p>
                  
                  <div className="flex justify-center gap-3">
                    <button 
                      onClick={startGame}
                      className="inline-flex items-center justify-center bg-white text-indigo-900 font-bold py-2.5 px-6 rounded-full hover:bg-gray-100 active:scale-95 transition-all shadow-md text-sm min-h-[48px]"
                    >
                      <Icon name="rotate-ccw" className="mr-2 w-4 h-4 text-indigo-900" /> ทำแบบทดสอบใหม่
                    </button>
                  </div>
                </div>

                {/* GOOGLE SHEETS LIVE DATA FEEDBACK */}
                <div className="bg-gradient-to-br from-emerald-950 to-teal-950/90 backdrop-blur-md border border-emerald-500/30 rounded-3xl p-5 sm:p-6 shadow-2xl mb-6 text-white animate-fade-in-up">
                  <div className="flex items-center gap-2.5 mb-3">
                    <Icon name="file-spreadsheet" className="text-emerald-400 w-6 h-6 flex-shrink-0" />
                    <h3 className="text-lg sm:text-xl font-extrabold text-emerald-400">
                      สถานะการบันทึกคะแนน
                    </h3>
                  </div>
                  
                  <div className="bg-slate-900/60 rounded-xl p-4 border border-white/10 mt-3 text-xs sm:text-sm">
                    {sheetLoading ? (
                      <div className="flex items-center gap-3 text-emerald-300">
                        <Icon name="loader" className="animate-spin text-emerald-300 w-5 h-5 flex-shrink-0" />
                        <span className="font-semibold">กำลังเชื่อมโยงคลาวด์และส่งรายงานแบบเรียลไทม์...</span>
                      </div>
                    ) : sheetSuccess ? (
                      <div className="flex flex-col gap-1.5 text-emerald-300">
                        <div className="flex items-center gap-2">
                          <Icon name="check-circle" className="text-emerald-400 w-5 h-5 flex-shrink-0" />
                          <span className="font-bold text-base">ส่งและบันทึกคะแนนสำเร็จ! 🎉</span>
                        </div>
                        <p className="text-xs opacity-85 ml-7">คะแนนของคุณถูกบันทึกในฐานระบบวิชาการเรียนของอาจารย์แล้วเรียบร้อย</p>
                      </div>
                    ) : sheetError ? (
                      <div className="flex flex-col gap-2 text-rose-300">
                        <div className="flex items-center gap-2">
                          <Icon name="x-circle" className="text-rose-400 w-5 h-5 flex-shrink-0" />
                          <span className="font-bold text-base">เกิดข้อผิดพลาดในการส่งข้อมูล</span>
                        </div>
                        <p className="text-xs opacity-85 ml-7">{sheetError}</p>
                        <button 
                          onClick={handleSendToGoogleSheet}
                          className="mt-1 ml-7 bg-rose-600 hover:bg-rose-700 text-white font-bold text-xs py-2 px-4 rounded-full w-max transition-colors min-h-[40px] flex items-center"
                        >
                          ลองส่งใหม่อีกครั้ง
                        </button>
                      </div>
                    ) : null}
                  </div>
                </div>

                {/* AI SIMULATION & RECOMMENDATION ENGINE */}
                <div className="bg-indigo-950/85 backdrop-blur-md border border-pink-500/30 rounded-3xl p-5 sm:p-6 shadow-2xl mb-6 text-white animate-fade-in-up">
                  <div className="flex items-center gap-2 mb-3 text-pink-400">
                    <Icon name="sparkles" className="animate-pulse w-6 h-6 flex-shrink-0" />
                    <h3 className="text-lg sm:text-xl font-extrabold">
                      ✨ จำลองวางแผนการเงินกับ AI
                    </h3>
                  </div>
                  <p className="text-slate-300 text-xs sm:text-sm mb-5 font-light leading-relaxed">
                    ลองกรอกรายได้และทรัพย์สินจำลองของคุณด้านล่าง เพื่อให้ AI วิเคราะห์สถิติตามหลัการของ 'บทที่ 2: งบการเงินส่วนบุคคล' และออกแบบแผนพัฒนาการเงินเฉพาะตัวคุณ!
                  </p>

                  <div className="grid grid-cols-1 sm:grid-cols-2 gap-3.5 mb-5 text-gray-800">
                    <div>
                      <label className="block text-slate-300 text-xs font-semibold mb-1">รายได้ต่อเดือน (บาท)</label>
                      <input 
                        type="text" 
                        inputMode="numeric"
                        value={monthlyIncome} 
                        onChange={(e) => setMonthlyIncome(e.target.value)} 
                        className="w-full bg-slate-900 border border-slate-700 text-white rounded-xl p-2.5 focus:outline-none focus:ring-2 focus:ring-pink-500 text-base"
                        placeholder="เช่น 30000"
                      />
                    </div>
                    <div>
                      <label className="block text-slate-300 text-xs font-semibold mb-1">รายจ่ายต่อเดือน (บาท)</label>
                      <input 
                        type="text" 
                        inputMode="numeric"
                        value={monthlyExpense} 
                        onChange={(e) => setMonthlyExpense(e.target.value)} 
                        className="w-full bg-slate-900 border border-slate-700 text-white rounded-xl p-2.5 focus:outline-none focus:ring-2 focus:ring-pink-500 text-base"
                        placeholder="เช่น 20000"
                      />
                    </div>
                    <div>
                      <label className="block text-slate-300 text-xs font-semibold mb-1">มูลค่าสินทรัพย์ทั้งหมด (บาท)</label>
                      <input 
                        type="text" 
                        inputMode="numeric"
                        value={totalAssets} 
                        onChange={(e) => setTotalAssets(e.target.value)} 
                        className="w-full bg-slate-900 border border-slate-700 text-white rounded-xl p-2.5 focus:outline-none focus:ring-2 focus:ring-pink-500 text-base"
                        placeholder="เช่น 150000"
                      />
                    </div>
                    <div>
                      <label className="block text-slate-300 text-xs font-semibold mb-1">หนี้สินทั้งหมดที่มี (บาท)</label>
                      <input 
                        type="text" 
                        inputMode="numeric"
                        value={totalDebt} 
                        onChange={(e) => setTotalDebt(e.target.value)} 
                        className="w-full bg-slate-900 border border-slate-700 text-white rounded-xl p-2.5 focus:outline-none focus:ring-2 focus:ring-pink-500 text-base"
                        placeholder="เช่น 50000"
                      />
                    </div>
                  </div>

                  <button
                    onClick={handleFinancialAnalysis}
                    disabled={analysisLoading}
                    className="w-full bg-gradient-to-r from-pink-500 via-purple-600 to-indigo-500 hover:from-pink-600 hover:to-indigo-600 text-white font-extrabold py-3 px-6 rounded-full shadow-lg transition-all transform active:scale-95 flex items-center justify-center gap-2 min-h-[48px] text-sm sm:text-base"
                  >
                    {analysisLoading ? (
                      <>
                        <Icon name="loader" className="animate-spin w-5 h-5" />
                        <span>กำลังประมวลผลระบบแผนการเงิน...</span>
                      </>
                    ) : (
                      <>
                        <Icon name="sparkles" className="animate-pulse w-5 h-5" />
                        <span>✨ ให้ AI วิเคราะห์แผนการเงิน</span>
                      </>
                    )}
                  </button>

                  {analysisResult && (
                    <div className="mt-5 bg-slate-900/80 rounded-2xl p-5 border border-pink-500/30 text-slate-200 whitespace-pre-line leading-relaxed text-xs sm:text-sm animate-fade-in-up shadow-inner font-light">
                      <h4 className="text-pink-400 font-bold mb-3 flex items-center gap-1.5 text-sm sm:text-base">
                        <Icon name="brain" className="w-5 h-5 text-pink-400" /> รายงานสุขภาพการเงินจาก Gemini AI
                      </h4>
                      {analysisResult}
                    </div>
                  )}
                </div>

                {/* TEXT-BASED LESSON SUMMARY CARD */}
                <div className="bg-white rounded-3xl p-5 sm:p-7 shadow-2xl text-gray-800 text-left border border-indigo-100">
                  <h3 className="text-lg sm:text-xl font-extrabold text-indigo-700 mb-5 border-b border-indigo-100 pb-3 flex items-center gap-2">
                    <Icon name="book-open" className="text-indigo-600 w-5 h-5 flex-shrink-0" /> สรุปความรู้: บทที่ 2 งบการเงินส่วนบุคคล
                  </h3>
                  
                  <div className="space-y-5 text-xs sm:text-sm">
                    <div>
                      <h4 className="font-bold text-sm sm:text-base text-pink-600 flex items-center">
                        <span className="bg-pink-100 text-pink-600 w-6 h-6 rounded-lg mr-2 flex items-center justify-center font-bold text-xs flex-shrink-0">1</span> 
                        หัวใจของการทำงบการเงิน
                      </h4>
                      <p className="mt-1.5 text-gray-600 pl-8 leading-relaxed font-light">
                        ทำเพื่อให้เรา <strong>"รู้สถานะของตัวเอง"</strong> เป็นเหมือน GPS นำทางให้เรารู้ว่าตอนนี้มีเงินเท่าไหร่ เป็นหนี้เท่าไหร่ เพื่อใช้วางแผนแก้ไขและพัฒนาไปสู่เป้าหมายทางการเงินได้ถูกต้อง
                      </p>
                    </div>

                    <div>
                      <h4 className="font-bold text-sm sm:text-base text-blue-600 flex items-center">
                        <span className="bg-blue-100 text-blue-600 w-6 h-6 rounded-lg mr-2 flex items-center justify-center font-bold text-xs flex-shrink-0">2</span> 
                        งบแสดงฐานะการเงิน (ภาพนิ่งความมั่งคั่ง)
                      </h4>
                      <p className="mt-1.5 text-gray-600 pl-8 leading-relaxed font-light">
                        บอกว่า "ณ วันนี้" เรามีค่าแค่ไหน สมการคือ <strong>สินทรัพย์ = หนี้สิน + ความมั่งคั่งสุทธิ</strong><br/>
                        • <strong>สินทรัพย์:</strong> ต้องบันทึกด้วย "ราคาตลาดปัจจุบัน" (Market Value)<br/>
                        • <strong>สภาพคล่อง:</strong> เงินสดและเงินฝากมีสภาพคล่องสูงสุด เปลี่ยนเป็นของได้ทันที<br/>
                        • <strong>อันตราย:</strong> ถ้าหนี้สิน &gt; สินทรัพย์ = ความมั่งคั่งติดลบ เรียกว่าล้มละลาย (Insolvency)
                      </p>
                    </div>

                    <div>
                      <h4 className="font-bold text-sm sm:text-base text-green-600 flex items-center">
                        <span className="bg-green-100 text-green-600 w-6 h-6 rounded-lg mr-2 flex items-center justify-center font-bold text-xs flex-shrink-0">3</span> 
                        งบกระแสเงินสด (วิดีโอพฤติกรรม)
                      </h4>
                      <p className="mt-1.5 text-gray-600 pl-8 leading-relaxed font-light">
                        บอกว่า "ในช่วงเวลาหนึ่ง" เรามีนิสัยใช้เงินอย่างไร<br/>
                        • <strong>รับ (Inflow):</strong> เงินเดือน โบนัส<br/>
                        • <strong>จ่ายคงที่ (Fixed Outflow):</strong> ค่าผ่อนบ้าน ผ่อนรถ (เป็นรายจ่ายที่ลดยากมาก)<br/>
                        • <strong>จ่ายผันแปร (Variable Outflow):</strong> ค่าอาหาร ท่องเที่ยว (ควบคุมและลดได้ง่าย)<br/>
                        ถ้ารายจ่าย &gt; รายรับ = <strong>เงินสดขาดมือ (Cash Deficit)</strong>
                      </p>
                    </div>

                    <div className="bg-indigo-50 border-l-4 border-indigo-500 p-4 rounded-r-lg mt-6">
                      <h4 className="font-bold text-indigo-900 text-sm sm:text-base">💡 กฎเหล็กสู่ความรวย: "Pay Yourself First"</h4>
                      <p className="text-indigo-800 mt-1 font-light text-xs sm:text-sm leading-relaxed">
                        จง <strong>"ออมและลงทุน" ก่อน</strong> ที่จะนำเงินไปใช้จ่ายเสมอ ทันทีที่เงินเดือนออก หักเข้าบัญชีเงินออมเลย! นี่คือเคล็ดลับพื้นฐานที่สุดของคนรวย
                      </p>
                    </div>
                  </div>
                </div>
              </div>
            )}
          </div>

          {/* SCREEN 4: AI Explanation Modal Overlay */}
          {showAiModal && (
            <div className="fixed inset-0 bg-black/80 backdrop-blur-md flex items-center justify-center p-4 z-50 animate-fade-in">
              <div className="bg-gradient-to-br from-slate-950 to-indigo-950 rounded-3xl p-5 sm:p-6 max-w-md w-full border border-pink-500/30 max-h-[85vh] overflow-y-auto flex flex-col shadow-2xl">
                
                {/* Modal Title Header */}
                <div className="flex justify-between items-center border-b border-white/10 pb-3 mb-4 flex-shrink-0">
                  <div className="flex items-center gap-2 text-pink-400 font-bold text-sm sm:text-base">
                    <Icon name="brain" className="text-pink-400 w-5 h-5 animate-pulse" />
                    <span>✨ คำอธิบายพิเศษโดย AI</span>
                  </div>
                  <button 
                    onClick={() => setShowAiModal(false)}
                    className="text-gray-400 hover:text-white font-bold text-xl min-w-[36px] min-h-[36px] flex items-center justify-center active:scale-90"
                    aria-label="Close Modal"
                  >
                    ✕
                  </button>
                </div>

                {/* Modal Dynamic Message Body */}
                <div className="flex-1 overflow-y-auto pr-1">
                  {aiLoading ? (
                    <div className="flex flex-col items-center justify-center py-12 text-gray-300">
                      <Icon name="loader" className="animate-spin text-pink-500 mb-4 w-10 h-10" />
                      <p className="animate-pulse text-xs sm:text-sm text-center">กำลังประมวลผลคำอธิบายสุดล้ำจาก Gemini...</p>
                    </div>
                  ) : aiError ? (
                    <div className="bg-red-900/40 p-4 rounded-xl text-red-200 border border-red-500/50 text-xs sm:text-sm">
                      <p>{aiError}</p>
                      <button 
                        onClick={handleAiDeepDive}
                        className="mt-3 bg-red-600 hover:bg-red-700 text-white py-2 px-4 rounded-lg font-bold text-xs min-h-[40px] flex items-center justify-center active:scale-95"
                      >
                        ลองใหม่อีกครั้ง
                      </button>
                    </div>
                  ) : (
                    <div className="text-slate-100 space-y-4 text-xs sm:text-sm leading-relaxed whitespace-pre-line font-light">
                      {aiResponse}
                    </div>
                  )}
                </div>

                {/* Modal Footer Controls */}
                <div className="mt-5 border-t border-white/10 pt-4 flex justify-end flex-shrink-0">
                  <button
                    onClick={() => setShowAiModal(false)}
                    className="bg-pink-500 hover:bg-pink-600 text-white font-bold py-2.5 px-6 rounded-full text-xs sm:text-sm transition-colors active:scale-95 min-h-[40px]"
                  >
                    เข้าใจแล้ว! ไปเล่นต่อ
                  </button>
                </div>
              </div>
            </div>
          )}
        </div>
      );
    }

    const container = document.getElementById('root');
    const root = ReactDOM.createRoot(container);
    root.render(<App />);
  </script>
</body>
</html>
