# 📘 HTML FORMS – QUICK GUIDE

## 1️⃣ `<form>` tag

Lahat ng input ay **dapat nasa loob** ng `<form>`.

```html
<form action="/submit">
</form>
```

📌 `action` → kung saan ipapadala ang data (ok lang kahit placeholder lang muna)

---

## 2️⃣ `<label>` at `<input>`

Ginagamit para mangolekta ng data.

```html
<label>Name:</label>
<input type="text">
```

---

## 3️⃣ Mga karaniwang `input type`

### 🔹 Text-based

```html
<input type="text">       <!-- pangalan, section -->
<input type="email">     <!-- email -->
<input type="password">  <!-- password -->
<input type="number">    <!-- edad -->
```

---

### 🔹 Date & Time

```html
<input type="date">
<input type="time">
```

---

### 🔹 Radio (ISA lang ang pipiliin)

🔑 **Parehong `name` = isang choice lang**

```html
<label>
  <input type="radio" name="gender" value="male">
  Male
</label>

<label>
  <input type="radio" name="gender" value="female">
  Female
</label>
```

📌 Ginagamit kapag **one answer only**

---

### 🔹 Checkbox (MARAMI ang pwedeng piliin)

```html
<label>
  <input type="checkbox" name="hobby" value="reading">
  Reading
</label>

<label>
  <input type="checkbox" name="hobby" value="sports">
  Sports
</label>
```

📌 Ginagamit kapag **check all that apply**

---

## 4️⃣ Important attributes

### ✅ `name`

Ito ang **pangalan ng data** na ipapasa ng form.

```html
<input type="text" name="username">
```

---

### ✅ `placeholder`

Gabayan ang user kung ano ang ilalagay.

```html
<input type="text" placeholder="Enter your name">
```

---

### ✅ `required`

Ginagawang **mandatory** ang input.

```html
<input type="email" required>
```

---

### ✅ `value`

Lalo na sa radio at checkbox — ito ang actual na value.

```html
<input type="radio" name="gender" value="male">
```

---

## 5️⃣ Line break / ayos ng form

Pinaka-basic:

```html
<br>
```

Example:

```html
<label>Name:</label><br>
<input type="text"><br>
```

---

## 6️⃣ Submit button

Para ipadala ang form.

```html
<button type="submit">Submit</button>
```

---

## 7️⃣ Sample SIMPLE FORM (HTML lang)

```html
<form action="/submit">

  <label>Name:</label><br>
  <input type="text" name="name" required><br><br>

  <label>Section:</label><br>
  <input type="text" name="section"><br><br>

  <label>Gender:</label><br>
  <input type="radio" name="gender" value="male"> Male<br>
  <input type="radio" name="gender" value="female"> Female<br><br>

  <label>Hobbies:</label><br>
  <input type="checkbox" name="hobby" value="reading"> Reading<br>
  <input type="checkbox" name="hobby" value="sports"> Sports<br><br>

  <button type="submit">Submit</button>

</form>
```

---

## 🧠 QUICK MEMORY

* **Radio** → isa lang
* **Checkbox** → marami
* **`name`** → grouping & data key
* **`required`** → bawal walang laman

