<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="theme-color" content="#06172d">
<title>زكريا بدر بحرية | الهندسة البحرية</title>

<style>
:root{
 --navy:#06172d;
 --blue:#0c2948;
 --blue2:#123b60;
 --gold:#d9ad50;
 --light:#e9edf3;
 --muted:#b9c6d5;
 --line:rgba(217,173,80,.48);
}

*{box-sizing:border-box}
html{scroll-behavior:smooth}

body{
 margin:0;
 font-family:Arial,Tahoma,sans-serif;
 background:var(--navy);
 color:var(--light);
 line-height:1.9;
}

header{
 text-align:center;
 padding:25px 14px 20px;
 background:linear-gradient(125deg,#04101f,#0c2948 65%,#123b60);
 border-bottom:2px solid var(--gold);
}

header h1{
 margin:0;
 color:var(--gold);
 font-size:clamp(23px,5vw,34px);
}

header .english{
 margin:2px 0 0;
 color:#fff;
 letter-spacing:3px;
 font-size:12px;
}

header .subtitle{
 margin:8px 0 0;
 color:var(--muted);
 font-size:13px;
}

nav{
 position:sticky;
 top:0;
 z-index:10;
 display:flex;
 justify-content:center;
 flex-wrap:wrap;
 gap:8px;
 padding:11px 8px;
 background:rgba(5,20,37,.97);
 border-bottom:1px solid var(--line);
 backdrop-filter:blur(8px);
}

button,.btn{
 background:var(--blue2);
 color:white;
 border:1px solid var(--gold);
 border-radius:8px;
 padding:10px 16px;
 cursor:pointer;
 font-size:14px;
 text-decoration:none;
 display:inline-block;
 font-family:inherit;
}

button:hover,.btn:hover{
 background:var(--gold);
 color:var(--navy);
}

.hero{
 width:100%;
 height:clamp(230px,48vw,460px);
 background-image:
 linear-gradient(180deg,rgba(6,23,45,.02),rgba(6,23,45,.16)),
 url("https://raw.githubusercontent.com/zakaria-mariners/zakaria-marine/8dfe1a8e4788030901ba1d7d6e6124ca1bdddfbc/file_00000000d0988210a6244be320905af9.png");
 background-position:center;
 background-size:contain;
 background-repeat:no-repeat;
 background-color:var(--navy);
}

.hero-text{
 text-align:center;
 padding:23px 15px 26px;
 background:linear-gradient(120deg,#0c2948,#06172d);
 border-bottom:1px solid var(--gold);
}

.hero-text h2{
 color:var(--gold);
 font-size:clamp(22px,4vw,29px);
 margin:0 0 7px;
}

.hero-text p{
 max-width:760px;
 margin:0 auto 15px;
 color:var(--light);
}

main{
 max-width:1100px;
 margin:auto;
 padding:25px 15px 45px;
}

.section-title{
 color:var(--gold);
 text-align:center;
 margin:10px 0 24px;
 font-size:24px;
}

.cards{
 display:grid;
 grid-template-columns:repeat(auto-fit,minmax(210px,1fr));
 gap:15px;
}

.card{
 background:linear-gradient(145deg,#102d4b,#091d34);
 border:1px solid var(--line);
 border-radius:13px;
 padding:19px;
 text-align:center;
 cursor:pointer;
 transition:transform .2s,border-color .2s;
 min-height:112px;
 display:flex;
 flex-direction:column;
 justify-content:center;
}

.card:hover{
 transform:translateY(-4px);
 border-color:var(--gold);
 background:#163b5d;
}

.card h3{
 color:var(--gold);
 margin:0 0 5px;
 font-size:18px;
}

.card p{
 color:var(--muted);
 margin:0;
 font-size:13px;
 direction:ltr;
}

.page{display:none}
.page.active{display:block}

.page-heading{
 color:var(--gold);
 border-bottom:1px solid var(--line);
 padding-bottom:10px;
}

.lesson-list{
 display:grid;
 gap:11px;
}

.lesson-item{
 display:block;
 width:100%;
 text-align:right;
 padding:14px 16px;
 background:#102d4b;
 color:#fff;
 border:1px solid var(--line);
 border-radius:9px;
 cursor:pointer;
 font-size:16px;
 font-family:inherit;
}

.lesson-item:hover{
 background:#17436a;
 color:var(--gold);
}

.content-box{
 background:linear-gradient(145deg,#102b49,#071a30);
 border:1px solid var(--line);
 border-top:4px solid var(--gold);
 border-radius:12px;
 padding:22px;
 margin-top:18px;
 box-shadow:0 8px 25px rgba(0,0,0,.22);
}

.lesson-content h3,
.content-box h3{
 color:var(--gold);
 border-bottom:1px solid #69562f;
 padding-bottom:7px;
 margin-top:28px;
}

.lesson-content h4{
 color:#f0ca78;
 margin-top:20px;
}

.lesson-content p,
.lesson-content li,
.content-box p{
 color:#e4eaf1;
}

.lesson-content ul,
.lesson-content ol{
 padding-right:25px;
}

.lesson-content table{
 width:100%;
 border-collapse:collapse;
 margin:18px 0;
 font-size:14px;
}

.lesson-content th,
.lesson-content td{
 border:1px solid var(--line);
 padding:10px;
 text-align:right;
 vertical-align:top;
}

.lesson-content th{
 background:#173653;
 color:var(--gold);
}

.lesson-content tr:nth-child(even){
 background:rgba(255,255,255,.035);
}

.lesson-content img{
 max-width:100%;
 height:auto;
}

.lesson-image{
 display:block;
 width:100%;
 max-width:680px;
 max-height:430px;
 object-fit:contain;
 margin:20px auto;
 border:1px solid var(--line);
 border-radius:10px;
 background:#fff;
 padding:5px;
}

.image-caption{
 text-align:center;
 color:var(--muted);
 font-size:12px;
 margin-top:-12px;
}

.note{
 background:#173653;
 border-right:4px solid var(--gold);
 padding:12px 15px;
 margin:18px 0;
 border-radius:5px;
}

.back{margin:12px 0 16px}

.library-list{
 display:grid;
 gap:13px;
}

.book{
 padding:16px;
 background:#0b223c;
 border:1px solid var(--line);
 border-radius:10px;
 display:flex;
 align-items:center;
 justify-content:space-between;
 gap:12px;
 flex-wrap:wrap;
}

.book h3{
 margin:0;
 color:var(--gold);
 font-size:16px;
}

.book p{
 margin:3px 0 0;
 color:var(--muted);
 font-size:13px;
}

.pdf-actions{
 display:flex;
 justify-content:center;
 flex-wrap:wrap;
 gap:12px;
 margin:20px 0;
}

.pdf-viewer{
 width:100%;
 height:700px;
 border:1px solid var(--gold);
 border-radius:9px;
 background:#fff;
 display:block;
}

footer{
 text-align:center;
 padding:22px 10px;
 background:#04101f;
 border-top:2px solid var(--gold);
 color:var(--muted);
 font-size:13px;
}

a{color:var(--gold)}

@media(max-width:520px){
 header{padding:20px 10px}
 nav{gap:6px}
 nav button{padding:8px 10px;font-size:13px}
 main{padding:18px 12px 35px}
 .content-box{padding:15px}
 .book{align-items:flex-start}
 .pdf-viewer{height:500px}
 .lesson-content table{font-size:12px}
 .lesson-content th,.lesson-content td{padding:7px}
}
</style>
</head>

<body>

<header>
 <h1>زكريا بدر بحرية</h1>
 <p class="english">ZAKARIA MARINE ENGINEERING</p>
 <p class="subtitle">منصة تعليمية متخصصة في الهندسة البحرية</p>
</header>

<nav>
 <button onclick="showPage('home')">الرئيسية</button>
 <button onclick="showPage('departments')">الأقسام</button>
 <button onclick="showPage('library')">المكتبة التقنية</button>
 <button onclick="showPage('about')">من نحن</button>
</nav>

<section id="home" class="page active">

 <div class="hero" role="img" aria-label="سفينة ومحرك بحري والبحر"></div>

 <div class="hero-text">
  <h2>عالم الهندسة البحرية</h2>
  <p>
   مرجع تعليمي يجمع أساسيات المحركات البحرية والمولدات
   وأنظمة السفن والصيانة الميكانيكية، مع شرح باللغة العربية
   والمصطلحات الفنية الإنجليزية.
  </p>
  <button class="btn" onclick="showPage('departments')">
   استكشف الأقسام
  </button>
 </div>

 <main>
  <h2 class="section-title">الأقسام التعليمية</h2>
  <div id="homeCards" class="cards"></div>
 </main>

</section>

<section id="departments" class="page">
 <main>
  <h2 class="section-title">أقسام الهندسة البحرية</h2>
  <div id="departmentCards" class="cards"></div>
 </main>
</section>

<section id="departmentPage" class="page">
 <main>
  <button class="btn back" onclick="showPage('departments')">
   العودة إلى الأقسام
  </button>

  <h2 class="page-heading" id="departmentTitle"></h2>
  <p id="departmentDescription"></p>
  <h3 class="section-title">الدروس التعليمية</h3>
  <div id="lessonList" class="lesson-list"></div>
 </main>
</section>

<section id="lessonPage" class="page">
 <main>
  <button class="btn back" onclick="backToDepartment()">
   العودة إلى الدروس
  </button>

  <h2 class="page-heading" id="lessonTitle"></h2>

  <div class="content-box">
   <div id="lessonContent" class="lesson-content"></div>
  </div>
 </main>
</section>

<section id="library" class="page">
 <main>
  <h2 class="section-title">المكتبة التقنية</h2>

  <div class="content-box">
   <h3>الكتب والملفات التعليمية</h3>
   <p>
    سيتم تجهيز الملفات وإضافة محتويات الدروس والمراجع التعليمية لاحقاً.
   </p>

   <div class="library-list">
    <div class="book">
     <div>
      <h3>1. أساسيات المحرك الرئيسي – الفصل الأول</h3>
      <p>Main Engine Fundamentals – Chapter 1</p>
     </div>
     <button class="btn" onclick="showComingSoon()">فتح الملف</button>
    </div>

    <div class="book">
     <div>
      <h3>2. دليل المحركات البحرية العملي</h3>
      <p>Marine Engines Practical Guide</p>
     </div>
     <button class="btn" onclick="showComingSoon()">فتح الملف</button>
    </div>

    <div class="book">
     <div>
      <h3>3. أجزاء المحرك الرئيسي ووظيفة كل جزء</h3>
      <p>Main Engine Components &amp; Functions</p>
     </div>
     <button class="btn" onclick="showComingSoon()">فتح الملف</button>
    </div>
   </div>
  </div>
 </main>
</section>

<section id="about" class="page">
 <main>
  <h2 class="section-title">من نحن</h2>

  <div class="content-box">
   <h3>زكريا بدر بحرية | ZAKARIA MARINE ENGINEERING</h3>

   <p>
    منصة تعليمية تهتم بالهندسة البحرية، وتهدف إلى تقديم المعرفة
    الفنية والشرح العملي لأنظمة المحركات والمعدات البحرية.
   </p>

   <p>
    نركز على تبسيط المعلومات الفنية باللغة العربية مع توضيح
    المصطلحات الإنجليزية، وربط المعلومات النظرية بالتطبيق
    العملي على متن السفن.
   </p>

   <div class="note">
    تختلف إجراءات التشغيل والصيانة والقيم الفنية حسب الشركة
    المصنعة وطراز المحرك ودليل السفينة. يجب الالتزام بإجراءات
    السلامة وتعليمات المسؤولين على متن السفينة.
   </div>
  </div>
 </main>
</section>

<footer>
 زكريا بدر بحرية | ZAKARIA MARINE ENGINEERING
 <br>
 جميع الحقوق محفوظة
</footer>

<script>

const departments=[

 {
  id:"main",
  title:"المحرك الرئيسي",
  english:"Main Engine",
  description:"دراسة المحركات الرئيسية للسفن وأجزائها وأنظمة تشغيلها وصيانتها.",
  lessons:[
   ["intro","مقدمة عن المحرك الرئيسي"],
   ["parts","الأجزاء الرئيسية للمحرك"],
   ["cycle","دورة عمل المحرك ثنائي الأشواط"],
   ["fuel","نظام الوقود والحقن"],
   ["lube","نظام زيت التزييت"],
   ["cooling","نظام التبريد"],
   ["air","نظام الهواء والعادم"],
   ["faults","الأعطال والفحص"]
  ]
 },

 {
  id:"generators",
  title:"مولدات الديزل",
  english:"Diesel Generators",
  description:"المولدات البحرية وأنظمة التبريد والتزييت والتحكم.",
  lessons:[
   ["g1","مقدمة عن مولدات الديزل"],
   ["g2","الأجزاء الميكانيكية"],
   ["g3","نظام التبريد"],
   ["g4","نظام الوقود"],
   ["g5","أعطال المولد"]
  ]
 },

 {
  id:"injection",
  title:"الحقن الإلكتروني",
  english:"Electronic Injection",
  description:"أنظمة الحقن الإلكتروني والتحكم في توقيت وكمية الوقود.",
  lessons:[
   ["e1","مقدمة عن الحقن الإلكتروني"],
   ["e2","وحدة التحكم ECU"],
   ["e3","نظام Common Rail"],
   ["e4","نظام HPS"],
   ["e5","أنظمة ELFI و HCU"]
  ]
 },

 {
  id:"maintenance",
  title:"الصيانة البحرية",
  english:"Marine Maintenance",
  description:"الفحص الدوري وتشخيص الأعطال وإجراءات الصيانة.",
  lessons:[
   ["m1","أساسيات الصيانة"],
   ["m2","قراءة الإنذارات"],
   ["m3","تشخيص الأعطال"],
   ["m4","إجراءات السلامة"]
  ]
 },

 {
  id:"auxiliary",
  title:"الأنظمة المساعدة",
  english:"Auxiliary Systems",
  description:"المضخات والضواغط والغلايات وأنظمة معالجة المياه.",
  lessons:[
   ["a1","المضخات البحرية"],
   ["a2","ضواغط الهواء"],
   ["a3","الغلايات"],
   ["a4","معالجة المياه"]
  ]
 },

 {
  id:"refrigeration",
  title:"التبريد والتكييف",
  english:"Refrigeration & Air Conditioning",
  description:"أنظمة التبريد والتكييف البحرية ومكوناتها.",
  lessons:[
   ["r1","مقدمة عن التبريد"],
   ["r2","الضاغط والمكثف"],
   ["r3","صمام التمدد والمبخر"],
   ["r4","أعطال التبريد"]
  ]
 }

];


/* محتوى الدروس */

const lessonData={

intro:`
 <h3>مقدمة عن المحرك الرئيسي</h3>

 <p>
 هذا الدرس هو الجزء الأول من دراسة المحرك الرئيسي
 (Marine Main Engine)، ويتناول التعرف إلى المحرك
 ومكوناته الأساسية ووظيفته العامة.
 </p>

 <div class="note">
  الملف التعليمي الكامل: أساسيات المحرك الرئيسي – الفصل الأول.
 </div>

 <div class="pdf-actions">
  <a class="btn"
     href="ZAKARIA_Marine_Main_Engine_Fundamentals_Chapter1.pdf"
     target="_blank" rel="noopener">فتح ملف PDF</a>

  <a class="btn"
     href="ZAKARIA_Marine_Main_Engine_Fundamentals_Chapter1.pdf"
     download>تحميل ملف PDF</a>
 </div>

 <h3>عرض الملف داخل الدرس</h3>

 <iframe class="pdf-viewer"
  src="ZAKARIA_Marine_Main_Engine_Fundamentals_Chapter1.pdf"
  title="أساسيات المحرك الرئيسي - الفصل الأول">
 </iframe>

 <div class="note">
  إذا لم يظهر الملف داخل نافذة العرض، استخدم زر فتح ملف PDF
  لعرضه في نافذة مستقلة.
 </div>
`,

/* ==================================================
   الدرس الثاني: الأجزاء الرئيسية للمحرك
   لم يتم تغيير محتوى هذا الدرس
   ================================================== */

parts:`

 <h3>مقدمة: التعرف إلى الأجزاء الرئيسية للمحرك</h3>

 <p>
 يتكون المحرك البحري الرئيسي من مجموعة كبيرة من الأجزاء
 الميكانيكية التي تعمل معاً لتحويل الطاقة الناتجة عن احتراق
 الوقود إلى قدرة ميكانيكية تستخدم في تشغيل منظومة الدفع
 (Propulsion System).
 </p>

 <p>
 يمكن تقسيم هذه الأجزاء إلى مجموعات رئيسية:
 هيكل المحرك، مجموعة الأسطوانة، مجموعة الحركة،
 أنظمة الوقود، التزييت، التبريد، الهواء والعادم.
 </p>

 <div class="note">
  تختلف أسماء بعض الأجزاء وتصميمها وطريقة تثبيتها حسب
  الشركة المصنعة ونوع المحرك، مثل MAN B&amp;W وWärtsilä
  وغيرها. لذلك يجب دائماً الرجوع إلى دليل المحرك.
 </div>

 <h3>1. قاعدة المحرك (Bedplate)</h3>
 <p>
 قاعدة المحرك هي الجزء السفلي الأساسي من هيكل المحرك،
 وتُثبت عليها أجزاء رئيسية مثل المحامل الرئيسية
 (Main Bearings) وعمود المرفق (Crankshaft).
 </p>
 <p>وظائف قاعدة المحرك:</p>
 <ul>
  <li>حمل الأجزاء السفلية والثقيلة للمحرك.</li>
  <li>توفير قاعدة صلبة لتثبيت المحرك.</li>
  <li>المساعدة في المحافظة على محاذاة عمود المرفق.</li>
  <li>تجميع زيت التزييت في حوض الزيت أو منطقة التجميع حسب التصميم.</li>
  <li>تحمل القوى والاهتزازات الناتجة عن تشغيل المحرك.</li>
 </ul>
 <p>
 من الأمور المهمة التي تُفحص أثناء الصيانة حالة القاعدة،
 والتثبيت، والتشققات، وحالة المحامل الرئيسية، وأي علامات
 تدل على حركة غير طبيعية أو تسرب.
 </p>

 <h3>2. إطار المحرك (Frame / A-Frame)</h3>
 <p>
 إطار المحرك هو الهيكل الذي يربط الأجزاء السفلية بالأجزاء
 العلوية، ويساعد في حمل مكونات المحرك والمحافظة على
 الصلابة والمحاذاة.
 </p>
 <p>وظائفه الأساسية:</p>
 <ul>
  <li>دعم أجزاء المحرك المختلفة.</li>
  <li>تحمل القوى الناتجة عن التشغيل.</li>
  <li>المحافظة على ثبات مجموعة الحركة.</li>
  <li>توفير أماكن تثبيت لبعض الأنابيب والمعدات المساعدة.</li>
 </ul>

 <h3>3. إطار الأسطوانات (Cylinder Frame)</h3>
 <p>
 إطار الأسطوانات هو الجزء الذي يحمل وحدات الأسطوانات
 ويشكل جزءاً من الهيكل العلوي للمحرك.
 </p>
 <p>
 في كثير من المحركات البحرية الكبيرة، ترتبط به بطانات
 الأسطوانات وأغطية الأسطوانات ومكونات مجموعة الاحتراق.
 </p>
 <p>أهم وظائفه:</p>
 <ul>
  <li>حمل وحدات الأسطوانات.</li>
  <li>توفير الصلابة اللازمة أثناء الاحتراق.</li>
  <li>المساعدة في المحافظة على المحاذاة بين أجزاء المحرك.</li>
  <li>دعم بعض مسارات مياه التبريد والهواء حسب التصميم.</li>
 </ul>

 <h3>4. بطانة الأسطوانة (Cylinder Liner)</h3>
 <p>
 بطانة الأسطوانة هي الجزء الأسطواني الداخلي الذي يتحرك
 بداخله المكبس (Piston).
 </p>
 <p>
 تشكل البطانة سطح العمل الذي تتم داخله عملية الانضغاط
 والاحتراق، ولذلك تتعرض لدرجات حرارة وضغوط مرتفعة.
 </p>
 <p>وظائف بطانة الأسطوانة:</p>
 <ul>
  <li>توفير سطح مناسب لحركة المكبس وحلقاته.</li>
  <li>المساعدة في إحكام الضغط داخل الأسطوانة.</li>
  <li>تحمل الحرارة الناتجة عن الاحتراق.</li>
  <li>المساعدة في نقل الحرارة إلى نظام التبريد.</li>
 </ul>
 <p>أهم الأمور التي تُفحص:</p>
 <ul>
  <li>تآكل السطح الداخلي (Liner Wear).</li>
  <li>الخدوش والتشققات.</li>
  <li>التلميع الزائد للسطح (Glazing).</li>
  <li>حالة منطقة الاحتراق وأعلى البطانة.</li>
  <li>آثار التسرب أو التآكل غير الطبيعي.</li>
 </ul>
 <div class="note">
  لا يمكن الحكم على صلاحية البطانة بالنظر فقط في جميع الحالات؛
  يجب إجراء قياسات التآكل وفق تعليمات الشركة المصنعة.
 </div>

 <h3>5. غطاء الأسطوانة (Cylinder Cover)</h3>
 <p>
 غطاء الأسطوانة هو الجزء العلوي الذي يغلق الأسطوانة
 ويحتوي على مكونات مهمة مرتبطة بعملية الاحتراق.
 </p>
 <p>قد يحتوي غطاء الأسطوانة على:</p>
 <ul>
  <li>حاقن الوقود (Fuel Injector).</li>
  <li>صمام العادم (Exhaust Valve).</li>
  <li>صمام بدء الهواء (Starting Air Valve).</li>
  <li>صمام مؤشر الضغط (Indicator Valve).</li>
  <li>ممرات مياه التبريد.</li>
 </ul>
 <p>وظائفه:</p>
 <ul>
  <li>إغلاق الجزء العلوي من غرفة الاحتراق.</li>
  <li>تحمل ضغط وحرارة الاحتراق.</li>
  <li>توفير أماكن تركيب الصمامات والحاقنات.</li>
  <li>المساعدة في تبريد المنطقة العلوية من الأسطوانة.</li>
 </ul>

 <h3>6. المكبس (Piston)</h3>
 <p>
 المكبس هو أحد أهم أجزاء المحرك، ويتحرك صعوداً وهبوطاً
 داخل بطانة الأسطوانة.
 </p>
 <p>
 عند حدوث الاحتراق يرتفع ضغط الغازات داخل الأسطوانة،
 فتؤثر هذه الغازات على سطح المكبس وتدفعه إلى الأسفل.
 </p>
 <p>وظائف المكبس:</p>
 <ul>
  <li>استقبال ضغط غازات الاحتراق.</li>
  <li>نقل القوة الناتجة عن الاحتراق إلى ذراع التوصيل.</li>
  <li>المساهمة في تكوين حجم غرفة الاحتراق.</li>
  <li>المساعدة في ضغط الهواء أثناء شوط الانضغاط.</li>
 </ul>
 <p>الأجزاء المرتبطة بالمكبس:</p>
 <ul>
  <li>تاج المكبس (Piston Crown).</li>
  <li>جسم المكبس (Piston Body).</li>
  <li>حامل حلقات المكبس حسب التصميم.</li>
  <li>مجرى حلقات المكبس (Ring Grooves).</li>
 </ul>
 <p>
 في بعض المحركات البحرية الكبيرة، يكون المكبس مبرداً
 من الداخل بواسطة زيت التبريد (Piston Cooling Oil)
 أو بواسطة نظام تبريد مخصص حسب تصميم المحرك.
 </p>

 <h3>7. حلقات المكبس (Piston Rings)</h3>
 <p>
 حلقات المكبس تُركب داخل مجارٍ خاصة في المكبس،
 وتعمل بين المكبس والسطح الداخلي لبطانة الأسطوانة.
 </p>
 <p>أهم وظائفها:</p>
 <ul>
  <li>المساعدة في إحكام غازات الاحتراق.</li>
  <li>تقليل تسرب الغازات إلى علبة المرفق (Crankcase).</li>
  <li>المساعدة في التحكم بانتقال الزيت على سطح البطانة.</li>
  <li>المساعدة في نقل الحرارة من المكبس إلى البطانة.</li>
 </ul>
 <p>
 من علامات وجود مشكلة في الحلقات: زيادة استهلاك الزيت،
 أو زيادة تسرب غازات الاحتراق، أو ظهور علامات غير طبيعية
 على بطانة الأسطوانة.
 </p>

 <h3>8. ذراع التوصيل (Connecting Rod)</h3>
 <p>
 ذراع التوصيل هو الجزء الذي يربط المكبس بعمود المرفق،
 وينقل القوة الناتجة عن حركة المكبس إلى عمود المرفق.
 </p>
 <p>أهم أجزائه:</p>
 <ul>
  <li>الطرف العلوي (Small End).</li>
  <li>جسم ذراع التوصيل (Connecting Rod Shank).</li>
  <li>الطرف السفلي (Big End).</li>
  <li>محامل الطرف السفلي حسب التصميم.</li>
 </ul>
 <p>وظائفه:</p>
 <ul>
  <li>نقل القوة من المكبس إلى عمود المرفق.</li>
  <li>المشاركة في تحويل الحركة الترددية إلى حركة دورانية.</li>
  <li>تحمل الأحمال الناتجة عن ضغط الاحتراق وقوى القصور الذاتي.</li>
 </ul>
 <div class="note">
  يجب الاهتمام بحالة مسامير التوصيل والمحامل والخلوصات
  وفق إجراءات الفحص المعتمدة للمحرك.
 </div>

 <h3>9. عمود المرفق (Crankshaft)</h3>
 <p>
 عمود المرفق هو العمود الرئيسي الذي يستقبل القوة المنقولة
 من المكابس عبر أذرع التوصيل، ويحول الحركة الترددية
 للمكابس إلى حركة دورانية.
 </p>
 <p>أهم أجزائه:</p>
 <ul>
  <li>المحامل الرئيسية (Main Journals).</li>
  <li>رقاب أذرع التوصيل (Crankpins).</li>
  <li>أذرع المرفق (Crank Webs).</li>
  <li>أثقال الموازنة (Counterweights) حسب التصميم.</li>
 </ul>
 <p>وظائفه:</p>
 <ul>
  <li>استقبال القوى الناتجة عن الاحتراق.</li>
  <li>تحويل الحركة الترددية إلى حركة دورانية.</li>
  <li>نقل القدرة إلى منظومة الدفع.</li>
  <li>المساهمة في انتظام دوران المحرك.</li>
 </ul>
 <p>
 يتصل عمود المرفق في منظومة الدفع بعمود الدفع
 (Shafting System)، ثم تنتقل القدرة إلى المروحة
 (Propeller) حسب ترتيب منظومة الدفع في السفينة.
 </p>

 <h3>10. صمام العادم (Exhaust Valve)</h3>
 <p>
 صمام العادم هو الجزء المسؤول عن السماح بخروج غازات
 الاحتراق من الأسطوانة في الوقت المحدد من دورة المحرك.
 </p>
 <p>أهم وظائفه:</p>
 <ul>
  <li>فتح مسار خروج غازات الاحتراق.</li>
  <li>إغلاق غرفة الاحتراق أثناء الانضغاط والاحتراق.</li>
  <li>العمل وفق توقيت محدد يتناسب مع دورة المحرك.</li>
 </ul>
 <p>قد يتكون نظام صمام العادم من:</p>
 <ul>
  <li>جسم الصمام (Valve Housing).</li>
  <li>قرص أو رأس الصمام (Valve Disc).</li>
  <li>مقعد الصمام (Valve Seat).</li>
  <li>آلية التشغيل الهيدروليكية أو الميكانيكية حسب التصميم.</li>
  <li>نظام هواء أو زيت للتحكم في حركة الصمام حسب نوع المحرك.</li>
 </ul>
 <p>
 من الأعطال المحتملة: تسرب غازات العادم، تآكل مقعد الصمام،
 ارتفاع حرارة الصمام، أو خلل في آلية الفتح والإغلاق.
 </p>

 <h3>11. حاقن الوقود (Fuel Injector)</h3>
 <p>
 حاقن الوقود هو الجزء الذي يقوم بإدخال الوقود إلى غرفة
 الاحتراق على شكل رذاذ دقيق (Fuel Spray) ليساعد على
 اختلاطه بالهواء وحدوث الاحتراق.
 </p>
 <p>وظائفه الأساسية:</p>
 <ul>
  <li>توزيع الوقود داخل غرفة الاحتراق.</li>
  <li>تكوين رذاذ مناسب للاحتراق.</li>
  <li>المساهمة في تحقيق احتراق جيد.</li>
  <li>العمل وفق ضغط وتوقيت الحقن المحددين.</li>
 </ul>
 <p>
 تختلف طريقة تشغيل الحاقن حسب نظام المحرك؛ فقد يكون
 الحقن بواسطة مضخة حقن تقليدية، أو نظام حقن إلكتروني،
 أو نظام Common Rail.
 </p>
 <div class="note">
  لا تلمس أو تفحص تسرب الوقود بيدك في خطوط الحقن
  عالية الضغط. قد يؤدي الوقود المضغوط إلى إصابات خطيرة.
 </div>

 <h3>12. الشاحن التوربيني (Turbocharger)</h3>
 <p>
 الشاحن التوربيني هو جهاز يستفيد من طاقة غازات العادم
 لتدوير توربين متصل بعمود مشترك مع ضاغط الهواء.
 </p>
 <p>يتكون بصورة أساسية من:</p>
 <ul>
  <li>التوربين (Turbine).</li>
  <li>ضاغط الهواء (Compressor).</li>
  <li>العمود المشترك (Rotor Shaft).</li>
  <li>المحامل (Bearings).</li>
  <li>الغلاف أو الهيكل (Casing).</li>
 </ul>
 <p>طريقة العمل بصورة مبسطة:</p>
 <ol>
  <li>تخرج غازات العادم من أسطوانات المحرك.</li>
  <li>تمر الغازات على توربين الشاحن.</li>
  <li>يدور التوربين والعمود المتصل به.</li>
  <li>يدور ضاغط الهواء ويسحب الهواء الخارجي.</li>
  <li>يضغط الهواء ويرسله إلى مبرد هواء الشحن.</li>
  <li>يدخل الهواء بعد ذلك إلى مستقبل هواء المسح ثم الأسطوانات.</li>
 </ol>
 <p>
 الهدف من ذلك هو توفير كمية أكبر من الهواء اللازم للاحتراق،
 وتحسين كفاءة المحرك وقدرته.
 </p>

 <h3>13. الأنظمة المساندة للأجزاء الرئيسية</h3>
 <p>
 لا تعمل الأجزاء الميكانيكية بصورة مستقلة؛ بل تحتاج إلى
 مجموعة من الأنظمة التي تحافظ على ظروف التشغيل المناسبة.
 </p>
 <ul>
  <li><strong>نظام الوقود (Fuel Oil System):</strong> ينقل الوقود ويجهزه ويوفر ضغط الحقن والكمية والتوقيت المناسبين.</li>
  <li><strong>نظام زيت التزييت (Lubricating Oil System):</strong> يقلل الاحتكاك والتآكل ويحافظ على المحامل والأسطح المتحركة.</li>
  <li><strong>نظام التبريد (Cooling Water System):</strong> يزيل الحرارة الزائدة من أجزاء المحرك ويحافظ على درجات التشغيل.</li>
  <li><strong>نظام هواء الشحن (Charge Air System):</strong> يوفر الهواء اللازم للاحتراق داخل الأسطوانات.</li>
  <li><strong>نظام العادم (Exhaust Gas System):</strong> يخرج غازات الاحتراق ويوجهها إلى الشاحن التوربيني أو منظومة العادم.</li>
 </ul>

 <h3>14. تسلسل انتقال القوة داخل المحرك</h3>
 <p>لفهم العلاقة بين الأجزاء الرئيسية، يجب معرفة مسار القوة الناتجة عن الاحتراق:</p>
 <ol>
  <li>يدخل الهواء إلى الأسطوانة.</li>
  <li>يتحرك المكبس إلى أعلى ويضغط الهواء.</li>
  <li>يُحقن الوقود في الوقت المحدد.</li>
  <li>يحدث الاحتراق ويرتفع ضغط الغازات.</li>
  <li>تدفع الغازات المكبس إلى أسفل.</li>
  <li>ينقل ذراع التوصيل القوة إلى عمود المرفق.</li>
  <li>يحول عمود المرفق الحركة إلى دوران.</li>
  <li>تنتقل القدرة إلى منظومة الدفع ثم المروحة.</li>
 </ol>

 <h3>15. نقاط مهمة أثناء الفحص والصيانة</h3>
 <ul>
  <li>فحص التسربات حول الأجزاء والوصلات.</li>
  <li>مراقبة درجات الحرارة والضغوط.</li>
  <li>الانتباه إلى الأصوات والاهتزازات غير الطبيعية.</li>
  <li>مراجعة حالة الزيت والتبريد.</li>
  <li>التحقق من القراءات ومقارنتها بالقيم المحددة في دليل المحرك.</li>
  <li>توثيق نتائج الفحص والصيانة.</li>
 </ul>

 <h3>16. السلامة أثناء العمل على المحرك</h3>
 <div class="note">يجب تطبيق إجراءات السلامة والعزل قبل أي عمل على المحرك.</div>
 <ul>
  <li>عدم العمل على الأجزاء المتحركة أثناء دوران المحرك.</li>
  <li>تطبيق العزل ووضع علامات التحذير (Lockout / Tagout).</li>
  <li>التأكد من تفريغ الضغط قبل فتح أي نظام مضغوط.</li>
  <li>الحذر من الأسطح الساخنة ومياه التبريد والبخار.</li>
  <li>عدم فتح خطوط الحقن عالية الضغط أثناء التشغيل.</li>
  <li>استخدام معدات الوقاية الشخصية المناسبة.</li>
  <li>الالتزام بدليل الشركة المصنعة وإجراءات السفينة.</li>
 </ul>

 <h3>17. أسئلة المراجعة</h3>
 <ol>
  <li>ما الوظيفة الأساسية لقاعدة المحرك (Bedplate)؟</li>
  <li>ما الفرق بين إطار الأسطوانات وبطانة الأسطوانة؟</li>
  <li>كيف ينقل المكبس القوة إلى عمود المرفق؟</li>
  <li>ما الوظيفة الأساسية لحلقات المكبس؟</li>
  <li>كيف يحول عمود المرفق الحركة الترددية إلى حركة دورانية؟</li>
  <li>ما وظيفة صمام العادم؟</li>
  <li>كيف يعمل الشاحن التوربيني؟</li>
  <li>ما أهمية نظام زيت التزييت للمحامل؟</li>
 </ol>

 <h3>18. المصطلحات الفنية الأساسية</h3>
 <ul>
  <li>Bedplate: قاعدة المحرك.</li>
  <li>Frame: إطار المحرك.</li>
  <li>Cylinder Frame: إطار الأسطوانات.</li>
  <li>Cylinder Liner: بطانة الأسطوانة.</li>
  <li>Cylinder Cover: غطاء الأسطوانة.</li>
  <li>Piston: المكبس.</li>
  <li>Piston Rings: حلقات المكبس.</li>
  <li>Connecting Rod: ذراع التوصيل.</li>
  <li>Crankshaft: عمود المرفق.</li>
  <li>Exhaust Valve: صمام العادم.</li>
  <li>Fuel Injector: حاقن الوقود.</li>
  <li>Turbocharger: الشاحن التوربيني.</li>
  <li>Main Bearing: المحمل الرئيسي.</li>
  <li>Crankcase: علبة المرفق.</li>
 </ul>

 <h3>خلاصة الدرس</h3>
 <p>
 يتكون المحرك الرئيسي من أجزاء ميكانيكية مترابطة،
 ولكل جزء وظيفة محددة. ويعتمد التشغيل السليم على سلامة
 هذه الأجزاء وتكامل عمل أنظمة الوقود والتزييت والتبريد
 والهواء والعادم.
 </p>
 <div class="note">
  نهاية درس الأجزاء الرئيسية للمحرك.
  الدرس التالي: دورة عمل المحرك ثنائي الأشواط
  (Two-Stroke Engine Working Cycle).
 </div>
`,

/* ==================================================
   الدرس الثالث: دورة عمل المحرك ثنائي الأشواط
   Two-Stroke Marine Diesel Engine Working Cycle
   ================================================== */

cycle:`

 <h3>مقدمة عن دورة عمل المحرك ثنائي الأشواط</h3>

 <p>
 المحرك البحري ثنائي الأشواط (Two-Stroke Marine Diesel Engine)
 هو محرك ديزل يُكمل دورة التشغيل خلال حركتين للمكبس
 (Two Strokes)، أي خلال دورة واحدة كاملة لعمود المرفق
 (One Crankshaft Revolution).
 </p>

 <p>
 يُستخدم هذا النوع على نطاق واسع في السفن التجارية الكبيرة،
 وخاصة محركات الدفع الرئيسية منخفضة السرعة (Low Speed Main Engines).
 وتتميز هذه المحركات بإمكانية إنتاج عزم دوران مرتفع عند سرعات
 دوران منخفضة، بما يتناسب مع تشغيل المراوح البحرية الكبيرة.
 </p>

 <img class="lesson-image"
 src="https://commons.wikimedia.org/wiki/Special:FilePath/Uniflow_2-stroke_diesel_static.svg"
 alt="رسم تخطيطي لمحرك ديزل ثنائي الأشواط">

 <p class="image-caption">
 رسم توضيحي لمبدأ عمل محرك الديزل ثنائي الأشواط.
 </p>

 <div class="note">
  الفكرة الأساسية: شوط ضغط، ثم شوط قدرة، مع تنفيذ عملية طرد
  غازات العادم وإدخال الهواء الجديد قرب نهاية شوط القدرة.
 </div>


 <h3>1. النقاط الأساسية في حركة المكبس</h3>

 <ul>
  <li><strong>TDC – Top Dead Centre:</strong> النقطة الميتة العليا، وهي أعلى موضع يصل إليه المكبس.</li>
  <li><strong>BDC – Bottom Dead Centre:</strong> النقطة الميتة السفلى، وهي أدنى موضع يصل إليه المكبس.</li>
  <li><strong>Compression:</strong> شوط انضغاط الهواء داخل الأسطوانة.</li>
  <li><strong>Power / Expansion:</strong> شوط القدرة والتمدد الناتج عن الاحتراق.</li>
  <li><strong>Scavenging:</strong> عملية طرد غازات الاحتراق وإدخال هواء جديد.</li>
 </ul>

 <p>
 يجب التمييز بين أشواط المكبس وبين عمليات تبادل الغازات؛
 فالمحرك ثنائي الأشواط ينجز شوطين فقط، لكن عملية العادم
 والشحن تحدث خلال الجزء الأخير من شوط القدرة وبداية الدورة التالية.
 </p>


 <h3>2. شوط الضغط (Compression Stroke)</h3>

 <img class="lesson-image"
 src="https://commons.wikimedia.org/wiki/Special:FilePath/Uniflow_2-stroke_diesel_static.svg"
 alt="رسم توضيحي لمحرك ثنائي الأشواط">

 <ol>
  <li>يبدأ المكبس بالحركة من النقطة الميتة السفلى (BDC) باتجاه النقطة الميتة العليا (TDC).</li>
  <li>يغلق المكبس منافذ هواء الشحن (Scavenge Ports) أثناء صعوده.</li>
  <li>يُغلق صمام العادم (Exhaust Valve) وفق توقيت المحرك.</li>
  <li>يُحبس الهواء داخل الأسطوانة ويبدأ بالانضغاط.</li>
  <li>ترتفع درجة حرارة الهواء وضغطه نتيجة الانضغاط.</li>
  <li>قرب نهاية شوط الضغط يبدأ حقن الوقود (Fuel Injection).</li>
 </ol>

 <p>
 في محرك الديزل لا يحتاج الوقود إلى شمعة إشعال كما في محرك البنزين؛
 إذ يحدث الاشتعال الذاتي عندما يُحقن الوقود في الهواء الساخن
 المضغوط، بشرط توافر ظروف التشغيل المناسبة.
 </p>

 <div class="note">
  النتيجة: يصبح الهواء داخل الأسطوانة مضغوطاً وساخناً،
  ويصبح جاهزاً لعملية الاحتراق بعد حقن الوقود.
 </div>


 <h3>3. حقن الوقود والاحتراق (Fuel Injection &amp; Combustion)</h3>

 <p>
 قرب نهاية شوط الضغط، يقوم نظام الحقن بإدخال الوقود إلى الأسطوانة
 بضغط وتوقيت وكمية محددة حسب تصميم المحرك وحالة تشغيله.
 </p>

 <ol>
  <li>تصل كمية الوقود المطلوبة إلى الحاقن (Fuel Injector).</li>
  <li>يرش الحاقن الوقود داخل غرفة الاحتراق على شكل رذاذ دقيق.</li>
  <li>تختلط قطرات الوقود بالهواء الساخن المضغوط.</li>
  <li>يحدث الاشتعال الذاتي (Compression Ignition).</li>
  <li>تنتشر عملية الاحتراق وترتفع درجة حرارة الغازات وضغطها.</li>
 </ol>

 <p>
 تعتمد جودة الاحتراق على حالة الحاقن، وجودة الرش، وتوقيت الحقن،
 وكمية الوقود، وضغط ودرجة حرارة هواء الشحن، وحالة الأسطوانة.
 </p>

 <div class="note">
  اختلاف توقيت الحقن أو سوء رش الوقود قد يؤدي إلى احتراق غير سليم،
  وارتفاع درجات حرارة العادم أو انخفاض قدرة المحرك.
 </div>


 <h3>4. شوط القدرة والتمدد (Power &amp; Expansion Stroke)</h3>

 <p>
 بعد حدوث الاحتراق، تتمدد الغازات الساخنة ذات الضغط المرتفع
 وتؤثر على تاج المكبس (Piston Crown)، فتدفع المكبس إلى الأسفل.
 </p>

 <ol>
  <li>تؤثر قوة غازات الاحتراق على سطح المكبس.</li>
  <li>يتحرك المكبس إلى الأسفل داخل بطانة الأسطوانة (Cylinder Liner).</li>
  <li>ينقل المكبس القوة إلى ذراع التوصيل (Connecting Rod).</li>
  <li>ينقل ذراع التوصيل القوة إلى عمود المرفق (Crankshaft).</li>
  <li>تتحول الحركة الترددية للمكبس إلى حركة دورانية لعمود المرفق.</li>
  <li>تنتقل القدرة إلى منظومة الدفع (Propulsion System).</li>
 </ol>

 <img class="lesson-image"
 src="https://commons.wikimedia.org/wiki/Special:FilePath/Crankshaft_animation.gif"
 alt="رسم توضيحي لحركة عمود المرفق">

 <p class="image-caption">
 رسم توضيحي لمبدأ تحويل الحركة الترددية إلى حركة دورانية.
 </p>

 <div class="note">
  النتيجة: تتحول الطاقة الناتجة عن الاحتراق إلى شغل ميكانيكي
  يُستخدم في تدوير عمود المرفق ومنظومة الدفع.
 </div>


 <h3>5. فتح صمام العادم (Exhaust Valve Opening)</h3>

 <p>
 قبل وصول المكبس إلى النقطة الميتة السفلى، يفتح صمام العادم
 (Exhaust Valve) وفق توقيت محدد من الشركة المصنعة.
 </p>

 <ol>
  <li>يفتح صمام العادم قرب نهاية شوط القدرة.</li>
  <li>تبدأ غازات الاحتراق بالخروج من الأسطوانة.</li>
  <li>يحدث انخفاض سريع في ضغط الأسطوانة.</li>
  <li>تسمى هذه المرحلة التفريغ الأولي للضغط (Blowdown).</li>
  <li>يستمر خروج الغازات حتى تبدأ عملية دخول هواء الشحن.</li>
 </ol>

 <p>
 فتح صمام العادم في التوقيت المناسب مهم جداً؛ لأن تأخر الفتح
 أو تقدمه عن القيمة المحددة قد يؤثر في أداء المحرك وكفاءة
 عملية تبادل الغازات.
 </p>


 <h3>6. دخول هواء الشحن (Scavenge Air)</h3>

 <img class="lesson-image"
 src="https://www.frontiersin.org/files/Articles/969525/xml-images/fenrg-10-969525-g002.webp"
 alt="رسم توضيحي لحركة الهواء في عملية طرد الغازات">

 <p>
 عندما يقترب المكبس من النقطة الميتة السفلى، يكشف منافذ
 هواء الشحن (Scavenge Ports) الموجودة في الجزء السفلي
 من بطانة الأسطوانة في التصميم الشائع للمحركات البحرية الكبيرة.
 </p>

 <ol>
  <li>يصل الهواء المضغوط من مبرد هواء الشحن (Charge Air Cooler).</li>
  <li>يتجمع الهواء في مستقبل هواء الشحن (Scavenge Air Receiver).</li>
  <li>تنكشف منافذ الشحن مع نزول المكبس.</li>
  <li>يدخل الهواء المضغوط إلى الأسطوانة.</li>
  <li>يساعد الهواء الجديد على دفع غازات الاحتراق المتبقية إلى الخارج.</li>
  <li>تستمر عملية الشحن حتى يغلق المكبس المنافذ أثناء صعوده.</li>
 </ol>

 <div class="note">
  يجب أن يكون ضغط هواء الشحن وتدفقه مناسبين لتصميم المحرك وحمله؛
  لأن ضعف الهواء قد يؤدي إلى سوء طرد الغازات وضعف الاحتراق.
 </div>


 <h3>7. عملية طرد الغازات (Scavenging)</h3>

 <p>
 عملية المسح أو طرد الغازات هي عملية إخراج غازات الاحتراق
 المتبقية من الأسطوانة وإدخال هواء جديد استعداداً للدورة التالية.
 </p>

 <p>أهمية عملية المسح:</p>

 <ul>
  <li>إزالة أكبر قدر ممكن من غازات الاحتراق المتبقية.</li>
  <li>تجديد الهواء داخل الأسطوانة.</li>
  <li>توفير الأكسجين اللازم للاحتراق التالي.</li>
  <li>المساعدة في تحسين كفاءة الاحتراق.</li>
  <li>المساعدة في التخلص من جزء من الحرارة المتبقية.</li>
 </ul>


 <h3>8. نظام التدفق أحادي الاتجاه (Uniflow Scavenging)</h3>

 <img class="lesson-image"
 src="https://commons.wikimedia.org/wiki/Special:FilePath/Uniflow_2-stroke_diesel_static.svg"
 alt="مخطط التدفق أحادي الاتجاه في محرك ديزل ثنائي الأشواط">

 <p>
 يستخدم كثير من المحركات البحرية الكبيرة نظام التدفق أحادي الاتجاه
 (Uniflow Scavenging).
 </p>

 <ol>
  <li>يدخل الهواء المضغوط من منافذ الشحن الموجودة أسفل الأسطوانة.</li>
  <li>يتحرك الهواء إلى أعلى داخل الأسطوانة.</li>
  <li>يدفع الهواء غازات الاحتراق باتجاه الجزء العلوي.</li>
  <li>تخرج غازات العادم من صمام العادم الموجود في غطاء الأسطوانة.</li>
  <li>تُغلق منافذ الشحن مع صعود المكبس.</li>
  <li>يغلق صمام العادم وفق توقيت المحرك.</li>
 </ol>

 <p>
 يسمى هذا النظام أحادي الاتجاه لأن الهواء يتحرك في اتجاه عام
 من أسفل الأسطوانة إلى أعلاها، ثم تخرج الغازات من صمام العادم.
 </p>


 <h3>9. تسلسل دورة العمل بالكامل</h3>

 <ol>
  <li>يتحرك المكبس إلى الأعلى ويبدأ ضغط الهواء.</li>
  <li>تغلق منافذ هواء الشحن ويكون صمام العادم مغلقاً.</li>
  <li>يُحقن الوقود قرب نهاية شوط الضغط.</li>
  <li>يحدث الاشتعال الذاتي والاحتراق.</li>
  <li>تدفع الغازات المكبس إلى الأسفل وينتج شوط القدرة.</li>
  <li>يفتح صمام العادم قرب نهاية شوط القدرة.</li>
  <li>تخرج غازات الاحتراق ويبدأ انخفاض ضغط الأسطوانة.</li>
  <li>تنكشف منافذ هواء الشحن ويدخل الهواء المضغوط.</li>
  <li>يطرد الهواء الجديد الغازات المتبقية.</li>
  <li>يصعد المكبس وتغلق منافذ الشحن، ويغلق صمام العادم.</li>
  <li>تبدأ دورة ضغط جديدة.</li>
 </ol>

 <div class="note">
  يتكرر هذا التسلسل في كل دورة كاملة لعمود المرفق،
  ويحدث شوط قدرة واحد لكل أسطوانة خلال كل دورة.
 </div>


 <h3>10. توقيت الصمامات والمنافذ (Valve &amp; Port Timing)</h3>

 <h4>أولاً: صمام العادم (Exhaust Valve)</h4>
 <ul>
  <li>يفتح قرب نهاية شوط القدرة.</li>
  <li>يسمح بخروج غازات الاحتراق.</li>
  <li>يبقى مفتوحاً خلال جزء من عملية الشحن.</li>
  <li>يغلق قبل بدء ضغط الهواء في الدورة التالية.</li>
 </ul>

 <h4>ثانياً: منافذ هواء الشحن (Scavenge Ports)</h4>
 <ul>
  <li>تنكشف عند نزول المكبس قرب BDC.</li>
  <li>تسمح بدخول الهواء المضغوط.</li>
  <li>تساعد في طرد غازات الاحتراق.</li>
  <li>يغلقها المكبس أثناء صعوده.</li>
 </ul>

 <div class="note">
  تختلف زوايا فتح وإغلاق الصمامات والمنافذ حسب طراز المحرك
  وتصميمه. يجب استخدام مخطط التوقيت ودليل الشركة المصنعة،
  وعدم اعتماد زوايا عامة لجميع المحركات.
 </div>


 <h3>11. الضغوط المهمة في المحرك (Important Pressures)</h3>

 <table>
  <tr>
   <th>المصطلح</th>
   <th>المعنى</th>
   <th>الأهمية</th>
  </tr>
  <tr>
   <td>Pcomp</td>
   <td>ضغط نهاية الانضغاط (Compression Pressure)</td>
   <td>يساعد في تقييم إحكام الأسطوانة وعملية الانضغاط.</td>
  </tr>
  <tr>
   <td>Pmax</td>
   <td>أقصى ضغط احتراق (Maximum Combustion Pressure)</td>
   <td>يساعد في تقييم عملية الاحتراق والتحميل داخل الأسطوانة.</td>
  </tr>
  <tr>
   <td>Pscav</td>
   <td>ضغط هواء الشحن (Scavenge Air Pressure)</td>
   <td>يعكس حالة نظام هواء الشحن.</td>
  </tr>
  <tr>
   <td>Pexh</td>
   <td>ضغط العادم (Exhaust Pressure)</td>
   <td>يساعد في تقييم ظروف خروج غازات العادم.</td>
  </tr>
 </table>

 <h4>ضغط الانضغاط (Pcomp)</h4>
 <p>
 هو الضغط الذي يصل إليه الهواء داخل الأسطوانة قرب نهاية شوط
 الضغط وقبل حدوث الاحتراق.
 </p>

 <p>من الأسباب المحتملة لانخفاضه:</p>
 <ul>
  <li>تآكل حلقات المكبس (Piston Rings).</li>
  <li>تآكل بطانة الأسطوانة (Cylinder Liner).</li>
  <li>تسرب من صمام العادم (Exhaust Valve Leakage).</li>
  <li>ضعف إحكام غرفة الاحتراق.</li>
 </ul>

 <h4>أقصى ضغط احتراق (Pmax)</h4>
 <p>
 هو أعلى ضغط يصل إليه الغاز داخل الأسطوانة خلال الاحتراق
 والتمدد المبكر. ويتأثر بتوقيت الحقن وكمية الوقود وجودة الرش
 وظروف الهواء وحالة الأسطوانة.
 </p>

 <div class="note">
  لا يمكن تشخيص عطل من قراءة Pcomp أو Pmax وحدها.
  يجب مقارنة القراءات بين الأسطوانات ومراجعة حدود المصنع
 وظروف الحمل وسرعة المحرك.
 </div>


 <h3>12. درجات الحرارة المهمة (Important Temperatures)</h3>

 <table>
  <tr>
   <th>القراءة</th>
   <th>المصطلح الإنجليزي</th>
   <th>أهمية القراءة</th>
  </tr>
  <tr>
   <td>حرارة العادم</td>
   <td>Exhaust Gas Temperature</td>
   <td>تقييم الاحتراق وحالة الأسطوانة.</td>
  </tr>
  <tr>
   <td>حرارة بطانة الأسطوانة</td>
   <td>Cylinder Liner Temperature</td>
   <td>متابعة التبريد والاحتكاك.</td>
  </tr>
  <tr>
   <td>حرارة المكبس</td>
   <td>Piston Temperature</td>
   <td>متابعة حالة تبريد المكبس.</td>
  </tr>
  <tr>
   <td>حرارة هواء الشحن</td>
   <td>Scavenge Air Temperature</td>
   <td>تقييم أداء مبرد هواء الشحن.</td>
  </tr>
  <tr>
   <td>حرارة مياه التبريد</td>
   <td>Jacket Cooling Water Temperature</td>
   <td>مراقبة نظام تبريد المحرك.</td>
  </tr>
  <tr>
   <td>حرارة زيت التزييت</td>
   <td>Lubricating Oil Temperature</td>
   <td>متابعة ظروف تزييت الأجزاء والمحامل.</td>
  </tr>
 </table>

 <h4>قراءة اختلاف درجات حرارة العادم</h4>
 <p>
 إذا كانت حرارة العادم في أسطوانة واحدة أعلى من بقية الأسطوانات،
 فيجب مقارنة ظروف الاحتراق والحقن والهواء وحالة صمام العادم.
 </p>

 <p>من النقاط التي يجب مراجعتها:</p>
 <ol>
  <li>كمية الوقود المحقونة.</li>
  <li>حالة الحاقن (Fuel Injector).</li>
  <li>ضغط الانضغاط (Compression Pressure).</li>
  <li>ضغط هواء الشحن.</li>
  <li>حالة صمام العادم.</li>
  <li>توقيت الحقن (Injection Timing).</li>
 </ol>

 <p>
 إذا ارتفعت حرارة العادم في جميع الأسطوانات، فيجب أيضاً
 فحص الأنظمة المشتركة مثل التيربو ومبرد هواء الشحن ونظام الوقود.
 </p>

 <div class="note">
  لا توجد درجة حرارة طبيعية واحدة لجميع المحركات؛ المرجع
  هو دليل الشركة المصنعة وقراءات التشغيل المعتمدة للمحرك.
 </div>


 <h3>13. ميزات المحرك ثنائي الأشواط (Advantages)</h3>

 <ol>
  <li><strong>شوط قدرة في كل دورة:</strong> تنتج كل أسطوانة شوط قدرة خلال كل دورة كاملة لعمود المرفق.</li>
  <li><strong>قدرة كبيرة:</strong> مناسب لإنتاج قدرة عالية في المحركات البحرية الكبيرة.</li>
  <li><strong>عزم دوران مرتفع:</strong> مناسب لتشغيل المراوح البحرية الكبيرة عند سرعات منخفضة.</li>
  <li><strong>إمكانية الدفع المباشر:</strong> يمكن ربط المحرك مباشرة بعمود المروحة في كثير من السفن.</li>
  <li><strong>كفاءة وقود جيدة:</strong> تتميز المحركات البحرية الحديثة منخفضة السرعة بكفاءة مرتفعة ضمن نطاق تشغيلها المصمم.</li>
  <li><strong>ملاءمة التشغيل المستمر:</strong> مصمم للعمل لفترات طويلة ضمن ظروف التشغيل والصيانة المحددة.</li>
 </ol>


 <h3>14. سلبيات المحرك ثنائي الأشواط (Disadvantages)</h3>

 <ol>
  <li>الحجم والوزن كبيران في المحركات البحرية العملاقة.</li>
  <li>الحاجة إلى نظام فعال لتوفير هواء الشحن.</li>
  <li>الحاجة إلى نظام تزييت أسطوانات متخصص.</li>
  <li>ضرورة مراقبة عملية طرد الغازات والشحن بدقة.</li>
  <li>تراكم الرواسب قد يؤثر في منافذ الشحن ومكونات العادم.</li>
  <li>الحاجة إلى صيانة دورية لصمام العادم والمكبس والبطانة.</li>
  <li>وجود أنظمة مساعدة متعددة تحتاج إلى متابعة وصيانة.</li>
  <li>تتطلب أعمال الصيانة معدات وإجراءات متخصصة بسبب حجم المحرك وضغوط التشغيل.</li>
 </ol>


 <h3>15. مقارنة المحرك ثنائي الأشواط ورباعي الأشواط</h3>

 <table>
  <tr>
   <th>وجه المقارنة</th>
   <th>ثنائي الأشواط</th>
   <th>رباعي الأشواط</th>
  </tr>
  <tr>
   <td>عدد الأشواط</td>
   <td>شوطان</td>
   <td>أربعة أشواط</td>
  </tr>
  <tr>
   <td>دورة التشغيل</td>
   <td>دورة واحدة لعمود المرفق</td>
   <td>دورتان لعمود المرفق</td>
  </tr>
  <tr>
   <td>شوط القدرة</td>
   <td>مرة كل دورة</td>
   <td>مرة كل دورتين</td>
  </tr>
  <tr>
   <td>تبادل الغازات</td>
   <td>منافذ شحن وصمام عادم في التصميم البحري الشائع</td>
   <td>صمامات سحب وعادم غالباً</td>
  </tr>
  <tr>
   <td>الاستخدام البحري</td>
   <td>الدفع الرئيسي للسفن الكبيرة</td>
   <td>المولدات والدفع المتوسط السرعة</td>
  </tr>
  <tr>
   <td>سرعة الدوران</td>
   <td>منخفضة عادة في المحركات البحرية العملاقة</td>
   <td>متوسطة أو مرتفعة نسبياً حسب التصميم</td>
  </tr>
 </table>

 <h4>لماذا تستخدم السفن الكبيرة المحركات ثنائية الأشواط؟</h4>
 <ul>
  <li>لأنها مناسبة لتشغيل مراوح كبيرة بسرعة منخفضة.</li>
  <li>لأنها توفر عزماً مرتفعاً عند السرعات المنخفضة.</li>
  <li>لإمكانية ربطها مباشرة بعمود المروحة في كثير من السفن.</li>
  <li>لأن المحركات الحديثة منها تحقق كفاءة وقود جيدة في نطاق تشغيلها.</li>
 </ul>


 <h3>16. الأعطال وأسبابها وطرق الفحص والمعالجة</h3>

 <p>
 عند حدوث عطل في المحرك، لا يكفي النظر إلى الإنذار وحده.
 يجب تسجيل الأعراض والقراءات ومقارنتها بين الأسطوانات
 ثم فحص الأسباب المحتملة وفق تعليمات المصنع.
 </p>


 <h4>16.1 ارتفاع حرارة العادم (High Exhaust Gas Temperature)</h4>

 <p><strong>الأعراض:</strong></p>
 <ul>
  <li>ارتفاع حرارة العادم في أسطوانة واحدة أو أكثر.</li>
  <li>اختلاف واضح بين درجات حرارة الأسطوانات.</li>
  <li>احتمال انخفاض القدرة أو ظهور دخان غير طبيعي.</li>
 </ul>

 <p><strong>الأسباب المحتملة:</strong></p>
 <ol>
  <li>خلل في الحاقن (Fuel Injector).</li>
  <li>سوء رش الوقود.</li>
  <li>توقيت حقن غير مناسب.</li>
  <li>انخفاض ضغط هواء الشحن.</li>
  <li>خلل في صمام العادم.</li>
  <li>سوء عملية الاحتراق.</li>
 </ol>

 <p><strong>طريقة الفحص:</strong></p>
 <ol>
  <li>مقارنة حرارة العادم بين الأسطوانات.</li>
  <li>مراجعة ضغط هواء الشحن.</li>
  <li>فحص الحاقن وفق تعليمات المصنع.</li>
  <li>مراجعة ضغط الأسطوانة ومخطط الضغط عند توفره.</li>
  <li>فحص صمام العادم وحالته التشغيلية.</li>
 </ol>

 <p><strong>الإجراء التصحيحي:</strong></p>
 <p>
 يُحدد بعد معرفة السبب الفعلي، وقد يشمل صيانة الحاقن أو
 صمام العادم أو معالجة مشكلة هواء الشحن. لا يتم تعديل توقيت
 الحقن دون الرجوع إلى دليل المحرك.
 </p>


 <h4>16.2 انخفاض ضغط هواء الشحن (Low Scavenge Air Pressure)</h4>

 <p><strong>الأعراض:</strong></p>
 <ul>
  <li>انخفاض ضغط الهواء في مستقبل الشحن.</li>
  <li>ضعف قدرة المحرك.</li>
  <li>ارتفاع حرارة العادم.</li>
  <li>احتمال ظهور دخان أسود.</li>
 </ul>

 <p><strong>الأسباب المحتملة:</strong></p>
 <ol>
  <li>اتساخ فلتر هواء التيربو.</li>
  <li>اتساخ ضاغط الشاحن التوربيني.</li>
  <li>تسرب هواء الشحن من الأنابيب أو الوصلات.</li>
  <li>اتساخ مبرد هواء الشحن (Air Cooler).</li>
  <li>ضعف أداء الشاحن التوربيني (Turbocharger).</li>
 </ol>

 <p><strong>طريقة الفحص:</strong></p>
 <ol>
  <li>تسجيل ضغط هواء الشحن ومقارنته بالقيم المرجعية.</li>
  <li>فحص فرق الضغط عبر الفلتر والمبرد.</li>
  <li>فحص الوصلات والتسربات.</li>
  <li>فحص حالة التيربو وفق تعليمات المصنع.</li>
 </ol>

 <p><strong>الإجراء التصحيحي:</strong></p>
 <p>
 تنظيف أو صيانة الجزء المتسبب، وإصلاح التسربات، وفحص
 التيربو والمبرد حسب تعليمات الصيانة.
 </p>


 <h4>16.3 ارتفاع حرارة بطانة الأسطوانة (High Cylinder Liner Temperature)</h4>

 <p><strong>الأعراض:</strong></p>
 <ul>
  <li>ارتفاع قراءة حرارة البطانة.</li>
  <li>اختلاف درجة حرارة أسطوانة عن بقية الأسطوانات.</li>
  <li>احتمال ظهور علامات احتكاك أو تآكل غير طبيعي.</li>
 </ul>

 <p><strong>الأسباب المحتملة:</strong></p>
 <ol>
  <li>انخفاض تدفق مياه التبريد.</li>
  <li>وجود ترسبات داخل مجاري التبريد.</li>
  <li>خلل في ضبط نظام التبريد.</li>
  <li>ضعف التزييت الأسطواني.</li>
  <li>احتكاك غير طبيعي بين المكبس والبطانة.</li>
 </ol>

 <p><strong>طريقة الفحص:</strong></p>
 <ol>
  <li>مراقبة درجات حرارة البطانة ومقارنتها.</li>
  <li>فحص ضغط وتدفق مياه التبريد.</li>
  <li>مراجعة معدل استهلاك زيت الأسطوانات.</li>
  <li>فحص البطانة والمكبس عند الحاجة ووفق إجراءات العزل.</li>
 </ol>


 <h4>16.4 ارتفاع حرارة المكبس (High Piston Temperature)</h4>

 <p><strong>الأسباب المحتملة:</strong></p>
 <ol>
  <li>ضعف تدفق زيت تبريد المكبس.</li>
  <li>انسداد أو تلوث مجاري التبريد.</li>
  <li>خلل في مضخة زيت تبريد المكبس.</li>
  <li>احتراق غير طبيعي.</li>
  <li>تشغيل المحرك خارج حدود الحمل المسموح بها.</li>
 </ol>

 <p><strong>طريقة الفحص:</strong></p>
 <ul>
  <li>مراجعة ضغط وتدفق زيت تبريد المكبس.</li>
  <li>مقارنة قراءات حرارة المكابس.</li>
  <li>فحص نظام التبريد.</li>
  <li>مراجعة إنذارات المحرك وسجل التشغيل.</li>
 </ul>


 <h4>16.5 تسرب غازات الاحتراق (Blow-by)</h4>

 <p><strong>الأعراض:</strong></p>
 <ul>
  <li>ارتفاع غازات علبة المرفق (Crankcase).</li>
  <li>ارتفاع ضغط علبة المرفق.</li>
  <li>احتمال ارتفاع حرارة أجزاء المكبس أو البطانة.</li>
 </ul>

 <p><strong>الأسباب المحتملة:</strong></p>
 <ol>
  <li>تآكل حلقات المكبس (Piston Rings).</li>
  <li>كسر أو تلف حلقات المكبس.</li>
  <li>تآكل بطانة الأسطوانة.</li>
  <li>ضعف إحكام الحلقات.</li>
 </ol>

 <p><strong>طريقة الفحص:</strong></p>
 <ul>
  <li>مراجعة ضغط علبة المرفق.</li>
  <li>مراجعة نظام تهوية علبة المرفق.</li>
  <li>فحص المكبس والحلقات والبطانة وفق إجراءات المصنع.</li>
 </ul>


 <h4>16.6 مشاكل صمام العادم (Exhaust Valve Problems)</h4>

 <p><strong>الأعراض المحتملة:</strong></p>
 <ul>
  <li>ارتفاع حرارة العادم.</li>
  <li>تسرب غازات الاحتراق.</li>
  <li>ضعف إحكام الأسطوانة.</li>
  <li>ظهور إنذار متعلق بتشغيل الصمام في المحركات المزودة بنظام مراقبة.</li>
 </ul>

 <p><strong>الأسباب المحتملة:</strong></p>
 <ol>
  <li>تآكل مقعد الصمام (Valve Seat).</li>
  <li>ترسب الكربون.</li>
  <li>خلل في نظام تشغيل الصمام.</li>
  <li>ضعف تبريد الصمام.</li>
  <li>تلف أجزاء الصمام أو مكوناته.</li>
 </ol>

 <p><strong>طريقة الفحص:</strong></p>
 <ul>
  <li>مراجعة درجات حرارة العادم.</li>
  <li>مراجعة إشارات نظام تشغيل الصمام.</li>
  <li>فحص حركة الصمام وإحكامه حسب تعليمات المصنع.</li>
 </ul>


 <h4>16.7 اختلاف درجات حرارة الأسطوانات (Cylinder Temperature Difference)</h4>

 <p><strong>الأسباب المحتملة:</strong></p>
 <ol>
  <li>اختلاف كمية الوقود المحقونة.</li>
  <li>خلل في أحد الحاقنات.</li>
  <li>اختلاف ضغط الانضغاط.</li>
  <li>اختلاف ظروف هواء الشحن.</li>
  <li>خلل في صمام العادم.</li>
 </ol>

 <p><strong>طريقة الفحص:</strong></p>
 <ol>
  <li>مقارنة درجات حرارة العادم.</li>
  <li>مراجعة ضغط الأسطوانات.</li>
  <li>فحص الحاقنات.</li>
  <li>مراجعة ضغط هواء الشحن.</li>
  <li>فحص صمام العادم عند وجود مؤشرات تدل على خلله.</li>
 </ol>


 <h4>16.8 الدخان الأسود (Black Smoke)</h4>

 <p><strong>الأسباب المحتملة:</strong></p>
 <ol>
  <li>زيادة الوقود مقارنة بكمية الهواء المتاحة.</li>
  <li>انخفاض ضغط هواء الشحن.</li>
  <li>اتساخ مبرد هواء الشحن.</li>
  <li>خلل في الحاقن أو جودة رش الوقود.</li>
  <li>زيادة الحمل أو تغير ظروف التشغيل.</li>
 </ol>

 <p><strong>الفحص:</strong></p>
 <p>
 مراجعة ضغط هواء الشحن وحالة التيربو والمبرد، ومقارنة
 درجات حرارة العادم وفحص نظام الحقن وفق تعليمات المصنع.
 </p>


 <h3>17. جدول تشخيص سريع للأعطال</h3>

 <table>
  <tr>
   <th>المشكلة</th>
   <th>أول النقاط التي يجب مراجعتها</th>
  </tr>
  <tr>
   <td>ضعف قدرة المحرك</td>
   <td>نظام الوقود وهواء الشحن.</td>
  </tr>
  <tr>
   <td>ارتفاع حرارة العادم</td>
   <td>الحقن والاحتراق وصمام العادم.</td>
  </tr>
  <tr>
   <td>انخفاض Pcomp</td>
   <td>إحكام الأسطوانة والحلقات والبطانة والصمام.</td>
  </tr>
  <tr>
   <td>انخفاض ضغط الشحن</td>
   <td>التيربو والمبرد والتسربات والفلتر.</td>
  </tr>
  <tr>
   <td>ارتفاع حرارة البطانة</td>
   <td>مياه التبريد والتزييت.</td>
  </tr>
  <tr>
   <td>ارتفاع حرارة المكبس</td>
   <td>زيت تبريد المكبس وتدفقه.</td>
  </tr>
  <tr>
   <td>دخان أسود</td>
   <td>كمية الوقود والهواء وجودة الاحتراق.</td>
  </tr>
  <tr>
   <td>اختلاف حرارة الأسطوانات</td>
   <td>الحاقنات وضغط الأسطوانات وظروف الهواء.</td>
  </tr>
 </table>

 <div class="note">
  هذا الجدول يحدد نقاط بداية الفحص وليس تشخيصاً نهائياً.
  يجب ربط كل عرض بالقراءات والإنذارات وظروف تشغيل المحرك.
 </div>


 <h3>18. الصيانة الوقائية (Preventive Maintenance)</h3>

 <ol>
  <li>تسجيل درجات حرارة العادم لكل أسطوانة ومراجعة الاختلافات.</li>
  <li>مراقبة ضغط هواء الشحن.</li>
  <li>متابعة ضغط وحرارة مياه التبريد.</li>
  <li>مراقبة استهلاك زيت الأسطوانات.</li>
  <li>فحص حالة الشاحن التوربيني.</li>
  <li>فحص وتنظيف مبرد هواء الشحن وفق برنامج الصيانة.</li>
  <li>فحص صمامات العادم حسب ساعات التشغيل.</li>
  <li>فحص الحاقنات وفق تعليمات الشركة المصنعة.</li>
  <li>متابعة ضغط علبة المرفق وإنذارات ضباب الزيت.</li>
  <li>تسجيل القراءات ومقارنتها بالسجلات السابقة.</li>
 </ol>


 <h3>19. السلامة أثناء الفحص والصيانة (Safety)</h3>

 <div class="note">
  تحذير: المحركات البحرية الكبيرة تحتوي على أجزاء متحركة
  وأنظمة وقود وزيت وهواء ومياه تحت ضغط ودرجات حرارة مرتفعة.
  يجب تطبيق إجراءات العزل والتصريح بالعمل قبل بدء الصيانة.
 </div>

 <ul>
  <li>تطبيق إجراءات عزل المحرك (Lockout / Tagout).</li>
  <li>عدم فتح أبواب التفتيش أو علبة المرفق أثناء تشغيل المحرك.</li>
  <li>عدم تجاهل إنذار ضباب الزيت (Oil Mist Detector).</li>
  <li>عدم تجاوز حدود الإنذارات والإيقاف المحددة من المصنع.</li>
  <li>تفريغ الضغط والتأكد من درجة الحرارة الآمنة قبل فتح أي نظام.</li>
  <li>عدم فحص تسرب الوقود عالي الضغط باليد.</li>
  <li>استخدام معدات الوقاية الشخصية المناسبة.</li>
  <li>اتباع دليل المحرك وإجراءات السلامة الخاصة بالسفينة.</li>
 </ul>


 <h3>20. أسئلة المراجعة (Review Questions)</h3>

 <ol>
  <li>كم دورة لعمود المرفق يحتاج المحرك ثنائي الأشواط لإكمال دورة التشغيل؟</li>
  <li>ما الفرق بين النقطة الميتة العليا TDC والنقطة الميتة السفلى BDC؟</li>
  <li>ماذا يحدث للهواء داخل الأسطوانة أثناء شوط الضغط؟</li>
  <li>ما وظيفة الحاقن (Fuel Injector)؟</li>
  <li>كيف تتحول قوة الاحتراق إلى حركة دورانية؟</li>
  <li>لماذا يفتح صمام العادم قبل وصول المكبس إلى BDC؟</li>
  <li>ما وظيفة منافذ هواء الشحن؟</li>
  <li>ما المقصود بعملية Scavenging؟</li>
  <li>ما الفرق بين Pcomp وPmax؟</li>
  <li>ما الأسباب المحتملة لانخفاض ضغط هواء الشحن؟</li>
  <li>ما الأسباب المحتملة لارتفاع حرارة العادم في أسطوانة واحدة؟</li>
  <li>ما أهمية متابعة ضغط علبة المرفق؟</li>
  <li>اذكر ثلاث ميزات وثلاث سلبيات للمحرك ثنائي الأشواط.</li>
 </ol>


 <h3>21. المصطلحات الفنية (Technical Terms)</h3>

 <table>
  <tr><th>English Term</th><th>المعنى بالعربية</th></tr>
  <tr><td>Two-Stroke Engine</td><td>محرك ثنائي الأشواط</td></tr>
  <tr><td>Compression</td><td>الانضغاط</td></tr>
  <tr><td>Expansion</td><td>التمدد</td></tr>
  <tr><td>Power Stroke</td><td>شوط القدرة</td></tr>
  <tr><td>Scavenging</td><td>طرد غازات العادم وإدخال الهواء</td></tr>
  <tr><td>Exhaust Valve</td><td>صمام العادم</td></tr>
  <tr><td>Scavenge Ports</td><td>منافذ هواء الشحن</td></tr>
  <tr><td>Fuel Injector</td><td>حاقن الوقود</td></tr>
  <tr><td>Turbocharger</td><td>الشاحن التوربيني</td></tr>
  <tr><td>Cylinder Liner</td><td>بطانة الأسطوانة</td></tr>
  <tr><td>Piston Rings</td><td>حلقات المكبس</td></tr>
  <tr><td>Connecting Rod</td><td>ذراع التوصيل</td></tr>
  <tr><td>Crankshaft</td><td>عمود المرفق</td></tr>
  <tr><td>Blowdown</td><td>التفريغ الأولي لغازات الأسطوانة</td></tr>
  <tr><td>Blow-by</td><td>تسرب غازات الاحتراق</td></tr>
  <tr><td>Pcomp</td><td>ضغط نهاية الانضغاط</td></tr>
  <tr><td>Pmax</td><td>أقصى ضغط احتراق</td></tr>
  <tr><td>Scavenge Air Receiver</td><td>مستقبل هواء الشحن</td></tr>
  <tr><td>Charge Air Cooler</td><td>مبرد هواء الشحن</td></tr>
  <tr><td>Uniflow Scavenging</td><td>طرد الغازات بالتدفق أحادي الاتجاه</td></tr>
 </table>


 <h3>22. خلاصة الدرس (Conclusion)</h3>

 <p>
 يعتمد المحرك البحري ثنائي الأشواط على التنسيق بين حركة المكبس،
 وحقن الوقود، والاحتراق، وصمام العادم، ومنافذ هواء الشحن.
 وتتم دورة التشغيل خلال دورة واحدة لعمود المرفق.
 </p>

 <p>
 إن فهم هذه العمليات والضغوط ودرجات الحرارة المرتبطة بها
 يساعد على فهم تشغيل المحرك وتشخيص الأعطال ومتابعة الصيانة
 بطريقة صحيحة وآمنة.
 </p>

 <div class="note">
  ملاحظة فنية مهمة: زوايا التوقيت وحدود الضغوط ودرجات الحرارة
  تختلف حسب طراز المحرك والشركة المصنعة. يجب الرجوع إلى دليل
  المحرك وعدم استخدام قيم عامة لتعديل توقيت الحقن أو تشغيل المحرك.
 </div>


 <h3>مراجع ورسومات تعليمية</h3>

 <ul>
  <li>
   <a href="https://commons.wikimedia.org/wiki/Category:Two-stroke_engines"
      target="_blank" rel="noopener">
      Wikimedia Commons – رسومات المحركات ثنائية الأشواط
   </a>
  </li>
  <li>
   <a href="https://www.frontiersin.org/journals/energy-research"
      target="_blank" rel="noopener">
      Frontiers – أبحاث هندسة الطاقة والمحركات
   </a>
  </li>
  <li>
   <a href="https://www.man-es.com/marine"
      target="_blank" rel="noopener">
      MAN Energy Solutions – المحركات البحرية
   </a>
  </li>
 </ul>

 <p class="image-caption">
  ملاحظة: الصور والرسومات التعليمية في هذا الدرس تعتمد على
  مصادر خارجية، وقد يتطلب ظهورها اتصالاً بالإنترنت.
 </p>

`,

fuel:`
 
<h2>نظام الوقود والحقن (Fuel Oil & Fuel Injection System)</h2>

<p>
يُعد نظام الوقود والحقن من أهم الأنظمة في محركات الديزل البحرية. وتتمثل وظيفته في تخزين الوقود ونقله ومعالجته وتجهيزه، ثم إدخاله إلى الأسطوانات بالكمية والضغط والتوقيت المناسبين لضمان احتراق جيد وأداء مستقر للمحرك.
</p>

<h3>1. أنواع الوقود البحري (Marine Fuel Types)</h3>
<ul>
<li><strong>HFO - Heavy Fuel Oil:</strong> زيت الوقود الثقيل، يتميز بلزوجة مرتفعة ويحتاج عادةً إلى التسخين والمعالجة.</li>
<li><strong>VLSFO - Very Low Sulphur Fuel Oil:</strong> وقود بحري منخفض الكبريت.</li>
<li><strong>MGO - Marine Gas Oil:</strong> زيت الغاز البحري، من أنواع الوقود المقطر.</li>
<li><strong>MDO - Marine Diesel Oil:</strong> زيت الديزل البحري.</li>
</ul>
<p>تختلف خصائص الوقود ودرجة تسخينه ولزوجته حسب المورد ومواصفات الوقود وتعليمات الشركة المصنعة للمحرك.</p>

<h3>2. مسار الوقود البحري الكامل (Marine Fuel Oil Flow)</h3>
<p>يمر الوقود عادةً بالمراحل التالية قبل وصوله إلى الأسطوانة:</p>

<figure style="margin:20px 0;text-align:center;">
<svg viewBox="0 0 760 510" style="width:100%;height:auto;background:#f4f7fa;border-radius:12px;" xmlns="http://www.w3.org/2000/svg">
<defs>
<marker id="fuelarrow" markerWidth="8" markerHeight="8" refX="6" refY="3" orient="auto"><path d="M0 0 L6 3 L0 6" fill="#d9ad50"/></marker>
</defs>
<g fill="#0c2948" stroke="#d9ad50" stroke-width="2">
<rect x="250" y="15" width="260" height="48" rx="8"/>
<rect x="250" y="85" width="260" height="48" rx="8"/>
<rect x="250" y="155" width="260" height="48" rx="8"/>
<rect x="250" y="225" width="260" height="48" rx="8"/>
<rect x="250" y="295" width="260" height="48" rx="8"/>
<rect x="250" y="365" width="260" height="48" rx="8"/>
<rect x="250" y="435" width="260" height="48" rx="8"/>
</g>
<g fill="white" font-size="17" text-anchor="middle" font-weight="bold">
<text x="380" y="45">Storage Tank</text>
<text x="380" y="115">Settling Tank</text>
<text x="380" y="185">Purifier</text>
<text x="380" y="255">Service Tank</text>
<text x="380" y="325">Booster Pump & Heater</text>
<text x="380" y="395">Fine Filter & Injection Pump</text>
<text x="380" y="465">Fuel Injector → Cylinder</text>
</g>
<g stroke="#d9ad50" stroke-width="4" fill="none" marker-end="url(#fuelarrow)">
<path d="M380 63 V82"/>
<path d="M380 133 V152"/>
<path d="M380 203 V222"/>
<path d="M380 273 V292"/>
<path d="M380 343 V362"/>
<path d="M380 413 V432"/>
</g>
<text x="530" y="190" font-size="12" fill="#0c2948">Water & sludge</text>
<path d="M510 180 H620" stroke="#b65b45" stroke-width="2"/>
<text x="530" y="410" font-size="12" fill="#0c2948">High pressure</text>
</svg>
<figcaption style="color:#d9ad50;margin-top:8px;">الشكل 1: المسار النموذجي للوقود البحري (Marine Fuel Oil Flow)</figcaption>
</figure>

<ol>
<li><strong>Storage Tank:</strong> خزان تخزين الوقود.</li>
<li><strong>Transfer Pump:</strong> مضخة نقل الوقود.</li>
<li><strong>Settling Tank:</strong> خزان الترسيب.</li>
<li><strong>Purifier:</strong> الفاصل الزيتي.</li>
<li><strong>Service Tank:</strong> خزان الخدمة.</li>
<li><strong>Booster Pump:</strong> مضخة التغذية والتدوير.</li>
<li><strong>Fuel Heater:</strong> سخان الوقود.</li>
<li><strong>Fine Filter:</strong> المرشح الدقيق.</li>
<li><strong>Injection Pump:</strong> مضخة الحقن حسب تصميم المحرك.</li>
<li><strong>Fuel Injector:</strong> حاقن الوقود.</li>
</ol>
<p>قد يعود الوقود الزائد أو وقود التسريب إلى خط الرجوع أو خزان مخصص وفق تصميم النظام.</p>

<h3>3. خزانات الوقود (Fuel Tanks)</h3>
<ul>
<li><strong>Storage Tank:</strong> خزان التخزين الرئيسي.</li>
<li><strong>Settling Tank:</strong> خزان الترسيب.</li>
<li><strong>Service Tank:</strong> خزان الخدمة اليومي.</li>
<li><strong>Overflow Tank:</strong> خزان الفائض.</li>
<li><strong>Drain Tank:</strong> خزان التصريف.</li>
</ul>
<p>يجب مراقبة مستوى الوقود ودرجة حرارته ووجود الماء والرواسب، وتصريف الماء وفق إجراءات السفينة.</p>

<h3>4. خزان الترسيب (Settling Tank)</h3>
<p>يُستخدم للسماح بانفصال جزء من الماء والرواسب الثقيلة عن الوقود قبل إرساله إلى الفاصل الزيتي.</p>
<p><strong>وظائفه:</strong></p>
<ul>
<li>المساعدة على ترسيب الماء والشوائب الثقيلة.</li>
<li>تجهيز الوقود لعملية الفصل بالطرد المركزي.</li>
<li>تقليل كمية الملوثات الداخلة إلى الفاصل.</li>
</ul>
<p><strong>الفحص:</strong> مستوى الوقود، درجة الحرارة، تصريف الماء، الرواسب، وصمامات التصريف.</p>

<h3>5. الفاصل الزيتي (Fuel Oil Purifier)</h3>
<p>الفاصل الزيتي جهاز يستخدم القوة الطاردة المركزية لفصل الماء والمواد الصلبة عن الوقود.</p>

<figure style="margin:20px 0;text-align:center;">
<svg viewBox="0 0 700 390" style="width:100%;height:auto;background:#f4f7fa;border-radius:12px;" xmlns="http://www.w3.org/2000/svg">
<g stroke="#d9ad50" stroke-width="3" fill="#0c2948">
<path d="M260 65 Q350 20 440 65 L470 280 Q350 350 230 280 Z"/>
<path d="M280 105 Q350 65 420 105 L435 260 Q350 305 265 260 Z" fill="#123b60"/>
<ellipse cx="350" cy="105" rx="70" ry="17" fill="#d9ad50"/>
<path d="M295 135 L405 135 M290 155 L410 155 M285 175 L415 175 M280 195 L420 195" stroke="#e9edf3" stroke-width="5"/>
<path d="M340 35 V280" stroke="#d9ad50" stroke-width="8"/>
</g>
<g stroke="#d9ad50" stroke-width="3" fill="none">
<path d="M100 125 H265"/>
<path d="M435 105 H590"/>
<path d="M440 235 H590"/>
<path d="M350 280 V345"/>
</g>
<g fill="#0c2948" font-size="17" font-weight="bold">
<text x="35" y="110">Fuel Inlet</text>
<text x="495" y="90">Clean Oil Outlet</text>
<text x="495" y="220">Water Outlet</text>
<text x="365" y="350">Sludge</text>
<text x="350" y="20" text-anchor="middle">Bowl</text>
</g>
<g fill="#d9ad50">
<circle cx="350" cy="115" r="6"/>
<circle cx="350" cy="145" r="6"/>
<circle cx="350" cy="175" r="6"/>
<circle cx="350" cy="205" r="6"/>
</g>
</svg>
<figcaption style="color:#d9ad50;margin-top:8px;">الشكل 2: رسم توضيحي مبسط للفاصل الزيتي (Purifier)</figcaption>
</figure>

<p><strong>الأجزاء الرئيسية:</strong></p>
<ul>
<li><strong>Bowl:</strong> الوعاء الدوار.</li>
<li><strong>Disc Stack:</strong> مجموعة الأقراص.</li>
<li><strong>Inlet:</strong> مدخل الوقود.</li>
<li><strong>Clean Oil Outlet:</strong> مخرج الوقود النظيف.</li>
<li><strong>Water Outlet:</strong> مخرج الماء.</li>
<li><strong>Sludge Space:</strong> مكان تجميع الرواسب.</li>
</ul>
<p><strong>طريقة العمل:</strong></p>
<ol>
<li>يدخل الوقود إلى الوعاء الدوار.</li>
<li>تؤدي سرعة الدوران إلى فصل المكونات حسب اختلاف كثافتها.</li>
<li>تتحرك المواد الصلبة الثقيلة إلى الخارج.</li>
<li>ينفصل الماء عن الوقود.</li>
<li>يخرج الوقود المنقى من المخرج المخصص.</li>
</ol>
<p><strong>أعطال محتملة:</strong></p>
<ul>
<li>خروج الماء مع الوقود النظيف.</li>
<li>اهتزاز الفاصل.</li>
<li>انسداد الأقراص.</li>
<li>عدم إتمام تفريغ الرواسب.</li>
<li>تلف موانع التسرب.</li>
</ul>
<p><strong>ملاحظة:</strong> الفاصل لا يزيل الكبريت من الوقود، ولا يزيل جميع الملوثات الدقيقة؛ لذلك توجد مرشحات في مراحل أخرى من النظام.</p>

<h3>6. مضخات نقل الوقود (Fuel Transfer Pumps)</h3>
<p>تقوم بنقل الوقود بين الخزانات، مثل نقله من خزان التخزين إلى خزان الترسيب.</p>
<p><strong>الأجزاء:</strong></p>
<ul>
<li>Electric Motor: المحرك الكهربائي.</li>
<li>Pump Casing: جسم المضخة.</li>
<li>Shaft: عمود الإدارة.</li>
<li>Mechanical Seal: مانع التسرب.</li>
<li>Suction & Discharge: خط السحب والطرد.</li>
</ul>
<p><strong>الأعطال:</strong> ضعف التصريف، دخول الهواء، انسداد السحب، تسرب الوقود، وتلف المحامل.</p>

<h3>7. سخانات الوقود (Fuel Heaters)</h3>
<p>تستخدم سخانات الوقود لرفع درجة حرارة الوقود الثقيل وتقليل لزوجته حتى يصبح مناسباً للضخ والحقن.</p>
<ul>
<li><strong>Steam Heater:</strong> سخان يعمل بالبخار.</li>
<li><strong>Thermal Oil Heater:</strong> سخان يستخدم الزيت الحراري.</li>
<li><strong>Temperature Sensor:</strong> حساس درجة الحرارة.</li>
<li><strong>Control Valve:</strong> صمام التحكم.</li>
</ul>
<p>ضعف التسخين قد يؤدي إلى ارتفاع اللزوجة وصعوبة مرور الوقود عبر المرشحات ومعدات الحقن. أما التسخين الزائد فقد يؤدي إلى انخفاض اللزوجة عن المطلوب.</p>

<h3>8. التحكم باللزوجة (Viscosity Control)</h3>
<p>اللزوجة هي مقاومة السائل للجريان. وتؤثر في تدفق الوقود وجودة رشه داخل الأسطوانة.</p>
<ul>
<li><strong>Viscosity Sensor:</strong> حساس اللزوجة.</li>
<li><strong>Viscosity Controller:</strong> جهاز التحكم باللزوجة.</li>
<li><strong>Temperature Control:</strong> التحكم بدرجة الحرارة.</li>
</ul>
<p>يقوم جهاز التحكم بتعديل التسخين حسب اللزوجة المطلوبة. تختلف القيم التشغيلية حسب نوع الوقود والمحرك، ولذلك يجب الرجوع إلى دليل المصنع.</p>

<h3>9. مضخات التغذية والتدوير (Supply & Booster Pumps)</h3>
<p>توفر هذه المضخات تدفق الوقود وضغط التغذية المطلوبين لنظام المحرك.</p>
<ul>
<li><strong>Transfer Pump:</strong> تنقل الوقود بين الخزانات.</li>
<li><strong>Supply Pump:</strong> توفر الوقود إلى دائرة التغذية.</li>
<li><strong>Booster Pump:</strong> تضخ الوقود ضمن دائرة التغذية والتدوير.</li>
<li><strong>Circulating Pump:</strong> تحافظ على دوران الوقود في النظام.</li>
</ul>
<p>يجب عدم الخلط بين مضخة التغذية ومضخة الحقن عالية الضغط.</p>

<h3>10. مضخة حقن الوقود (Fuel Injection Pump)</h3>
<p>في النظام الميكانيكي التقليدي تقوم المضخة بضغط الوقود وإرسال كمية محددة إلى الحاقن في التوقيت المطلوب.</p>

<figure style="margin:20px 0;text-align:center;">
<svg viewBox="0 0 700 380" style="width:100%;height:auto;background:#f4f7fa;border-radius:12px;" xmlns="http://www.w3.org/2000/svg">
<rect x="220" y="55" width="260" height="260" rx="20" fill="#0c2948" stroke="#d9ad50" stroke-width="4"/>
<rect x="290" y="90" width="120" height="180" rx="12" fill="#123b60" stroke="#d9ad50" stroke-width="3"/>
<rect x="325" y="120" width="50" height="100" fill="#d9ad50"/>
<path d="M350 220 V290" stroke="#e9edf3" stroke-width="12"/>
<path d="M350 290 L325 325 L375 325 Z" fill="#d9ad50"/>
<path d="M100 145 H290" stroke="#d9ad50" stroke-width="5"/>
<path d="M410 145 H590" stroke="#d9ad50" stroke-width="5"/>
<g fill="#0c2948" font-size="17" font-weight="bold">
<text x="35" y="125">Fuel Inlet</text>
<text x="490" y="125">High Pressure Outlet</text>
<text x="350" y="35" text-anchor="middle">Pump Body</text>
<text x="350" y="355" text-anchor="middle">Plunger & Cam Mechanism</text>
</g>
</svg>
<figcaption style="color:#d9ad50;margin-top:8px;">الشكل 3: رسم توضيحي لمضخة حقن الوقود</figcaption>
</figure>

<p><strong>الأجزاء الشائعة:</strong></p>
<ul>
<li><strong>Plunger:</strong> مكبس الضخ.</li>
<li><strong>Barrel:</strong> أسطوانة المكبس.</li>
<li><strong>Delivery Valve:</strong> صمام التسليم.</li>
<li><strong>Camshaft:</strong> عمود الكامات في الأنظمة التي تستخدمه.</li>
<li><strong>Fuel Rack:</strong> مسطرة التحكم بكمية الوقود في بعض الأنظمة.</li>
</ul>
<p>تختلف طريقة عمل المضخة في المحركات الإلكترونية وأنظمة القضيب المشترك عن المضخة الميكانيكية التقليدية.</p>

<h3>11. حاقن الوقود (Fuel Injector)</h3>
<p>الحاقن هو الجزء المسؤول عن إدخال الوقود إلى غرفة الاحتراق على شكل رذاذ دقيق.</p>

<figure style="margin:20px 0;text-align:center;">
<svg viewBox="0 0 700 450" style="width:100%;height:auto;background:#f4f7fa;border-radius:12px;" xmlns="http://www.w3.org/2000/svg">
<rect x="275" y="45" width="150" height="260" rx="22" fill="#0c2948" stroke="#d9ad50" stroke-width="4"/>
<rect x="310" y="70" width="80" height="150" rx="10" fill="#123b60" stroke="#e9edf3" stroke-width="2"/>
<path d="M350 90 V245" stroke="#d9ad50" stroke-width="9"/>
<path d="M315 135 H385" stroke="#e9edf3" stroke-width="7"/>
<path d="M315 160 H385" stroke="#e9edf3" stroke-width="7"/>
<path d="M330 305 L350 355 L370 305" fill="#d9ad50" stroke="#0c2948" stroke-width="3"/>
<g stroke="#d9ad50" stroke-width="3" fill="none">
<path d="M425 85 H560"/>
<path d="M390 145 H560"/>
<path d="M370 330 H560"/>
<path d="M350 355 L300 415"/>
</g>
<g fill="#0c2948" font-size="17" font-weight="bold">
<text x="565" y="90">Injector Body</text>
<text x="565" y="150">Spring & Needle</text>
<text x="565" y="335">Nozzle</text>
<text x="180" y="420">Spray Holes</text>
</g>
<path d="M350 355 L320 405 M350 355 L340 415 M350 355 L360 415 M350 355 L380 405" stroke="#d9ad50" stroke-width="3"/>
</svg>
<figcaption style="color:#d9ad50;margin-top:8px;">الشكل 4: رسم توضيحي لمكونات حاقن الوقود</figcaption>
</figure>

<p><strong>الأجزاء الرئيسية:</strong></p>
<ul>
<li><strong>Injector Body:</strong> جسم الحاقن.</li>
<li><strong>Nozzle:</strong> فوهة الحاقن.</li>
<li><strong>Needle Valve:</strong> إبرة الحاقن.</li>
<li><strong>Spring:</strong> النابض.</li>
<li><strong>Fuel Inlet:</strong> مدخل الوقود.</li>
<li><strong>Spray Holes:</strong> فتحات الرش.</li>
</ul>
<p><strong>طريقة العمل في الحاقن الميكانيكي:</strong></p>
<ol>
<li>يصل الوقود المضغوط إلى الحاقن.</li>
<li>يؤثر ضغط الوقود على إبرة الحاقن.</li>
<li>عند تحقق ضغط الفتح المحدد ترتفع الإبرة.</li>
<li>يمر الوقود عبر فتحات الفوهة على شكل رذاذ.</li>
<li>عند انتهاء الحقن تعود الإبرة إلى مقعدها.</li>
</ol>

<h3>12. مراحل حقن الوقود (Fuel Injection Stages)</h3>
<ol>
<li><strong>Start of Injection:</strong> بداية الحقن.</li>
<li><strong>Atomization:</strong> تذرية الوقود.</li>
<li><strong>Fuel Mixing:</strong> اختلاط الوقود بالهواء.</li>
<li><strong>Ignition Delay:</strong> تأخر الاشتعال.</li>
<li><strong>Combustion:</strong> الاحتراق.</li>
<li><strong>End of Injection:</strong> نهاية الحقن.</li>
</ol>
<p>تؤثر كمية الوقود وتوقيت الحقن وجودة الرذاذ في ضغط الاحتراق الأقصى وحرارة العادم وأداء الأسطوانة.</p>

<h3>13. توقيت الحقن (Injection Timing)</h3>
<p>هو تحديد اللحظة التي يبدأ فيها رش الوقود داخل الأسطوانة بالنسبة إلى موضع المكبس وزاوية عمود المرفق.</p>
<ul>
<li><strong>Advanced Injection:</strong> تقديم توقيت الحقن.</li>
<li><strong>Retarded Injection:</strong> تأخير توقيت الحقن.</li>
<li><strong>Injection Duration:</strong> مدة الحقن.</li>
</ul>
<p>التوقيت غير الصحيح قد يؤثر في ضغط الاحتراق وحرارة العادم واستهلاك الوقود. لا يُعدّل دون الرجوع إلى دليل المصنع.</p>

<h3>14. الحقن الميكانيكي والإلكتروني (Mechanical & Electronic Injection)</h3>
<p><strong>الحقن الميكانيكي:</strong></p>
<ul>
<li>يعتمد على مضخة حقن ميكانيكية.</li>
<li>تتحكم الآليات الميكانيكية بكمية الوقود وتوقيته.</li>
<li>تعتمد آلية تشغيله على تصميم المضخة والمحرك.</li>
</ul>
<p><strong>الحقن الإلكتروني:</strong></p>
<ul>
<li><strong>ECU:</strong> وحدة التحكم الإلكترونية.</li>
<li><strong>Sensors:</strong> الحساسات.</li>
<li><strong>Actuators:</strong> المشغلات.</li>
<li><strong>Electronic Control:</strong> التحكم الإلكتروني.</li>
</ul>
<p>تستخدم بعض المحركات البحرية أنظمة إلكترونية للتحكم في الحقن وصمامات العادم، وتختلف التفاصيل حسب الشركة المصنعة.</p>

<h3>15. نظام القضيب المشترك (Common Rail)</h3>

<figure style="margin:20px 0;text-align:center;">
<svg viewBox="0 0 740 390" style="width:100%;height:auto;background:#f4f7fa;border-radius:12px;" xmlns="http://www.w3.org/2000/svg">
<rect x="35" y="145" width="145" height="70" rx="10" fill="#0c2948" stroke="#d9ad50" stroke-width="3"/>
<rect x="225" y="145" width="145" height="70" rx="10" fill="#0c2948" stroke="#d9ad50" stroke-width="3"/>
<rect x="415" y="100" width="245" height="45" rx="10" fill="#123b60" stroke="#d9ad50" stroke-width="3"/>
<g fill="white" font-size="17" text-anchor="middle">
<text x="107" y="185">High Pressure</text>
<text x="297" y="185">Common Rail</text>
<text x="537" y="128">Fuel Rail</text>
</g>
<path d="M180 180 H220 M370 180 L415 125" stroke="#d9ad50" stroke-width="5" fill="none"/>
<g fill="#0c2948" stroke="#d9ad50" stroke-width="3">
<rect x="450" y="225" width="55" height="75" rx="8"/>
<rect x="540" y="225" width="55" height="75" rx="8"/>
<rect x="630" y="225" width="55" height="75" rx="8"/>
</g>
<g fill="#0c2948" font-size="15" text-anchor="middle">
<text x="477" y="325">Injector 1</text>
<text x="567" y="325">Injector 2</text>
<text x="657" y="325">Injector 3</text>
</g>
<g stroke="#d9ad50" stroke-width="3" fill="none">
<path d="M477 145 V220 M567 145 V220 M657 145 V220"/>
<path d="M290 215 V350 H120 V220"/>
</g>
<rect x="40" y="35" width="150" height="55" rx="8" fill="#123b60" stroke="#d9ad50" stroke-width="2"/>
<text x="115" y="69" fill="white" font-size="17" text-anchor="middle">ECU</text>
<path d="M190 65 H530 V95" stroke="#0c2948" stroke-width="3" stroke-dasharray="7 5" fill="none"/>
<text x="355" y="50" fill="#0c2948" font-size="15">Electronic Control</text>
</svg>
<figcaption style="color:#d9ad50;margin-top:8px;">الشكل 5: رسم توضيحي لنظام Common Rail</figcaption>
</figure>

<p>في هذا النظام يتم ضغط الوقود وتخزينه في مجمع مشترك (Rail)، ثم يتم توزيعه إلى الحاقنات وفق أوامر نظام التحكم.</p>
<p><strong>الأجزاء الرئيسية:</strong></p>
<ul>
<li><strong>High Pressure Pump:</strong> مضخة الضغط العالي.</li>
<li><strong>Common Rail:</strong> مجمع الوقود المشترك.</li>
<li><strong>Pressure Sensor:</strong> حساس الضغط.</li>
<li><strong>Control Valve:</strong> صمام التحكم.</li>
<li><strong>Electronic Injector:</strong> الحاقن الإلكتروني.</li>
<li><strong>ECU:</strong> وحدة التحكم الإلكترونية.</li>
</ul>
<p>يسمح هذا النظام بالتحكم بضغط الحقن وتوقيته وكميته وفق تصميم المحرك.</p>

<h3>16. نظام القدرة الهيدروليكية للحقن (HPS)</h3>
<p>تستخدم بعض المحركات البحرية أنظمة هيدروليكية لتشغيل عناصر الحقن أو صمامات العادم.</p>
<ul>
<li><strong>HPS:</strong> نظام إمداد القدرة الهيدروليكية.</li>
<li><strong>HCU:</strong> وحدة التحكم الهيدروليكية.</li>
<li><strong>ELFI:</strong> تسمية تستخدم في بعض أنظمة الحقن الإلكتروني.</li>
<li><strong>Actuator:</strong> المشغل.</li>
</ul>
<p>هذه المصطلحات تختلف حسب الشركة المصنعة، ولا يجوز افتراض أن جميع المحركات تستخدم التصميم نفسه.</p>

<h3>17. الفرق بين ضغط التغذية وضغط الحقن</h3>
<ul>
<li><strong>Fuel Supply Pressure:</strong> ضغط تغذية الوقود.</li>
<li><strong>Injection Pressure:</strong> ضغط الحقن.</li>
<li><strong>Common Rail Pressure:</strong> ضغط مجمع الوقود.</li>
<li><strong>Hydraulic Pressure:</strong> الضغط الهيدروليكي.</li>
</ul>
<p>هذه ضغوط مختلفة تماماً، ويجب الرجوع إلى دليل المحرك لمعرفة قيمها الصحيحة.</p>

<h3>18. جودة الرش (Atomization Quality)</h3>
<p>تعني جودة الرش قدرة الحاقن على تحويل الوقود إلى قطرات دقيقة وتوزيعها بالشكل الصحيح داخل غرفة الاحتراق.</p>
<p><strong>أسباب ضعف الرش:</strong></p>
<ul>
<li>انسداد فتحات الفوهة.</li>
<li>تآكل إبرة الحاقن.</li>
<li>انخفاض ضغط الحقن.</li>
<li>ارتفاع لزوجة الوقود.</li>
<li>تلف الأجزاء الداخلية للحاقن.</li>
</ul>
<p>قد يؤدي ضعف الرش إلى احتراق غير كامل ودخان أسود وارتفاع حرارة العادم وتراكم الرواسب.</p>

<h3>19. أعطال الحاقن (Injector Faults)</h3>
<ul>
<li><strong>Nozzle Blockage:</strong> انسداد الفوهة.</li>
<li><strong>Needle Sticking:</strong> التصاق الإبرة.</li>
<li><strong>Fuel Leakage:</strong> تسرب الوقود.</li>
<li><strong>Dribbling:</strong> تقاطر الوقود.</li>
<li><strong>Poor Atomization:</strong> ضعف التذرية.</li>
<li><strong>Incorrect Opening Pressure:</strong> ضغط فتح غير صحيح في الحاقنات الميكانيكية.</li>
</ul>
<p><strong>النتائج المحتملة:</strong></p>
<ul>
<li>ارتفاع درجة حرارة العادم (EGT).</li>
<li>اختلاف حرارة العادم بين الأسطوانات.</li>
<li>دخان أسود أو أبيض غير طبيعي.</li>
<li>عدم انتظام الاحتراق.</li>
<li>انخفاض قدرة المحرك.</li>
<li>ارتفاع استهلاك الوقود.</li>
</ul>

<h3>20. فحص الحاقن (Injector Testing)</h3>
<ol>
<li>فحص الحالة الخارجية للحاقن.</li>
<li>فحص الفوهة وفتحات الرش.</li>
<li>فحص حركة الإبرة.</li>
<li>فحص التسرب.</li>
<li>فحص شكل الرش وتوزيعه.</li>
<li>فحص ضغط الفتح للحاقنات الميكانيكية.</li>
<li>مقارنة النتائج بالقيم المحددة في دليل المصنع.</li>
</ol>
<p>يجب إجراء الاختبار بمعدات مخصصة، وعدم توجيه الرش نحو الجسم.</p>

<h3>21. أعطال نظام الوقود (Fuel System Troubleshooting)</h3>
<p><strong>انخفاض ضغط الوقود:</strong></p>
<ul>
<li>انسداد المرشحات.</li>
<li>ضعف مضخة التغذية.</li>
<li>دخول الهواء إلى خط السحب.</li>
<li>انخفاض مستوى الوقود.</li>
<li>وجود تسرب في الخطوط.</li>
</ul>
<p><strong>ارتفاع لزوجة الوقود:</strong></p>
<ul>
<li>انخفاض درجة حرارة الوقود.</li>
<li>ضعف عمل السخان.</li>
<li>خلل صمام التحكم بالتسخين.</li>
</ul>
<p><strong>انخفاض اللزوجة:</strong></p>
<ul>
<li>ارتفاع درجة حرارة الوقود أكثر من المطلوب.</li>
<li>اختيار وقود غير مناسب للنظام.</li>
<li>خلل التحكم بدرجة الحرارة.</li>
</ul>
<p><strong>وجود الماء في الوقود:</strong></p>
<ul>
<li>ضعف عملية الفصل.</li>
<li>عدم تصريف الماء من الخزانات.</li>
<li>تلوث الوقود أثناء التخزين أو التزويد.</li>
</ul>
<p><strong>انسداد المرشحات:</strong></p>
<ul>
<li>تراكم الرواسب والشوائب.</li>
<li>ارتفاع فرق الضغط عبر المرشح.</li>
<li>تدهور جودة الوقود.</li>
</ul>

<h3>22. جدول تشخيص الأعطال السريع</h3>
<table>
<tr><th>العرض</th><th>السبب المحتمل</th><th>الفحص</th></tr>
<tr><td>ضغط الوقود منخفض</td><td>انسداد فلتر أو ضعف مضخة</td><td>فرق الضغط والمضخة</td></tr>
<tr><td>دخان أسود</td><td>ضعف الرش أو زيادة الوقود أو نقص الهواء</td><td>الحاقن والهواء</td></tr>
<tr><td>حرارة عادم مرتفعة</td><td>خلل الحقن أو الاحتراق</td><td>مقارنة حرارة الأسطوانات</td></tr>
<tr><td>اختلاف حرارة الأسطوانات</td><td>اختلاف الحقن أو الحمل</td><td>الحاقن وبيانات الأسطوانة</td></tr>
<tr><td>دخان أبيض</td><td>احتراق غير كامل أو وجود ماء أو أسباب أخرى</td><td>الوقود والاحتراق</td></tr>
<tr><td>صعوبة التشغيل</td><td>هواء في الوقود أو ضغط غير مناسب</td><td>التغذية والحقن</td></tr>
<tr><td>اهتزاز الفاصل</td><td>عدم اتزان أو مشكلة ميكانيكية</td><td>إيقافه وفحصه</td></tr>
</table>

<h3>23. الصيانة الوقائية (Preventive Maintenance)</h3>
<ul>
<li>مراقبة مستويات الوقود في الخزانات.</li>
<li>تصريف الماء والرواسب حسب جدول الصيانة.</li>
<li>فحص الفاصل الزيتي وتنظيفه.</li>
<li>مراقبة ضغط وفرق ضغط المرشحات.</li>
<li>مراقبة درجة حرارة الوقود ولزوجته.</li>
<li>فحص المضخات والخطوط وموانع التسرب.</li>
<li>فحص الحاقنات وفق ساعات التشغيل وتعليمات المصنع.</li>
<li>تسجيل القراءات والأعطال في سجل المحرك.</li>
</ul>

<h3>24. السلامة أثناء العمل (Safety Precautions)</h3>
<div class="note">
<ul>
<li>الوقود الثقيل الساخن قد يسبب حروقاً شديدة.</li>
<li>الوقود عالي الضغط قد يخترق الجلد ويسبب إصابة خطيرة.</li>
<li>لا تفحص تسرب الوقود باستخدام اليد.</li>
<li>لا تفتح خطوط الوقود المضغوطة أثناء التشغيل.</li>
<li>اعزل النظام وفرّغ الضغط وفق إجراءات المصنع قبل فك أي جزء.</li>
<li>استخدم معدات الوقاية الشخصية.</li>
<li>أبعد مصادر اللهب والشرر عن أماكن الوقود.</li>
<li>اتبع تصريح العمل وإجراءات العزل والتأمين المعتمدة على السفينة.</li>
</ul>
</div>

<h3>25. المصطلحات الفنية (Technical Terms)</h3>
<table>
<tr><th>المصطلح</th><th>المعنى</th></tr>
<tr><td>Fuel Oil</td><td>زيت الوقود</td></tr>
<tr><td>Transfer Pump</td><td>مضخة نقل الوقود</td></tr>
<tr><td>Settling Tank</td><td>خزان الترسيب</td></tr>
<tr><td>Service Tank</td><td>خزان الخدمة</td></tr>
<tr><td>Purifier</td><td>الفاصل الزيتي</td></tr>
<tr><td>Fuel Heater</td><td>سخان الوقود</td></tr>
<tr><td>Viscosity</td><td>اللزوجة</td></tr>
<tr><td>Fine Filter</td><td>المرشح الدقيق</td></tr>
<tr><td>Booster Pump</td><td>مضخة التغذية</td></tr>
<tr><td>Injection Pump</td><td>مضخة الحقن</td></tr>
<tr><td>Fuel Injector</td><td>حاقن الوقود</td></tr>
<tr><td>Nozzle</td><td>فوهة الحاقن</td></tr>
<tr><td>Needle Valve</td><td>إبرة الحاقن</td></tr>
<tr><td>Atomization</td><td>تذرية الوقود</td></tr>
<tr><td>Injection Timing</td><td>توقيت الحقن</td></tr>
<tr><td>Common Rail</td><td>مجمع الوقود المشترك</td></tr>
<tr><td>Fuel Leakage</td><td>تسرب الوقود</td></tr>
<tr><td>Opening Pressure</td><td>ضغط الفتح</td></tr>
</table>

<h3>26. أسئلة المراجعة (Review Questions)</h3>
<ol>
<li>ما الفرق بين خزان الترسيب وخزان الخدمة؟</li>
<li>ما وظيفة الفاصل الزيتي؟</li>
<li>هل يستطيع الفاصل إزالة الكبريت من الوقود؟</li>
<li>ما الفرق بين مضخة التغذية ومضخة الحقن؟</li>
<li>لماذا يحتاج الوقود الثقيل إلى التسخين؟</li>
<li>ما أهمية التحكم بلزوجة الوقود؟</li>
<li>ما وظيفة إبرة الحاقن؟</li>
<li>ما المقصود بتذرية الوقود؟</li>
<li>ما الفرق بين الحقن الميكانيكي والإلكتروني؟</li>
<li>ما وظيفة نظام Common Rail؟</li>
<li>ما الأسباب المحتملة لارتفاع حرارة العادم؟</li>
<li>ما الإجراءات الأساسية قبل فك خط وقود عالي الضغط؟</li>
</ol>

<h3>الخلاصة (Conclusion)</h3>
<p>
يعتمد نجاح نظام الوقود والحقن على جودة الوقود ومعالجته الصحيحة وكفاءة المضخات والفواصل والمرشحات والسخانات وسلامة نظام الحقن والحاقنات. إن مراقبة الضغط والحرارة واللزوجة ودرجات حرارة العادم تساعد على اكتشاف الأعطال مبكراً والمحافظة على كفاءة المحرك وسلامته.
</p>

`,

lube:`
 
<h2>نظام زيت التزييت (Lubricating Oil System)</h2>

<p>
يُعد نظام زيت التزييت من أهم الأنظمة المساعدة في المحركات البحرية. فهو المسؤول عن تقليل الاحتكاك والتآكل بين الأجزاء المتحركة، والمساعدة في تبريد بعض المكونات، وتنظيف الأسطح الداخلية، وحماية المحامل من التلف.
</p>

<div style="background:#102b46;padding:14px;border-radius:10px;margin:15px 0;border-right:4px solid #d9ad50">
<strong style="color:#e4bd68">أهداف هذا الدرس</strong>
<ul>
<li>فهم دورة زيت التزييت من الخزان إلى المحرك والعودة.</li>
<li>معرفة وظيفة المضخات والفلاتر والمبردات.</li>
<li>فهم نظام تنقية الزيت (Purification).</li>
<li>التمييز بين زيت النظام وزيت الأسطوانات.</li>
<li>تشخيص انخفاض ضغط الزيت وارتفاع حرارته.</li>
<li>معرفة الفحوصات والصيانة والسلامة.</li>
</ul>
</div>

<h3>1. وظيفة زيت التزييت (Functions of Lubricating Oil)</h3>

<p>يقوم زيت التزييت بعدة وظائف أساسية داخل المحرك:</p>
<ol>
<li><strong>تقليل الاحتكاك (Friction Reduction):</strong> تكوين طبقة زيتية تفصل بين الأسطح المتحركة.</li>
<li><strong>تقليل التآكل (Wear Reduction):</strong> حماية المحامل وعمود المرفق والأجزاء المتحركة.</li>
<li><strong>التبريد (Cooling):</strong> نقل الحرارة بعيداً عن بعض الأجزاء، وقد يستخدم لتبريد المكابس حسب تصميم المحرك.</li>
<li><strong>التنظيف (Cleaning):</strong> حمل الرواسب والكربون والجزيئات الدقيقة إلى الفلاتر أو أجهزة التنقية.</li>
<li><strong>منع الصدأ (Corrosion Protection):</strong> حماية الأسطح المعدنية من التآكل.</li>
<li><strong>إحكام الخلوصات (Sealing):</strong> المساعدة في تحسين الإحكام بين بعض الأسطح المتقابلة.</li>
</ol>

<h3>2. أنواع أنظمة التزييت البحرية</h3>

<p>تختلف أنظمة التزييت حسب حجم المحرك وتصميمه والشركة المصنعة.</p>

<h4>أولاً: نظام التزييت الدائري (System Oil / Circulating Oil)</h4>
<p>
يُستخدم لتزييت المحامل الرئيسية (Main Bearings)، ومحامل عمود المرفق (Crankpin Bearings)، ومحامل الرأس المتصالب (Crosshead Bearings) في المحركات التي تستخدم هذا التصميم، بالإضافة إلى أجزاء أخرى حسب نوع المحرك.
</p>

<h4>ثانياً: زيت الأسطوانات (Cylinder Oil)</h4>
<p>
يُستخدم في كثير من محركات الديزل البحرية الكبيرة ثنائية الأشواط لتزييت بطانة الأسطوانة (Cylinder Liner) وحلقات المكبس (Piston Rings). ويُحقن بجرعات محددة بواسطة نظام تزييت الأسطوانات.
</p>

<div style="background:#102b46;padding:12px;border-radius:9px;margin:12px 0">
<strong style="color:#e4bd68">ملاحظة مهمة</strong>
<p>لا تخلط بين زيت النظام (System Oil) وزيت الأسطوانات (Cylinder Oil). في كثير من محركات الديزل البحرية ثنائية الأشواط يكون لكل منهما خزان ووظيفة ومواصفات مختلفة. اتبع دائماً دليل المحرك.</p>
</div>

<h3>3. مسار زيت التزييت الرئيسي (Main Lubricating Oil Circuit)</h3>

<p>في نظام نموذجي لمحرك بحري كبير ذي خزان تصريف منفصل (Dry Sump)، تكون دورة الزيت كالتالي:</p>

<div style="background:#0b2038;padding:15px;border-radius:10px;text-align:center;color:#fff;line-height:2.2">
<div style="border:1px solid #d9ad50;padding:8px;border-radius:6px">خزان الزيت الدائري<br><strong>LO Circulating / Drain Tank</strong></div>
<div style="color:#d9ad50">↓</div>
<div style="border:1px solid #6386a5;padding:8px;border-radius:6px">مصفاة السحب<br><strong>Suction Strainer</strong></div>
<div style="color:#d9ad50">↓</div>
<div style="border:1px solid #6386a5;padding:8px;border-radius:6px">مضخة زيت التزييت<br><strong>LO Pump</strong></div>
<div style="color:#d9ad50">↓</div>
<div style="border:1px solid #6386a5;padding:8px;border-radius:6px">مبرد الزيت<br><strong>LO Cooler</strong></div>
<div style="color:#d9ad50">↓</div>
<div style="border:1px solid #6386a5;padding:8px;border-radius:6px">صمام التحكم الحراري<br><strong>Thermostatic Valve</strong></div>
<div style="color:#d9ad50">↓</div>
<div style="border:1px solid #6386a5;padding:8px;border-radius:6px">فلتر الزيت الدقيق<br><strong>Fine Filter</strong></div>
<div style="color:#d9ad50">↓</div>
<div style="border:1px solid #d9ad50;padding:8px;border-radius:6px">المحرك والمحامل والمكونات<br><strong>Main Engine</strong></div>
<div style="color:#d9ad50">↓</div>
<div style="border:1px solid #6386a5;padding:8px;border-radius:6px">عودة الزيت بالجاذبية<br><strong>Oil Return</strong></div>
<div style="color:#d9ad50">↓</div>
<div style="border:1px solid #d9ad50;padding:8px;border-radius:6px">خزان الزيت الدائري من جديد</div>
</div>

<p><strong>ملاحظة:</strong> هذا مخطط تعليمي مبسط. قد يتغير ترتيب المبرد والفلتر والصمام حسب تصميم المحرك، كما قد توجد فروع مستقلة لتبريد المكابس أو تزييت معدات أخرى.</p>

<h3>4. خزان زيت التزييت (LO Circulating / Drain Tank)</h3>

<p>
يُخزن فيه زيت النظام العائد من المحرك، ويكون في كثير من السفن أسفل المحرك داخل قاع غرفة المحركات.
</p>

<p><strong>وظائف الخزان:</strong></p>
<ol>
<li>تجميع الزيت الراجع من المحرك.</li>
<li>توفير كمية الزيت اللازمة لتشغيل النظام.</li>
<li>السماح بترسب بعض الشوائب والماء في القاع.</li>
<li>المساعدة في خروج الهواء والرغوة من الزيت.</li>
<li>توفير نقطة لمراقبة مستوى الزيت وأخذ العينات.</li>
</ol>

<p><strong>الفحوصات:</strong></p>
<ul>
<li>مراقبة مستوى الزيت.</li>
<li>مراقبة وجود الماء أو الرغوة.</li>
<li>ملاحظة تغير اللون أو الرائحة غير الطبيعية.</li>
<li>التأكد من عدم وجود تسربات.</li>
<li>فحص درجة حرارة الزيت عند توفر جهاز القياس.</li>
</ul>

<h3>5. مضخة زيت التزييت (Lubricating Oil Pump)</h3>

<p>
تقوم المضخة بسحب الزيت من الخزان وإرساله إلى نظام التزييت بالضغط والتدفق المطلوبين حسب تصميم المحرك.
</p>

<h4>أنواع المضخات المستخدمة</h4>
<ul>
<li><strong>Screw Pump:</strong> مضخة لولبية، شائعة في أنظمة الزيت البحرية.</li>
<li><strong>Gear Pump:</strong> مضخة تروس، تستخدم في بعض المحركات والأنظمة المساعدة.</li>
<li><strong>Centrifugal Pump:</strong> مضخة طرد مركزي، تستخدم في بعض التطبيقات وفق التصميم.</li>
</ul>

<h4>المضخة الرئيسية والاحتياطية</h4>
<ol>
<li><strong>Main LO Pump:</strong> المضخة الرئيسية أثناء التشغيل.</li>
<li><strong>Standby LO Pump:</strong> المضخة الاحتياطية التي يمكن أن تبدأ تلقائياً عند انخفاض الضغط وفق نظام التحكم.</li>
<li><strong>Pre-lubricating Pump:</strong> مضخة التزييت المسبق، توفر الزيت قبل تشغيل المحرك أو أثناء التوقف عندما يتطلب التصميم ذلك.</li>
</ol>

<div style="margin:15px 0">
<img src="https://i0.wp.com/chiefengineerlog.com/wp-content/uploads/2022/05/dsc01741.jpg?fit=2048%2C1536&amp;ssl=1" alt="Marine engine cylinder lubrication pump assembly" style="width:100%;border-radius:9px">
<p style="color:#d9ad50"><strong>صورة حقيقية:</strong> مجموعة مضخة تزييت الأسطوانات البحرية (Cylinder Lubrication Pump Assembly)، وليست مضخة التزييت الدائري الرئيسية.</p>
</div>

<h3>6. مضخة التزييت المسبق (Pre-lubricating Pump)</h3>

<p>
تُستخدم لتوفير الزيت قبل بدء دوران المحرك، أو لتدوير الزيت أثناء توقفه عندما يطلب نظام المحرك ذلك.
</p>

<p><strong>أهميتها:</strong></p>
<ol>
<li>تقليل بدء التشغيل الجاف (Dry Start).</li>
<li>توفير طبقة زيتية أولية على المحامل.</li>
<li>المساعدة في وصول الزيت إلى أجزاء المحرك قبل التشغيل.</li>
<li>المحافظة على التزييت المسبق أثناء بعض حالات التوقف.</li>
</ol>

<p>
لا تفترض أن كل المحركات تستخدم مضخة مستقلة أو تعمل بالطريقة نفسها؛ راجع تعليمات التشغيل الخاصة بالمحرك.
</p>

<h3>7. مصفاة السحب (Suction Strainer)</h3>

<p>
توجد قبل المضخة لحجز الجزيئات الكبيرة ومنع دخولها إلى المضخة.
</p>

<p><strong>علامات انسدادها:</strong></p>
<ul>
<li>انخفاض ضغط السحب.</li>
<li>زيادة فرق الضغط إن كان هناك قياس متاح.</li>
<li>صدور صوت غير طبيعي من المضخة.</li>
<li>ضعف تدفق الزيت.</li>
</ul>

<p><strong>الفحص:</strong> عزل المعدة وفق الإجراءات، والتأكد من تفريغ الضغط، ثم تنظيف المصفاة وفحصها بحثاً عن التلف أو الرواسب.</p>

<h3>8. مبرد زيت التزييت (Lubricating Oil Cooler)</h3>

<p>
يعمل على خفض حرارة الزيت والمحافظة على درجة حرارة مناسبة قبل دخوله إلى المحرك.
</p>

<p><strong>أنواع المبردات:</strong></p>
<ul>
<li><strong>Plate Type Cooler:</strong> مبرد صفائحي.</li>
<li><strong>Shell and Tube Cooler:</strong> مبرد أنابيب وغلاف.</li>
</ul>

<p><strong>كيف يعمل؟</strong></p>
<p>
يمر الزيت في مسار داخل المبرد، بينما يمر ماء التبريد في مسار منفصل. تنتقل الحرارة من الزيت إلى ماء التبريد من دون اختلاط السائلين في الحالة الطبيعية.
</p>

<p><strong>أسباب ارتفاع حرارة الزيت:</strong></p>
<ol>
<li>ضعف تدفق مياه التبريد.</li>
<li>اتساخ أسطح التبادل الحراري.</li>
<li>وجود ترسبات داخل المبرد.</li>
<li>خلل في صمام التحكم الحراري.</li>
<li>ارتفاع الحمل أو الحرارة التشغيلية للمحرك.</li>
<li>وجود خلل في تدفق الزيت أو نظام التزييت.</li>
</ol>

<h3>9. صمام التحكم الحراري (Thermostatic / Temperature Control Valve)</h3>

<p>
يتحكم في مسار الزيت بين المبرد ومسار التجاوز (Bypass)، بهدف المحافظة على درجة حرارة الزيت المطلوبة.
</p>

<p><strong>وظيفته:</strong></p>
<ul>
<li>عندما يكون الزيت بارداً، قد يسمح بمرور جزء أكبر منه عبر مسار التجاوز.</li>
<li>عندما ترتفع الحرارة، يوجه كمية أكبر عبر المبرد.</li>
<li>يساعد في استقرار درجة حرارة الزيت عند مدخل المحرك.</li>
</ul>

<p>
قد يكون الصمام ثلاثي الاتجاهات (Three-way Valve)، ويختلف تصميمه وضبطه حسب المصنع.
</p>

<h3>10. فلتر زيت التزييت (Lubricating Oil Filter)</h3>

<p>
يعمل على إزالة الجزيئات والشوائب الدقيقة من الزيت قبل وصوله إلى الأجزاء الحساسة.
</p>

<h4>أنواع الفلاتر</h4>
<ol>
<li><strong>Full Flow Filter:</strong> فلتر يمر عبره كامل تدفق الزيت المصمم له.</li>
<li><strong>Automatic Back-flushing Filter:</strong> فلتر تنظيف ذاتي يعكس أو يوجه التدفق لتنظيف عناصره حسب تصميمه.</li>
<li><strong>Duplex Filter:</strong> فلتر مزدوج يسمح بتحويل مسار الزيت بين وحدتين وفق إجراءات التشغيل.</li>
<li><strong>Bypass Filter:</strong> فلتر يعمل على فرع جانبي من التدفق لتنقية جزء من الزيت.</li>
</ol>

<p><strong>مؤشر مهم:</strong> فرق الضغط عبر الفلتر (Differential Pressure) يساعد على معرفة حالة الفلتر. ارتفاعه قد يشير إلى انسداد أو تقييد في التدفق، لكن يجب تفسير القراءة حسب تعليمات المصنع وحالة التشغيل.</p>

<h3>11. جهاز تنقية الزيت بالطرد المركزي (LO Purifier)</h3>

<p>
يستخدم لتنقية الزيت من الماء والرواسب والجزيئات الدقيقة عن طريق قوة الطرد المركزي.
</p>

<p><strong>مكونات أساسية:</strong></p>
<ul>
<li>Bowl: وعاء الفصل الدوار.</li>
<li>Disc Stack: مجموعة الأقراص.</li>
<li>Feed Pump: مضخة التغذية.</li>
<li>Heater: سخان الزيت عند الحاجة.</li>
<li>Water Outlet: مخرج الماء.</li>
<li>Sludge Space: منطقة تجمع الحمأة.</li>
</ul>

<p><strong>مبدأ العمل:</strong></p>
<ol>
<li>يصل الزيت إلى جهاز الفصل.</li>
<li>يدور الوعاء بسرعة عالية.</li>
<li>تتحرك المواد الأعلى كثافة نحو الخارج.</li>
<li>ينفصل الماء والرواسب عن الزيت.</li>
<li>يخرج الزيت المنقى من المسار المخصص له.</li>
</ol>

<p>
قد يعمل جهاز التنقية في دائرة مستقلة تسحب الزيت من خزان النظام وتعيده إليه، ولا يعني ذلك أن كامل تدفق زيت المحرك يمر عبر جهاز التنقية في كل لحظة.
</p>

<h3>12. الفرق بين الفلتر والـ Purifier</h3>

<table style="width:100%;border-collapse:collapse">
<tr style="background:#173a5b">
<th style="padding:8px;border:1px solid #55718c">العنصر</th>
<th style="padding:8px;border:1px solid #55718c">الوظيفة</th>
</tr>
<tr>
<td style="padding:8px;border:1px solid #55718c">Filter</td>
<td style="padding:8px;border:1px solid #55718c">حجز الجزيئات والشوائب حسب دقة عنصر الترشيح.</td>
</tr>
<tr>
<td style="padding:8px;border:1px solid #55718c">Purifier</td>
<td style="padding:8px;border:1px solid #55718c">فصل الماء والرواسب والمواد المختلفة الكثافة بالطرد المركزي.</td>
</tr>
</table>

<h3>13. أجزاء المحرك التي تحتاج إلى التزييت</h3>

<p>يصل زيت النظام إلى أجزاء مختلفة بحسب تصميم المحرك، ومنها:</p>
<ol>
<li><strong>Main Bearings:</strong> المحامل الرئيسية لعمود المرفق.</li>
<li><strong>Crankpin Bearings:</strong> محامل مسامير عمود المرفق.</li>
<li><strong>Crosshead Bearings:</strong> محامل الرأس المتصالب في محركات Crosshead.</li>
<li><strong>Thrust Bearing:</strong> محمل الدفع.</li>
<li><strong>Camshaft Bearings:</strong> محامل عمود الكامات في المحركات التي تستخدمه.</li>
<li><strong>Gear Train:</strong> مجموعة التروس، حسب نظام التزييت.</li>
<li><strong>Piston Cooling:</strong> تبريد المكابس بالزيت في المحركات المصممة لذلك.</li>
</ol>

<p>
ليس من الضروري أن تكون جميع هذه الأجزاء موجودة أو مزيتة بالطريقة نفسها في كل محرك.
</p>

<h3>14. تزييت المحامل (Bearing Lubrication)</h3>

<p>
تحتاج المحامل إلى تدفق زيت مستمر لتكوين طبقة زيتية تفصل بين الأسطح المعدنية.
</p>

<p><strong>ماذا يحدث عند فقدان طبقة الزيت؟</strong></p>
<ul>
<li>يزداد الاحتكاك.</li>
<li>ترتفع درجة حرارة المحمل.</li>
<li>يزداد التآكل.</li>
<li>قد يحدث تلف شديد للمحمل وعمود المرفق.</li>
</ul>

<p><strong>أهم القراءات:</strong></p>
<ul>
<li>ضغط الزيت عند مدخل المحرك.</li>
<li>درجة حرارة الزيت.</li>
<li>درجة حرارة المحامل إن كانت مراقبة.</li>
<li>فرق الضغط عبر الفلاتر.</li>
<li>أي إنذار متعلق بضغط الزيت أو حرارة المحامل.</li>
</ul>

<h3>15. تبريد المكبس بالزيت (Piston Cooling Oil)</h3>

<p>
في بعض المحركات البحرية الكبيرة يُستخدم زيت النظام لتبريد المكابس، حيث ينتقل الزيت إلى قنوات أو تجاويف مخصصة داخل المكبس ثم يعود إلى النظام.
</p>

<p><strong>الهدف:</strong></p>
<ol>
<li>امتصاص جزء من الحرارة الناتجة عن الاحتراق.</li>
<li>تقليل درجة حرارة جسم المكبس.</li>
<li>المساعدة في حماية حلقات المكبس ومكوناته.</li>
</ol>

<p>
تختلف طريقة توصيل الزيت إلى المكبس بين الأنظمة، فقد تستخدم أنابيب متأرجحة (Swinging Pipes) أو ترتيبات أخرى يحددها المصنع.
</p>

<h3>16. زيت الأسطوانات (Cylinder Lubrication)</h3>

<p>
في كثير من المحركات البحرية الكبيرة ثنائية الأشواط، يُحقن زيت الأسطوانات على جدار بطانة الأسطوانة لتزييت حلقات المكبس والبطانة والمساعدة في التحكم بالتآكل والتعادل الكيميائي للأحماض الناتجة عن الاحتراق.
</p>

<div style="margin:15px 0">
<img src="https://i0.wp.com/chiefengineerlog.com/wp-content/uploads/2022/05/dsc01741.jpg?fit=2048%2C1536&amp;ssl=1" alt="Cylinder oil lubricator pump on marine engine" style="width:100%;border-radius:9px">
<p style="color:#d9ad50"><strong>مجموعة تزييت الأسطوانات:</strong> مثال حقيقي على معدات ضخ زيت الأسطوانات.</p>
</div>

<p><strong>مكونات النظام قد تشمل:</strong></p>
<ul>
<li>Cylinder Oil Tank: خزان زيت الأسطوانات.</li>
<li>Lubricator: وحدة أو جهاز التزييت.</li>
<li>Quills: فوهات أو نقاط حقن الزيت في البطانة.</li>
<li>Dosing Pump: مضخة تحديد الجرعة.</li>
<li>Control System: نظام التحكم بكمية الزيت وتوقيت التغذية.</li>
</ul>

<p>
تختلف أنظمة التزييت بين المحركات التقليدية والأنظمة الإلكترونية الحديثة، وتحدد الشركة المصنعة معدل التغذية المناسب.
</p>

<h3>17. فوهات تزييت الأسطوانة (Lubricating Quills)</h3>

<p>
تُركب فوهات التزييت في مواضع محددة حول بطانة الأسطوانة، وتقوم بإدخال زيت الأسطوانات إلى سطح البطانة.
</p>

<p><strong>أسباب ضعف التزييت:</strong></p>
<ul>
<li>انسداد إحدى الفوهات.</li>
<li>خلل في مضخة الجرعات.</li>
<li>وجود هواء في خطوط الزيت.</li>
<li>تسرب في الأنابيب أو الوصلات.</li>
<li>إعداد غير صحيح لمعدل التغذية.</li>
</ul>

<p>
لا تفك الفوهات أو خطوط الزيت أثناء التشغيل، واتبع تعليمات العزل وتفريغ الضغط الخاصة بالمحرك.
</p>

<h3>18. خواص زيت التزييت (Lubricating Oil Properties)</h3>

<ol>
<li><strong>Viscosity:</strong> اللزوجة، وهي مقاومة الزيت للتدفق.</li>
<li><strong>Viscosity Index:</strong> مؤشر تغير اللزوجة مع الحرارة.</li>
<li><strong>TBN:</strong> الرقم القاعدي الكلي، ويُستخدم لتقييم القدرة على معادلة الأحماض.</li>
<li><strong>Flash Point:</strong> نقطة الوميض.</li>
<li><strong>Water Content:</strong> محتوى الماء.</li>
<li><strong>Oxidation:</strong> الأكسدة وتغير خواص الزيت مع الزمن والحرارة.</li>
<li><strong>Insolubles:</strong> المواد غير الذائبة والرواسب.</li>
</ol>

<p>
يجب اختيار نوع الزيت ومواصفاته بناءً على توصيات الشركة المصنعة وتحليل الزيت، وليس على التخمين أو لون الزيت وحده.
</p>

<h3>19. تحليل زيت التزييت (LO Analysis)</h3>

<p>
يساعد تحليل عينة الزيت على اكتشاف التلوث والتآكل وتدهور خواص الزيت قبل حدوث عطل كبير.
</p>

<p><strong>أهم الاختبارات:</strong></p>
<ul>
<li>Viscosity Test: اختبار اللزوجة.</li>
<li>TBN Test: اختبار الرقم القاعدي.</li>
<li>Water Content: قياس نسبة الماء.</li>
<li>Insolubles: قياس المواد غير الذائبة.</li>
<li>Wear Metals: تحليل معادن التآكل.</li>
<li>Oxidation: فحص الأكسدة.</li>
</ul>

<p><strong>أمثلة على دلالات التحليل:</strong></p>
<ul>
<li>ارتفاع الحديد قد يشير إلى تآكل بعض الأجزاء الحديدية.</li>
<li>وجود الماء قد يشير إلى تسرب أو تكاثف أو تلوث.</li>
<li>تغير اللزوجة قد يشير إلى تلوث بالوقود أو تدهور الزيت أو عوامل أخرى.</li>
<li>ارتفاع المواد غير الذائبة قد يدل على زيادة الرواسب أو ضعف التنقية.</li>
</ul>

<p>
يجب تفسير نتائج التحليل بمقارنتها بالتحاليل السابقة وحدود المصنع، وليس بالاعتماد على نتيجة منفردة.
</p>

<h3>20. أجهزة القياس والحماية (Instrumentation & Protection)</h3>

<ul>
<li><strong>LO Pressure Gauge:</strong> مقياس ضغط الزيت.</li>
<li><strong>LO Temperature Indicator:</strong> مؤشر درجة حرارة الزيت.</li>
<li><strong>Differential Pressure Gauge:</strong> مقياس فرق الضغط عبر الفلتر.</li>
<li><strong>Level Indicator:</strong> مؤشر مستوى الزيت في الخزان.</li>
<li><strong>Low Pressure Alarm:</strong> إنذار انخفاض ضغط الزيت.</li>
<li><strong>High Temperature Alarm:</strong> إنذار ارتفاع حرارة الزيت.</li>
<li><strong>Oil Mist Detector:</strong> جهاز كشف رذاذ الزيت داخل علبة المرفق في المحركات المزودة به.</li>
</ul>

<p>
تختلف حدود الإنذار والإبطاء والإيقاف التلقائي حسب المحرك. لا تعتمد أرقاماً عامة بدلاً من بيانات المصنع.
</p>

<h3>21. عطل انخفاض ضغط الزيت (Low LO Pressure)</h3>

<p><strong>الأعراض:</strong></p>
<ul>
<li>انخفاض قراءة ضغط الزيت.</li>
<li>ظهور إنذار Low LO Pressure.</li>
<li>احتمال تشغيل المضخة الاحتياطية تلقائياً.</li>
<li>احتمال حدوث إبطاء أو إيقاف للمحرك وفق نظام الحماية.</li>
</ul>

<p><strong>الأسباب المحتملة:</strong></p>
<ol>
<li>انخفاض مستوى الزيت في الخزان.</li>
<li>انسداد مصفاة السحب.</li>
<li>خلل في مضخة الزيت.</li>
<li>تسرب في خط الزيت.</li>
<li>خلل في صمام تنظيم الضغط.</li>
<li>تآكل المضخة أو وجود مشكلة في السحب.</li>
<li>خلل في حساس الضغط أو دائرة القياس.</li>
<li>زيادة الخلوصات في بعض المحامل أو وجود تسرب داخلي كبير.</li>
</ol>

<p><strong>خطوات الفحص الأولية:</strong></p>
<ol>
<li>التعامل مع الإنذار وفق تعليمات التشغيل والحماية فوراً.</li>
<li>التحقق من قراءة الضغط من جهاز مستقل إذا كان ذلك آمناً ومتاحاً.</li>
<li>فحص مستوى الزيت.</li>
<li>التأكد من حالة المضخة الرئيسية والاحتياطية.</li>
<li>فحص مصفاة السحب والفلاتر وفرق الضغط.</li>
<li>فحص التسربات والصمامات وخطوط الزيت.</li>
<li>فحص الحساس ودائرة القياس عند الحاجة.</li>
</ol>

<div style="background:#482a25;padding:12px;border-radius:9px;margin:12px 0">
<strong style="color:#ffcf9e">تحذير سلامة</strong>
<p>انخفاض ضغط زيت التزييت قد يؤدي إلى تلف سريع للمحامل. لا تتجاوز نظام الحماية ولا تستمر في تشغيل المحرك لمجرد اختفاء الإنذار. اتبع تعليمات المصنع وإجراءات السفينة.</p>
</div>

<h3>22. عطل ارتفاع حرارة الزيت (High LO Temperature)</h3>

<p><strong>الأسباب المحتملة:</strong></p>
<ol>
<li>ضعف تدفق مياه التبريد.</li>
<li>اتساخ أو انسداد مبرد الزيت.</li>
<li>خلل في صمام التحكم الحراري.</li>
<li>زيادة الحمل أو ارتفاع الحرارة التشغيلية.</li>
<li>تدفق زيت غير طبيعي.</li>
<li>تلوث الزيت أو تدهور خواصه.</li>
</ol>

<p><strong>الفحص:</strong></p>
<ol>
<li>مراجعة درجة حرارة الزيت قبل المبرد وبعده إن توفرت القراءات.</li>
<li>فحص ضغط وتدفق مياه التبريد.</li>
<li>فحص حالة المبرد.</li>
<li>التحقق من عمل صمام التحكم الحراري.</li>
<li>مراجعة الحمل وقراءات المحرك.</li>
<li>مقارنة النتائج ببيانات المصنع.</li>
</ol>

<h3>23. ارتفاع فرق الضغط عبر الفلتر (High Differential Pressure)</h3>

<p><strong>الأسباب:</strong></p>
<ul>
<li>تراكم الشوائب في عنصر الفلتر.</li>
<li>ضعف التنظيف الذاتي في الفلتر الأوتوماتيكي.</li>
<li>لزوجة زيت مرتفعة بسبب انخفاض درجة الحرارة.</li>
<li>خلل في مؤشر فرق الضغط.</li>
</ul>

<p><strong>الإجراء:</strong></p>
<ol>
<li>مراجعة قراءة فرق الضغط.</li>
<li>التحقق من درجة حرارة الزيت.</li>
<li>فحص عمل نظام التنظيف الذاتي.</li>
<li>تحويل مسار الفلتر أو استخدام الوحدة الاحتياطية فقط وفق تصميم النظام والإجراء المعتمد.</li>
<li>تنظيف أو صيانة الفلتر بعد تأمين النظام.</li>
</ol>

<h3>24. جدول تشخيص الأعطال (Troubleshooting Table)</h3>

<table style="width:100%;border-collapse:collapse;font-size:13px">
<tr style="background:#173a5b">
<th style="padding:8px;border:1px solid #55718c">العطل</th>
<th style="padding:8px;border:1px solid #55718c">أسباب محتملة</th>
<th style="padding:8px;border:1px solid #55718c">الفحص</th>
</tr>
<tr>
<td style="padding:8px;border:1px solid #55718c">Low LO Pressure</td>
<td style="padding:8px;border:1px solid #55718c">نقص الزيت، مضخة، انسداد أو تسرب</td>
<td style="padding:8px;border:1px solid #55718c">المستوى والمضخة والسحب والضغط</td>
</tr>
<tr>
<td style="padding:8px;border:1px solid #55718c">High LO Temperature</td>
<td style="padding:8px;border:1px solid #55718c">مبرد أو مياه تبريد أو صمام</td>
<td style="padding:8px;border:1px solid #55718c">التدفق وفرق الحرارة والصمام</td>
</tr>
<tr>
<td style="padding:8px;border:1px solid #55718c">High Filter DP</td>
<td style="padding:8px;border:1px solid #55718c">انسداد الفلتر أو زيت بارد</td>
<td style="padding:8px;border:1px solid #55718c">فرق الضغط والحرارة والتنظيف</td>
</tr>
<tr>
<td style="padding:8px;border:1px solid #55718c">Oil Foaming</td>
<td style="padding:8px;border:1px solid #55718c">هواء أو تلوث أو مستوى غير مناسب</td>
<td style="padding:8px;border:1px solid #55718c">الخزان والسحب والعودة</td>
</tr>
<tr>
<td style="padding:8px;border:1px solid #55718c">Water in Oil</td>
<td style="padding:8px;border:1px solid #55718c">تسرب مبرد أو مصدر تلوث آخر</td>
<td style="padding:8px;border:1px solid #55718c">تحليل الزيت وفحص المبرد</td>
</tr>
<tr>
<td style="padding:8px;border:1px solid #55718c">Abnormal Bearing Temperature</td>
<td style="padding:8px;border:1px solid #55718c">ضعف التزييت أو حمل أو تلف محمل</td>
<td style="padding:8px;border:1px solid #55718c">الضغط والحرارة والتحليل والفحص</td>
</tr>
</table>

<h3>25. الصيانة الوقائية (Preventive Maintenance)</h3>

<h4>الفحوصات اليومية</h4>
<ul>
<li>مراقبة مستوى الزيت.</li>
<li>تسجيل ضغط الزيت ودرجة حرارته.</li>
<li>مراقبة فرق ضغط الفلاتر.</li>
<li>ملاحظة التسربات والضوضاء غير الطبيعية.</li>
<li>مراجعة الإنذارات وقراءات المحامل.</li>
</ul>

<h4>الفحوصات الدورية</h4>
<ul>
<li>تنظيف مصافي السحب وفق جدول الصيانة.</li>
<li>فحص المضخات والاحتياطيات.</li>
<li>فحص مبرد الزيت.</li>
<li>اختبار أجهزة القياس والحماية.</li>
<li>فحص جهاز التنقية والطرد المركزي.</li>
<li>أخذ عينات الزيت وتحليلها.</li>
<li>فحص الأنابيب والوصلات والصمامات.</li>
</ul>

<h3>26. السلامة أثناء العمل (Safety Precautions)</h3>

<ol>
<li>ارتداء معدات الوقاية الشخصية المناسبة (PPE).</li>
<li>تطبيق العزل ووضع بطاقة التحذير (LOTO) قبل أعمال الصيانة.</li>
<li>التأكد من انخفاض الضغط وتفريغ الخطوط قبل الفك.</li>
<li>الحذر من الزيت الساخن والأسطح الحارة.</li>
<li>تنظيف أي انسكاب فوراً لتجنب الانزلاق.</li>
<li>عدم تشغيل المضخة وهي جافة.</li>
<li>عدم فتح خطوط الضغط أثناء التشغيل.</li>
<li>التخلص من الزيت المستعمل وفق إجراءات السفينة واللوائح البيئية.</li>
</ol>

<h3>27. المصطلحات الفنية (Technical Terms)</h3>

<table style="width:100%;border-collapse:collapse">
<tr style="background:#173a5b">
<th style="padding:7px;border:1px solid #55718c">English</th>
<th style="padding:7px;border:1px solid #55718c">العربية</th>
</tr>
<tr><td style="padding:7px;border:1px solid #55718c">Lubricating Oil</td><td style="padding:7px;border:1px solid #55718c">زيت التزييت</td></tr>
<tr><td style="padding:7px;border:1px solid #55718c">Circulating Oil</td><td style="padding:7px;border:1px solid #55718c">زيت النظام الدائري</td></tr>
<tr><td style="padding:7px;border:1px solid #55718c">Cylinder Oil</td><td style="padding:7px;border:1px solid #55718c">زيت الأسطوانات</td></tr>
<tr><td style="padding:7px;border:1px solid #55718c">LO Pump</td><td style="padding:7px;border:1px solid #55718c">مضخة زيت التزييت</td></tr>
<tr><td style="padding:7px;border:1px solid #55718c">Standby Pump</td><td style="padding:7px;border:1px solid #55718c">المضخة الاحتياطية</td></tr>
<tr><td style="padding:7px;border:1px solid #55718c">Pre-lubrication</td><td style="padding:7px;border:1px solid #55718c">التزييت المسبق</td></tr>
<tr><td style="padding:7px;border:1px solid #55718c">Suction Strainer</td><td style="padding:7px;border:1px solid #55718c">مصفاة السحب</td></tr>
<tr><td style="padding:7px;border:1px solid #55718c">Oil Cooler</td><td style="padding:7px;border:1px solid #55718c">مبرد الزيت</td></tr>
<tr><td style="padding:7px;border:1px solid #55718c">Thermostatic Valve</td><td style="padding:7px;border:1px solid #55718c">صمام التحكم الحراري</td></tr>
<tr><td style="padding:7px;border:1px solid #55718c">Fine Filter</td><td style="padding:7px;border:1px solid #55718c">فلتر دقيق</td></tr>
<tr><td style="padding:7px;border:1px solid #55718c">Purifier</td><td style="padding:7px;border:1px solid #55718c">جهاز التنقية بالطرد المركزي</td></tr>
<tr><td style="padding:7px;border:1px solid #55718c">Differential Pressure</td><td style="padding:7px;border:1px solid #55718c">فرق الضغط</td></tr>
<tr><td style="padding:7px;border:1px solid #55718c">Viscosity</td><td style="padding:7px;border:1px solid #55718c">اللزوجة</td></tr>
<tr><td style="padding:7px;border:1px solid #55718c">Bearing</td><td style="padding:7px;border:1px solid #55718c">محمل</td></tr>
<tr><td style="padding:7px;border:1px solid #55718c">Oil Mist Detector</td><td style="padding:7px;border:1px solid #55718c">كاشف رذاذ الزيت</td></tr>
</table>

<h3>28. أسئلة المراجعة (Review Questions)</h3>

<ol>
<li>ما الوظائف الأساسية لزيت التزييت داخل المحرك؟</li>
<li>ما الفرق بين زيت النظام وزيت الأسطوانات؟</li>
<li>ما مسار الزيت من الخزان حتى عودته؟</li>
<li>ما وظيفة مضخة التزييت الاحتياطية؟</li>
<li>لماذا نستخدم مضخة التزييت المسبق؟</li>
<li>ما الفرق بين الفلتر وجهاز التنقية بالطرد المركزي؟</li>
<li>ما وظيفة مبرد الزيت؟</li>
<li>ماذا يعني ارتفاع فرق الضغط عبر الفلتر؟</li>
<li>اذكر خمسة أسباب محتملة لانخفاض ضغط الزيت.</li>
<li>لماذا يعتبر استمرار انخفاض ضغط الزيت خطراً على المحامل؟</li>
</ol>

<h3>29. مراجع فنية للتعلم</h3>

<ul>
<li><a href="https://www.wartsila.com/encyclopedia/term/main-engine-lubricating-oil-system" target="_blank" rel="noopener">Wärtsilä Encyclopedia – Main Engine Lubricating Oil System</a></li>
<li><a href="https://appassets.softecksblog.in/marine_engineering/assets/Marine_Auxiliary_Machinery/7.htm" target="_blank" rel="noopener">Marine Engineering – Lubricating Oil System</a></li>
<li><a href="https://chiefengineerlog.com/2022/05/02/two-stroke-main-engine-cylinder-lubrication-explained/" target="_blank" rel="noopener">Chief Engineer's Log – Cylinder Lubrication</a></li>
</ul>

<h3>الخلاصة (Conclusion)</h3>

<p>
يعتمد أداء المحرك البحري وسلامة أجزائه المتحركة على وصول زيت التزييت بضغط وتدفق ودرجة حرارة مناسبة. وتؤدي المضخات والمبردات والفلاتر وأجهزة التنقية دوراً أساسياً في المحافظة على جودة الزيت واستمرار دورته.
</p>

<p>
إن مراقبة ضغط الزيت وحرارته وفرق ضغط الفلاتر وتحليل العينات تساعد على اكتشاف المشكلات مبكراً. ويجب دائماً الرجوع إلى دليل الشركة المصنعة عند تحديد قيم التشغيل أو إجراءات الصيانة.
</p>

`,
cooling:`

<div class="lesson-content" dir="rtl">

<style>
.cooling-lesson{line-height:1.9}
.cooling-lesson h2{color:#d9ad50;border-bottom:1px solid rgba(217,173,80,.4);padding-bottom:8px;margin-top:30px}
.cooling-lesson h3{color:#d9ad50;margin-top:20px}
.cooling-lesson p{margin:10px 0}
.cooling-lesson .card{background:rgba(12,41,72,.65);border:1px solid rgba(217,173,80,.3);border-radius:12px;padding:14px;margin:15px 0}
.cooling-lesson .photo{margin:18px 0;border:1px solid rgba(217,173,80,.4);border-radius:12px;overflow:hidden;background:rgba(0,0,0,.15)}
.cooling-lesson .photo img{width:100%;height:auto;display:block}
.cooling-lesson .photo p{padding:10px 13px;margin:0;font-size:14px}
.cooling-lesson .note{border-right:4px solid #d9ad50;background:rgba(217,173,80,.08);padding:12px;border-radius:8px;margin:15px 0}
.cooling-lesson .danger{border-right:4px solid #d9534f;background:rgba(217,83,79,.09);padding:12px;border-radius:8px;margin:15px 0}
.cooling-lesson table{width:100%;border-collapse:collapse;margin:15px 0;font-size:14px}
.cooling-lesson th,.cooling-lesson td{border:1px solid rgba(217,173,80,.35);padding:9px;text-align:right}
.cooling-lesson th{color:#e5bf70;background:rgba(217,173,80,.12)}
.cooling-lesson li{margin:7px 0}
.cooling-lesson .flow{display:flex;flex-direction:column;align-items:center;gap:6px;margin:18px 0}
.cooling-lesson .flow div{width:95%;max-width:440px;text-align:center;padding:11px;border:1px solid rgba(217,173,80,.4);border-radius:9px;background:rgba(12,41,72,.7)}
.cooling-lesson .flow span{color:#d9ad50;font-weight:bold}
.cooling-lesson .caption{font-size:12px;opacity:.8}
</style>

<div class="cooling-lesson">

<h2>عنوان الدرس: نظام تبريد المحرك البحري</h2>
<p><strong>Marine Engine Cooling Water System</strong></p>

<div class="card">
<strong>أهداف الدرس:</strong>
<p>بعد دراسة هذا الدرس ستتعرف على دوائر التبريد HT وLT، ومضخات المياه، والمبردات، والصمامات، وخزان التمدد، ومبرد هواء الشحن، وطريقة تشخيص أعطال ارتفاع الحرارة وانخفاض ضغط المياه.</p>
</div>

<h2>1. لماذا يحتاج المحرك إلى التبريد؟</h2>

<p>أثناء احتراق الوقود داخل الأسطوانة تتولد حرارة شديدة. ينتقل جزء من هذه الحرارة إلى أجزاء المحرك المعدنية، ولذلك يحتاج المحرك إلى نظام ينقل الحرارة الزائدة ويحافظ على درجة حرارة التشغيل المناسبة.</p>

<p>الأجزاء التي تحتاج إلى التبريد تشمل:</p>
<ul>
<li>بطانة الأسطوانة (Cylinder Liner).</li>
<li>رأس الأسطوانة (Cylinder Head).</li>
<li>صمامات العادم ومناطقها المحيطة حسب التصميم.</li>
<li>هواء الشحن بعد الشاحن التوربيني.</li>
<li>زيت التزييت بواسطة مبرد الزيت.</li>
<li>المكابس في المحركات التي تستخدم نظام تبريد مخصصاً لها.</li>
</ul>

<div class="note">
<strong>معلومة مهمة:</strong>
التبريد لا يعني جعل المحرك بارداً قدر الإمكان. المطلوب هو المحافظة على درجة حرارة التشغيل التي حددتها الشركة المصنعة؛ فالحرارة المنخفضة أكثر من اللازم قد تسبب مشاكل أيضاً.
</div>

<h2>2. أنواع أنظمة التبريد البحرية</h2>

<h3>أولاً: التبريد المباشر (Direct Cooling)</h3>
<p>في هذا النظام تمر مياه البحر مباشرة عبر أجزاء من المحرك المراد تبريدها. هذا الترتيب محدود في المحركات البحرية الكبيرة بسبب الأملاح والتآكل والترسبات.</p>

<h3>ثانياً: التبريد غير المباشر (Indirect Cooling)</h3>
<p>في هذا النظام تستخدم مياه عذبة معالجة داخل المحرك، بينما تمر مياه البحر في دائرة منفصلة. تنتقل الحرارة من المياه العذبة إلى مياه البحر بواسطة مبادل حراري.</p>

<div class="photo">
<img src="https://www.alfalaval.com/globalassets/images/industries/marine-and-transportation/marine/heating-and-cooling/engine-room/engine-room-big.jpg" alt="معدات وأنظمة غرفة محركات بحرية">
<p><strong>الصورة 1:</strong> معدات وتركيبات في غرفة محركات بحرية. لاحظ وجود الأنابيب والمضخات والمبادلات الحرارية. الصورة توضيحية لبيئة غرفة المحركات وليست مخططاً لدائرة بعينها.</p>
</div>

<h2>3. دائرة HT ودائرة LT</h2>

<h3>دائرة HT - High Temperature</h3>
<p>تعني دائرة المياه عالية الحرارة. تستخدم عادة لتبريد الأجزاء التي تعمل عند درجات حرارة أعلى نسبياً، مثل بطانات الأسطوانات ورؤوس الأسطوانات.</p>
<ul>
<li>تبريد بطانة الأسطوانة.</li>
<li>تبريد رأس الأسطوانة.</li>
<li>تثبيت درجة حرارة جسم المحرك.</li>
<li>قد ترتبط بمراحل من تبريد هواء الشحن حسب تصميم المحرك.</li>
</ul>

<h3>دائرة LT - Low Temperature</h3>
<p>تعني دائرة المياه منخفضة الحرارة. تستخدم عادة لتبريد المعدات التي تحتاج إلى مياه أبرد، مثل:</p>
<ul>
<li>مبرد زيت التزييت (Lubricating Oil Cooler).</li>
<li>مبرد هواء الشحن (Charge Air Cooler) في بعض التصاميم.</li>
<li>مبردات معدات مساعدة أخرى.</li>
</ul>

<div class="note">
توزيع المعدات بين HT وLT يختلف حسب نوع المحرك والشركة المصنعة. لا تعتمد على هذا التقسيم وحده لتحديد مسارات الأنابيب على السفينة.
</div>

<h2>4. كيف تدور المياه داخل النظام؟</h2>

<p>في الدائرة المغلقة تدور المياه العذبة باستمرار. تأخذ الحرارة من المحرك، ثم تمر بالمبرد لتفقد الحرارة، وبعدها تعود إلى المحرك.</p>

<div class="flow">
<div>مضخة المياه العذبة<br>Fresh Water Pump</div>
<span>↓</span>
<div>ممرات التبريد داخل المحرك<br>Jacket Water Passages</div>
<span>↓</span>
<div>خروج المياه الساخنة<br>Hot Water Outlet</div>
<span>↓</span>
<div>صمام التحكم الحراري<br>Temperature Control Valve</div>
<span>↓</span>
<div>المبرد<br>Heat Exchanger</div>
<span>↓</span>
<div>عودة المياه المبردة إلى المضخة</div>
</div>

<p class="caption">مخطط تعليمي مبسط. ترتيب المضخة والصمام والمبرد وخط التجاوز قد يختلف في المخطط الحقيقي للمحرك.</p>

<h2>5. مضخة المياه العذبة (Fresh Water Pump)</h2>

<div class="photo">
<img src="https://www.xylem.com/siteassets/brand/goulds-water-technology/resources/product-images/centrifugal-pumps/centrifugal-pump.jpg" alt="مضخة طرد مركزي">
<p><strong>الصورة 2:</strong> مثال على مضخة طرد مركزي. تستخدم المضخات من هذا النوع في تطبيقات تدوير السوائل، ويختلف شكل المضخة البحرية الفعلية حسب الشركة والطراز.</p>
</div>

<p>وظيفة المضخة هي تدوير المياه داخل دائرة التبريد والمحافظة على التدفق المطلوب.</p>

<h3>الأجزاء الرئيسية</h3>
<ol>
<li><strong>Pump Casing:</strong> جسم المضخة الذي يحتوي على الممرات الداخلية.</li>
<li><strong>Impeller:</strong> المروحة التي تنقل الطاقة إلى المياه.</li>
<li><strong>Shaft:</strong> عمود الدوران.</li>
<li><strong>Bearings:</strong> المحامل التي تسند العمود.</li>
<li><strong>Mechanical Seal:</strong> مانع التسرب حول العمود.</li>
<li><strong>Coupling:</strong> وصلة نقل الحركة عند وجود محرك قيادة منفصل.</li>
</ol>

<h3>أعطال المضخة</h3>
<ul>
<li>تآكل المروحة الداخلية.</li>
<li>تلف مانع التسرب وتسرب المياه.</li>
<li>تلف المحامل وظهور صوت أو اهتزاز.</li>
<li>انسداد خط السحب.</li>
<li>وجود هواء داخل المضخة.</li>
<li>ضعف التدفق بسبب تلف داخلي أو مشكلة في الأنابيب.</li>
</ul>

<h2>6. مضخة مياه البحر (Sea Water Pump)</h2>

<p>تسحب هذه المضخة مياه البحر من صندوق السحب البحري (Sea Chest)، وتدفعها عبر المبرد أو المعدات التي تحتاج إلى مياه البحر للتخلص من الحرارة.</p>

<div class="flow">
<div>Sea Chest<br>صندوق سحب مياه البحر</div>
<span>↓</span>
<div>Sea Water Strainer<br>مصفاة مياه البحر</div>
<span>↓</span>
<div>Sea Water Pump<br>مضخة مياه البحر</div>
<span>↓</span>
<div>Central Cooler<br>المبرد المركزي</div>
<span>↓</span>
<div>Overboard<br>التصريف إلى البحر</div>
</div>

<h3>أسباب ضعف أداء مضخة مياه البحر</h3>
<ul>
<li>انسداد مصفاة السحب.</li>
<li>دخول هواء إلى خط السحب.</li>
<li>تآكل المروحة.</li>
<li>انسداد خط السحب أو الطرد.</li>
<li>تلف المحامل أو مانع التسرب.</li>
<li>وجود مشكلة في صمام السحب أو الطرد.</li>
</ul>

<h2>7. المبرد المركزي (Central Cooler)</h2>

<div class="photo">
<img src="https://www.alfalaval.com/globalassets/images/industries/marine-and-transportation/marine/heating-and-cooling/plate-heat-exchanger.jpg" alt="مبادل حراري صفائحي">
<p><strong>الصورة 3:</strong> مبادل حراري صفائحي. تنتقل الحرارة عبر الصفائح المعدنية بين دائرتين منفصلتين.</p>
</div>

<p>المبرد المركزي هو أحد أهم أجزاء نظام التبريد غير المباشر. وظيفته نقل الحرارة من المياه العذبة إلى مياه البحر دون اختلاط السائلين في التشغيل الطبيعي.</p>

<h3>كيف يعمل؟</h3>
<ol>
<li>تدخل المياه العذبة الساخنة إلى أحد جانبي المبرد.</li>
<li>تدخل مياه البحر إلى الجانب الآخر.</li>
<li>تنتقل الحرارة عبر السطح المعدني الفاصل.</li>
<li>تخرج المياه العذبة بدرجة حرارة أقل.</li>
<li>تخرج مياه البحر وهي تحمل الحرارة التي امتصتها.</li>
</ol>

<h3>أنواع المبادلات الحرارية</h3>
<p><strong>1. Plate Heat Exchanger - مبادل صفائحي</strong></p>
<p>يتكون من مجموعة صفائح معدنية تشكل قنوات متبادلة لمرور السوائل.</p>

<div class="photo">
<img src="https://www.danfoss.com/media/glmcunk2/traditional_plate_heat_exchanger_marine_installation.png?anchor=center&mode=crop&width=640" alt="مبادل حراري صفائحي بحري">
<p><strong>الصورة 4:</strong> مثال على مبادل حراري صفائحي في تطبيق بحري.</p>
</div>

<p><strong>2. Shell and Tube Cooler - مبادل أنبوبي</strong></p>
<p>يتكون من مجموعة أنابيب داخل غلاف. يمر أحد السائلين داخل الأنابيب والآخر حولها، حسب تصميم المبرد.</p>

<h3>أسباب ضعف كفاءة المبرد</h3>
<ul>
<li>تراكم الترسبات داخل الأنابيب أو القنوات.</li>
<li>انسداد جزئي بسبب الأوساخ.</li>
<li>ضعف تدفق مياه البحر.</li>
<li>وجود هواء داخل المبرد.</li>
<li>تلف الحشيات أو حدوث تسرب داخلي.</li>
<li>اتساخ أسطح انتقال الحرارة.</li>
</ul>

<h2>8. صمام التحكم الحراري (Thermostatic Control Valve)</h2>

<p>ينظم هذا الصمام درجة حرارة المياه عن طريق التحكم في كمية المياه التي تمر عبر المبرد وكمية المياه التي تمر في خط التجاوز (Bypass).</p>

<div class="photo">
<img src="https://www.danfoss.com/media/1996/thermostatic-valve.jpg" alt="صمام تحكم حراري">
<p><strong>الصورة 5:</strong> مثال على صمام تحكم حراري. يجب مطابقة شكل الصمام الفعلي مع مخطط النظام ودليل الشركة المصنعة.</p>
</div>

<h3>طريقة العمل</h3>
<ol>
<li>يقيس عنصر التحكم درجة حرارة المياه أو يستقبل إشارة حساس.</li>
<li>عندما تتغير الحرارة يتحرك الصمام تدريجياً.</li>
<li>تتغير كمية المياه المارة عبر المبرد.</li>
<li>يساعد ذلك على تثبيت درجة حرارة التشغيل.</li>
</ol>

<h3>أنواع الصمامات</h3>
<ul>
<li>Three-Way Valve: صمام ثلاثي الاتجاهات.</li>
<li>Wax Element Thermostat: ترموستات بعنصر شمعي.</li>
<li>Actuated Control Valve: صمام تحكم بمحرك كهربائي.</li>
</ul>

<h3>أعطال الصمام</h3>
<ul>
<li>تعليق الصمام في وضع الفتح.</li>
<li>تعليق الصمام في وضع الإغلاق.</li>
<li>تلف عنصر الاستشعار.</li>
<li>خلل المحرك الكهربائي.</li>
<li>انسداد أو صعوبة حركة الصمام.</li>
</ul>

<h2>9. خط التجاوز (Bypass Line)</h2>

<p>خط التجاوز يسمح بمرور المياه حول المبرد بدلاً من تمرير كامل التدفق خلاله. يستخدم في بعض التصاميم للمساعدة على التحكم في درجة حرارة المياه.</p>

<p>إذا كان الصمام يسمح بمرور كمية كبيرة عبر خط التجاوز، فقد تقل كمية المياه التي تمر عبر المبرد. لذلك يجب فهم وضع الصمام ومسار الأنابيب قبل الحكم على سبب ارتفاع الحرارة.</p>

<h2>10. خزان التمدد (Expansion Tank)</h2>

<div class="photo">
<img src="https://www.alfalaval.com/globalassets/images/industries/marine-and-transportation/marine/heating-and-cooling/engine-room/engine-room-big.jpg" alt="خزان وأنابيب غرفة محركات">
<p><strong>الصورة 6:</strong> مثال بصري لتركيبات غرفة المحركات. خزان التمدد الفعلي يختلف شكله ومكانه حسب تصميم السفينة.</p>
</div>

<p>خزان التمدد متصل بدائرة المياه العذبة، ويساعد في استيعاب تمدد المياه عند ارتفاع حرارتها، ويوفر نقطة لمراقبة مستوى المياه وتعويض النقص وفق تصميم النظام.</p>

<h3>وظائفه</h3>
<ul>
<li>استيعاب تغير حجم المياه بسبب الحرارة.</li>
<li>المساعدة في تعويض نقص المياه.</li>
<li>المساعدة في إخراج الهواء من بعض ترتيبات الدائرة.</li>
<li>المساعدة في توفير ضغط سحب مناسب للمضخة وفق تصميم النظام.</li>
<li>إتاحة مراقبة مستوى المياه.</li>
</ul>

<h3>ما الذي يجب مراقبته؟</h3>
<ul>
<li>مستوى المياه.</li>
<li>وجود تسرب.</li>
<li>تغير المستوى بصورة غير طبيعية.</li>
<li>وجود زيت أو تلوث في المياه.</li>
<li>حالة خطوط التهوية والتوصيلات.</li>
</ul>

<h2>11. تبريد بطانة الأسطوانة ورأس الأسطوانة</h2>

<div class="photo">
<img src="https://www.wartsila.com/images/default-source/marine-power-plants/engine-solutions/auxiliary-systems/cooling-water-system.jpg" alt="نظام مياه تبريد محرك">
<p><strong>الصورة 7:</strong> صورة توضيحية لنظام تبريد محرك. تختلف ممرات المياه الداخلية حسب تصميم المحرك.</p>
</div>

<p>تمر المياه داخل مجاري مصممة في جسم المحرك ورأس الأسطوانة لامتصاص الحرارة الناتجة عن الاحتراق.</p>

<h3>بطانة الأسطوانة (Cylinder Liner)</h3>
<p>تتعرض البطانة لحرارة الاحتراق والاحتكاك. يحيط بها نظام تبريد يساعد على التحكم في درجة حرارتها.</p>

<h3>رأس الأسطوانة (Cylinder Head)</h3>
<p>يحتاج رأس الأسطوانة إلى التبريد بسبب تعرضه لحرارة الاحتراق، وخاصة المناطق المحيطة بصمام العادم وغرفة الاحتراق.</p>

<h3>ماذا يحدث عند ضعف التبريد؟</h3>
<ul>
<li>ارتفاع حرارة المعدن.</li>
<li>زيادة الإجهاد الحراري.</li>
<li>احتمال حدوث تشققات أو تشوهات.</li>
<li>تلف الحشيات أو تسرب المياه في حالات التلف.</li>
</ul>

<h2>12. تبريد المكبس (Piston Cooling)</h2>

<p>في المحركات البحرية الكبيرة قد يتم تبريد المكبس بواسطة الزيت أو المياه، وفق تصميم الشركة المصنعة.</p>

<h3>تبريد المكبس بالزيت</h3>
<ol>
<li>يصل زيت التبريد إلى المكبس عبر ترتيبات خاصة.</li>
<li>يدخل الزيت إلى قنوات أو تجاويف داخل المكبس.</li>
<li>يمتص الحرارة من تاج المكبس.</li>
<li>يعود الزيت إلى النظام المخصص له.</li>
</ol>

<div class="note">
تبريد المكبس بالزيت لا يعني أن دائرة HT أو LT هي التي تبرده مباشرة. يجب الرجوع إلى مخطط المحرك لمعرفة نظام التبريد المستخدم.
</div>

<h2>13. مبرد هواء الشحن (Charge Air Cooler)</h2>

<div class="photo">
<img src="https://www.marineinsight.com/wp-content/uploads/2021/03/air-cooler.jpg" alt="مبرد هواء الشحن البحري">
<p><strong>الصورة 8:</strong> مثال توضيحي لمبرد هواء الشحن المستخدم بعد الشاحن التوربيني.</p>
</div>

<p>بعد ضغط الهواء في الشاحن التوربيني (Turbocharger) ترتفع درجة حرارته. لذلك يمر الهواء في مبرد هواء الشحن قبل دخوله إلى الأسطوانات.</p>

<h3>كيف يعمل؟</h3>
<ol>
<li>يخرج الهواء الساخن من الشاحن التوربيني.</li>
<li>يدخل إلى مبرد هواء الشحن.</li>
<li>تسحب مياه التبريد الحرارة من الهواء.</li>
<li>يخرج الهواء بدرجة حرارة أقل.</li>
<li>يتجه الهواء إلى مجمع هواء الشحن ثم إلى الأسطوانات.</li>
</ol>

<h3>لماذا نبرّد هواء الشحن؟</h3>
<ul>
<li>زيادة كثافة الهواء.</li>
<li>زيادة كمية الأكسجين المتاحة للاحتراق.</li>
<li>المساعدة في تحسين كفاءة الاحتراق.</li>
<li>التحكم في درجة حرارة الهواء الداخل إلى المحرك.</li>
</ul>

<h3>أعطال مبرد هواء الشحن</h3>
<ul>
<li>اتساخ جهة الهواء.</li>
<li>ترسبات في جهة المياه.</li>
<li>ارتفاع فرق الضغط.</li>
<li>ارتفاع درجة حرارة الهواء الخارج.</li>
<li>تسرب مياه إلى جهة الهواء عند تلف المبرد.</li>
</ul>

<h2>14. مصفاة مياه البحر (Sea Water Strainer)</h2>

<div class="photo">
<img src="https://www.johnson-pump.com/wp-content/uploads/2020/04/strainer.jpg" alt="مصفاة مياه بحر">
<p><strong>الصورة 9:</strong> مثال على مصفاة لحجز الشوائب قبل وصولها إلى المعدات.</p>
</div>

<p>تعمل المصفاة على حجز الأجسام الغريبة والشوائب قبل دخول المياه إلى المضخة أو المبرد.</p>

<h3>علامات انسداد المصفاة</h3>
<ul>
<li>انخفاض ضغط السحب.</li>
<li>انخفاض تدفق مياه البحر.</li>
<li>ارتفاع حرارة المياه العذبة.</li>
<li>ارتفاع فرق الضغط عبر المصفاة إذا كان هناك جهاز قياس.</li>
</ul>

<h2>15. معالجة مياه التبريد (Cooling Water Treatment)</h2>

<p>تحتاج المياه العذبة في الدائرة المغلقة إلى معالجة كيميائية مناسبة لحماية المعادن الداخلية من التآكل والترسبات.</p>

<h3>الفحوصات المحتملة</h3>
<ul>
<li>pH: الرقم الهيدروجيني.</li>
<li>Chlorides: الكلوريدات.</li>
<li>Corrosion Inhibitor: مثبطات التآكل.</li>
<li>Appearance: لون المياه ووجود الرواسب.</li>
</ul>

<div class="danger">
لا تضف مواد كيميائية عشوائياً. نوع المادة وتركيزها وحدود الفحص يجب أن تكون وفق تعليمات الشركة المصنعة ونظام معالجة المياه المعتمد.
</div>

<h2>16. أجهزة القياس والمراقبة</h2>

<table>
<tr><th>الجهاز</th><th>وظيفته</th></tr>
<tr><td>Temperature Gauge</td><td>قياس درجة الحرارة.</td></tr>
<tr><td>Pressure Gauge</td><td>قياس الضغط.</td></tr>
<tr><td>Flow Meter</td><td>قياس معدل التدفق.</td></tr>
<tr><td>Temperature Sensor</td><td>إرسال قراءة الحرارة لنظام المراقبة.</td></tr>
<tr><td>Level Indicator</td><td>مراقبة مستوى خزان التمدد.</td></tr>
<tr><td>Pressure Switch</td><td>إعطاء إشارة عند تجاوز حد الضغط المضبوط.</td></tr>
<tr><td>Differential Pressure Gauge</td><td>قياس فرق الضغط عبر المصفاة أو المبرد.</td></tr>
</table>

<h2>17. درجات الحرارة والضغوط</h2>

<p>تختلف درجات الحرارة والضغوط الطبيعية حسب طراز المحرك وتصميم الدائرة والحمل ودرجة حرارة مياه البحر.</p>

<p>لذلك يجب دائماً مقارنة القراءات الفعلية مع:</p>
<ul>
<li>Operating Temperature: درجة حرارة التشغيل.</li>
<li>Alarm Limit: حد الإنذار.</li>
<li>Shutdown Limit: حد الإيقاف.</li>
<li>Normal Pressure: الضغط الطبيعي.</li>
<li>Required Flow: التدفق المطلوب.</li>
</ul>

<div class="note">
لا تستخدم أرقاماً عامة من محرك آخر. ارجع إلى دليل المحرك ومخطط التبريد الخاص به.
</div>

<h2>18. تشخيص الأعطال</h2>

<h3>العطل الأول: ارتفاع حرارة HT</h3>
<p><strong>الأسباب المحتملة:</strong></p>
<ul>
<li>ضعف تدفق المياه.</li>
<li>خلل مضخة HT.</li>
<li>انسداد مجاري التبريد.</li>
<li>خلل صمام التحكم الحراري.</li>
<li>وجود هواء داخل الدائرة.</li>
<li>ضعف أداء المبرد.</li>
<li>تغير الحمل التشغيلي للمحرك.</li>
</ul>

<p><strong>خطوات الفحص:</strong></p>
<ol>
<li>تأكد من صحة قراءة حساس الحرارة.</li>
<li>قارن حرارة دخول المحرك وخروجه.</li>
<li>افحص ضغط المياه وتدفقها.</li>
<li>تحقق من وضع صمام التحكم.</li>
<li>افحص مستوى خزان التمدد.</li>
<li>افحص المبرد إذا كانت بقية المؤشرات سليمة.</li>
</ol>

<h3>العطل الثاني: ارتفاع حرارة LT</h3>
<p><strong>الأسباب المحتملة:</strong></p>
<ul>
<li>ضعف مضخة LT.</li>
<li>ارتفاع درجة حرارة مياه البحر.</li>
<li>انسداد مصفاة مياه البحر.</li>
<li>اتساخ المبرد المركزي.</li>
<li>خلل صمام التحكم.</li>
<li>زيادة الحمل الحراري على الدائرة.</li>
</ul>

<h3>العطل الثالث: انخفاض ضغط مياه التبريد</h3>
<ul>
<li>تسرب من الأنابيب أو الوصلات.</li>
<li>انخفاض مستوى خزان التمدد.</li>
<li>دخول هواء إلى النظام.</li>
<li>ضعف المضخة.</li>
<li>انسداد خط السحب.</li>
<li>خلل حساس الضغط أو جهاز القياس.</li>
</ul>

<h3>العطل الرابع: ارتفاع فرق الضغط عبر المصفاة</h3>
<p>قد يدل ذلك على تراكم الأوساخ داخل المصفاة، مما يعيق تدفق المياه. يجب فحص المصفاة بعد عزلها وتفريغ الضغط وفق إجراءات السفينة.</p>

<h3>العطل الخامس: وجود زيت في مياه التبريد</h3>
<p>من الاحتمالات وجود تسرب داخلي في مبرد زيت التزييت أو مبادل حراري متصل بالدائرة. يجب تحديد مصدر التلوث قبل إعادة النظام إلى الخدمة.</p>

<h2>19. جدول تشخيص سريع</h2>

<table>
<tr><th>المشكلة</th><th>الاحتمال</th><th>الفحص الأولي</th></tr>
<tr><td>ارتفاع HT</td><td>ضعف التدفق أو خلل التحكم</td><td>الضغط والحرارة والصمام</td></tr>
<tr><td>ارتفاع LT</td><td>ضعف مياه البحر أو المبرد</td><td>المصفاة والمضخة والمبرد</td></tr>
<tr><td>ضغط منخفض</td><td>تسرب أو هواء أو مضخة</td><td>المستوى وخط السحب</td></tr>
<tr><td>فرق ضغط مرتفع</td><td>انسداد المصفاة</td><td>فحص المصفاة</td></tr>
<tr><td>مياه ملوثة بالزيت</td><td>تسرب داخلي</td><td>فحص المبادلات</td></tr>
<tr><td>تذبذب الحرارة</td><td>صمام أو حساس أو تدفق</td><td>مقارنة القراءات</td></tr>
</table>

<h2>20. الصيانة الوقائية</h2>

<h3>الفحص اليومي</h3>
<ul>
<li>تسجيل درجات حرارة HT وLT.</li>
<li>مراقبة ضغط مياه التبريد.</li>
<li>مراقبة مستوى خزان التمدد.</li>
<li>ملاحظة التسربات والأصوات غير الطبيعية.</li>
<li>مراقبة ضغط وتدفق مياه البحر.</li>
<li>مراجعة الإنذارات المسجلة.</li>
</ul>

<h3>الفحص الدوري</h3>
<ul>
<li>تنظيف مصافي مياه البحر.</li>
<li>فحص المضخات والتسريبات.</li>
<li>تنظيف المبردات حسب تعليمات المصنع.</li>
<li>فحص صمامات التحكم الحراري.</li>
<li>فحص الأنابيب والوصلات.</li>
<li>تحليل عينات مياه التبريد.</li>
</ul>

<h2>21. السلامة أثناء العمل</h2>

<div class="danger">
<strong>تحذير مهم:</strong>
قد تكون مياه التبريد ساخنة وتحت ضغط. لا تفتح غطاء خزان أو فلنجة أو وصلة قبل عزل النظام وتبريده وتفريغ الضغط وفق إجراءات السفينة.
</div>

<ol>
<li>اعزل المضخة أو المعدة قبل الصيانة.</li>
<li>طبق إجراءات القفل ووضع بطاقة التحذير (LOTO).</li>
<li>تأكد من عدم وجود ضغط أو حرارة خطرة قبل الفك.</li>
<li>استخدم معدات الوقاية الشخصية المناسبة.</li>
<li>لا تفتح خطوط مياه البحر قبل عزلها والتأكد من سلامة الصمامات.</li>
<li>لا تشغل المضخة دون التأكد من جاهزية خط السحب والتعبئة حسب نوعها.</li>
<li>بعد الصيانة أعد النظام للخدمة وفق إجراءات التشغيل المعتمدة.</li>
</ol>

<h2>22. المصطلحات الفنية</h2>

<table>
<tr><th>المصطلح</th><th>المعنى</th></tr>
<tr><td>Cooling Water System</td><td>نظام مياه التبريد</td></tr>
<tr><td>HT Circuit</td><td>دائرة الحرارة العالية</td></tr>
<tr><td>LT Circuit</td><td>دائرة الحرارة المنخفضة</td></tr>
<tr><td>Jacket Water</td><td>مياه تبريد جسم المحرك</td></tr>
<tr><td>Fresh Water Pump</td><td>مضخة المياه العذبة</td></tr>
<tr><td>Sea Water Pump</td><td>مضخة مياه البحر</td></tr>
<tr><td>Central Cooler</td><td>المبرد المركزي</td></tr>
<tr><td>Heat Exchanger</td><td>المبادل الحراري</td></tr>
<tr><td>Expansion Tank</td><td>خزان التمدد</td></tr>
<tr><td>Thermostatic Valve</td><td>صمام التحكم الحراري</td></tr>
<tr><td>Bypass</td><td>خط التجاوز</td></tr>
<tr><td>Sea Chest</td><td>صندوق سحب مياه البحر</td></tr>
<tr><td>Strainer</td><td>مصفاة</td></tr>
<tr><td>Cavitation</td><td>التجويف</td></tr>
<tr><td>Charge Air Cooler</td><td>مبرد هواء الشحن</td></tr>
<tr><td>Temperature Sensor</td><td>حساس درجة الحرارة</td></tr>
</table>

<h2>23. أسئلة المراجعة</h2>

<div class="card">
<strong>السؤال الأول:</strong>
ما الفرق بين دائرة HT ودائرة LT؟
</div>

<div class="card">
<strong>السؤال الثاني:</strong>
لماذا نستخدم المياه العذبة داخل المحرك بدلاً من مياه البحر في نظام التبريد غير المباشر؟
</div>

<div class="card">
<strong>السؤال الثالث:</strong>
ما وظيفة المبرد المركزي؟
</div>

<div class="card">
<strong>السؤال الرابع:</strong>
ما وظيفة صمام التحكم الحراري؟
</div>

<div class="card">
<strong>السؤال الخامس:</strong>
ماذا يحدث إذا انسدت مصفاة مياه البحر؟
</div>

<div class="card">
<strong>السؤال السادس:</strong>
ما الأسباب المحتملة لارتفاع حرارة HT مع بقاء حرارة LT طبيعية؟
</div>

<div class="card">
<strong>السؤال السابع:</strong>
ما وظيفة خزان التمدد؟
</div>

<div class="card">
<strong>السؤال الثامن:</strong>
لماذا يتم تبريد هواء الشحن بعد الشاحن التوربيني؟
</div>

<h2>24. المراجع الفنية</h2>

<ul>
<li><a href="https://www.alfalaval.com/industries/marine-and-transportation/marine/heating-and-cooling/" target="_blank" rel="noopener">Alfa Laval - Marine Heating and Cooling</a></li>
<li><a href="https://www.everllence.com/" target="_blank" rel="noopener">Everllence - Marine Engine Technical Information</a></li>
<li><a href="https://www.wartsila.com/" target="_blank" rel="noopener">Wärtsilä - Marine Engine Technology</a></li>
<li><a href="https://www.ksb.com/" target="_blank" rel="noopener">KSB - Pumps and Pump Technology</a></li>
</ul>

<div class="card">
<h3>خلاصة الدرس</h3>
<p>نظام التبريد مسؤول عن نقل الحرارة الزائدة من أجزاء المحرك إلى الوسط الخارجي. المضخات توفر التدفق، والمبردات تنقل الحرارة، والصمامات تتحكم في مسار المياه ودرجة حرارتها، وخزان التمدد يساعد في استقرار الدائرة.</p>
<p>فهم مسار المياه ومراقبة درجات الحرارة والضغوط هو الأساس الصحيح لتشخيص أعطال نظام التبريد.</p>
</div>

</div>
</div>
`,

air:`
<div class="lesson-content" dir="rtl">

<div class="card">
<h2>نظام الهواء والعادم في المحرك البحري</h2>
<p><strong>Air Intake & Exhaust Gas System</strong></p>
<p>يُعد نظام الهواء والعادم من أهم الأنظمة في محركات الديزل البحرية. فهو مسؤول عن توفير الهواء اللازم للاحتراق داخل الأسطوانات، والتخلص من غازات الاحتراق بعد انتهاء عملية القدرة.</p>
<p>تعتمد كفاءة الاحتراق وقوة المحرك واستهلاك الوقود ودرجات حرارة العادم على كفاءة هذا النظام.</p>
</div>

<div class="card">
<h3>1. الوظيفة الأساسية للنظام</h3>
<p>يقوم نظام الهواء والعادم بالوظائف التالية:</p>
<ol>
<li>سحب الهواء النظيف من غرفة المحركات.</li>
<li>ضغط الهواء بواسطة الشاحن التوربيني.</li>
<li>تبريد الهواء المضغوط قبل دخوله إلى الأسطوانات.</li>
<li>توزيع الهواء على أسطوانات المحرك.</li>
<li>المساعدة على طرد غازات الاحتراق القديمة.</li>
<li>إخراج غازات العادم إلى الشاحن التوربيني ونظام العادم.</li>
<li>الاستفادة من حرارة غازات العادم في بعض السفن لإنتاج البخار.</li>
</ol>
</div>

<div class="card">
<h3>2. المسار الكامل للهواء والعادم</h3>
<p>في محرك بحري ثنائي الأشواط مزود بشاحن توربيني، يكون المسار العام كالتالي:</p>
<div style="background:#eaf2f8;color:#102b45;padding:15px;border-radius:10px;text-align:center;line-height:2.1">
<strong>هواء غرفة المحركات</strong><br>
↓<br>
<strong>فلتر الهواء (Air Filter)</strong><br>
↓<br>
<strong>ضاغط التيربو (Compressor)</strong><br>
↓<br>
<strong>مبرد هواء الشحن (Charge Air Cooler)</strong><br>
↓<br>
<strong>مستقبل هواء الشحن (Scavenge Air Receiver)</strong><br>
↓<br>
<strong>منافذ الهواء (Scavenge Ports)</strong><br>
↓<br>
<strong>الأسطوانة (Cylinder)</strong><br>
↓<br>
<strong>صمام العادم (Exhaust Valve)</strong><br>
↓<br>
<strong>مجمع غازات العادم (Exhaust Gas Receiver)</strong><br>
↓<br>
<strong>توربين التيربو (Turbine)</strong><br>
↓<br>
<strong>نظام العادم والمدخنة</strong>
</div>
<p>هذا المسار يوضح نظام المسح أحادي الاتجاه (Uniflow Scavenging) المستخدم في كثير من المحركات البحرية ثنائية الأشواط، وقد يختلف ترتيب المعدات حسب تصميم المحرك.</p>
</div>

<div class="card">
<h3>3. الشاحن التوربيني (Turbocharger)</h3>
<img src="https://www.wartsila.com/images/default-source/encyclopedia/scavenging.jpg?sfvrsn=d42ed045_4" style="width:100%;border-radius:10px;margin:10px 0">
<p>الشاحن التوربيني جهاز يستفيد من طاقة غازات العادم لتشغيل ضاغط الهواء، وبذلك يوفر كمية أكبر من الهواء للمحرك.</p>
<p><strong>الأجزاء الرئيسية:</strong></p>
<ol>
<li>التوربين (Turbine): يستقبل غازات العادم ويحول طاقتها إلى حركة دورانية.</li>
<li>الضاغط (Compressor): يسحب الهواء ويضغطه.</li>
<li>عمود الدوران (Rotor Shaft): يربط التوربين بالضاغط.</li>
<li>المحامل (Bearings): تدعم العمود وتسمح بدورانه.</li>
<li>غلاف التوربين (Turbine Casing).</li>
<li>غلاف الضاغط (Compressor Casing).</li>
<li>فلتر وكاتم صوت السحب (Air Filter Silencer).</li>
</ol>
<p><strong>طريقة العمل:</strong></p>
<ol>
<li>تخرج غازات الاحتراق من الأسطوانات.</li>
<li>تدخل الغازات إلى التوربين.</li>
<li>تدفع الغازات ريش التوربين وتجعله يدور.</li>
<li>يدور العمود المتصل بالضاغط.</li>
<li>يسحب الضاغط الهواء ويضغطه.</li>
<li>يتجه الهواء المضغوط إلى مبرد هواء الشحن.</li>
</ol>
</div>

<div class="card">
<h3>4. الفرق بين التوربين والضاغط</h3>
<table style="width:100%;border-collapse:collapse">
<tr><th style="border:1px solid #bbb;padding:8px">التوربين Turbine</th><th style="border:1px solid #bbb;padding:8px">الضاغط Compressor</th></tr>
<tr><td style="border:1px solid #bbb;padding:8px">يستقبل غازات العادم.</td><td style="border:1px solid #bbb;padding:8px">يستقبل الهواء الخارجي.</td></tr>
<tr><td style="border:1px solid #bbb;padding:8px">يستخرج الطاقة من الغازات.</td><td style="border:1px solid #bbb;padding:8px">يرفع ضغط الهواء.</td></tr>
<tr><td style="border:1px solid #bbb;padding:8px">يدير العمود.</td><td style="border:1px solid #bbb;padding:8px">يدور بواسطة العمود.</td></tr>
</table>
<p>في الشاحن التوربيني التقليدي يرتبط التوربين والضاغط بعمود دوران واحد.</p>
</div>

<div class="card">
<h3>5. مبرد هواء الشحن (Charge Air Cooler)</h3>
<img src="https://www.mdpi.com/processes/processes-11-02924/article_deploy/html/images/processes-11-02924-g001.png" style="width:100%;border-radius:10px;margin:10px 0">
<p>بعد ضغط الهواء داخل الضاغط ترتفع درجة حرارته. لذلك يمر الهواء عبر مبرد خاص قبل دخوله إلى المحرك.</p>
<p><strong>وظائف المبرد:</strong></p>
<ol>
<li>خفض درجة حرارة الهواء المضغوط.</li>
<li>زيادة كثافة الهواء.</li>
<li>زيادة كمية الأكسجين المتاحة للاحتراق.</li>
<li>المساعدة على تحسين كفاءة الاحتراق.</li>
</ol>
<p><strong>أنواع التبريد:</strong></p>
<ul>
<li>مبرد هواء بالمياه (Water Cooled Air Cooler).</li>
<li>مبرد هواء بالهواء (Air Cooled Intercooler) في بعض التطبيقات.</li>
</ul>
<p><strong>القراءات المهمة:</strong></p>
<ul>
<li>درجة حرارة الهواء قبل المبرد وبعده.</li>
<li>ضغط الهواء قبل المبرد وبعده.</li>
<li>فرق الضغط عبر المبرد (Differential Pressure).</li>
<li>درجة حرارة مياه التبريد عند الدخول والخروج.</li>
</ul>
<p>ارتفاع حرارة الهواء بعد المبرد قد يشير إلى اتساخ الأسطح أو ضعف تدفق مياه التبريد أو وجود خلل في دائرة التبريد.</p>
</div>

<div class="card">
<h3>6. مستقبل هواء الشحن (Scavenge Air Receiver)</h3>
<img src="https://i0.wp.com/marineprogress.com/wp-content/uploads/2020/03/the-scavange-reciever-marineprogress-2.jpg" style="width:100%;border-radius:10px;margin:10px 0">
<p>هو خزان كبير يستقبل الهواء المضغوط والمبرد القادم من الشاحن التوربيني، ثم يوزعه على أسطوانات المحرك.</p>
<p><strong>وظائفه:</strong></p>
<ol>
<li>تجميع هواء الشحن.</li>
<li>توزيع الهواء على الأسطوانات.</li>
<li>المساعدة على استقرار ضغط الهواء.</li>
<li>تغذية منافذ الهواء في بطانة الأسطوانة.</li>
</ol>
<p>يجب مراقبة ضغط وحرارة الهواء داخله، وفحص أي تراكم غير طبيعي للمياه أو الزيت.</p>
</div>

<div class="card">
<h3>7. منفاخ الهواء المساعد (Auxiliary Blower)</h3>
<img src="https://www.wartsila.com/images/default-source/encyclopedia/scavenging.jpg?sfvrsn=d42ed045_4" style="width:100%;border-radius:10px;margin:10px 0">
<p>في بعض محركات الديزل البحرية ثنائية الأشواط لا يستطيع الشاحن التوربيني توفير كمية كافية من الهواء عند السرعات والأحمال المنخفضة.</p>
<p>لذلك يُستخدم منفاخ هواء مساعد يعمل كهربائياً لتوفير هواء الشحن عند الحاجة.</p>
<p><strong>وظائفه:</strong></p>
<ol>
<li>توفير الهواء عند انخفاض سرعة المحرك.</li>
<li>المساعدة على طرد غازات الاحتراق من الأسطوانة.</li>
<li>الحفاظ على ضغط هواء الشحن ضمن حدود التشغيل المطلوبة.</li>
</ol>
<p><strong>طريقة العمل العامة:</strong></p>
<ul>
<li>عند انخفاض ضغط هواء الشحن إلى حد التشغيل المحدد، قد يبدأ المنفاخ تلقائياً.</li>
<li>عندما يرتفع ضغط الشحن ويصبح التيربو قادراً على توفير الهواء الكافي، يتوقف المنفاخ وفق نظام التحكم.</li>
</ul>
<p>تختلف طريقة التحكم وحدود التشغيل حسب طراز المحرك.</p>
</div>

<div class="card">
<h3>8. منافذ هواء الشحن (Scavenge Ports)</h3>
<p>في كثير من المحركات البحرية ثنائية الأشواط توجد فتحات في الجزء السفلي من بطانة الأسطوانة تسمح بدخول الهواء المضغوط من مستقبل الهواء إلى داخل الأسطوانة.</p>
<p>عندما يتحرك المكبس إلى الأسفل ويكشف هذه الفتحات، يدخل الهواء إلى الأسطوانة ويساعد على طرد غازات الاحتراق المتبقية.</p>
<p>وعندما يتحرك المكبس إلى الأعلى يغلق منافذ الهواء، فتبدأ مرحلة ضغط الهواء داخل الأسطوانة.</p>
<p>تراكم الكربون أو الرواسب في هذه المنطقة قد يعيق تدفق الهواء ويؤثر في كفاءة المحرك.</p>
</div>

<div class="card">
<h3>9. عملية طرد الغازات (Scavenging)</h3>
<p>تعني عملية المسح أو طرد غازات الاحتراق القديمة وإدخال هواء جديد إلى الأسطوانة.</p>
<p>في محرك ثنائي الأشواط ذي المسح أحادي الاتجاه:</p>
<ol>
<li>يتحرك المكبس إلى الأسفل قرب نهاية شوط القدرة.</li>
<li>يفتح صمام العادم وفق توقيت المحرك.</li>
<li>ينخفض ضغط الأسطوانة وتبدأ الغازات بالخروج.</li>
<li>يكشف المكبس منافذ هواء الشحن.</li>
<li>يدخل الهواء المضغوط إلى الأسطوانة.</li>
<li>يساعد الهواء على دفع الغازات القديمة إلى الخارج عبر صمام العادم.</li>
<li>يغلق صمام العادم وتُغلق منافذ الهواء مع صعود المكبس.</li>
</ol>
<p>تعتمد كفاءة المسح على ضغط الهواء وتوقيت الصمام وتصميم منافذ الأسطوانة وحالة المحرك.</p>
</div>

<div class="card">
<h3>10. صمام العادم (Exhaust Valve)</h3>
<p>يسمح صمام العادم بخروج غازات الاحتراق من الأسطوانة في الوقت المحدد من دورة المحرك.</p>
<p><strong>الأجزاء الرئيسية:</strong></p>
<ul>
<li>رأس الصمام (Valve Head).</li>
<li>مقعد الصمام (Valve Seat).</li>
<li>عمود الصمام (Valve Spindle).</li>
<li>دليل الصمام (Valve Guide).</li>
<li>مشغل الصمام الهيدروليكي أو الميكانيكي حسب التصميم.</li>
<li>نظام تدوير الصمام (Valve Rotator) إذا كان موجوداً.</li>
</ul>
<p>يجب مراقبة حالة الصمام وحرارته وإحكام الإغلاق؛ لأن التسرب أو احتراق سطح الصمام قد يؤدي إلى ارتفاع حرارة العادم وفقدان القدرة.</p>
</div>

<div class="card">
<h3>11. مجمع غازات العادم (Exhaust Gas Receiver)</h3>
<p>هو مجمع يستقبل غازات العادم الخارجة من أسطوانات المحرك، ثم يوجهها إلى توربين الشاحن التوربيني.</p>
<p><strong>وظائفه:</strong></p>
<ol>
<li>تجميع غازات العادم.</li>
<li>توجيه الغازات نحو التوربين.</li>
<li>المساعدة على استمرار تدفق غازات العادم.</li>
<li>توفير مصدر الطاقة اللازم لتشغيل الشاحن التوربيني.</li>
</ol>
<p>يجب فحص العزل الحراري والوصلات والتسربات، والانتباه إلى أي تغير غير طبيعي في درجات الحرارة.</p>
</div>

<div class="card">
<h3>12. غلاية غازات العادم (Exhaust Gas Economizer)</h3>
<img src="https://www.saacke.com/fileadmin/_processed_/8/6/csm_saacke_marine_produkte_kessel_emb-eme-hst__1__749828bf6a.webp" style="width:100%;border-radius:10px;margin:10px 0">
<p>تُستخدم في كثير من السفن لاستعادة جزء من الحرارة الموجودة في غازات العادم والاستفادة منها في إنتاج البخار.</p>
<p><strong>مبدأ العمل:</strong></p>
<ol>
<li>تدخل غازات العادم الساخنة إلى الغلاية.</li>
<li>تمر الغازات على أسطح نقل الحرارة.</li>
<li>تنتقل الحرارة إلى مياه الغلاية.</li>
<li>يساعد ذلك على إنتاج البخار وفق تصميم النظام.</li>
<li>تخرج غازات العادم بعد انخفاض حرارتها إلى نظام المدخنة.</li>
</ol>
<p>يجب مراقبة درجة حرارة الغازات قبل الغلاية وبعدها، وضغط البخار ومستوى المياه وحالة الأنابيب والترسبات.</p>
</div>

<div class="card">
<h3>13. كاتم صوت العادم (Exhaust Silencer)</h3>
<img src="https://muteseal.com/images/EngineExhaustSystem.jpg" style="width:100%;border-radius:10px;margin:10px 0">
<p>يعمل كاتم الصوت على تقليل الضوضاء الناتجة عن تدفق غازات العادم ونبضات الضغط.</p>
<p>تختلف طريقة تركيبه وموقعه حسب تصميم السفينة ونظام العادم.</p>
<p>يجب فحص جسم الكاتم والوصلات والعزل والحوامل، والتأكد من عدم وجود تسرب أو تلف.</p>
</div>

<div class="card">
<h3>14. التمدد الحراري في أنابيب العادم</h3>
<p>تتعرض أنابيب العادم لدرجات حرارة مرتفعة، لذلك تتمدد أثناء التشغيل وتنكمش بعد التوقف.</p>
<p>تستخدم بعض الأنظمة وصلات التمدد (Expansion Joints) لتقليل الإجهاد على الأنابيب والوصلات.</p>
<p>يجب فحص هذه الوصلات بحثاً عن التشققات والتسرب والتلف، وعدم تحميلها بأوزان أو إجهادات غير مصممة لها.</p>
</div>

<div class="card">
<h3>15. أجهزة القياس والمراقبة</h3>
<table style="width:100%;border-collapse:collapse">
<tr><th style="border:1px solid #bbb;padding:8px">الجهاز</th><th style="border:1px solid #bbb;padding:8px">الوظيفة</th></tr>
<tr><td style="border:1px solid #bbb;padding:8px">Boost Pressure Gauge</td><td style="border:1px solid #bbb;padding:8px">قياس ضغط هواء الشحن.</td></tr>
<tr><td style="border:1px solid #bbb;padding:8px">Scavenge Air Temperature Sensor</td><td style="border:1px solid #bbb;padding:8px">قياس حرارة هواء الشحن.</td></tr>
<tr><td style="border:1px solid #bbb;padding:8px">Exhaust Gas Thermometer</td><td style="border:1px solid #bbb;padding:8px">قياس حرارة العادم.</td></tr>
<tr><td style="border:1px solid #bbb;padding:8px">Differential Pressure Gauge</td><td style="border:1px solid #bbb;padding:8px">قياس فرق الضغط عبر المبرد أو الفلتر.</td></tr>
<tr><td style="border:1px solid #bbb;padding:8px">Turbocharger RPM Sensor</td><td style="border:1px solid #bbb;padding:8px">قياس سرعة دوران التيربو.</td></tr>
<tr><td style="border:1px solid #bbb;padding:8px">Air Pressure Transmitter</td><td style="border:1px solid #bbb;padding:8px">إرسال ضغط الهواء إلى نظام المراقبة.</td></tr>
</table>
<p>تختلف الأجهزة المتوفرة حسب نوع المحرك ونظام التحكم.</p>
</div>

<div class="card">
<h3>16. درجات الحرارة والضغوط</h3>
<p>من أهم القراءات التي يجب متابعتها:</p>
<ul>
<li>ضغط هواء الشحن (Scavenge Air Pressure).</li>
<li>درجة حرارة هواء الشحن (Scavenge Air Temperature).</li>
<li>درجة حرارة العادم لكل أسطوانة (Exhaust Gas Temperature).</li>
<li>درجة حرارة العادم قبل التيربو وبعده.</li>
<li>سرعة دوران الشاحن التوربيني.</li>
<li>فرق الضغط عبر مبرد الهواء.</li>
</ul>
<p><strong>تنبيه:</strong> لا توجد قيمة تشغيل واحدة تصلح لجميع المحركات. يجب مقارنة القراءات بدليل الشركة المصنعة وبالقراءات الطبيعية السابقة للمحرك نفسه، مع مراعاة الحمل وظروف التشغيل.</p>
</div>

<div class="card">
<h3>17. الأعطال الشائعة في نظام الهواء</h3>
<p><strong>أولاً: انخفاض ضغط هواء الشحن</strong></p>
<ul>
<li>اتساخ فلتر سحب الهواء.</li>
<li>اتساخ ضاغط التيربو أو تلفه.</li>
<li>اتساخ مبرد هواء الشحن.</li>
<li>تسرب الهواء من الأنابيب أو الوصلات.</li>
<li>ضعف طاقة غازات العادم الواصلة إلى التوربين.</li>
<li>خلل في المنفاخ المساعد أو نظام التحكم.</li>
</ul>
<p><strong>ثانياً: ارتفاع درجة حرارة هواء الشحن</strong></p>
<ul>
<li>ضعف تدفق مياه التبريد إلى المبرد.</li>
<li>اتساخ أسطح التبادل الحراري.</li>
<li>ارتفاع حرارة مياه التبريد الداخلة.</li>
<li>انسداد جزئي في المبرد.</li>
</ul>
<p><strong>ثالثاً: ارتفاع حرارة العادم</strong></p>
<ul>
<li>خلل في الاحتراق أو نظام الحقن.</li>
<li>ضعف كمية هواء الشحن.</li>
<li>اتساخ التيربو أو ضعف كفاءته.</li>
<li>تسرب أو سوء إحكام صمام العادم.</li>
<li>اختلاف أداء إحدى الأسطوانات عن بقية الأسطوانات.</li>
</ul>
</div>

<div class="card">
<h3>18. جدول تشخيص الأعطال</h3>
<table style="width:100%;border-collapse:collapse">
<tr><th style="border:1px solid #bbb;padding:8px">العَرَض</th><th style="border:1px solid #bbb;padding:8px">أسباب محتملة</th><th style="border:1px solid #bbb;padding:8px">الفحص الأولي</th></tr>
<tr><td style="border:1px solid #bbb;padding:8px">انخفاض ضغط الشحن</td><td style="border:1px solid #bbb;padding:8px">فلتر أو تيربو أو تسرب</td><td style="border:1px solid #bbb;padding:8px">فحص الفلتر والوصلات والقراءات.</td></tr>
<tr><td style="border:1px solid #bbb;padding:8px">ارتفاع حرارة الشحن</td><td style="border:1px solid #bbb;padding:8px">مبرد متسخ أو تبريد ضعيف</td><td style="border:1px solid #bbb;padding:8px">فحص تدفق مياه التبريد ودرجات الحرارة.</td></tr>
<tr><td style="border:1px solid #bbb;padding:8px">ارتفاع حرارة عادم أسطوانة واحدة</td><td style="border:1px solid #bbb;padding:8px">حقن أو صمام عادم أو ضغط أسطوانة</td><td style="border:1px solid #bbb;padding:8px">مقارنة القراءات وفحص الأسطوانة وفق الدليل.</td></tr>
<tr><td style="border:1px solid #bbb;padding:8px">اهتزاز أو صوت غير طبيعي بالتيربو</td><td style="border:1px solid #bbb;padding:8px">محامل أو عدم اتزان أو احتكاك</td><td style="border:1px solid #bbb;padding:8px">اتباع إجراء فحص التيربو المعتمد.</td></tr>
<tr><td style="border:1px solid #bbb;padding:8px">تشغيل متكرر للمنفاخ المساعد</td><td style="border:1px solid #bbb;padding:8px">ضغط شحن غير كافٍ أو خلل تحكم</td><td style="border:1px solid #bbb;padding:8px">مقارنة ضغط الشحن وإشارات التحكم.</td></tr>
</table>
</div>

<div class="card">
<h3>19. الصيانة الوقائية</h3>
<ol>
<li>فحص وتنظيف فلتر الهواء حسب تعليمات المصنع.</li>
<li>فحص ضاغط التيربو والتوربين.</li>
<li>مراقبة سرعة التيربو والاهتزاز والضوضاء.</li>
<li>تنظيف مبرد هواء الشحن وفق الإجراء المعتمد.</li>
<li>فحص تصريف المياه المتكثفة من الأماكن المخصصة.</li>
<li>فحص مستقبل هواء الشحن من الرواسب والزيوت.</li>
<li>فحص منافذ الهواء عند الصيانة المقررة.</li>
<li>فحص صمامات العادم ومقاعدها.</li>
<li>فحص مجمع العادم والعزل والوصلات.</li>
<li>مراجعة سجل درجات حرارة العادم وضغط الشحن.</li>
</ol>
</div>

<div class="card">
<h3>20. السلامة أثناء العمل</h3>
<ul>
<li>غازات العادم شديدة الحرارة؛ لا تلمس الأنابيب أثناء التشغيل.</li>
<li>لا تفتح أغطية التيربو أو المبرد أثناء التشغيل.</li>
<li>اتبع إجراءات العزل والتأمين (LOTO) قبل أعمال الصيانة.</li>
<li>تأكد من توقف المعدة وبرودتها وتفريغ الضغوط قبل الفك.</li>
<li>لا تقترب من الأجزاء الدوارة دون الحواجز الواقية.</li>
<li>استخدم معدات الوقاية الشخصية المناسبة.</li>
<li>لا تشغل المحرك إذا وُجد تسرب خطير في غازات العادم أو خطر حريق.</li>
<li>لا تنفذ تنظيفاً أو غسيلاً للتيربو إلا وفق تعليمات المصنع.</li>
</ul>
</div>

<div class="card">
<h3>21. المصطلحات الفنية</h3>
<table style="width:100%;border-collapse:collapse">
<tr><th style="border:1px solid #bbb;padding:8px">المصطلح الإنجليزي</th><th style="border:1px solid #bbb;padding:8px">المعنى العربي</th></tr>
<tr><td style="border:1px solid #bbb;padding:8px">Air Intake</td><td style="border:1px solid #bbb;padding:8px">سحب الهواء</td></tr>
<tr><td style="border:1px solid #bbb;padding:8px">Turbocharger</td><td style="border:1px solid #bbb;padding:8px">الشاحن التوربيني</td></tr>
<tr><td style="border:1px solid #bbb;padding:8px">Compressor</td><td style="border:1px solid #bbb;padding:8px">الضاغط</td></tr>
<tr><td style="border:1px solid #bbb;padding:8px">Turbine</td><td style="border:1px solid #bbb;padding:8px">التوربين</td></tr>
<tr><td style="border:1px solid #bbb;padding:8px">Charge Air Cooler</td><td style="border:1px solid #bbb;padding:8px">مبرد هواء الشحن</td></tr>
<tr><td style="border:1px solid #bbb;padding:8px">Scavenge Air Receiver</td><td style="border:1px solid #bbb;padding:8px">مستقبل هواء الشحن</td></tr>
<tr><td style="border:1px solid #bbb;padding:8px">Auxiliary Blower</td><td style="border:1px solid #bbb;padding:8px">منفاخ الهواء المساعد</td></tr>
<tr><td style="border:1px solid #bbb;padding:8px">Scavenging</td><td style="border:1px solid #bbb;padding:8px">طرد غازات الاحتراق وإدخال الهواء</td></tr>
<tr><td style="border:1px solid #bbb;padding:8px">Exhaust Valve</td><td style="border:1px solid #bbb;padding:8px">صمام العادم</td></tr>
<tr><td style="border:1px solid #bbb;padding:8px">Exhaust Gas Receiver</td><td style="border:1px solid #bbb;padding:8px">مجمع غازات العادم</td></tr>
<tr><td style="border:1px solid #bbb;padding:8px">Exhaust Gas Economizer</td><td style="border:1px solid #bbb;padding:8px">غلاية غازات العادم</td></tr>
<tr><td style="border:1px solid #bbb;padding:8px">Boost Pressure</td><td style="border:1px solid #bbb;padding:8px">ضغط الشحن</td></tr>
<tr><td style="border:1px solid #bbb;padding:8px">Expansion Joint</td><td style="border:1px solid #bbb;padding:8px">وصلة التمدد</td></tr>
</table>
</div>

<div class="card">
<h3>22. أسئلة المراجعة</h3>
<ol>
<li>ما الوظيفة الأساسية للشاحن التوربيني؟</li>
<li>ما الفرق بين التوربين والضاغط؟</li>
<li>لماذا يتم تبريد الهواء بعد ضغطه؟</li>
<li>ما وظيفة مستقبل هواء الشحن؟</li>
<li>لماذا تحتاج بعض المحركات إلى منفاخ هواء مساعد؟</li>
<li>ما المقصود بعملية Scavenging؟</li>
<li>ما وظيفة صمام العادم؟</li>
<li>ما أسباب انخفاض ضغط هواء الشحن؟</li>
<li>ما أسباب ارتفاع حرارة غازات العادم؟</li>
<li>كيف نستفيد من حرارة العادم في السفينة؟</li>
</ol>
</div>

<div class="card">
<h3>23. خلاصة الدرس</h3>
<p>يعتمد نظام الهواء والعادم على مجموعة معدات تعمل معاً لتوفير الهواء اللازم للاحتراق والتخلص من غازات الاحتراق.</p>
<p>يستفيد الشاحن التوربيني من طاقة العادم لضغط الهواء، ثم يقوم مبرد هواء الشحن بخفض حرارته، ويستقبل مجمع هواء الشحن الهواء ويوزعه على الأسطوانات. بعد الاحتراق تخرج الغازات عبر صمام العادم إلى مجمع العادم ثم إلى التوربين ونظام العادم.</p>
<p>إن مراقبة ضغط وحرارة هواء الشحن ودرجات حرارة العادم وسرعة التيربو تساعد على اكتشاف الأعطال مبكراً والمحافظة على كفاءة المحرك.</p>
</div>

<div class="card">
<h3>24. المراجع الفنية</h3>
<ul>
<li><a href="https://www.wartsila.com/encyclopedia/term/scavenging" target="_blank">Wärtsilä Encyclopedia – Scavenging</a></li>
<li><a href="https://www.mdpi.com/2227-9717/11/10/2924" target="_blank">MDPI – Marine Engine Research</a></li>
<li><a href="https://www.saacke.com/" target="_blank">SAACKE – Marine Boilers</a></li>
<li><a href="https://www.wingd.com/" target="_blank">WinGD – Marine Engine Technical Resources</a></li>
</ul>
<p>يجب الرجوع إلى دليل المصنع الخاص بطراز المحرك والشاحن التوربيني قبل تنفيذ أي إجراء تشغيلي أو صيانة.</p>
</div>

</div>

`,


faults:`
<div class="lesson-content" dir="rtl">

<div class="card">
<h2>الأعطال والفحص في المحرك البحري الرئيسي</h2>
<p><strong>Engine Troubleshooting & Inspection</strong></p>
<p>يهدف هذا الدرس إلى تعلّم كيفية ملاحظة الأعطال، وتحليل الأعراض، وتحديد الأسباب المحتملة، وإجراء الفحوصات بطريقة منظمة وآمنة. لا يكفي أن نعرف أن المحرك يعاني من مشكلة؛ بل يجب أن نفهم لماذا حدثت المشكلة، وكيف نثبت سببها قبل استبدال أي قطعة.</p>
</div>

<div class="card">
<h3>1. القواعد الأساسية لتشخيص الأعطال</h3>
<ol>
<li><strong>ملاحظة العَرَض (Symptom):</strong> ما الذي حدث؟ هل انخفض الضغط؟ ارتفعت الحرارة؟ ظهر صوت غير طبيعي؟</li>
<li><strong>تحديد وقت ظهور العطل:</strong> عند بدء التشغيل، أو أثناء زيادة الحمل، أو بعد ساعات من التشغيل؟</li>
<li><strong>قراءة الإنذارات (Alarms):</strong> مراجعة شاشة المراقبة وسجل الإنذارات وتسجيل وقت حدوثها.</li>
<li><strong>مقارنة القراءات:</strong> مقارنة الأسطوانة المتأثرة ببقية الأسطوانات، ومقارنة القيم الحالية بالسجل الطبيعي للمحرك.</li>
<li><strong>الفحص البصري:</strong> البحث عن تسرب، أو تلف، أو اهتزاز، أو تغير في اللون، أو رائحة غير طبيعية.</li>
<li><strong>تحديد السبب:</strong> لا تستبدل القطعة لمجرد ظهور إنذار مرتبط بها؛ افحص الحساس والتوصيلات والنظام نفسه.</li>
<li><strong>تنفيذ الإجراء التصحيحي:</strong> وفق تعليمات المصنع وإجراءات السفينة.</li>
<li><strong>التحقق بعد الإصلاح:</strong> التأكد من اختفاء سبب العطل واستقرار القراءات وتسجيل ما تم عمله.</li>
</ol>
</div>

<div class="card">
<h3>2. احتياطات السلامة قبل الفحص</h3>
<ul>
<li>أبلغ المسؤول عن المحرك والجسر حسب إجراءات السفينة قبل أي عمل يؤثر في التشغيل.</li>
<li>لا تفك أي جزء والمحرك يعمل، إلا إذا كانت هناك تعليمات فحص معتمدة تسمح بذلك.</li>
<li>اعزل مصادر الطاقة والضغط، وطبّق نظام القفل ووضع بطاقة التحذير (Lockout/Tagout) عند الحاجة.</li>
<li>تأكد من انخفاض الضغط وتبريد الأجزاء قبل فتح خطوط الوقود أو الزيت أو المياه.</li>
<li>لا تستخدم اليد للبحث عن تسرب الوقود عالي الضغط؛ فقد يخترق الجلد ويسبب إصابة خطيرة.</li>
<li>لا تفتح أبواب علبة المرفق (Crankcase) عند وجود اشتباه بارتفاع حرارتها أو حدوث ضباب زيت، واتبع تعليمات المصنع وفترة الانتظار المحددة.</li>
<li>لا تتجاوز أي حماية أو تفصل إنذاراً لتستمر في التشغيل دون تصريح وإجراء معتمد.</li>
</ul>
<p><strong>ملاحظة مهمة:</strong> بعض الأعطال تستوجب تخفيض الحمل أو إيقاف المحرك. القرار يعتمد على نوع الإنذار وخطورته وتعليمات المصنع وإجراءات السفينة.</p>
</div>

<div class="card">
<h3>3. أعطال نظام زيت التزييت (Lubricating Oil System)</h3>

<h4>العطل 1: انخفاض ضغط زيت التزييت</h4>
<p><strong>Low Lubricating Oil Pressure</strong></p>
<p><strong>الأعراض:</strong> ظهور إنذار انخفاض الضغط، أو تذبذب قراءة مقياس الضغط، أو عمل إنذار الحماية.</p>
<p><strong>الأسباب المحتملة:</strong></p>
<ul>
<li>انخفاض مستوى الزيت في الخزان.</li>
<li>انسداد مصفاة السحب (Suction Strainer).</li>
<li>توقف مضخة الزيت أو ضعف أدائها.</li>
<li>تسرب في أحد خطوط الزيت.</li>
<li>تآكل المضخة أو وجود مشكلة في صمام تنظيم الضغط.</li>
<li>ارتفاع درجة حرارة الزيت وانخفاض لزوجته.</li>
<li>تلف حساس الضغط أو خلل في توصيلاته.</li>
</ul>
<p><strong>الفحص:</strong></p>
<ol>
<li>راجع مستوى الزيت في الخزان.</li>
<li>قارن قراءة لوحة التحكم بمقياس الضغط المحلي إن وجد.</li>
<li>تحقق من حالة المضخة وضغط السحب والطرد.</li>
<li>افحص وجود تسرب خارجي.</li>
<li>راجع فرق الضغط عبر الفلتر.</li>
<li>تحقق من درجة حرارة الزيت وحالته.</li>
<li>افحص الحساس والتوصيلات الكهربائية عند اختلاف القراءات.</li>
</ol>
<p><strong>الإجراء:</strong> لا تستمر في التشغيل عند انخفاض الضغط إلى مستوى خطر. اتبع إجراءات المحرك لتخفيض الحمل أو الإيقاف الآمن، ثم عالج السبب.</p>

<h4>العطل 2: ارتفاع درجة حرارة زيت التزييت</h4>
<p><strong>High Lubricating Oil Temperature</strong></p>
<p><strong>الأسباب المحتملة:</strong> ضعف التبريد، اتساخ مبرد الزيت، نقص تدفق مياه التبريد، خلل الصمام الحراري، ارتفاع الحمل، أو انخفاض مستوى الزيت.</p>
<p><strong>الفحص:</strong></p>
<ol>
<li>قارن درجة حرارة الزيت قبل المبرد وبعده.</li>
<li>تحقق من تدفق مياه التبريد ودرجات حرارتها.</li>
<li>افحص حالة مبرد الزيت (L.O Cooler).</li>
<li>تحقق من وضع الصمام الحراري (Thermostatic Valve).</li>
<li>افحص مستوى الزيت ونتائج تحليل العينة.</li>
<li>قارن درجة الحرارة مع الحمل وظروف التشغيل.</li>
</ol>

<h4>العطل 3: ارتفاع فرق الضغط عبر فلتر الزيت</h4>
<p><strong>High Differential Pressure Across L.O Filter</strong></p>
<p><strong>الأسباب:</strong> انسداد عنصر الفلتر، تراكم الرواسب، تلوث الزيت، أو انخفاض درجة حرارة الزيت وارتفاع لزوجته.</p>
<p><strong>الفحص:</strong> قراءة ضغط الدخول والخروج، ومراجعة فرق الضغط، والتحقق من مؤشر الانسداد، وفحص الفلتر وفق إجراء المصنع.</p>
<p><strong>الإجراء:</strong> تنظيف أو استبدال عنصر الفلتر حسب تعليمات المصنع، والتحقق من سبب تراكم الأوساخ قبل إعادة التشغيل.</p>

<h4>العطل 4: انخفاض مستوى الزيت في الخزان</h4>
<p><strong>Low Lubricating Oil Level</strong></p>
<p><strong>الأسباب:</strong> تسرب خارجي، تسرب إلى نظام آخر، استهلاك غير طبيعي، أو قراءة خاطئة لحساس المستوى.</p>
<p><strong>الفحص:</strong> التحقق من مستوى الخزان بالطريقة المعتمدة، وفحص خطوط الزيت والمبردات ومناطق المحامل، ومراجعة سجل الاستهلاك والإضافات.</p>
<p><strong>تنبيه:</strong> لا تضف زيتاً قبل التأكد من نوع الزيت الصحيح ومصدر فقدان المستوى.</p>

<h4>العطل 5: تلوث زيت التزييت بالماء</h4>
<p><strong>Water Contamination in Lubricating Oil</strong></p>
<p><strong>علامات محتملة:</strong> تغير لون الزيت، ظهور مستحلب، ارتفاع محتوى الماء في التحليل، أو وجود مياه في قاع الخزان.</p>
<p><strong>الأسباب:</strong> تسرب من مبرد الزيت، تسرب من أحد الأنظمة المتصلة، أو دخول مياه أثناء أعمال الصيانة.</p>
<p><strong>الفحص:</strong> أخذ عينة بطريقة صحيحة، وفحص المبرد، ومراجعة تحليل الزيت، والتحقق من مصادر دخول المياه.</p>
<p><strong>الإجراء:</strong> تحديد مصدر التلوث ومعالجته، ثم اتخاذ قرار التنقية أو الاستبدال وفق نتائج التحليل وتعليمات المصنع.</p>

<h4>العطل 6: انخفاض ضغط مضخة التزييت المسبق</h4>
<p><strong>Pre-Lubrication Pump Low Pressure</strong></p>
<p><strong>الأسباب:</strong> ضعف المضخة، انسداد خط السحب، انخفاض مستوى الزيت، وجود هواء في خط السحب، أو مشكلة كهربائية في المحرك المشغل للمضخة.</p>
<p><strong>الفحص:</strong> تحقق من التغذية الكهربائية، وصوت المضخة، وضغط الطرد، ومستوى الزيت، وحالة المصفاة. لا تبدأ المحرك إذا كانت شروط التزييت المسبق المطلوبة غير متحققة.</p>
</div>

<div class="card">
<h3>4. أعطال نظام مياه التبريد (Cooling Water System)</h3>

<h4>العطل 7: ارتفاع درجة حرارة مياه التبريد HT</h4>
<p><strong>High HT Cooling Water Temperature</strong></p>
<p><strong>الأسباب المحتملة:</strong></p>
<ul>
<li>ضعف تدفق مياه التبريد.</li>
<li>خلل مضخة المياه العذبة.</li>
<li>انسداد أو ترسبات داخل المبرد.</li>
<li>خلل الصمام الحراري أو خط التجاوز (Bypass).</li>
<li>وجود هواء داخل النظام.</li>
<li>تراكم الرواسب داخل مجاري التبريد.</li>
<li>زيادة الحمل أو وجود مشكلة احتراق في إحدى الأسطوانات.</li>
</ul>
<p><strong>الفحص:</strong></p>
<ol>
<li>راجع درجة حرارة الدخول والخروج من المحرك.</li>
<li>قارن قراءة HT مع القراءة المحلية.</li>
<li>تحقق من ضغط وتدفق مضخة المياه.</li>
<li>افحص الصمام الحراري ومسار التجاوز.</li>
<li>تحقق من مستوى المياه في خزان التمدد.</li>
<li>افحص المبرد ومؤشرات التلوث أو الانسداد.</li>
<li>قارن درجات حرارة الأسطوانات إذا كانت القياسات متاحة.</li>
</ol>

<h4>العطل 8: ارتفاع درجة حرارة مياه LT</h4>
<p><strong>High LT Cooling Water Temperature</strong></p>
<p><strong>الأسباب:</strong> ضعف مياه البحر، اتساخ المبرد المركزي، ضعف مضخة LT، أو ارتفاع درجة حرارة مياه البحر الداخلة.</p>
<p><strong>الفحص:</strong> افحص مصفاة مياه البحر، وضغط المضخة، ودرجات الحرارة قبل وبعد المبرد المركزي، وتأكد من عدم وجود انسداد أو ترسبات.</p>

<h4>العطل 9: انخفاض ضغط مياه التبريد</h4>
<p><strong>Low Cooling Water Pressure</strong></p>
<p><strong>الأسباب:</strong> انخفاض المستوى، تسرب، ضعف المضخة، انسداد السحب، أو دخول الهواء إلى النظام.</p>
<p><strong>الفحص:</strong> راجع مستوى خزان التمدد، وافحص التسربات، وتحقق من ضغط السحب والطرد وحالة المضخة.</p>

<h4>العطل 10: ارتفاع درجة حرارة أسطوانة واحدة</h4>
<p><strong>High Temperature on One Cylinder</strong></p>
<p><strong>الأسباب المحتملة:</strong> خلل في الحاقن، احتراق غير طبيعي، ضعف تدفق مياه التبريد في الأسطوانة، انسداد مجرى تبريد، أو مشكلة في صمام العادم.</p>
<p><strong>الفحص:</strong></p>
<ol>
<li>قارن درجة حرارة الأسطوانة ببقية الأسطوانات.</li>
<li>راجع ضغط الاحتراق ودرجة حرارة العادم إن توفرت القياسات.</li>
<li>تحقق من الحاقن وفق تعليمات المصنع.</li>
<li>راجع تدفق مياه التبريد الخاص بالأسطوانة.</li>
<li>افحص سجلات الصيانة وأي تغيّر حديث في الأداء.</li>
</ol>
<p><strong>ملاحظة:</strong> ارتفاع حرارة أسطوانة واحدة لا يعني بالضرورة أن المشكلة من التبريد وحده؛ يجب فحص الاحتراق والحقن أيضاً.</p>

<h4>العطل 11: انخفاض مستوى مياه خزان التمدد</h4>
<p><strong>Low Expansion Tank Level</strong></p>
<p><strong>الأسباب:</strong> تسرب خارجي، تسرب داخلي، تنفيس غير طبيعي، أو خلل في حساس المستوى.</p>
<p><strong>الفحص:</strong> افحص الخزان وخطوطه والوصلات والمبردات، وراجع سجل الإضافة. إذا كان النقص متكرراً، لا تكتفِ بإضافة المياه؛ ابحث عن مصدر الفقد.</p>

<h4>العطل 12: تكرار دخول الهواء إلى نظام التبريد</h4>
<p><strong>Air in Cooling Water System</strong></p>
<p><strong>الأعراض:</strong> تذبذب الضغط، أصوات غير طبيعية في المضخة، وعدم استقرار درجة الحرارة.</p>
<p><strong>الأسباب:</strong> تسرب في جهة السحب، تعبئة غير صحيحة، أو خلل في التنفيس.</p>
<p><strong>الفحص:</strong> تحقق من وصلات السحب، ومستوى الخزان، وإجراءات التنفيس المعتمدة. لا تفتح النظام وهو ساخن أو مضغوط.</p>
</div>

<div class="card">
<h3>5. أعطال نظام الوقود والحقن (Fuel Oil & Injection System)</h3>

<h4>العطل 13: انخفاض ضغط الوقود قبل المحرك</h4>
<p><strong>Low Fuel Supply Pressure</strong></p>
<p><strong>الأسباب:</strong> انسداد الفلتر، ضعف مضخة التغذية، انخفاض مستوى الوقود، وجود هواء، أو خلل في صمام تنظيم الضغط.</p>
<p><strong>الفحص:</strong> قارن ضغط الدخول والخروج من الفلاتر، وافحص ضغط المضخة، ومستوى الوقود، وخطوط السحب، وحالة صمام التنظيم.</p>

<h4>العطل 14: ارتفاع فرق الضغط عبر فلتر الوقود</h4>
<p><strong>High Fuel Filter Differential Pressure</strong></p>
<p><strong>الأسباب:</strong> انسداد الفلتر، وجود شوائب، تلوث الوقود، أو ارتفاع لزوجة الوقود.</p>
<p><strong>الفحص:</strong> راقب الضغط قبل الفلتر وبعده، وتحقق من درجة حرارة الوقود ولزوجته وفق متطلبات المحرك، وافحص الفلتر حسب الإجراء المعتمد.</p>

<h4>العطل 15: ارتفاع درجة حرارة الوقود بشكل غير طبيعي</h4>
<p><strong>High Fuel Temperature</strong></p>
<p><strong>الأسباب:</strong> خلل في سخان الوقود، صمام التحكم، حساس الحرارة، أو نظام تدوير الوقود.</p>
<p><strong>الفحص:</strong> قارن درجة الحرارة الفعلية بالقيمة المطلوبة لطراز المحرك ونوع الوقود، وافحص الحساس وصمام التحكم والسخان.</p>

<h4>العطل 16: اختلاف درجات حرارة العادم بين الأسطوانات</h4>
<p><strong>Exhaust Gas Temperature Deviation</strong></p>
<p><strong>الأسباب المحتملة:</strong> اختلاف كمية الوقود المحقونة، خلل الحاقن، ضعف ضغط الاحتراق، تسرب صمام العادم، أو خلل في حساس الحرارة.</p>
<p><strong>الفحص:</strong></p>
<ol>
<li>حدد الأسطوانة ذات القراءة المختلفة.</li>
<li>تحقق من صحة الحساس والتوصيلات.</li>
<li>قارن ضغط الاحتراق وقراءات الأسطوانة الأخرى.</li>
<li>افحص نظام الحقن وفق تعليمات المصنع.</li>
<li>تحقق من حالة صمام العادم إذا دعت القراءات إلى ذلك.</li>
</ol>
<p><strong>تنبيه:</strong> درجة حرارة العادم المرتفعة والمنخفضة قد تنتجان عن أسباب مختلفة؛ لا تحكم على حالة الحاقن من الحرارة وحدها.</p>

<h4>العطل 17: ضعف قدرة المحرك أو انخفاض العزم</h4>
<p><strong>Low Engine Power</strong></p>
<p><strong>الأسباب:</strong> نقص إمداد الوقود، خلل في الحقن، انخفاض ضغط هواء الشحن، اتساخ مبرد الهواء، أو مقاومة غير طبيعية في مسار العادم.</p>
<p><strong>الفحص:</strong> قارن الحمل والسرعة والضغط ودرجات الحرارة مع سجل التشغيل، وافحص الوقود والهواء والشاحن التوربيني والعادم.</p>

<h4>العطل 18: احتراق غير منتظم أو اهتزاز المحرك</h4>
<p><strong>Irregular Combustion / Engine Vibration</strong></p>
<p><strong>الأسباب المحتملة:</strong> اختلاف الاحتراق بين الأسطوانات، خلل في الحاقن، مشكلة في توقيت الحقن، أو مشكلة ميكانيكية.</p>
<p><strong>الفحص:</strong> راجع قراءات الأسطوانات، وضغط الاحتراق، ودرجات حرارة العادم، وسجل الاهتزاز. لا تفك أجزاء الحقن قبل عزل الضغط وتنفيذ إجراءات السلامة.</p>

<h4>العطل 19: تسرب وقود من خطوط الحقن</h4>
<p><strong>Fuel Leakage</strong></p>
<p><strong>الأسباب:</strong> تلف وصلة، أو أنبوب، أو مانع تسرب، أو تركيب غير صحيح.</p>
<p><strong>الفحص:</strong> افحص المنطقة بصرياً من مسافة آمنة وباستخدام وسيلة الكشف المعتمدة. لا تلمس أي تسرب ولا تبحث عنه بالأصابع.</p>
<p><strong>الإجراء:</strong> اتبع إجراء عزل الضغط وإيقاف النظام المتأثر، ثم استبدل الجزء المتضرر وفق دليل المصنع.</p>

<h4>العطل 20: صعوبة بدء تشغيل المحرك بسبب نظام الوقود</h4>
<p><strong>Fuel-Related Starting Failure</strong></p>
<p><strong>الأسباب:</strong> عدم توفر ضغط الوقود المطلوب، وجود هواء، خلل في صمامات الوقود، أو عدم تحقق شروط التحكم الإلكتروني.</p>
<p><strong>الفحص:</strong> تحقق من توفر الوقود، وضغط التغذية، وحالة الفلاتر، وإشارات التحكم، وسجل الإنذارات قبل محاولة تشغيل جديدة.</p>
</div>

<div class="card">
<h3>6. أعطال نظام الهواء والشاحن التوربيني (Air & Turbocharger System)</h3>

<h4>العطل 21: انخفاض ضغط هواء الشحن</h4>
<p><strong>Low Scavenge Air Pressure</strong></p>
<p><strong>الأسباب:</strong> ضعف الشاحن التوربيني، تسرب هواء، اتساخ ضاغط الشاحن، اتساخ مبرد هواء الشحن، أو انسداد مسار الهواء.</p>
<p><strong>الفحص:</strong></p>
<ol>
<li>قارن ضغط هواء الشحن مع الحمل وسرعة المحرك.</li>
<li>افحص وجود تسرب في خطوط الهواء والوصلات.</li>
<li>راجع فرق الضغط ودرجات الحرارة عبر مبرد الهواء.</li>
<li>افحص حالة الشاحن التوربيني حسب إجراء المصنع.</li>
<li>تحقق من حالة الفلاتر ومداخل الهواء.</li>
</ol>

<h4>العطل 22: ارتفاع درجة حرارة هواء الشحن</h4>
<p><strong>High Charge Air Temperature</strong></p>
<p><strong>الأسباب:</strong> اتساخ مبرد هواء الشحن، ضعف تدفق مياه التبريد، ارتفاع حرارة مياه LT، أو خلل حساس الحرارة.</p>
<p><strong>الفحص:</strong> قارن حرارة الهواء قبل المبرد وبعده، وتحقق من تدفق مياه التبريد، وافحص نظافة المبرد والحساس.</p>

<h4>العطل 23: ارتفاع فرق الضغط عبر مبرد هواء الشحن</h4>
<p><strong>High Differential Pressure Across Charge Air Cooler</strong></p>
<p><strong>الأسباب:</strong> تراكم الأوساخ أو الزيت أو الرواسب داخل مجرى الهواء، أو وجود انسداد في مسار الهواء.</p>
<p><strong>الفحص:</strong> قارن ضغط الدخول والخروج، وراجع تعليمات تنظيف المبرد، وافحص تصريف المياه المتكثفة إن كان النظام مجهزاً به.</p>

<h4>العطل 24: ارتفاع سرعة الشاحن التوربيني أو صدور صوت غير طبيعي</h4>
<p><strong>Turbocharger Abnormal Noise / Speed</strong></p>
<p><strong>الأسباب المحتملة:</strong> تلف محمل، عدم اتزان مجموعة الدوران، تلوث التوربين أو الضاغط، أو وجود جسم غريب في المسار.</p>
<p><strong>الفحص:</strong> راجع الإنذارات والاهتزاز والحرارة والضغط، وافحص سجلات الصيانة. لا تفتح الشاحن أو تقترب من الأجزاء الدوارة أثناء التشغيل.</p>

<h4>العطل 25: ارتفاع درجة حرارة غازات العادم قبل التوربين</h4>
<p><strong>High Exhaust Gas Temperature Before Turbine</strong></p>
<p><strong>الأسباب:</strong> زيادة الحمل، خلل في الاحتراق، خلل الحاقن، توقيت حقن غير مناسب، أو مشكلة في صمام العادم.</p>
<p><strong>الفحص:</strong> قارن درجات حرارة الأسطوانات، والحمل، وضغط الاحتراق، وافحص نظام الوقود والعادم.</p>

<h4>العطل 26: ارتفاع درجة حرارة غازات العادم بعد التوربين</h4>
<p><strong>High Exhaust Gas Temperature After Turbine</strong></p>
<p><strong>الأسباب المحتملة:</strong> انخفاض كفاءة التوربين، تغير ظروف التشغيل، اتساخ مسار الغاز، أو خلل في القياس.</p>
<p><strong>الفحص:</strong> قارن درجات الحرارة قبل التوربين وبعده، وراجع ضغط هواء الشحن والحمل، وافحص الحساسات ومسار العادم.</p>

<h4>العطل 27: عدم عمل منفاخ الهواء المساعد</h4>
<p><strong>Auxiliary Blower Failure</strong></p>
<p><strong>الأسباب:</strong> فقدان التغذية الكهربائية، عطل المحرك الكهربائي، مشكلة في الكونتاكتور، أو خلل في إشارة التحكم.</p>
<p><strong>الفحص:</strong> راجع الإنذار، وتحقق من التغذية والحماية الكهربائية وإشارة التشغيل، وافحص حالة المروحة وفق إجراءات العزل.</p>
<p><strong>ملاحظة:</strong> طريقة عمل المنفاخ التلقائي وشروط تشغيله تختلف حسب تصميم المحرك.</p>

<h4>العطل 28: ارتفاع مقاومة مسار العادم</h4>
<p><strong>High Exhaust Back Pressure</strong></p>
<p><strong>الأسباب:</strong> انسداد أو ترسبات في مسار العادم، مشكلة في الغلاية الاقتصادية، أو خلل في أحد مكونات خط العادم.</p>
<p><strong>الفحص:</strong> راجع ضغط العادم، وافحص المسار والمعدات المتصلة وفق تعليمات السلامة، وقارن القراءات ببيانات المصنع.</p>
</div>

<div class="card">
<h3>7. أعطال الأجزاء الميكانيكية (Mechanical Faults)</h3>

<h4>العطل 29: صوت طرق غير طبيعي في المحرك</h4>
<p><strong>Abnormal Knocking Noise</strong></p>
<p><strong>الأسباب المحتملة:</strong> احتراق غير طبيعي، مشكلة في المحامل، خلوص غير مناسب، أو مشكلة في أجزاء الحركة.</p>
<p><strong>الفحص:</strong> حدد مصدر الصوت من خلال المراقبة الآمنة، وراجع ضغط الزيت ودرجات الحرارة والاهتزاز وقراءات الأسطوانات.</p>
<p><strong>الإجراء:</strong> الصوت الجديد أو الشديد يستوجب الإبلاغ والتقييم الفوري وفق إجراءات السفينة، وقد يتطلب تخفيض الحمل أو الإيقاف.</p>

<h4>العطل 30: ارتفاع حرارة محمل رئيسي</h4>
<p><strong>High Main Bearing Temperature</strong></p>
<p><strong>الأسباب:</strong> ضعف تدفق الزيت، انسداد مجرى التزييت، تلف المحمل، أو مشكلة في القياس.</p>
<p><strong>الفحص:</strong> قارن حرارة المحامل، وتحقق من ضغط الزيت وتدفقه، وراجع الإنذارات السابقة وسجل الاهتزاز.</p>

<h4>العطل 31: ارتفاع حرارة محمل عمود المرفق</h4>
<p><strong>Crankshaft Bearing Overheating</strong></p>
<p><strong>الأسباب:</strong> نقص التزييت، تلوث الزيت، تلف سطح المحمل، أو وجود حمل غير طبيعي.</p>
<p><strong>الفحص:</strong> راجع ضغط الزيت وحرارة المحمل وتحليل الزيت، واتبع تعليمات المصنع بشأن الفحص الداخلي.</p>

<h4>العطل 32: اهتزاز المحرك أعلى من المعتاد</h4>
<p><strong>Excessive Engine Vibration</strong></p>
<p><strong>الأسباب:</strong> عدم انتظام الاحتراق، خلل في الأسطوانات، مشكلة في المحامل، أو مشكلة في التثبيت أو منظومة نقل الحركة.</p>
<p><strong>الفحص:</strong> قارن الاهتزاز بقراءات التشغيل السابقة، وحدد ظروف ظهوره، وراجع قراءات الأسطوانات والمحامل ونظام التثبيت.</p>

<h4>العطل 33: ارتفاع حرارة بطانة الأسطوانة</h4>
<p><strong>High Cylinder Liner Temperature</strong></p>
<p><strong>الأسباب:</strong> ضعف تبريد البطانة، ترسبات في مجاري المياه، خلل في الاحتراق، أو مشكلة في تزييت الأسطوانة.</p>
<p><strong>الفحص:</strong> قارن درجات حرارة البطانات، وتحقق من تدفق مياه التبريد، وراجع حالة الاحتراق واستهلاك زيت الأسطوانات.</p>

<h4>العطل 34: ارتفاع استهلاك زيت الأسطوانات</h4>
<p><strong>High Cylinder Oil Consumption</strong></p>
<p><strong>الأسباب:</strong> ضبط غير مناسب لمعدل التغذية، تآكل البطانة أو حلقات المكبس، أو ظروف احتراق غير طبيعية.</p>
<p><strong>الفحص:</strong> راجع سجل الاستهلاك لكل أسطوانة، وإعدادات نظام التزييت، وتقارير فحص البطانة والمكبس عند توفرها.</p>

<h4>العطل 35: وجود خدوش أو تلميع غير طبيعي في بطانة الأسطوانة</h4>
<p><strong>Cylinder Liner Scuffing / Polishing</strong></p>
<p><strong>الأسباب المحتملة:</strong> ضعف التزييت، ظروف تشغيل غير مناسبة، تلوث، أو ارتفاع حراري.</p>
<p><strong>الفحص:</strong> يعتمد على فحص الأسطوانة وفق إجراءات المصنع، ومراجعة استهلاك الزيت ودرجات الحرارة ونتائج تحليل الزيت.</p>
<p><strong>تنبيه:</strong> لا تستنتج حالة البطانة من عرض واحد فقط؛ يلزم جمع نتائج الفحص والقياسات.</p>
</div>

<div class="card">
<h3>8. أعطال نظام بدء التشغيل والتحكم (Starting & Control System)</h3>

<h4>العطل 36: المحرك لا يبدأ التشغيل</h4>
<p><strong>Engine Fails to Start</strong></p>
<p><strong>الأسباب المحتملة:</strong> عدم تحقق شروط السماح بالتشغيل، مشكلة في هواء البدء، انخفاض ضغط نظام البدء، خلل في التحكم، أو مشكلة في الوقود.</p>
<p><strong>الفحص:</strong></p>
<ol>
<li>راجع شاشة الإنذارات وشروط السماح بالتشغيل (Start Permissives).</li>
<li>تحقق من ضغط هواء البدء وفق الحد المعتمد للمحرك.</li>
<li>راجع وضع صمامات نظام البدء وفق قائمة الفحص.</li>
<li>تحقق من نظام الوقود والتزييت المسبق.</li>
<li>راجع إشارات التحكم والحساسات ذات الصلة.</li>
</ol>

<h4>العطل 37: انخفاض ضغط هواء البدء</h4>
<p><strong>Low Starting Air Pressure</strong></p>
<p><strong>الأسباب:</strong> ضعف الضاغط، تسرب في الخط، استهلاك غير طبيعي، أو مشكلة في صمام عدم الرجوع.</p>
<p><strong>الفحص:</strong> راجع ضغط خزانات الهواء، وتشغيل الضاغط، وسجل الضغط، وافحص التسربات بطريقة آمنة.</p>

<h4>العطل 38: المحرك يبدأ ثم يتوقف</h4>
<p><strong>Engine Starts and Stops</strong></p>
<p><strong>الأسباب المحتملة:</strong> فقدان ضغط الوقود، انخفاض ضغط الزيت، إشارة حماية، أو خلل في نظام التحكم.</p>
<p><strong>الفحص:</strong> سجل ترتيب الإنذارات وتوقيتها، وراجع الضغط والسرعة وإشارات الحماية قبل محاولة إعادة التشغيل.</p>

<h4>العطل 39: عدم استقرار سرعة المحرك</h4>
<p><strong>Unstable Engine Speed</strong></p>
<p><strong>الأسباب:</strong> تذبذب إمداد الوقود، مشكلة في منظم السرعة (Governor)، خلل في المشغل (Actuator)، أو إشارة سرعة غير صحيحة.</p>
<p><strong>الفحص:</strong> قارن السرعة الفعلية والمطلوبة، وراجع إشارات حساس السرعة، وضغط الوقود، وسجل نظام التحكم.</p>

<h4>العطل 40: ظهور إنذار حساس دون وجود تغير فعلي واضح</h4>
<p><strong>Sensor Fault / False Alarm</strong></p>
<p><strong>الأسباب:</strong> تلف الحساس، ضعف التوصيل، قطع أو قصر في الأسلاك، أو خلل في المعايرة.</p>
<p><strong>الفحص:</strong> قارن القراءة مع جهاز قياس مستقل معتمد، وافحص التوصيلات، وراجع سجل الإنذار والمعايرة.</p>
<p><strong>ملاحظة:</strong> لا تفترض أن الإنذار كاذب قبل التأكد من الحالة الفعلية للنظام.</p>
</div>

<div class="card">
<h3>9. جدول سريع لتشخيص الأعطال</h3>
<div style="overflow-x:auto">
<table>
<thead>
<tr>
<th>العَرَض</th>
<th>الأسباب التي يجب فحصها</th>
<th>أول فحص مناسب</th>
</tr>
</thead>
<tbody>
<tr><td>ضغط زيت منخفض</td><td>المستوى، المضخة، الفلتر، التسرب، الحساس</td><td>مقارنة الضغط المحلي بقراءة لوحة التحكم</td></tr>
<tr><td>حرارة HT مرتفعة</td><td>المضخة، المبرد، الصمام الحراري، تدفق المياه</td><td>مقارنة درجات حرارة الدخول والخروج</td></tr>
<tr><td>حرارة أسطوانة واحدة مرتفعة</td><td>الحقن، التبريد، الاحتراق، العادم</td><td>مقارنة بيانات الأسطوانة ببقية الأسطوانات</td></tr>
<tr><td>ضغط هواء الشحن منخفض</td><td>الشاحن، التسرب، المبرد، الفلاتر</td><td>مقارنة الضغط مع الحمل</td></tr>
<tr><td>حرارة العادم مرتفعة</td><td>الحقن، الاحتراق، صمام العادم، الحمل</td><td>مقارنة درجات حرارة جميع الأسطوانات</td></tr>
<tr><td>فرق ضغط الفلتر مرتفع</td><td>انسداد، تلوث، لزوجة مرتفعة</td><td>قراءة الضغط قبل الفلتر وبعده</td></tr>
<tr><td>اهتزاز غير طبيعي</td><td>الاحتراق، المحامل، التثبيت</td><td>مقارنة الاهتزاز بسجل التشغيل</td></tr>
<tr><td>صعوبة بدء التشغيل</td><td>هواء البدء، الوقود، التزييت، التحكم</td><td>مراجعة شروط السماح والإنذارات</td></tr>
<tr><td>ارتفاع حرارة الشاحن</td><td>التوربين، التلوث، الحمل، العادم</td><td>مراجعة الحرارة والضغط والاهتزاز</td></tr>
<tr><td>نقص مياه التبريد</td><td>تسرب، مبرد، خطوط، حساس مستوى</td><td>فحص مستوى الخزان ومناطق التسرب</td></tr>
</tbody>
</table>
</div>
</div>

<div class="card">
<h3>10. كيف تفرّق بين عطل الحساس وعطل المعدة؟</h3>
<p>من الأخطاء الشائعة استبدال الحساس مباشرة عند ظهور إنذار. التشخيص الصحيح يحتاج إلى مقارنة الإشارة مع الحالة الفعلية.</p>
<ol>
<li><strong>اقرأ الإنذار:</strong> حدد اسم الحساس والقيمة المسجلة ووقت ظهور الإنذار.</li>
<li><strong>قارن القراءة:</strong> استخدم مقياساً محلياً أو جهاز اختبار معتمداً إذا كان ذلك آمناً ومسموحاً.</li>
<li><strong>افحص التوصيلات:</strong> ابحث عن ارتخاء أو تآكل أو تلف في الأسلاك.</li>
<li><strong>تحقق من مصدر القياس:</strong> تأكد أن نقطة القياس نفسها ليست مسدودة أو متضررة.</li>
<li><strong>اختبر الحساس:</strong> وفق إجراء المعايرة والاختبار المعتمد.</li>
<li><strong>قيّم المعدة:</strong> إذا كانت القراءة صحيحة، انتقل إلى فحص المضخة أو المبرد أو الصمام أو المعدة المرتبطة بها.</li>
</ol>
<p><strong>مثال:</strong> إذا ظهرت قراءة ضغط زيت منخفضة، وكان المقياس المحلي يؤكد الانخفاض، فالمشكلة قد تكون في النظام نفسه. أما إذا كانت القراءة الإلكترونية مختلفة بوضوح عن المقياس المحلي، فيجب فحص دائرة القياس قبل الحكم على المضخة.</p>
</div>

<div class="card">
<h3>11. الفحص اليومي للمحرك الرئيسي (Daily Inspection)</h3>
<p>يجب تنفيذ الفحص وفق قائمة السفينة وتعليمات المصنع، ومن أهم النقاط التي تتم مراجعتها:</p>
<ul>
<li>مستوى زيت التزييت وحالة الخزان.</li>
<li>ضغط ودرجة حرارة زيت التزييت.</li>
<li>ضغط ودرجة حرارة مياه HT وLT.</li>
<li>مستوى خزان التمدد.</li>
<li>ضغط الوقود ودرجة حرارته.</li>
<li>درجات حرارة العادم لكل أسطوانة.</li>
<li>ضغط هواء الشحن ودرجة حرارته.</li>
<li>حالة الشاحن التوربيني والأصوات والاهتزازات.</li>
<li>حالة خطوط الأنابيب والوصلات والتسربات.</li>
<li>قراءة ساعات التشغيل والحمل والسرعة.</li>
<li>مراجعة الإنذارات الحالية والإنذارات السابقة.</li>
<li>تسجيل أي اختلاف عن القراءات الطبيعية.</li>
</ul>
</div>

<div class="card">
<h3>12. الفحص الأسبوعي والدوري</h3>
<p>تختلف الفترات حسب ساعات التشغيل وطراز المحرك وبرنامج الصيانة، ولكن قد تشمل الأعمال التالية وفق الجدول المعتمد:</p>
<ul>
<li>مراجعة حالة الفلاتر وفرق الضغط.</li>
<li>مراجعة أداء مضخات الزيت والمياه والوقود.</li>
<li>فحص حالة مبردات الزيت والمياه وهواء الشحن.</li>
<li>مراجعة سجلات تحليل الزيت ومياه التبريد.</li>
<li>مراجعة استهلاك زيت الأسطوانات والوقود.</li>
<li>مراجعة اتجاهات درجات حرارة العادم وضغط الاحتراق.</li>
<li>فحص التسربات والاهتزازات والأصوات غير الطبيعية.</li>
<li>مراجعة تقارير الصيانة السابقة والأجزاء التي تم استبدالها.</li>
</ul>
<p>لا تعني هذه القائمة أن جميع الأعمال تنفذ أسبوعياً؛ التوقيت وطريقة الفحص يحددهما دليل المصنع وخطة الصيانة المعتمدة.</p>
</div>

<div class="card">
<h3>13. كيفية كتابة تقرير عطل فني (Engine Defect Report)</h3>
<p>التقرير الجيد يساعد على معرفة تاريخ المشكلة ومنع تكرارها. يجب أن يحتوي على:</p>
<ol>
<li>تاريخ ووقت ظهور العطل.</li>
<li>اسم المحرك ورقمه أو طرازه.</li>
<li>الحمل والسرعة عند ظهور العطل.</li>
<li>اسم الإنذار كما ظهر على الشاشة.</li>
<li>القراءات قبل العطل وأثناءه وبعده.</li>
<li>الأسطوانة أو المعدة المتأثرة إن كانت معروفة.</li>
<li>الفحوصات التي تم تنفيذها.</li>
<li>السبب الذي تم تأكيده أو الأسباب التي ما زالت قيد التحقيق.</li>
<li>الإجراء التصحيحي والقطع المستبدلة.</li>
<li>نتيجة اختبار التشغيل بعد الإصلاح.</li>
</ol>
<p><strong>مثال مختصر:</strong></p>
<p>تم تسجيل ارتفاع في درجة حرارة العادم للأسطوانة رقم 3 أثناء التشغيل. تمت مقارنة القراءة مع بقية الأسطوانات والتحقق من الحساس والتوصيلات. بعد الفحص، تم تحديد السبب وفق نتائج الاختبار، واتُّخذ الإجراء المعتمد، ثم تمت متابعة درجة الحرارة بعد التشغيل.</p>
</div>

<div class="card">
<h3>14. أخطاء شائعة أثناء تشخيص الأعطال</h3>
<ul>
<li>استبدال الحساس قبل التأكد من صحة قراءته.</li>
<li>استبدال المضخة دون فحص خطوط السحب والفلتر.</li>
<li>اعتبار ارتفاع حرارة المحرك مشكلة تبريد فقط دون مراجعة الاحتراق.</li>
<li>تجاهل مقارنة الأسطوانات ببعضها.</li>
<li>إعادة ضبط الإنذار عدة مرات دون البحث عن السبب.</li>
<li>فتح خط ضغط أو غطاء ساخن قبل عزله وتبريده.</li>
<li>عدم تسجيل القراءات قبل وبعد الصيانة.</li>
<li>تشغيل المعدة بعد الإصلاح دون التأكد من عودة الحماية إلى وضعها الصحيح.</li>
<li>الاعتماد على قيمة عامة من محرك آخر بدلاً من دليل المحرك الموجود على السفينة.</li>
</ul>
</div>

<div class="card">
<h3>15. المصطلحات الفنية المهمة</h3>
<ul>
<li>Fault: عطل.</li>
<li>Troubleshooting: تشخيص الأعطال.</li>
<li>Inspection: الفحص.</li>
<li>Symptom: عَرَض العطل.</li>
<li>Root Cause: السبب الجذري.</li>
<li>Corrective Action: الإجراء التصحيحي.</li>
<li>Preventive Maintenance: الصيانة الوقائية.</li>
<li>Alarm: إنذار.</li>
<li>Shutdown: إيقاف المحرك.</li>
<li>Trip: فصل أو إيقاف حماية تلقائي.</li>
<li>Sensor: حساس.</li>
<li>Transmitter: مرسل قياس.</li>
<li>Pressure Gauge: مقياس ضغط.</li>
<li>Differential Pressure: فرق الضغط.</li>
<li>Leakage: تسرب.</li>
<li>Abnormal Noise: صوت غير طبيعي.</li>
<li>Vibration: اهتزاز.</li>
<li>Trend: اتجاه تغير القراءات.</li>
<li>Overheating: ارتفاع درجة الحرارة.</li>
<li>Calibration: معايرة.</li>
</ul>
</div>

<div class="card">
<h3>16. أسئلة المراجعة والاختبار</h3>
<ol>
<li>ما أول خطوة يجب القيام بها عند ظهور إنذار انخفاض ضغط زيت التزييت؟</li>
<li>كيف تفرّق بين انخفاض ضغط الزيت الحقيقي وخلل حساس الضغط؟</li>
<li>ما الأسباب المحتملة لارتفاع حرارة مياه HT؟</li>
<li>لماذا يجب مقارنة درجات حرارة العادم بين الأسطوانات؟</li>
<li>ما الفرق بين انسداد فلتر الوقود وضعف مضخة الوقود من ناحية الفحص؟</li>
<li>ما الأسباب المحتملة لانخفاض ضغط هواء الشحن؟</li>
<li>لماذا لا يجوز البحث عن تسرب الوقود عالي الضغط باليد؟</li>
<li>ما الفحوصات التي تسبق الحكم على الشاحن التوربيني بأنه تالف؟</li>
<li>ما المعلومات التي يجب تسجيلها في تقرير العطل؟</li>
<li>لماذا لا يجوز تكرار إعادة ضبط الإنذار دون معرفة سببه؟</li>
</ol>
</div>

<div class="card">
<h3>17. تمارين عملية على تشخيص الأعطال</h3>

<h4>الحالة الأولى: انخفاض ضغط زيت التزييت</h4>
<p>أثناء تشغيل المحرك ظهر إنذار انخفاض ضغط الزيت، بينما درجة حرارة الزيت طبيعية.</p>
<p><strong>المطلوب:</strong> اكتب خمس نقاط يجب فحصها بالترتيب، وكيف تتأكد من أن المشكلة ليست في حساس الضغط فقط.</p>

<h4>الحالة الثانية: ارتفاع حرارة أسطوانة واحدة</h4>
<p>لاحظت أن درجة حرارة العادم في الأسطوانة رقم 4 أعلى من بقية الأسطوانات.</p>
<p><strong>المطلوب:</strong> ما الأنظمة التي يجب مراجعتها؟ ولماذا لا يمكن اتهام الحاقن مباشرة؟</p>

<h4>الحالة الثالثة: انخفاض ضغط هواء الشحن</h4>
<p>انخفض ضغط هواء الشحن مع وجود ضعف في قدرة المحرك.</p>
<p><strong>المطلوب:</strong> اذكر نقاط الفحص التي تشمل الشاحن التوربيني ومبرد الهواء وخطوط الهواء.</p>

<h4>الحالة الرابعة: ارتفاع حرارة مياه التبريد</h4>
<p>ارتفعت حرارة HT، بينما ضغط مياه التبريد يبدو طبيعياً.</p>
<p><strong>المطلوب:</strong> ما الفحوصات التي تساعدك على تحديد ما إذا كان السبب من المبرد أو الصمام الحراري أو تدفق المياه؟</p>

<h4>الحالة الخامسة: المحرك لا يبدأ</h4>
<p>تم إعطاء أمر التشغيل، لكن المحرك لم يبدأ وظهر إنذار متعلق بنظام البدء.</p>
<p><strong>المطلوب:</strong> كيف تبدأ التشخيص من شاشة الإنذارات حتى فحص نظام هواء البدء وشروط السماح بالتشغيل؟</p>
</div>

<div class="card">
<h3>18. الخلاصة الفنية</h3>
<p>تشخيص الأعطال ليس تخميناً ولا يعتمد على تغيير القطع عشوائياً. الأسلوب الصحيح هو ملاحظة العَرَض، وتسجيل القراءات، ومقارنة القيم، وفحص الأنظمة المرتبطة، ثم تأكيد السبب قبل تنفيذ الإصلاح.</p>
<p>يجب دائماً الرجوع إلى دليل المصنع (Manufacturer's Manual)، ومخططات الأنابيب والأجهزة (P&amp;ID)، ومخططات التحكم الكهربائية، وإجراءات السلامة الخاصة بالسفينة. تختلف حدود الإنذار والإيقاف وطريقة الفحص من محرك إلى آخر.</p>
</div>

<div class="card">
<h3>19. المراجع الفنية</h3>
<ul>
<li>دليل تشغيل وصيانة المحرك الرئيسي (Engine Operation & Maintenance Manual).</li>
<li>دليل نظام الوقود والحقن الخاص بالمحرك.</li>
<li>دليل نظام التزييت والتبريد.</li>
<li>دليل الشاحن التوربيني (Turbocharger Manual).</li>
<li>مخططات الأنابيب والأجهزة (P&amp;ID).</li>
<li>سجل تشغيل المحرك وسجل الإنذارات والصيانة (Engine Logbook & Alarm History).</li>
</ul>
<p>يجب اعتماد تعليمات المصنع الخاصة بطراز المحرك قبل تنفيذ أي فحص أو تعديل أو صيانة.</p>
</div>

</div>
`,


};

/* ===== توسعة قسم الحقن الإلكتروني للمحركات البحرية ثنائية الأشواط ===== */

const injectionDepartment = departments.find(d => d.id === "injection");

if (injectionDepartment) {
  injectionDepartment.description =
    "موسوعة شاملة لأنظمة الحقن الإلكتروني والتحكم في محركات الدفع البحرية ثنائية الأشواط، وتشمل MAN B&W وWinGD وWärtsilä.";

  injectionDepartment.lessons = [
    ["e1", "مقدمة عن الحقن الإلكتروني للمحركات ثنائية الأشواط"],
    ["e2", "تصنيف أنظمة المحركات الإلكترونية البحرية"],
    ["e3", "المقارنة بين MC وME وME-C"],
    ["e4", "بنية نظام التحكم الإلكتروني ECS"],
    ["e5", "نظام MAN B&W ME وME-C"],
    ["e6", "نظام HPS ووحدة HCU"],
    ["e7", "صمامات FIVA وELFI وELVA"],
    ["e8", "أنظمة WinGD الإلكترونية"],
    ["e9", "نظام Wärtsilä وSulzer RT-flex"],
    ["e10", "نظام Common Rail البحري"],
    ["e11", "ضغوط الوقود وزيت التحكم الهيدروليكي"],
    ["e12", "توقيت الحقن وكمية الوقود"],
    ["e13", "شاشات التشغيل والمراقبة MOP"],
    ["e14", "الحساسات والمشغلات الإلكترونية"],
    ["e15", "الضبط والصيانة والاختبارات"],
    ["e16", "الأعطال العملية والتشخيص"]
  ];
}

Object.assign(lessonData, {

e1: `
<div class="lesson-content" dir="rtl">
<h3>الدرس الأول: مقدمة عن الحقن الإلكتروني للمحركات البحرية ثنائية الأشواط</h3>

<h4>1. تعريف نظام الحقن الإلكتروني</h4>
<p>
الحقن الإلكتروني (Electronic Fuel Injection) هو نظام يتحكم إلكترونياً في توقيت حقن الوقود وكمية الوقود ومدة الحقن، وفق ظروف تشغيل المحرك والأحمال وسرعة الدوران.
</p>

<h4>2. لماذا تم تطوير هذه الأنظمة؟</h4>
<ul>
<li>تحسين التحكم في عملية الاحتراق.</li>
<li>تحسين استهلاك الوقود.</li>
<li>تحسين أداء المحرك عند الأحمال المختلفة.</li>
<li>تحسين التحكم في توقيت الحقن.</li>
<li>مراقبة حالة المحرك وتشخيص الأعطال إلكترونياً.</li>
</ul>

<h4>3. الأنظمة الرئيسية</h4>
<ul>
<li>MAN B&W ME وME-C.</li>
<li>WinGD Electronic Control Engines.</li>
<li>Wärtsilä / Sulzer RT-flex.</li>
</ul>

<h4>4. المكونات الأساسية</h4>
<ul>
<li>وحدة التحكم الإلكترونية (Electronic Control System).</li>
<li>الحساسات (Sensors).</li>
<li>المشغلات (Actuators).</li>
<li>منظومة الوقود (Fuel System).</li>
<li>منظومة الزيت الهيدروليكي أو زيت التحكم حسب تصميم المحرك.</li>
</ul>

<div class="inj-note">
<strong>تنبيه:</strong>
تختلف بنية النظام ومكوناته وتسمياته حسب الشركة المصنعة وطراز المحرك وجيل نظام التحكم.
</div>
</div>
`,

e2: `
<div class="lesson-content" dir="rtl">
<h3>الدرس الثاني: تصنيف أنظمة المحركات الإلكترونية البحرية</h3>

<h4>1. MAN B&W</h4>
<ul>
<li>ME.</li>
<li>ME-C.</li>
<li>الأجيال والتكوينات الإلكترونية الأحدث حسب تصميم المحرك.</li>
</ul>

<h4>2. WinGD</h4>
<ul>
<li>RT-flex.</li>
<li>X-series Electronic Engines.</li>
<li>أنظمة التحكم WECS حسب الإصدار.</li>
</ul>

<h4>3. Wärtsilä / Sulzer</h4>
<ul>
<li>RT-flex Common Rail.</li>
<li>التحكم الإلكتروني في حقن الوقود وصمام العادم وفق تكوين المحرك.</li>
</ul>

<h4>4. الفروق الأساسية</h4>
<p>
تختلف الشركات في تصميم منظومة الوقود، وطريقة تشغيل صمام العادم، وبنية التحكم، وتسميات وحدات التحكم والحساسات والمشغلات.
</p>

<p>
لا يجوز نقل قيم الضبط أو إجراءات الصيانة من شركة إلى أخرى دون الرجوع إلى دليل المحرك المعني.
</p>
</div>
`,

e3: `
<div class="lesson-content" dir="rtl">
<h3>الدرس الثالث: المقارنة بين MC وME وME-C</h3>

<h4>1. محركات MC الميكانيكية</h4>
<p>
تعتمد على عمود الكامات (Camshaft) وآليات ميكانيكية للتحكم في توقيت وكمية الحقن وتشغيل صمام العادم وفق تصميم المحرك.
</p>

<h4>2. محركات ME الإلكترونية</h4>
<p>
تستخدم نظام تحكم إلكتروني لإدارة وظائف الحقن وتشغيل صمام العادم بواسطة منظومة تحكم ومشغلات مناسبة.
</p>

<h4>3. الفرق في التحكم</h4>
<ul>
<li>MC: تحكم ميكانيكي يعتمد على الكامات والآليات المرتبطة بها.</li>
<li>ME: تحكم إلكتروني في وظائف المحرك وفق تصميم النظام.</li>
<li>ME-C: تسمية لعائلة وتكوينات من محركات MAN الإلكترونية.</li>
</ul>

<h4>4. فوائد التحكم الإلكتروني</h4>
<ul>
<li>مرونة أكبر في توقيت الحقن.</li>
<li>إمكانية تعديل منحنى الحقن وفق استراتيجية المصنع.</li>
<li>مراقبة إلكترونية للوظائف.</li>
<li>تسجيل الإنذارات والأحداث.</li>
</ul>
</div>
`,

e4: `
<div class="lesson-content" dir="rtl">
<h3>الدرس الرابع: بنية نظام التحكم الإلكتروني ECS</h3>

<h4>1. نظام التحكم الإلكتروني (Electronic Control System)</h4>
<p>
هو النظام المسؤول عن استقبال بيانات المحرك والحساسات، ومعالجتها، وإصدار أوامر التحكم إلى المشغلات.
</p>

<h4>2. المكونات</h4>
<ul>
<li>وحدات التحكم الإلكترونية (Control Units).</li>
<li>وحدات التحكم بالأسطوانات (Cylinder Control Units).</li>
<li>الحساسات (Sensors).</li>
<li>المشغلات (Actuators).</li>
<li>واجهة التشغيل والمراقبة (Operator Interface).</li>
<li>شبكة الاتصال وتبادل البيانات.</li>
</ul>

<h4>3. دورة عمل النظام</h4>
<ol>
<li>استقبال إشارات الحساسات.</li>
<li>قراءة سرعة المحرك والحمل وظروف التشغيل.</li>
<li>معالجة البيانات داخل وحدات التحكم.</li>
<li>حساب أوامر الحقن والتحكم وفق برنامج المصنع.</li>
<li>إرسال الأوامر إلى المشغلات.</li>
<li>مراقبة الاستجابة وتسجيل الإنذارات.</li>
</ol>

<p>
تختلف أسماء وحدات التحكم وتوزيع وظائفها بين MAN وWinGD وWärtsilä.
</p>
</div>
`,

e5: `
<div class="lesson-content" dir="rtl">
<h3>الدرس الخامس: نظام MAN B&W ME وME-C</h3>

<h4>1. فكرة النظام</h4>
<p>
تستخدم محركات MAN B&W ME نظام تحكم إلكتروني لإدارة حقن الوقود وتشغيل صمامات العادم وفق تصميم المحرك.
</p>

<h4>2. المكونات الرئيسية</h4>
<ul>
<li>Electronic Control System (ECS).</li>
<li>Engine Control Units.</li>
<li>Cylinder Control Units.</li>
<li>Hydraulic Power Supply (HPS) في التكوينات التي تستخدمه.</li>
<li>Hydraulic Cylinder Units (HCU).</li>
<li>Fuel Injection Equipment.</li>
<li>Exhaust Valve Actuation System.</li>
</ul>

<h4>3. وظائف النظام</h4>
<ul>
<li>التحكم في توقيت حقن الوقود.</li>
<li>التحكم في كمية الوقود.</li>
<li>التحكم في تشغيل صمام العادم.</li>
<li>مراقبة ضغط الأنظمة ودرجة حرارتها.</li>
<li>تسجيل الإنذارات والأحداث.</li>
</ul>

<p>
يجب تحديد إصدار المحرك ورقم البناء قبل دراسة تفاصيل مكوناته أو إجراء أي ضبط.
</p>
</div>
`,

e6: `
<div class="lesson-content" dir="rtl">
<h3>الدرس السادس: نظام HPS ووحدة HCU</h3>

<h4>1. نظام HPS</h4>
<p>
Hydraulic Power Supply هو نظام توفير القدرة الهيدروليكية اللازمة لتشغيل بعض وظائف التحكم في محركات MAN الإلكترونية.
</p>

<h4>2. المكونات المحتملة حسب التصميم</h4>
<ul>
<li>مضخات الزيت الهيدروليكي.</li>
<li>مرشحات الزيت.</li>
<li>مبرد الزيت.</li>
<li>صمامات تنظيم الضغط.</li>
<li>مراكم الضغط (Accumulators) إذا كانت موجودة في التكوين.</li>
<li>خطوط التغذية والرجوع.</li>
</ul>

<h4>3. وحدة HCU</h4>
<p>
Hydraulic Cylinder Unit هي وحدة مرتبطة بالأسطوانة وتضم تجهيزات التحكم الهيدروليكي في وظائف الحقن وصمام العادم وفق إصدار المحرك.
</p>

<h4>4. الفحص</h4>
<ol>
<li>مراجعة ضغط الزيت الفعلي والمطلوب.</li>
<li>مراجعة درجة حرارة الزيت.</li>
<li>مراجعة حالة المرشحات.</li>
<li>فحص التسربات الخارجية.</li>
<li>مراجعة الإنذارات وسجل الأحداث.</li>
</ol>

<div class="inj-note">
<strong>تحذير:</strong>
قد يحتوي النظام على زيت عالي الضغط. يجب عزل مصادر الطاقة وتفريغ الضغط وفق تعليمات المصنع قبل أي عمل.
</div>
</div>
`,

e7: `
<div class="lesson-content" dir="rtl">
<h3>الدرس السابع: صمامات FIVA وELFI وELVA</h3>

<h4>1. FIVA</h4>
<p>
Fuel Injection Valve Activation هو اسم صمام تحكم مستخدم في بعض تكوينات محركات MAN B&W ME، ويشارك في التحكم الهيدروليكي بوظائف الحقن وفق تصميم النظام.
</p>

<h4>2. ELFI</h4>
<p>
Electronic Fuel Injection هو مصطلح يرتبط بمنظومة التحكم الإلكتروني في حقن الوقود في بعض تكوينات المحركات.
</p>

<h4>3. ELVA</h4>
<p>
Electronic Valve Actuation يرتبط بالتحكم الإلكتروني في تشغيل صمام العادم وفق التكوين المستخدم.
</p>

<h4>4. نقاط مهمة</h4>
<ul>
<li>لا تستخدم هذه التسميات باعتبارها أجزاء متطابقة.</li>
<li>قد تختلف المكونات بين أجيال المحركات.</li>
<li>يجب مراجعة مخطط المصنع لمعرفة وظيفة كل صمام ومسارات الزيت.</li>
</ul>
</div>
`,

e8: `
<div class="lesson-content" dir="rtl">
<h3>الدرس الثامن: أنظمة WinGD الإلكترونية</h3>

<h4>1. مقدمة</h4>
<p>
تنتج WinGD محركات دفع بحرية ثنائية الأشواط تستخدم أنظمة تحكم إلكترونية تختلف تفاصيلها باختلاف عائلة المحرك والجيل.
</p>

<h4>2. أنظمة RT-flex</h4>
<p>
تستخدم بنية Common Rail في منظومة حقن الوقود، مع تحكم إلكتروني في عملية الحقن ووظائف المحرك وفق تصميم النظام.
</p>

<h4>3. أنظمة WECS</h4>
<p>
WECS هو نظام التحكم الإلكتروني بالمحرك، وتختلف إصداراته ووظائف وحداته بحسب المحرك.
</p>

<h4>4. عناصر المراقبة</h4>
<ul>
<li>سرعة المحرك.</li>
<li>موضع عمود المرفق.</li>
<li>ضغط الوقود.</li>
<li>ضغط زيت التحكم.</li>
<li>درجات الحرارة.</li>
<li>حالة وحدات التحكم والمشغلات.</li>
</ul>

<p>
لا تفترض أن جميع محركات WinGD تستخدم نفس إصدار WECS أو نفس ترتيب المكونات.
</p>
</div>
`,

e9: `
<div class="lesson-content" dir="rtl">
<h3>الدرس التاسع: Wärtsilä وSulzer RT-flex</h3>

<h4>1. نبذة عن RT-flex</h4>
<p>
RT-flex هي عائلة من محركات الديزل البحرية ثنائية الأشواط ذات التحكم الإلكتروني، ارتبطت بتطوير منظومة Common Rail.
</p>

<h4>2. منظومة الوقود</h4>
<ul>
<li>Fuel Rail.</li>
<li>وحدات ضخ الوقود.</li>
<li>صمامات التحكم بالحقن.</li>
<li>حاقنات الوقود.</li>
</ul>

<h4>3. منظومة التحكم</h4>
<p>
تدير وحدات التحكم توقيت الحقن وكمية الوقود ووظائف صمام العادم وفق بنية المحرك وإصداره.
</p>

<h4>4. ملاحظة تقنية</h4>
<p>
يجب التمييز بين تاريخ محركات Sulzer RT-flex والجهات المصنعة أو المالكة للتقنية في الأجيال المختلفة.
</p>
</div>
`,

e10: `
<div class="lesson-content" dir="rtl">
<h3>الدرس العاشر: نظام Common Rail البحري</h3>

<h4>1. التعريف</h4>
<p>
Common Rail هو نظام يتم فيه توفير الوقود المضغوط إلى مجمع أو خط مشترك، ثم يجري التحكم إلكترونياً في عملية إيصاله إلى الحاقنات.
</p>

<h4>2. المكونات</h4>
<ul>
<li>مضخات الوقود.</li>
<li>خط الوقود المشترك (Fuel Rail).</li>
<li>مراكم الضغط حسب التصميم.</li>
<li>صمامات التحكم.</li>
<li>الحاقنات (Injectors).</li>
<li>حساسات الضغط والحرارة.</li>
</ul>

<h4>3. طريقة العمل</h4>
<ol>
<li>تقوم المضخات بتوفير الوقود بالضغط المطلوب.</li>
<li>يتم الحفاظ على الضغط ضمن الحدود المحددة من المصنع.</li>
<li>تحدد وحدة التحكم توقيت وكمية الحقن.</li>
<li>تستقبل صمامات التحكم أوامر التشغيل.</li>
<li>يتم حقن الوقود داخل الأسطوانة.</li>
</ol>

<h4>4. الفرق عن نظام الحقن الميكانيكي</h4>
<p>
في النظام الميكانيكي ترتبط عملية الحقن بآليات ميكانيكية، بينما يوفر Common Rail مرونة أكبر في التحكم الإلكتروني.
</p>
</div>
`,

e11: `
<div class="lesson-content" dir="rtl">
<h3>الدرس الحادي عشر: ضغوط الوقود وزيت التحكم الهيدروليكي</h3>

<h4>1. ضغط الوقود (Fuel Pressure)</h4>
<p>
هو ضغط الوقود المستخدم في عملية الحقن، وتختلف قيمته وطريقة توليده حسب نظام المحرك.
</p>

<h4>2. ضغط زيت التحكم (Servo / Control Oil Pressure)</h4>
<p>
هو ضغط زيت يستخدم لتشغيل المشغلات أو الصمامات الهيدروليكية في الأنظمة التي تعتمد على التحكم الهيدروليكي.
</p>

<h4>3. الفرق بين الضغطين</h4>
<ul>
<li>ضغط الوقود مرتبط بتغذية الحاقن وعملية الحقن.</li>
<li>ضغط زيت التحكم مرتبط بتشغيل آليات التحكم الهيدروليكية.</li>
<li>لا يجوز اعتبار الضغطين قيمة واحدة أو استبدال أحدهما بالآخر.</li>
</ul>

<h4>4. قراءة الضغوط</h4>
<ol>
<li>مقارنة القيمة الفعلية بالقيمة المطلوبة.</li>
<li>مراجعة اتجاه تغير الضغط.</li>
<li>مراجعة الإنذارات المرتبطة بالضغط.</li>
<li>فحص المضخات والمرشحات والمنظمات وفق دليل المصنع.</li>
</ol>

<div class="inj-note">
لا توجد قيمة ضغط عامة تصلح لكل المحركات. تعتمد القيم على الطراز ورقم البناء وإصدار النظام.
</div>
</div>
`,

e12: `
<div class="lesson-content" dir="rtl">
<h3>الدرس الثاني عشر: توقيت الحقن وكمية الوقود</h3>

<h4>1. توقيت الحقن (Injection Timing)</h4>
<p>
هو الموضع الزاوي الذي تبدأ عنده عملية حقن الوقود بالنسبة إلى موضع المكبس وعمود المرفق.
</p>

<h4>2. كمية الوقود (Fuel Quantity)</h4>
<p>
هي كمية الوقود التي يتم حقنها في الأسطوانة خلال دورة التشغيل.
</p>

<h4>3. العوامل المؤثرة</h4>
<ul>
<li>سرعة المحرك.</li>
<li>الحمل.</li>
<li>ظروف الاحتراق.</li>
<li>درجة حرارة المحرك.</li>
<li>استراتيجية التحكم المبرمجة من المصنع.</li>
</ul>

<h4>4. منحنى الحقن (Injection Profile)</h4>
<p>
يمثل تغير معدل أو كمية الوقود المحقون خلال فترة الحقن، وقد تختلف الاستراتيجيات بين المحركات.
</p>

<h4>5. المراقبة</h4>
<p>
تتم مراجعة بيانات الحقن من واجهة النظام وأدوات التشخيص المعتمدة، دون تغيير القيم خارج إجراءات المصنع.
</p>
</div>
`,

e13: `
<div class="lesson-content" dir="rtl">
<h3>الدرس الثالث عشر: شاشات التشغيل والمراقبة MOP</h3>

<h4>1. شاشة MOP</h4>
<p>
Main Operating Panel هي واجهة تشغيل ومراقبة مستخدمة في أنظمة MAN الإلكترونية، وتختلف التفاصيل حسب الإصدار.
</p>

<h4>2. الصفحات الشائعة</h4>
<ul>
<li>Engine Overview.</li>
<li>Engine Status.</li>
<li>Fuel Injection.</li>
<li>Hydraulic System.</li>
<li>Cylinder Monitoring.</li>
<li>Alarm and Event History.</li>
</ul>

<h4>3. قراءة الشاشة</h4>
<ol>
<li>تحديد اسم النظام المعروض.</li>
<li>قراءة القيمة الفعلية.</li>
<li>مقارنتها بالقيمة المطلوبة إن كانت متاحة.</li>
<li>مراجعة حالة الإنذار.</li>
<li>الرجوع إلى سجل الأحداث لمعرفة التسلسل الزمني.</li>
</ol>

<div class="inj-note">
<strong>ملاحظة:</strong>
شاشات MAN MOP ليست هي نفسها واجهات WinGD أو Wärtsilä. يجب دراسة كل واجهة وفق النظام الفعلي.
</div>
</div>
`,

e14: `
<div class="lesson-content" dir="rtl">
<h3>الدرس الرابع عشر: الحساسات والمشغلات الإلكترونية</h3>

<h4>1. الحساسات (Sensors)</h4>
<ul>
<li>حساس سرعة المحرك (Speed Sensor).</li>
<li>حساس موضع عمود المرفق (Crank Angle Sensor).</li>
<li>حساس ضغط الوقود.</li>
<li>حساس ضغط الزيت.</li>
<li>حساسات درجات الحرارة.</li>
</ul>

<h4>2. المشغلات (Actuators)</h4>
<ul>
<li>صمامات التحكم الكهربائية والهيدروليكية.</li>
<li>مشغلات حقن الوقود.</li>
<li>مشغلات صمام العادم.</li>
</ul>

<h4>3. الفحص الأولي</h4>
<ol>
<li>مراجعة الإنذارات.</li>
<li>فحص التوصيلات والكابلات.</li>
<li>مراجعة التغذية الكهربائية.</li>
<li>مقارنة قراءة الحساس مع القياسات المرجعية المعتمدة.</li>
<li>فحص الاستجابة باستخدام أدوات المصنع.</li>
</ol>

<p>
لا تستبدل الحساس أو المشغل قبل التحقق من مصدر العطل وفق إجراءات التشخيص.
</p>
</div>
`,

e15: `
<div class="lesson-content" dir="rtl">
<h3>الدرس الخامس عشر: الضبط والصيانة والاختبارات</h3>

<h4>1. الضبط الإلكتروني (Adjustment)</h4>
<p>
يشمل إعدادات التحكم المعتمدة من المصنع، مثل حدود التشغيل واستراتيجيات التحكم ومعلمات الحقن المسموح بها.
</p>

<h4>2. قبل أي تعديل</h4>
<ul>
<li>تحديد طراز المحرك ورقم البناء.</li>
<li>تحديد إصدار برنامج التحكم.</li>
<li>الحصول على صلاحيات العمل المعتمدة.</li>
<li>مراجعة تعليمات المصنع.</li>
<li>تسجيل القيم الأصلية قبل أي إجراء مصرح به.</li>
</ul>

<h4>3. الصيانة</h4>
<ul>
<li>فحص المرشحات.</li>
<li>مراجعة التسربات.</li>
<li>فحص التوصيلات.</li>
<li>مراجعة ضغط الوقود والزيت.</li>
<li>مراجعة سجل الإنذارات.</li>
</ul>

<h4>4. الاختبارات</h4>
<p>
تجرى اختبارات النظام وفق برنامج الصيانة وأدوات المصنع، مع مراعاة شروط السلامة والعزل.
</p>

<div class="inj-note">
<strong>تحذير:</strong>
لا تغير معلمات الحقن أو تتجاوز interlocks أو تفصل خطوط الضغط العالي أثناء التشغيل. يجب عزل الطاقة وتفريغ الضغط وفق تعليمات المصنع.
</div>
</div>
`,

e16: `
<div class="lesson-content" dir="rtl">
<h3>الدرس السادس عشر: الأعطال العملية والتشخيص</h3>

<h4>1. انخفاض ضغط الوقود</h4>
<ul>
<li>مراجعة حالة المضخات.</li>
<li>فحص المرشحات.</li>
<li>مراجعة صمامات تنظيم الضغط.</li>
<li>فحص التسربات وفق إجراءات السلامة.</li>
</ul>

<h4>2. انخفاض ضغط زيت التحكم</h4>
<ul>
<li>مراجعة مستوى الزيت.</li>
<li>فحص المضخات.</li>
<li>مراجعة المرشحات.</li>
<li>فحص نظام التبريد والتسربات.</li>
</ul>

<h4>3. خلل في توقيت الحقن</h4>
<ul>
<li>مراجعة إشارات حساس موضع عمود المرفق.</li>
<li>مراجعة بيانات وحدة التحكم.</li>
<li>مراجعة الإنذارات وسجل الأحداث.</li>
</ul>

<h4>4. خلل في الحاقن</h4>
<ul>
<li>مراجعة بيانات الأسطوانة.</li>
<li>مقارنة سلوك الأسطوانات.</li>
<li>اتباع إجراءات اختبار الحاقن المعتمدة.</li>
</ul>

<h4>5. قاعدة التشخيص</h4>
<p>
ابدأ بالإنذار، ثم حدد النظام المتأثر، ثم راجع البيانات الفعلية، وبعدها افحص السبب المحتمل وفق دليل المصنع.
</p>

<div class="inj-note">
<strong>ملاحظة:</strong>
أما بالنسبة لمحركات الديزل رباعية الأشواط (Diesel Generator Engines)،
فسيتم شرح أنظمة الحقن الإلكتروني والتحكم الخاصة بها بشكل مستقل
ضمن قسم مولدات الديزل (Diesel Generators) في الموقع.
</div>

</div>
`

});

/* ===== نهاية توسعة قسم الحقن الإلكتروني ===== */


/* المتغيرات */

let currentDepartment="main";


/* التنقل بين صفحات الموقع */

function showPage(id){

 document.querySelectorAll(".page").forEach(page=>{
  page.classList.remove("active");
 });

 const page=document.getElementById(id);

 if(page){
  page.classList.add("active");
 }

 window.scrollTo(0,0);

}


/* إنشاء بطاقات الأقسام */

function makeCards(target){

 const container=document.getElementById(target);

 container.innerHTML="";

 departments.forEach(d=>{

  const card=document.createElement("div");

  card.className="card";

  card.innerHTML=`
   <h3>${d.title}</h3>
   <p>${d.english}</p>
  `;

  card.onclick=()=>{
   openDepartment(d.id);
  };

  container.appendChild(card);

 });

}


/* فتح القسم */

function openDepartment(id){

 const d=departments.find(item=>item.id===id);

 if(!d)return;

 currentDepartment=id;

 document.getElementById("departmentTitle").textContent=
  d.title+" | "+d.english;

 document.getElementById("departmentDescription").textContent=
  d.description;

 const list=document.getElementById("lessonList");

 list.innerHTML="";

 d.lessons.forEach(lesson=>{

  const button=document.createElement("button");

  button.className="lesson-item";

  button.textContent=lesson[1];

  button.onclick=()=>{
   openLesson(lesson[0],lesson[1]);
  };

  list.appendChild(button);

 });

 showPage("departmentPage");

}


/* فتح الدرس */

function openLesson(id,title){

 document.getElementById("lessonTitle").textContent=title;

 document.getElementById("lessonContent").innerHTML=
  lessonData[id] || `
   <h3>${title}</h3>
   <p>سيُضاف الشرح التفصيلي لهذا الدرس لاحقاً.</p>
   <div class="note">
    سيتم إعداد المحتوى الفني باللغة العربية مع توضيح
    المصطلحات الإنجليزية والأمثلة العملية.
   </div>
  `;

 showPage("lessonPage");

}


/* العودة إلى قائمة الدروس */

function backToDepartment(){

 openDepartment(currentDepartment);

}


/* وظيفة أزرار فتح الملفات */

function showComingSoon(){

 alert("ستظهر البيانات قريباً");

}


/* تشغيل بطاقات الأقسام عند فتح الموقع */

makeCards("homeCards");
makeCards("departmentCards");

</script>

</body>
</html>
