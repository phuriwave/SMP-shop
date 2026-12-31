# SMP Shop & Sell Mod (Fabric 26.2)

ม็อด `/shop` และ `/sell` สไตล์เซิร์ฟเวอร์ SMP สำหรับ **Minecraft 26.2** และ **Fabric Loader 0.19.5**
ใช้ Server-side Chest GUI ทำให้ใช้งานได้ทั้ง **Singleplayer** และ **Multiplayer**

## ข้อมูลเวอร์ชัน
- **Minecraft**: `26.2` (Unobfuscated / Official names)
- **Fabric Loader**: `0.19.5`
- **Fabric API**: `0.161.1+26.2`
- **Fabric Loom**: `1.17.0` (`net.fabricmc.fabric-loom`)
- **Java**: `25`

## คำสั่งทั้งหมด
| คำสั่ง | สิทธิ์ | การใช้งาน |
| --- | --- | --- |
| `/shop` | ทุกคน | เปิดหน้าต่างร้านค้าเลือกหมวดหมู่ |
| `/sell` | ทุกคน | เปิด Sell Box GUI วางของแล้วขายทั้งหมด |
| `/sell hand` | ทุกคน | ขายไอเทมที่ถืออยู่ในมือทันที |
| `/sell all` | ทุกคน | ขายไอเทมที่ขายได้ทั้งหมดในกระเป๋า |
| `/sell <item>` | ทุกคน | ขายไอเทมเฉพาะชนิด เช่น `/sell diamond` |
| `/bal` / `/balance` | ทุกคน | เช็คยอดเงินตัวเองหรือผู้เล่นอื่น |
| `/pay <player> <amount>` | ทุกคน | โอนเงินให้ผู้เล่นอื่น |
| `/eco set|add|take <player> <amount>` | OP 2+ | จัดการยอดเงินผู้เล่น |
| `/shopadmin setprice <item> <buy> <sell>` | OP 2+ | เปลี่ยนราคาซื้อและขาย (และบันทึกลง `config.json` ทันที) |
| `/shopadmin setbuy <item> <buy>` | OP 2+ | เปลี่ยนเฉพาะราคาซื้อ (`0` = ปิดขาย) |
| `/shopadmin setsell <item> <sell>` | OP 2+ | เปลี่ยนเฉพาะราคาขาย (`0` = ปิดรับซื้อ) |
| `/shopadmin reload` | OP 2+ | โหลดไฟล์ `config.json` ใหม่ทันที |

## วิธี Build เป็นไฟล์ `.jar`
1. ติดตั้ง **JDK 25** และตรวจสอบด้วย `java -version`
2. แตกไฟล์ ZIP แล้วรัน `./gradlew build` (หรือ `gradle wrapper --gradle-version 9.5.1` หากยังไม่มี Wrapper)
3. นำไฟล์ `build/libs/smpshop-1.0.0.jar` ไปวางในโฟลเดอร์ `mods/` คู่กับ `fabric-api-0.161.1+26.2.jar`
