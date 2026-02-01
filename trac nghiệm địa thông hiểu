<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8">
<title>Thông hiểu – Địa lí Việt Nam</title>
<style>
body{font-family:Arial;background:#f2f2f2;padding:20px}
.container{max-width:1000px;margin:auto;background:white;padding:25px;border-radius:8px}
h2{text-align:center}
.question{margin-bottom:18px}
.question p{font-weight:bold}
label{display:block;margin-left:15px}
button{display:block;margin:25px auto;padding:10px 30px;font-size:16px}
.correct{color:green}
.wrong{color:red}
</style>
</head>
<body>

<div class="container">
<h2>TRẮC NGHIỆM THÔNG HIỂU<br>ĐỊA DANH VIỆT NAM</h2>
<form id="quiz"></form>
<button onclick="submitQuiz()">NỘP BÀI</button>
<div id="result"></div>
</div>

<script>
let questions = [
["Việt Nam nằm ở khu vực nào của châu Á?",
["Đông Á","Đông Nam Á","Nam Á","Tây Á"],"B"],

["Thủ đô của Việt Nam là:",
["Thành phố Hồ Chí Minh","Đà Nẵng","Hà Nội","Hải Phòng"],"C"],

["Việt Nam tiếp giáp với Trung Quốc ở phía:",
["Nam","Tây","Bắc","Đông"],"C"],

["Quần đảo Hoàng Sa thuộc thành phố:",
["Đà Nẵng","Huế","Quy Nhơn","Nha Trang"],"A"],

["Quần đảo Trường Sa thuộc tỉnh:",
["Khánh Hòa","Bình Thuận","Phú Yên","Quảng Ngãi"],"A"],

["Biển bao quanh phía đông Việt Nam là:",
["Biển Đông","Biển Hoa Đông","Biển Andaman","Biển Nhật Bản"],"A"],

["Đồng bằng sông Hồng nằm ở vùng:",
["Bắc Trung Bộ","Đông Bắc","Tây Bắc","Đồng bằng Bắc Bộ"],"D"],

["Đồng bằng sông Cửu Long thuộc khu vực:",
["Nam Trung Bộ","Đông Nam Bộ","Tây Nam Bộ","Tây Nguyên"],"C"],

["Tỉnh có diện tích lớn nhất Việt Nam là:",
["Gia Lai","Nghệ An","Thanh Hóa","Đắk Lắk"],"B"],

["Tỉnh có diện tích nhỏ nhất Việt Nam là:",
["Hà Nam","Bắc Ninh","Hưng Yên","Vĩnh Phúc"],"B"],

["Thành phố trực thuộc trung ương KHÔNG giáp biển là:",
["Hải Phòng","Đà Nẵng","Hà Nội","Thành phố Hồ Chí Minh"],"C"],

["Vịnh Bắc Bộ nằm ở phía:",
["Tây Nam","Đông Nam","Đông Bắc","Tây Bắc"],"C"],

["Sông dài nhất Việt Nam là:",
["Sông Hồng","Sông Đồng Nai","Sông Cửu Long","Sông Mã"],"C"],

["Dãy núi Hoàng Liên Sơn nằm ở vùng:",
["Tây Bắc","Đông Bắc","Trường Sơn Bắc","Tây Nguyên"],"A"],

["Đỉnh núi cao nhất Việt Nam là:",
["Ngọc Linh","Phan Xi Păng","Pu Ta Leng","Pu Si Lung"],"B"],

["Tây Nguyên gồm bao nhiêu tỉnh?",
["4","5","6","7"],"B"],

["Tỉnh cực Bắc của Việt Nam là:",
["Cao Bằng","Lào Cai","Hà Giang","Lạng Sơn"],"C"],

["Tỉnh cực Nam của Việt Nam là:",
["Kiên Giang","Bạc Liêu","Cà Mau","Sóc Trăng"],"C"],

["Tỉnh cực Đông trên đất liền là:",
["Phú Yên","Khánh Hòa","Ninh Thuận","Bình Thuận"],"A"],

["Tỉnh cực Tây của Việt Nam là:",
["Lai Châu","Điện Biên","Sơn La","Lào Cai"],"B"],

["Thành phố Đà Nẵng thuộc vùng:",
["Bắc Trung Bộ","Duyên hải Nam Trung Bộ",
"Đông Nam Bộ","Tây Nguyên"],"B"],

["Thành phố Cần Thơ thuộc:",
["Đông Nam Bộ","Tây Nguyên",
"Đồng bằng sông Cửu Long","Nam Trung Bộ"],"C"],

["Tỉnh Quảng Ninh giáp với:",
["Lào","Campuchia","Trung Quốc","Thái Lan"],"C"],

["Tỉnh giáp Lào nhiều nhất là:",
["Nghệ An","Thanh Hóa","Quảng Bình","Hà Tĩnh"],"A"],

["Tỉnh giáp Campuchia KHÔNG đúng là:",
["Tây Ninh","An Giang","Đồng Tháp","Bến Tre"],"D"],

["Biển Đông có vai trò chủ yếu là:",
["Cung cấp nước ngọt","Phát triển kinh tế biển",
"Ngăn lũ","Giảm dân số"],"B"],

["Việt Nam có bao nhiêu tỉnh và thành phố trực thuộc trung ương?",
["61","62","63","64"],"C"],

["Hoàng Sa và Trường Sa có ý nghĩa:",
["Kinh tế","Quốc phòng – chủ quyền",
"Du lịch","Giao thông"],"B"],

["Việt Nam có hình dạng chữ:",
["U","V","S","Z"],"C"]
];

questions.sort(()=>Math.random()-0.5);

let quizHTML="";
questions.forEach((q,i)=>{
  quizHTML+=`<div class="question">
  <p>Câu ${i+1}. ${q[0]}</p>`;
  q[1].forEach((a,j)=>{
    quizHTML+=`<label>
    <input type="radio" name="q${i}" value="${String.fromCharCode(65+j)}">
    ${String.fromCharCode(65+j)}. ${a}
    </label>`;
  });
  quizHTML+=`</div>`;
});
document.getElementById("quiz").innerHTML=quizHTML;

function submitQuiz(){
  let correct=0;
  let result="";
  questions.forEach((q,i)=>{
    let ans=document.querySelector(`input[name="q${i}"]:checked`);
    if(ans && ans.value===q[2]) correct++;
    else result+=`<p class="wrong">❌ Câu ${i+1} sai – Đáp án đúng: ${q[2]}</p>`;
  });
  document.getElementById("result").innerHTML=
  `<p class="correct">✅ Đúng ${correct}/30 câu</p>`+result;
}
</script>

</body>
</html>
