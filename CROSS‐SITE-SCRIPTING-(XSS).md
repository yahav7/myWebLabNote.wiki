## Stored XSS or Persistent XSS
אם ניקח את הפיילויד 
`<script>alert(window.origin)</script>
`
אחקי שאני שם אותו הוא מאוחסן בבק אנד 
ואז הוא מוחזר לכל מי שצופה באתר 
![image](https://github.com/yahav7/M/assets/74822479/c81ca421-123c-48fe-a2ae-216815a461fd)

אותו הקוד יכל להיות מוחדר בתור תגובה בפורום 
![image](https://github.com/yahav7/M/assets/74822479/ee3a500a-9dc6-4f6b-83d7-68fc0fa5fe67)

![image](https://github.com/yahav7/M/assets/74822479/8282d2fc-ccc4-4796-bc91-eb5856ba2dd8)


##  Reflected XSS
אותו פיילויד ואותה תגובה ההבדל ההעיקרי שזה לא  קבוע לעומת STORED XSS כלומר מתי שעושים רענן זה נעלם. אפשר לכיוון את זה יותר בקלות למשתמש ספציפי 


## DOM XSS Document Object Model-based Cross-site Scripting

פגיעות DOM XSS מתרחשות כאשר יישום אינטרנט מקבל נתונים מהמשתמש ומציג אותם בדף HTML ללא ניקוי נאות. אם התוקף יכול לשלוט בנתונים אלה, הוא יכול להזריק להם קוד JavaScript זדוני. כאשר הדף נטען בדפדפן, הקוד הזדוני יופעל ויוכל לבצע פעולות זדוניות, 


חיפשתי ב"בבלוג" וקיבלתי את התגובה 

![image](https://github.com/yahav7/myWebLabNote/assets/74822479/7423ffb8-cac0-439e-841f-6851ba12c1e9)

כלומר מתי שאני שולח סטרינט זה עושה את אותו במרכאות לכן אני חייב להתאים את עצמי וחייב לשבור את מעגל הסטרינג 
ש
