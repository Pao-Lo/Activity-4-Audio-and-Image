# Activity-4-Audio-and-Image
<!DOCTYPE html>
<html lang="en">
<head>

<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>Activity 4 - Audio and Image</title>

<style>

:root{
    --dark:#180708;
    --bg:#2b0d10;
    --card:#3d1418;
    --light:#6e2a31;
    --accent:#a44b56;
    --soft:#d8b8bd;
    --text:#fff7f7;
}

*{
    margin:0;
    padding:0;
    box-sizing:border-box;
}

body{
    font-family:Segoe UI, sans-serif;
    background:linear-gradient(135deg,var(--dark),var(--bg),#4d1c23);
    color:var(--text);
}

.page{
    min-height:100vh;
    display:flex;
    flex-direction:column;
    justify-content:center;
    align-items:center;
    gap:40px;
    padding:40px;
}

.scroll-text{
    width:100%;
    padding:16px 0;
    white-space:nowrap;
    overflow:hidden;

    background:linear-gradient(90deg,var(--light),var(--accent));

    color:#fff;
    font-size:24px;
    font-weight:900;
    text-transform:uppercase;
    letter-spacing:2px;

    animation:scroll 20s linear infinite;
}

@keyframes scroll{
    from{transform:translateX(100%)}
    to{transform:translateX(-100%)}
}

.album-art{
    width:350px;
    border-radius:25px;
    border:5px solid #fff;

    box-shadow:
    0 0 25px rgba(164,75,86,.3),
    0 0 60px rgba(0,0,0,.4);
}

.audio-box{
    width:420px;
    padding:30px;
    text-align:center;

    background:var(--card);
    border-radius:25px;
    border:1px solid rgba(255,255,255,.08);
}

.audio-box h2{
    margin-bottom:18px;
    color:var(--soft);
}

audio{
    width:100%;
}

</style>
</head>

<body>

<div class="page">

    <div class="scroll-text">
        Bruno Mars • Risk It All • Now Playing
    </div>

    <!-- JPG IMAGE -->
    <img src="Bruno Mars.jpg" alt="Bruno Mars Album Art" class="album-art">

    <div class="audio-box">

        <h2>Now Playing: Risk It All</h2>

        <!-- MP3 AUDIO -->
        <audio controls autoplay>
            <source src="Bruno Mars - Risk It All.mp3" type="audio/mpeg">
            Your browser does not support the audio element.
        </audio>

    </div>

</div>

</body>
</html>
