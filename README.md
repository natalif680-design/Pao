[paodequeijo.html](https://github.com/user-attachments/files/25806142/paodequeijo.html)
<!DOCTYPE html>
<html lang="pt-br">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>AETHERFALL</title>

<style>
*{ margin:0; padding:0; box-sizing:border-box; font-family:'Segoe UI', sans-serif; }
html{ scroll-behavior:smooth; }
body{ background:#0d061a; color:white; overflow-x:hidden; }

/* Fundo animado */
body::before{
    content:"";
    position:fixed;
    inset:0;
    width:200%;
    height:200%;
    background:linear-gradient(45deg,#3b0764,#6d28d9,#9333ea,#4c1d95);
    background-size:400% 400%;
    animation:gradient 12s ease infinite;
    z-index:-1;
}
@keyframes gradient{
    0%{background-position:0% 50%;}
    50%{background-position:100% 50%;}
    100%{background-position:0% 50%;}
}

/* Navbar */
nav{
    position:fixed;
    width:100%;
    padding:20px 50px;
    display:flex;
    justify-content:space-between;
    align-items:center;
    background:rgba(15, 5, 30, 0.6);
    backdrop-filter:blur(12px);
    z-index:1000;
}
nav h2{ color:#c084fc; letter-spacing:2px; }
nav ul{ list-style:none; display:flex; gap:30px; }
nav a{ text-decoration:none; color:white; transition:0.3s; font-weight:500; }
nav a:hover{ color:#c084fc; }

/* Hero */
.hero{
    height:100vh;
    display:flex;
    flex-direction:column;
    justify-content:center;
    align-items:center;
    text-align:center;
    padding:20px;
    position:relative;
}
.hero h1{ font-size:3.5rem; margin-bottom:20px; animation:fadeIn 1.5s ease; }
.hero p{ max-width:600px; opacity:0.9; margin-bottom:30px; }

.btn{
    padding:15px 40px;
    border:none;
    border-radius:30px;
    background:#a855f7;
    color:white;
    font-weight:bold;
    cursor:pointer;
    transition:0.3s;
    box-shadow:0 0 20px #a855f7;
    position:relative;
    overflow:hidden;
    text-decoration:none;
    display:inline-block;
}
.btn:hover{
    transform:scale(1.05);
    box-shadow:0 0 40px #c084fc;
}

/* Cards */
.section{ padding:100px 50px; text-align:center; }
.section h2{ font-size:2rem; margin-bottom:20px; }
.cards{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
    gap:30px;
    margin-top:50px;
}
.card{
    background:rgba(255,255,255,0.05);
    padding:40px;
    border-radius:20px;
    backdrop-filter:blur(15px);
    transition:0.3s;
    border:1px solid rgba(192,132,252,0.2);
}
.card:hover{
    transform:translateY(-10px) scale(1.03);
    box-shadow:0 0 40px #9333ea;
}

/* Footer */
footer{
    padding:40px;
    text-align:center;
    background:rgba(15,5,30,0.7);
    margin-top:50px;
    font-size:14px;
}

/* Animação FadeIn */
@keyframes fadeIn{
    from{opacity:0; transform:translateY(-20px);}
    to{opacity:1; transform:translateY(0);}
}

/* Scroll reveal */
.reveal{
    opacity:0;
    transform:translateY(60px);
    transition:all 0.8s ease;
}
.reveal.active{
    opacity:1;
    transform:translateY(0);
}

/* HUD Gamer Roxa */
.hud{
    position:fixed;
    right:20px;
    top:50%;
    transform:translateY(-50%);
    display:flex;
    flex-direction:column;
    gap:20px;
    z-index:999;
}
.hud a{
    width:15px;
    height:15px;
    background:#6d28d9;
    border-radius:50%;
    box-shadow:0 0 15px #9333ea;
    transition:0.3s;
}
.hud a:hover{
    transform:scale(1.3);
    box-shadow:0 0 25px #c084fc;
}

/* Responsivo */
@media(max-width:768px){
    nav{ padding:20px; }
    nav ul{ gap:15px; font-size:14px; }
    .hero h1{ font-size:2.5rem; }
    .section{ padding:80px 20px; }
}
</style>
</head>

<body>

<nav>
    <h2></h2>
    <ul>
        <li><a href="#hero">Início</a></li>
        <li><a href="#servicos">Recursos</a></li>
        <li><a href="#sobre">Sobre</a></li>
        <li><a href="#contato">Discord</a></li>
    </ul>
</nav>

<!-- HUD lateral -->
<div class="hud">
    <a href="#hero"></a>
    <a href="#servicos"></a>
    <a href="#sobre"></a>
    <a href="#contato"></a>
</div>

<div class="hero" id="hero">
    <h1>Aetherfall - O melhor servidor de todos!</h1>
    <p>Um servidor focado em diversão</p>
    <div style="display:flex; gap:20px; flex-wrap:wrap; justify-conten/t:center;">
        <a href="#servicos" class="btn">Explorar</a>
        <a href="#contato" class="btn" style="background:#9333ea;">Discord</a>
    </div>
</div>

<section class="section reveal" id="servicos">
    <h2>Recursos</h2>
    <div class="cards">
        <div class="card reveal">
            <h3>AETHERFALL !!!!</h3>
            <p>Entre agora mesmo</p>
        </div>
        <div class="card reveal">
            <h3>Alta qualidade.</h3>
            <p>Servidor de alta qualidade.</p>
        </div>
        <div class="card reveal">
            <h3>Experiência Premium</h3>
            <p>Foco total na melhor jogabilidade.</p>
        </div>
    </div>
</section>

<section class="section reveal" id="sobre">
    <h2>Sobre o Aetherfall</h2>
    <p>O Artherfall foi criado para divertir players e criar novas lembraças.</p>
</section>

<section class="section reveal" id="contato">
    <h2>Discord</h2>
    <p>Entre em nosso Discord e se divirta !!!</p>
    <br>
    <a href="https://discord.gg/n65RzMrQ" target="_blank" class="btn">Entrar no Discord</a>
</section>

<footer>
    © 2026 — O MELHOR SERVIDOR DE TODOS !!!
</footer>

<script>
// Scroll Reveal
function revealOnScroll(){
    const reveals = document.querySelectorAll(".reveal");
    reveals.forEach((element)=>{
        const windowHeight = window.innerHeight;
        const revealTop = element.getBoundingClientRect().top;
        const revealPoint = 100;
        if(revealTop < windowHeight - revealPoint){
            element.classList.add("active");
        }
    });
}

window.addEventListener("scroll", revealOnScroll);
window.addEventListener("load", revealOnScroll);
</script>

</body>
</html>
