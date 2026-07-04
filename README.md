<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Foji Gym & Fitness — Building The Best Self Of Your Life</title>
<meta name="description" content="Foji Gym & Fitness — weight training, yoga, zumba, crossfit. Join now.">

<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Anton&family=Bebas+Neue&family=Inter:wght@400;500;600;700;800&family=JetBrains+Mono:wght@500;700&display=swap" rel="stylesheet">

<style>
/* ============ TOKENS ============ */
:root{
  --black: #0a0a0b;
  --black-2: #121214;
  --steel: #1c1d20;
  --steel-2: #26272b;
  --line: #313236;
  --lime: #c6ff3d;
  --lime-dim: #9fd627;
  --orange: #ff5722;
  --white: #f5f5f2;
  --grey: #9a9a9f;
  --grey-dim: #6b6b70;
  --success: #3ddc84;

  --display: 'Anton', 'Bebas Neue', sans-serif;
  --body: 'Inter', sans-serif;
  --mono: 'JetBrains Mono', monospace;

  --container: 1180px;
  --radius: 14px;
}

*{margin:0;padding:0;box-sizing:border-box;}
html{scroll-behavior:smooth;}
@media (prefers-reduced-motion: reduce){
  html{scroll-behavior:auto;}
  *{animation-duration:0.01ms !important; animation-iteration-count:1 !important; transition-duration:0.01ms !important;}
}

body{
  background:var(--black);
  color:var(--white);
  font-family:var(--body);
  line-height:1.6;
  overflow-x:hidden;
  -webkit-font-smoothing:antialiased;
}

img{max-width:100%;display:block;}
a{color:inherit;text-decoration:none;}
button{font-family:inherit;cursor:pointer;border:none;}
ul{list-style:none;}

:focus-visible{
  outline:3px solid var(--lime);
  outline-offset:3px;
}

.wrap{
  max-width:var(--container);
  margin:0 auto;
  padding:0 24px;
}

.eyebrow{
  font-family:var(--mono);
  font-size:13px;
  letter-spacing:0.14em;
  text-transform:uppercase;
  color:var(--lime);
  display:flex;
  align-items:center;
  gap:10px;
  margin-bottom:16px;
  font-weight:700;
}
.eyebrow::before{
  content:'';
  width:24px;
  height:2px;
  background:var(--lime);
  display:inline-block;
}

.section-title{
  font-family:var(--display);
  font-size:clamp(32px, 5.5vw, 58px);
  line-height:1.02;
  letter-spacing:0.01em;
  text-transform:uppercase;
  margin-bottom:18px;
}

.section-sub{
  color:var(--grey);
  font-size:17px;
  max-width:560px;
  margin-bottom:48px;
}

.section{
  padding:110px 0;
  position:relative;
}

.btn{
  display:inline-flex;
  align-items:center;
  justify-content:center;
  gap:10px;
  padding:17px 34px;
  font-family:var(--mono);
  font-weight:700;
  font-size:14px;
  letter-spacing:0.06em;
  text-transform:uppercase;
  border-radius:999px;
  transition:transform 0.25s cubic-bezier(.2,.9,.3,1), box-shadow 0.25s ease, background 0.25s ease;
  white-space:nowrap;
}
.btn-primary{
  background:var(--lime);
  color:var(--black);
  box-shadow:0 0 0 0 rgba(198,255,61,0.5);
}
.btn-primary:hover{
  transform:translateY(-3px);
  box-shadow:0 14px 34px -10px rgba(198,255,61,0.55);
}
.btn-outline{
  background:transparent;
  color:var(--white);
  border:2px solid var(--line);
}
.btn-outline:hover{
  border-color:var(--lime);
  color:var(--lime);
  transform:translateY(-3px);
}

.reveal{
  opacity:0;
  transform:translateY(28px);
  transition:opacity 0.7s cubic-bezier(.2,.7,.2,1), transform 0.7s cubic-bezier(.2,.7,.2,1);
}
.reveal.in{
  opacity:1;
  transform:translateY(0);
}

/* ============ NAV ============ */
.nav{
  position:fixed;
  top:0; left:0; right:0;
  z-index:200;
  padding:18px 0;
  transition:background 0.3s ease, padding 0.3s ease, border-color 0.3s ease;
  border-bottom:1px solid transparent;
}
.nav.scrolled{
  background:rgba(10,10,11,0.88);
  backdrop-filter:blur(14px);
  padding:12px 0;
  border-bottom:1px solid var(--line);
}
.nav .wrap{
  display:flex;
  align-items:center;
  justify-content:space-between;
}
.nav-logo{
  font-family:var(--display);
  font-size:22px;
  letter-spacing:0.02em;
  display:flex;
  align-items:center;
  gap:8px;
  text-transform:uppercase;
}
.nav-logo .bicep-mini{
  width:26px; height:26px;
  color:var(--lime);
}
.nav-links{
  display:flex;
  gap:34px;
  align-items:center;
}
.nav-links a{
  font-family:var(--mono);
  font-size:13px;
  text-transform:uppercase;
  letter-spacing:0.05em;
  color:var(--grey);
  transition:color 0.2s ease;
  position:relative;
}
.nav-links a:hover{color:var(--white);}
.nav-links a::after{
  content:'';
  position:absolute;
  bottom:-6px; left:0;
  width:0; height:2px;
  background:var(--lime);
  transition:width 0.25s ease;
}
.nav-links a:hover::after{width:100%;}
.nav-cta{display:none;}
@media(min-width:1000px){.nav-cta{display:inline-flex;}}

.burger{
  display:flex;
  flex-direction:column;
  gap:5px;
  width:30px;
  background:none;
  padding:4px;
}
.burger span{
  height:2px; width:100%;
  background:var(--white);
  border-radius:2px;
  transition:transform 0.3s ease, opacity 0.3s ease;
}
.burger.open span:nth-child(1){transform:translateY(7px) rotate(45deg);}
.burger.open span:nth-child(2){opacity:0;}
.burger.open span:nth-child(3){transform:translateY(-7px) rotate(-45deg);}

@media(min-width:1000px){.burger{display:none;}}
@media(max-width:999px){.nav-links{display:none;}}

.mobile-menu{
  position:fixed;
  top:0; right:0;
  height:100vh;
  width:min(78vw, 320px);
  background:var(--black-2);
  border-left:1px solid var(--line);
  z-index:199;
  padding:100px 32px 40px;
  display:flex;
  flex-direction:column;
  gap:26px;
  transform:translateX(100%);
  transition:transform 0.35s cubic-bezier(.2,.8,.2,1);
}
.mobile-menu.open{transform:translateX(0);}
.mobile-menu a{
  font-family:var(--display);
  font-size:26px;
  text-transform:uppercase;
  color:var(--white);
}
.menu-backdrop{
  position:fixed; inset:0;
  background:rgba(0,0,0,0.6);
  z-index:198;
  opacity:0;
  pointer-events:none;
  transition:opacity 0.3s ease;
}
.menu-backdrop.open{opacity:1;pointer-events:auto;}

/* ============ HERO ============ */
.hero{
  min-height:100svh;
  display:flex;
  align-items:center;
  position:relative;
  padding:140px 0 80px;
  background:
    radial-gradient(ellipse 60% 50% at 80% 20%, rgba(198,255,61,0.10), transparent 60%),
    radial-gradient(ellipse 50% 40% at 10% 80%, rgba(255,87,34,0.10), transparent 60%),
    var(--black);
  overflow:hidden;
}
.hero-bg-lines{
  position:absolute; inset:0;
  background-image: repeating-linear-gradient(115deg, rgba(255,255,255,0.025) 0px, rgba(255,255,255,0.025) 1px, transparent 1px, transparent 90px);
  pointer-events:none;
}
.hero-grid{
  display:grid;
  grid-template-columns:1fr;
  gap:50px;
  align-items:center;
  position:relative;
  z-index:2;
}
@media(min-width:960px){
  .hero-grid{grid-template-columns:1.05fr 0.95fr;}
}

.hero-eyebrow{
  font-family:var(--mono);
  font-size:13px;
  color:var(--orange);
  text-transform:uppercase;
  letter-spacing:0.14em;
  font-weight:700;
  margin-bottom:22px;
  display:inline-flex;
  align-items:center;
  gap:10px;
  padding:8px 16px;
  border:1px solid rgba(255,87,34,0.4);
  border-radius:999px;
  background:rgba(255,87,34,0.08);
}
.hero-eyebrow .dot{
  width:7px;height:7px;border-radius:50%;
  background:var(--orange);
  box-shadow:0 0 10px var(--orange);
  animation:pulse-dot 1.6s infinite;
}
@keyframes pulse-dot{0%,100%{opacity:1;}50%{opacity:0.3;}}

/* THE LOGO LOCKUP: F + bicep + OJI */
.logo-lockup{
  display:flex;
  align-items:center;
  flex-wrap:wrap;
  gap:0;
  font-family:var(--display);
  font-size:clamp(64px, 11vw, 128px);
  line-height:0.85;
  text-transform:uppercase;
  letter-spacing:-0.01em;
  color:var(--white);
  margin-bottom:8px;
}
.logo-lockup .letter{
  color:var(--white);
}
.logo-lockup .bicep-wrap{
  display:inline-flex;
  align-items:center;
  justify-content:center;
  width:clamp(58px, 9.5vw, 118px);
  height:clamp(58px, 9.5vw, 118px);
  margin:0 clamp(2px,0.8vw,10px);
  position:relative;
}
.logo-lockup svg{
  width:100%;
  height:100%;
  color:var(--lime);
  filter:drop-shadow(0 0 18px rgba(198,255,61,0.55));
}
.gym-subname{
  font-family:var(--display);
  font-size:clamp(22px, 3.2vw, 34px);
  letter-spacing:0.08em;
  text-transform:uppercase;
  color:var(--lime);
  margin-bottom:26px;
}
.gym-subname span{color:var(--orange);}

.hero-tagline{
  font-size:clamp(17px, 2vw, 20px);
  color:var(--grey);
  max-width:480px;
  margin-bottom:38px;
}

.hero-actions{
  display:flex;
  gap:16px;
  flex-wrap:wrap;
  margin-bottom:46px;
}

.hero-stats{
  display:flex;
  gap:34px;
  flex-wrap:wrap;
}
.hero-stat b{
  display:block;
  font-family:var(--display);
  font-size:34px;
  color:var(--white);
}
.hero-stat span{
  font-family:var(--mono);
  font-size:12px;
  text-transform:uppercase;
  letter-spacing:0.06em;
  color:var(--grey-dim);
}

.hero-visual{
  position:relative;
  display:flex;
  align-items:center;
  justify-content:center;
}
.hero-visual-frame{
  position:relative;
  width:100%;
  max-width:420px;
  aspect-ratio:4/5;
  border-radius:24px;
  overflow:hidden;
  border:1px solid var(--line);
  background:linear-gradient(160deg, var(--steel), var(--black-2));
}
.hero-visual-frame svg{width:100%;height:100%;}
.hero-badge{
  position:absolute;
  bottom:22px; left:22px; right:22px;
  background:rgba(10,10,11,0.75);
  backdrop-filter:blur(10px);
  border:1px solid var(--line);
  border-radius:14px;
  padding:16px 18px;
  display:flex;
  align-items:center;
  gap:14px;
}
.hero-badge .pulse-ring{
  width:12px;height:12px;border-radius:50%;
  background:var(--lime);
  box-shadow:0 0 0 0 rgba(198,255,61,0.6);
  animation:ring 2s infinite;
  flex-shrink:0;
}
@keyframes ring{
  0%{box-shadow:0 0 0 0 rgba(198,255,61,0.5);}
  70%{box-shadow:0 0 0 14px rgba(198,255,61,0);}
  100%{box-shadow:0 0 0 0 rgba(198,255,61,0);}
}
.hero-badge strong{display:block;font-size:14px;}
.hero-badge span{font-size:12px;color:var(--grey);}

/* ============ MARQUEE ============ */
.marquee-band{
  background:var(--lime);
  color:var(--black);
  padding:14px 0;
  overflow:hidden;
  white-space:nowrap;
}
.marquee-track{
  display:inline-flex;
  animation:scroll-marquee 22s linear infinite;
}
.marquee-track span{
  font-family:var(--display);
  font-size:20px;
  text-transform:uppercase;
  letter-spacing:0.04em;
  padding:0 28px;
  display:inline-flex;
  align-items:center;
  gap:28px;
}
.marquee-track span::after{content:'◆'; font-size:12px;}
@keyframes scroll-marquee{
  0%{transform:translateX(0);}
  100%{transform:translateX(-50%);}
}

/* ============ ABOUT ============ */
.about{background:var(--black);}
.about-grid{
  display:grid;
  grid-template-columns:1fr;
  gap:60px;
  align-items:start;
}
@media(min-width:900px){
  .about-grid{grid-template-columns:0.9fr 1.1fr;}
}
.about-visual{
  position:relative;
  border-radius:var(--radius);
  overflow:hidden;
  border:1px solid var(--line);
  aspect-ratio:1/1;
  background:linear-gradient(150deg, var(--steel-2), var(--black-2));
}
.about-visual svg{width:100%;height:100%;}
.mission-quote{
  font-family:var(--display);
  font-size:clamp(24px,3vw,34px);
  line-height:1.2;
  text-transform:uppercase;
  color:var(--white);
  margin:26px 0 28px;
  padding-left:22px;
  border-left:4px solid var(--lime);
}
.mission-quote span{color:var(--lime);}
.about-copy p{
  color:var(--grey);
  margin-bottom:16px;
  font-size:16px;
  max-width:540px;
}
.about-points{
  display:grid;
  grid-template-columns:1fr 1fr;
  gap:20px;
  margin-top:32px;
}
.about-point{
  padding:20px;
  background:var(--steel);
  border:1px solid var(--line);
  border-radius:12px;
  transition:transform 0.25s ease, border-color 0.25s ease;
}
.about-point:hover{transform:translateY(-4px); border-color:var(--lime);}
.about-point b{
  display:block;
  font-family:var(--display);
  font-size:26px;
  color:var(--lime);
  margin-bottom:4px;
}
.about-point span{font-size:13px; color:var(--grey);}

/* ============ PROGRAMS ============ */
.programs{background:var(--black-2);}
.program-grid{
  display:grid;
  grid-template-columns:1fr;
  gap:22px;
}
@media(min-width:700px){.program-grid{grid-template-columns:1fr 1fr;}}
@media(min-width:1100px){.program-grid{grid-template-columns:repeat(4,1fr);}}

.program-card{
  background:var(--steel);
  border:1px solid var(--line);
  border-radius:var(--radius);
  padding:30px 26px;
  position:relative;
  overflow:hidden;
  transition:transform 0.3s cubic-bezier(.2,.8,.2,1), border-color 0.3s ease;
}
.program-card::before{
  content:'';
  position:absolute;
  top:0; left:0; right:0; height:3px;
  background:var(--accent, var(--lime));
  transform:scaleX(0);
  transform-origin:left;
  transition:transform 0.35s ease;
}
.program-card:hover{transform:translateY(-8px); border-color:var(--accent, var(--lime));}
.program-card:hover::before{transform:scaleX(1);}
.program-icon{
  width:52px; height:52px;
  border-radius:12px;
  background:color-mix(in srgb, var(--accent, var(--lime)) 15%, transparent);
  display:flex; align-items:center; justify-content:center;
  margin-bottom:22px;
  color:var(--accent, var(--lime));
}
.program-icon svg{width:26px;height:26px;}
.program-card h3{
  font-family:var(--display);
  font-size:22px;
  text-transform:uppercase;
  margin-bottom:10px;
  letter-spacing:0.01em;
}
.program-card p{
  color:var(--grey);
  font-size:14.5px;
  margin-bottom:18px;
}
.program-meta{
  display:flex;
  justify-content:space-between;
  font-family:var(--mono);
  font-size:11.5px;
  text-transform:uppercase;
  color:var(--grey-dim);
  border-top:1px solid var(--line);
  padding-top:16px;
}

/* ============ PRICING ============ */
.pricing{background:var(--black);}
.toggle-row{
  display:flex;
  align-items:center;
  justify-content:center;
  gap:16px;
  margin-bottom:56px;
  flex-wrap:wrap;
}
.toggle-label{
  font-family:var(--mono);
  font-size:14px;
  text-transform:uppercase;
  letter-spacing:0.05em;
  color:var(--grey);
  transition:color 0.2s ease;
}
.toggle-label.active{color:var(--white);font-weight:700;}
.switch{
  width:60px; height:32px;
  background:var(--steel-2);
  border:1px solid var(--line);
  border-radius:999px;
  position:relative;
  padding:3px;
}
.switch-knob{
  width:24px; height:24px;
  border-radius:50%;
  background:var(--lime);
  transition:transform 0.3s cubic-bezier(.3,1.3,.5,1);
}
.switch.year .switch-knob{transform:translateX(28px);}
.save-badge{
  font-family:var(--mono);
  font-size:11.5px;
  font-weight:700;
  text-transform:uppercase;
  background:var(--orange);
  color:var(--black);
  padding:5px 11px;
  border-radius:999px;
  letter-spacing:0.03em;
}

.pricing-grid{
  display:grid;
  grid-template-columns:1fr;
  gap:22px;
}
@media(min-width:860px){.pricing-grid{grid-template-columns:repeat(3,1fr);}}

.price-card{
  background:var(--steel);
  border:1px solid var(--line);
  border-radius:18px;
  padding:36px 30px;
  position:relative;
  transition:transform 0.3s ease, border-color 0.3s ease;
}
.price-card:hover{transform:translateY(-6px);}
.price-card.featured{
  border-color:var(--lime);
  background:linear-gradient(160deg, rgba(198,255,61,0.06), var(--steel) 40%);
}
.featured-tag{
  position:absolute; top:-13px; left:30px;
  background:var(--lime);
  color:var(--black);
  font-family:var(--mono);
  font-size:11px;
  font-weight:700;
  text-transform:uppercase;
  letter-spacing:0.05em;
  padding:6px 14px;
  border-radius:999px;
}
.plan-name{
  font-family:var(--mono);
  font-size:13px;
  text-transform:uppercase;
  letter-spacing:0.08em;
  color:var(--grey);
  margin-bottom:18px;
}
.plan-price{
  display:flex;
  align-items:baseline;
  gap:6px;
  margin-bottom:6px;
}
.plan-price .curr{font-size:22px; color:var(--grey);}
.plan-price .amount{
  font-family:var(--display);
  font-size:52px;
  color:var(--white);
}
.plan-price .per{font-size:14px; color:var(--grey-dim);}
.plan-old-price{
  font-size:13px;
  color:var(--grey-dim);
  text-decoration:line-through;
  margin-bottom:24px;
}
.plan-features{margin:24px 0 28px;}
.plan-features li{
  display:flex;
  align-items:center;
  gap:10px;
  font-size:14px;
  color:var(--grey);
  padding:9px 0;
  border-bottom:1px solid var(--line);
}
.plan-features li svg{width:16px;height:16px;color:var(--lime); flex-shrink:0;}
.plan-features li.no svg{color:var(--grey-dim);}
.plan-features li.no{color:var(--grey-dim);}
.price-card .btn{width:100%;}

/* comparison table */
.compare-wrap{
  margin-top:64px;
  overflow-x:auto;
  border:1px solid var(--line);
  border-radius:14px;
}
table.compare{
  width:100%;
  border-collapse:collapse;
  min-width:600px;
}
table.compare th, table.compare td{
  padding:16px 20px;
  text-align:center;
  border-bottom:1px solid var(--line);
  font-size:14px;
}
table.compare th{
  font-family:var(--mono);
  text-transform:uppercase;
  font-size:12px;
  letter-spacing:0.05em;
  color:var(--grey);
  background:var(--black-2);
}
table.compare td:first-child, table.compare th:first-child{
  text-align:left;
  color:var(--white);
  font-weight:600;
}
table.compare tr:last-child td{border-bottom:none;}
table.compare td svg{width:18px;height:18px;color:var(--lime);}
table.compare td .x{color:var(--grey-dim); font-size:16px;}

/* ============ TRAINERS ============ */
.trainers{background:var(--black-2);}
.trainer-grid{
  display:grid;
  grid-template-columns:1fr;
  gap:24px;
  max-width:900px;
}
@media(min-width:640px){.trainer-grid{grid-template-columns:repeat(2,1fr);}}
.trainer-card{
  background:var(--steel);
  border:1px solid var(--line);
  border-radius:var(--radius);
  overflow:hidden;
  transition:transform 0.3s ease, border-color .3s ease;
}
.trainer-card:hover{transform:translateY(-6px); border-color:var(--lime);}
.trainer-photo{
  aspect-ratio:4/3;
  background:linear-gradient(160deg, var(--steel-2), var(--black-2));
  display:flex; align-items:center; justify-content:center;
  position:relative;
}
.trainer-photo svg{width:56%; height:56%; color:var(--lime); opacity:0.9;}
.trainer-tag{
  position:absolute; top:14px; right:14px;
  background:var(--orange); color:var(--black);
  font-family:var(--mono); font-size:11px; font-weight:700;
  padding:5px 12px; border-radius:999px; text-transform:uppercase;
}
.trainer-info{padding:24px;}
.trainer-info h3{
  font-family:var(--display);
  font-size:26px;
  text-transform:uppercase;
  margin-bottom:6px;
}
.trainer-info p{color:var(--lime); font-size:13.5px; font-family:var(--mono); text-transform:uppercase; letter-spacing:0.03em; margin-bottom:14px;}
.trainer-info .bio{color:var(--grey); font-size:14px; font-family:var(--body); text-transform:none; letter-spacing:normal;}

/* ============ GALLERY ============ */
.gallery{background:var(--black);}
.gallery-grid{
  display:grid;
  grid-template-columns:repeat(2,1fr);
  gap:14px;
}
@media(min-width:700px){.gallery-grid{grid-template-columns:repeat(4,1fr);}}
.gallery-item{
  aspect-ratio:1/1;
  border-radius:12px;
  overflow:hidden;
  border:1px solid var(--line);
  background:linear-gradient(155deg, var(--steel), var(--black-2));
  position:relative;
  cursor:pointer;
}
.gallery-item:nth-child(3n+1){background:linear-gradient(155deg, #1a2214, var(--black-2));}
.gallery-item:nth-child(3n+2){background:linear-gradient(155deg, #241610, var(--black-2));}
.gallery-item svg{
  width:100%; height:100%;
  transition:transform 0.4s ease;
}
.gallery-item:hover svg{transform:scale(1.1);}
.gallery-item .g-label{
  position:absolute; bottom:0; left:0; right:0;
  padding:14px;
  background:linear-gradient(to top, rgba(0,0,0,0.85), transparent);
  font-family:var(--mono);
  font-size:12px;
  text-transform:uppercase;
  letter-spacing:0.04em;
  opacity:0;
  transform:translateY(8px);
  transition:all 0.3s ease;
}
.gallery-item:hover .g-label{opacity:1; transform:translateY(0);}

/* ============ TRANSFORMATION SLIDER ============ */
.transform-section{background:var(--black-2);}
.ba-slider{
  position:relative;
  max-width:640px;
  margin:0 auto;
  aspect-ratio:4/3;
  border-radius:18px;
  overflow:hidden;
  border:1px solid var(--line);
  user-select:none;
  touch-action:pan-y;      <div class="ba-label before">Before</div>
      <div class="ba-label after">After</div>
      <div class="ba-handle" id="baHandle"></div>
    </div>
    <p class="ba-caption">← Drag to compare →</p>
  </div>
</section>

<!-- ============ TESTIMONIALS ============ -->
<section class="section testimonials" id="testimonials">
  <div class="wrap">
    <div class="eyebrow reveal">Member Stories</div>
    <h2 class="section-title reveal">What Our<br>Members Say</h2>
    <p class="section-sub reveal">Real feedback from the people training with us every day.</p>

    <div class="test-grid">
      <div class="test-card reveal">
        <div class="stars">★★★★★</div>
        <p>"Foji sir ne meri poori body transform kar di. 6 mahine mein maine jo confidence gain kiya, wo kahin aur nahi milta."</p>
        <div class="test-person">
          <div class="test-avatar">R</div>
          <div><b>Ravi Sharma</b><span>Member since 2024</span></div>
        </div>
      </div>
      <div class="test-card reveal">
        <div class="stars">★★★★★</div>
        <p>"Zumba classes are so much fun, and the trainers actually push you without making you feel judged. Best gym in Makrana."</p>
        <div class="test-person">
          <div class="test-avatar">P</div>
          <div><b>Priya Choudhary</b><span>Member since 2023</span></div>
        </div>
      </div>
      <div class="test-card reveal">
        <div class="stars">★★★★★</div>
        <p>"CrossFit sessions yahan intense hain but structured. Timing bhi flexible hai — morning ya evening, dono manage ho jata hai."</p>
        <div class="test-person">
          <div class="test-avatar">A</div>
          <div><b>Aman Vyas</b><span>Member since 2024</span></div>
        </div>
      </div>
    </div>
  </div>
</section>
  
}
.ba-
        <div class="ba-label before">Before</div>
      <div class="ba-label after">After</div>
      <div class="ba-handle" id="baHandle"></div>
    </div>
    <p class="ba-caption">← Drag to compare →</p>
  </div>
</section>

<!-- ============ TESTIMONIALS ============ -->
<section class="section testimonials" id="testimonials">
  <div class="wrap">
    <div class="eyebrow reveal">Member Stories</div>
    <h2 class="section-title reveal">What Our<br>Members Say</h2>
    <p class="section-sub reveal">Real feedback from the people training with us every day.</p>

    <div class="test-grid">
      <div class="test-card reveal">
        <div class="stars">★★★★★</div>
        <p>"Foji sir ne meri poori body transform kar di. 6 mahine mein maine jo confidence gain kiya, wo kahin aur nahi milta."</p>
        <div class="test-person">
          <div class="test-avatar">R</div>
          <div><b>Ravi Sharma</b><span>Member since 2024</span></div>
        </div>
      </div>
      <div class="test-card reveal">
        <div class="stars">★★★★★</div>
        <p>"Zumba classes are so much fun, and the trainers actually push you without making you feel judged. Best gym in Makrana."</p>
        <div class="test-person">
          <div class="test-avatar">P</div>
          <div><b>Priya Choudhary</b><span>Member since 2023</span></div>
        </div>
      </div>
      <div class="test-card reveal">
        <div class="stars">★★★★★</div>
        <p>"CrossFit sessions yahan intense hain but structured. Timing bhi flexible hai — morning ya evening, dono manage ho jata hai."</p>
        <div class="test-person">
          <div class="test-avatar">A</div>
          <div><b>Aman Vyas</b><span>Member since 2024</span></div>
        </div>
      </div>
    </div>
  </div>
</section>
