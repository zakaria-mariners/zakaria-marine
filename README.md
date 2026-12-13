<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ZAKARIA SHIKH HOSIN | Marine Engineering</title>

<style>
*{box-sizing:border-box}
body{
 margin:0;
 background:#071522;
 color:#eef5fa;
 font-family:Arial,Tahoma,sans-serif;
 line-height:1.9;
}
header{
 text-align:center;
 padding:25px 12px;
 background:#0c2438;
 border-bottom:2px solid #d5a94e;
}
header h1{
 margin:0;
 color:#e4b85c;
 font-size:25px;
 direction:ltr;
}
header p{margin:4px 0;color:#b9c9d6;letter-spacing:3px}
nav{
 display:flex;
 justify-content:center;
 flex-wrap:wrap;
 gap:18px;
 padding:12px;
 background:#102d43;
}
nav a{
 color:white;
 text-decoration:none;
 font-size:14px;
}
.hero{
 min-height:270px;
 background:
 linear-gradient(#07152255,#071522bb),
 url("https://raw.githubusercontent.com/zakaria-mariners/zakaria-marine/402930a69375ede198ad086d241a2a342e64278b/file_00000000227482109903086c1fd7ffab.png")
 center/cover no-repeat;
 display:flex;
 align-items:end;
 justify-content:center;
 text-align:center;
 padding:25px;
}
.hero h2{color:#f0c66c;font-size:25px}
.container{max-width:1000px;margin:auto;padding:20px}
.section-title{
 color:#e6bb65;
 text-align:center;
 margin:20px 0;
}
.cards{
 display:grid;
 grid-template-columns:repeat(auto-fit,minmax(220px,1fr));
 gap:15px;
}
.card{
 background:#102b40;
 border:1px solid #29465b;
 border-radius:12px;
 padding:20px;
 text-align:center;
 cursor:pointer;
 transition:.2s;
}
.card:hover{border-color:#e4b85c;transform:translateY(-3px)}
.card h3{color:#e9bd67;margin:5px}
.card p{color:#c3d0db;font-size:14px}
button{
 background:#d5a94e;
 color:#071522;
 border:0;
 border-radius:7px;
 padding:10px 18px;
 font-weight:bold;
 cursor:pointer;
 margin:5px;
}
.page{display:none}
.page.active{display:block}
.lesson{
 display:block;
 width:100%;
 text-align:right;
 background:#102b40;
 color:white;
 border:1px solid #29465b;
 border-radius:8px;
 padding:13px;
 margin:10px 0;
 cursor:pointer;
}
.lesson:hover{border-color:#e4b85c}
.content-box{
 background:#102b40;
 padding:20px;
 border-radius:12px;
 border:1px solid #29465b;
 margin-top:15px;
}
.content-box h3{color:#e9bd67}
.content-box p{color:#e1e9ef}
.back{margin:15px 0}
a{color:#e9bd67}
footer{
 text-align:center;
 padding:25px;
 background:#0c2438;
 color:#b9c9d6;
 margin-top:40px;
}
</style>
</head>

<body>

<header>
<h1>ZAKARIA SHIKH HOSIN</h1>
<p>MARINE ENGINEERING</p>
</header>

<nav>
<a href="#" onclick="home();return false">الرئيسية</a>
<a href="#departments" onclick="home();return false">الأقسام</a>
<a href="#library" onclick="showPage('library');return false">المكتبة التقنية</a>
<a href="#about" onclick="showPage('about');return false">من نحن</a>
</nav>

<div class="hero" id="hero">
<div>
<h2>MARINE ENGINEERING KNOWLEDGE</h2>
<p>المعرفة البحرية والصيانة والتشغيل</p>
</div>
</div>

<main class="container">

<section id="homePage" class="page active">
<h2 class="section-title">أقسام الهندسة البحرية</h2>

<div class="cards">

<div class="card" onclick="openDepartment('main')">
<h3>Main Engine</h3>
<p>المحرك الرئيسي</p>
</div>

<div class="card" onclick="openDepartment('generator')">
<h3>Diesel Generators</h3>
<p>مولدات الديزل البحرية</p>
</div>

<div class="card" onclick="openDepartment('injection')">
<h3>Electronic Injection</h3>
<p>الحقن الإلكتروني</p>
</div>

<div class="card" onclick="openDepartment('maintenance')">
<h3>Marine Maintenance</h3>
<p>الصيانة البحرية</p>
</div>

<div class="card" onclick="openDepartment('auxiliary')">
<h3>Auxiliary Systems</h3>
<p>الأنظمة المساعدة</p>
</div>

<div class="card" onclick="openDepartment('refrigeration')">
<h3>Refrigeration</h3>
<p>التبريد والتكييف</p>
</div>

</div>

<h2 class="section-title" id="library">المكتبة التقنية</h2>
<div class="content-box">
<h3>Marine Engineering Books</h3>
<p>الكتب والمراجع التعليمية للهندسة البحرية.</p>
<a href="ZAKARIA_Marine_Main_Engine_Fundamentals_Chapter1.pdf" target="_blank">
فتح كتاب أساسيات المحرك البحري - الفصل الأول
</a>
</div>
</section>

<section id="departmentPage" class="page">
<button class="back" onclick="home()">العودة إلى الرئيسية</button>
<h2 class="section-title" id="departmentTitle"></h2>
<p id="departmentDescription"></p>
<h3 class="section-title">قائمة الدروس التعليمية</h3>
<div id="lessonList"></div>
</section>

<section id="lessonPage" class="page">
<button class="back" onclick="backToDepartment()">العودة إلى الدروس</button>
<div class="content-box">
<h2 class="section-title" id="lessonTitle"></h2>
<div id="lessonContent"></div>
</div>
</section>

<section id="aboutPage" class="page">
<button class="back" onclick="home()">العودة</button>
<h2 class="section-title">ABOUT</h2>
<div class="content-box">
<h3>ZAKARIA SHIKH HOSIN</h3>
<p>منصة تعليمية متخصصة في الهندسة البحرية، تهدف إلى تقديم المعرفة الفنية حول المحركات البحرية والمولدات وأنظمة التشغيل والصيانة.</p>
</div>
</section>

<section id="libraryPage" class="page">
<button class="back" onclick="home()">العودة</button>
<h2 class="section-title">TECHNICAL LIBRARY</h2>
<div class="content-box">
<p>مكتبة الكتب والملفات البحرية.</p>
<a href="ZAKARIA_Marine_Main_Engine_Fundamentals_Chapter1.pdf" target="_blank">
كتاب أساسيات المحرك البحري - الفصل الأول
</a>
</div>
</section>

</main>

<footer>
ZAKARIA SHIKH HOSIN<br>
MARINE ENGINEERING<br>
© 2026 All Rights Reserved
</footer>

<script>
const departments={
main:{
title:"MAIN ENGINE - المحرك الرئيسي",
description:"دراسة المحركات الرئيسية المستخدمة في السفن التجارية.",
lessons:[
["intro","Introduction to Main Engine","مقدمة عن المحرك الرئيسي"],
["parts","Engine Components","الأجزاء الرئيسية للمحرك"],
["cycle","Two Stroke Cycle","دورة العمل ثنائية الأشواط"],
["fuel","Fuel Oil System","نظام الوقود"],
["lub","Lubrication System","نظام التزييت"],
["cool","Cooling Water System","نظام مياه التبريد"],
["air","Air and Exhaust System","نظام الهواء والعادم"],
["faults","Troubleshooting","كشف الأعطال"]
]},
generator:{
title:"DIESEL GENERATORS - مولدات الديزل",
description:"شرح مولدات الديزل البحرية وأنظمة تشغيلها وصيانتها.",
lessons:[
["gintro","Generator Engine Introduction","مقدمة عن محرك المولد"],
["gcool","Cooling System","نظام التبريد"],
["goil","Lubrication System","نظام التزييت"],
["gfuel","Fuel System","نظام الوقود"],
["gfault","Generator Troubleshooting","أعطال المولد"]
]},
injection:{
title:"ELECTRONIC INJECTION - الحقن الإلكتروني",
description:"دراسة أنظمة التحكم والحقن الإلكتروني في المحركات البحرية.",
lessons:[
["ecu","ECU","وحدة التحكم الإلكترونية"],
["hps","HPS System","نظام الضغط الهيدروليكي"],
["hcu","HCU","وحدة التحكم الهيدروليكية"],
["injector","Fuel Injector","حاقن الوقود"],
["fault","Injection Troubleshooting","أعطال نظام الحقن"]
]},
maintenance:{
title:"MARINE MAINTENANCE - الصيانة البحرية",
description:"مبادئ الفحص والصيانة واكتشاف الأعطال.",
lessons:[
["inspection","Inspection","الفحص والمعاينة"],
["overhaul","Overhaul","العمرة الشاملة"],
["safety","Engine Room Safety","السلامة في غرفة المحركات"]
]},
auxiliary:{
title:"AUXILIARY SYSTEMS - الأنظمة المساعدة",
description:"أنظمة السفينة المساعدة ومعداتها.",
lessons:[
["compressor","Air Compressor","ضاغط الهواء"],
["boiler","Marine Boiler","الغلاية البحرية"],
["pumps","Marine Pumps","المضخات البحرية"],
["water","Fresh Water System","نظام المياه العذبة"]
]},
refrigeration:{
title:"REFRIGERATION - التبريد والتكييف",
description:"أنظمة التبريد والتكييف على متن السفن.",
lessons:[
["ac","Marine Air Conditioning","تكييف السفن"],
["refrigerant","Refrigerant Cycle","دورة وسيط التبريد"],
["faults","Cooling Troubleshooting","أعطال التبريد"]
]}
};

const lessonData={
intro:{
title:"Introduction to Main Engine",
content:"<h3>ما هو المحرك الرئيسي؟</h3><p>المحرك الرئيسي (Main Engine) هو المحرك المسؤول عن توفير القدرة اللازمة لتحريك السفينة من خلال منظومة الدفع.</p><p>يعمل محرك الديزل عن طريق ضغط الهواء داخل الأسطوانة حتى ترتفع درجة حرارته، ثم يُحقن الوقود لبدء الاحتراق وتوليد القدرة.</p><h3>الأجزاء الأساسية</h3><p>يتكون المحرك من الأسطوانات والمكابس وعمود المرفق ونظام الوقود والتزييت والتبريد والهواء والعادم.</p>"
},
parts:{
title:"Engine Components",
content:"<h3>الأجزاء الرئيسية للمحرك</h3><p>1. Cylinder Liner (بطانة الأسطوانة): السطح الذي يتحرك داخله المكبس.</p><p>2. Piston (المكبس): يستقبل ضغط الاحتراق وينقل القوة.</p><p>3. Piston Rings (حلقات المكبس): تساعد في إحكام الضغط وتنظيم الزيت.</p><p>4. Connecting Rod (ذراع التوصيل): يربط المكبس بعمود المرفق.</p><p>5. Crankshaft (عمود المرفق): يحول الحركة الترددية إلى حركة دورانية.</p>"
},
cycle:{
title:"Two Stroke Cycle",
content:"<h3>دورة العمل ثنائية الأشواط</h3><p>تكتمل دورة العمل في محرك الديزل ثنائي الأشواط خلال دورة واحدة لعمود المرفق، أي خلال لفتين؟ لا، خلال لفة واحدة كاملة.</p><p>تحدث عملية ضغط الهواء ثم الاحتراق والتمدد، وتتم عملية طرد العادم ودخول هواء الشحن حول منطقة النقطة الميتة السفلى وفق تصميم المحرك.</p>"
}
};

let currentDepartment="main";

function hidePages(){
document.querySelectorAll(".page").forEach(p=>p.classList.remove("active"));
document.getElementById("hero").style.display="none";
}
function showPage(name){
hidePages();
document.getElementById(name+"Page").classList.add("active");
window.scrollTo(0,0);
}
function home(){
hidePages();
document.getElementById("hero").style.display="flex";
document.getElementById("homePage").classList.add("active");
window.scrollTo(0,0);
}
function openDepartment(key){
currentDepartment=key;
const d=departments[key];
document.getElementById("departmentTitle").textContent=d.title;
document.getElementById("departmentDescription").textContent=d.description;
const list=document.getElementById("lessonList");
list.innerHTML="";
d.lessons.forEach(l=>{
const b=document.createElement("button");
b.className="lesson";
b.textContent=l[2]+" | "+l[1];
b.onclick=()=>openLesson(l);
list.appendChild(b);
});
showPage("department");
}
function openLesson(lesson){
const data=lessonData[lesson[0]];
document.getElementById("lessonTitle").textContent=data?data.title:lesson[1];
document.getElementById("lessonContent").innerHTML=data?data.content:
"<p>سيُضاف الشرح التفصيلي لهذا الدرس لاحقاً.</p><p>سيشمل الدرس التعريف والمكونات وطريقة العمل والفحص والصيانة والأعطال الشائعة.</p>";
showPage("lesson");
}
function backToDepartment(){
openDepartment(currentDepartment);
}
</script>

</body>
</html>
