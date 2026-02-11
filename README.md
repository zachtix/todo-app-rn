# 📌 React Native TODO App

แอป **Todo List** ง่าย ๆ สำหรับ React Native
สามารถเพิ่ม ลบ และทำเครื่องหมายงานที่เสร็จแล้วได้
พัฒนาด้วย **React Native + Expo** เหมาะสำหรับผู้เริ่มต้น 📱

------------------------------------------------------------------------

## 📺 Tutorial Reference

YouTube: https://www.youtube.com/watch?v=q3HE1dFiJBI

ในคลิปจะสอน: - สร้างโปรเจคด้วย Expo - ออกแบบ Layout พื้นฐาน - สร้าง
Component สำหรับ Todo - จัดการ State ด้วย useState - แสดงผลรายการด้วย
FlatList

------------------------------------------------------------------------

## 🚀 Features

-   ➕ เพิ่มงานใหม่
-   ✅ ทำเครื่องหมายงานว่าเสร็จแล้ว
-   ❌ ลบงาน
-   📋 ใช้ FlatList สำหรับแสดงรายการ
-   🔄 Realtime database สำหรับบันทึกข้อมูล

------------------------------------------------------------------------

## 🛠️ Tech Stack

-   React Native
-   Expo

------------------------------------------------------------------------

## 📦 Installation

``` bash
npm install
npm start
```

จากนั้นเปิดผ่าน Emulator หรือ Expo Go บนมือถือ

------------------------------------------------------------------------

## 📁 Project Structure

    todo-app-rn/
    ├── app/
    │   ├── (tabs)/
    │   │   ├── _layout.tsx
    │   │   ├── index.tsx
    │   │   └── settings.tsx
    │   ├── _layout.tsx
    ├── components/
    │   ├── DangerZone.tsx
    │   ├── EmptyState.tsx
    │   ├── Header.tsx
    │   ├── LoadingSpinner.tsx
    │   ├── Preferences.tsx
    │   ├── ProgressStats.tsx
    │   └── TodoInput.tsx
    ├── assets/
    │   ├── styles/
    │   │   ├── home.styles.ts
    │   │   └── settings.styles.ts
    ├── hooks/
    │   ├── useTheme.tsx
    ├── app.json
    └── package.json

------------------------------------------------------------------------

## 💡 Learning Outcomes

โปรเจคนี้ช่วยให้เข้าใจ: 
   - การทำ hook theme และการสร้าง function สร้าง theme style ตาม color theme ที่ส่งเข้าไป ทำให้การเขียน theme dark/light ง่ายขึ้น
   - การใช้งาน FlatList
   - การจัด Layout และ Styling

------------------------------------------------------------------------

## 🔥 Future Improvements

-   บันทึกข้อมูลด้วย AsyncStorage
-   เพิ่มระบบแก้ไขงาน (Edit Task)
-   การใช้ Cloud service realtime database และ cloud function ของ condex.dev

------------------------------------------------------------------------

Happy Coding 🚀
