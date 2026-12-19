# Lab L4 · answers.md (TH)

ชื่อ-สกุล: รัฐนันท์ ยิดนรดิน
รหัสนักศึกษา: 67106716  
ลิงก์ repo: https://github.com/Ratthanan-Yidnorradin/lab04_navigation

## Q1 · Story สู่โค้ด

แอปนี้มี 3 หน้าจอ โดย `HomeScreen` เป็นหน้าเริ่มต้นและเป็นศูนย์กลางของรายการ Task ตรงกับ S1 ส่วน S2 คือการเพิ่ม Task ผ่าน `AddScreen` และ S3 คือการเปิด `DetailScreen` เพื่อทำเครื่องหมายว่า Task เสร็จแล้ว สำหรับ S4 เมื่อผู้ใช้กด Back จะกลับไปหน้า Home โดยไม่ทำให้รายการเดิมหายไป

ตัวอย่างเส้นทาง S2: ใน `home_screen.dart` เมธอด `_openAdd()` ใช้ `Navigator.push<Task>()` เพื่อเปิด `AddScreen` จากนั้นใน `add_screen.dart` เมื่อผู้ใช้พิมพ์ชื่อ Task แล้วกด Enter จะใช้ `Navigator.pop(context, Task(t))` ส่ง Task กลับไปให้ Home และ Home ใช้ `setState(() => _tasks.add(task))` เพิ่ม Task ลงในรายการ

เส้นทาง S3 ทำงานในลักษณะเดียวกัน โดย Home ใช้ `Navigator.push<bool>()` เปิด `DetailScreen(task: t)` และหน้า Detail ใช้ `Navigator.pop(context, true)` เมื่อกดปุ่ม Mark done จากนั้น Home ตรวจสอบว่า `done == true` แล้วจึงเปลี่ยน `t.done = true` ภายใน `setState()`

## Q2 · การไหลของข้อมูล

`DetailScreen` รับ Task ผ่าน constructor เพราะหน้า Detail ต้องใช้ข้อมูลของ Task ที่ผู้ใช้เลือก เช่น ชื่อ Task และต้องรู้ว่ากำลังแสดงงานรายการใด ส่วน Home เป็นเจ้าของรายการ `_tasks` จึงควรเป็นผู้จัดการแก้ไขรายการและสถานะของ Task เอง ไม่ให้หน้า Add หรือ Detail เข้าไปแก้รายการของ Home โดยตรง วิธีนี้ทำให้ทิศทางการส่งข้อมูลชัดเจน: Home ส่งข้อมูลไปยังหน้าถัดไป และหน้าถัดไปส่งผลลัพธ์กลับมา

Home ใช้ `await Navigator.push(...)` เพื่อรอผลลัพธ์เมื่อหน้าที่เปิดอยู่ถูกปิด หากผู้ใช้กด Back โดยไม่ได้ส่งค่า `Navigator` จะคืนค่า `null` กลับมา โค้ด `_openAdd()` จึงตรวจ `task == null` แล้วหยุดการทำงาน ไม่เพิ่มรายการใหม่ ส่วน `_openDetail()` ตรวจ `done != true` แล้วไม่เปลี่ยนสถานะ Task ดังนั้นการกด Back จะไม่ทำให้รายการเดิมหายหรือเปลี่ยนสถานะโดยไม่ตั้งใจ

## Q3 · Lifecycle

เมื่อเปิดหน้า Detail จะเรียก `initState()` หนึ่งครั้งเพื่อเริ่มต้น State ของหน้าจอ เมื่อผู้ใช้นำแอปไปไว้เบื้องหลัง `AppLifecycleListener` จะเรียก `onPause` และพิมพ์ `App: paused` เมื่อหน้า Detail ถูกปิดและ State ถูกทำลาย จะเรียก `dispose()` เพื่อยกเลิก Listener และพิมพ์ `Detail: dispose` จากการทดสอบจริงพบลำดับดังนี้ `Detail: initState` → `App: paused` → `Detail: dispose`

**Log จริงจาก Terminal ขณะรัน `flutter run`:**

```text
I/flutter (12280): Detail: initState
I/flutter (12280): App: paused
I/flutter (12280): Detail: dispose
```

ในแอปที่ใช้งานจริง `onPause` ควรบันทึกข้อมูลที่ผู้ใช้อาจสูญเสียเมื่อแอปถูกพักหรือระบบปิดแอป เช่น ข้อความที่กำลังกรอกอยู่ (draft), ความคืบหน้าของงาน และสถานะการทำงานที่จำเป็น เพื่อให้ผู้ใช้กลับมาทำต่อได้

## ตารางทดสอบ

| ประเภท | input หรือการกระทำ | ผลที่คาดหวัง | ผลจริง |
|---|---|---|---|
| Normal | กด + → พิมพ์ “Lab report” → Enter | แถวใหม่ “Lab report” สถานะ Open | ผ่าน — หน้า Home แสดง “Lab report” พร้อมสถานะ Open |
| Boundary | กด + → ไม่กรอกข้อความ แล้วกด Enter | อยู่หน้า Add ไม่มีอะไรเพิ่ม | ผ่าน — หลังจากกด Enter ขณะช่องว่าง แอปยังอยู่หน้า Add และไม่มี Task ใหม่เพิ่ม |
| Failure | กด + → กดลูกศร Back โดยไม่พิมพ์ | กลับ Home รายการไม่เปลี่ยน และไม่ Crash | ผ่าน — กลับ Home ได้ และรายการ “Read T4 notes” กับ “Lab report” ยังคงอยู่ |
| Normal | แตะแถว → Mark done | แถวนั้นแสดง Done | ผ่าน — “Read T4 notes” เปลี่ยนสถานะเป็น Done หลังจากกด Mark done |
| Lifecycle | เปิดแถว → ปุ่ม Home → เปิดแอปอีกครั้ง → Back | `initState` → `paused` → `dispose` | ผ่าน — Terminal แสดง `Detail: initState` → `App: paused` → `Detail: dispose` |

**ผลการตรวจโค้ด:** รัน `flutter analyze` แล้วได้ข้อความ `No issues found!` (เป็นผลตรวจวิเคราะห์โค้ดเพิ่มเติม ไม่ใช่ผลแทนการทดสอบทั้ง 5 กรณี)

## การใช้ AI

ใช้ ChatGPT (OpenAI) เพื่อช่วยอธิบายขั้นตอนในใบงาน อธิบายการทำงานของ `Navigator.push()` / `Navigator.pop()` ช่วยตรวจโค้ดและแนะนำการแก้ไขข้อผิดพลาด 
