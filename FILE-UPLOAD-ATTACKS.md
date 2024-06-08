# Basic Exploitation
## Absent Validation

# Bypassing Filters
## Client-Side Validation
יש דרכים לעקוף את  החסימה של האתר אם זה רק בפונט אנד  כמו להשתמש בכלים כמו לשנות את שם ותוכן הקובץ תוך כדי תנועה  לדוגמא מתי שהשרת מאשר לנו רק לעלות תמונות  כמו בקוד 
`<input type="file" name="uploadFile" id="uploadFile" onchange="checkFile(this)" accept=".jpg,.jpeg,.png">
`
אנחנו נעלה קובץ תומך 
![image](https://github.com/yahav7/myWebLabNote/assets/74822479/a436225a-1bff-4149-a3e8-6bb952c070b7)
ואז נשנה את שם ותוכן הקובץ  בשורות 
`Content-Disposition: form-data; name="uploadFile"; filename="s.jpg"`
וגם 
את `as` נשנה ל CMD 
או משהו אחר שאנחנו רוצים 

## Blacklist Filters

יש שני דרכים לבחון הגנה של העלה מצד ה באק אנד 
1. לבחון מה ברשימה השחורה 
2. לבחון מה ברשימה הלבנה 

![image](https://github.com/yahav7/myWebLabNote/assets/74822479/bd03e78a-a6fd-4778-aa0a-fef47f173396)


אפשר לראות את ההבדלים  ב Luntgh 
![image](https://github.com/yahav7/myWebLabNote/assets/74822479/1e708478-8eda-43a5-a5a9-a95574af8948)
כל מה ש 193 מאושר על ידי השרת בעוד כל מה ש188 אינו מאושר 





