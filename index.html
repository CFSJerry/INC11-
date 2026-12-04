<!DOCTYPE html>
<html lang="ko">
<head>

<meta charset="UTF-8">
<meta name="viewport" content="width=device-width,initial-scale=1">

<title>바코드 보드</title>

<link rel="manifest" href="manifest.json">
<meta name="theme-color" content="#333333">

<script src="https://cdn.jsdelivr.net/npm/jsbarcode@3.11.6/dist/JsBarcode.all.min.js"></script>

<style>

*{
  box-sizing:border-box;
}

body{
  margin:0;
  padding:15px;
  font-family:sans-serif;
  background:#f5f5f5;
}

h2{
  text-align:center;
  margin-bottom:15px;
}

#barcodeInput{
  width:100%;
  padding:15px;
  font-size:22px;
  border:1px solid #ccc;
  border-radius:10px;
}

#clearBtn{
  width:100%;
  margin-top:10px;
  padding:14px;
  border:none;
  border-radius:10px;
  background:#333;
  color:white;
  font-size:18px;
  font-weight:bold;
}

.card{
  background:white;
  margin-top:15px;
  padding:12px;
  border-radius:12px;
  box-shadow:0 2px 6px rgba(0,0,0,.15);
}

svg{
  width:100%;
}

.barcodeText{
  text-align:center;
  font-size:18px;
  font-weight:bold;
  margin-top:10px;
}

.deleteBtn{
  width:100%;
  margin-top:10px;
  padding:12px;
  border:none;
  border-radius:10px;
  background:#d32f2f;
  color:white;
  font-size:16px;
  font-weight:bold;
}

.count{
  text-align:center;
  margin-top:10px;
  color:#666;
}

</style>

</head>
<body>

<h2>📦 바코드 보드</h2>

<input
id="barcodeInput"
type="text"
placeholder="스캔 후 Enter"
autofocus>

<button id="clearBtn">
🗑 전체 삭제
</button>

<div class="count" id="count"></div>

<div id="barcodeList"></div>

<script>

const STORAGE_KEY = "barcode_board";

let barcodes =
JSON.parse(
localStorage.getItem(STORAGE_KEY) || "[]"
);

function saveData(){

  localStorage.setItem(
    STORAGE_KEY,
    JSON.stringify(barcodes)
  );
}

function addBarcode(code){

  code = code.trim();

  if(code==="") return;

  barcodes.unshift(code);

  if(barcodes.length > 10){
    barcodes = barcodes.slice(0,10);
  }

  saveData();

  render();

  barcodeInput.value="";
  barcodeInput.focus();
}

function deleteBarcode(index){

  barcodes.splice(index,1);

  saveData();

  render();

  barcodeInput.focus();
}

function clearAll(){

  barcodes=[];

  saveData();

  render();

  barcodeInput.focus();
}

function render(){

  const list =
  document.getElementById("barcodeList");

  list.innerHTML="";

  document.getElementById("count").innerHTML =
  `저장된 바코드 : ${barcodes.length} / 10`;

  barcodes.forEach((code,index)=>{

    const card =
    document.createElement("div");

    card.className="card";

    card.innerHTML=`
      <svg id="barcode${index}"></svg>

      <div class="barcodeText">
        ${code}
      </div>

      <button
      class="deleteBtn"
      onclick="deleteBarcode(${index})">
      삭제
      </button>
    `;

    list.appendChild(card);

    JsBarcode(
      "#barcode"+index,
      code,
      {
        format:"CODE128",
        width:3,
        height:120,
        displayValue:false,
        margin:10
      }
    );

  });
}

document
.getElementById("barcodeInput")
.addEventListener("keydown",function(e){

  if(e.key==="Enter"){

    e.preventDefault();

    addBarcode(this.value);

  }

});

document
.getElementById("clearBtn")
.addEventListener("click",clearAll);

render();

if("serviceWorker" in navigator){

  navigator.serviceWorker
  .register("./service-worker.js")
  .then(()=>{
    console.log("Service Worker 등록 완료");
  });

}

</script>

</body>
</html>
