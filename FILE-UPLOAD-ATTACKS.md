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

יש שני דרכים לבחון הגנה של העלה של קבצים 


