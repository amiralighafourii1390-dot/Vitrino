[1.html](https://github.com/user-attachments/files/35690246/1.html)
<!doctype html>
<html lang="fa" dir="rtl">
<head>
<meta charset="utf-8"><meta name="viewport" content="width=device-width,initial-scale=1">
<meta name="theme-color" content="#080b0a"><title>Vitrino | استودیوی محتوای محصول</title>
<style>
*{box-sizing:border-box}body{margin:0;font-family:Tahoma,Arial,sans-serif;background:#080b0a;color:#f2f5f3;line-height:1.8}
header{padding:22px 8%;display:flex;justify-content:space-between;border-bottom:1px solid #202b25}.logo{font-size:25px;font-weight:bold;color:#69e6a2}a{color:#ddd;text-decoration:none}
.hero{padding:85px 8%;text-align:center;background:radial-gradient(ellipse at top,#153326,#080b0a 65%)}.tag{color:#69e6a2;border:1px solid #28583e;padding:6px 15px;border-radius:30px}
h1{font-size:clamp(35px,6vw,65px);line-height:1.4}h1 span,.card h3{color:#69e6a2}.hero p{color:#a9b5ae;max-width:650px;margin:auto}
.btn{display:inline-block;margin-top:25px;padding:13px 28px;border-radius:10px;background:#69e6a2;color:#07140d;font-weight:bold;border:0;cursor:pointer}
section{padding:65px 8%}.section-title{text-align:center;margin-bottom:35px}.section-title p,.card p,.notice{color:#9aa69e}
.grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(220px,1fr));gap:18px}.card,form{background:#101713;border:1px solid #24342a;border-radius:16px;padding:25px}.price{font-size:23px;font-weight:bold}
form{max-width:650px;margin:auto}label{display:block;margin:14px 0 5px}input,select,textarea{width:100%;padding:13px;border:1px solid #34483b;background:#080e0a;color:white;border-radius:9px;font:inherit}textarea{min-height:110px;resize:vertical}form button{width:100%;font:inherit}.notice{font-size:12px;margin-top:15px}#formMessage{margin-top:14px;font-size:14px}footer{text-align:center;padding:30px;color:#78867d;border-top:1px solid #202b25}
</style></head>
<body>
<header><div class="logo">VITRINO.</div><a href="#order">ثبت سفارش</a></header>
<main>
<div class="hero"><span class="tag">AI PRODUCT CONTENT STUDIO</span><h1>محصولت را <span>متفاوت</span> نمایش بده.</h1><p>Vitrino استودیوی تولید محتوای محصول؛ تصاویر حرفه‌ای و محتوای جذاب برای فروشگاه‌های اینترنتی با کمک هوش مصنوعی.</p><a class="btn" href="#order">شروع سفارش</a></div>
<section><div class="section-title"><h2>خدمات Vitrino</h2><p>محتوایی که محصولاتت را بهتر معرفی می‌کند.</p></div><div class="grid">
<div class="card"><h3>تصویرسازی محصول</h3><p>ساخت تصاویر تبلیغاتی و حرفه‌ای برای محصولات فروشگاهی.</p></div>
<div class="card"><h3>محتوای شبکه اجتماعی</h3><p>طراحی محتوای بصری برای معرفی و تبلیغ محصولات.</p></div>
<div class="card"><h3>توضیحات محصول</h3><p>نوشتن متن‌های جذاب و کاربردی برای صفحات محصول.</p></div></div></section>
<section><div class="section-title"><h2>پلن‌های پیشنهادی</h2><p>جزئیات و قیمت پلن‌ها پس از نهایی‌شدن خدمات اعلام می‌شود.</p></div><div class="grid">
<div class="card"><h3>Starter</h3><div class="price">اقتصادی</div><p>مناسب شروع کار و سفارش‌های کوچک.</p></div>
<div class="card"><h3>Growth</h3><div class="price">استاندارد</div><p>مناسب فروشگاه‌های در حال رشد.</p></div>
<div class="card"><h3>Studio</h3><div class="price">اختصاصی</div><p>مناسب پروژه‌های بزرگ و سفارش‌های ویژه.</p></div></div></section>
<section id="order"><div class="section-title"><h2>ثبت درخواست سفارش</h2><p>اطلاعات پروژه‌ات را وارد کن.</p></div>
<form id="orderForm">
<label for="name">نام و نام خانوادگی</label><input id="name" name="name" required minlength="2" maxlength="100" placeholder="نام شما">
<label for="contact">راه ارتباطی</label><input id="contact" name="contact" required minlength="5" maxlength="150" placeholder="شماره تماس یا ایمیل">
<label for="service">نوع خدمات</label><select id="service" name="service" required><option value="">انتخاب خدمات</option><option>تصویرسازی محصول</option><option>محتوای شبکه اجتماعی</option><option>توضیحات محصول</option><option>پکیج کامل</option></select>
<label for="plan">پلن موردنظر</label><select id="plan" name="plan" required><option value="">انتخاب پلن</option><option>Starter</option><option>Growth</option><option>Studio</option></select>
<label for="details">توضیحات پروژه</label><textarea id="details" name="details" maxlength="5000" placeholder="درباره محصول و نیازت بنویس..."></textarea>
<button class="btn" id="submitButton" type="submit">ثبت درخواست</button><div id="formMessage" role="status" aria-live="polite"></div>
<p class="notice">درخواست‌ها در دیتابیس Vitrino ذخیره می‌شوند. پرداخت آنلاین و پنل مدیریت Owner هنوز فعال نیست.</p></form></section>
</main><footer>© 2026 Vitrino Studio — All rights reserved.</footer>
<script>
const SUPABASE_URL="https://vcaxuytuabjilqgdivie.supabase.co";
const SUPABASE_PUBLISHABLE_KEY="sb_publishable_KYbRclk8Kxb1CNce2hX52g_NKNzQyYm";
const form=document.getElementById("orderForm"),message=document.getElementById("formMessage"),button=document.getElementById("submitButton");
form.addEventListener("submit",async e=>{
e.preventDefault();message.textContent="";button.disabled=true;button.textContent="در حال ثبت...";
const f=new FormData(form);
const order={customer_name:String(f.get("name")||"").trim(),contact:String(f.get("contact")||"").trim(),service:String(f.get("service")||""),plan:String(f.get("plan")||""),details:String(f.get("details")||"").trim()};
try{
const r=await fetch(`${SUPABASE_URL}/rest/v1/orders`,{method:"POST",headers:{"apikey":SUPABASE_PUBLISHABLE_KEY,"Authorization":`Bearer ${SUPABASE_PUBLISHABLE_KEY}`,"Content-Type":"application/json","Prefer":"return=minimal"},body:JSON.stringify(order)});
if(!r.ok){const t=await r.text();console.error("Supabase error",r.status,t);throw new Error("ثبت سفارش انجام نشد؛ تنظیمات جدول یا دسترسی‌ها را بررسی کنید.");}
form.reset();message.textContent="درخواستت با موفقیت ثبت شد. ممنون از اعتمادت!";message.style.color="#69e6a2";
}catch(err){message.textContent=err.message||"خطایی رخ داد. اتصال اینترنت را بررسی کن.";message.style.color="#ff9b9b";}
finally{button.disabled=false;button.textContent="ثبت درخواست";}
});
</script></body></html>
