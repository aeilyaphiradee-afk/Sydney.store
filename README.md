# Sydney.store
<!DOCTYPE html>
<html lang="th">
<head>
<meta charset="UTF-8">
<title>สต็อกข้อความ</title>
<style>
body {
  font-family: system-ui, sans-serif;
  background: #f6f6f6;
  padding: 20px;
}
.box {
  background: #fff;
  padding: 15px;
  border-radius: 10px;
  margin-bottom: 15px;
}
button {
  margin-top: 10px;
  padding: 8px 14px;
  border: none;
  border-radius: 6px;
  background: #4caf50;
  color: #fff;
}
</style>
</head>
<body>

<h2>📦 สต็อกข้อความ</h2>

<div class="box">
  <h3>Netflix 30 วัน</h3>
  <p id="text1">สวัสดีค่ะ สนใจสอบถามสินค้าได้นะคะ 😊</p>
  <button onclick="copyNext(1)">คัดลอก</button>
</div>

<div class="box">
  <h3>Netflix 7 วัน</h3>
  <p id="text2">ขอบคุณที่สนใจ หากต้องการสั่งแจ้งได้เลยค่ะ 💖</p>
  <button onclick="copyNext(2)">คัดลอก</button>
</div>

<script>
function copyNext(id) {
  const el = document.getElementById("text" + id);
  navigator.clipboard.writeText(el.innerText);
  el.innerText = "✔ คัดลอกแล้ว";
}
</script>

</body>
</html>
