# Flutter Basic UI Design Guide 🎨

drive link : https://drive.google.com/drive/folders/1kgwaAeKXKxg6Izny_rbnol-plhQ-p9br?usp=sharing

This guide demonstrates how to create a simple Flutter screen using basic UI widgets, apply styling, and ensure responsiveness across different devices.

---

## 📌 Objective

Build a Flutter UI using:

* Scaffold
* AppBar
* Text
* Container
* Row & Column

---

## 🧱 1. Create Basic UI Structure

Use `Scaffold` as the base layout:

```dart
Scaffold(
  appBar: AppBar(
    title: Text("My UI Screen"),
  ),
  body: Column(
    children: [],
  ),
);
```

---

## 🖼️ 2. Design Layout

Add elements like title, icons, and spacing:

```dart
body: Padding(
  padding: EdgeInsets.all(16),
  child: Column(
    crossAxisAlignment: CrossAxisAlignment.center,
    children: [
      Text(
        "Welcome",
        style: TextStyle(fontSize: 24, fontWeight: FontWeight.bold),
      ),
      SizedBox(height: 20),

      Row(
        mainAxisAlignment: MainAxisAlignment.spaceEvenly,
        children: [
          Icon(Icons.home, size: 40),
          Icon(Icons.star, size: 40),
          Icon(Icons.person, size: 40),
        ],
      ),

      SizedBox(height: 20),

      Container(
        height: 100,
        width: double.infinity,
        alignment: Alignment.center,
        child: Text("Container Box"),
      ),
    ],
  ),
)
```

---

## 🎨 3. Apply Styling

Add colors, padding, and text styling:

```dart
Container(
  padding: EdgeInsets.all(16),
  margin: EdgeInsets.symmetric(vertical: 10),
  decoration: BoxDecoration(
    color: Colors.blue,
    borderRadius: BorderRadius.circular(10),
  ),
  child: Text(
    "Styled Container",
    style: TextStyle(
      color: Colors.white,
      fontSize: 18,
      fontWeight: FontWeight.w500,
    ),
  ),
)
```

---

## 📱 4. Make UI Responsive

Use flexible widgets to adapt to different screen sizes:

* `Expanded`
* `Flexible`
* `MediaQuery`

Example:

```dart
Container(
  width: MediaQuery.of(context).size.width,
)
```

Tips:

* Avoid fixed widths/heights when possible
* Use `Expanded` inside Row/Column
* Use `SingleChildScrollView` if content may overflow

---

## ▶️ 5. Run the App

Run the following command:

```bash
flutter run
```

---

## ✅ 6. Verification Checklist

Make sure:

* ✔ UI displays correctly
* ✔ No overflow errors
* ✔ Proper spacing and alignment
* ✔ Works on different screen sizes
* ✔ Styling is applied properly

---

## ⚠️ Common Issues

* **Overflow error** → Wrap content with `Expanded` or `SingleChildScrollView`
* **Alignment issues** → Use `MainAxisAlignment` and `CrossAxisAlignment`
* **UI not updating** → Use Hot Reload (`r`)

---

## 🎉 Conclusion

You have successfully:

* Built a Flutter UI using basic widgets
* Designed a structured layout
* Applied styling and spacing
* Made the UI responsive

---
