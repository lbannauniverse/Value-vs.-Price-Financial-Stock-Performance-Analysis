# Value-vs.-Price-Financial-Stock-Performance-Analysis🧙‍♂️
practical Power BI project analyzing the financial data and stock prices of three Egyptian banks ,Does a stock’s market price always reflect the bank’s true financial performance? with visuals showing trends and the correlation between financial performance and stock movements.



<img width="941" height="528" alt="Screenshot 2025-09-08 160911" src="https://github.com/user-attachments/assets/6ebb7cc5-a27a-4d36-b1bb-63c2f9607163" />


<img width="877" height="483" alt="Screenshot 2025-09-08 153719" src="https://github.com/user-attachments/assets/cb91bb11-e653-4f2c-b64b-76547597b641" />








كنت دايمًا بسأل نفسي:

> هل سعر أي حاجة دايمًا بيساوي قيمتها الحقيقية؟
> ولا ساعات ممكن نلاقي حاجات أغلى من قيمتها الفعلية أو أقل؟

وقررت أطبّق السؤال ده على **سوق الأسهم في مصر**.
هل سعر تداول سهم شركة (أو بنك) بيتأثر بالضرورة بأدائها المالي؟ ولا المستثمرين ليهم رأي تاني؟

المشروع ده هو **أول تجربة لي مع Power BI**، واخترت أبدأ بيه رحلتي في تعلم التحليل المالي.🫡

---

##  البيانات المستخدمة

* جمعت **البيانات المالية** لثلاث بنوك مدرجة في البورصة المصرية:

  * CIB
  * QNB
  * Faisal Islamic Bank

* حللت نسب مالية مهمة لأي مستثمر زي:

  * **ROE** (العائد على حقوق الملكية)
  * **ROA** (العائد على الأصول)
  * **Debt to Equity Ratio**
  * **Net Profit Margin**

* جمعت كمان **أسعار الأسهم اليومية** من 2020 لحد 2025.

---

##  التحديات 

### 1. نسبة Net Profit Margin طلعت "غريبة" (102%!)

* الحل: اكتشفت إن البنوك بيُفضل حسابها من **الدخل التشغيلي** مش الإيرادات الإجمالية.
* 
<img width="954" height="223" alt="Screenshot 2025-09-06 035532" src="https://github.com/user-attachments/assets/7ffd9206-bbde-42ce-a218-27c68b76a85a" />


### 2. مشاكل في التواريخ داخل Power BI

* الحل: ضفت عمود جديد وكتبت **باترن** يخلي Power BI يقرأ التواريخ صح.
* كمان رتبت الهيدرز وعدّلت الـ **Data Types**.

* <img width="883" height="489" alt="Screenshot 2025-09-08 153819" src="https://github.com/user-attachments/assets/dc794f81-e9dc-46ca-a971-7de6abf3ca97" />


### 3. مشكلة الداتا موديلينج (Modeling)

* دي أكبر عقبة، ومكنتش واخدها في الكورس.
* اضطريت أشوف فيديوهات، أتعلم إزاي أعمل **Calendar Table** وأربط الجداول.
* في الآخر قدرت أعمل Data Model شغال. 🎉

* <img width="663" height="426" alt="Screenshot 2025-09-08 153742" src="https://github.com/user-attachments/assets/b0fdc601-714c-4d02-b064-dd4ad73e17f8" />


---

## الفيجوالز اللي عملتها

1. **NPA** للبنوك التلاتة على مدار 4 سنين.
2. مقارنة بين البنوك من ناحية **ROA, ROE, NPM**.
3. أسعار الأسهم اليومية على مدار 4 سنين.
4. في صفحة تانية: ترابط إحصائي بين **Net Profit Margin** و **سعر السهم**.
5. 
<img width="666" height="486" alt="Screenshot 2025-09-08 135529" src="https://github.com/user-attachments/assets/940ae51c-f2da-4e7d-87cd-de6c7f9d3dd8" />


---

##  النتائج الي طلعت بيها

* لقيت **ترابط موجب نسبيًا** بين الأداء المالي (خاصة NPM) وأسعار الأسهم، وده كان واضح جدًا في آخر سنتين.
* **بنك فيصل الإسلامي** حقق طفرة قوية آخر سنتين، لكن **تسعير السهم أقل من الأداء المالي** اللي حققه (Undervalued).
  
* 
<img width="933" height="483" alt="Screenshot 2025-09-08 153719" src="https://github.com/user-attachments/assets/63672417-8e82-4666-8bcf-22bbbf4eb981" />


---

##  اللي اتعلمته من تجربتي 

* مفهوم **العلاقة بين القيمة الحقيقية والسعر السوقي**.
* **Data Modeling** في Power BI (أكبر تحدي لي).
* تطبيق عملي لمفاهيم مالية جديدة زي NPM في البنوك.
* قدرت أضيف بروجيكت لملف أعمالي (Portfolio) يوثق رحلة تعلمي.

---

## 🕒 المدة

المشروع أخد مني حوالي **6 ساعات ونص موزعة على 3 أيام**.
كتبت المدة دي عشان أقارن سرعتي وتطوري في المشاريع الجاية.

---

## ✅ الخلاصة

قدرنا نجاوب على سؤال البداية:

> هل سعر السهم دايمًا بيعكس الأداء المالي؟
> الجواب: **مش دايمًا، لكن في ترابط نسبي موجود**.

المشروع ده بالنسبالي كان تجربة غنية جدًا: مليانة غلطات، محاولات، حلول، وتعلم. والأهم إنها البداية 

---





