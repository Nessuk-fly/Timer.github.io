<!DOCTYPE html>
<html lang="pl">
<head>
<meta charset="UTF-8">
<title>Timer</title>

<style>
body{
    margin:0;
    background:#191919;
    color:white;
    font-family:Arial,sans-serif;
    display:flex;
    justify-content:center;
    align-items:center;
    height:100vh;
}

.container{
    text-align:center;
}

#timer{
    font-size:70px;
    font-weight:bold;
    margin-bottom:20px;
}

input{
    width:80px;
    font-size:22px;
    text-align:center;
    margin:10px;
}

button{
    font-size:20px;
    margin:5px;
    padding:10px 18px;
    border:none;
    border-radius:10px;
    cursor:pointer;
}
</style>

</head>
<body>

<div class="container">

<div id="timer">00:45</div>

<input id="customTime" type="number" min="1" value="45">
<button onclick="setTime()">Ustaw</button>

<br>

<button onclick="minus()">-</button>
<button onclick="plus()">+</button>

<br>

<button onclick="start()">Start</button>
<button onclick="pause()">Pauza</button>
<button onclick="reset()">Reset</button>

</div>

<script>

let defaultTime = 45;
let seconds = defaultTime;
let interval = null;

function update(){
    let m = Math.floor(seconds/60);
    let s = seconds%60;

    document.getElementById("timer").textContent =
    String(m).padStart(2,"0")+":"+
    String(s).padStart(2,"0");
}

function beep(){

    const audio = new Audio("https://actions.google.com/sounds/v1/alarms/beep_short.ogg");
    audio.play();

}

function start(){

    if(interval) return;

    interval = setInterval(function(){

        if(seconds>0){

            seconds--;
            update();

        }else{

            pause();
            beep();

        }

    },1000);

}

function pause(){

    clearInterval(interval);
    interval = null;

}

function reset(){

    pause();
    seconds = defaultTime;
    update();

}

function plus(){

    seconds++;
    defaultTime = seconds;
    document.getElementById("customTime").value = seconds;
    update();

}

function minus(){

    if(seconds>1){

        seconds--;
        defaultTime = seconds;
        document.getElementById("customTime").value = seconds;
        update();

    }

}

function setTime(){

    let value = parseInt(document.getElementById("customTime").value);

    if(value>0){

        defaultTime = value;
        seconds = value;
        update();

    }

}

update();

</script>

</body>
</html>
