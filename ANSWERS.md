# Quiz Q1 + Q2 · ส่วนปฏิบัติ · คำตอบ

ชื่อ-สกุล: Nattasit tinawong
รหัสนักศึกษา: 67121913
ค่าของฉัน (จาก lib/config.dart): minTitle = 3 · maxPages = 400

ทุกข้อต้องอ้างโค้ดของตัวเองเป็น `ไฟล์:บรรทัด` และใช้ภาพจากแอปของตัวเอง
คำตอบที่ไม่ตรงกับโค้ดที่ส่ง ข้อนั้นได้ 0

## A1 · validation (Q1)
- วางโค้ด validateTitle ของฉัน (`lib/validators.dart:6-15`):
```dart
String? validateTitle(String? v) {
  final trimmed = v?.trim() ?? '';
  if (trimmed.isEmpty) {
    return 'กรุณากรอกชื่อหนังสือ';
  }
  if (trimmed.length < minTitle) {
    return 'ชื่อต้องยาวอย่างน้อย $minTitle ตัวอักษร';
  }
  return null;
}
```
- input ที่ถูกปฏิเสธ (ยาว minTitle − 1 หลัง trim) คือ `"ab"` ข้อความ error ที่ขึ้น: `ชื่อต้องยาวอย่างน้อย 3 ตัวอักษร` → screenshots/s2_error.png
- input ที่ผ่านพอดีขอบ (ยาว minTitle มีช่องว่างหน้า/หลัง) คือ `" abc "`
- ทำไมช่องว่างหน้า/หลังไม่ทำให้ผลผิด: เพราะใน `validateTitle` เรียก `v?.trim()` เพื่อตัดช่องว่างด้านหน้าและด้านหลังออกก่อนนับความยาว (`trimmed.length < minTitle`) ดังนั้น `" abc "` จะเหลือ `"abc"` ซึ่งยาว 3 ตัวอักษรเท่ากับ `minTitle` พอดี

## A2 · setState (Q1)
- บรรทัดที่เรียก setState หลังกด "อ่านจบแล้ว" (`lib/screens/home_screen.dart:40-42`):
  `setState(() { book.finished = true; });`
- ลองลบ setState ออกเฉพาะบรรทัดนั้น (เปลี่ยน b.finished = true ตรง ๆ) แล้วรันใหม่ เห็นอะไรบนจอ และทำไม:
  บนหน้าจอจะไม่เปลี่ยนแปลง (ชื่อหนังสือไม่ขีดฆ่า ไอคอนไม่เปลี่ยนเป็นเครื่องหมายถูก และตัวนับ `อ่านจบ m/n เล่ม` ไม่เพิ่มขึ้น) เพราะถึงแม้ค่า `book.finished` ในหน่วยความจำจะเปลี่ยนเป็น `true` แล้ว แต่ Flutter ไม่ได้รับแจ้งให้เรียก `build()` ใหม่เพื่อวาด UI ใหม่อีกครั้ง
- (ใส่ setState กลับคืนก่อนส่ง)

## A3 · รับผลลัพธ์จาก Add (Q2)
- วางโค้ดใน Home ที่รอผลจาก AddScreen (`lib/screens/home_screen.dart:24-31`):
```dart
    final book = await Navigator.push<Book>(
      context,
      MaterialPageRoute(builder: (_) => const AddScreen()),
    );
    if (!mounted || book == null) return;
    setState(() {
      _books.add(book);
    });
```
- ในแอปของฉัน ถ้ากด Back ที่หน้าเพิ่มหนังสือ ค่าที่ได้คืออะไร และบรรทัดไหนจัดการ:
  จะได้ค่า `null` และจัดการที่ `lib/screens/home_screen.dart:28` (`if (!mounted || book == null) return;`) จึงออกจากฟังก์ชันโดยไม่เพิ่มหนังสือเข้า list
- ทำไมต้องตรวจ mounted หลัง await:
  เพราะระหว่างที่รอผู้ใช้ใช้งานหน้า `AddScreen` อยู่นั้น `HomeScreen` อาจถูกปิดหรือถอดออกจาก widget tree ไปแล้ว การตรวจ `if (!mounted)` ช่วยป้องกัน error จากการเรียก `setState` บน State ที่ไม่ได้อยู่บนหน้าจอแล้ว

## A4 · ข้อมูลระหว่างหน้า (Q2)
- Home ส่งอะไรให้ DetailScreen และส่งทางไหน (`lib/screens/home_screen.dart:37`):
  ส่งออบเจ็กต์ `Book` (`book`) ผ่าน constructor parameter ของ `DetailScreen(book: book)`
- DetailScreen ส่งอะไรกลับ (`lib/screens/detail_screen.dart:30`):
  ส่งค่า `true` (`bool`) กลับผ่าน `Navigator.pop(context, true)`
- list ของหนังสืออยู่ที่ไหน ทำไมไม่เก็บใน AddScreen:
  list `_books` อยู่ที่ `_HomeScreenState` (`lib/screens/home_screen.dart:21`) ไม่เก็บใน `AddScreen` เพราะ `AddScreen` ถูกสร้างและถูกทำลายทุกครั้งที่เปิด-ปิดหน้าเพิ่มหนังสือ ถ้าเก็บไว้ใน `AddScreen` ข้อมูลจะหายเมื่อปิดหน้า และ `HomeScreen` เป็นเจ้าของข้อมูลเดียวที่ต้องแสดงรายการและอัปเดตสถานะ
- controller ถูก dispose ที่ไหน (`lib/screens/add_screen.dart:23-27`):
  ถูก dispose ในเมธอด `dispose()` ของ `_AddScreenState` ทั้ง `_titleController.dispose()` และ `_pagesController.dispose()`

## การใช้ AI และแหล่งข้อมูล (ต้องกรอก ไม่หักคะแนนที่ใช้)
- ใช้อะไร (เช่น docs.flutter.dev, โค้ด Lab L4, ChatGPT, Copilot) และใช้ทำส่วนไหน: ใช้ AI ช่วยแนะนำโครงสร้างโค้ด Flutter, การทำ Form validation, การส่งค่าระหว่างหน้าด้วย `Navigator.push`/`pop` และตรวจคำตอบใน `ANSWERS.md`
- ตรวจหรือแก้อะไรเองหลังได้คำตอบ: ตรวจสอบรหัสนักศึกษา `67121913`, ค่า `minTitle = 3`, `maxPages = 400`, ข้อความภาษาไทยที่ต้องตรงตามโจทย์ และรัน `flutter analyze` กับ `flutter test` เพื่อยืนยันว่าโค้ดทำงานถูกต้อง
