
[SQL injection cheat sheet](https://portswigger.net/web-security/sql-injection/cheat-sheet)
# MySQL
## Intro to MySQL
מתי שמתברים לDB יש להזין את כתובת ה IP   והפורט משום שהכתובת הדיפולטיבית שה SQL ניגש אליה היא  localhost
` mysql -u root -h HOST_IP -P HOST_PASSWOD  -p `

שאנחנו רוצים לראות את שמות ה בסיסי נתונים בשרת אפשר להקליד 
`show database;`

ואז אם אנחנו רוצים לראות את הטבלאות השונות בתוך הבסיס נתונים 
`show tables from dabase_name;`

![image](https://github.com/yahav7/myWebLabNote/assets/74822479/51b233d7-9b11-46fe-a123-4591255100eb)

ואז אם נכנס יותר עמוק יש עמודות ואם נרצה את שמות העמודות בטבלה  נקליד 

`describe TABLE_NAME`

![image](https://github.com/yahav7/myWebLabNote/assets/74822479/7802fc61-aa91-4b46-bba9-5f4953bb7cdf)




## SQL Operators
![image](https://github.com/yahav7/myWebLabNote/assets/74822479/9871d875-e19f-44e4-a1f8-926d3f78c383)

עם הסימנים אפשר לשלב תנאים יחדיו 

![image](https://github.com/yahav7/myWebLabNote/assets/74822479/339f43e2-1934-45fd-9e61-98b2f3bb81f8)

# SQL Injections
## Subverting Query Logic
אחד מהדברים הטובים ב SQL הוא זה שלפעמים אפשר לשחק עם הלוגיקה שלו. 
באפליקצייה לדוגמה מתי שמכניסים את השם משתמש והסיסמה  admin / p@ssw0rd.   זה מבצע 
![image](https://github.com/yahav7/myWebLabNote/assets/74822479/33cdedf6-daff-4243-b2bc-8b89c36a3c01)

בדוגמה הזו אפשר לשחק עם זה קצת  ואז זה יעשה : 

` Executing query: SELECT * FROM logins WHERE username='tom' or '1'='1' AND password = 'asdfghjkl';  `


## Using Comments
אפשר להשתמש בתגובה  (כדרך אגב ) 
אם אני אומר  "דני  אגב אתה חייב לי כסף" דני מקבל את שני הדברים דני וחייב לי כסף 
ככה אנחנו גם משתמשים ב SQL 
שם משתמש :  

a' OR id='5') -- 

מוצג ככה : 

![image](https://github.com/yahav7/myWebLabNote/assets/74822479/44f9ea89-90e9-4b8f-a89f-405952a009f9)


כלומר, אני הוספתי תנאי של או ואגב: 
" דני או מס זהות 5 אגב אתה חייב לי כסף "

## Union Clause
השימוש בפעולה איחוד היא כאשר אנחנו רוצים רוצים לאחד נתונים בתבלאות שונות ב SQL 
``SELECT * FROM TABLES1 UNION SELECT * FROM TABLES2;
``
אם  מספר העמודות שונה אפשר למלא את  העמות הריקות בספאם 

`  SELECT * FROM employees UNION SELECT *,1,2,3,4 FROM departments;`
![image](https://github.com/yahav7/myWebLabNote/assets/74822479/fb2bea0f-f2c9-4040-b1d0-5e692e1ebd6a)

## data bases enumeritain 
אפשר  לבדוק כמה עמודות  ה SQL של הדף מכיל על ידי  UNION  דוגמא ל 20UNION  של 2 
`https://0a8f00ca040da35d8055031b002900f6.web-security-academy.net/filter?category=Tech+gifts%27%20UNION+SELECT%20%27abc%27,%27def%27%20FROM+dual--`
 
![image](https://github.com/yahav7/myWebLabNote/assets/74822479/f223127d-3401-457a-b97e-cffd965739cb)


