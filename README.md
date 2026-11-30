
<!DOCTYPE html>
<html lang="th">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>TOOTH CHECK | ดูแลสุขภาพฟัน</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    scroll-behavior: smooth;
}

body {
    font-family: Arial, sans-serif;
    background: #f5fbff;
    color: #24445b;
}

header {
    background: white;
    padding: 20px 8%;
    display: flex;
    justify-content: space-between;
    align-items: center;
    flex-wrap: wrap;
    gap: 15px;
    box-shadow: 0 2px 12px #dceaf3;
}

.logo {
    font-size: 23px;
    font-weight: bold;
    color: #299bd0;
}

nav a {
    text-decoration: none;
    color: #42677d;
    margin-left: 18px;
    font-size: 14px;
}

nav a:hover {
    color: #169bd7;
}

.hero {
    min-height: 430px;
    padding: 70px 10%;
    display: flex;
    justify-content: space-between;
    align-items: center;
    gap: 30px;
    background: linear-gradient(120deg, #dff4ff, #f5fbff);
}

.hero-content {
    max-width: 550px;
}

.tag {
    color: #299bd0;
    letter-spacing: 2px;
    font-size: 12px;
    font-weight: bold;
    margin-bottom: 15px;
}

.hero h1 {
    font-size: 42px;
    color: #176b99;
    margin-bottom: 20px;
}

.hero p {
    line-height: 1.8;
    margin-bottom: 25px;
}

.hero-image {
    font-size: 150px;
    background: white;
    width: 230px;
    height: 230px;
    display: flex;
    justify-content: center;
    align-items: center;
    border-radius: 50%;
    box-shadow: 0 10px 30px #c9e6f5;
}

.main-button {
    display: inline-block;
    background: #269ed3;
    color: white;
    padding: 13px 25px;
    border-radius: 30px;
    text-decoration: none;
}

.main-button:hover {
    background: #167cae;
}

.check-section,
.knowledge-section {
    padding: 70px 8%;
    text-align: center;
}

h2 {
    color: #176b99;
    font-size: 30px;
    margin-bottom: 15px;
}

.symptom-container,
.knowledge-container {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 20px;
    margin-top: 35px;
}

.symptom-card,
.knowledge-card {
    background: white;
    border: 1px solid #e1f0f8;
    border-radius: 18px;
    padding: 25px 15px;
    box-shadow: 0 5px 18px #dcecf4;
}

.symptom-card {
    cursor: pointer;
    color: #24445b;
    font-family: inherit;
    transition: 0.3s;
}

.symptom-card:hover {
    transform: translateY(-5px);
    border-color: #299bd0;
}

.symptom-card span,
.knowledge-card span {
    font-size: 40px;
}

.symptom-card h3,
.knowledge-card h3 {
    margin: 15px 0 10px;
    color: #258bb8;
}

.symptom-card p,
.knowledge-card p {
    font-size: 14px;
    line-height: 1.7;
}

.result-box {
    display: none;
    background: white;
    padding: 25px;
    margin: 30px auto 0;
    max-width: 750px;
    border-radius: 15px;
    text-align: left;
    line-height: 1.9;
    border-left: 5px solid #299bd0;
}

.result-box h3 {
    color: #167cae;
    margin-bottom: 10px;
}

.notice {
    margin-top: 20px;
    color: #718b9a;
    font-size: 13px;
    line-height: 1.7;
}

.knowledge-section {
    background: #e8f7ff;
}

.knowledge-container {
    grid-template-columns: repeat(3, 1fr);
}

.contact-section {
    text-align: center;
    padding: 65px 10%;
    line-height: 2;
}

.slogan {
    color: #299bd0;
    font-weight: bold;
    margin-top: 15px;
}

footer {
    background: #176b99;
    color: white;
    text-align: center;
    padding: 20px;
    font-size: 13px;
}

@media (max-width: 700px) {
    header {
        flex-direction: column;
    }

    nav {
        text-align: center;
        line-height: 2.5;
    }

    nav a {
        margin: 0 7px;
    }

    .hero {
        flex-direction: column;
        text-align: center;
    }

    .hero h1 {
        font-size: 32px;
    }

    .hero-image {
        width: 170px;
        height: 170px;
        font-size: 100px;
    }

    .symptom-container,
    .knowledge-container {
        grid-template-columns: 1fr;
    }
}
</style>
</head>

<body>

<header>
    <div class="logo">🦷 TOOTH CHECK</div>
    <nav>
        <a href="#home">หน้าแรก</a>
        <a href="#check">ตรวจสอบอาการ</a>
        <a href="#knowledge">ความรู้เกี่ยวกับฟัน</a>
        <a href="#contact">ติดต่อ</a>
    </nav>
</header>

<section class="hero" id="home">
    <div class="hero-content">
        <p class="tag">YOUR DENTAL HEALTH MATTERS</p>
        <h1>รู้ทันอาการฟัน<br>ดูแลได้อย่างถูกวิธี</h1>
        <p>
            ยินดีต้อนรับสู่ TOOTH CHECK
            เว็บไซต์ให้ความรู้เกี่ยวกับปัญหาสุขภาพฟัน
            พร้อมคำแนะนำเบื้องต้นในการดูแลช่องปาก
        </p>
        <a href="#check" class="main-button">เริ่มตรวจสอบอาการ</a>
    </div>

    <div class="hero-image">🦷</div>
</section>

<section class="check-section" id="check">
    <h2>ตรวจสอบอาการของคุณ</h2>
    <p>เลือกอาการที่กำลังพบ เพื่อดูข้อมูลและคำแนะนำเบื้องต้น</p>

    <div class="symptom-container">

        <button class="symptom-card" onclick="showResult('pain')">
            <span>🤕</span>
            <h3>ปวดฟัน</h3>
            <p>มีอาการปวดหรือเจ็บบริเวณฟัน</p>
        </button>

        <button class="symptom-card" onclick="showResult('sensitive')">
            <span>🥶</span>
            <h3>เสียวฟัน</h3>
            <p>เสียวฟันเมื่อกินของร้อนหรือเย็น</p>
        </button>

        <button class="symptom-card" onclick="showResult('gum')">
            <span>🩷</span>
            <h3>เหงือกบวม</h3>
            <p>เหงือกมีอาการบวมหรืออักเสบ</p>
        </button>

        <button class="symptom-card" onclick="showResult('blood')">
            <span>🩸</span>
            <h3>เลือดออกตามไรฟัน</h3>
            <p>มีเลือดออกขณะแปรงฟัน</p>
        </button>

    </div>

    <div id="result" class="result-box">
        <p>เลือกอาการด้านบนเพื่อดูข้อมูล</p>
    </div>

    <p class="notice">
        หมายเหตุ: ข้อมูลนี้เป็นคำแนะนำเบื้องต้น
        ไม่สามารถใช้วินิจฉัยโรคแทนทันตแพทย์ได้
    </p>
</section>

<section class="knowledge-section" id="knowledge">
    <h2>ความรู้เกี่ยวกับสุขภาพฟัน</h2>
    <p>วิธีดูแลสุขภาพช่องปากให้แข็งแรงในทุกวัน</p>

    <div class="knowledge-container">

        <div class="knowledge-card">
            <span>🪥</span>
            <h3>แปรงฟันให้ถูกวิธี</h3>
            <p>แปรงฟันอย่างน้อยวันละ 2 ครั้ง ครั้งละประมาณ 2 นาที</p>
        </div>

        <div class="knowledge-card">
            <span>🧵</span>
            <h3>ใช้ไหมขัดฟัน</h3>
            <p>ทำความสะอาดบริเวณซอกฟันที่แปรงสีฟันเข้าไม่ถึง</p>
        </div>

        <div class="knowledge-card">
            <span>🥛</span>
            <h3>ลดอาหารที่มีน้ำตาล</h3>
            <p>ลดการกินขนมและเครื่องดื่มที่มีน้ำตาลบ่อย ๆ</p>
        </div>

    </div>
</section>

<section class="contact-section" id="contact">
    <h2>ใส่ใจสุขภาพฟันของคุณ</h2>
    <p>
        อย่าละเลยอาการผิดปกติของฟันและช่องปาก
        ควรเข้ารับการตรวจจากทันตแพทย์อย่างเหมาะสม
    </p>
    <p class="slogan">Your Smile, Our Care.</p>
</section>

<footer>
    <p>© 2026 TOOTH CHECK | เว็บไซต์ให้ความรู้เกี่ยวกับสุขภาพฟัน</p>
</footer>

<script>
const symptoms = {
    pain: {
        title: "อาการปวดฟัน",
        cause: "อาจเกิดจากฟันผุ ฟันร้าว หรือปัญหาเกี่ยวกับเหงือก",
        advice: "หลีกเลี่ยงอาหารที่กระตุ้นอาการ และควรพบทันตแพทย์เพื่อตรวจหาสาเหตุ โดยเฉพาะเมื่อปวดมากหรือปวดต่อเนื่อง"
    },

    sensitive: {
        title: "อาการเสียวฟัน",
        cause: "อาจเกิดจากเคลือบฟันสึก เหงือกร่น หรือฟันผุ",
        advice: "ใช้แปรงสีฟันขนนุ่มและยาสีฟันที่ช่วยลดอาการเสียวฟัน หากมีอาการบ่อยหรือไม่ดีขึ้นควรพบทันตแพทย์"
    },

    gum: {
        title: "อาการเหงือกบวม",
        cause: "อาจเกิดจากคราบแบคทีเรียสะสมหรือเหงือกอักเสบ",
        advice: "รักษาความสะอาดช่องปากอย่างอ่อนโยน หากมีอาการบวมมาก มีหนอง หรือมีไข้ ควรรีบพบทันตแพทย์"
    },

    blood: {
        title: "อาการเลือดออกตามไรฟัน",
        cause: "อาจเกิดจากเหงือกอักเสบหรือการแปรงฟันแรงเกินไป",
        advice: "ใช้แปรงขนนุ่มและทำความสะอาดซอกฟันอย่างถูกวิธี หากมีเลือดออกซ้ำ ๆ ควรเข้ารับการตรวจจากทันตแพทย์"
    }
};

function showResult(type) {
    const result = document.getElementById("result");
    const symptom = symptoms[type];

    if (!symptom) return;

    result.innerHTML = `
        <h3>${symptom.title}</h3>
        <p><strong>สาเหตุที่เป็นไปได้:</strong></p>
        <p>${symptom.cause}</p>
        <br>
        <p><strong>คำแนะนำเบื้องต้น:</strong></p>
        <p>${symptom.advice}</p>
    `;

    result.style.display = "block";

    result.scrollIntoView({
        behavior: "smooth",
        block: "center"
    });
}
</script>

</body>
</html>


