# rahman-kisisel-hafiza

<!DOCTYPE html>
<html lang="tr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Rahman | Kişisel Hafıza</title>
<style>
*{box-sizing:border-box}
body{margin:0;background:#101827;color:#f1f5f9;font-family:Arial,sans-serif}
header{padding:22px;background:#172438;text-align:center}
header h1{margin:0;color:#64d6a0}
main{max-width:850px;margin:auto;padding:18px}
.card{background:#1c2b40;padding:18px;border-radius:14px;margin-bottom:16px}
input,textarea,select,button{width:100%;padding:13px;margin:6px 0;border:0;border-radius:9px;font-size:15px}
input,textarea,select{background:#101827;color:white}
textarea{min-height:110px}
button{background:#36b981;color:#071b13;font-weight:bold;cursor:pointer}
.secondary{background:#34465f;color:white}
.danger{background:#a83c4b;color:white}
.note{background:#263850;padding:14px;border-radius:10px;margin:10px 0;overflow-wrap:anywhere}
.note small{color:#aabbd0}
.actions{display:flex;gap:8px}
.actions button{flex:1}
</style>
</head>
<body>
<header>
<h1>🧠 Rahman</h1>
<p>Kişisel Dijital Hafızam</p>
</header>
<main>
<section class="card">
<h3>📝 Yeni Not Oluştur</h3>
<input id="title" placeholder="Not başlığı">
<select id="category">
<option>Kişisel</option>
<option>İş ve TGS</option>
<option>Günlük</option>
<option>Aile</option>
<option>Fazıl Efe</option>
<option>Sağlık</option>
<option>Spor</option>
<option>Finans</option>
<option>Araç</option>
<option>Dini Notlar</option>
<option>Projeler</option>
<option>Yapılacaklar</option>
</select>
<textarea id="content" placeholder="Notunu buraya yaz..."></textarea>
<button onclick="saveNote()">💾 Notu Kaydet</button>
</section>

<section class="card">
<h3>🔎 Hafızamda Ara</h3>
<input id="search" placeholder="Notlarında ara..." oninput="render()">
<select id="filter" onchange="render()">
<option value="">Bütün kategoriler</option>
<option>Kişisel</option><option>İş ve TGS</option>
<option>Günlük</option><option>Aile</option>
<option>Fazıl Efe</option><option>Sağlık</option>
<option>Spor</option><option>Finans</option>
<option>Araç</option><option>Dini Notlar</option>
<option>Projeler</option><option>Yapılacaklar</option>
</select>
</section>

<section class="card">
<h3>📚 Kayıtlı Notlarım</h3>
<div id="notes"></div>
</section>
</main>
<script>
let notes=JSON.parse(localStorage.getItem("rahmanNotes")||"[]");
let editing=null;

function saveNote(){
 const title=document.getElementById("title").value.trim();
 const content=document.getElementById("content").value.trim();
 const category=document.getElementById("category").value;
 if(!title||!content){alert("Başlık ve not içeriğini yaz.");return}
 if(editing!==null){
  notes[editing]={...notes[editing],title,content,category};
  editing=null;
 }else{
  notes.unshift({title,content,category,date:new Date().toLocaleString("tr-TR")});
 }
 localStorage.setItem("rahmanNotes",JSON.stringify(notes));
 document.getElementById("title").value="";
 document.getElementById("content").value="";
 render();
}

function render(){
 const q=document.getElementById("search").value.toLocaleLowerCase("tr");
 const f=document.getElementById("filter").value;
 const list=document.getElementById("notes");
 list.innerHTML="";
 notes.forEach((n,i)=>{
  if(f&&n.category!==f)return;
  if(!(`${n.title} ${n.content} ${n.category}`).toLocaleLowerCase("tr").includes(q))return;
  const div=document.createElement("div");
  div.className="note";
  const h=document.createElement("h3");h.textContent=n.title;
  const meta=document.createElement("small");meta.textContent=n.category+" • "+n.date;
  const p=document.createElement("p");p.textContent=n.content;
  const actions=document.createElement("div");actions.className="actions";
  const edit=document.createElement("button");edit.className="secondary";edit.textContent="Düzenle";edit.onclick=()=>editNote(i);
  const del=document.createElement("button");del.className="danger";del.textContent="Sil";del.onclick=()=>deleteNote(i);
  actions.append(edit,del);div.append(h,meta,p,actions);list.append(div);
 });
 if(!list.children.length)list.textContent="Henüz kayıtlı not yok.";
}

function editNote(i){
 document.getElementById("title").value=notes[i].title;
 document.getElementById("content").value=notes[i].content;
 document.getElementById("category").value=notes[i].category;
 editing=i;window.scrollTo(0,0);
}
function deleteNote(i){
 if(confirm("Bu not silinsin mi?")){
 notes.splice(i,1);
 localStorage.setItem("rahmanNotes",JSON.stringify(notes));render();
 }
}
render();
</script>
</body>
</html>
