# Av--valentine-
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Valentine Card</title>

<style>
body{
    margin:0;
    font-family: Arial, Helvetica, sans-serif;
    background: linear-gradient(#ff5fa2,#ff7bb8);
    display:flex;
    justify-content:center;
    align-items:center;
    height:100vh;
}

.card{
    width:330px;
    background:white;
    border-radius:20px;
    padding:20px;
    text-align:center;
    display:none;
    box-shadow:0 10px 25px rgba(0,0,0,0.2);
}

.card.active{
    display:block;
}

h2{
    color:#ff3c86;
}

p{
    color:#444;
}

.btns{
    margin-top:20px;
    display:flex;
    justify-content:center;
    gap:10px;
}

button{
    padding:10px 18px;
    border:none;
    border-radius:20px;
    cursor:pointer;
    font-size:15px;
}

.yes{
    background:#ff3c86;
    color:white;
}

.no{
    background:#eee;
}

.next{
    background:#ff3c86;
    color:white;
}

ul{
    text-align:left;
    padding-left:20px;
}
</style>
</head>
<body>

<!-- PAGE 1 -->
<div class="card active" id="page1">
    <h2>Will you be my Valentine? 💗</h2>
    <p>Think carefully 😌</p>

    <div class="btns">
        <button class="yes" onclick="goTo(2)">Yes</button>
        <button class="no" onclick="noClicked()">No</button>
    </div>
</div>

<!-- PAGE 2 -->
<div class="card" id="page2">
    <h2>I knew you'd say YES 💞</h2>
    <p>
        You don’t even realize how special you are to me.<br>
        My world feels warmer, brighter and happier because of you.
    </p>

    <div class="btns">
        <button class="next" onclick="goTo(3)">Next 💗</button>
    </div>
</div>

<!-- PAGE 3 -->
<div class="card" id="page3">
    <h2>Reasons Why I Love You 💕</h2>

    <ul>
        <li>Your beautiful smile</li>
        <li>Your kindness and care</li>
        <li>You understand me deeply</li>
        <li>You are my safe place</li>
        <li>You make life magical</li>
    </ul>

    <div class="btns">
        <button class="next" onclick="goTo(4)">One Hug? 🤗</button>
    </div>
</div>

<!-- PAGE 4 -->
<div class="card" id="page4">
    <h2>My Valentine Promise 💌</h2>
    <p>
        I promise to care for you,  
        to make you smile even on hard days,  
        and to love you more with every heartbeat ❤️
    </p>

    <div class="btns">
        <button class="next" onclick="goTo(5)">Final Surprise 🎁</button>
    </div>
</div>

<!-- PAGE 5 -->
<div class="card" id="page5">
    <h2>Happy Valentine's Day 💝</h2>
    <p>You’re my today, my tomorrow and my always 💗</p>
</div>


<script>

function goTo(page){
    let cards = document.querySelectorAll(".card");
    cards.forEach(c => c.classList.remove("active"));
    document.getElementById("page"+page).classList.add("active");
}

function noClicked(){
    alert("Oops 😅 You don't really have a choice… try YES ❤️");
}

</script>

</body>
</html>
