# Feature : ค้นหาหลักสูตร
  feature ที่ผู้ใช้งาน หรือ usear นั้นใช้ค้นหาหลักสูตรที่ตนเองต้องการสมัคร โดยจะมาสามารถค้าหลักสูตรที่ต้องการและเกี่ยวข้องและดูรายละเอียดได้

## Userflow
![ค้นหาหลักสูตร userflow](https://cdn.discordapp.com/attachments/917966379859185734/973479280866631710/userflow.drawio.png)

* Login หน้าที่ user login เพื่อให้ user ใช้ระบุตัวตน
* Homepage หน้าที่จะแสดงฟอร์มเพื่อใช้ filter การค้นหา และเริ่มต้นจะแสดงหลักสูตรที่ประกาสรับสมัครทั้งหมดก่อน
* หลักสูตรที่ค้น หลักสุตรที่ค้นหา จะแสดงหลักสุตรที่ผู้ใช้ทำ filter ค้นหา
* ใบประกาศ เมื่อ user กดจะนำไปสู่ประกาศใบสมัคร

## Teachnical
* **frontend**

![frontend](https://cdn.discordapp.com/attachments/917966379859185734/973484877662019634/frontend.drawio.png)
* **backend**

![backend](https://cdn.discordapp.com/attachments/917966379859185734/973488808844730368/Backend.drawio.png)

- **Api design**

``` 
request 
methodL post
endpoint : course/search/
body
{
"faculty" : it,
"roundApply": 3,
"project":"Direct-addmisson(school of engineer)",
"program": thai,
"other": "วิทย์"
}

Response Status 200:
[
{
  "name": "หลักสูตร : Chemical Engineering (International Program) ",
  "faculty" : "enginner",
  "tag": ["inter"],
  "date": "05-05-2565",
  "importantext": "หมายเหตุ : ผู้ที่สมัครและชำระเงินค่าสมัครในโครงการรับตรงแบบปกติในรายการ 1.1 สามารถสมัครสาขาวิชาในโครงการ Unified Bachelor's & Master's DegreeProgram 1.2 หรือ 1.3 (AIT หรือ CMKL) ได้โดยไม่ต้องจ่ายเงินค่าสมัครเพิ่มเติม (After you have completely applied to program 1.1 and paid for the application fee payment, you may apply to the lists of 1.2 or 1.3 (Direct Admissions 3 : 5 years Unified Bachelor's & Master's Degree Program KMITL - AIT or KMITL - CMKL) without additional fee.) "
},
...
]
```

* **database**

![database](https://cdn.discordapp.com/attachments/917966379859185734/973489974508929034/database.drawio.png)

## Acceptance test
[acceptance test](https://docs.google.com/spreadsheets/d/1bGHc0ABv-Djy3Q9UDC28Z_PYzpFd-al00oKJdEFhy8o/edit?usp=sharing)

## Project management tool
[trello](https://trello.com/invite/b/WorjbwVK/72d1d43e9063d5b8258bacbdb2a591fd/feature-searchcourse)

