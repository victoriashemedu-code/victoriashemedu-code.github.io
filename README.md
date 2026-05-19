# victoriashemedu-code.github.io
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Important Question</title>

<style>
  *{
    margin:0;
    padding:0;
    box-sizing:border-box;
  }

  body{
    height:100vh;
    overflow:hidden;
    display:flex;
    justify-content:center;
    align-items:center;
    flex-direction:column;
    background:linear-gradient(135deg,#0f0f0f,#1f1f1f,#000);
    font-family:Arial, sans-serif;
    color:white;
    text-align:center;
  }

  h1{
    font-size:3rem;
    margin-bottom:20px;
  }

  p{
    color:rgba(255,255,255,0.7);
    margin-bottom:40px;
  }

  .buttons{
    position:relative;
    width:400px;
    height:200px;
  }

  button{
    border:none;
    padding:16px 32px;
    border-radius:999px;
    font-size:1rem;
    cursor:pointer;
    transition:0.2s;
    position:absolute;
  }

  #yesBtn{
    left:80px;
    top:70px;
    background:#ffffff;
    color:black;
    font-weight:bold;
  }

  #yesBtn:hover{
    transform:scale(1.08);
  }

  #noBtn{
    left:220px;
    top:70px;
    background:#ff4d6d;
    color:white;
    font-weight:bold;
  }

  .final{
    display:none;
    animation:fadeIn 1s ease;
  }

  .final h1{
    font-size:4rem;
  }

  @keyframes fadeIn{
    from{
      opacity:0;
      transform:scale(0.8);
    }
    to{
      opacity:1;
      transform:scale(1);
    }
  }

  .heart{
    position:absolute;
    font-size:20px;
    animation:float 4s linear forwards;
  }

  @keyframes float{
    from{
      transform:translateY(0);
      opacity:1;
    }
    to{
      transform:translateY(-300px);
      opacity:0;
    }
  }
</style>
</head>

<body>

<div id="main">
  <h1>Will you be mine forever? ❤️</h1>

  <p>
    Warning: this is a lifetime contract with unlimited affection.
  </p>

  <div class="buttons">
    <button id="yesBtn">Yes ❤️</button>
    <button id="noBtn">No</button>
  </div>
</div>

<div class="final" id="finalScreen">
  <h1>YAYYYYY ❤️</h1>
  <p>Lifetime subscription successfully activated.</p>
</div>

<script>
  const noBtn = document.getElementById("noBtn");
  const yesBtn = document.getElementById("yesBtn");

  noBtn.addEventListener("mouseover", moveButton);
  noBtn.addEventListener("click", moveButton);

  function moveButton() {
    const maxX = window.innerWidth - 120;
    const maxY = window.innerHeight - 80;

    const randomX = Math.floor(Math.random() * maxX);
    const randomY = Math.floor(Math.random() * maxY);

    noBtn.style.left = randomX + "px";
    noBtn.style.top = randomY + "px";
    noBtn.style.position = "fixed";
  }

  yesBtn.addEventListener("click", () => {
    document.getElementById("main").style.display = "none";
    document.getElementById("finalScreen").style.display = "block";

    for(let i = 0; i < 80; i++){
      createHeart();
    }
  });

  function createHeart(){
    const heart = document.createElement("div");
    heart.classList.add("heart");
    heart.innerHTML = "❤️";

    heart.style.left = Math.random() * window.innerWidth + "px";
    heart.style.top = window.innerHeight + "px";
    heart.style.fontSize = (20 + Math.random() * 30) + "px";

    document.body.appendChild(heart);

    setTimeout(() => {
      heart.remove();
    }, 4000);
  }
</script>

</body>
</html>
