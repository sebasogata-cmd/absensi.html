<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Aplikasi Absensi</title>
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;500;700&display=swap" rel="stylesheet">

<style>
*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:'Poppins',sans-serif;
}

body{
    background: linear-gradient(135deg, black, darkred);
    min-height:100vh;
    display:flex;
    justify-content:center;
    align-items:center;
}

.container{
    background: rgba(0,0,0,0.8);
    padding:30px;
    width:350px;
    border-radius:15px;
    box-shadow:0 0 25px red;
}

h2{
    color:white;
    text-align:center;
    margin-bottom:20px;
    text-shadow:0 0 10px red;
}

input, select{
    width:100%;
    padding:10px;
    margin-bottom:10px;
    border:none;
    border-radius:8px;
}

button{
    width:100%;
    padding:10px;
    background:red;
    color:white;
    border:none;
    border-radius:8px;
    cursor:pointer;
    transition:0.3s;
}

button:hover{
    box-shadow:0 0 15px red;
}

table{
    width:100%;
    margin-top:15px;
    color:white;
    font-size:13px;
}

td, th{
    padding:5px;
    text-align:center;
}

.delete{
    background:darkred;
    font-size:11px;
    padding:3px 6px;
}
</style>
</head>

<body>

<div class="container">
    <h2>ABSENSI SISWA</h2>

    <input type="text" id="nama" placeholder="Masukkan Nama">
    
    <select id="kelas">
        <option value="X">Kelas X</option>
        <option value="XI">Kelas XI</option>
        <option value="XII">Kelas XII</option>
    </select>

    <select id="status">
        <option value="Hadir">Hadir</option>
        <option value="Izin">Izin</option>
        <option value="Sakit">Sakit</option>
    </select>

    <button onclick="tambahData()">Tambah</button>

    <table id="tabel">
        <tr>
            <th>Nama</th>
            <th>Kelas</th>
            <th>Status</th>
            <th>Aksi</th>
        </tr>
    </table>
</div>

<script>
function tambahData(){
    let nama = document.getElementById("nama").value;
    let kelas = document.getElementById("kelas").value;
    let status = document.getElementById("status").value;

    if(nama === ""){
        alert("Nama tidak boleh kosong!");
        return;
    }

    let tabel = document.getElementById("tabel");
    let row = tabel.insertRow();

    row.insertCell(0).innerHTML = nama;
    row.insertCell(1).innerHTML = kelas;
    row.insertCell(2).innerHTML = status;
    row.insertCell(3).innerHTML = "<button class='delete' onclick='hapus(this)'>Hapus</button>";

    document.getElementById("nama").value="";
}

function hapus(btn){
    let row = btn.parentNode.parentNode;
    row.parentNode.removeChild(row);
}
</script>

</body>
</html>
