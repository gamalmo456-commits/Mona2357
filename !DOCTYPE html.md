<!DOCTYPE html>  
<html lang="en">  
<head>  
<meta charset="UTF-8">  
<meta name="viewport" content="width=device-width, initial-scale=1.0">  
<title>Will You Marry Me?</title>  
  
<style>  
body{  
    margin:0;  
    font-family: Arial, sans-serif;  
    height:100vh;  
    display:flex;  
    justify-content:center;  
    align-items:center;  
    text-align:center;  
    color:white;  
  
    background-image:url("https://wallpapercave.com/wp/wp9967166.jpg");  
    background-size:cover;  
    background-position:center;  
}  
  
.container{  
    background:rgba(0,0,0,0.55);  
    padding:40px;  
    border-radius:20px;  
}  
  
h1{  
    font-size:40px;  
    margin-bottom:30px;  
}  
  
button{  
    font-size:20px;  
    padding:12px 30px;  
    margin:10px;  
    border:none;  
    border-radius:10px;  
    cursor:pointer;  
}  
  
.yes{  
    background:#ff69b4;  
    color:white;  
}  
  
.no{  
    background:#999;  
    color:white;  
    cursor:not-allowed;  
}  
</style>  
</head>  
  
<body>  
  
<div class="container">  
<h1>Will You Marry Me? 💍</h1>  
  
<button class="yes" onclick="yesClicked()">Yes ❤️</button>  
<button class="no">No</button>  
  
</div>  
  
<script>  
function yesClicked(){  
    alert("Yaaay! ❤️ I can't wait to spend my life with you!");  
}  
</script>  
  
</body>  
</html>  
