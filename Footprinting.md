# Introduction

## Enumeration Principles
שילוב של איסוף מידע פאסיבי (OSINT מבוסס רק על פאסיבי )  ואיסוף מידע אקטיבי. המידע יכול להיות מדומיין , כתובת IP ועוד הרבה מקורות. המטרה בשלב הזה הוא לא להגיע מלטרה אלה למצוא את כל הדכים להגיע לשם. 

השאלות שצריך לשאול את עצמנו הן : 

What can we see?
What reasons can we have for seeing it?
What image does what we see create for us?
What do we gain from it?
How can we use it?
What can we not see?
What reasons can there be that we do not see?
What image results for us from what we do not see?

![image](https://github.com/user-attachments/assets/99b90c6e-7eaa-4357-a3bc-3551c3958c08)

## Enumeration Methodology
### שכבה 1 נוחכות באינטרנט 
המטרה פה היא למצוא את המטרה כמו הדומיינים של המטרה וואת הרשתות שלה  ברחבי האינטרנט. כלומר לזהות את כל המערכות אשר אפשר  לבחון אותם 


### שכבה 2 - השער Gateway 
 פה אנחנו מנסים להבין את מבנה הארגון ואת המטרות הזמינות 
איך זה מוגן ואיפה זה ממוקם ברשת .   המטרה היא להבין עם מה אנחנו מתמודדים ולמה לצפות 

### שכבה 3 שירותים נגישים 
לכל שירות  במטרה כמו SSH , FTP ו DB
יש מטרה שלשמה האדמין התקין אותם  המטרה בשכבה הזו היא  להבין את הסיבה ואת הפונקציות של המטרה. כמו כן להבין את  הידע הדרוש על מנת לפנצל את חולשות המטרה. 

### שכבה 4 תהליכים 

בכל פעם שפקודה מבוצעת נוצר תהליך   שיש להם משימה מעוד ספציפית המטרה היא להבין  מה מהקור של התהליך ומה המטרה . כלומר המטרה היא לזהות את הגורמים האלו ולהבין את התלויות בינהם 

### שכבה 5 : הרשאות 
כל תהליך נוצר ממשתמש בעל  השאות מסויימות אשר נמצא בקבוצה מסויימת 
זה חיוני לזהות ולהבין  מה ומה לא אפשרי עם  רמת ההרשאות של המשתמש 

### שכבה 6: קופירציות  במערכת הפעלה 

המטרה םה היא לראות איך האדימינים מנהלים את המערכות ואיזה דברים  רגישים אפשר להשיג מהם. 




# Infrastructure Based Enumeration
## Domain Methodology
# Host Based Enumeration
## SMTP

AUTH PLAIN | AUTH is a service extension used to authenticate the client.
-- | --
HELO | The client logs in with its computer name and thus starts the session.
MAIL FROM | The client names the email sender.
RCPT TO | The client names the email recipient.
DATA | The client initiates the transmission of the email.
RSET | The client aborts the initiated transmission but keeps the connection between client and server.
VRFY | The client checks if a mailbox is available for message transfer.
EXPN | The client also checks if a mailbox is available for messaging with this command.
NOOP | The client requests a response from the server to prevent disconnection due to time-out.
QUIT | The client terminates the session.

## Oracle TNS

![image](https://github.com/user-attachments/assets/e9ba4b63-814e-4b88-9620-17c32b5ea4d9)

## IPMI

default passwold 
![image](https://github.com/user-attachments/assets/8056e08e-c905-491c-9fbf-98160248ad42)

# Remote Management Protocols
# Skills Assessment

## Footprinting Lab - Easy

עשיתי סריקת פורטים ומצאתי  2 פורטים של FTP 
פורט 21 ופורט  2121 

![image](https://github.com/user-attachments/assets/b7c2de08-ad49-47db-b8d5-ce4aa2781d8b)
מתי שנכנסתי ל 21 ול 2121 עם השם משתמש והסיסמא זה לא נתן לי שום תוצאה 


אחרי זה הבנתי שאני צריך להוריד את כל התוכן  בעזרת 
` wget -m --no-passive ftp://ceil:qwer1234@10.129.222.88:2121`

ניסיתי גם את פורט 21 אבל זה היה ריק 

בפורט 2121 
היה את הקבצים הבאים 
authorized_keys  id_rsa  id_rsa.pub  known_hosts 

לאחר חיפוש בגוגל  
מצאתי אך אפשר להשתמש בקבצים על ידיע  העתקה לתקיה 
~/.ssh 

אחרי זה התחברתי לשרת עם השם משתמש והאוטנטיקציה הייתה  כבר במחשב


## Footprinting Lab - Medium

עכשיו זה אומר לנו ששרת פנימי גם נכנס לסקופ לכן עשיתי סריקת פורטים שוב על השרת הזה 

הפורטים אשר פתוחים הם 111,135,139,445,2029,3389  

אז ניסיתי לראות מה קשור לאחסון ברשת משרדית  פנימית ולפורטים הללו 
מצאתי ש NFS  
קשור לאחסון פנימי אז התחלתי לחפור (כזה אני ) 
אחרי זה  התענתי את האחסון הפנימי במחשב שלי 
מכיוון שלא היו לי הרשאות השתמשי ב סופר יוזר המקומי  על מנת לראות מה זה מכיל 
ראיתי שזה מכיל  קבצים של טיקטים 
לא רציתי לבזבז יותר זמן מאשר שכבר בזבזתי 
לכן השתמשי ב 
`sudo ls -n TechSupport/`

![image](https://github.com/user-attachments/assets/0f682bfe-5f18-498f-a619-9912cd0264c2)

ומצאתי את הטיקט הרלוונטי 

 1smtp {
 2    host=smtp.web.dev.inlanefreight.htb
 3    #port=25
 4    ssl=true
 5    user="alex"
 6    password="lol123!mD"
 7    from="alex.g@web.dev.inlanefreight.htb"


![image](https://github.com/user-attachments/assets/cf73c601-404f-479b-bcf0-921e38f34d10)


אחרי שלא הצלחתי להכנס ל MSSQL עם השם משתמש של אללקס 
אניתי לחפש בשירות ה SNB אשר היה כתוב בטיקט 
מצאתי את  את התיקיות המשוטפות בעזרת הסיסמה של אלקס ואז נכנסתי לקובץ ה 'חשוב' ומשם מצאתי את הסימא לאדמין 
נתחברתי ב RDP ומשם  מצאתי את הסיסמא שביקשו ממני 


מצאתי את הסיסמא של HTB 
![image](https://github.com/user-attachments/assets/2fad75a7-ced2-4f45-a1ab-35de43aaf55d)

## Footprinting Lab - Hard

קודם חיפשתי סרינג ציבורי 
אחרי זה חיפשי ב braa  את ה הסטרינג  שמצאתי 
`braa exaple@IP:1.*`
 אז מצאתי את השם משתמש והסיסמא של תום 

משם הגעתי למייל 
במייל מצאתי קוד ל SSH 

היכנסתי לSSH 

ומאתי את מה שהייתי צריך ב MYSQL 


