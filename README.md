
<html lang="en">
<head>

<meta charset="UTF-8">

<meta name="viewport"
      content="width=device-width,
      initial-scale=1,
      viewport-fit=cover,
      maximum-scale=1,
      user-scalable=no">

<meta name="theme-color" content="#ff77b2">

<meta name="mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="default">
<meta name="apple-mobile-web-app-title" content="For My Baby 🌹">
<meta name="format-detection" content="telephone=no">

<title>For My Baby 🌹</title>

<style>

@import url('https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@400;500;600;700&family=DM+Sans:wght@300;400;500;600;700&family=Parisienne&display=swap');


/* =====================================================
   RESET
===================================================== */

*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    -webkit-tap-highlight-color:transparent;
}

html{
    scroll-behavior:smooth;
    -webkit-text-size-adjust:100%;
    width:100%;
    max-width:100%;
    overflow-x:hidden;
}

body{
    min-height:100vh;
    min-height:100dvh;

    width:100%;
    max-width:100%;

    overflow-x:hidden;

    font-family:"DM Sans",sans-serif;
    color:#633c4d;

    background:
        radial-gradient(
            circle at 10% 20%,
            rgba(255,255,255,.9) 0 2px,
            transparent 3px
        ),
        radial-gradient(
            circle at 90% 70%,
            rgba(255,255,255,.8) 0 2px,
            transparent 3px
        ),
        linear-gradient(
            135deg,
            #fff1f7,
            #ffdce9,
            #fff8fb
        );

    background-size:
        70px 70px,
        100px 100px,
        cover;

    overscroll-behavior-x:none;

    padding-left:
        env(safe-area-inset-left);

    padding-right:
        env(safe-area-inset-right);
}

body.modal-open{
    overflow:hidden;
    touch-action:none;
}

body.modal-open .nav{
    pointer-events:none;
    opacity:.4;
}

button,
input{
    font-family:inherit;
}

button,
a,
input{
    touch-action:manipulation;
    -webkit-user-select:none;
    user-select:none;
}

input,
button,
textarea,
select{
    font-size:16px;
}

h1,
h2,
h3,
p,
a,
button,
input{
    overflow-wrap:break-word;
    word-wrap:break-word;
}


/* =====================================================
   PASSWORD SCREEN
===================================================== */

#passwordScreen{
    position:fixed;
    inset:0;

    z-index:99999;

    display:flex;
    justify-content:center;
    align-items:center;

    min-height:100dvh;

    padding:
        max(20px,env(safe-area-inset-top))
        16px
        max(20px,env(safe-area-inset-bottom));

    background:
        radial-gradient(
            circle at 20% 20%,
            rgba(255,255,255,.8) 0 3px,
            transparent 4px
        ),
        radial-gradient(
            circle at 80% 80%,
            rgba(255,255,255,.8) 0 3px,
            transparent 4px
        ),
        linear-gradient(
            135deg,
            #ff8fbc,
            #ffe1ed,
            #ffb6d4
        );

    background-size:
        80px 80px,
        100px 100px,
        cover;

    transition:
        opacity .8s ease,
        visibility .8s ease;
}

#passwordScreen.hide{
    opacity:0;
    visibility:hidden;
    pointer-events:none;
}

.password-box{
    width:min(420px,100%);

    max-height:
        calc(
            100dvh -
            32px -
            env(safe-area-inset-top) -
            env(safe-area-inset-bottom)
        );

    overflow-y:auto;

    padding:
        40px
        24px
        32px;

    text-align:center;

    border-radius:35px;

    background:
        rgba(255,255,255,.9);

    backdrop-filter:blur(20px);
    -webkit-backdrop-filter:blur(20px);

    border:
        2px solid
        rgba(255,255,255,.9);

    box-shadow:
        0 30px 90px
        rgba(100,25,60,.25);

    animation:
        boxIn .8s ease;

    overscroll-behavior:contain;

    -webkit-overflow-scrolling:touch;
}

@keyframes boxIn{

    from{
        opacity:0;
        transform:
            translateY(30px)
            scale(.95);
    }

    to{
        opacity:1;
        transform:
            translateY(0)
            scale(1);
    }
}

.lock{
    width:90px;
    height:90px;

    margin:
        0 auto
        18px;

    display:flex;
    justify-content:center;
    align-items:center;

    border-radius:50%;

    font-size:42px;

    background:
        linear-gradient(
            145deg,
            #ff78b1,
            #d83c78
        );

    box-shadow:
        0 15px 35px
        rgba(210,55,110,.3);

    animation:
        pulse 2s infinite;

    -webkit-user-select:none;
    user-select:none;
}

@keyframes pulse{

    0%,100%{
        transform:scale(1);
    }

    50%{
        transform:scale(1.08);
    }
}

.password-box h1{
    font-family:"Parisienne",cursive;

    color:#b52e62;

    font-size:52px;

    margin-bottom:8px;
}

.password-box p{
    color:#876173;

    font-size:13px;

    line-height:1.8;

    margin-bottom:20px;
}

.password-input{
    width:100%;
    height:58px;

    border:
        2px solid
        #ffc0d8;

    border-radius:18px;

    outline:none;

    background:#fff9fc;

    color:#a52e60;

    text-align:center;

    font-size:20px;

    letter-spacing:8px;

    transition:.3s;

    -webkit-text-size-adjust:100%;

    -webkit-appearance:none;
    appearance:none;
}

.password-input::placeholder{
    color:#e6a7bf;
}

.password-input:focus{
    border-color:#ed6097;

    box-shadow:
        0 0 0 5px
        rgba(237,96,151,.12);
}

.unlock{
    width:100%;

    margin-top:13px;

    padding:16px;

    min-height:54px;

    border:0;

    border-radius:18px;

    color:white;

    font-size:15px;
    font-weight:700;

    background:
        linear-gradient(
            135deg,
            #ff77b2,
            #d63d77
        );

    box-shadow:
        0 12px 25px
        rgba(210,55,110,.25);

    cursor:pointer;

    transition:
        transform .18s ease,
        box-shadow .18s ease;
}

.unlock:active{
    transform:scale(.96);
}

.error{
    min-height:20px;

    margin-top:12px;

    color:#d63d77;

    font-size:12px;
}


/* =====================================================
   WEBSITE
===================================================== */

#website{
    display:none;
}

#website.show{
    display:block;
}


/* =====================================================
   NAVIGATION
===================================================== */

.nav{
    position:fixed;

    top:
        max(10px,env(safe-area-inset-top));

    left:50%;

    transform:translateX(-50%);

    width:
        calc(
            100% -
            20px -
            env(safe-area-inset-left) -
            env(safe-area-inset-right)
        );

    max-width:850px;

    z-index:500;

    display:flex;

    justify-content:space-between;
    align-items:center;

    padding:9px 12px;

    border-radius:25px;

    background:
        rgba(255,255,255,.72);

    backdrop-filter:blur(18px);
    -webkit-backdrop-filter:blur(18px);

    border:
        1px solid
        rgba(255,255,255,.9);

    box-shadow:
        0 10px 35px
        rgba(125,34,70,.12);

    transition:
        opacity .25s ease;
}

.logo{
    padding-left:8px;

    font-family:"Parisienne",cursive;

    font-size:28px;

    color:#b52e62;

    white-space:nowrap;
    overflow:hidden;
    text-overflow:ellipsis;
}

.nav-buttons{
    display:flex;
    gap:6px;
}

.nav-btn{
    width:38px;
    height:38px;

    border:0;
    border-radius:50%;

    background:#ffe0ec;

    cursor:pointer;

    font-size:16px;

    transition:
        transform .18s ease,
        background .18s ease,
        box-shadow .18s ease;
}

.nav-btn:hover{
    background:#ffd1e2;

    box-shadow:
        0 5px 15px
        rgba(181,46,98,.12);
}

.nav-btn:active{
    transform:scale(.88);
}


/* =====================================================
   HERO
===================================================== */

.hero{
    min-height:100svh;
    min-height:100dvh;

    position:relative;

    overflow:hidden;

    display:flex;

    justify-content:center;
    align-items:center;

    text-align:center;

    padding:
        120px
        20px
        70px;
}

.hero-content{
    position:relative;

    z-index:5;

    width:min(750px,100%);
}

.eyebrow{
    color:#ed6097;

    font-size:11px;
    font-weight:700;

    text-transform:uppercase;

    letter-spacing:4px;

    margin-bottom:15px;
}

.hero h1{
    font-family:"Parisienne",cursive;

    color:#9b2450;

    font-size:
        clamp(75px,18vw,140px);

    line-height:.9;

    text-shadow:
        0 4px white,
        0 10px 25px
        rgba(130,25,65,.14);
}

.hero h2{
    margin-top:25px;

    font-family:"Cormorant Garamond",serif;

    font-size:
        clamp(29px,7vw,54px);

    color:#633c4d;
}

.hero-text{
    max-width:650px;

    margin:20px auto;

    color:#8d6676;

    font-size:14px;

    line-height:1.9;
}

.hero-button{
    display:inline-flex;

    justify-content:center;
    align-items:center;

    min-height:50px;

    padding:0 26px;

    border-radius:50px;

    color:white;

    text-decoration:none;

    font-weight:700;

    background:
        linear-gradient(
            135deg,
            #ff76b0,
            #d73c77
        );

    box-shadow:
        0 15px 30px
        rgba(211,59,119,.22);

    transition:
        transform .18s ease;
}

.hero-button:active{
    transform:scale(.95);
}

.rose{
    position:absolute;

    font-size:75px;

    opacity:.8;

    animation:
        floating
        4s
        ease-in-out
        infinite;

    -webkit-user-select:none;
    user-select:none;

    pointer-events:none;
}

.rose1{
    left:-10px;
    top:25%;

    transform:rotate(-20deg);
}

.rose2{
    right:-10px;
    bottom:17%;

    animation-delay:1s;
}

@keyframes floating{

    0%,100%{
        transform:
            translateY(0)
            rotate(-8deg);
    }

    50%{
        transform:
            translateY(-15px)
            rotate(8deg);
    }
}


/* =====================================================
   SECTIONS
===================================================== */

section{
    padding:90px 18px;

    scroll-margin-top:80px;
}

.section-head{
    max-width:700px;

    margin:
        0 auto
        45px;

    text-align:center;
}

.section-mini{
    color:#ed6097;

    font-size:10px;
    font-weight:700;

    text-transform:uppercase;

    letter-spacing:3px;
}

.section-head h2{
    margin-top:6px;

    font-family:"Parisienne",cursive;

    color:#9b2450;

    font-size:
        clamp(48px,13vw,75px);

    line-height:1;
}

.section-head p{
    margin-top:15px;

    color:#8d6676;

    font-size:13px;

    line-height:1.8;
}


/* =====================================================
   STORY
===================================================== */

.story-section{
    background:
        linear-gradient(
            135deg,
            rgba(255,230,240,.8),
            rgba(255,248,251,.9)
        );
}

.timeline{
    width:min(700px,100%);

    margin:auto;

    position:relative;
}

.timeline::before{
    content:"";

    position:absolute;

    left:17px;
    top:0;
    bottom:0;

    width:2px;

    background:
        linear-gradient(
            #f18ab0,
            transparent
        );
}

.timeline-item{
    position:relative;

    padding-left:55px;

    margin-bottom:32px;
}

.timeline-dot{
    position:absolute;

    left:4px;
    top:0;

    width:28px;
    height:28px;

    display:flex;

    justify-content:center;
    align-items:center;

    border-radius:50%;

    color:white;

    background:
        linear-gradient(
            #ff7cb2,
            #d73c78
        );

    box-shadow:
        0 5px 15px
        rgba(215,60,120,.3);

    font-size:13px;
}

.timeline-card{
    padding:22px;

    border-radius:22px;

    background:
        rgba(255,255,255,.78);

    box-shadow:
        0 10px 30px
        rgba(143,40,81,.1);

    border:
        1px solid
        rgba(255,255,255,.9);
}

.timeline-card small{
    color:#ed6097;

    font-size:10px;
    font-weight:700;

    letter-spacing:2px;

    text-transform:uppercase;
}

.timeline-card h3{
    margin:6px 0 8px;

    color:#b52e62;

    font-size:19px;
}

.timeline-card p{
    color:#8d6676;

    font-size:13px;

    line-height:1.8;
}


/* =====================================================
   REASONS
===================================================== */

.reasons-section{
    background:#fff8fb;
}

.reasons-grid{
    width:min(1050px,100%);

    margin:auto;

    display:grid;

    grid-template-columns:
        repeat(3,1fr);

    gap:18px;
}

.reason{
    padding:30px 20px;

    text-align:center;

    border-radius:25px;

    background:
        rgba(255,255,255,.8);

    border:
        1px solid
        rgba(255,255,255,.9);

    box-shadow:
        0 10px 30px
        rgba(143,40,81,.1);

    transition:.25s;
}

.reason:active{
    transform:scale(.96);
}

.reason-icon{
    font-size:42px;

    margin-bottom:13px;
}

.reason h3{
    color:#b52e62;

    margin-bottom:8px;

    font-size:17px;
}

.reason p{
    color:#8d6676;

    font-size:12px;

    line-height:1.8;
}


/* =====================================================
   LETTER
===================================================== */

.letter-section{
    background:
        linear-gradient(
            135deg,
            #ffe7f1,
            #fff9fc
        );
}

.letter{
    width:min(800px,100%);

    margin:auto;

    position:relative;

    padding:50px 25px 35px;

    border-radius:28px;

    background:
        linear-gradient(
            rgba(255,255,255,.94),
            rgba(255,255,255,.94)
        );

    box-shadow:
        0 20px 60px
        rgba(143,40,81,.14);

    overflow-wrap:break-word;
}

.letter::before{
    content:"🌹";

    position:absolute;

    top:-35px;
    left:50%;

    transform:
        translateX(-50%);

    font-size:55px;
}

.letter h3{
    margin-bottom:30px;

    text-align:center;

    font-family:"Parisienne",cursive;

    color:#b52e62;

    font-size:56px;
}

.letter p{
    margin-bottom:20px;

    font-family:"Cormorant Garamond",serif;

    color:#633c4d;

    font-size:21px;

    line-height:1.8;
}

.signature{
    margin-top:25px;

    text-align:right;

    font-family:"Parisienne",cursive;

    color:#ed6097;

    font-size:34px;
}


/* =====================================================
   OPEN WHEN
===================================================== */

.open-section{
    background:#fff7fa;
}

.open-grid{
    width:min(900px,100%);

    margin:auto;

    display:grid;

    grid-template-columns:
        repeat(3,1fr);

    gap:15px;
}

.open-card{
    min-height:145px;

    padding:20px;

    border:0;

    border-radius:25px;

    color:#b52e62;

    font-weight:700;

    background:
        linear-gradient(
            145deg,
            #fff,
            #ffe7f1
        );

    box-shadow:
        0 10px 30px
        rgba(143,40,81,.1);

    cursor:pointer;

    transition:.25s;

    display:flex;
    flex-direction:column;
    justify-content:center;
    align-items:center;

    -webkit-appearance:none;
    appearance:none;
}

.open-card:active{
    transform:scale(.95);
}

.open-card span{
    display:block;

    font-size:38px;

    margin-bottom:10px;
}


/* =====================================================
   FINAL
===================================================== */

.final-section{
    min-height:75vh;

    display:flex;

    flex-direction:column;

    justify-content:center;
    align-items:center;

    text-align:center;

    padding-bottom:120px;
}

.big-heart{
    width:105px;
    height:105px;

    display:flex;

    justify-content:center;
    align-items:center;

    border-radius:50%;

    font-size:48px;

    color:white;

    background:
        linear-gradient(
            145deg,
            #ff79b3,
            #d63d78
        );

    box-shadow:
        0 20px 45px
        rgba(214,61,120,.3);

    cursor:pointer;

    animation:
        heartbeat
        1.8s
        infinite;

    -webkit-user-select:none;
    user-select:none;

    outline:none;
}

.big-heart:focus-visible{
    box-shadow:
        0 0 0 5px
        rgba(214,61,120,.2),
        0 20px 45px
        rgba(214,61,120,.3);
}

@keyframes heartbeat{

    0%,100%{
        transform:scale(1);
    }

    15%{
        transform:scale(1.12);
    }

    30%{
        transform:scale(1);
    }

    45%{
        transform:scale(1.08);
    }
}

.final-section h2{
    margin-top:25px;

    font-family:"Parisienne",cursive;

    color:#9b2450;

    font-size:
        clamp(58px,14vw,95px);
}

.final-section p{
    max-width:600px;

    margin-top:15px;

    color:#8d6676;

    font-size:14px;

    line-height:1.9;
}


/* =====================================================
   MODAL
===================================================== */

.modal{
    position:fixed;

    inset:0;

    z-index:5000;

    display:flex;

    justify-content:center;
    align-items:center;

    padding:
        max(16px,env(safe-area-inset-top))
        16px
        max(16px,env(safe-area-inset-bottom));

    background:
        rgba(70,15,40,.45);

    backdrop-filter:blur(8px);
    -webkit-backdrop-filter:blur(8px);

    opacity:0;
    visibility:hidden;

    transition:.3s;
}

.modal.show{
    opacity:1;
    visibility:visible;
}

.modal-box{
    width:min(420px,100%);

    max-height:
        min(
            82dvh,
            700px
        );

    overflow-y:auto;

    padding:35px 25px;

    text-align:center;

    border-radius:30px;

    background:#fff9fc;

    box-shadow:
        0 30px 80px
        rgba(50,10,30,.3);

    animation:
        modalIn
        .4s
        ease;

    -webkit-overflow-scrolling:touch;

    overscroll-behavior:contain;
}

@keyframes modalIn{

    from{
        transform:
            scale(.85)
            translateY(20px);
    }

    to{
        transform:
            scale(1)
            translateY(0);
    }
}

.modal-emoji{
    font-size:55px;
}

.modal-box h3{
    margin-top:5px;

    font-family:"Parisienne",cursive;

    color:#b52e62;

    font-size:47px;
}

.modal-box p{
    margin:15px 0;

    color:#795566;

    font-size:14px;

    line-height:1.8;
}

.close{
    border:0;

    padding:12px 25px;

    min-height:46px;

    border-radius:30px;

    color:white;

    font-weight:700;

    background:
        linear-gradient(
            135deg,
            #ff77b2,
            #d73d78
        );

    cursor:pointer;

    min-width:120px;
}


/* =====================================================
   PETALS
===================================================== */

#petals{
    position:fixed;

    inset:0;

    z-index:800;

    pointer-events:none;

    overflow:hidden;
}

.petal{
    position:absolute;

    top:-30px;

    animation:
        fall
        linear
        forwards;

    opacity:.8;

    will-change:
        transform,
        opacity;
}

@keyframes fall{

    0%{
        transform:
            translateY(-40px)
            rotate(0deg);

        opacity:0;
    }

    10%{
        opacity:.8;
    }

    100%{
        transform:
            translateY(110vh)
            translateX(120px)
            rotate(720deg);

        opacity:0;
    }
}


/* =====================================================
   TOUCH HEART
===================================================== */

.touch-heart{
    position:fixed;

    pointer-events:none;

    z-index:9999;

    font-size:23px;

    animation:
        floatHeart
        1s
        ease
        forwards;

    will-change:
        transform,
        opacity;
}

@keyframes floatHeart{

    0%{
        transform:
            translate(-50%,-50%)
            scale(.5);

        opacity:1;
    }

    100%{
        transform:
            translate(-50%,-150px)
            scale(1.5);

        opacity:0;
    }
}


/* =====================================================
   MUSIC
===================================================== */

.music-button{
    display:none;

    position:fixed;

    right:
        calc(
            14px +
            env(safe-area-inset-right)
        );

    bottom:
        calc(
            14px +
            env(safe-area-inset-bottom)
        );

    z-index:10000;

    width:54px;
    height:54px;

    border:
        2px solid
        rgba(255,255,255,.8);

    border-radius:50%;

    justify-content:center;
    align-items:center;

    color:white;

    font-size:21px;

    background:
        linear-gradient(
            135deg,
            #ff77b2,
            #d73c78
        );

    box-shadow:
        0 10px 25px
        rgba(210,55,110,.3);

    cursor:pointer;

    transition:.2s;
}

.music-button.visible{
    display:flex;
}

.music-button:active{
    transform:scale(.9);
}

.music-button.muted{
    background:
        linear-gradient(
            135deg,
            #b99aaa,
            #806271
        );
}

#youtubeMusic{
    position:fixed;

    width:1px;
    height:1px;

    left:-100px;
    top:-100px;

    opacity:0;

    pointer-events:none;
}


/* =====================================================
   FOOTER
===================================================== */

footer{
    padding:
        40px
        20px;

    padding-bottom:
        calc(
            40px +
            env(safe-area-inset-bottom)
        );

    text-align:center;

    color:#ffeaf2;

    font-size:12px;

    line-height:1.8;

    background:#a92b5f;
}


/* =====================================================
   MOBILE
===================================================== */

@media(max-width:700px){

    .hero{
        padding-top:
            calc(
                110px +
                env(safe-area-inset-top)
            );
    }

    .rose{
        font-size:60px;
        opacity:.45;
    }

    .reasons-grid{
        grid-template-columns:
            repeat(2,1fr);
    }

    .open-grid{
        grid-template-columns:
            repeat(2,1fr);
    }

    .letter{
        padding-left:20px;
        padding-right:20px;
    }

    .letter p{
        font-size:19px;
    }
}


/* =====================================================
   PHONE
===================================================== */

@media(max-width:600px){

    body{
        font-size:14px;
    }

    .nav{

        top:
            max(
                8px,
                env(safe-area-inset-top)
            );

        width:
            calc(
                100% -
                16px -
                env(safe-area-inset-left) -
                env(safe-area-inset-right)
            );

        min-height:56px;

        padding:7px 8px;
    }

    .logo{
        max-width:55%;

        font-size:24px;

        white-space:nowrap;

        overflow:hidden;

        text-overflow:ellipsis;
    }

    .nav-buttons{
        gap:4px;
    }

    .nav-btn{
        width:40px;
        height:40px;
    }

    .hero{
        min-height:100svh;
        min-height:100dvh;

        padding-top:
            calc(
                105px +
                env(safe-area-inset-top)
            );

        padding-bottom:
            calc(
                70px +
                env(safe-area-inset-bottom)
            );

        padding-left:16px;
        padding-right:16px;
    }

    .hero-content{
        width:100%;
    }

    .hero-text{
        padding:0 5px;

        font-size:13px;

        max-width:340px;
    }

    .hero-button{
        min-height:54px;
        padding:0 25px;
    }

    .rose{
        opacity:.4;
        pointer-events:none;
    }

    .rose1{
        left:-25px;
        top:19%;
    }

    .rose2{
        right:-25px;
        bottom:12%;
    }

    section{
        scroll-margin-top:90px;
    }

    .section-head{
        margin-bottom:35px;
    }

    .section-head p{
        max-width:370px;

        margin-left:auto;
        margin-right:auto;
    }

    .timeline{
        width:100%;
    }

    .timeline-item{
        padding-left:45px;
    }

    .timeline-card{
        width:100%;
    }

    .reason,
    .open-card{
        min-height:130px;
    }

    .open-card{
        padding:18px 12px;
    }

    .letter{
        width:100%;

        max-width:100%;

        padding:
            45px
            17px
            calc(
                30px +
                env(safe-area-inset-bottom)
            );
    }

    .letter p{
        text-align:left;
    }

    .final-section{
        min-height:
            calc(
                75svh +
                env(safe-area-inset-bottom)
            );

        padding-bottom:
            calc(
                120px +
                env(safe-area-inset-bottom)
            );
    }

    .modal{
        padding:
            max(
                12px,
                env(safe-area-inset-top)
            )
            12px
            max(
                12px,
                env(safe-area-inset-bottom)
            );
    }

    .modal-box{
        width:100%;

        max-width:430px;

        max-height:
            calc(
                100dvh -
                24px -
                env(safe-area-inset-top) -
                env(safe-area-inset-bottom)
            );

        padding:
            28px
            20px
            calc(
                25px +
                env(safe-area-inset-bottom)
            );

        border-radius:25px;
    }

    .modal-box p{
        font-size:14px;
        line-height:1.75;
    }

    .close{
        width:100%;
        min-height:50px;
    }

    .music-button{
        width:52px;
        height:52px;

        right:
            calc(
                12px +
                env(safe-area-inset-right)
            );

        bottom:
            calc(
                12px +
                env(safe-area-inset-bottom)
            );
    }

    .petal{
        animation-duration:7s;
    }
}


/* =====================================================
   SMALL PHONES
===================================================== */

@media(max-width:500px){

    section{
        padding:70px 14px;
    }

    .password-box{
        padding:
            32px 18px
            calc(
                28px +
                env(safe-area-inset-bottom)
            );
    }

    .password-box h1{
        font-size:45px;
    }

    .password-input{
        height:56px;
        font-size:20px;
    }

    .hero h1{
        font-size:
            clamp(68px,22vw,100px);
    }

    .hero h2{
        font-size:
            clamp(28px,8vw,42px);
    }

    .reasons-grid,
    .open-grid{
        gap:12px;
    }

    .reason{
        padding:24px 14px;
        border-radius:20px;
    }

    .reason-icon{
        font-size:36px;
    }

    .open-card{
        border-radius:20px;
    }

    .timeline-item{
        padding-left:48px;
    }

    .timeline::before{
        left:14px;
    }

    .timeline-dot{
        left:1px;

        width:27px;
        height:27px;
    }

    .timeline-card{
        padding:18px;
        border-radius:19px;
    }

    .letter{
        padding:
            45px 18px 30px;

        border-radius:22px;
    }

    .letter h3{
        font-size:45px;
    }

    .letter p{
        font-size:18px;
        line-height:1.7;
    }
}


/* =====================================================
   EXTRA SMALL PHONES
===================================================== */

@media(max-width:390px){

    .hero h1{
        font-size:70px;
    }

    .reasons-grid,
    .open-grid{
        grid-template-columns:1fr;
    }

    .password-box h1{
        font-size:44px;
    }
}


/* =====================================================
   VERY SMALL PHONES
===================================================== */

@media(max-width:360px){

    .password-box{
        padding:26px 15px;
    }

    .password-box h1{
        font-size:40px;
    }

    .lock{
        width:76px;
        height:76px;

        font-size:35px;
    }

    .hero h1{
        font-size:64px;
    }

    .hero h2{
        font-size:27px;
    }

    .section-head h2{
        font-size:48px;
    }

    .letter h3{
        font-size:42px;
    }
}


/* =====================================================
   LANDSCAPE PHONE
===================================================== */

@media(
    max-height:500px
) and (
    orientation:landscape
){

    .hero{
        min-height:100svh;

        padding-top:85px;
        padding-bottom:40px;
    }

    .hero h1{
        font-size:65px;
    }

    .hero h2{
        font-size:28px;
        margin-top:10px;
    }

    .hero-text{
        margin:10px auto;
    }

    .password-box{
        padding:20px;
    }

    .lock{
        width:60px;
        height:60px;

        font-size:28px;

        margin-bottom:10px;
    }

    .password-box h1{
        font-size:38px;
    }

    .password-box p{
        margin-bottom:12px;
    }

    .password-input{
        height:48px;
    }

    .unlock{
        margin-top:8px;

        padding:12px;

        min-height:46px;
    }
}


/* =====================================================
   REDUCED MOTION
===================================================== */

@media(prefers-reduced-motion:reduce){

    html{
        scroll-behavior:auto!important;
    }

    *,
    *::before,
    *::after{
        animation-duration:.01ms!important;
        animation-iteration-count:1!important;
    }

    .petal,
    .touch-heart,
    .rose,
    .big-heart,
    .lock{
        animation:none!important;
    }
}

</style>
</head>


<body>


<!-- =====================================================
     PASSWORD
===================================================== -->

<div id="passwordScreen">

    <div class="password-box">

        <div class="lock">
            🔐
        </div>

        <h1>
            Hi, Baby 💗
        </h1>

        <p>
            May maliit akong surprise para sa'yo.
            <br><br>
            Pero kailangan mo munang malaman
            ang secret date. 🌹
        </p>

        <input
            id="password"
            class="password-input"
            type="text"
            inputmode="numeric"
            pattern="[0-9]*"
            maxlength="5"
            placeholder="•••••"
            autocomplete="off"
            enterkeyhint="done"
            aria-label="Secret date"
        >

        <button
            class="unlock"
            id="unlockButton"
            type="button"
        >
            💕 Enter My Little World
        </button>

        <div
            id="error"
            class="error"
            aria-live="polite"
        ></div>

    </div>

</div>


<!-- =====================================================
     PETALS
===================================================== -->

<div id="petals"></div>


<!-- =====================================================
     YOUTUBE MUSIC
===================================================== -->

<div id="youtubeMusic"></div>


<!-- =====================================================
     WEBSITE
===================================================== -->

<div id="website">


<!-- =====================================================
     NAVIGATION
===================================================== -->

<nav class="nav">

    <div class="logo">
        For My Baby 🌹
    </div>

    <div class="nav-buttons">

        <button
            class="nav-btn"
            onclick="scrollToId('our-story')"
            aria-label="Our story"
        >
            📖
        </button>

        <button
            class="nav-btn"
            onclick="scrollToId('letter')"
            aria-label="Love letter"
        >
            💌
        </button>

    </div>

</nav>


<!-- =====================================================
     HERO
===================================================== -->

<section class="hero">

    <div class="rose rose1">
        🌹
    </div>

    <div class="rose rose2">
        🌹
    </div>

    <div class="hero-content">

        <div class="eyebrow">
            Made specially for you
        </div>

        <h1>
            My Baby
        </h1>

        <h2>
            I'm Lucky I Met You. ❤️
        </h2>

        <p class="hero-text">
            Sa dami ng tao sa mundo,
            hindi ko inakala na sa isang simpleng
            pagkikita, makikilala ko ang isang
            YOUNG STUNNA.
            apaka swerte mo talaga diba g. 😭❤️
        </p>

        <a
            href="#our-story"
            class="hero-button"
        >
            🌹 Our Story 🌹
        </a>

    </div>

</section>


<!-- =====================================================
     STORY
===================================================== -->

<section
    class="story-section"
    id="our-story"
>

    <div class="section-head">

        <div class="section-mini">
            Where everything started
        </div>

        <h2>
            Our Little Story 🌹
        </h2>

        <p>
            Hindi ko alam na yung simpleng araw
            sa Alibabag ang magiging simula
            ng story na meron tayo ngayon.
            Angas diba. 😭
        </p>

    </div>


    <div class="timeline">


        <div class="timeline-item">

            <div class="timeline-dot">
                🌸
            </div>

            <div class="timeline-card">

                <small>
                    Chapter 01
                </small>

                <h3>
                    Sa Alibabag Tayo Nagkakilala
                </h3>

                <p>
                    Simple lang dapat ang araw na yon.
                    Hindi ko alam na may makikilala pala
                    akong magiging special sa akin.
                </p>

            </div>

        </div>


        <div class="timeline-item">

            <div class="timeline-dot">
                💗
            </div>

            <div class="timeline-card">

                <small>
                    Chapter 02
                </small>

                <h3>
                    Ikaw Ang Unang Lumapit
                </h3>

                <p>
                    Ang pinaka-cute doon,
                    ikaw mismo ang unang lumapit sa akin.
                    Tapos unang tanong, tropa mo yun si JP,
                    tapos chika about sa ex. HAHAHAHA.
                </p>

            </div>

        </div>


        <div class="timeline-item">

            <div class="timeline-dot">
                💬
            </div>

            <div class="timeline-card">

                <small>
                    Chapter 03
                </small>

                <h3>
                    Tuloy-Tuloy Ang Usapan
                </h3>

                <p>
                    Pagkatapos nun,
                    napansin ko dahan-dahan mo nang
                    hinahawakan kamay ko. 🥹
                </p>

            </div>

        </div>


        <div class="timeline-item">

            <div class="timeline-dot">
                🌹
            </div>

            <div class="timeline-card">

                <small>
                    Chapter 04
                </small>

                <h3>
                    Hanggang Nililigawan Na Kita
                </h3>

                <p>
                    Hanggang sa dumating ako sa point
                    na gusto na kitang ligawan.
                    ❤️
                </p>

            </div>

        </div>


        <div class="timeline-item">

            <div class="timeline-dot">
                🥹
            </div>

            <div class="timeline-card">

                <small>
                    Chapter 05
                </small>

                <h3>
                    I'm Glad I Met You
                </h3>

                <p>
                    Soon na yung ibang story.
                    Wala na akong maisip,
                    dry na utak ko HAHAHAHAHAHA.
                </p>

            </div>

        </div>

    </div>

</section>


<!-- =====================================================
     REASONS
===================================================== -->

<section class="reasons-section">

    <div class="section-head">

        <div class="section-mini">
            Things I love about you
        </div>

        <h2>
            Why You're Special 💗
        </h2>

        <p>
            Hindi lang dahil cute ka.
            Maraming little things about you
            ang naging dahilan kung bakit
            naging special ka sa akin.
        </p>

    </div>


    <div class="reasons-grid">


        <div class="reason">

            <div class="reason-icon">
                🤍
            </div>

            <h3>
                You're Caring
            </h3>

            <p>
                Isa sa pinaka-naappreciate ko sa'yo
                yung pagiging caring mo.
                Ramdam ko yung concern mo,
                at sobrang halaga nun para sa akin.
            </p>

        </div>


        <div class="reason">

            <div class="reason-icon">
                🌷
            </div>

            <h3>
                You're Honest
            </h3>

            <p>
                Gusto ko yung pagiging honest mo.
                Mas gusto kong marinig yung totoong
                nararamdaman mo kaysa sa mga salitang
                hindi naman totoo.
            </p>

        </div>


        <div class="reason">

            <div class="reason-icon">
                🥹
            </div>

            <h3>
                You're Cute
            </h3>

            <p>
                Hindi ko na kailangan pang ipaliwanag.
                Cute ka talaga, kahit wala pang make up.
                Kahit simpleng kilos mo,
                napapangiti mo na ako.
            </p>

        </div>


        <div class="reason">

            <div class="reason-icon">
                🦋
            </div>

            <h3>
                You Give Me Confidence
            </h3>

            <p>
                You make me feel more confident
                about myself.
                Dahil sa'yo,
                mas nakikita ko rin yung worth ko.
            </p>

        </div>


        <div class="reason">

            <div class="reason-icon">
                ✨
            </div>

            <h3>
                Your Unique Attitude
            </h3>

            <p>
                May something sa personality mo
                na hindi ko nakita sa mga taong
                nakilala ko before.
                You're uniquely you, Baby.
            </p>

        </div>


        <div class="reason">

            <div class="reason-icon">
                🌹
            </div>

            <h3>
                You're Different
            </h3>

            <p>
                Hindi kita kino-compare sa past.
                May sarili kang way ng pinaramdam
                na hindi ko pa naranasan dati.
            </p>

        </div>

    </div>

</section>


<!-- =====================================================
     LOVE LETTER
===================================================== -->

<section
    class="letter-section"
    id="letter"
>

    <div class="section-head">

        <div class="section-mini">
            From me, to my Baby
        </div>

        <h2>
            A Letter For You 💌
        </h2>

    </div>


    <div class="letter">

        <h3>
            Dear Baby, 🌹
        </h3>


        <p>
            Baby, kung mababasa mo 'to,
            gusto ko lang sabihin na ginawa ko talaga
            yung little surprise na 'to para sa'yo.
        </p>


        <p>
            Nagsimula lang tayo sa Alibabag.
            Ikaw yung unang lumapit para magtanong
            about sa ultimate crush mo na si JP
            HAHAHAHAHA, tapos tuloy-tuloy tayong nag-usap.
        </p>


        <p>
            Hindi ko naman inakala na yung simpleng
            pagkikita natin mapupunta dito.
            Alam kong medyo OA ako at gumugol ako
            ng oras para lang gawin 'to.
            Gaya ng sabi ko sa'yo,
            basta ikaw, malakas ka. ❤️
        </p>


        <p>
            Habang tumatagal at mas nakikilala kita,
            mas marami akong bagay na naa-appreciate
            sa'yo.
        </p>


        <p>
            I love how caring you are.
            I love how honest you can be.
            And yes, Baby...
            you're really cute. 🥹
        </p>


        <p>
            Pero higit sa lahat,
            gusto ko yung way na binibigyan mo ako
            ng confidence na makita yung sarili ko
            in a better way.
        </p>


        <p>
            May mga times na baka hindi ko nakikita
            yung sarili ko the way you see me,
            pero somehow,
            you make me feel na may worth din ako.
        </p>


        <p>
            At yung attitude mo...
            honestly, may something sa'yo
            na hindi ko nakita sa mga taong
            nakilala ko before.
        </p>


        <p>
            Hindi ko sinasabi na perfect ka.
            Hindi naman kailangan.
            Ang gusto ko ay yung ikaw mismo—
            yung unique mong personality,
            yung way mo magsalita,
            yung little things na ginagawa mo,
            at yung pagiging ikaw.
        </p>


        <p>
            Kaya siguro gusto kitang ligawan.
        </p>


        <p>
            Hindi dahil gusto ko lang magkaroon
            ng girlfriend.
            Gusto kitang makilala pa.
            Gusto kong malaman pa yung mga bagay
            tungkol sa'yo na hindi ko pa alam.
            At gusto kong ipakita sa'yo na sincere
            ako sa ginagawa kong panliligaw.
        </p>


        <p style="
            text-align:center;
            color:#c93468;
            font-weight:700;
            font-size:25px;
        ">
            Baby, you're one of the best
            coincidences that happened to me. 🌹
        </p>


        <p>
            Hindi ko alam kung saan tayo dadalhin
            ng story natin.
            Pero sa ngayon,
            masaya ako na ikaw yung nakilala ko.
        </p>


        <p>
            At kung may isang bagay akong
            siguradong masasabi...
        </p>


        <p style="
            text-align:center;
            color:#c93468;
            font-weight:700;
            font-size:23px;
        ">
            NAPA SWERTE MO TALAGA PROGRAMMING
            NG LILIGAW SAYO.
            SAKIN MOLANG MARARANASAN TO G
            HAHAHAHAHA. ❤️
        </p>


        <div class="signature">
            — 🌹
        </div>

    </div>

</section>


<!-- =====================================================
     OPEN WHEN
===================================================== -->

<section class="open-section">

    <div class="section-head">

        <div class="section-mini">
            Little messages for you
        </div>

        <h2>
            Open When... 💌
        </h2>

        <p>
            Tap one, Baby.
            May maliit akong message para sa'yo. 🌷
        </p>

    </div>


    <div class="open-grid">


        <button
            class="open-card"
            onclick="message(
                '🌸',
                'When You Feel Sad',
                'Baby, kung malungkot ka ngayon, remember na hindi mo kailangang harapin lahat mag-isa. Take a breath, rest if you need to, and remember that you are someone very special to me. ❤️'
            )"
        >

            <span>
                🌧️
            </span>

            When You're Sad

        </button>


        <button
            class="open-card"
            onclick="message(
                '🥺',
                'When You Miss Me',
                'If you miss me, then hello Baby. 👋 Just know that there is someone here who is probably thinking about you too. Consider this your virtual hug. 🤗❤️'
            )"
        >

            <span>
                💭
            </span>

            When You Miss Me

        </button>


        <button
            class="open-card"
            onclick="message(
                '😊',
                'When You Need A Smile',
                'Baby, reminder lang: cute ka, special ka, and you are doing better than you think. Now smile for me. 🌸'
            )"
        >

            <span>
                😊
            </span>

            When You Need A Smile

        </button>


        <button
            class="open-card"
            onclick="message(
                '🦋',
                'When You Doubt Yourself',
                'Please remember how you make me feel. You have this amazing way of making people feel better, including me. So please believe in yourself the way you make me believe in myself. ❤️'
            )"
        >

            <span>
                🦋
            </span>

            When You Doubt Yourself

        </button>


        <button
            class="open-card"
            onclick="message(
                '🌹',
                'When You Think Of Me',
                'Hi Baby. 👋 If you are thinking about me right now, thank you. And if you are smiling while reading this, then mission accomplished. 🥹🌹'
            )"
        >

            <span>
                💗
            </span>

            When You Think Of Me

        </button>


        <button
            class="open-card"
            onclick="message(
                '🌙',
                'Before You Sleep',
                'Goodnight, Baby. 🌙 Rest well, dream beautifully, and wake up tomorrow knowing that someone is very thankful that you exist. ❤️'
            )"
        >

            <span>
                🌙
            </span>

            Before You Sleep

        </button>

    </div>

</section>


<!-- =====================================================
     FINAL
===================================================== -->

<section class="final-section">

    <div
        class="big-heart"
        onclick="finalMessage()"
        role="button"
        aria-label="Final message"
        tabindex="0"
    >
        ❤️
    </div>

    <h2>
        One Last Thing...
    </h2>

    <p>
        Baby, tap the heart.
        <br><br>
        May gusto lang akong sabihin
        bago matapos yung little surprise na 'to. 🌹
    </p>

</section>


<!-- =====================================================
     FOOTER
===================================================== -->

<footer>

    Made by Russel Maramag aka baby mupu 🌹

    <br><br>

    <strong>
        For my Baby,
        the girl who made me feel lucky. ❤️
    </strong>

</footer>

</div>


<!-- =====================================================
     MODAL
===================================================== -->

<div
    class="modal"
    id="modal"
    onclick="closeOutside(event)"
    role="dialog"
    aria-modal="true"
    aria-labelledby="modalTitle"
>

    <div class="modal-box">

        <div
            class="modal-emoji"
            id="modalEmoji"
        >
            💗
        </div>

        <h3 id="modalTitle">
            Hello Baby
        </h3>

        <p id="modalText">
            Message
        </p>

        <button
            class="close"
            onclick="closeModal()"
        >
            Close 💕
        </button>

    </div>

</div>


<!-- =====================================================
     MUSIC BUTTON
===================================================== -->

<button
    class="music-button"
    id="musicButton"
    onclick="musicButton()"
    aria-label="Mute music"
>
    🎵
</button>


<!-- =====================================================
     JAVASCRIPT
===================================================== -->

<script>


/* =====================================================
   SETTINGS
===================================================== */

/*
   IMPORTANT:
   This is only a cute entrance password.
   It is NOT real security because the password
   exists inside the HTML/JavaScript.
*/

const PASSWORD = "10826";


/*
   YouTube video to play.

   Replace this ID if you want another song.
*/

const YOUTUBE_VIDEO_ID =
    "1_fy-sSl6qk";


/*
   Kept here if you later want to convert
   this to full playlist playback.
*/

const YOUTUBE_PLAYLIST_ID =
    "PLz9f2B96GIdIi2piK-LrT94SaucZUCtzQ";


/* =====================================================
   ELEMENTS
===================================================== */

const passwordInput =
    document.getElementById(
        "password"
    );

const unlockButton =
    document.getElementById(
        "unlockButton"
    );

const error =
    document.getElementById(
        "error"
    );


/* =====================================================
   PASSWORD
===================================================== */

function normalizePassword(value){

    return String(value)
        .replace(/[^0-9]/g,"")
        .substring(0,5);
}


function unlock(){

    const entered =
        normalizePassword(
            passwordInput.value
        );


    if(entered === PASSWORD){

        error.innerHTML =
            "Welcome, Baby... 🌹";

        passwordInput.blur();


        /*
           User has interacted with the page,
           so this is the best time to request
           YouTube playback.
        */

        startYouTubeMusic();


        setTimeout(function(){

            const passwordScreen =
                document.getElementById(
                    "passwordScreen"
                );

            const website =
                document.getElementById(
                    "website"
                );

            const musicButtonElement =
                document.getElementById(
                    "musicButton"
                );


            passwordScreen.classList.add(
                "hide"
            );

            website.classList.add(
                "show"
            );

            musicButtonElement.classList.add(
                "visible"
            );


            startPetals();


            setTimeout(function(){

                message(
                    "🌹",
                    "Welcome, Baby",
                    "This little website is for you. Eto yung ilang araw ko nang ginagawa. I want to make all the possible things I can do just to make you feel special, at gusto ko pong iparanas sa'yo yung mga bagay na hindi mo pa nararanasan. Sana magustuhan mo. ❤️"
                );

            },800);

        },500);


    }else{

        error.innerHTML =
            "Hmm... try the special date again, Baby. 🌸";

        passwordInput.value = "";


        /*
           Small delay prevents some mobile browsers
           from behaving awkwardly with the keyboard.
        */

        setTimeout(function(){

            passwordInput.focus();

        },100);


        if(
            navigator.vibrate &&
            !window.matchMedia(
                "(prefers-reduced-motion: reduce)"
            ).matches
        ){

            navigator.vibrate(150);
        }
    }
}


unlockButton.addEventListener(
    "click",
    unlock
);


passwordInput.addEventListener(
    "input",
    function(){

        const cleaned =
            normalizePassword(
                passwordInput.value
            );

        passwordInput.value =
            cleaned;

        error.innerHTML = "";


        /*
           Automatically unlock when
           all five digits have been entered.
        */

        if(cleaned.length === 5){

            setTimeout(function(){

                unlock();

            },120);
        }

    }
);


passwordInput.addEventListener(
    "keydown",
    function(event){

        if(event.key === "Enter"){

            event.preventDefault();

            unlock();
        }

    }
);


/* =====================================================
   YOUTUBE MUSIC
===================================================== */

let youtubePlayer = null;

let youtubeReady = false;

let musicStarted = false;

let musicMuted = false;

let musicStartRequested = false;

let youtubeApiLoading = false;


/* -----------------------------------------------------
   LOAD YOUTUBE API
----------------------------------------------------- */

function loadYouTubeAPI(){

    if(
        window.YT &&
        window.YT.Player
    ){

        createYouTubePlayer();

        return;
    }


    if(youtubeApiLoading){

        return;
    }


    youtubeApiLoading = true;


    window.onYouTubeIframeAPIReady =
        function(){

            youtubeApiLoading = false;

            createYouTubePlayer();

        };


    const existingScript =
        document.querySelector(
            'script[src*="youtube.com/iframe_api"]'
        );


    if(existingScript){

        return;
    }


    const script =
        document.createElement(
            "script"
        );


    script.src =
        "https://www.youtube.com/iframe_api";

    script.async = true;


    script.onerror =
        function(){

            youtubeApiLoading = false;

            console.warn(
                "Unable to load YouTube API."
            );

        };


    document.head.appendChild(
        script
    );
}


/* -----------------------------------------------------
   CREATE PLAYER
----------------------------------------------------- */

function createYouTubePlayer(){

    if(youtubePlayer){

        return;
    }


    if(
        !window.YT ||
        !YT.Player
    ){

        return;
    }


    youtubePlayer =
        new YT.Player(
            "youtubeMusic",
            {

                width:"1",
                height:"1",

                videoId:
                    YOUTUBE_VIDEO_ID,

                playerVars:{

                    autoplay:0,

                    controls:0,

                    disablekb:1,

                    fs:0,

                    playsinline:1,

                    rel:0,

                    modestbranding:1,

                    loop:1,

                    playlist:
                        YOUTUBE_VIDEO_ID,

                    origin:
                        window.location.origin
                },

                events:{

                    onReady:
                        onYouTubeReady,

                    onStateChange:
                        onYouTubeStateChange,

                    onError:
                        onYouTubeError
                }

            }
        );
}


/* -----------------------------------------------------
   READY
----------------------------------------------------- */

function onYouTubeReady(event){

    youtubeReady = true;


    try{

        event.target.setVolume(
            55
        );

    }catch(e){

        console.warn(
            "YouTube setup warning:",
            e
        );
    }


    updateMusicButton();


    /*
       If the user already unlocked
       the website, start music now.
    */

    if(musicStartRequested){

        actuallyStartMusic();
    }
}


/* -----------------------------------------------------
   REQUEST MUSIC
----------------------------------------------------- */

function startYouTubeMusic(){

    musicStartRequested = true;

    musicMuted = false;


    if(!youtubePlayer){

        loadYouTubeAPI();

        return;
    }


    if(!youtubeReady){

        return;
    }


    actuallyStartMusic();
}


/* -----------------------------------------------------
   ACTUALLY PLAY MUSIC
----------------------------------------------------- */

function actuallyStartMusic(){

    if(
        !youtubePlayer ||
        !youtubeReady
    ){

        return;
    }


    try{

        youtubePlayer.unMute();

        youtubePlayer.setVolume(
            55
        );

        youtubePlayer.playVideo();

        musicStarted = true;

        musicMuted = false;

        updateMusicButton();

    }catch(error){

        console.warn(
            "YouTube playback error:",
            error
        );
    }
}


/* -----------------------------------------------------
   YOUTUBE STATE
----------------------------------------------------- */

function onYouTubeStateChange(event){

    if(
        !window.YT ||
        !YT.PlayerState
    ){

        return;
    }


    if(
        event.data ===
        YT.PlayerState.PLAYING
    ){

        musicStarted = true;
    }


    if(
        event.data ===
        YT.PlayerState.ENDED
    ){

        try{

            youtubePlayer.playVideo();

        }catch(e){}
    }


    updateMusicButton();
}


/* -----------------------------------------------------
   YOUTUBE ERROR
----------------------------------------------------- */

function onYouTubeError(event){

    console.warn(
        "YouTube player error:",
        event.data
    );

    musicStarted = false;

    updateMusicButton();
}


/* =====================================================
   MUSIC BUTTON
===================================================== */

function musicButton(){

    if(
        !youtubePlayer ||
        !youtubeReady
    ){

        startYouTubeMusic();

        return;
    }


    try{

        if(musicMuted){

            musicMuted = false;

            youtubePlayer.unMute();

            youtubePlayer.setVolume(
                55
            );

            youtubePlayer.playVideo();

            musicStarted = true;

        }else{

            musicMuted = true;

            youtubePlayer.mute();

        }


        updateMusicButton();

    }catch(error){

        console.warn(
            "Music button error:",
            error
        );
    }
}


/* =====================================================
   MUSIC BUTTON UI
===================================================== */

function updateMusicButton(){

    const button =
        document.getElementById(
            "musicButton"
        );


    if(!button){

        return;
    }


    if(musicMuted){

        button.innerHTML =
            "🔇";

        button.classList.add(
            "muted"
        );

        button.setAttribute(
            "aria-label",
            "Unmute music"
        );

        button.title =
            "Unmute background music";

    }else{

        button.innerHTML =
            "🎵";

        button.classList.remove(
            "muted"
        );

        button.setAttribute(
            "aria-label",
            "Mute music"
        );

        button.title =
            "Mute background music";
    }
}


/* =====================================================
   SCROLL
===================================================== */

function scrollToId(id){

    const element =
        document.getElementById(
            id
        );


    if(element){

        element.scrollIntoView({

            behavior:"smooth",

            block:"start"

        });
    }
}


/* =====================================================
   PETALS
===================================================== */

let petalsStarted = false;

let petalInterval = null;


const MAX_PETALS =
    window.innerWidth <= 600
        ? 12
        : 20;


function createPetal(){

    const container =
        document.getElementById(
            "petals"
        );


    if(!container){

        return;
    }


    if(
        container.children.length >=
        MAX_PETALS
    ){

        return;
    }


    if(
        window.matchMedia(
            "(prefers-reduced-motion: reduce)"
        ).matches
    ){

        return;
    }


    const petal =
        document.createElement(
            "div"
        );


    petal.className =
        "petal";


    const flowers = [

        "🌹",
        "🌸",
        "💗",
        "♡",
        "✿"

    ];


    petal.textContent =
        flowers[
            Math.floor(
                Math.random() *
                flowers.length
            )
        ];


    petal.style.left =
        Math.random() *
        100 +
        "vw";


    petal.style.fontSize =
        12 +
        Math.random() *
        16 +
        "px";


    petal.style.animationDuration =
        6 +
        Math.random() *
        5 +
        "s";


    petal.style.animationDelay =
        Math.random() *
        1.5 +
        "s";


    container.appendChild(
        petal
    );


    setTimeout(function(){

        petal.remove();

    },12000);
}


function startPetals(){

    if(petalsStarted){

        return;
    }


    petalsStarted = true;


    /*
       Initial petals.
    */

    for(
        let i = 0;
        i < 4;
        i++
    ){

        setTimeout(
            createPetal,
            i * 300
        );
    }


    /*
       Less work on mobile.
    */

    const interval =
        window.innerWidth <= 600
            ? 1200
            : 800;


    petalInterval =
        setInterval(
            createPetal,
            interval
        );
}


/* =====================================================
   TOUCH HEART
===================================================== */

let lastHeartTime = 0;


document.addEventListener(
    "pointerdown",
    function(event){

        const now =
            Date.now();


        /*
           Prevent too many hearts.
        */

        if(
            now -
            lastHeartTime <
            180
        ){

            return;
        }


        lastHeartTime =
            now;


        if(
            event.target.closest(
                "button,input,a,.modal-box"
            )
        ){

            return;
        }


        if(
            window.matchMedia(
                "(prefers-reduced-motion: reduce)"
            ).matches
        ){

            return;
        }


        const heart =
            document.createElement(
                "div"
            );


        heart.className =
            "touch-heart";


        const hearts = [

            "💗",
            "💕",
            "🌸",
            "♡"

        ];


        heart.textContent =
            hearts[
                Math.floor(
                    Math.random() *
                    hearts.length
                )
            ];


        heart.style.left =
            event.clientX +
            "px";


        heart.style.top =
            event.clientY +
            "px";


        document.body.appendChild(
            heart
        );


        setTimeout(function(){

            heart.remove();

        },1000);

    },
    {
        passive:true
    }
);


/* =====================================================
   MODAL
===================================================== */

function message(
    emoji,
    title,
    text
){

    document.body.classList.add(
        "modal-open"
    );


    document
        .getElementById(
            "modalEmoji"
        )
        .textContent =
            emoji;


    document
        .getElementById(
            "modalTitle"
        )
        .textContent =
            title;


    document
        .getElementById(
            "modalText"
        )
        .textContent =
            text;


    document
        .getElementById(
            "modal"
        )
        .classList
        .add("show");
}


function closeModal(){

    const modal =
        document.getElementById(
            "modal"
        );


    modal.classList.remove(
        "show"
    );


    document.body.classList.remove(
        "modal-open"
    );
}


function closeOutside(event){

    if(
        event.target.id ===
        "modal"
    ){

        closeModal();
    }
}


/* =====================================================
   MODAL KEYBOARD
===================================================== */

document.addEventListener(
    "keydown",
    function(event){

        if(
            event.key ===
            "Escape"
        ){

            closeModal();
        }

    }
);


/* =====================================================
   MODAL TOUCH PROTECTION
===================================================== */

document.addEventListener(
    "touchmove",
    function(event){

        const modal =
            document.getElementById(
                "modal"
            );


        if(
            modal.classList.contains(
                "show"
            ) &&
            !event.target.closest(
                ".modal-box"
            )
        ){

            event.preventDefault();
        }

    },
    {
        passive:false
    }
);


/* =====================================================
   FINAL MESSAGE
===================================================== */

function finalMessage(){

    message(
        "❤️",
        "My Final Message",
        "Baby, I don't know exactly where our story will lead us, but I'm happy that it started in Alibabag. You approached me, we kept talking, and somehow I found myself wanting to court you. I like you for who you are — caring, honest, cute, confident, and uniquely you. Thank you for giving me a reason to see something good in myself too. I'm really lucky I met you. 🌹❤️"
    );


    celebration();
}


/* =====================================================
   CELEBRATION
===================================================== */

function celebration(){

    if(
        window.matchMedia(
            "(prefers-reduced-motion: reduce)"
        ).matches
    ){

        return;
    }


    for(
        let i = 0;
        i < 30;
        i++
    ){

        setTimeout(function(){

            const heart =
                document.createElement(
                    "div"
                );


            heart.className =
                "touch-heart";


            const things = [

                "💗",
                "💕",
                "🌹",
                "✨",
                "🌸"

            ];


            heart.textContent =
                things[
                    Math.floor(
                        Math.random() *
                        things.length
                    )
                ];


            heart.style.left =
                Math.random() *
                window.innerWidth +
                "px";


            heart.style.top =
                window.innerHeight -
                40 +
                "px";


            document.body.appendChild(
                heart
            );


            setTimeout(function(){

                heart.remove();

            },1000);

        },i * 70);
    }
}


/* =====================================================
   FINAL HEART KEYBOARD SUPPORT
===================================================== */

const finalHeart =
    document.querySelector(
        ".big-heart"
    );


if(finalHeart){

    finalHeart.addEventListener(
        "keydown",
        function(event){

            if(
                event.key === "Enter" ||
                event.key === " "
            ){

                event.preventDefault();

                finalMessage();
            }

        }
    );
}


/* =====================================================
   INITIALIZE
===================================================== */

updateMusicButton();


/*
   Preload the YouTube API quietly.

   Actual playback is still requested only after
   the user successfully unlocks the website.
*/

loadYouTubeAPI();


</script>

</body>
</html>
