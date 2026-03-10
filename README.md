# CalmSpace.id
Aplikasi Terapi Somatik pada Keperawatan Jiwa
<!DOCTYPE html>
<html lang="id">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Calm Space — Somatic Anxiety Care</title>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,500;0,700;1,400;1,500&family=DM+Sans:wght@300;400;500&display=swap" rel="stylesheet">




<style>
:root {
  --cream:     #F6F0E8;
  --cream2:    #EDE5D8;
  --sand:      #DDD0BB;
  --warm:      #B8906A;
  --deep:      #7A5C3A;
  --bark:      #3D2B14;
  --sage:      #7FAF84;
  --sage2:     #5A8B5E;
  --sage-pale: #C8DEC9;
  --terra:     #C26B48;
  --terra-pale:#EEC5B0;
  --mist:      #CAC2B6;
  --sky:       #8BAAB8;
  --txt:       #2A1E0F;
  --txt2:      #5C4830;
  --txt3:      #8A7560;
  --white:     #FDFAF6;
  --card:      rgba(253,250,246,0.92);
}
*{margin:0;padding:0;box-sizing:border-box;}
html,body{height:100%;font-family:'DM Sans',sans-serif;background:var(--cream);color:var(--txt);overflow:hidden;}

/* ── SCREENS ── */
.screen{display:none;width:100%;height:100vh;position:absolute;inset:0;animation:sIn .5s ease;}
.screen.active{display:flex;}
@keyframes sIn{from{opacity:0;transform:translateY(8px)}to{opacity:1;transform:none}}

/* ── COVER / LOGIN ── */
#sCover{
  background:linear-gradient(145deg,#F6F0E8 0%,#EDE5D8 35%,#E4D9C8 70%,#D8CCBA 100%);
  flex-direction:column; align-items:center; justify-content:center;
  padding:1.5rem; overflow-y:auto;
}
.cover-blob{
  position:fixed;inset:0;pointer-events:none;overflow:hidden;
}
.cover-blob::before{
  content:'';position:absolute;width:500px;height:500px;border-radius:50%;
  background:radial-gradient(circle,rgba(127,175,132,0.12),transparent 70%);
  top:-100px;right:-100px;
}
.cover-blob::after{
  content:'';position:absolute;width:400px;height:400px;border-radius:50%;
  background:radial-gradient(circle,rgba(184,144,106,0.1),transparent 70%);
  bottom:-80px;left:-80px;
}
.cover-inner{max-width:440px;width:100%;position:relative;z-index:1;}

.brand-mark{text-align:center;margin-bottom:1.75rem;}
.brand-leaf{
  width:88px;height:88px;margin:0 auto 1.25rem;
  background:linear-gradient(135deg,var(--sage-pale),var(--sage));
  border-radius:40% 60% 60% 40% / 40% 40% 60% 60%;
  display:flex;align-items:center;justify-content:center;
  box-shadow:0 8px 28px rgba(127,175,132,0.35);
  animation:leafPulse 4s ease-in-out infinite;
}
@keyframes leafPulse{0%,100%{transform:scale(1) rotate(-2deg)}50%{transform:scale(1.04) rotate(2deg)}}
.brand-leaf svg{width:44px;height:44px;}
.cover-title{font-family:'Playfair Display',serif;font-size:3.6rem;font-weight:700;color:var(--bark);letter-spacing:-0.02em;line-height:1;}
.cover-title em{color:var(--sage2);font-style:italic;}
.cover-sub{font-size:0.9rem;letter-spacing:0.18em;text-transform:uppercase;color:var(--txt3);margin-top:0.4rem;}

.cover-about{
  background:var(--card);border:1px solid rgba(184,144,106,0.18);
  border-radius:14px;padding:1.1rem 1.25rem;margin-bottom:1.1rem;
  box-shadow:0 2px 16px rgba(61,43,20,0.06);
}
.cover-about p{font-size:0.83rem;color:var(--txt2);line-height:1.7;}
.cover-about p strong{color:var(--deep);font-weight:500;}

.disclaimer-box{
  background:rgba(194,107,72,0.07);border:1px solid rgba(194,107,72,0.2);
  border-radius:10px;padding:0.75rem 1rem;margin-bottom:1.25rem;
  display:flex;gap:0.6rem;align-items:flex-start;
}
.disclaimer-box .disc-icon{font-size:0.9rem;flex-shrink:0;margin-top:0.05rem;}
.disclaimer-box p{font-size:0.75rem;color:var(--terra);line-height:1.6;}

/* LOGIN CARD */
.login-card{
  background:rgba(253,250,246,0.85);border:1px solid rgba(255,255,255,0.5);
  border-radius:16px;padding:1.5rem;
  box-shadow:0 4px 28px rgba(61,43,20,0.09);
  backdrop-filter:blur(10px);
}
.login-title{font-family:'Playfair Display',serif;font-size:1.15rem;color:var(--bark);margin-bottom:1.1rem;text-align:center;}
.field-err{font-size:0.72rem;color:var(--terra);margin-top:0.3rem;display:block;min-height:1rem;}
.gender-opt{
  flex:1;padding:0.6rem 0.3rem;border:1.5px solid var(--sand);border-radius:10px;
  background:var(--cream);color:var(--txt2);font-family:'DM Sans',sans-serif;
  font-size:0.8rem;cursor:pointer;transition:all .18s;text-align:center;
}
.gender-opt:hover{border-color:var(--warm);}
.gender-opt.sel{border-color:var(--warm);background:var(--warm);color:var(--white);}

.form-group{margin-bottom:0.85rem;}
.form-label{display:block;font-size:0.73rem;font-weight:500;letter-spacing:0.07em;text-transform:uppercase;color:var(--txt2);margin-bottom:0.4rem;}
.form-input{
  width:100%;padding:0.7rem 0.9rem;background:var(--cream);
  border:1.5px solid var(--sand);border-radius:10px;
  font-family:'DM Sans',sans-serif;font-size:0.88rem;color:var(--txt);
  outline:none;transition:border-color .2s,box-shadow .2s;-webkit-appearance:none;
}
.form-input:focus{border-color:var(--warm);box-shadow:0 0 0 3px rgba(184,144,106,0.12);}
.form-row{display:grid;grid-template-columns:1fr 1fr;gap:0.75rem;}

.btn-primary{
  width:100%;padding:0.85rem;
  background:linear-gradient(135deg,var(--warm),var(--deep));
  color:var(--white);border:none;border-radius:11px;
  font-family:'DM Sans',sans-serif;font-size:0.9rem;font-weight:500;
  letter-spacing:0.05em;cursor:pointer;transition:all .2s;margin-top:0.2rem;
}
.btn-primary:hover{transform:translateY(-1px);box-shadow:0 5px 18px rgba(122,92,58,0.3);}
.auth-err{font-size:0.75rem;color:var(--terra);margin-top:0.5rem;text-align:center;min-height:1rem;}

/* ── APP SHELL ── */
#sApp{
  flex-direction:row;background:var(--cream);
  overflow:hidden;
}

/* SIDEBAR */
.sidebar{
  width:240px;flex-shrink:0;background:var(--bark);
  display:flex;flex-direction:column;padding:1.5rem 0;
  height:100vh;overflow:hidden;
}
.sidebar-brand{
  padding:0 1.25rem 1.5rem;border-bottom:1px solid rgba(255,255,255,0.08);
  margin-bottom:1rem;
}
.sidebar-brand .s-title{
  font-family:'Playfair Display',serif;font-size:1.4rem;color:var(--white);
  font-weight:700;line-height:1;
}
.sidebar-brand .s-title em{color:var(--sage-pale);font-style:italic;}
.sidebar-brand .s-sub{font-size:0.65rem;letter-spacing:0.12em;text-transform:uppercase;color:rgba(255,255,255,0.4);margin-top:0.2rem;}

.nav-item{
  display:flex;align-items:center;gap:0.7rem;padding:0.7rem 1.25rem;
  cursor:pointer;border:none;background:none;width:100%;text-align:left;
  font-family:'DM Sans',sans-serif;font-size:0.85rem;color:rgba(255,255,255,0.55);
  transition:all .18s;border-radius:0;position:relative;
}
.nav-item:hover{color:var(--white);background:rgba(255,255,255,0.06);}
.nav-item.active{color:var(--white);background:rgba(127,175,132,0.18);}
.nav-item.active::before{content:'';position:absolute;left:0;top:0;bottom:0;width:3px;background:var(--sage);border-radius:0 2px 2px 0;}
.nav-icon{font-size:1rem;width:20px;text-align:center;flex-shrink:0;}

.sidebar-spacer{flex:1;}
.sidebar-user{
  padding:1rem 1.25rem;border-top:1px solid rgba(255,255,255,0.08);
  display:flex;align-items:center;gap:0.7rem;
}
.user-avatar{
  width:34px;height:34px;border-radius:50%;background:var(--sage);
  display:flex;align-items:center;justify-content:center;
  font-size:0.8rem;font-weight:600;color:var(--white);flex-shrink:0;overflow:hidden;
}
.user-avatar img{width:100%;height:100%;object-fit:cover;}
.user-meta{flex:1;min-width:0;}
.user-name{font-size:0.8rem;color:var(--white);font-weight:500;white-space:nowrap;overflow:hidden;text-overflow:ellipsis;}
.user-email{font-size:0.65rem;color:rgba(255,255,255,0.38);white-space:nowrap;overflow:hidden;text-overflow:ellipsis;}
.btn-logout{background:none;border:none;color:rgba(255,255,255,0.35);cursor:pointer;font-size:0.85rem;padding:0.25rem;transition:color .18s;}
.btn-logout:hover{color:var(--terra);}

/* MAIN CONTENT */
.main-content{flex:1;overflow-y:auto;height:100vh;background:var(--cream);}
.room{display:none;padding:2rem;max-width:900px;animation:sIn .4s ease;}
.room.active{display:block;}

/* ── ROOM HEADERS ── */
.room-header{margin-bottom:1.75rem;}
.room-tag{font-size:0.68rem;letter-spacing:0.14em;text-transform:uppercase;color:var(--sage2);font-weight:600;margin-bottom:0.3rem;}
.room-title{font-family:'Playfair Display',serif;font-size:2rem;color:var(--bark);font-weight:500;line-height:1.2;}
.room-subtitle{font-size:0.85rem;color:var(--txt3);margin-top:0.3rem;line-height:1.6;}

/* ── PROFILE ROOM ── */
.profile-grid{display:grid;grid-template-columns:1fr 1fr;gap:1rem;}
.profile-card{background:var(--white);border-radius:16px;padding:1.4rem;box-shadow:0 2px 14px rgba(61,43,20,0.07);}
.profile-card h3{font-family:'Playfair Display',serif;font-size:1rem;color:var(--bark);margin-bottom:1rem;}
.profile-avatar-big{
  width:72px;height:72px;border-radius:50%;background:linear-gradient(135deg,var(--sage),var(--sage2));
  display:flex;align-items:center;justify-content:center;
  font-size:1.8rem;font-weight:700;color:var(--white);margin:0 auto 1rem;overflow:hidden;
}
.profile-avatar-big img{width:100%;height:100%;object-fit:cover;}
.profile-name-big{font-family:'Playfair Display',serif;font-size:1.3rem;color:var(--bark);text-align:center;}
.profile-email-sm{font-size:0.78rem;color:var(--txt3);text-align:center;margin-bottom:0.5rem;}
.info-row{display:flex;justify-content:space-between;align-items:center;padding:0.55rem 0;border-bottom:1px solid var(--cream2);}
.info-row:last-child{border-bottom:none;}
.info-label{font-size:0.75rem;color:var(--txt3);}
.info-val{font-size:0.85rem;color:var(--txt);font-weight:500;}
.edit-field{display:flex;gap:0.5rem;margin-bottom:0.7rem;}
.edit-field input,.edit-field select{
  flex:1;padding:0.6rem 0.75rem;background:var(--cream);
  border:1.5px solid var(--sand);border-radius:9px;
  font-family:'DM Sans',sans-serif;font-size:0.85rem;color:var(--txt);outline:none;
  transition:border-color .2s;-webkit-appearance:none;
}
.edit-field input:focus,.edit-field select:focus{border-color:var(--warm);}
.btn-save{
  padding:0.55rem 1.1rem;background:var(--warm);color:var(--white);border:none;
  border-radius:9px;font-family:'DM Sans',sans-serif;font-size:0.82rem;font-weight:500;cursor:pointer;
  transition:all .18s;flex-shrink:0;
}
.btn-save:hover{background:var(--deep);}

/* ── SCREENING ROOM ── */
.progress-track{
  display:flex;align-items:center;gap:0.5rem;margin-bottom:1.75rem;
  background:var(--white);border-radius:12px;padding:0.9rem 1.25rem;
  box-shadow:0 2px 12px rgba(61,43,20,0.06);
}
.prog-bar{flex:1;height:6px;background:var(--cream2);border-radius:3px;overflow:hidden;}
.prog-fill{height:100%;background:linear-gradient(90deg,var(--sage),var(--warm));border-radius:3px;transition:width .5s ease;}
.prog-label{font-size:0.75rem;color:var(--txt3);white-space:nowrap;}

.q-page-inner{display:none;}
.q-page-inner.active{display:block;animation:sIn .35s ease;}

.q-card2{background:var(--white);border-radius:20px;padding:2rem;box-shadow:0 3px 24px rgba(61,43,20,0.08);}
.q-domain2{font-size:0.68rem;letter-spacing:0.14em;text-transform:uppercase;color:var(--sage2);font-weight:600;margin-bottom:0.6rem;}
.q-text2{font-family:'Playfair Display',serif;font-size:1.35rem;color:var(--bark);line-height:1.5;margin-bottom:0.4rem;}
.q-desc2{font-size:0.8rem;color:var(--txt3);line-height:1.65;margin-bottom:1.75rem;font-style:italic;}

/* FACE SCALE */
.face-scale-wrap{margin-bottom:1.25rem;}
.face-row{display:flex;justify-content:space-between;gap:0.2rem;margin-bottom:0.35rem;}
.face-item2{
  display:flex;flex-direction:column;align-items:center;gap:0.25rem;
  cursor:pointer;padding:0.4rem 0.2rem;border-radius:14px;
  border:2.5px solid transparent;transition:all .2s;-webkit-tap-highlight-color:transparent;
  flex:1;background:rgba(253,250,246,0.7);
}
.face-item2:hover{background:rgba(184,144,106,0.1);transform:scale(1.06);}
.face-item2.selected{border-color:var(--warm);background:rgba(184,144,106,0.15);transform:scale(1.1);box-shadow:0 4px 12px rgba(184,144,106,0.25);}
.face-num2{font-size:0.65rem;font-weight:700;color:var(--txt2);letter-spacing:0.04em;}

.scale-ends{display:flex;justify-content:space-between;font-size:0.7rem;color:var(--txt3);margin-bottom:1.1rem;padding:0 0.2rem;}
.score-preview{
  text-align:center;padding:0.65rem;background:rgba(184,144,106,0.08);
  border-radius:10px;margin-bottom:1rem;min-height:2.2rem;
  display:flex;align-items:center;justify-content:center;
}
.score-preview span{font-family:'Playfair Display',serif;font-size:0.92rem;color:var(--deep);font-style:italic;}
.q-nav{display:flex;gap:0.75rem;margin-top:0.5rem;}
.btn-back2{
  padding:0.75rem 1.25rem;background:var(--cream);border:1.5px solid var(--sand);
  border-radius:11px;font-family:'DM Sans',sans-serif;font-size:0.85rem;color:var(--txt2);
  cursor:pointer;transition:all .18s;
}
.btn-back2:hover{border-color:var(--warm);}
.btn-fwd{
  flex:1;padding:0.75rem;background:linear-gradient(135deg,var(--warm),var(--deep));
  color:var(--white);border:none;border-radius:11px;
  font-family:'DM Sans',sans-serif;font-size:0.88rem;font-weight:500;
  cursor:pointer;transition:all .18s;opacity:.38;pointer-events:none;
}
.btn-fwd.on{opacity:1;pointer-events:all;}
.btn-fwd.on:hover{box-shadow:0 5px 16px rgba(122,92,58,0.28);}

/* Feeling page */
.feeling-grid{display:grid;grid-template-columns:1fr 1fr;gap:0.75rem;margin-bottom:1.1rem;}
.f-opt{
  padding:1rem;border:1.5px solid var(--sand);border-radius:12px;
  background:var(--cream);cursor:pointer;text-align:center;transition:all .2s;
}
.f-opt .fe{font-size:1.5rem;display:block;margin-bottom:0.25rem;}
.f-opt .fl{font-size:0.8rem;color:var(--txt2);font-weight:500;}
.f-opt.sel{border-color:var(--warm);background:rgba(184,144,106,0.1);}

/* ── RESULT PAGE (inside screening) ── */
#resultPage{display:none;}
#resultPage.active{display:block;animation:sIn .4s ease;}
.result-score-big{
  background:var(--white);border-radius:20px;padding:1.75rem;
  box-shadow:0 3px 24px rgba(61,43,20,0.08);margin-bottom:1rem;
  display:flex;align-items:center;gap:1.5rem;
}
.rs-circle{
  width:80px;height:80px;border-radius:50%;
  display:flex;flex-direction:column;align-items:center;justify-content:center;flex-shrink:0;
}
.rs-num{font-family:'Playfair Display',serif;font-size:1.9rem;font-weight:700;color:var(--white);line-height:1;}
.rs-den{font-size:0.65rem;color:rgba(255,255,255,0.7);}
.rs-info h3{font-family:'Playfair Display',serif;font-size:1.2rem;color:var(--bark);}
.rs-info p{font-size:0.8rem;color:var(--txt3);margin-top:0.2rem;}
.bars-card{background:var(--white);border-radius:16px;padding:1.4rem;box-shadow:0 2px 14px rgba(61,43,20,0.06);margin-bottom:1rem;}
.bars-card h4{font-size:0.7rem;letter-spacing:0.1em;text-transform:uppercase;color:var(--txt3);margin-bottom:0.9rem;font-weight:500;}
.bb{display:flex;align-items:center;gap:0.7rem;margin-bottom:0.6rem;}
.bb-l{font-size:0.75rem;color:var(--txt2);width:82px;flex-shrink:0;}
.bb-t{flex:1;height:5px;background:var(--cream2);border-radius:3px;overflow:hidden;}
.bb-f{height:100%;border-radius:3px;transition:width 1s ease;}
.bb-v{font-size:0.75rem;color:var(--txt2);width:16px;text-align:right;flex-shrink:0;}
.interp-card{background:var(--white);border-radius:16px;padding:1.25rem 1.4rem;border-left:3px solid var(--warm);margin-bottom:1rem;box-shadow:0 2px 14px rgba(61,43,20,0.06);}
.interp-card p{font-size:0.85rem;color:var(--txt2);line-height:1.75;}

/* ── INTERVENTION ── */
.interv-cards{display:grid;grid-template-columns:1fr;gap:1rem;margin-bottom:1.5rem;}
.interv-card{
  background:var(--white);border-radius:18px;padding:1.4rem;
  box-shadow:0 2px 16px rgba(61,43,20,0.07);
  display:grid;grid-template-columns:auto 1fr;gap:1.25rem;align-items:start;
}
.yoga-illus{
  width:80px;height:80px;flex-shrink:0;
  background:var(--cream2);border-radius:12px;
  display:flex;align-items:center;justify-content:center;
}
.yoga-illus svg{width:70px;height:70px;}
.interv-body h4{font-family:'Playfair Display',serif;font-size:1.05rem;color:var(--bark);margin-bottom:0.3rem;}
.interv-body p{font-size:0.8rem;color:var(--txt3);line-height:1.65;}
.interv-tag{
  display:inline-block;padding:0.2rem 0.6rem;border-radius:20px;
  font-size:0.68rem;font-weight:600;margin-bottom:0.5rem;
  background:rgba(127,175,132,0.15);color:var(--sage2);border:1px solid rgba(127,175,132,0.25);
}

/* ── TRAINING ROOM ── */
.training-tabs{display:flex;gap:0.5rem;margin-bottom:1.5rem;}
.tab-btn{
  padding:0.5rem 1.1rem;border-radius:20px;border:1.5px solid var(--sand);
  background:var(--white);font-family:'DM Sans',sans-serif;font-size:0.8rem;
  color:var(--txt2);cursor:pointer;transition:all .18s;font-weight:500;
}
.tab-btn.active{background:var(--bark);color:var(--white);border-color:var(--bark);}

.training-panel{display:none;}
.training-panel.active{display:block;animation:sIn .35s ease;}

.exercise-cards{display:grid;grid-template-columns:repeat(auto-fill,minmax(260px,1fr));gap:1rem;margin-bottom:1.5rem;}
.ex-card{
  background:var(--white);border-radius:16px;padding:1.25rem;
  box-shadow:0 2px 14px rgba(61,43,20,0.07);cursor:pointer;
  transition:transform .2s,box-shadow .2s;border:2px solid transparent;
}
.ex-card:hover{transform:translateY(-2px);box-shadow:0 6px 20px rgba(61,43,20,0.1);}
.ex-card.active-ex{border-color:var(--sage);}
.ex-icon{font-size:1.6rem;margin-bottom:0.6rem;}
.ex-name{font-family:'Playfair Display',serif;font-size:1rem;color:var(--bark);margin-bottom:0.25rem;}
.ex-dur{font-size:0.75rem;color:var(--txt3);}

/* TIMER */
.timer-box{
  background:var(--white);border-radius:20px;padding:2rem;text-align:center;
  box-shadow:0 3px 24px rgba(61,43,20,0.09);max-width:420px;margin:0 auto;
}
.timer-ex-name{font-family:'Playfair Display',serif;font-size:1.3rem;color:var(--bark);margin-bottom:0.25rem;}
.timer-step{font-size:0.8rem;color:var(--txt3);margin-bottom:1.5rem;}
.timer-ring-wrap{position:relative;width:160px;height:160px;margin:0 auto 1.5rem;}
.timer-ring-wrap svg{width:160px;height:160px;}
.timer-ring-bg{fill:none;stroke:var(--cream2);stroke-width:8;}
.timer-ring-fill{fill:none;stroke:var(--sage);stroke-width:8;stroke-linecap:round;transition:stroke-dashoffset .5s linear;transform:rotate(-90deg);transform-origin:50% 50%;}
.timer-num{
  position:absolute;inset:0;display:flex;flex-direction:column;align-items:center;justify-content:center;
  font-family:'Playfair Display',serif;font-size:2.2rem;font-weight:700;color:var(--bark);line-height:1;
}
.timer-num span{font-size:0.7rem;color:var(--txt3);font-family:'DM Sans',sans-serif;font-weight:400;}
.affirmation-ticker{
  background:var(--cream2);border-radius:10px;padding:0.75rem 1rem;
  font-family:'Playfair Display',serif;font-size:0.88rem;color:var(--deep);
  font-style:italic;line-height:1.5;margin-bottom:1.25rem;min-height:3.5rem;
  display:flex;align-items:center;justify-content:center;text-align:center;
  transition:opacity .4s;
}
.timer-btns{display:flex;gap:0.75rem;justify-content:center;}
.btn-timer{
  padding:0.7rem 1.5rem;border-radius:11px;font-family:'DM Sans',sans-serif;
  font-size:0.85rem;font-weight:500;cursor:pointer;transition:all .18s;border:none;
}
.btn-timer.start{background:var(--sage);color:var(--white);}
.btn-timer.start:hover{background:var(--sage2);}
.btn-timer.stop{background:var(--cream2);color:var(--txt2);}
.btn-timer.stop:hover{background:var(--sand);}

/* TARGET */
.target-grid{display:grid;grid-template-columns:1fr 1fr;gap:1rem;margin-bottom:1.5rem;}
.target-card{background:var(--white);border-radius:16px;padding:1.25rem;box-shadow:0 2px 14px rgba(61,43,20,0.06);}
.target-card h4{font-size:0.7rem;letter-spacing:0.1em;text-transform:uppercase;color:var(--txt3);margin-bottom:0.75rem;font-weight:500;}
.target-num{font-family:'Playfair Display',serif;font-size:2rem;font-weight:700;color:var(--bark);line-height:1;}
.target-label{font-size:0.75rem;color:var(--txt3);margin-top:0.2rem;}
.mini-prog{height:5px;background:var(--cream2);border-radius:3px;margin-top:0.75rem;overflow:hidden;}
.mini-fill{height:100%;border-radius:3px;background:linear-gradient(90deg,var(--sage),var(--warm));}
.streak-dots{display:flex;gap:0.35rem;flex-wrap:wrap;margin-top:0.5rem;}
.s-dot{width:22px;height:22px;border-radius:50%;background:var(--cream2);display:flex;align-items:center;justify-content:center;font-size:0.55rem;color:var(--txt3);}
.s-dot.done{background:var(--sage);color:var(--white);}

/* ── PROGRESS ROOM ── */
.prog-summary{display:grid;grid-template-columns:repeat(3,1fr);gap:1rem;margin-bottom:1.25rem;}
.stat-card{background:var(--white);border-radius:16px;padding:1.25rem;text-align:center;box-shadow:0 2px 14px rgba(61,43,20,0.06);}
.stat-card .s-icon{font-size:1.4rem;margin-bottom:0.4rem;}
.stat-card .s-val{font-family:'Playfair Display',serif;font-size:1.8rem;font-weight:700;color:var(--bark);line-height:1;}
.stat-card .s-lbl{font-size:0.72rem;color:var(--txt3);margin-top:0.25rem;}

.history-list{background:var(--white);border-radius:16px;padding:1.25rem;box-shadow:0 2px 14px rgba(61,43,20,0.06);margin-bottom:1.25rem;}
.history-list h4{font-size:0.7rem;letter-spacing:0.1em;text-transform:uppercase;color:var(--txt3);margin-bottom:0.9rem;font-weight:500;}
.hist-item{display:flex;align-items:center;gap:0.9rem;padding:0.7rem 0;border-bottom:1px solid var(--cream2);}
.hist-item:last-child{border-bottom:none;}
.hist-date{font-size:0.75rem;color:var(--txt3);width:70px;flex-shrink:0;}
.hist-badge{
  padding:0.2rem 0.65rem;border-radius:20px;font-size:0.72rem;font-weight:600;
  flex-shrink:0;
}
.hist-score{font-family:'Playfair Display',serif;font-size:1rem;color:var(--bark);margin-left:auto;}
.hist-feeling{font-size:0.75rem;color:var(--txt3);}

/* CALENDAR */
.calendar-card{background:var(--white);border-radius:16px;padding:1.4rem;box-shadow:0 2px 14px rgba(61,43,20,0.06);}
.cal-header{display:flex;align-items:center;justify-content:space-between;margin-bottom:1rem;}
.cal-title{font-family:'Playfair Display',serif;font-size:1rem;color:var(--bark);}
.cal-nav{background:none;border:none;color:var(--txt3);cursor:pointer;font-size:1rem;padding:0.2rem 0.5rem;border-radius:6px;}
.cal-nav:hover{color:var(--warm);background:var(--cream2);}
.cal-grid{display:grid;grid-template-columns:repeat(7,1fr);gap:0.3rem;}
.cal-day-label{text-align:center;font-size:0.65rem;color:var(--txt3);font-weight:600;letter-spacing:0.05em;padding-bottom:0.4rem;}
.cal-day{
  aspect-ratio:1;border-radius:8px;display:flex;flex-direction:column;
  align-items:center;justify-content:center;font-size:0.72rem;
  color:var(--txt2);cursor:default;position:relative;
}
.cal-day.today{border:2px solid var(--warm);color:var(--warm);font-weight:700;}
.cal-day.has-data{background:var(--sage-pale);color:var(--sage2);}
.cal-day.has-data.anxiety-mild{background:rgba(127,175,132,0.2);}
.cal-day.has-data.anxiety-mod{background:rgba(194,169,110,0.25);}
.cal-day.has-data.anxiety-sev{background:rgba(194,107,72,0.2);}
.cal-day.has-data.anxiety-ext{background:rgba(139,58,42,0.18);}
.cal-day-score{font-size:0.6rem;line-height:1;color:var(--txt3);}
.cal-day.empty{opacity:0;}

/* ── SOUND TOGGLE ── */
.sound-toggle-row{display:flex;align-items:center;justify-content:flex-end;gap:0.5rem;margin-bottom:0.75rem;}
.sound-label{font-size:0.75rem;color:var(--txt3);}
.sound-toggle-btn{
  padding:0.25rem 0.75rem;border-radius:20px;border:1.5px solid var(--sand);
  background:var(--cream2);color:var(--txt3);font-family:'DM Sans',sans-serif;
  font-size:0.72rem;font-weight:600;cursor:pointer;transition:all .18s;letter-spacing:0.05em;
}
.sound-toggle-btn.active{background:var(--sage);border-color:var(--sage2);color:white;}


@media(max-width:680px){
  .sidebar{
    position:fixed;bottom:0;left:0;right:0;width:100%;height:60px;
    flex-direction:row;padding:0;z-index:100;
    border-top:1px solid rgba(255,255,255,0.08);
  }
  .sidebar-brand,.sidebar-spacer,.sidebar-user{display:none;}
  .nav-item{flex-direction:column;gap:0.15rem;font-size:0.6rem;padding:0.5rem;align-items:center;justify-content:center;flex:1;}
  .nav-item .nav-icon{font-size:1.1rem;}
  .nav-item.active::before{top:0;left:0;right:0;bottom:auto;width:auto;height:2px;border-radius:0 0 2px 2px;}
  #sApp{flex-direction:column;}
  .main-content{height:calc(100vh - 60px);order:-1;}
  .room{padding:1.25rem;padding-bottom:5rem;}
  .profile-grid,.target-grid,.prog-summary{grid-template-columns:1fr;}
  .form-row{grid-template-columns:1fr;}
  .exercise-cards{grid-template-columns:1fr;}
  .face-row{gap:0.15rem;}
}

/* ── Patient table & print (nurse portal) ── */
.ptable{width:100%;border-collapse:collapse;background:var(--white);border-radius:12px;overflow:hidden;box-shadow:0 2px 12px rgba(61,43,20,0.06);}
.ptable th{background:var(--bark);color:white;padding:0.65rem 0.85rem;font-size:0.72rem;font-weight:600;letter-spacing:0.06em;text-align:left;}
.ptable td{padding:0.65rem 0.85rem;font-size:0.8rem;color:var(--txt2);border-bottom:1px solid var(--cream2);}
.ptable tr:hover td{background:var(--cream);}
.badge-ringan{background:rgba(127,175,132,0.18);color:#3d7a45;}
.badge-sedang{background:rgba(194,169,72,0.18);color:#7a5c00;}
.badge-berat{background:rgba(194,107,72,0.18);color:#8a3a1a;}
.badge-sangat{background:rgba(139,58,42,0.2);color:#6b1a0f;}
.ptable-badge{padding:0.2rem 0.6rem;border-radius:20px;font-size:0.68rem;font-weight:600;}
@media print{.sidebar,.btn-primary,.btn-nurse-login,#sCover,#sApp,.role-toggle-row{display:none !important;}#sNurse{display:block !important;position:static !important;height:auto !important;}.main-content{height:auto !important;overflow:visible !important;}.nroom{display:block !important;page-break-after:always;}}

/* ── NURSE EDIT MODAL ── */
.modal-overlay{position:fixed;inset:0;background:rgba(15,25,35,0.55);z-index:500;
  display:none;align-items:center;justify-content:center;padding:1rem;}
.modal-overlay.open{display:flex;}
.modal-box{background:var(--white);border-radius:18px;padding:1.75rem;max-width:520px;width:100%;
  max-height:90vh;overflow-y:auto;box-shadow:0 20px 60px rgba(15,25,35,0.25);
  animation:modalIn .25s ease;}
@keyframes modalIn{from{opacity:0;transform:translateY(16px)}to{opacity:1;transform:none}}
.modal-header{display:flex;justify-content:space-between;align-items:center;margin-bottom:1.25rem;
  padding-bottom:0.75rem;border-bottom:1px solid var(--cream2);}
.modal-title{font-family:'Playfair Display',serif;font-size:1.1rem;color:var(--bark);}
.modal-close{background:none;border:none;font-size:1.2rem;cursor:pointer;color:var(--txt3);
  padding:0.2rem 0.4rem;border-radius:6px;transition:color .15s;}
.modal-close:hover{color:var(--terra);}
.modal-grid{display:grid;grid-template-columns:1fr 1fr;gap:0.75rem;}
.modal-foot{display:flex;gap:0.75rem;margin-top:1.25rem;}
.btn-save{flex:1;padding:0.75rem;border:none;border-radius:11px;
  background:linear-gradient(135deg,var(--sage),var(--sage2));color:white;
  font-family:'DM Sans',sans-serif;font-size:0.88rem;font-weight:600;cursor:pointer;}
.btn-cancel{padding:0.75rem 1.25rem;border:1.5px solid var(--sand);border-radius:11px;
  background:var(--cream);color:var(--txt2);font-family:'DM Sans',sans-serif;
  font-size:0.88rem;cursor:pointer;}
.btn-edit-row{background:rgba(127,175,132,0.15);border:1px solid var(--sage-pale);color:var(--sage2);
  border-radius:8px;padding:0.25rem 0.6rem;font-size:0.72rem;font-weight:600;cursor:pointer;transition:all .15s;}
.btn-edit-row:hover{background:rgba(127,175,132,0.3);}
.btn-del-row{background:rgba(194,107,72,0.1);border:1px solid rgba(194,107,72,0.3);color:var(--terra);
  border-radius:8px;padding:0.25rem 0.6rem;font-size:0.72rem;font-weight:600;cursor:pointer;transition:all .15s;margin-left:0.3rem;}
.btn-del-row:hover{background:rgba(194,107,72,0.2);}
.btn-add-pasien{padding:0.6rem 1.1rem;border:none;border-radius:10px;
  background:var(--bark);color:white;font-family:'DM Sans',sans-serif;
  font-size:0.82rem;font-weight:600;cursor:pointer;display:flex;align-items:center;gap:0.4rem;}


/* ── LANGUAGE TOGGLE ── */
.lang-toggle{position:fixed;top:1rem;right:1rem;z-index:300;
  display:flex;gap:0;border-radius:20px;overflow:hidden;
  box-shadow:0 2px 12px rgba(61,43,20,0.18);border:1.5px solid rgba(255,255,255,0.4);}
.lang-btn{padding:0.32rem 0.7rem;border:none;background:rgba(253,250,246,0.82);
  color:var(--txt2);font-family:'DM Sans',sans-serif;font-size:0.72rem;font-weight:700;
  cursor:pointer;transition:all .18s;letter-spacing:0.04em;backdrop-filter:blur(8px);}
.lang-btn.active{background:var(--bark);color:white;}
.lang-btn:first-child{border-radius:20px 0 0 20px;}
.lang-btn:last-child{border-radius:0 20px 20px 0;}
</style>
</head>
<body>

<!-- ── LANGUAGE TOGGLE ── -->
<div class="lang-toggle" id="langToggle">
  <button class="lang-btn active" id="langBtnID" onclick="setLang('id')">🇮🇩 ID</button>
  <button class="lang-btn" id="langBtnEN" onclick="setLang('en')">🇺🇸 EN</button>
</div>

<!-- ══════════════ COVER / LOGIN ══════════════ -->
<div class="screen active" id="sCover">
  <div class="cover-blob"></div>
  <div class="cover-inner">
    <div class="brand-mark">
      <div class="brand-leaf">
        <svg viewBox="0 0 28 28" fill="none"><path d="M14 24C14 24 5 17 5 11C5 7.1 9 4 14 4C19 4 23 7.1 23 11C23 17 14 24 14 24Z" fill="rgba(255,255,255,0.6)" stroke="white" stroke-width="1.2"/><path d="M14 24L14 7" stroke="white" stroke-width="1.1" stroke-linecap="round"/><path d="M14 15C14 15 10 12 9 9" stroke="white" stroke-width="0.9" stroke-linecap="round" opacity="0.7"/><path d="M14 18C14 18 18 15 19 12" stroke="white" stroke-width="0.9" stroke-linecap="round" opacity="0.7"/></svg>
      </div>
      <div class="cover-title"><em>Calm</em> Space</div>
      <div class="cover-sub" data-i18n="coverSub">Somatic Anxiety Care</div>
    </div>

    <!-- Role toggle -->
    <div class="role-toggle-row">
      <button class="role-tab active" id="roleTabPasien" onclick="switchRole('pasien')"><span data-i18n="rolePatient">👤 Pasien</span></button>
      <button class="role-tab" id="roleTabPerawat" onclick="switchRole('perawat')"><span data-i18n="roleNurse">🩺 Perawat</span></button>
    </div>

    <!-- Panel Pasien -->
    <div class="login-card" id="panelPasien">
      <p class="login-title" data-i18n="loginTitle">Masukkan Data Diri Anda</p>

      <div class="form-group">
        <label class="form-label" data-i18n="labelNama">Nama Lengkap</label>
        <input class="form-input" type="text" id="regNama" placeholder="Nama lengkap Anda">
        <span class="field-err" id="errNama"></span>
      </div>

      <div class="form-row" style="display:grid;grid-template-columns:1fr 1fr;gap:0.75rem;">
        <div class="form-group" style="margin-bottom:0;">
          <label class="form-label" data-i18n="labelTglLahir">Tanggal Lahir</label>
          <input class="form-input" type="date" id="regTgl">
          <span class="field-err" id="errTgl"></span>
        </div>
        <div class="form-group" style="margin-bottom:0;">
          <label class="form-label" data-i18n="labelUsia">Usia</label>
          <input class="form-input" type="number" id="regUsia" placeholder="Tahun" min="1" max="120">
          <span class="field-err" id="errUsia"></span>
        </div>
      </div>

      <div class="form-group" style="margin-top:0.85rem;">
        <label class="form-label" data-i18n="labelGender">Gender</label>
        <div style="display:flex;gap:0.5rem;">
          <button class="gender-opt" id="gL" onclick="pickGender('Laki-laki')">♂ Laki-laki</button>
          <button class="gender-opt" id="gP" onclick="pickGender('Perempuan')">♀ Perempuan</button>
          <button class="gender-opt" id="gO" onclick="pickGender('Lainnya')">· Lainnya</button>
        </div>
        <span class="field-err" id="errGender"></span>
      </div>

      <div class="form-group">
        <label class="form-label" data-i18n="labelPassword">Password</label>
        <input class="form-input" type="password" id="regPass" placeholder="Buat password (min. 4 karakter)">
        <span class="field-err" id="errPass"></span>
      </div>

      <button class="btn-primary" onclick="submitCover()" style="margin-top:0.25rem;">
        <span data-i18n="btnMulaiSesi">Mulai Sesi →</span>
      </button>
      <p class="auth-err" id="authErr"></p>
    </div><!-- /panelPasien -->

    <!-- Panel Perawat -->
    <div class="login-card" id="panelPerawat" style="display:none;">
      <p class="login-title" data-i18n="nursePortalTitle">🩺 Portal Perawat</p>
      <div class="form-group">
        <label class="form-label" data-i18n="labelIdPerawat">ID Perawat</label>
        <input class="form-input" type="text" id="nurseId" placeholder="Contoh: NURSE01">
      </div>
      <div class="form-group">
        <label class="form-label">Password</label>
        <input class="form-input" type="password" id="nursePass" placeholder="Password perawat">
      </div>
      <button class="btn-nurse-login" onclick="submitNurseLogin()"><span data-i18n="btnLoginNurse">Masuk sebagai Perawat →</span></button>
      <p class="auth-err" id="nurseErr"></p>
      <p style="font-size:0.7rem;color:var(--txt3);margin-top:0.6rem;text-align:center;">Demo: ID <strong>NURSE01</strong> · Password <strong>perawat123</strong></p>
    </div><!-- /panelPerawat -->

    <div class="disclaimer-box">
      <span class="disc-icon">⚠️</span>
      <p data-i18n="coverDisclaimer"><strong>Disclaimer:</strong> Aplikasi ini hanya sebagai alat skrining awal dan <strong>tidak menggantikan diagnosis atau pengobatan</strong> dari tenaga kesehatan profesional. Jika Anda mengalami gejala berat, segera konsultasikan dengan dokter atau psikiater.</p>
    </div>

    <div class="cover-about">
      <p data-i18n="coverAbout"><strong>Calm Space</strong> adalah aplikasi penilaian kecemasan berbasis <strong>Hamilton Anxiety Rating Scale (HARS)</strong> yang dilengkapi dengan rekomendasi terapi somatik — meliputi yoga, relaksasi napas, dan teknik tubuh lainnya — untuk membantu menurunkan kecemasan secara holistik dan terstruktur.</p>
    </div>

  </div>
</div>
<div class="screen" id="sApp">
  <!-- Sidebar -->
  <div class="sidebar">
    <div class="sidebar-brand">
      <div class="s-title"><em>Calm</em> Space</div>
      <div class="s-sub" data-i18n="coverSub">Somatic Anxiety Care</div>
    </div>
    <button class="nav-item active" onclick="showRoom('profile')" data-room="profile">
      <span class="nav-icon">👤</span> <span data-i18n="navProfil">Profil</span>
    </button>
    <button class="nav-item" onclick="showRoom('screening')" data-room="screening">
      <span class="nav-icon">📋</span> <span data-i18n="navSkrining">Skrining</span>
    </button>
    <button class="nav-item" onclick="showRoom('training')" data-room="training">
      <span class="nav-icon">🧘</span> <span data-i18n="navLatihan">Latihan</span>
    </button>
    <button class="nav-item" onclick="showRoom('progress')" data-room="progress">
      <span class="nav-icon">📈</span> <span data-i18n="navProgres">Progres</span>
    </button>
    <div class="sidebar-spacer"></div>
    <div class="sidebar-user">
      <div class="user-avatar" id="sidebarAvatar">?</div>
      <div class="user-meta">
        <div class="user-name" id="sidebarName">—</div>
        <div class="user-email" id="sidebarEmail">—</div>
      </div>
      <button class="btn-logout" title="Keluar" onclick="doLogout()">⏻</button>
    </div>
  </div>

  <!-- Main Content -->
  <div class="main-content" id="mainContent">

    <!-- ── ROOM: PROFILE ── -->
    <div class="room active" id="roomProfile">
      <div class="room-header">
        <p class="room-tag" data-i18n="tagProfil">Room Profil</p>
        <h2 class="room-title" data-i18n="titleProfil">Data Diri Pasien</h2>
        <p class="room-subtitle" data-i18n="subtitleProfil">Lengkapi informasi berikut untuk personalisasi penilaian</p>
      </div>
      <div class="profile-grid">
        <div class="profile-card">
          <div class="profile-avatar-big" id="profileAvatarBig">?</div>
          <p class="profile-name-big" id="profileNameBig">—</p>
          <p class="profile-email-sm" id="profileEmailSm">—</p>
          <div style="margin-top:1rem;">
            <div class="info-row"><span class="info-label">Nama Lengkap</span><span class="info-val" id="piNama">—</span></div>
            <div class="info-row"><span class="info-label">Usia</span><span class="info-val" id="piUsia">—</span></div>
            <div class="info-row"><span class="info-label">Tanggal Lahir</span><span class="info-val" id="piTgl">—</span></div>
            <div class="info-row"><span class="info-label">Gender</span><span class="info-val" id="piGender">—</span></div>
            <div class="info-row"><span class="info-label">Skrining Terakhir</span><span class="info-val" id="piLastScan">Belum pernah</span></div>
          </div>
        </div>
        <div class="profile-card">
          <h3>Edit Profil</h3>
          <div class="edit-field">
            <input id="editNama" placeholder="Nama lengkap" type="text">
          </div>
          <div class="form-row" style="margin-bottom:0.7rem;">
            <input id="editUsia" placeholder="Usia" type="number" min="1" max="120" style="padding:0.6rem 0.75rem;background:var(--cream);border:1.5px solid var(--sand);border-radius:9px;font-family:'DM Sans',sans-serif;font-size:0.85rem;color:var(--txt);outline:none;transition:border-color .2s;">
            <select id="editGender" style="padding:0.6rem 0.75rem;background:var(--cream);border:1.5px solid var(--sand);border-radius:9px;font-family:'DM Sans',sans-serif;font-size:0.85rem;color:var(--txt);outline:none;-webkit-appearance:none;cursor:pointer;">
              <option value="">Gender</option>
              <option value="Laki-laki">Laki-laki</option>
              <option value="Perempuan">Perempuan</option>
              <option value="Lainnya">Lainnya</option>
            </select>
          </div>
          <div class="edit-field">
            <input id="editTgl" type="date" placeholder="Tanggal lahir" style="flex:1;padding:0.6rem 0.75rem;background:var(--cream);border:1.5px solid var(--sand);border-radius:9px;font-family:'DM Sans',sans-serif;font-size:0.85rem;color:var(--txt);outline:none;">
            <button class="btn-save" onclick="saveProfile()">Simpan</button>
          </div>
          <p style="font-size:0.72rem;color:var(--sage2);margin-top:0.5rem;" id="profileSaveMsg"></p>

          <div style="margin-top:1.5rem;padding-top:1rem;border-top:1px solid var(--cream2);">
            <h3 style="margin-bottom:0.75rem;">Status Saat Ini</h3>
            <div class="info-row"><span class="info-label">Level Ansietas</span><span class="info-val" id="piLevel" style="font-size:0.8rem;">—</span></div>
            <div class="info-row"><span class="info-label">Skor Terakhir</span><span class="info-val" id="piScore">—</span></div>
            <div class="info-row"><span class="info-label">Sesi Latihan</span><span class="info-val" id="piSessions">0x</span></div>
          </div>
        </div>
      </div>
    </div>

    <!-- ── ROOM: SCREENING ── -->
    <div class="room" id="roomScreening">
      <div class="room-header">
        <p class="room-tag" data-i18n="tagSkrining">Room Skrining</p>
        <h2 class="room-title" data-i18n="titleSkrining">Penilaian Ansietas</h2>
        <p class="room-subtitle" data-i18n="subtitleSkrining">Hamilton Anxiety Rating Scale (HARS) — 10 Domain Klinis</p>
      </div>

      <div class="progress-track">
        <div class="prog-bar"><div class="prog-fill" id="qProgFill" style="width:0%"></div></div>
        <span class="prog-label" id="qProgLabel">0 / 10</span>
      </div>

      <!-- Q pages generated by JS -->
      <div id="qContainer"></div>

      <!-- Feeling page -->
      <div id="feelingPage" style="display:none;animation:sIn .35s ease;">
        <div class="q-card2">
          <p style="font-size:1.8rem;text-align:center;margin-bottom:0.75rem;">🌿</p>
          <p class="q-text2" style="text-align:center;margin-bottom:0.4rem;">Bagaimana perasaan Anda saat ini?</p>
          <p class="q-desc2" style="text-align:center;">Setelah mengisi penilaian, ceritakan kondisi emosi Anda sekarang</p>
          <div class="feeling-grid">
            <div class="f-opt" onclick="selectFeeling(this,'😌 Tenang')"><span class="fe">😌</span><span class="fl">Tenang</span></div>
            <div class="f-opt" onclick="selectFeeling(this,'😟 Sedikit Cemas')"><span class="fe">😟</span><span class="fl">Sedikit Cemas</span></div>
            <div class="f-opt" onclick="selectFeeling(this,'😰 Sangat Cemas')"><span class="fe">😰</span><span class="fl">Sangat Cemas</span></div>
            <div class="f-opt" onclick="selectFeeling(this,'🤔 Tidak Yakin')"><span class="fe">🤔</span><span class="fl">Tidak Yakin</span></div>
          </div>
          <textarea id="feelTxt" style="width:100%;padding:0.8rem;background:var(--cream);border:1.5px solid var(--sand);border-radius:11px;font-family:'DM Sans',sans-serif;font-size:0.85rem;resize:none;height:80px;outline:none;margin-bottom:0.85rem;color:var(--txt);" placeholder="Ceritakan lebih lanjut... (opsional)"></textarea>
          <div class="q-nav">
            <button class="btn-back2" onclick="backFromFeeling()">← Kembali</button>
            <button class="btn-fwd on" onclick="showResults()">Lihat Hasil →</button>
          </div>
        </div>
      </div>

      <!-- Result page -->
      <div id="resultPage">
        <div class="result-score-big">
          <div class="rs-circle" id="rsCircle">
            <span class="rs-num" id="rsNum">—</span>
            <span class="rs-den">/ 10</span>
          </div>
          <div class="rs-info">
            <h3 id="rsLevel">—</h3>
            <p id="rsDesc">—</p>
          </div>
        </div>
        <div class="bars-card">
          <h4>Skor per Domain</h4>
          <div id="rsBars"></div>
        </div>
        <div class="interp-card"><p id="rsInterp">—</p></div>

        <!-- Intervention here -->
        <div style="margin-bottom:1rem;">
          <p style="font-size:0.68rem;letter-spacing:0.14em;text-transform:uppercase;color:var(--sage2);font-weight:600;margin-bottom:0.4rem;">Rekomendasi Intervensi</p>
          <h3 style="font-family:'Playfair Display',serif;font-size:1.3rem;color:var(--bark);margin-bottom:0.3rem;">Terapi Somatik untuk Anda</h3>
          <p style="font-size:0.8rem;color:var(--txt3);margin-bottom:1rem;" id="intervSubtitle"></p>
          <div class="interv-cards" id="intervCards"></div>
        </div>

        <div style="display:flex;gap:0.75rem;flex-wrap:wrap;">
          <button class="btn-primary" style="flex:1;min-width:160px;" id="resultBtnTrain" onclick="goToTraining()">Mulai Latihan →</button>
          <button style="padding:0.75rem 1.25rem;border-radius:11px;border:1.5px solid var(--sand);background:var(--white);color:var(--txt2);font-family:'DM Sans',sans-serif;font-size:0.85rem;cursor:pointer;transition:all .18s;" id="resultBtnReset" onclick="resetScreening()">Ulangi Skrining</button>
        </div>
      </div>
    </div>

    <!-- ── ROOM: TRAINING ── -->
    <div class="room" id="roomTraining">
      <div class="room-header">
        <p class="room-tag" data-i18n="tagLatihan">Room Latihan</p>
        <h2 class="room-title" data-i18n="titleLatihan">Panduan Latihan</h2>
        <p class="room-subtitle" data-i18n="subtitleLatihan">Panduan terapi somatik dengan timer dan afirmasi</p>
      </div>
      <div class="training-tabs">
        <button class="tab-btn active" onclick="switchTab('breath')">🌬️ Napas</button>
        <button class="tab-btn" onclick="switchTab('yoga')">🧘 Yoga</button>
        <button class="tab-btn" onclick="switchTab('relax')">💆 Relaksasi</button>
        <button class="tab-btn" onclick="switchTab('target')">🎯 Target</button>
      </div>

      <!-- Breath -->
      <div class="training-panel active" id="panelBreath">
        <div class="exercise-cards" id="breathCards"></div>
        <div class="timer-box" id="timerBox" style="display:none;">
          <div class="sound-toggle-row">
            <span class="sound-label">🔊 Suara</span>
            <button class="sound-toggle-btn active" id="soundToggleB" onclick="toggleSound('b')">ON</button>
          </div>
          <p class="timer-ex-name" id="timerName">—</p>
          <p class="timer-step" id="timerStep">—</p>
          <div class="timer-ring-wrap">
            <svg viewBox="0 0 160 160"><circle class="timer-ring-bg" cx="80" cy="80" r="68"/><circle class="timer-ring-fill" id="timerRing" cx="80" cy="80" r="68" stroke-dasharray="427" stroke-dashoffset="0"/></svg>
            <div class="timer-num"><span id="timerCount">—</span><span id="timerLabel">detik</span></div>
          </div>
          <div class="affirmation-ticker" id="affTicker">Siap memulai latihan...</div>
          <div class="timer-btns">
            <button class="btn-timer start" id="btnTimerStart" onclick="toggleTimer()">▶ Mulai</button>
            <button class="btn-timer stop" onclick="stopTimer()">✕ Tutup</button>
          </div>
        </div>
      </div>

      <!-- Yoga -->
      <div class="training-panel" id="panelYoga">
        <div class="exercise-cards" id="yogaCards"></div>
        <div class="timer-box" id="timerBoxY" style="display:none;">
          <div class="sound-toggle-row">
            <span class="sound-label">🔊 Suara</span>
            <button class="sound-toggle-btn active" id="soundToggleY" onclick="toggleSound('y')">ON</button>
          </div>
          <p class="timer-ex-name" id="timerNameY">—</p>
          <p class="timer-step" id="timerStepY">—</p>
          <div class="timer-ring-wrap">
            <svg viewBox="0 0 160 160"><circle class="timer-ring-bg" cx="80" cy="80" r="68"/><circle class="timer-ring-fill" id="timerRingY" cx="80" cy="80" r="68" stroke-dasharray="427" stroke-dashoffset="0"/></svg>
            <div class="timer-num"><span id="timerCountY">—</span><span>detik</span></div>
          </div>
          <div class="affirmation-ticker" id="affTickerY">Siap memulai latihan...</div>
          <div class="timer-btns">
            <button class="btn-timer start" id="btnTimerStartY" onclick="toggleTimerY()">▶ Mulai</button>
            <button class="btn-timer stop" onclick="stopTimerY()">✕ Tutup</button>
          </div>
        </div>
      </div>

      <!-- Relax -->
      <div class="training-panel" id="panelRelax">
        <div class="exercise-cards" id="relaxCards"></div>
        <div class="timer-box" id="timerBoxR" style="display:none;">
          <div class="sound-toggle-row">
            <span class="sound-label">🔊 Suara</span>
            <button class="sound-toggle-btn active" id="soundToggleR" onclick="toggleSound('r')">ON</button>
          </div>
          <p class="timer-ex-name" id="timerNameR">—</p>
          <p class="timer-step" id="timerStepR">—</p>
          <div class="timer-ring-wrap">
            <svg viewBox="0 0 160 160"><circle class="timer-ring-bg" cx="80" cy="80" r="68"/><circle class="timer-ring-fill" id="timerRingR" cx="80" cy="80" r="68" stroke-dasharray="427" stroke-dashoffset="0"/></svg>
            <div class="timer-num"><span id="timerCountR">—</span><span>detik</span></div>
          </div>
          <div class="affirmation-ticker" id="affTickerR">Siap memulai latihan...</div>
          <div class="timer-btns">
            <button class="btn-timer start" id="btnTimerStartR" onclick="toggleTimerR()">▶ Mulai</button>
            <button class="btn-timer stop" onclick="stopTimerR()">✕ Tutup</button>
          </div>
        </div>
      </div>

      <!-- Target -->
      <div class="training-panel" id="panelTarget">
        <div class="target-grid">
          <div class="target-card">
            <h4>Sesi Hari Ini</h4>
            <div class="target-num" id="tgToday">0</div>
            <div class="target-label">dari target 2 sesi</div>
            <div class="mini-prog"><div class="mini-fill" id="tgTodayBar" style="width:0%"></div></div>
          </div>
          <div class="target-card">
            <h4>Total Sesi</h4>
            <div class="target-num" id="tgTotal">0</div>
            <div class="target-label">sesi latihan selesai</div>
            <div class="mini-prog"><div class="mini-fill" id="tgTotalBar" style="width:0%"></div></div>
          </div>
        </div>
        <div class="target-card" style="background:var(--white);border-radius:16px;padding:1.25rem;box-shadow:0 2px 14px rgba(61,43,20,0.06);">
          <h4 style="font-size:0.7rem;letter-spacing:0.1em;text-transform:uppercase;color:var(--txt3);margin-bottom:0.75rem;font-weight:500;">Streak 7 Hari</h4>
          <div class="streak-dots" id="streakDots"></div>
        </div>
        <div style="background:var(--white);border-radius:16px;padding:1.25rem;box-shadow:0 2px 14px rgba(61,43,20,0.06);margin-top:1rem;">
          <h4 style="font-family:'Playfair Display',serif;font-size:0.95rem;color:var(--bark);margin-bottom:0.5rem;">Afirmasi Harian</h4>
          <p style="font-family:'Playfair Display',serif;font-size:0.92rem;color:var(--deep);font-style:italic;line-height:1.65;" id="dailyAffirm">—</p>
        </div>
      </div>
    </div>

    <!-- ── ROOM: PROGRESS ── -->
    <div class="room" id="roomProgress">
      <div class="room-header">
        <p class="room-tag" data-i18n="tagProgres">Room Progres</p>
        <h2 class="room-title" data-i18n="titleProgres">Riwayat & Keberhasilan</h2>
        <p class="room-subtitle" data-i18n="subtitleProgres">Pantau perkembangan kondisi mental Anda dari waktu ke waktu</p>
      </div>

      <div class="prog-summary">
        <div class="stat-card"><div class="s-icon">📊</div><div class="s-val" id="pgTotalScan">0</div><div class="s-lbl" id="pgTotalScanLbl">Total Skrining</div></div>
        <div class="stat-card"><div class="s-icon">🎯</div><div class="s-val" id="pgSessions">0</div><div class="s-lbl" id="pgSessionsLbl">Sesi Latihan</div></div>
        <div class="stat-card"><div class="s-icon">📉</div><div class="s-val" id="pgAvgScore">—</div><div class="s-lbl">Rata-rata Skor</div></div>
      </div>

      <div class="history-list">
        <h4>Riwayat Skrining</h4>
        <div id="historyList"><p style="font-size:0.82rem;color:var(--txt3);font-style:italic;">Belum ada riwayat skrining.</p></div>
      </div>

      <div class="calendar-card">
        <div class="cal-header">
          <button class="cal-nav" onclick="calPrev()">←</button>
          <span class="cal-title" id="calTitle">—</span>
          <button class="cal-nav" onclick="calNext()">→</button>
        </div>
        <div class="cal-grid" id="calGrid"></div>
      </div>
    </div>

  </div><!-- end main-content -->
</div><!-- end sApp -->

<!-- ══════════════ APPRECIATION OVERLAY ══════════════ -->
<div id="appOverlay" style="display:none;position:fixed;inset:0;background:rgba(61,43,20,0.5);z-index:200;align-items:center;justify-content:center;padding:1.5rem;">
  <div style="background:var(--white);border-radius:24px;padding:2.25rem;max-width:420px;width:100%;text-align:center;box-shadow:0 12px 48px rgba(61,43,20,0.2);animation:sIn .4s ease;">
    <div style="width:80px;height:80px;border-radius:50%;background:linear-gradient(135deg,var(--sage-pale),var(--sage));margin:0 auto 1.25rem;display:flex;align-items:center;justify-content:center;font-size:2.2rem;animation:leafPulse 3s ease-in-out infinite;">🌸</div>
    <h2 style="font-family:'Playfair Display',serif;font-size:1.7rem;color:var(--bark);margin-bottom:0.25rem;" id="appovName">Terima kasih!</h2>
    <p style="font-family:'Playfair Display',serif;font-size:0.95rem;font-style:italic;color:var(--warm);margin-bottom:1.4rem;">Anda telah menyelesaikan penilaian dengan luar biasa</p>
    <div style="background:var(--cream);border-radius:14px;padding:1.25rem;margin-bottom:1.25rem;">
      <p style="font-family:'Playfair Display',serif;font-size:1rem;color:var(--bark);line-height:1.7;font-style:italic;" id="appovAffirm">—</p>
    </div>
    <div style="display:flex;gap:0.5rem;justify-content:center;flex-wrap:wrap;margin-bottom:1.25rem;">
      <span style="padding:.3rem .8rem;border-radius:20px;background:rgba(127,175,132,0.15);border:1px solid rgba(127,175,132,0.25);font-size:0.75rem;color:var(--sage2);">🌱 Berani Melangkah</span>
      <span style="padding:.3rem .8rem;border-radius:20px;background:rgba(127,175,132,0.15);border:1px solid rgba(127,175,132,0.25);font-size:0.75rem;color:var(--sage2);">💪 Pantang Menyerah</span>
      <span style="padding:.3rem .8rem;border-radius:20px;background:rgba(127,175,132,0.15);border:1px solid rgba(127,175,132,0.25);font-size:0.75rem;color:var(--sage2);">✨ Layak Sembuh</span>
    </div>
    <button class="btn-primary" onclick="closeAppreciation()">Lihat Hasil →</button>
  </div>
</div>

<script>
// ══════════════════════════════════════
//  STATE
// ══════════════════════════════════════
const S = {
  user: null,
  profile: { nama:'', usia:'', gender:'', tglLahir:'' },
  scores: Array(10).fill(null),
  feeling: '',
  history: [],       // [{date, scores, avg, level, feeling}]
  sessions: 0,
  todaySessions: 0,
  anxietyLevel: 0,
  anxietyLevelName: '',
  calYear: new Date().getFullYear(),
  calMonth: new Date().getMonth(),
  timerIntervals: {b: null, y: null, r: null},
  timerRunning: {b: false, y: false, r: false},
  timerSec: {b: 0, y: 0, r: 0},
  timerTotal: {b: 0, y: 0, r: 0},
  currentExercise: {b: null, y: null, r: null},
  affirmIdx: 0,
};


// ══════════════════════════════════════
//  i18n — BILINGUAL SYSTEM (ID / EN)
// ══════════════════════════════════════
let currentLang = 'id';

const I18N = {
  id: {
    // Cover
    coverSub:       'Somatic Anxiety Care',
    coverAbout:     '<strong>Calm Space</strong> adalah aplikasi penilaian kecemasan berbasis <strong>Hamilton Anxiety Rating Scale (HARS)</strong> yang dilengkapi dengan rekomendasi terapi somatik — meliputi yoga, relaksasi napas, dan teknik tubuh lainnya — untuk membantu menurunkan kecemasan secara holistik dan terstruktur.',
    coverDisclaimer:'<strong>Disclaimer:</strong> Aplikasi ini hanya sebagai alat skrining awal dan <strong>tidak menggantikan diagnosis atau pengobatan</strong> dari tenaga kesehatan profesional. Jika Anda mengalami gejala berat, segera konsultasikan dengan dokter atau psikiater.',
    loginTitle:     'Masukkan Data Diri Anda',
    rolePatient:    '👤 Pasien',
    roleNurse:      '🩺 Perawat',
    labelNama:      'Nama Lengkap',
    labelTglLahir:  'Tanggal Lahir',
    labelUsia:      'Usia',
    labelGender:    'Gender',
    labelPassword:  'Password',
    btnMulaiSesi:   'Mulai Sesi →',
    // Nurse
    nursePortalTitle:'🩺 Portal Perawat',
    labelIdPerawat: 'ID Perawat',
    btnLoginNurse:  'Masuk sebagai Perawat →',
    nurseSubBrand:  'Portal Perawat',
    // Nav patient
    navProfil:      'Profil',
    navSkrining:    'Skrining',
    navLatihan:     'Latihan',
    navProgres:     'Progres',
    // Nav nurse
    navDashboard:   'Dashboard',
    navDataPasien:  'Data Pasien',
    navCatatan:     'Catatan & Evaluasi',
    navIntervensi:  'Rencana Intervensi',
    navJadwal:      'Jadwal Latihan',
    navTren:        'Tren Kecemasan',
    // Room headers
    tagProfil:      'Room Profil',
    titleProfil:    'Data Diri Pasien',
    subtitleProfil: 'Lengkapi informasi berikut untuk personalisasi penilaian',
    tagSkrining:    'Room Skrining',
    titleSkrining:  'Penilaian Ansietas',
    subtitleSkrining:'Hamilton Anxiety Rating Scale (HARS) — 10 Domain Klinis',
    tagLatihan:     'Room Latihan',
    titleLatihan:   'Panduan Latihan',
    subtitleLatihan:'Panduan terapi somatik dengan timer dan afirmasi',
    tagProgres:     'Room Progres',
    titleProgres:   'Riwayat & Keberhasilan',
    subtitleProgres:'Pantau perkembangan kondisi mental Anda dari waktu ke waktu',
  },
  en: {
    // Cover
    coverSub:       'Somatic Anxiety Care',
    coverAbout:     '<strong>Calm Space</strong> is an anxiety assessment app based on the <strong>Hamilton Anxiety Rating Scale (HARS)</strong>, paired with somatic therapy recommendations — including yoga, breathing relaxation, and body-based techniques — to holistically reduce anxiety.',
    coverDisclaimer:'<strong>Disclaimer:</strong> This app is a screening tool only and <strong>does not replace diagnosis or treatment</strong> by a healthcare professional. If you experience severe symptoms, please consult a doctor or psychiatrist.',
    loginTitle:     'Enter Your Personal Data',
    rolePatient:    '👤 Patient',
    roleNurse:      '🩺 Nurse',
    labelNama:      'Full Name',
    labelTglLahir:  'Date of Birth',
    labelUsia:      'Age',
    labelGender:    'Gender',
    labelPassword:  'Password',
    btnMulaiSesi:   'Start Session →',
    // Nurse
    nursePortalTitle:'🩺 Nurse Portal',
    labelIdPerawat: 'Nurse ID',
    btnLoginNurse:  'Login as Nurse →',
    nurseSubBrand:  'Nurse Portal',
    // Nav patient
    navProfil:      'Profile',
    navSkrining:    'Screening',
    navLatihan:     'Training',
    navProgres:     'Progress',
    // Nav nurse
    navDashboard:   'Dashboard',
    navDataPasien:  'Patient Data',
    navCatatan:     'Notes & Evaluation',
    navIntervensi:  'Intervention Plan',
    navJadwal:      'Training Schedule',
    navTren:        'Anxiety Trend',
    // Room headers
    tagProfil:      'Profile Room',
    titleProfil:    'Patient Personal Data',
    subtitleProfil: 'Complete the information below to personalize your assessment',
    tagSkrining:    'Screening Room',
    titleSkrining:  'Anxiety Assessment',
    subtitleSkrining:'Hamilton Anxiety Rating Scale (HARS) — 10 Clinical Domains',
    tagLatihan:     'Training Room',
    titleLatihan:   'Training Guide',
    subtitleLatihan:'Somatic therapy guide with timer and affirmations',
    tagProgres:     'Progress Room',
    titleProgres:   'History & Achievements',
    subtitleProgres:'Track your mental health progress over time',
  }
};

// ── Per-lang data ──
const HARS_Q_EN = [
  { domain:'Anxious Mood', text:'How often do you experience anxiety, worry, or a sense that something bad will happen?', desc:'Feelings of unease, vague fear, or difficulty concentrating due to worry.' },
  { domain:'Tension', text:'How strongly do you feel tension, startle easily, or remain tense throughout the day?', desc:'Easy crying, trembling, inability to relax, and prolonged restlessness.' },
  { domain:'Fears', text:'How often do you experience fear of darkness, strangers, crowds, or specific situations?', desc:'Mild to severe phobias that affect daily activities.' },
  { domain:'Insomnia', text:'How significant are your sleep problems — difficulty falling asleep, waking frequently, or nightmares?', desc:'Unrefreshing sleep, interrupted sleep, or excessive daytime drowsiness.' },
  { domain:'Cognitive Function', text:'How often do you have difficulty concentrating, memory lapses, or confused thinking?', desc:'Difficulty focusing while reading, speaking, or doing daily tasks.' },
  { domain:'Depressed Mood', text:'How strongly do you feel a loss of interest, sadness, or lack of pleasure in daily activities?', desc:'Feelings of emptiness, low motivation, or crying without clear reason.' },
  { domain:'Somatic (Muscular)', text:'How often do you feel muscle pain, stiffness, or tension in the neck, back, or trembling hands?', desc:'Muscle aches, muscle fatigue, or teeth chattering related to anxiety.' },
  { domain:'Somatic (Sensory)', text:'How often do you experience tinnitus, blurred vision, hot/cold flushes, or physical weakness?', desc:'Sensory symptoms triggered or worsened by anxiety.' },
  { domain:'Cardiovascular', text:'How often do you feel heart palpitations, chest pain, throbbing, or near-fainting sensations?', desc:'Heart and vascular complaints related to the anxiety response.' },
  { domain:'Autonomic', text:'How often do you experience dry mouth, facial flushing, excessive sweating, or dizziness?', desc:'Autonomic nervous system responses to anxiety affecting body organs.' },
];

const AFFIRMATIONS_EN = [
  'Every breath you take brings deeper calm into your entire body.',
  'You are strong, you are capable, and you deserve this peace.',
  'With every movement, your body relaxes and your mind becomes clearer.',
  'This is your time — for yourself, for your wellbeing.',
  'Release all tension. Let serenity flow from the top of your head to your feet.',
  'You are doing something wonderful for yourself today.',
  'Your body knows how to heal itself. Trust it.',
  'Every training session is a real investment in your mental wellbeing.',
  'Take it slow. No rush. You are exactly where you need to be.',
  'With consistent practice, anxiety will gradually fade and peace will grow.',
];

const FACE_DESC_EN = ['None','Very mild','Mild','Slightly disturbed','Moderately disturbed','Disturbed','Considerably anxious','Severely anxious','Very severe','Extreme'];

// ── Apply language ──
function setLang(lang) {
  currentLang = lang;
  document.getElementById('langBtnID').classList.toggle('active', lang === 'id');
  document.getElementById('langBtnEN').classList.toggle('active', lang === 'en');

  const t = I18N[lang];

  // Apply all data-i18n elements
  document.querySelectorAll('[data-i18n]').forEach(el => {
    const key = el.dataset.i18n;
    if (t[key] !== undefined) el.innerHTML = t[key];
  });

  // Swap HARS questions
  const q = lang === 'en' ? HARS_Q_EN : HARS_Q;
  // Rebuild screening pages if they exist
  if (typeof buildQPages === 'function') buildQPages();

  // Swap affirmations
  // (active timer will pick up on next cycle)

  // Swap gender buttons
  if (lang === 'en') {
    const gL = document.getElementById('gL'); if(gL) gL.textContent = '♂ Male';
    const gP = document.getElementById('gP'); if(gP) gP.textContent = '♀ Female';
    const gO = document.getElementById('gO'); if(gO) gO.textContent = '· Other';
    const epG = document.getElementById('epGender');
    if (epG) { epG.options[0].text='Male'; epG.options[1].text='Female'; epG.options[2].text='Other'; }
  } else {
    const gL = document.getElementById('gL'); if(gL) gL.textContent = '♂ Laki-laki';
    const gP = document.getElementById('gP'); if(gP) gP.textContent = '♀ Perempuan';
    const gO = document.getElementById('gO'); if(gO) gO.textContent = '· Lainnya';
    const epG = document.getElementById('epGender');
    if (epG) { epG.options[0].text='Laki-laki'; epG.options[1].text='Perempuan'; epG.options[2].text='Lainnya'; }
  }

  // Swap placeholders
  const pMap = {
    regNama:  { id:'Nama lengkap Anda',          en:'Your full name' },
    regUsia:  { id:'Tahun',                       en:'Years' },
    regPass:  { id:'Buat password (min. 4 karakter)', en:'Create password (min. 4 chars)' },
    nurseId:  { id:'Contoh: NURSE01',             en:'Example: NURSE01' },
    nursePass:{ id:'Password perawat',            en:'Nurse password' },
  };
  Object.entries(pMap).forEach(([id, map]) => {
    const el = document.getElementById(id);
    if (el) el.placeholder = map[lang] || map.id;
  });

  // Swap training tab labels
  const tabMap = [
    ['tabBreath', { id:'🌬️ Napas', en:'🌬️ Breath' }],
    ['tabYoga',   { id:'🧘 Yoga',  en:'🧘 Yoga'   }],
    ['tabRelax',  { id:'💆 Relaksasi', en:'💆 Relax' }],
    ['tabTarget', { id:'🎯 Target', en:'🎯 Target' }],
  ];
  tabMap.forEach(([id, map]) => {
    const el = document.getElementById(id);
    if (el) el.textContent = map[lang] || map.id;
  });

  // Swap nurse sidebar sub-brand
  const ns = document.querySelector('.nurse-sidebar .s-sub');
  if (ns) ns.textContent = t.nurseSubBrand || 'Nurse Portal';

  // Swap progress static labels
  const lblMap = [
    ['pgTotalScanLbl', { id:'Total Skrining', en:'Total Screenings' }],
    ['pgSessionsLbl',  { id:'Sesi Latihan',   en:'Training Sessions' }],
  ];
  lblMap.forEach(([id, map]) => {
    const el = document.getElementById(id);
    if (el) el.textContent = map[lang] || map.id;
  });

  // Swap screening results text
  const resMap = [
    ['resultBtnTrain', { id:'Mulai Latihan →', en:'Start Training →' }],
    ['resultBtnReset', { id:'Ulangi Skrining', en:'Retake Screening' }],
  ];
  resMap.forEach(([id, map]) => {
    const el = document.getElementById(id);
    if (el) el.textContent = map[lang] || map.id;
  });

  // Re-render nurse dashboard if logged in

  // Swap nurse filter dropdown
  const filterSel = document.getElementById('filterLevel');
  if (filterSel) {
    const opts = lang === 'en'
      ? ['All Levels','Mild','Moderate','Severe','Very Severe']
      : ['Semua Level','Ringan','Sedang','Berat','Sangat Berat'];
    [...filterSel.options].forEach((o,i) => { o.text = opts[i]; });
  }

  // Swap nurse dashboard static card labels
  const dashStatLabels = document.querySelectorAll('.nurse-stat-label');
  const dashLbl = lang === 'en'
    ? ['Total Patients','Mild Anxiety','Moderate Anxiety','Severe / Very Severe']
    : ['Total Pasien','Ansietas Ringan','Ansietas Sedang','Berat / Sangat Berat'];
  dashStatLabels.forEach((el,i) => { if(dashLbl[i]) el.textContent = dashLbl[i]; });

  if (typeof nurseLoggedIn !== 'undefined' && nurseLoggedIn) {
    renderDashboard();
    renderTabelPasien(PATIENTS);
  }
}

// Helper to get current affirmations
function getAffirmations() {
  return currentLang === 'en' ? AFFIRMATIONS_EN : AFFIRMATIONS;
}
// Helper to get current HARS questions
function getHARSQ() {
  return currentLang === 'en' ? HARS_Q_EN : HARS_Q;
}
// Helper to get face descriptions
function getFaceDesc() {
  return currentLang === 'en' ? FACE_DESC_EN : FACE_DESC;
}

const AFFIRMATIONS = [
  'Setiap napas yang Anda ambil membawa ketenangan lebih dalam ke seluruh tubuh Anda.',
  'Anda kuat, Anda mampu, dan Anda layak mendapatkan ketenangan ini.',
  'Dengan setiap gerakan, tubuh Anda semakin rileks dan pikiran Anda semakin jernih.',
  'Ini adalah waktu Anda — untuk diri sendiri, untuk kesehatan Anda.',
  'Lepaskan semua ketegangan. Biarkan ketenangan mengalir dari ujung kepala hingga kaki.',
  'Anda melakukan sesuatu yang luar biasa untuk diri sendiri hari ini.',
  'Tubuh Anda tahu bagaimana cara menyembuhkan diri. Percayakan padanya.',
  'Setiap sesi latihan adalah investasi nyata untuk kesejahtaraan mental Anda.',
  'Pelan-pelan. Tidak ada tergesa-gesa. Anda berada di tempat yang tepat.',
  'Dengan konsisten berlatih, kecemasan perlahan akan berkurang dan kedamaian akan tumbuh.',
];

const HARS_Q = [
  { domain:'Kecemasan & Ketakutan', text:'Seberapa sering Anda merasakan kecemasan, kekhawatiran, atau firasat akan sesuatu yang buruk?', desc:'Perasaan gelisah, takut sesuatu yang tidak jelas, atau sulit berkonsentrasi karena khawatir.' },
  { domain:'Ketegangan', text:'Seberapa kuat Anda merasakan ketegangan, mudah terkejut, atau perasaan tegang sepanjang hari?', desc:'Mudah menangis, gemetar, merasa tidak bisa rileks, dan gelisah berkepanjangan.' },
  { domain:'Ketakutan', text:'Seberapa sering Anda merasakan ketakutan terhadap kegelapan, orang asing, keramaian, atau situasi tertentu?', desc:'Fobia ringan hingga berat yang memengaruhi aktivitas sehari-hari.' },
  { domain:'Gangguan Tidur', text:'Seberapa besar masalah tidur yang Anda alami — sulit tertidur, sering terbangun, atau mimpi buruk?', desc:'Tidur tidak nyenyak, tidak menyegarkan, atau kantuk berlebihan di siang hari.' },
  { domain:'Fungsi Kognitif', text:'Seberapa sering Anda mengalami kesulitan berkonsentrasi, daya ingat menurun, atau pikiran kacau?', desc:'Sulit fokus saat membaca, berbicara, atau melakukan pekerjaan sehari-hari.' },
  { domain:'Suasana Hati Depresi', text:'Seberapa kuat perasaan kehilangan minat, kesedihan, atau kurangnya kesenangan dalam aktivitas sehari-hari?', desc:'Perasaan hampa, tidak bersemangat, atau mudah menangis tanpa sebab jelas.' },
  { domain:'Gejala Somatik Otot', text:'Seberapa sering Anda merasakan nyeri otot, kekakuan, atau ketegangan pada leher, punggung, atau tangan gemetar?', desc:'Nyeri otot, kelelahan otot, atau gigi gemetar yang berkaitan dengan kecemasan.' },
  { domain:'Gejala Somatik Indera', text:'Seberapa sering Anda mengalami telinga berdenging, penglihatan kabur, rasa panas-dingin, atau kelemahan fisik?', desc:'Gejala pada organ indera yang dipicu atau diperburuk oleh kecemasan.' },
  { domain:'Gejala Kardiovaskular', text:'Seberapa sering Anda merasakan jantung berdebar, nyeri dada, rasa berdenyut, atau sensasi pingsan?', desc:'Keluhan jantung dan pembuluh darah yang berkaitan dengan respons cemas tubuh.' },
  { domain:'Gejala Otonom', text:'Seberapa sering Anda mengalami mulut kering, kemerahan wajah, berkeringat berlebihan, atau pusing?', desc:'Respons sistem saraf otonom terhadap kecemasan yang memengaruhi organ tubuh.' },
];

const FACE_DESC = ['Tidak ada','Sangat ringan','Ringan','Sedikit terganggu','Cukup terganggu','Terganggu','Cemas cukup berat','Cemas berat','Sangat berat','Ekstrem'];

// ══════════════════════════════════════
//  SVG FACES — Memoji-style, gender-aware
// ══════════════════════════════════════
function makeFace(n, gender) {
  // Skin tones: warm honey palette
  const skin   = '#F2C98A';
  const skinD  = '#D9A96A';
  const skinSh = '#FADADB';

  // Emotion level 1–10
  // Eye expressions
  const eyeOpen = [1.9,1.9,1.85,1.8,1.6,1.3,1.1,0.85,0.6,0.4];
  const eyeH = eyeOpen[n-1];

  // Pupils shift down when anxious
  const pupilY = 16 + (n > 6 ? (n-6)*0.3 : 0);

  // Eyebrow raise (happy) vs furrow (anxious)
  const browLY = n <= 5 ? 10.5 : 10.5 + (n-5)*0.55;
  const browRY = browLY;
  const browLX2 = n <= 5 ? 14 : 13.5;
  const browRX1 = n <= 5 ? 18 : 18.5;
  // inner brow raised for worry
  const browLY2 = n <= 5 ? 10.2 : 10.2 + (n-5)*0.8;
  const browRY2 = browLY2;

  // Mouth shapes
  const smiles = [
    // 1-happy big smile
    'M10 22 Q16 28 22 22',
    // 2
    'M10.5 22 Q16 27 21.5 22',
    // 3
    'M11 22 Q16 26 21 22',
    // 4
    'M11 22 Q16 25 21 22',
    // 5-neutral
    'M11.5 22.5 Q16 24 20.5 22.5',
    // 6-slight frown
    'M11.5 23 Q16 21.5 20.5 23',
    // 7
    'M11 23.5 Q16 21 21 23.5',
    // 8
    'M10.5 24 Q16 20.5 21.5 24',
    // 9
    'M10 24.5 Q16 20 22 24.5',
    // 10-sad deep frown
    'M10 25 Q16 19 22 25',
  ];

  // Tears for high anxiety
  const tear = n >= 8
    ? `<ellipse cx="11.5" cy="22.5" rx="1" ry="1.8" fill="rgba(120,170,255,0.55)" opacity="${0.5+(n-8)*0.2}"/>
       ${n>=9?'<ellipse cx="20.5" cy="22.5" rx="1" ry="1.8" fill="rgba(120,170,255,0.55)" opacity="0.6"/>':''}`
    : '';

  // Sweat drop for moderate anxiety
  const sweat = n === 6 || n === 7
    ? `<ellipse cx="23.5" cy="14" rx="1.1" ry="1.6" fill="rgba(150,210,255,0.55)"/>`
    : '';

  // ── HAIR ──
  // Female: long dark hair with bangs (like iPhone memoji)
  const femaleHair = `
    <!-- Hair back layer -->
    <ellipse cx="16" cy="13" rx="12.5" ry="13.5" fill="#2A1A0E"/>
    <!-- Hair sides long -->
    <rect x="3.5" y="10" width="5" height="22" rx="2.5" fill="#2A1A0E"/>
    <rect x="23.5" y="10" width="5" height="22" rx="2.5" fill="#2A1A0E"/>
    <!-- Hair shine -->
    <ellipse cx="13" cy="7" rx="3" ry="1.2" fill="rgba(255,255,255,0.15)" transform="rotate(-20,13,7)"/>
  `;

  // Male: short blonde side-parted hair
  const maleHair = `
    <!-- Hair base -->
    <ellipse cx="16" cy="9" rx="11.5" ry="8" fill="#C8A050"/>
    <!-- Side swept top -->
    <path d="M5 12 Q8 5 16 6 Q22 5 26 10 Q20 7 16 8 Q10 9 5 12Z" fill="#D4AA58"/>
    <!-- Hair shine -->
    <ellipse cx="14" cy="7.5" rx="4" ry="1.3" fill="rgba(255,255,255,0.25)" transform="rotate(-15,14,7.5)"/>
  `;

  const hair = gender === 'Perempuan' ? femaleHair : maleHair;

  // ── NECK ──
  const neck = `<rect x="13" y="27" width="6" height="5" rx="2" fill="${skinD}"/>`;

  // ── FACE BASE ──
  // Shadow/depth
  const faceShadow = `<ellipse cx="16" cy="19" rx="11.5" ry="12.5" fill="${skinD}" opacity="0.4"/>`;
  const faceBase   = `<ellipse cx="16" cy="18.5" rx="11" ry="12" fill="${skin}"/>`;
  // Ear
  const ears = `
    <ellipse cx="5.2" cy="18" rx="2.2" ry="2.8" fill="${skin}"/>
    <ellipse cx="5.2" cy="18" rx="1.3" ry="1.8" fill="${skinD}" opacity="0.4"/>
    <ellipse cx="26.8" cy="18" rx="2.2" ry="2.8" fill="${skin}"/>
    <ellipse cx="26.8" cy="18" rx="1.3" ry="1.8" fill="${skinD}" opacity="0.4"/>
  `;
  // Cheeks
  const blushColor = n <= 4 ? 'rgba(255,160,140,0.35)' : 'rgba(200,100,80,0.18)';
  const cheeks = `
    <ellipse cx="9.5" cy="21" rx="3.5" ry="2.2" fill="${blushColor}"/>
    <ellipse cx="22.5" cy="21" rx="3.5" ry="2.2" fill="${blushColor}"/>
  `;

  // ── EYES ──
  const eyeWhiteL = `<ellipse cx="12" cy="16.5" rx="3.2" ry="${eyeH+0.3}" fill="white"/>`;
  const eyeWhiteR = `<ellipse cx="20" cy="16.5" rx="3.2" ry="${eyeH+0.3}" fill="white"/>`;
  // Eye lid top (partial cover for squint)
  const lidOpacity = n >= 7 ? Math.min(0.9,(n-6)*0.2) : 0;
  const eyeLidL = lidOpacity > 0 ? `<ellipse cx="12" cy="${16.5-eyeH*0.4}" rx="3.3" ry="${eyeH*0.5}" fill="${skin}" opacity="${lidOpacity}"/>` : '';
  const eyeLidR = lidOpacity > 0 ? `<ellipse cx="20" cy="${16.5-eyeH*0.4}" rx="3.3" ry="${eyeH*0.5}" fill="${skin}" opacity="${lidOpacity}"/>` : '';
  // Iris
  const irisCol = '#3D2010';
  const irisL = `<ellipse cx="12" cy="${pupilY}" rx="1.9" ry="${Math.min(eyeH,1.9)}" fill="${irisCol}"/>`;
  const irisR = `<ellipse cx="20" cy="${pupilY}" rx="1.9" ry="${Math.min(eyeH,1.9)}" fill="${irisCol}"/>`;
  // Highlight
  const hiL = `<circle cx="12.8" cy="${pupilY-0.7}" r="0.65" fill="white" opacity="0.9"/>`;
  const hiR = `<circle cx="20.8" cy="${pupilY-0.7}" r="0.65" fill="white" opacity="0.9"/>`;
  // Eyelash top
  const lashCol = '#1a0a00';
  const lashL = `<path d="M9 ${16.5-eyeH} Q12 ${15.5-eyeH} 15 ${16.5-eyeH}" stroke="${lashCol}" stroke-width="1.2" fill="none" stroke-linecap="round"/>`;
  const lashR = `<path d="M17 ${16.5-eyeH} Q20 ${15.5-eyeH} 23 ${16.5-eyeH}" stroke="${lashCol}" stroke-width="1.2" fill="none" stroke-linecap="round"/>`;

  // ── EYEBROWS ──
  const browStroke = n > 6 ? '#2A1A0E' : '#4A3020';
  const browW = n > 5 ? 1.6 : 1.3;
  const browL = `<path d="M9 ${browLY} Q11.5 ${browLY2-1} ${browLX2} ${browLY2}" stroke="${browStroke}" stroke-width="${browW}" stroke-linecap="round" fill="none"/>`;
  const browR = `<path d="${browRX1} ${browRY2} Q20.5 ${browRY2-1} 23 ${browRY}" stroke="${browStroke}" stroke-width="${browW}" stroke-linecap="round" fill="none"/>`;

  // ── NOSE ──
  const nose = `
    <path d="M15 17 Q14.5 20.5 13 21.5 Q14.5 22.5 16 22 Q17.5 22.5 19 21.5 Q17.5 20.5 17 17" fill="${skinD}" opacity="0.4"/>
  `;

  // ── MOUTH ──
  const mouthStroke = n <= 5 ? '#8B3A1A' : '#6B1A00';
  const mouthFill   = n <= 5 ? 'rgba(200,80,80,0.25)' : 'rgba(160,40,40,0.15)';
  const mouth = `
    <path d="${smiles[n-1]}" stroke="${mouthStroke}" stroke-width="1.5" fill="${mouthFill}" stroke-linecap="round"/>
    ${n <= 3 ? `<path d="M13 23 Q16 24.5 19 23" stroke="white" stroke-width="0.8" fill="none" opacity="0.6"/>` : ''}
  `;

  // Female accessories: small earrings
  const accessories = gender === 'Perempuan'
    ? `<circle cx="5.2" cy="20.5" r="1.2" fill="#F0C060" stroke="#D4A030" stroke-width="0.4"/>
       <circle cx="26.8" cy="20.5" r="1.2" fill="#F0C060" stroke="#D4A030" stroke-width="0.4"/>`
    : '';

  return `<svg width="52" height="56" viewBox="0 0 32 36" fill="none" xmlns="http://www.w3.org/2000/svg">
    ${neck}
    ${hair}
    ${faceShadow}
    ${ears}
    ${faceBase}
    ${cheeks}
    ${eyeWhiteL}${eyeWhiteR}
    ${lashL}${lashR}
    ${irisL}${irisR}
    ${hiL}${hiR}
    ${eyeLidL}${eyeLidR}
    ${browL}${browR}
    ${nose}
    ${mouth}
    ${tear}
    ${sweat}
    ${accessories}
  </svg>`;
}

// ══════════════════════════════════════
//  YOGA SVG ILLUSTRATIONS
// ══════════════════════════════════════
// YOGA_SVG kept for interv cards (fallback)
const YOGA_SVG = {};
// Real yoga images embedded
const YOGA_IMGS = {
  tree:    null, // filled after DOM load
  child:   null,
  warrior: null,
  legs:    null,
  seated:  null,
  corpse:  null,
};
// Will be set after img constants are defined (see bottom of script)
function initYogaImgs(){
  YOGA_IMGS.tree    = YOGA_IMG_TREE;
  YOGA_IMGS.child   = YOGA_IMG_CHILD;
  YOGA_IMGS.warrior = YOGA_IMG_WARRIOR;
  YOGA_IMGS.legs    = YOGA_IMG_LEGS;
  YOGA_IMGS.seated  = YOGA_IMG_SEATED;
  YOGA_IMGS.corpse  = YOGA_IMG_SAVASANA;
}

// ══════════════════════════════════════
//  EXERCISES DATA
// ══════════════════════════════════════
const EXERCISES = {
  breath: [
    { id:'b1', name:'Deep Breathing 4-7-8', icon:'🌬️', duration:120,
      steps:['Duduk nyaman, tutup mata','Tarik napas 4 hitungan','Tahan 7 hitungan','Hembuskan 8 hitungan'],
      steps_en:['Sit comfortably, close eyes','Inhale for 4 counts','Hold for 7 counts','Exhale for 8 counts'] },
    { id:'b2', name:'Box Breathing', icon:'⬜', duration:180,
      steps:['Duduk tegak, rileks','Tarik napas 4 hitungan','Tahan 4 hitungan','Hembuskan 4 hitungan','Tahan 4 hitungan'],
      steps_en:['Sit upright, relax','Inhale for 4 counts','Hold for 4 counts','Exhale for 4 counts','Hold for 4 counts'] },
    { id:'b3', name:'Belly Breathing', icon:'💨', duration:90,
      steps:['Berbaring atau duduk','Tangan di perut','Tarik napas — perut naik','Hembuskan — perut turun'],
      steps_en:['Lie down or sit','Hands on belly','Inhale — belly rises','Exhale — belly falls'] },
  ],
  yoga: [
    { id:'y1', name:'Tree Pose', icon:'🌳', svg:'tree', duration:60,
      steps:['Berdiri tegak, titik berat pada satu kaki','Tekuk lutut, letakkan kaki di paha dalam','Tangan di depan dada atau atas kepala','Tahan keseimbangan, napas teratur'],
      steps_en:['Stand tall, weight on one foot','Bend knee, place foot on inner thigh','Hands at chest or above head','Hold balance, breathe steadily'] },
    { id:'y2', name:'Child Pose', icon:'🧘', svg:'child', duration:120,
      steps:['Berlutut di matras','Duduk ke arah tumit','Julurkan tangan ke depan','Dahi menyentuh matras, napas dalam'],
      steps_en:['Kneel on mat','Sit back toward heels','Extend arms forward','Forehead touches mat, breathe deeply'] },
    { id:'y3', name:'Warrior I', icon:'⚔️', svg:'warrior', duration:90,
      steps:['Langkah lebar ke depan','Lutut depan tekuk 90°','Tangan di atas kepala','Pandang ke depan, napas stabil'],
      steps_en:['Take a wide step forward','Front knee bends 90 degrees','Arms above head','Look forward, breathe steadily'] },
    { id:'y4', name:'Legs Up the Wall', icon:'🦵', svg:'legs', duration:180,
      steps:['Berbaring dekat dinding','Angkat kaki ke dinding','Tangan di samping tubuh','Relaks total, napas dalam'],
      steps_en:['Lie near wall','Raise legs up wall','Arms at sides','Total relaxation, deep breaths'] },
    { id:'y5', name:'Seated Forward Fold', icon:'🙇', svg:'seated', duration:90,
      steps:['Duduk kaki lurus','Tarik napas, tegakkan punggung','Hembuskan, condong ke depan','Pegang kaki atau betis'],
      steps_en:['Sit with legs straight','Inhale, straighten back','Exhale, lean forward','Hold feet or calves'] },
    { id:'y6', name:'Savasana (Corpse Pose)', icon:'🌙', svg:'corpse', duration:300,
      steps:['Berbaring telentang nyaman','Kaki terbuka selebar bahu','Tangan di samping, telapak ke atas','Tutup mata, lepas semua ketegangan'],
      steps_en:['Lie flat on back','Feet apart at shoulder width','Hands at sides, palms up','Close eyes, release all tension'] },
  ],
  relax: [
    { id:'r1', name:'Body Scan', icon:'🔍', duration:180,
      steps:['Berbaring nyaman','Mulai dari ujung kaki','Rasakan setiap bagian tubuh','Lepaskan ketegangan perlahan'],
      steps_en:['Lie down comfortably','Start from toes','Feel every part of body','Release tension gradually'] },
    { id:'r2', name:'PMR — Relaksasi Otot Progresif', icon:'💆', duration:240,
      steps:['Keraskan otot kaki 5 detik','Lepaskan — rasakan perbedaannya','Naik ke betis, paha, perut','Terus ke bahu, leher, wajah'],
      steps_en:['Tense leg muscles for 5 seconds','Release — feel the difference','Move to calves, thighs, abdomen','Continue to shoulders, neck, face'] },
    { id:'r3', name:'Mindfulness 5-4-3-2-1', icon:'🧠', duration:120,
      steps:['Sebutkan 5 yang terlihat','4 yang dirasakan di tubuh','3 yang didengar','2 yang dicium, 1 yang dikecap'],
      steps_en:['Name 5 things you can see','4 things felt in body','3 things heard','2 scents, 1 taste'] },
    { id:'r4', name:'Grounding Teknik', icon:'🌍', duration:90,
      steps:['Pegang benda di sekitar Anda','Rasakan teksturnya','Deskripsikan dalam hati','Tetap di momen saat ini'],
      steps_en:['Hold an object nearby','Feel its texture','Describe it silently','Stay in the present moment'] },
  ]
};

// ══════════════════════════════════════
//  COVER FORM — no Firebase needed
// ══════════════════════════════════════
let _selectedGender = '';

function pickGender(g) {
  _selectedGender = g;
  ['gL','gP','gO'].forEach(id => document.getElementById(id)?.classList.remove('sel'));
  const map = {'Laki-laki':'gL','Perempuan':'gP','Lainnya':'gO'};
  document.getElementById(map[g])?.classList.add('sel');
}

function submitCover() {
  // clear errors
  ['errNama','errTgl','errUsia','errGender','errPass','authErr'].forEach(id => {
    const el = document.getElementById(id); if(el) el.textContent = '';
  });

  const nama  = document.getElementById('regNama').value.trim();
  const tgl   = document.getElementById('regTgl').value;
  const usia  = document.getElementById('regUsia').value;
  const pass  = document.getElementById('regPass').value;
  let ok = true;

  if (!nama)  { document.getElementById('errNama').textContent    = 'Nama wajib diisi'; ok=false; }
  if (!tgl)   { document.getElementById('errTgl').textContent     = 'Tanggal lahir wajib diisi'; ok=false; }
  if (!usia || usia < 1 || usia > 120) { document.getElementById('errUsia').textContent = 'Usia tidak valid'; ok=false; }
  if (!_selectedGender) { document.getElementById('errGender').textContent = 'Pilih gender'; ok=false; }
  if (!pass || pass.length < 4) { document.getElementById('errPass').textContent = 'Password min. 4 karakter'; ok=false; }
  if (!ok) return;

  // Build user object (local, no backend)
  const user = {
    displayName: nama,
    email: '',
    photoURL: null,
    uid: 'local_' + Date.now()
  };

  // Fill profile state
  S.profile.nama     = nama;
  S.profile.tglLahir = tgl;
  S.profile.usia     = usia;
  S.profile.gender   = _selectedGender;

  handleAuthUser(user);
}

function handleAuthUser(user) {
  S.user = user;
  const name = user.displayName || 'Pengguna';

  // ── Sidebar ──
  document.getElementById('sidebarName').textContent  = name;
  document.getElementById('sidebarEmail').textContent = _selectedGender || '';
  const av = document.getElementById('sidebarAvatar');
  av.textContent = name.charAt(0).toUpperCase();

  // ── Profile room ──
  const pnb = document.getElementById('profileNameBig');
  const pes = document.getElementById('profileEmailSm');
  const pab = document.getElementById('profileAvatarBig');
  if (pnb) pnb.textContent = name;
  if (pes) pes.textContent = _selectedGender;
  if (pab) pab.textContent = name.charAt(0).toUpperCase();

  // ── Switch ke app ──
  document.getElementById('sCover').classList.remove('active');
  document.getElementById('sApp').classList.add('active');

  // ── Init UI ──
  initYogaImgs();
  updateProfileUI();
  buildQPages();
  buildTrainingUI();
  updateTargetUI();
  buildCalendar();
  updateProgressUI();
  S.dailyAff = getAffirmations()[Math.floor(Math.random() * getAffirmations().length)];
  document.getElementById('dailyAffirm').textContent = S.dailyAff;
}

window.handleLogout = function() {
  S.user = null;
  S.profile = { nama:'', usia:'', gender:'', tglLahir:'' };
  S.scores = Array(10).fill(null);
  _selectedGender = '';
  // reset cover form
  ['regNama','regTgl','regUsia','regPass'].forEach(id => {
    const el = document.getElementById(id); if(el) el.value = '';
  });
  ['gL','gP','gO'].forEach(id => document.getElementById(id)?.classList.remove('sel'));
  document.getElementById('sApp').classList.remove('active');
  document.getElementById('sCover').classList.add('active');
};

function doLogout() { window.handleLogout(); }


// ══════════════════════════════════════
//  ROOM NAVIGATION
// ══════════════════════════════════════
function showRoom(r) {
  document.querySelectorAll('.room').forEach(el=>el.classList.remove('active'));
  document.querySelectorAll('.nav-item').forEach(el=>el.classList.remove('active'));
  document.getElementById('room'+r.charAt(0).toUpperCase()+r.slice(1)).classList.add('active');
  document.querySelector(`[data-room="${r}"]`)?.classList.add('active');
}

// ══════════════════════════════════════
//  PROFILE
// ══════════════════════════════════════
function saveProfile() {
  S.profile.nama = document.getElementById('editNama').value.trim() || S.profile.nama;
  S.profile.usia = document.getElementById('editUsia').value;
  S.profile.gender = document.getElementById('editGender').value;
  S.profile.tglLahir = document.getElementById('editTgl').value;
  updateProfileUI();
  const msg = document.getElementById('profileSaveMsg');
  msg.textContent = '✓ Profil berhasil disimpan';
  setTimeout(()=>msg.textContent='',2500);
  buildQPages(); // rebuild faces with new gender
}

function updateProfileUI() {
  const p = S.profile;
  const nm = p.nama || (S.user?.displayName) || '—';
  const em = S.user?.email || '—';
  document.getElementById('piNama').textContent = nm;
  document.getElementById('piUsia').textContent = p.usia ? p.usia+' tahun' : '—';
  document.getElementById('piTgl').textContent = p.tglLahir ? formatDate(p.tglLahir) : '—';
  document.getElementById('piGender').textContent = p.gender || '—';
  document.getElementById('piLevel').textContent = S.anxietyLevelName || '—';
  document.getElementById('piScore').textContent = S.anxietyLevel ? S.anxietyLevel.toFixed(1)+'/10' : '—';
  document.getElementById('piSessions').textContent = S.sessions+'x';
  document.getElementById('piLastScan').textContent = S.history.length ? formatDate(S.history[S.history.length-1].date) : 'Belum pernah';
  document.getElementById('profileNameBig').textContent = nm;
  document.getElementById('profileEmailSm').textContent = em;
  const av = document.getElementById('profileAvatarBig');
  if (S.user?.photoURL) av.innerHTML=`<img src="${S.user.photoURL}" alt="">`;
  else av.textContent = nm.charAt(0).toUpperCase();
}

function formatDate(d) {
  if (!d) return '—';
  const dt = new Date(d);
  if (isNaN(dt)) return d;
  return dt.toLocaleDateString('id-ID',{day:'numeric',month:'long',year:'numeric'});
}

// ══════════════════════════════════════
//  SCREENING — BUILD Q PAGES
// ══════════════════════════════════════
function buildQPages() {
  const container = document.getElementById('qContainer');
  container.innerHTML = '';
  const g = S.profile.gender || 'Laki-laki';
  HARS_Q.forEach((q, i) => {
    const div = document.createElement('div');
    div.className = 'q-page-inner' + (i===0?' active':'');
    div.id = `qp${i}`;
    const faces = [1,2,3,4,5,6,7,8,9,10].map(n=>`
      <div class="face-item2" id="fi${i}_${n}" onclick="pickScore(${i},${n})">
        ${makeFace(n,g)}
        <span class="face-num2">${n}</span>
      </div>`).join('');
    div.innerHTML = `
      <div class="q-card2">
        <p class="q-domain2">${q.domain}</p>
        <p class="q-text2">${q.text}</p>
        <p class="q-desc2">${q.desc}</p>
        <div class="face-scale-wrap">
          <p style="font-size:0.7rem;letter-spacing:.08em;text-transform:uppercase;color:var(--txt3);text-align:center;margin-bottom:.7rem;font-weight:500;">Pilih skala yang paling menggambarkan kondisi Anda</p>
          <div class="face-row">${faces.slice(0,5)}</div>
          <div class="face-row">${faces.slice(5)}</div>
          <div class="scale-ends"><span>Tidak ada kecemasan</span><span>Sangat berat</span></div>
        </div>
        <div class="score-preview"><span id="sp${i}">Pilih skala di atas untuk melanjutkan</span></div>
        <div class="q-nav">
          ${i>0?`<button class="btn-back2" onclick="qBack(${i})">← Kembali</button>`:''}
          <button class="btn-fwd" id="qnext${i}" onclick="qNext(${i})">${i===9?'Lanjut →':'Selanjutnya →'}</button>
        </div>
      </div>`;
    container.appendChild(div);
    // restore selection if exists
    if (S.scores[i] !== null) {
      setTimeout(()=>restoreScore(i),50);
    }
  });
}

function restoreScore(i) {
  const s = S.scores[i];
  if (s===null) return;
  for(let n=1;n<=10;n++){const e=document.getElementById(`fi${i}_${n}`);if(e)e.classList.toggle('selected',n===s);}
  const sp=document.getElementById(`sp${i}`);if(sp)sp.textContent=currentLang==="en" ? `Score ${s} — ${getFaceDesc()[s-1]}` : `Skor ${s} — ${getFaceDesc()[s-1]}`;
  const nb=document.getElementById(`qnext${i}`);if(nb)nb.classList.add('on');
}

function pickScore(qi, s) {
  S.scores[qi] = s;
  for(let n=1;n<=10;n++){const e=document.getElementById(`fi${qi}_${n}`);if(e)e.classList.toggle('selected',n===s);}
  const sp=document.getElementById(`sp${qi}`);if(sp)sp.textContent=currentLang==="en" ? `Score ${s} — ${getFaceDesc()[s-1]}` : `Skor ${s} — ${getFaceDesc()[s-1]}`;
  const nb=document.getElementById(`qnext${qi}`);if(nb)nb.classList.add('on');
  updateQProgress(qi);
}

function updateQProgress(current) {
  const done = S.scores.filter(x=>x!==null).length;
  document.getElementById('qProgFill').style.width = (done/10*100)+'%';
  document.getElementById('qProgLabel').textContent = `${done} / 10`;
}

function qNext(i) {
  if(S.scores[i]===null) return;
  document.getElementById(`qp${i}`)?.classList.remove('active');
  if(i===9){ showFeelingPage(); }
  else { document.getElementById(`qp${i+1}`)?.classList.add('active'); }
}

function qBack(i) {
  document.getElementById(`qp${i}`)?.classList.remove('active');
  document.getElementById(`qp${i-1}`)?.classList.add('active');
}

function showFeelingPage() {
  document.getElementById('feelingPage').style.display='block';
  document.getElementById('qContainer').style.display='none';
  document.querySelector('.progress-track').style.display='none';
}

function backFromFeeling() {
  document.getElementById('feelingPage').style.display='none';
  document.getElementById('qContainer').style.display='block';
  document.querySelector('.progress-track').style.display='flex';
  document.getElementById(`qp9`)?.classList.add('active');
}

function selectFeeling(el, f) {
  document.querySelectorAll('.f-opt').forEach(e=>e.classList.remove('sel'));
  el.classList.add('sel'); S.feeling=f;
}

function showResults() {
  const avg = S.scores.reduce((a,b)=>a+b,0)/10;
  S.anxietyLevel = avg;
  let lv,lc,interp;
  if(avg<=3){lv='Ansietas Ringan';lc='#7FB07A';interp='Skor rata-rata menunjukkan ansietas ringan. Kecemasan masih dapat dikelola dengan teknik relaksasi sederhana. Latihan mandiri rutin sangat dianjurkan untuk mempertahankan kondisi yang baik ini.';}
  else if(avg<=6){lv='Ansietas Sedang';lc='#C9A96E';interp='Skor menunjukkan ansietas sedang yang mulai memengaruhi fungsi sehari-hari. Intervensi terapi somatik terstruktur sangat dianjurkan dengan pendampingan berkala.';}
  else if(avg<=8){lv='Ansietas Berat';lc='#C1704A';interp='Skor menunjukkan ansietas berat yang memerlukan penanganan serius. Terapi somatik intensif perlu dilakukan secara rutin. Konsultasi dengan tenaga kesehatan jiwa sangat direkomendasikan.';}
  else{lv='Ansietas Sangat Berat';lc='#8B3A2A';interp='Skor menunjukkan ansietas sangat berat. Diperlukan intervensi segera. Segera konsultasikan kondisi Anda dengan dokter atau psikiater sebelum melanjutkan terapi mandiri.';}
  S.anxietyLevelName=lv;

  // Save to history
  const entry = { date: new Date().toISOString().split('T')[0], scores:[...S.scores], avg: Math.round(avg*10)/10, level:lv, feeling:S.feeling, note:document.getElementById('feelTxt')?.value||'' };
  S.history.push(entry);
  S.profile.lastScan = entry.date;

  // Build result UI
  const circ=document.getElementById('rsCircle');
  circ.style.background=`linear-gradient(135deg,${lc},${lc}bb)`;
  document.getElementById('rsNum').textContent=avg.toFixed(1);
  document.getElementById('rsLevel').textContent=lv;
  document.getElementById('rsDesc').textContent=`Skor rata-rata: ${avg.toFixed(1)} dari 10`;
  document.getElementById('rsInterp').textContent=interp;
  buildBars(); buildIntervensi(avg);

  // Show appreciation overlay
  const fn = S.profile.nama.split(' ')[0] || 'Anda';
  document.getElementById('appovName').textContent=`Terima kasih, ${fn}!`;
  document.getElementById('appovAffirm').textContent=AFFIRMATIONS[Math.floor(Math.random()*AFFIRMATIONS.length)];
  document.getElementById('appOverlay').style.display='flex';

  // Hide feeling page, show result
  document.getElementById('feelingPage').style.display='none';
  document.getElementById('resultPage').style.display='block';
  document.getElementById('resultPage').classList.add('active');

  updateProfileUI();
  updateProgressUI();
  buildCalendar();
}

function closeAppreciation() {
  document.getElementById('appOverlay').style.display='none';
}

function buildBars() {
  const shorts=['Kecemasan','Ketegangan','Ketakutan','Tidur','Kognitif','Suasana Hati','Otot','Indera','Kardio','Otonom'];
  document.getElementById('rsBars').innerHTML=S.scores.map((s,i)=>{
    const p=(s/10)*100;const bc=s<=3?'#7FB07A':s<=6?'#C9A96E':s<=8?'#C1704A':'#8B3A2A';
    return `<div class="bb"><span class="bb-l">${shorts[i]}</span><div class="bb-t"><div class="bb-f" style="width:0%;background:${bc}" data-t="${p}"></div></div><span class="bb-v">${s}</span></div>`;
  }).join('');
  setTimeout(()=>document.querySelectorAll('.bb-f').forEach(e=>e.style.width=e.dataset.t+'%'),100);
}

function buildIntervensi(avg) {
  let items=[], sub='';
  if(avg<=3){
    sub='Ansietas ringan — latihan mandiri rutin yang direkomendasikan:';
    items=[{tag:'Pernapasan',svg:null,name:'Deep Breathing',desc:'Teknik napas dalam 4-7-8 untuk menstimulasi sistem saraf parasimpatis. Lakukan 2x sehari, 5-10 menit per sesi.'},{tag:'Yoga',svg:'tree',name:'Stretching Yoga — Pose Pohon',desc:'Pose keseimbangan ringan untuk memusatkan pikiran dan meregangkan tubuh secara lembut.'},{tag:'Mindfulness',svg:null,name:'Mindfulness 5 Menit',desc:'Teknik kesadaran penuh dengan fokus pada napas dan sensasi tubuh saat ini selama 5 menit.'}];
  } else if(avg<=6){
    sub='Ansietas sedang — terapi somatik terstruktur yang direkomendasikan:';
    items=[{tag:'Yoga',svg:'warrior',name:'Yoga Flow Ringan — Warrior I',desc:'Rangkaian gerakan yoga ringan untuk melepaskan ketegangan fisik dan menstabilkan emosi.'},{tag:'Relaksasi',svg:null,name:'Body Scan Relaxation',desc:'Teknik body scan selama 15-20 menit untuk meningkatkan kesadaran tubuh dan melepaskan ketegangan.'},{tag:'Pernapasan',svg:null,name:'Breathing Meditation',desc:'Meditasi napas terstruktur 10-15 menit dengan fokus pada pola napas yang teratur.'}];
  } else if(avg<=8){
    sub='Ansietas berat — intervensi intensif yang direkomendasikan:';
    items=[{tag:'Yoga',svg:'child',name:'Restorative Yoga — Child Pose',desc:'Pose restoratif untuk mengaktifkan respons relaksasi sistem saraf. Tahan 3-5 menit sambil napas dalam.'},{tag:'Relaksasi',svg:null,name:'Guided Relaxation',desc:'Relaksasi terpandu 20-30 menit dengan visualisasi dan teknik PMR. Lakukan dengan pendampingan perawat.'},{tag:'Grounding',svg:null,name:'Grounding Exercise 5-4-3-2-1',desc:'Teknik grounding untuk mengatasi kecemasan akut dengan melibatkan seluruh panca indera secara sadar.'}];
  } else {
    sub='Ansietas sangat berat — stabilisasi dan konsultasi diperlukan:';
    items=[{tag:'Pernapasan',svg:null,name:'Teknik Stabilisasi Napas',desc:'Napas lambat terpandu dengan rasio 4-6 (tarik 4, hembuskan 6) untuk menenangkan sistem saraf darurat.'},{tag:'⚠️ Konsultasi',svg:null,name:'Rekomendasi Tenaga Kesehatan',desc:'Kondisi Anda memerlukan penanganan profesional. Segera hubungi dokter, psikiater, atau hotline kesehatan jiwa terdekat.'}];
  }
  document.getElementById('intervSubtitle').textContent=sub;
  document.getElementById('intervCards').innerHTML=items.map(it=>`
    <div class="interv-card">
      <div class="yoga-illus" style="overflow:hidden;">${it.svg&&YOGA_IMGS[it.svg]?'<img src="'+YOGA_IMGS[it.svg]+'" style="width:80px;height:80px;object-fit:contain;">':'<span style="font-size:1.6rem;">'+it.tag.split(' ')[0]+'</span>'}</div>
      <div class="interv-body">
        <div class="interv-tag">${it.tag}</div>
        <h4>${it.name}</h4>
        <p>${it.desc}</p>
      </div>
    </div>`).join('');
}

function resetScreening() {
  S.scores=Array(10).fill(null);S.feeling='';
  document.getElementById('resultPage').style.display='none';
  document.getElementById('resultPage').classList.remove('active');
  document.getElementById('feelingPage').style.display='none';
  document.getElementById('qContainer').style.display='block';
  document.querySelector('.progress-track').style.display='flex';
  document.getElementById('qProgFill').style.width='0%';
  document.getElementById('qProgLabel').textContent='0 / 10';
  buildQPages();
}

function goToTraining() {
  showRoom('training');
}

// ══════════════════════════════════════
//  TRAINING
// ══════════════════════════════════════
function buildTrainingUI() {
  // Breath cards
  document.getElementById('breathCards').innerHTML = EXERCISES.breath.map(ex=>`
    <div class="ex-card" onclick="openTimer('b','${ex.id}')">
      <div class="ex-icon">${ex.icon}</div>
      <div class="ex-name">${ex.name}</div>
      <div class="ex-dur">${ex.duration/60} menit</div>
    </div>`).join('');
  // Yoga cards with real images
  document.getElementById('yogaCards').innerHTML = EXERCISES.yoga.map(ex=>{
    const imgSrc = ex.svg && YOGA_IMGS[ex.svg] ? YOGA_IMGS[ex.svg] : null;
    const thumb = imgSrc
      ? `<img src="${imgSrc}" style="width:80px;height:70px;object-fit:contain;border-radius:8px;display:block;margin-bottom:.4rem;">`
      : `<div style="font-size:1.8rem;margin-bottom:.4rem;">${ex.icon}</div>`;
    return `<div class="ex-card" onclick="openTimer('y','${ex.id}')">${thumb}<div class="ex-name">${ex.name}</div><div class="ex-dur">${ex.duration/60} menit</div></div>`;
  }).join('');
  // Relax cards
  document.getElementById('relaxCards').innerHTML = EXERCISES.relax.map(ex=>`
    <div class="ex-card" onclick="openTimer('r','${ex.id}')">
      <div class="ex-icon">${ex.icon}</div>
      <div class="ex-name">${ex.name}</div>
      <div class="ex-dur">${ex.duration/60} menit</div>
    </div>`).join('');
}

function switchTab(t) {
  document.querySelectorAll('.tab-btn').forEach((b,i)=>{
    b.classList.toggle('active',['breath','yoga','relax','target'][i]===t);
  });
  document.querySelectorAll('.training-panel').forEach(p=>p.classList.remove('active'));
  document.getElementById('panel'+t.charAt(0).toUpperCase()+t.slice(1)).classList.add('active');
}

// Timer system (b = breath, y = yoga, r = relax)
// ══════════════════════════════════════
//  AUDIO ENGINE
// ══════════════════════════════════════
let audioCtx = null;
let ambientNodes = { gain: null, osc1: null, osc2: null, osc3: null };
let soundEnabled = { b: true, y: true, r: true };

function getAudioCtx() {
  if (!audioCtx) audioCtx = new (window.AudioContext || window.webkitAudioContext)();
  if (audioCtx.state === 'suspended') audioCtx.resume();
  return audioCtx;
}

// ── Lonceng / Bell ──
function playBell(type = 'start') {
  try {
    const ctx = getAudioCtx();
    const freqs = type === 'start' ? [528, 660, 792] : [396, 528, 660];
    freqs.forEach((freq, i) => {
      const osc = ctx.createOscillator();
      const gain = ctx.createGain();
      osc.connect(gain); gain.connect(ctx.destination);
      osc.type = 'sine';
      osc.frequency.setValueAtTime(freq, ctx.currentTime + i * 0.18);
      gain.gain.setValueAtTime(0, ctx.currentTime + i * 0.18);
      gain.gain.linearRampToValueAtTime(0.25, ctx.currentTime + i * 0.18 + 0.05);
      gain.gain.exponentialRampToValueAtTime(0.001, ctx.currentTime + i * 0.18 + 1.8);
      osc.start(ctx.currentTime + i * 0.18);
      osc.stop(ctx.currentTime + i * 0.18 + 2);
    });
  } catch(e) {}
}

// ── Soft ding (step change) ──
function playDing() {
  try {
    const ctx = getAudioCtx();
    const osc = ctx.createOscillator();
    const gain = ctx.createGain();
    osc.connect(gain); gain.connect(ctx.destination);
    osc.type = 'sine'; osc.frequency.value = 740;
    gain.gain.setValueAtTime(0.12, ctx.currentTime);
    gain.gain.exponentialRampToValueAtTime(0.001, ctx.currentTime + 0.9);
    osc.start(); osc.stop(ctx.currentTime + 0.9);
  } catch(e) {}
}

// ── Ambient music (layered sine drones) ──
function startAmbient() {
  try {
    const ctx = getAudioCtx();
    const masterGain = ctx.createGain();
    masterGain.gain.setValueAtTime(0, ctx.currentTime);
    masterGain.gain.linearRampToValueAtTime(0.07, ctx.currentTime + 3);
    masterGain.connect(ctx.destination);

    // Reverb-like convolver simulation using delays
    const delay1 = ctx.createDelay(2); delay1.delayTime.value = 0.4;
    const delay2 = ctx.createDelay(2); delay2.delayTime.value = 0.8;
    const fbGain1 = ctx.createGain(); fbGain1.gain.value = 0.35;
    const fbGain2 = ctx.createGain(); fbGain2.gain.value = 0.2;
    masterGain.connect(delay1); delay1.connect(fbGain1); fbGain1.connect(delay1); fbGain1.connect(masterGain);
    masterGain.connect(delay2); delay2.connect(fbGain2); fbGain2.connect(delay2); fbGain2.connect(masterGain);

    // Layered drone tones — pentatonic: C3, G3, C4, E4, G4
    const droneFreqs = [130.81, 196, 261.63, 329.63, 392];
    const oscs = droneFreqs.map((freq, i) => {
      const osc = ctx.createOscillator();
      const g = ctx.createGain();
      // Slight detune for warmth
      osc.frequency.value = freq * (1 + (i % 2 === 0 ? 0.002 : -0.002));
      osc.type = i < 2 ? 'sine' : 'triangle';
      g.gain.value = [0.4, 0.3, 0.25, 0.18, 0.15][i];
      osc.connect(g); g.connect(masterGain);
      osc.start();
      // Slow LFO tremolo
      const lfo = ctx.createOscillator();
      const lfoGain = ctx.createGain();
      lfo.frequency.value = 0.08 + i * 0.03;
      lfoGain.gain.value = 0.015;
      lfo.connect(lfoGain); lfoGain.connect(g.gain);
      lfo.start();
      return { osc, g, lfo };
    });

    ambientNodes = { gain: masterGain, oscs };
  } catch(e) {}
}

function stopAmbient() {
  try {
    if (!ambientNodes.gain) return;
    const ctx = getAudioCtx();
    ambientNodes.gain.gain.linearRampToValueAtTime(0, ctx.currentTime + 2.5);
    setTimeout(() => {
      try {
        ambientNodes.oscs?.forEach(n => { n.osc.stop(); n.lfo.stop(); });
        ambientNodes = { gain: null, oscs: null };
      } catch(e) {}
    }, 3000);
  } catch(e) {}
}

// ── Text-to-Speech (Bahasa Indonesia) ──
let ttsQueue = [];
let ttsBusy = false;
let ttsEnabled = true;

function speak(text, priority = false) {
  if (!ttsEnabled || !window.speechSynthesis) return;
  if (priority) {
    window.speechSynthesis.cancel();
    ttsQueue = [];
    ttsBusy = false;
  }
  ttsQueue.push(text);
  if (!ttsBusy) processTTS();
}

function processTTS() {
  if (!ttsQueue.length) { ttsBusy = false; return; }
  ttsBusy = true;
  const text = ttsQueue.shift();
  const utt = new SpeechSynthesisUtterance(text);
  const isEN = (typeof currentLang !== 'undefined' && currentLang === 'en');
  utt.lang = isEN ? 'en-US' : 'id-ID';
  utt.rate = 0.82;
  utt.pitch = 1.05;
  utt.volume = 0.95;
  const voices = window.speechSynthesis.getVoices();
  if (isEN) {
    const enVoice = voices.find(v => v.lang.startsWith('en') && v.localService) ||
                    voices.find(v => v.lang.startsWith('en'));
    if (enVoice) utt.voice = enVoice;
  } else {
    const idVoice = voices.find(v => v.lang.startsWith('id')) ||
                    voices.find(v => v.lang.startsWith('ms')) ||
                    voices.find(v => v.lang.startsWith('en') && v.localService);
    if (idVoice) utt.voice = idVoice;
  }
  utt.onend = () => { ttsBusy = false; setTimeout(processTTS, 350); };
  utt.onerror = () => { ttsBusy = false; setTimeout(processTTS, 350); };
  window.speechSynthesis.speak(utt);
}

// ── Step-specific voice guidance ──
const STEP_VOICE = {
  // Breathing
  'Duduk nyaman, tutup mata':                    'Duduk dengan nyaman. Pejamkan mata Anda perlahan.',
  'Tarik napas 4 hitungan':                      'Tarik napas... satu... dua... tiga... empat.',
  'Tahan 7 hitungan':                            'Tahan napas... satu... dua... tiga... empat... lima... enam... tujuh.',
  'Hembuskan 8 hitungan':                        'Hembuskan perlahan... satu... dua... tiga... empat... lima... enam... tujuh... delapan.',
  'Duduk tegak, rileks':                         'Duduk tegak. Rilekskan bahu Anda.',
  'Tahan 4 hitungan':                            'Tahan... satu... dua... tiga... empat.',
  'Hembuskan 4 hitungan':                        'Hembuskan... satu... dua... tiga... empat.',
  'Berbaring atau duduk':                        'Berbaring atau duduk dengan nyaman.',
  'Tangan di perut':                             'Letakkan tangan Anda di atas perut.',
  'Tarik napas — perut naik':                    'Tarik napas... rasakan perut Anda naik.',
  'Hembuskan — perut turun':                     'Hembuskan... rasakan perut Anda turun.',
  // Yoga
  'Berdiri tegak, titik berat pada satu kaki':   'Berdiri tegak. Pindahkan berat badan ke satu kaki.',
  'Tekuk lutut, letakkan kaki di paha dalam':    'Tekuk lutut. Letakkan telapak kaki di paha dalam.',
  'Tangan di depan dada atau atas kepala':       'Satukan tangan di depan dada. Atau angkat ke atas kepala.',
  'Tahan keseimbangan, napas teratur':           'Tahan posisi ini. Jaga napas tetap teratur dan tenang.',
  'Berlutut di matras':                          'Berlutut di atas matras. Luruskan punggung Anda.',
  'Duduk ke arah tumit':                         'Perlahan duduk ke arah tumit Anda.',
  'Julurkan tangan ke depan':                    'Julurkan kedua tangan ke depan di atas matras.',
  'Dahi menyentuh matras, napas dalam':          'Biarkan dahi menyentuh matras. Napas dalam dan lepaskan semua ketegangan.',
  'Langkah lebar ke depan':                      'Ambil langkah lebar ke depan dengan satu kaki.',
  'Lutut depan tekuk 90°':                       'Tekuk lutut depan hingga sembilan puluh derajat.',
  'Tangan di atas kepala':                       'Angkat kedua tangan lurus ke atas kepala.',
  'Pandang ke depan, napas stabil':              'Pandang lurus ke depan. Jaga napas tetap stabil.',
  'Berbaring dekat dinding':                     'Berbaring di dekat dinding. Bokong sedekat mungkin ke dinding.',
  'Angkat kaki ke dinding':                      'Angkat kedua kaki ke atas dinding. Biarkan tetap lurus.',
  'Tangan di samping tubuh':                     'Letakkan tangan di samping tubuh, telapak menghadap ke atas.',
  'Relaks total, napas dalam':                   'Relaks total. Napas dalam. Rasakan gravitasi yang menopang Anda.',
  'Duduk kaki lurus':                            'Duduk dengan kaki lurus ke depan.',
  'Tarik napas, tegakkan punggung':              'Tarik napas. Tegakkan punggung Anda.',
  'Hembuskan, condong ke depan':                 'Hembuskan. Perlahan condongkan tubuh ke depan.',
  'Pegang kaki atau betis':                      'Raih kaki atau betis Anda sesuai jangkauan. Jangan dipaksakan.',
  'Berbaring telentang nyaman':                  'Berbaring telentang dengan nyaman.',
  'Kaki terbuka selebar bahu':                   'Buka kaki selebar bahu. Biarkan jatuh ke samping secara alami.',
  'Tangan di samping, telapak ke atas':          'Letakkan tangan di samping tubuh, telapak menghadap ke atas.',
  'Tutup mata, lepas semua ketegangan':          'Pejamkan mata. Lepaskan semua ketegangan dari tubuh Anda.',
  // Relax
  'Berbaring nyaman':                            'Berbaring dengan nyaman. Atur posisi yang paling santai.',
  'Mulai dari ujung kaki':                       'Mulailah dari ujung kaki Anda. Rasakan setiap sensasinya.',
  'Rasakan setiap bagian tubuh':                 'Perlahan rasakan setiap bagian tubuh dari bawah ke atas.',
  'Lepaskan ketegangan perlahan':                'Lepaskan semua ketegangan secara perlahan.',
  'Keraskan otot kaki 5 detik':                  'Keraskan otot kaki Anda. Tahan selama lima detik.',
  'Lepaskan — rasakan perbedaannya':             'Lepaskan. Rasakan perbedaan antara tegang dan rileks.',
  'Naik ke betis, paha, perut':                  'Lanjutkan ke betis, kemudian paha, kemudian perut.',
  'Terus ke bahu, leher, wajah':                 'Terus ke bahu, leher, dan terakhir wajah Anda.',
  'Sebutkan 5 yang terlihat':                    'Sebutkan dalam hati lima hal yang bisa Anda lihat sekarang.',
  '4 yang dirasakan di tubuh':                   'Empat sensasi yang bisa Anda rasakan di tubuh Anda.',
  '3 yang didengar':                             'Tiga suara yang bisa Anda dengar di sekitar Anda.',
  '2 yang dicium, 1 yang dikecap':               'Dua aroma yang bisa Anda cium. Satu rasa yang bisa Anda kecap.',
  'Pegang benda di sekitar Anda':                'Pegang sebuah benda di sekitar Anda.',
  'Rasakan teksturnya':                          'Rasakan teksturnya. Halus, kasar, dingin, atau hangat?',
  'Deskripsikan dalam hati':                     'Deskripsikan benda itu dalam hati Anda secara detail.',
  'Tetap di momen saat ini':                     'Tetaplah di momen saat ini. Anda aman. Anda hadir.',
};

const STEP_VOICE_EN = {
  'Sit comfortably, close eyes':                 'Sit comfortably. Slowly close your eyes.',
  'Inhale for 4 counts':                         'Breathe in... one... two... three... four.',
  'Hold for 7 counts':                           'Hold your breath... one... two... three... four... five... six... seven.',
  'Exhale for 8 counts':                         'Exhale slowly... one... two... three... four... five... six... seven... eight.',
  'Sit upright, relax':                          'Sit upright. Relax your shoulders.',
  'Hold for 4 counts':                           'Hold... one... two... three... four.',
  'Exhale for 4 counts':                         'Exhale... one... two... three... four.',
  'Lie down or sit':                             'Lie down or sit comfortably.',
  'Hands on belly':                              'Place your hands on your belly.',
  'Inhale — belly rises':                        'Breathe in... feel your belly rise.',
  'Exhale — belly falls':                        'Exhale... feel your belly fall.',
  'Stand tall, weight on one foot':              'Stand tall. Shift your weight onto one foot.',
  'Bend knee, place foot on inner thigh':        'Bend your knee. Place your foot on your inner thigh.',
  'Hands at chest or above head':                'Bring your hands to your chest. Or raise them overhead.',
  'Hold balance, breathe steadily':              'Hold this position. Keep your breath steady and calm.',
  'Kneel on mat':                                'Kneel on the mat. Straighten your back.',
  'Sit back toward heels':                       'Slowly sit back toward your heels.',
  'Extend arms forward':                         'Extend both arms forward along the mat.',
  'Forehead touches mat, breathe deeply':        'Let your forehead rest on the mat. Breathe deeply and release all tension.',
  'Take a wide step forward':                    'Take a wide step forward with one foot.',
  'Front knee bends 90 degrees':                 'Bend your front knee to ninety degrees.',
  'Arms above head':                             'Raise both arms straight overhead.',
  'Look forward, breathe steadily':              'Look straight ahead. Keep your breath steady.',
  'Lie near wall':                               'Lie close to a wall. Bring your hips as close as possible.',
  'Raise legs up wall':                          'Raise both legs up the wall. Let them stay straight.',
  'Arms at sides':                               'Place your arms at your sides, palms facing up.',
  'Total relaxation, deep breaths':              'Total relaxation. Deep breaths. Feel gravity supporting you.',
  'Sit with legs straight':                      'Sit with your legs straight in front of you.',
  'Inhale, straighten back':                     'Inhale. Straighten your back.',
  'Exhale, lean forward':                        'Exhale. Slowly lean your body forward.',
  'Hold feet or calves':                         'Reach for your feet or calves as far as comfortable. Do not force it.',
  'Lie flat on back':                            'Lie flat on your back comfortably.',
  'Feet apart at shoulder width':                'Open your feet to shoulder width. Let them fall naturally to the sides.',
  'Hands at sides, palms up':                    'Place your hands at your sides, palms facing up.',
  'Close eyes, release all tension':             'Close your eyes. Release all tension from your body.',
  'Lie down comfortably':                        'Lie down comfortably. Find the most relaxed position.',
  'Start from toes':                             'Begin at your toes. Notice every sensation.',
  'Feel every part of body':                     'Slowly feel every part of your body from bottom to top.',
  'Release tension gradually':                   'Release all tension gradually.',
  'Tense leg muscles for 5 seconds':             'Tense your leg muscles. Hold for five seconds.',
  'Release — feel the difference':               'Release. Feel the difference between tension and relaxation.',
  'Move to calves, thighs, abdomen':             'Continue to your calves, then thighs, then abdomen.',
  'Continue to shoulders, neck, face':           'Continue to your shoulders, neck, and finally your face.',
  'Name 5 things you can see':                   'Silently name five things you can see right now.',
  '4 things felt in body':                       'Four sensations you can feel in your body.',
  '3 things heard':                              'Three sounds you can hear around you.',
  '2 scents, 1 taste':                           'Two scents you can smell. One taste you can notice.',
  'Hold an object nearby':                       'Hold an object nearby.',
  'Feel its texture':                            'Feel its texture. Smooth, rough, cold, or warm?',
  'Describe it silently':                        'Describe the object silently to yourself in detail.',
  'Stay in the present moment':                  'Stay in the present moment. You are safe. You are here.',
};

function speakStep(stepText) {
  const isEN = (typeof currentLang !== 'undefined' && currentLang === 'en');
  if (isEN) {
    // EN step text: lookup expanded script, else speak the text directly
    const script = STEP_VOICE_EN[stepText] || stepText;
    speak(script, true);
  } else {
    // ID step text: lookup expanded script, else speak the text directly
    const script = STEP_VOICE[stepText] || stepText;
    speak(script, true);
  }
}

function speakAffirmation(text) {
  speak(text);
}

// ── Sound toggle ──
function toggleSound(type) {
  soundEnabled[type] = !soundEnabled[type];
  const btn = document.getElementById(`soundToggle${type.toUpperCase()}`);
  if (btn) {
    btn.textContent = soundEnabled[type] ? 'ON' : 'OFF';
    btn.classList.toggle('active', soundEnabled[type]);
  }
  if (!soundEnabled[type]) {
    window.speechSynthesis?.cancel();
    stopAmbient();
  }
}

// ══════════════════════════════════════
//  TIMER SYSTEM (audio-integrated)
// ══════════════════════════════════════
const TID   = {b:'timerBox',  y:'timerBoxY',  r:'timerBoxR'};
const TNAME = {b:'timerName', y:'timerNameY', r:'timerNameR'};
const TSTEP = {b:'timerStep', y:'timerStepY', r:'timerStepR'};
const TCOUNT= {b:'timerCount',y:'timerCountY',r:'timerCountR'};
const TRING = {b:'timerRing', y:'timerRingY', r:'timerRingR'};
const TAFF  = {b:'affTicker', y:'affTickerY', r:'affTickerR'};
const TBTN  = {b:'btnTimerStart',y:'btnTimerStartY',r:'btnTimerStartR'};

let timerAffIdx = {b:0, y:0, r:0};
let lastStepIdx = {b:-1, y:-1, r:-1};

function openTimer(type, exId) {
  const pool = type==='b' ? EXERCISES.breath : type==='y' ? EXERCISES.yoga : EXERCISES.relax;
  const ex = pool.find(e=>e.id===exId);
  if (!ex) return;
  S.currentExercise[type] = ex;
  S.timerSec[type]   = ex.duration;
  S.timerTotal[type] = ex.duration;
  S.timerRunning[type] = false;
  lastStepIdx[type] = -1;
  const isEN = (typeof currentLang !== 'undefined' && currentLang === 'en');
  const steps = isEN && ex.steps_en ? ex.steps_en : ex.steps;
  document.getElementById(TNAME[type]).textContent = ex.name;
  document.getElementById(TSTEP[type]).textContent = steps[0];
  document.getElementById(TCOUNT[type]).textContent = ex.duration;
  document.getElementById(TAFF[type]).textContent = isEN ? 'Ready to begin...' : 'Siap memulai latihan...';
  document.getElementById(TBTN[type]).textContent = isEN ? '▶ Start' : '▶ Mulai';
  setRing(type, 1);
  document.getElementById(TID[type]).style.display = 'block';
  document.getElementById(TID[type]).scrollIntoView({behavior:'smooth'});
}

function setRing(type, frac) {
  const ring = document.getElementById(TRING[type]);
  if (ring) ring.style.strokeDashoffset = 427 * (1 - frac);
}

function toggleTimer()  { _toggleTimer('b'); }
function toggleTimerY() { _toggleTimer('y'); }
function toggleTimerR() { _toggleTimer('r'); }

function _toggleTimer(type) {
  if (S.timerRunning[type]) {
    // PAUSE
    clearInterval(S.timerIntervals[type]);
    S.timerRunning[type] = false;
    document.getElementById(TBTN[type]).textContent = '▶ Lanjutkan';
    if (soundEnabled[type]) {
      window.speechSynthesis?.cancel();
      stopAmbient();
      const isEN = (typeof currentLang !== 'undefined' && currentLang === 'en');
      speak(isEN ? 'Exercise paused.' : 'Latihan dijeda.');
    }
  } else {
    // START / RESUME
    S.timerRunning[type] = true;
    document.getElementById(TBTN[type]).textContent = '⏸ Jeda';
    timerAffIdx[type] = 0;

    if (soundEnabled[type]) {
      // Bell + welcome speech + ambient
      playBell('start');
      const ex = S.currentExercise[type];
      const isEN = (typeof currentLang !== 'undefined' && currentLang === 'en');
      const steps = isEN && ex.steps_en ? ex.steps_en : ex.steps;
      setTimeout(() => {
        speak(isEN ? `Starting ${ex.name}. ${steps[0]}` : `Memulai ${ex.name}. ${ex.steps[0]}`, true);
        setTimeout(() => speakStep(steps[0]), 600);
      }, 800);
      setTimeout(() => startAmbient(), 1200);
    }

    updateTimerAff(type);
    S.timerIntervals[type] = setInterval(() => tickTimer(type), 1000);
  }
}

function tickTimer(type) {
  S.timerSec[type]--;
  document.getElementById(TCOUNT[type]).textContent = S.timerSec[type];
  setRing(type, S.timerSec[type] / S.timerTotal[type]);

  const ex = S.currentExercise[type];
  if (ex) {
    const isEN = (typeof currentLang !== 'undefined' && currentLang === 'en');
    const steps = isEN && ex.steps_en ? ex.steps_en : ex.steps;
    const progress = 1 - S.timerSec[type] / S.timerTotal[type];
    const stepIdx  = Math.min(Math.floor(progress * steps.length), steps.length - 1);
    const stepText = steps[stepIdx];
    document.getElementById(TSTEP[type]).textContent = stepText;

    // Speak new step when it changes
    if (stepIdx !== lastStepIdx[type] && soundEnabled[type]) {
      lastStepIdx[type] = stepIdx;
      if (stepIdx > 0) playDing();
      setTimeout(() => { if (soundEnabled[type]) speakStep(stepText); }, stepIdx > 0 ? 700 : 0);
    }
  }

  // Speak affirmation every 25s
  if (S.timerSec[type] % 25 === 0 && S.timerSec[type] > 0) {
    timerAffIdx[type] = (timerAffIdx[type] + 1) % AFFIRMATIONS.length;
    updateTimerAff(type);
    if (soundEnabled[type]) {
      const affs = (typeof currentLang !== 'undefined' && currentLang === 'en') ? AFFIRMATIONS_EN : AFFIRMATIONS;
      setTimeout(() => speakAffirmation(affs[timerAffIdx[type] % affs.length]), 1500);
    }
  }

  if (S.timerSec[type] <= 0) finishTimer(type);
}

function updateTimerAff(type) {
  const el = document.getElementById(TAFF[type]);
  el.style.opacity = '0';
  const affs = (typeof currentLang !== 'undefined' && currentLang === 'en') ? AFFIRMATIONS_EN : AFFIRMATIONS;
  setTimeout(() => {
    el.textContent = affs[timerAffIdx[type] % affs.length];
    el.style.opacity = '1';
  }, 300);
}

function finishTimer(type) {
  clearInterval(S.timerIntervals[type]);
  S.timerRunning[type] = false;
  S.sessions++;
  S.todaySessions++;

  const isENf = (typeof currentLang !== 'undefined' && currentLang === 'en');
  document.getElementById(TBTN[type]).textContent = isENf ? '✓ Done!' : '✓ Selesai!';
  document.getElementById(TAFF[type]).textContent = isENf ? '🌸 Amazing! Training session complete.' : '🌸 Luar biasa! Sesi latihan selesai.';

  if (soundEnabled[type]) {
    stopAmbient();
    setTimeout(() => playBell('end'), 300);
    setTimeout(() => {
      const isEN = (typeof currentLang !== 'undefined' && currentLang === 'en');
      speak(isEN
        ? 'Amazing! You have completed this training session. Your body and mind thank you. You deserve this peace.'
        : 'Luar biasa! Anda telah menyelesaikan sesi latihan ini. Tubuh dan pikiran Anda berterima kasih. Anda layak mendapatkan ketenangan ini.', true);
    }, 1200);
  }

  setRing(type, 0);
  updateTargetUI();
  updateProfileUI();
}

function stopTimer()  { _stopTimer('b'); }
function stopTimerY() { _stopTimer('y'); }
function stopTimerR() { _stopTimer('r'); }

function _stopTimer(type) {
  clearInterval(S.timerIntervals[type]);
  S.timerRunning[type] = false;
  if (soundEnabled[type]) {
    window.speechSynthesis?.cancel();
    stopAmbient();
  }
  document.getElementById(TID[type]).style.display = 'none';
}

// ══════════════════════════════════════
//  TARGET
// ══════════════════════════════════════
function updateTargetUI() {
  const td=S.todaySessions, tot=S.sessions;
  document.getElementById('tgToday').textContent=td;
  document.getElementById('tgTotal').textContent=tot;
  document.getElementById('tgTodayBar').style.width=Math.min(td/2*100,100)+'%';
  document.getElementById('tgTotalBar').style.width=Math.min(tot/14*100,100)+'%';
  // streak dots (simulate last 7 days)
  const dots=document.getElementById('streakDots');
  const days=['Sen','Sel','Rab','Kam','Jum','Sab','Min'];
  dots.innerHTML=days.map((d,i)=>`<div class="s-dot${i<S.history.length||i===new Date().getDay()-1?' done':''}" title="${d}">${d}</div>`).join('');
}

// ══════════════════════════════════════
//  PROGRESS
// ══════════════════════════════════════
function updateProgressUI() {
  document.getElementById('pgTotalScan').textContent=S.history.length;
  document.getElementById('pgSessions').textContent=S.sessions;
  const avg=S.history.length?S.history.reduce((a,h)=>a+h.avg,0)/S.history.length:null;
  document.getElementById('pgAvgScore').textContent=avg?avg.toFixed(1):'—';
  buildHistoryList();
  buildCalendar();
}

function buildHistoryList() {
  const el=document.getElementById('historyList');
  if(!S.history.length){ el.innerHTML='<p style="font-size:.82rem;color:var(--txt3);font-style:italic;">Belum ada riwayat skrining.</p>'; return; }
  const lvColor={'Ansietas Ringan':'background:rgba(127,175,132,0.15);color:#5A8B5E;border:1px solid rgba(127,175,132,0.25)',
    'Ansietas Sedang':'background:rgba(201,169,110,0.15);color:#8A6820;border:1px solid rgba(201,169,110,0.25)',
    'Ansietas Berat':'background:rgba(193,112,74,0.15);color:#994020;border:1px solid rgba(193,112,74,0.25)',
    'Ansietas Sangat Berat':'background:rgba(139,58,42,0.15);color:#7A1A14;border:1px solid rgba(139,58,42,0.25)'};
  el.innerHTML=[...S.history].reverse().slice(0,10).map(h=>`
    <div class="hist-item">
      <span class="hist-date">${formatDate(h.date)}</span>
      <span class="hist-badge" style="${lvColor[h.level]||''}">${h.level}</span>
      ${h.feeling?`<span class="hist-feeling">${h.feeling}</span>`:''}
      <span class="hist-score">${h.avg}</span>
    </div>`).join('');
}

// ══════════════════════════════════════
//  CALENDAR
// ══════════════════════════════════════
function buildCalendar() {
  const y=S.calYear, m=S.calMonth;
  const mNames=['Januari','Februari','Maret','April','Mei','Juni','Juli','Agustus','September','Oktober','November','Desember'];
  document.getElementById('calTitle').textContent=`${mNames[m]} ${y}`;
  const grid=document.getElementById('calGrid');
  grid.innerHTML='';
  // day labels
  ['Min','Sen','Sel','Rab','Kam','Jum','Sab'].forEach(d=>{
    const el=document.createElement('div');
    el.className='cal-day-label'; el.textContent=d; grid.appendChild(el);
  });
  const first=new Date(y,m,1).getDay();
  for(let i=0;i<first;i++){
    const el=document.createElement('div'); el.className='cal-day empty'; grid.appendChild(el);
  }
  const daysInMonth=new Date(y,m+1,0).getDate();
  const today=new Date();
  const lvClass={'Ansietas Ringan':'anxiety-mild','Ansietas Sedang':'anxiety-mod','Ansietas Berat':'anxiety-sev','Ansietas Sangat Berat':'anxiety-ext'};
  for(let d=1;d<=daysInMonth;d++){
    const dateStr=`${y}-${String(m+1).padStart(2,'0')}-${String(d).padStart(2,'0')}`;
    const entry=S.history.filter(h=>h.date===dateStr).pop();
    const el=document.createElement('div');
    el.className='cal-day';
    if(entry){el.classList.add('has-data');el.classList.add(lvClass[entry.level]||'');}
    if(d===today.getDate()&&m===today.getMonth()&&y===today.getFullYear()) el.classList.add('today');
    el.innerHTML=`${d}${entry?`<span class="cal-day-score">${entry.avg}</span>`:''}`;
    grid.appendChild(el);
  }
}
function calPrev(){S.calMonth--;if(S.calMonth<0){S.calMonth=11;S.calYear--;}buildCalendar();}
function calNext(){S.calMonth++;if(S.calMonth>11){S.calMonth=0;S.calYear++;}buildCalendar();}


// ══════════════════════════════════════
//  NURSE PORTAL DATA & LOGIC
// ══════════════════════════════════════

// ── Dummy patient data ──
const PATIENTS = [
  { id:'P001', nama:'Siti Rahayu',    usia:34, gender:'Perempuan', tglLahir:'1990-03-15',
    skor:[7,6,5,7,8,6,5,4,6,5], lastSkor:5, lastDate:'2024-03-10', sesi:12 },
  { id:'P002', nama:'Budi Santoso',   usia:28, gender:'Laki-laki', tglLahir:'1996-07-22',
    skor:[9,9,8,8,9,7,8,7,8,6], lastSkor:6, lastDate:'2024-03-09', sesi:8  },
  { id:'P003', nama:'Dewi Lestari',   usia:41, gender:'Perempuan', tglLahir:'1983-11-05',
    skor:[3,4,3,2,3,4,3,2,3,2], lastSkor:2, lastDate:'2024-03-11', sesi:20 },
  { id:'P004', nama:'Ahmad Fauzi',    usia:55, gender:'Laki-laki', tglLahir:'1969-01-18',
    skor:[6,5,6,7,6,5,6,5,5,4], lastSkor:4, lastDate:'2024-03-08', sesi:15 },
  { id:'P005', nama:'Rina Putri',     usia:22, gender:'Perempuan', tglLahir:'2002-09-30',
    skor:[8,9,8,9,10,9,8,9,8,7],lastSkor:7, lastDate:'2024-03-11', sesi:5  },
  { id:'P006', nama:'Hendra Wijaya',  usia:47, gender:'Laki-laki', tglLahir:'1977-06-12',
    skor:[4,5,4,3,4,5,4,3,4,3], lastSkor:3, lastDate:'2024-03-07', sesi:18 },
];

let nurseNotes   = [];
let nurseInterv  = [];
let nurseJadwal  = [];
let nurseLoggedIn = false;

// ── Role toggle ──
function switchRole(role) {
  document.getElementById('panelPasien').style.display  = role === 'pasien'  ? 'block' : 'none';
  document.getElementById('panelPerawat').style.display = role === 'perawat' ? 'block' : 'none';
  document.getElementById('roleTabPasien').classList.toggle('active',  role === 'pasien');
  document.getElementById('roleTabPerawat').classList.toggle('active', role === 'perawat');
}

// ── Nurse login ──
function submitNurseLogin() {
  const id   = document.getElementById('nurseId').value.trim().toUpperCase();
  const pass = document.getElementById('nursePass').value;
  const err  = document.getElementById('nurseErr');
  err.textContent = '';
  if (id === 'NURSE01' && pass === 'perawat123') {
    nurseLoggedIn = true;
    document.getElementById('nurseName').textContent = 'Ns. Admin';
    document.getElementById('nurseRole').textContent = 'Perawat Klinis';
    document.getElementById('nurseAvatar').textContent = 'N';
    document.getElementById('sCover').classList.remove('active');
    document.getElementById('sNurse').classList.add('active');
    initNursePortal();
  } else {
    err.textContent = 'ID atau password salah. Coba: NURSE01 / perawat123';
  }
}

function doNurseLogout() {
  nurseLoggedIn = false;
  document.getElementById('sNurse').classList.remove('active');
  document.getElementById('sCover').classList.add('active');
  switchRole('pasien');
}

// ── Nurse room nav ──
function showNurseRoom(r) {
  document.querySelectorAll('.nroom').forEach(el => el.classList.remove('active'));
  document.querySelectorAll('[data-nroom]').forEach(el => el.classList.remove('active'));
  document.getElementById('nroom' + r.charAt(0).toUpperCase() + r.slice(1)).classList.add('active');
  document.querySelector('[data-nroom="' + r + '"]')?.classList.add('active');
  if (r === 'tren') renderTrenChart();
}

// ── Helpers ──
function getLevel(s) {
  if (currentLang === 'en') {
    if (s <= 3) return 'Mild';
    if (s <= 6) return 'Moderate';
    if (s <= 8) return 'Severe';
    return 'Very Severe';
  }
  if (s <= 3) return 'Ringan';
  if (s <= 6) return 'Sedang';
  if (s <= 8) return 'Berat';
  return 'Sangat Berat';
}
function getLevelBadge(s) {
  const l = getLevel(s);
  const cls = l === 'Ringan' ? 'badge-ringan' : l === 'Sedang' ? 'badge-sedang' : l === 'Berat' ? 'badge-berat' : 'badge-sangat';
  return `<span class="ptable-badge ${cls}">${l}</span>`;
}
function getLevelColor(s) {
  if (s <= 3) return '#7FAF84';
  if (s <= 6) return '#c9a740';
  if (s <= 8) return '#C26B48';
  return '#8b3a2a';
}

// ── Init all nurse UI ──
function initNursePortal() {
  renderDashboard();
  renderTabelPasien(PATIENTS);
  populatePasienSelects();
  renderDaftarCatatan();
  renderDaftarIntervensi();
  renderDaftarJadwal();
  renderIntervCheckGrid();
  // Set today's date on date fields
  const today = new Date().toISOString().split('T')[0];
  ['catatTgl','intervTgl','jadwalTgl'].forEach(id => {
    const el = document.getElementById(id); if(el) el.value = today;
  });
}

// ── DASHBOARD ──
function renderDashboard() {
  const total = PATIENTS.length;
  const ringan = PATIENTS.filter(p => getLevel(p.lastSkor) === 'Ringan').length;
  const sedang = PATIENTS.filter(p => getLevel(p.lastSkor) === 'Sedang').length;
  const berat  = PATIENTS.filter(p => getLevel(p.lastSkor) === 'Berat' || getLevel(p.lastSkor) === 'Sangat Berat').length;
  const avgSkor = (PATIENTS.reduce((a,p) => a + p.lastSkor, 0) / total).toFixed(1);

  document.getElementById('nurseDashStats').innerHTML = `
    <div class="nurse-stat">
      <div class="nurse-stat-num">${total}</div>
      <div class="nurse-stat-label">Total Pasien</div>
    </div>
    <div class="nurse-stat">
      <div class="nurse-stat-num" style="color:var(--sage2)">${ringan}</div>
      <div class="nurse-stat-label">Ansietas Ringan</div>
      <span class="nurse-stat-badge" style="background:rgba(127,175,132,0.18);color:#3d7a45;">Terkontrol</span>
    </div>
    <div class="nurse-stat">
      <div class="nurse-stat-num" style="color:#c9a740">${sedang}</div>
      <div class="nurse-stat-label">Ansietas Sedang</div>
      <span class="nurse-stat-badge" style="background:rgba(194,169,72,0.18);color:#7a5c00;">Perhatian</span>
    </div>
    <div class="nurse-stat">
      <div class="nurse-stat-num" style="color:var(--terra)">${berat}</div>
      <div class="nurse-stat-label">Berat / Sangat Berat</div>
      <span class="nurse-stat-badge" style="background:rgba(194,107,72,0.18);color:#8a3a1a;">Prioritas</span>
    </div>`;

  // Prioritas
  const prior = [...PATIENTS].sort((a,b) => b.lastSkor - a.lastSkor).slice(0,3);
  document.getElementById('nursePrioritas').innerHTML = prior.map(p => `
    <div style="display:flex;align-items:center;justify-content:space-between;padding:0.6rem 0;border-bottom:1px solid var(--cream2);">
      <div>
        <span style="font-weight:600;color:var(--bark);font-size:0.85rem;">${p.nama}</span>
        <span style="font-size:0.75rem;color:var(--txt3);margin-left:0.5rem;">${p.id} · Usia ${p.usia}</span>
      </div>
      <div style="display:flex;align-items:center;gap:0.6rem;">
        <span style="font-family:'Playfair Display',serif;font-size:1.2rem;font-weight:700;color:var(--terra);">${p.lastSkor}</span>
        ${getLevelBadge(p.lastSkor)}
      </div>
    </div>`).join('');

  // Charts
  setTimeout(() => {
    renderDonutChart();
    renderMiniTrenChart();
  }, 100);
}

function renderDonutChart() {
  const canvas = document.getElementById('chartDistribusi');
  if (!canvas) return;
  const ctx = canvas.getContext('2d');
  const counts = [
    PATIENTS.filter(p => getLevel(p.lastSkor)==='Ringan').length,
    PATIENTS.filter(p => getLevel(p.lastSkor)==='Sedang').length,
    PATIENTS.filter(p => getLevel(p.lastSkor)==='Berat').length,
    PATIENTS.filter(p => getLevel(p.lastSkor)==='Sangat Berat').length,
  ];
  const colors = ['#7FAF84','#c9a740','#C26B48','#8b3a2a'];
  const labels = ['Ringan','Sedang','Berat','Sangat Berat'];
  const total = counts.reduce((a,b)=>a+b,0);
  const cx = canvas.width/2, cy = canvas.height/2, r = Math.min(cx,cy)-20;
  ctx.clearRect(0,0,canvas.width,canvas.height);
  let angle = -Math.PI/2;
  counts.forEach((c,i) => {
    const slice = (c/total)*2*Math.PI;
    ctx.beginPath(); ctx.moveTo(cx,cy);
    ctx.arc(cx,cy,r,angle,angle+slice);
    ctx.closePath(); ctx.fillStyle = colors[i]; ctx.fill();
    // label
    const mid = angle + slice/2;
    const lx = cx + Math.cos(mid)*(r*0.65), ly = cy + Math.sin(mid)*(r*0.65);
    ctx.fillStyle='white'; ctx.font='bold 11px DM Sans'; ctx.textAlign='center'; ctx.textBaseline='middle';
    if(c>0) ctx.fillText(c, lx, ly);
    angle += slice;
  });
  // legend
  ctx.font='10px DM Sans'; ctx.textBaseline='top';
  labels.forEach((l,i) => {
    const lx=10, ly=10+i*16;
    ctx.fillStyle=colors[i]; ctx.fillRect(lx,ly,10,10);
    ctx.fillStyle='#5C4830'; ctx.textAlign='left'; ctx.fillText(l,lx+14,ly+1);
  });
}

function renderMiniTrenChart() {
  const canvas = document.getElementById('chartTren');
  if (!canvas) return;
  const ctx = canvas.getContext('2d');
  const days = ['Sen','Sel','Rab','Kam','Jum','Sab','Min'];
  const data = days.map((_,i) => {
    return (PATIENTS.reduce((a,p)=>a+p.skor[i],0)/PATIENTS.length).toFixed(1)*1;
  });
  const W=canvas.width, H=canvas.height, pad=30;
  const maxV=10, minV=0;
  ctx.clearRect(0,0,W,H);
  // grid lines
  ctx.strokeStyle='#EDE5D8'; ctx.lineWidth=1;
  [2,4,6,8,10].forEach(v => {
    const y=H-pad-(v/maxV)*(H-2*pad);
    ctx.beginPath(); ctx.moveTo(pad,y); ctx.lineTo(W-10,y); ctx.stroke();
    ctx.fillStyle='#8A7560'; ctx.font='9px DM Sans'; ctx.textAlign='right';
    ctx.fillText(v,pad-4,y+3);
  });
  // line
  const pts = data.map((v,i)=>({ x: pad+(i/(days.length-1))*(W-pad-10), y: H-pad-(v/maxV)*(H-2*pad) }));
  ctx.beginPath(); ctx.moveTo(pts[0].x,pts[0].y);
  pts.slice(1).forEach(p=>ctx.lineTo(p.x,p.y));
  ctx.strokeStyle='#B8906A'; ctx.lineWidth=2; ctx.stroke();
  // dots
  pts.forEach((p,i)=>{
    ctx.beginPath(); ctx.arc(p.x,p.y,3,0,2*Math.PI);
    ctx.fillStyle='#B8906A'; ctx.fill();
    ctx.fillStyle='#3D2B14'; ctx.font='9px DM Sans'; ctx.textAlign='center';
    ctx.fillText(days[i], p.x, H-12);
  });
}

// ── TABEL PASIEN ──
function renderTabelPasien(list) {
  document.getElementById('tabelPasien').innerHTML = `
    <table class="ptable">
      <thead><tr>
        <th>ID</th><th>Nama Pasien</th><th>Usia</th><th>Gender</th>
        <th>Skor Terakhir</th><th>Level</th><th>Sesi</th><th>Tgl Skrining</th><th>Aksi</th>
      </tr></thead>
      <tbody>${list.map(p => {
        const idx = PATIENTS.indexOf(p);
        return `<tr>
          <td><code style="font-size:0.72rem;">${p.id}</code></td>
          <td><strong>${p.nama}</strong></td>
          <td>${p.usia} th</td>
          <td>${p.gender}</td>
          <td style="font-family:'Playfair Display',serif;font-size:1.1rem;font-weight:700;color:${getLevelColor(p.lastSkor)}">${p.lastSkor}</td>
          <td>${getLevelBadge(p.lastSkor)}</td>
          <td>${p.sesi} sesi</td>
          <td style="font-size:0.75rem;">${p.lastDate}</td>
          <td style="white-space:nowrap;">
            <button class="btn-edit-row" onclick="openEditModal(${idx})">✏️ Edit</button>
            <button class="btn-del-row" onclick="hapusPasien(${idx})">🗑️</button>
          </td>
        </tr>`;
      }).join('')}</tbody>
    </table>`;
}

// ── Edit patient modal ──
function openEditModal(idx) {
  const p = PATIENTS[idx];
  if (!p) return;
  document.getElementById('editPasienIdx').value = idx;
  document.getElementById('editModalTitle').textContent = `✏️ Edit — ${p.nama}`;
  document.getElementById('epNama').value      = p.nama;
  document.getElementById('epId').value        = p.id;
  document.getElementById('epUsia').value      = p.usia;
  document.getElementById('epGender').value    = p.gender;
  document.getElementById('epTglLahir').value  = p.tglLahir || '';
  document.getElementById('epLastDate').value  = p.lastDate || '';
  document.getElementById('epLastSkor').value  = p.lastSkor;
  document.getElementById('epSesi').value      = p.sesi;
  document.getElementById('epSkorHistory').value = p.skor.join(',');
  document.getElementById('editMsg').textContent = '';
  document.getElementById('editModal').classList.add('open');
}

function openAddModal() {
  const nextId = 'P' + String(PATIENTS.length + 1).padStart(3,'0');
  document.getElementById('editPasienIdx').value = -1;
  document.getElementById('editModalTitle').textContent = '➕ Tambah Pasien Baru';
  document.getElementById('epNama').value      = '';
  document.getElementById('epId').value        = nextId;
  document.getElementById('epUsia').value      = '';
  document.getElementById('epGender').value    = 'Perempuan';
  document.getElementById('epTglLahir').value  = '';
  document.getElementById('epLastDate').value  = new Date().toISOString().split('T')[0];
  document.getElementById('epLastSkor').value  = '5';
  document.getElementById('epSesi').value      = '0';
  document.getElementById('epSkorHistory').value = '5';
  document.getElementById('editMsg').textContent = '';
  document.getElementById('editModal').classList.add('open');
}

function closeEditModal() {
  document.getElementById('editModal').classList.remove('open');
}

function simpanEditPasien() {
  const idx     = parseInt(document.getElementById('editPasienIdx').value);
  const nama    = document.getElementById('epNama').value.trim();
  const id      = document.getElementById('epId').value.trim().toUpperCase();
  const usia    = parseInt(document.getElementById('epUsia').value);
  const gender  = document.getElementById('epGender').value;
  const tglLahir= document.getElementById('epTglLahir').value;
  const lastDate= document.getElementById('epLastDate').value;
  const lastSkor= parseInt(document.getElementById('epLastSkor').value);
  const sesi    = parseInt(document.getElementById('epSesi').value);
  const skorRaw = document.getElementById('epSkorHistory').value.split(',').map(s=>parseInt(s.trim())).filter(n=>!isNaN(n)&&n>=1&&n<=10);

  if (!nama || !id || isNaN(usia) || isNaN(lastSkor)) {
    document.getElementById('editMsg').style.color='var(--terra)';
    document.getElementById('editMsg').textContent = 'Nama, ID, Usia, dan Skor wajib diisi.';
    return;
  }

  const pasienObj = { id, nama, usia, gender, tglLahir, lastSkor, lastDate, sesi, skor: skorRaw.length ? skorRaw : [lastSkor] };

  if (idx === -1) {
    PATIENTS.push(pasienObj);
  } else {
    PATIENTS[idx] = pasienObj;
  }

  document.getElementById('editMsg').style.color='var(--sage2)';
  document.getElementById('editMsg').textContent = '✓ Data berhasil disimpan!';
  setTimeout(() => {
    closeEditModal();
    filterPasien();
    populatePasienSelects();
    renderDashboard();
  }, 800);
}

function hapusPasien(idx) {
  const p = PATIENTS[idx];
  if (!p) return;
  if (!confirm(`Hapus data pasien "${p.nama}" (${p.id})? Tindakan ini tidak dapat dibatalkan.`)) return;
  PATIENTS.splice(idx, 1);
  filterPasien();
  populatePasienSelects();
  renderDashboard();
}

function filterPasien() {
  const q = document.getElementById('searchPasien').value.toLowerCase();
  const lv = document.getElementById('filterLevel').value;
  const list = PATIENTS.filter(p =>
    p.nama.toLowerCase().includes(q) &&
    (lv === '' || getLevel(p.lastSkor) === lv)
  );
  renderTabelPasien(list);
}

// ── CATATAN SOAP ──
function populatePasienSelects() {
  const opts = PATIENTS.map(p=>`<option value="${p.id}">${p.nama} (${p.id})</option>`).join('');
  ['catatPasienSel','intervPasienSel','jadwalPasienSel','trenPasienSel'].forEach(id=>{
    const el = document.getElementById(id); if(el) el.innerHTML = opts;
  });
}

function simpanCatatan() {
  const pid = document.getElementById('catatPasienSel').value;
  const tgl = document.getElementById('catatTgl').value;
  const S_  = document.getElementById('catatS').value.trim();
  const O_  = document.getElementById('catatO').value.trim();
  const A_  = document.getElementById('catatA').value.trim();
  const P_  = document.getElementById('catatP').value.trim();
  if (!S_ && !O_) { document.getElementById('msgCatat').style.color='var(--terra)'; document.getElementById('msgCatat').textContent='Subjektif dan Objektif wajib diisi.'; return; }
  const pasien = PATIENTS.find(p=>p.id===pid);
  nurseNotes.unshift({ pid, nama: pasien?.nama||pid, tgl, S:S_, O:O_, A:A_, P:P_ });
  ['catatS','catatO','catatA','catatP'].forEach(id=>{ const el=document.getElementById(id); if(el) el.value=''; });
  document.getElementById('msgCatat').style.color='var(--sage2)';
  document.getElementById('msgCatat').textContent='✓ Catatan SOAP berhasil disimpan.';
  setTimeout(()=>document.getElementById('msgCatat').textContent='',2500);
  renderDaftarCatatan();
}

function renderDaftarCatatan() {
  const el = document.getElementById('daftarCatatan');
  if (!nurseNotes.length) { el.innerHTML='<p style="color:var(--txt3);font-size:0.82rem;">Belum ada catatan.</p>'; return; }
  el.innerHTML = nurseNotes.map((n,i)=>`
    <div class="soap-item">
      <div class="soap-header">
        <span class="soap-pasien">📝 ${n.nama}</span>
        <span class="soap-tgl">${n.tgl}</span>
      </div>
      <div class="soap-body">
        <div class="soap-field"><label>S — Subjektif</label><p>${n.S||'—'}</p></div>
        <div class="soap-field"><label>O — Objektif</label><p>${n.O||'—'}</p></div>
        <div class="soap-field"><label>A — Assessment</label><p>${n.A||'—'}</p></div>
        <div class="soap-field"><label>P — Planning</label><p>${n.P||'—'}</p></div>
      </div>
    </div>`).join('');
}

// ── INTERVENSI ──
const INTERV_LIST = [
  'Latihan napas dalam (4-7-8)','Box Breathing','Napas Diafragma',
  'Tree Pose (Pose Pohon)','Child Pose','Warrior I','Savasana',
  'Body Scan Relaxation','PMR (Relaksasi Otot Progresif)',
  'Mindfulness 5-4-3-2-1','Grounding Teknik','Edukasi manajemen stres',
  'Konseling dukungan emosional','Kolaborasi dengan psikiater',
];

function renderIntervCheckGrid() {
  const el = document.getElementById('intervCheckGrid');
  if (!el) return;
  el.innerHTML = INTERV_LIST.map((item,i)=>`
    <label class="interv-check">
      <input type="checkbox" id="ichk${i}"> ${item}
    </label>`).join('');
}

function simpanIntervensi() {
  const pid = document.getElementById('intervPasienSel').value;
  const tgl = document.getElementById('intervTgl').value;
  const dx  = document.getElementById('intervDx').value.trim();
  const tuj = document.getElementById('intervTujuan').value.trim();
  const tamb= document.getElementById('intervTambahan').value.trim();
  const checked = INTERV_LIST.filter((_,i)=>document.getElementById('ichk'+i)?.checked);
  if (!dx) { document.getElementById('msgInterv').style.color='var(--terra)'; document.getElementById('msgInterv').textContent='Diagnosis keperawatan wajib diisi.'; return; }
  const pasien = PATIENTS.find(p=>p.id===pid);
  nurseInterv.unshift({ pid, nama:pasien?.nama||pid, tgl, dx, tuj, intervensi:checked, tamb });
  document.getElementById('intervDx').value='';
  document.getElementById('intervTujuan').value='';
  document.getElementById('intervTambahan').value='';
  INTERV_LIST.forEach((_,i)=>{ const el=document.getElementById('ichk'+i); if(el) el.checked=false; });
  document.getElementById('msgInterv').style.color='var(--sage2)';
  document.getElementById('msgInterv').textContent='✓ Rencana intervensi berhasil disimpan.';
  setTimeout(()=>document.getElementById('msgInterv').textContent='',2500);
  renderDaftarIntervensi();
}

function renderDaftarIntervensi() {
  const el = document.getElementById('daftarIntervensi');
  if (!nurseInterv.length) { el.innerHTML='<p style="color:var(--txt3);font-size:0.82rem;">Belum ada rencana intervensi.</p>'; return; }
  el.innerHTML = nurseInterv.map(n=>`
    <div class="soap-item" style="border-left-color:var(--warm);">
      <div class="soap-header">
        <span class="soap-pasien">💊 ${n.nama}</span>
        <span class="soap-tgl">${n.tgl}</span>
      </div>
      <p style="font-size:0.8rem;color:var(--txt2);margin-bottom:0.4rem;"><strong>Dx:</strong> ${n.dx}</p>
      ${n.tuj?`<p style="font-size:0.78rem;color:var(--txt3);margin-bottom:0.5rem;"><strong>Tujuan:</strong> ${n.tuj}</p>`:''}
      <div style="display:flex;flex-wrap:wrap;gap:0.3rem;">${n.intervensi.map(i=>`<span style="background:rgba(127,175,132,0.15);color:var(--sage2);padding:0.2rem 0.55rem;border-radius:20px;font-size:0.72rem;">✓ ${i}</span>`).join('')}</div>
      ${n.tamb?`<p style="font-size:0.75rem;color:var(--txt3);margin-top:0.4rem;">+${n.tamb}</p>`:''}
    </div>`).join('');
}

// ── JADWAL ──
function tambahJadwal() {
  const pid  = document.getElementById('jadwalPasienSel').value;
  const tgl  = document.getElementById('jadwalTgl').value;
  const wkt  = document.getElementById('jadwalWaktu').value;
  const jns  = document.getElementById('jadwalJenis').value;
  const dur  = document.getElementById('jadwalDurasi').value;
  const cat  = document.getElementById('jadwalCatatan').value.trim();
  if (!tgl || !wkt) { document.getElementById('msgJadwal').style.color='var(--terra)'; document.getElementById('msgJadwal').textContent='Tanggal dan waktu wajib diisi.'; return; }
  const pasien = PATIENTS.find(p=>p.id===pid);
  nurseJadwal.push({ pid, nama:pasien?.nama||pid, tgl, wkt, jns, dur, cat });
  nurseJadwal.sort((a,b)=>(a.tgl+a.wkt).localeCompare(b.tgl+b.wkt));
  document.getElementById('jadwalCatatan').value='';
  document.getElementById('msgJadwal').style.color='var(--sage2)';
  document.getElementById('msgJadwal').textContent='✓ Jadwal berhasil ditambahkan.';
  setTimeout(()=>document.getElementById('msgJadwal').textContent='',2500);
  renderDaftarJadwal();
}

function renderDaftarJadwal() {
  const el = document.getElementById('daftarJadwal');
  if (!nurseJadwal.length) { el.innerHTML='<p style="color:var(--txt3);font-size:0.82rem;">Belum ada jadwal.</p>'; return; }
  el.innerHTML = nurseJadwal.map((j,i)=>{
    const d = new Date(j.tgl);
    const day = d.toLocaleDateString('id-ID',{weekday:'short'});
    const date= d.getDate();
    return `<div class="jadwal-item">
      <div class="jadwal-date">${day}<span>${date}</span></div>
      <div class="jadwal-info">
        <div class="jadwal-pasien-name">${j.nama}</div>
        <div class="jadwal-detail">🕐 ${j.wkt} · 🧘 ${j.jns} · ⏱ ${j.dur} menit${j.cat?' · '+j.cat:''}</div>
      </div>
      <button class="btn-del" onclick="hapusJadwal(${i})">🗑️</button>
    </div>`;
  }).join('');
}

function hapusJadwal(i) {
  nurseJadwal.splice(i,1);
  renderDaftarJadwal();
}

// ── TREN CHART ──
function renderTrenChart() {
  const pid    = document.getElementById('trenPasienSel')?.value;
  const period = parseInt(document.getElementById('trenPeriode')?.value||'30');
  const pasien = PATIENTS.find(p=>p.id===pid);
  if (!pasien) return;

  const canvas = document.getElementById('chartTrenPasien');
  if (!canvas) return;
  const ctx = canvas.getContext('2d');
  const skor = pasien.skor.slice(-Math.min(period,pasien.skor.length));
  const labels = skor.map((_,i)=>`H-${skor.length-i}`);

  const W=canvas.width, H=canvas.height, padL=35, padB=25, padR=15, padT=15;
  ctx.clearRect(0,0,W,H);

  // grid & axes
  ctx.strokeStyle='#EDE5D8'; ctx.lineWidth=1;
  [2,4,6,8,10].forEach(v=>{
    const y=H-padB-(v/10)*(H-padT-padB);
    ctx.beginPath(); ctx.moveTo(padL,y); ctx.lineTo(W-padR,y); ctx.stroke();
    ctx.fillStyle='#8A7560'; ctx.font='9px DM Sans'; ctx.textAlign='right';
    ctx.fillText(v,padL-4,y+3);
  });

  // area fill
  const pts = skor.map((v,i)=>({
    x: padL+(i/(skor.length-1||1))*(W-padL-padR),
    y: H-padB-(v/10)*(H-padT-padB)
  }));
  ctx.beginPath(); ctx.moveTo(pts[0].x, H-padB);
  pts.forEach(p=>ctx.lineTo(p.x,p.y));
  ctx.lineTo(pts[pts.length-1].x, H-padB); ctx.closePath();
  ctx.fillStyle='rgba(184,144,106,0.12)'; ctx.fill();

  // line
  ctx.beginPath(); ctx.moveTo(pts[0].x,pts[0].y);
  pts.slice(1).forEach(p=>ctx.lineTo(p.x,p.y));
  ctx.strokeStyle='#B8906A'; ctx.lineWidth=2.5; ctx.stroke();

  // dots & labels
  pts.forEach((p,i)=>{
    const c = getLevelColor(skor[i]);
    ctx.beginPath(); ctx.arc(p.x,p.y,4,0,2*Math.PI);
    ctx.fillStyle=c; ctx.fill();
    ctx.strokeStyle='white'; ctx.lineWidth=1.5; ctx.stroke();
    ctx.fillStyle='#3D2B14'; ctx.font='8px DM Sans'; ctx.textAlign='center';
    ctx.fillText(labels[i], p.x, H-8);
  });

  // summary
  const avg = (skor.reduce((a,b)=>a+b,0)/skor.length).toFixed(1);
  const min = Math.min(...skor), max = Math.max(...skor);
  const trend = skor[skor.length-1] < skor[0] ? '📉 Membaik' : skor[skor.length-1] > skor[0] ? '📈 Meningkat' : '➡️ Stabil';
  document.getElementById('trenSummaryCard').innerHTML = `
    <h4 class="nurse-card-title">📋 Ringkasan — ${pasien.nama}</h4>
    <div class="tren-summary-grid">
      <div class="tren-sum-item"><div class="tren-sum-val">${avg}</div><div class="tren-sum-lbl">Rata-rata Skor</div></div>
      <div class="tren-sum-item"><div class="tren-sum-val" style="color:var(--sage2)">${min}</div><div class="tren-sum-lbl">Skor Terendah</div></div>
      <div class="tren-sum-item"><div class="tren-sum-val" style="color:var(--terra)">${max}</div><div class="tren-sum-lbl">Skor Tertinggi</div></div>
    </div>
    <p style="text-align:center;margin-top:0.75rem;font-size:0.85rem;font-weight:600;color:var(--bark);">${trend}</p>`;
}

// ── CETAK / EXPORT ──
function cetakLaporan() {
  const pid = document.getElementById('trenPasienSel')?.value;
  const pasien = PATIENTS.find(p=>p.id===pid);
  const nama = pasien?.nama || 'Semua Pasien';
  document.title = 'Laporan Calm Space — ' + nama;
  window.print();
  setTimeout(()=>document.title='Calm Space — Somatic Anxiety Care',1000);
}

// ── YOGA IMAGE DATA (base64) ──
const YOGA_IMG_TREE = "data:image/jpeg;base64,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";
const YOGA_IMG_SAVASANA = "data:image/jpeg;base64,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";
const YOGA_IMG_SEATED = "data:image/jpeg;base64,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";
const YOGA_IMG_LEGS = "data:image/jpeg;base64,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";
const YOGA_IMG_WARRIOR = "data:image/jpeg;base64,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";
const YOGA_IMG_CHILD = "data:image/jpeg;base64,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";
</script>

<!-- ══════════════ NURSE APP SHELL ══════════════ -->
<div class="screen" id="sNurse">
  <!-- Nurse Sidebar -->
  <div class="sidebar nurse-sidebar">
    <div class="sidebar-brand">
      <div class="s-title"><em>Calm</em> Space</div>
      <div class="s-sub">Portal Perawat</div>
    </div>
    <button class="nav-item active" onclick="showNurseRoom('dashboard')" data-nroom="dashboard">
      <span class="nav-icon">📊</span> <span data-i18n="navDashboard">Dashboard</span>
    </button>
    <button class="nav-item" onclick="showNurseRoom('pasien')" data-nroom="pasien">
      <span class="nav-icon">📋</span> <span data-i18n="navDataPasien">Data Pasien</span>
    </button>
    <button class="nav-item" onclick="showNurseRoom('catatan')" data-nroom="catatan">
      <span class="nav-icon">📝</span> <span data-i18n="navCatatan">Catatan & Evaluasi</span>
    </button>
    <button class="nav-item" onclick="showNurseRoom('intervensi')" data-nroom="intervensi">
      <span class="nav-icon">💊</span> <span data-i18n="navIntervensi">Rencana Intervensi</span>
    </button>
    <button class="nav-item" onclick="showNurseRoom('jadwal')" data-nroom="jadwal">
      <span class="nav-icon">📅</span> <span data-i18n="navJadwal">Jadwal Latihan</span>
    </button>
    <button class="nav-item" onclick="showNurseRoom('tren')" data-nroom="tren">
      <span class="nav-icon">📈</span> <span data-i18n="navTren">Tren Kecemasan</span>
    </button>
    <div class="sidebar-spacer"></div>
    <div class="sidebar-user">
      <div class="user-avatar" id="nurseAvatar">N</div>
      <div class="user-meta">
        <div class="user-name" id="nurseName">Perawat</div>
        <div class="user-email" id="nurseRole">Tenaga Kesehatan</div>
      </div>
      <button class="btn-logout" title="Keluar" onclick="doNurseLogout()">⏻</button>
    </div>
  </div>

  <!-- Nurse Main Content -->
  <div class="main-content">

    <!-- ── ROOM: DASHBOARD ── -->
    <div class="nroom active" id="nroomDashboard">
      <div class="room-header">
        <p class="room-tag">Portal Perawat</p>
        <h2 class="room-title">Dashboard Ringkasan</h2>
        <p class="room-subtitle">Statistik kondisi pasien secara keseluruhan</p>
      </div>
      <div class="nurse-stat-grid" id="nurseDashStats"></div>
      <div style="display:grid;grid-template-columns:1fr 1fr;gap:1rem;margin-top:1rem;" id="nurseDashCharts">
        <div class="nurse-card">
          <h4 class="nurse-card-title">📊 Distribusi Level Ansietas</h4>
          <canvas id="chartDistribusi" height="200"></canvas>
        </div>
        <div class="nurse-card">
          <h4 class="nurse-card-title">📈 Rata-rata Skor per Hari</h4>
          <canvas id="chartTren" height="200"></canvas>
        </div>
      </div>
      <div class="nurse-card" style="margin-top:1rem;">
        <h4 class="nurse-card-title">🚨 Pasien Prioritas (Skor Tinggi)</h4>
        <div id="nursePrioritas"></div>
      </div>
    </div>

    <!-- ── ROOM: DATA PASIEN ── -->
    <div class="nroom" id="nroomPasien">
      <div class="room-header">
        <p class="room-tag">Portal Perawat</p>
        <h2 class="room-title">Data Pasien</h2>
        <p class="room-subtitle">Rekam medis dan hasil skrining semua pasien</p>
      </div>
      <div class="nurse-search-row">
        <input class="form-input" id="searchPasien" oninput="filterPasien()" placeholder="🔍 Cari nama pasien..." style="flex:1;">
        <select class="form-input" id="filterLevel" onchange="filterPasien()" style="max-width:160px;">
          <option value="" data-i18n-opt="optAll">Semua Level</option>
          <option value="Ringan" data-i18n-opt="optRingan">Ringan</option>
          <option value="Sedang" data-i18n-opt="optSedang">Sedang</option>
          <option value="Berat" data-i18n-opt="optBerat">Berat</option>
          <option value="Sangat Berat" data-i18n-opt="optSangat">Sangat Berat</option>
        </select>
        <button class="btn-add-pasien" onclick="openAddModal()">➕ Tambah Pasien</button>
      </div>
      <div id="tabelPasien"></div>
    </div>

    <!-- ── ROOM: CATATAN ── -->
    <div class="nroom" id="nroomCatatan">
      <div class="room-header">
        <p class="room-tag">Portal Perawat</p>
        <h2 class="room-title">Catatan & Evaluasi</h2>
        <p class="room-subtitle">Tambah catatan klinis per pasien</p>
      </div>
      <div class="nurse-card">
        <div class="form-row" style="display:grid;grid-template-columns:1fr 1fr;gap:0.75rem;margin-bottom:0.85rem;">
          <div>
            <label class="form-label">Pilih Pasien</label>
            <select class="form-input" id="catatPasienSel"></select>
          </div>
          <div>
            <label class="form-label">Tanggal Evaluasi</label>
            <input class="form-input" type="date" id="catatTgl">
          </div>
        </div>
        <div class="form-group">
          <label class="form-label">Subjektif (S)</label>
          <textarea class="form-input" id="catatS" rows="2" placeholder="Keluhan pasien..."></textarea>
        </div>
        <div class="form-group">
          <label class="form-label">Objektif (O)</label>
          <textarea class="form-input" id="catatO" rows="2" placeholder="Hasil observasi & skor HARS..."></textarea>
        </div>
        <div class="form-group">
          <label class="form-label">Assessment (A)</label>
          <textarea class="form-input" id="catatA" rows="2" placeholder="Analisis kondisi..."></textarea>
        </div>
        <div class="form-group">
          <label class="form-label">Planning (P)</label>
          <textarea class="form-input" id="catatP" rows="2" placeholder="Rencana tindakan..."></textarea>
        </div>
        <button class="btn-primary" onclick="simpanCatatan()">💾 Simpan Catatan SOAP</button>
        <p id="msgCatat" style="font-size:0.78rem;color:var(--sage2);margin-top:0.5rem;"></p>
      </div>
      <div id="daftarCatatan" style="margin-top:1rem;"></div>
    </div>

    <!-- ── ROOM: INTERVENSI ── -->
    <div class="nroom" id="nroomIntervensi">
      <div class="room-header">
        <p class="room-tag">Portal Perawat</p>
        <h2 class="room-title">Rencana Intervensi</h2>
        <p class="room-subtitle">Susun rencana terapi somatik per pasien</p>
      </div>
      <div class="nurse-card">
        <div class="form-row" style="display:grid;grid-template-columns:1fr 1fr;gap:0.75rem;margin-bottom:0.85rem;">
          <div>
            <label class="form-label">Pilih Pasien</label>
            <select class="form-input" id="intervPasienSel"></select>
          </div>
          <div>
            <label class="form-label">Periode Intervensi</label>
            <input class="form-input" type="date" id="intervTgl">
          </div>
        </div>
        <div class="form-group">
          <label class="form-label">Diagnosis Keperawatan</label>
          <input class="form-input" id="intervDx" placeholder="Contoh: Ansietas b.d. stresor situasional">
        </div>
        <div class="form-group">
          <label class="form-label">Tujuan & Kriteria Hasil</label>
          <textarea class="form-input" id="intervTujuan" rows="2" placeholder="Pasien mampu menunjukkan..."></textarea>
        </div>
        <div class="form-group">
          <label class="form-label">Intervensi Keperawatan</label>
          <div class="interv-checkbox-grid" id="intervCheckGrid"></div>
        </div>
        <div class="form-group">
          <label class="form-label">Intervensi Tambahan</label>
          <textarea class="form-input" id="intervTambahan" rows="2" placeholder="Intervensi lain yang diperlukan..."></textarea>
        </div>
        <button class="btn-primary" onclick="simpanIntervensi()">💾 Simpan Rencana Intervensi</button>
        <p id="msgInterv" style="font-size:0.78rem;color:var(--sage2);margin-top:0.5rem;"></p>
      </div>
      <div id="daftarIntervensi" style="margin-top:1rem;"></div>
    </div>

    <!-- ── ROOM: JADWAL ── -->
    <div class="nroom" id="nroomJadwal">
      <div class="room-header">
        <p class="room-tag">Portal Perawat</p>
        <h2 class="room-title">Jadwal Sesi Latihan</h2>
        <p class="room-subtitle">Atur jadwal latihan somatik untuk pasien</p>
      </div>
      <div class="nurse-card" style="margin-bottom:1rem;">
        <div class="form-row" style="display:grid;grid-template-columns:1fr 1fr 1fr;gap:0.75rem;">
          <div>
            <label class="form-label">Pasien</label>
            <select class="form-input" id="jadwalPasienSel"></select>
          </div>
          <div>
            <label class="form-label">Tanggal</label>
            <input class="form-input" type="date" id="jadwalTgl">
          </div>
          <div>
            <label class="form-label">Waktu</label>
            <input class="form-input" type="time" id="jadwalWaktu">
          </div>
        </div>
        <div class="form-row" style="display:grid;grid-template-columns:1fr 1fr;gap:0.75rem;margin-top:0.75rem;">
          <div>
            <label class="form-label">Jenis Latihan</label>
            <select class="form-input" id="jadwalJenis">
              <option>Deep Breathing 4-7-8</option>
              <option>Box Breathing</option>
              <option>Napas Perut</option>
              <option>Pose Pohon (Tree Pose)</option>
              <option>Child Pose</option>
              <option>Warrior I</option>
              <option>Legs Up the Wall</option>
              <option>Savasana</option>
              <option>Body Scan</option>
              <option>PMR</option>
              <option>Mindfulness 5-4-3-2-1</option>
              <option>Grounding Teknik</option>
            </select>
          </div>
          <div>
            <label class="form-label">Durasi (menit)</label>
            <input class="form-input" type="number" id="jadwalDurasi" value="15" min="5" max="60">
          </div>
        </div>
        <div class="form-group" style="margin-top:0.75rem;">
          <label class="form-label">Catatan</label>
          <input class="form-input" id="jadwalCatatan" placeholder="Instruksi khusus untuk sesi ini...">
        </div>
        <button class="btn-primary" onclick="tambahJadwal()">📅 Tambah Jadwal</button>
        <p id="msgJadwal" style="font-size:0.78rem;color:var(--sage2);margin-top:0.5rem;"></p>
      </div>
      <div id="daftarJadwal"></div>
    </div>

    <!-- ── ROOM: TREN ── -->
    <div class="nroom" id="nroomTren">
      <div class="room-header">
        <p class="room-tag">Portal Perawat</p>
        <h2 class="room-title">Tren Kecemasan</h2>
        <p class="room-subtitle">Grafik perkembangan skor ansietas pasien dari waktu ke waktu</p>
      </div>
      <div class="nurse-card" style="margin-bottom:1rem;">
        <div style="display:flex;gap:0.75rem;align-items:center;flex-wrap:wrap;">
          <select class="form-input" id="trenPasienSel" onchange="renderTrenChart()" style="max-width:200px;"></select>
          <select class="form-input" id="trenPeriode" onchange="renderTrenChart()" style="max-width:160px;">
            <option value="7">7 Hari Terakhir</option>
            <option value="30" selected>30 Hari Terakhir</option>
            <option value="90">3 Bulan</option>
          </select>
          <button class="btn-primary" onclick="cetakLaporan()" style="margin-left:auto;">🖨️ Cetak / Export PDF</button>
        </div>
      </div>
      <div class="nurse-card">
        <canvas id="chartTrenPasien" height="160"></canvas>
      </div>
      <div class="nurse-card" style="margin-top:1rem;" id="trenSummaryCard"></div>
    </div>

  </div><!-- /main-content -->
</div><!-- /sNurse -->


<!-- ══ NURSE EDIT PATIENT MODAL ══ -->
<div class="modal-overlay" id="editModal">
  <div class="modal-box">
    <div class="modal-header">
      <span class="modal-title" id="editModalTitle">✏️ Edit Data Pasien</span>
      <button class="modal-close" onclick="closeEditModal()">✕</button>
    </div>
    <input type="hidden" id="editPasienIdx">
    <div class="modal-grid">
      <div class="form-group">
        <label class="form-label">Nama Lengkap</label>
        <input class="form-input" id="epNama" placeholder="Nama pasien">
      </div>
      <div class="form-group">
        <label class="form-label">ID Pasien</label>
        <input class="form-input" id="epId" placeholder="P007">
      </div>
      <div class="form-group">
        <label class="form-label">Usia</label>
        <input class="form-input" type="number" id="epUsia" min="1" max="120">
      </div>
      <div class="form-group">
        <label class="form-label">Gender</label>
        <select class="form-input" id="epGender">
          <option>Laki-laki</option>
          <option>Perempuan</option>
          <option>Lainnya</option>
        </select>
      </div>
      <div class="form-group">
        <label class="form-label">Tanggal Lahir</label>
        <input class="form-input" type="date" id="epTglLahir">
      </div>
      <div class="form-group">
        <label class="form-label">Tanggal Skrining Terakhir</label>
        <input class="form-input" type="date" id="epLastDate">
      </div>
      <div class="form-group">
        <label class="form-label">Skor Terakhir (1–10)</label>
        <input class="form-input" type="number" id="epLastSkor" min="1" max="10">
      </div>
      <div class="form-group">
        <label class="form-label">Total Sesi Latihan</label>
        <input class="form-input" type="number" id="epSesi" min="0">
      </div>
    </div>
    <div class="form-group" style="margin-top:0.25rem;">
      <label class="form-label">Riwayat Skor (pisahkan koma, maks 10)</label>
      <input class="form-input" id="epSkorHistory" placeholder="5,6,7,5,6,5,4,5,4,3">
    </div>
    <div class="modal-foot">
      <button class="btn-cancel" onclick="closeEditModal()">Batal</button>
      <button class="btn-save" onclick="simpanEditPasien()">💾 Simpan Perubahan</button>
    </div>
    <p id="editMsg" style="font-size:0.75rem;color:var(--sage2);margin-top:0.5rem;text-align:center;"></p>
  </div>
</div>

</body>
</html>
