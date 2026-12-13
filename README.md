# -/* 스로인 시뮬레이터: 물리 계산(sim)과 화면 로직이 한 파일에 있습니다. */
(function(){
var G=9.81,K=0.0133;
function $(id){return document.getElementById(id);}
function sim(v,deg,h,u,drag,w,loss,rpm){var om=(rpm||0)*Math.PI/30;v=v*(1-(loss||0)*Math.sin(deg*Math.PI/180));w=w||0;
  var a=deg*Math.PI/180,vx=v*Math.cos(a)+u,vy=v*Math.sin(a),x=0,y=h,t=0,dt=0.004,k=drag?K:0,mh=h,pts=[[0,h]];
  while(t<20){
    var rx=vx-w,s=Math.hypot(rx,vy);
    var cl=drag&&s>0?Math.min(0.35,om*0.11/s):0,kl=0.053*cl*s;vx+=(-k*s*rx-kl*vy)*dt;vy+=(-G-k*s*vy+kl*rx)*dt;
    var nx=x+vx*dt,ny=y+vy*dt; t+=dt;
    if(ny<=0){var f=y/(y-ny);x=x+(nx-x)*f;t-=dt*(1-f);pts.push([x,0]);break;}
    x=nx;y=ny;if(y>mh)mh=y;pts.push([x,y]);
  }
  return {range:x,t:t,mh:mh,pts:pts};
}
var S={},anim=null,userL=null;
function css(n){return getComputedStyle(document.documentElement).getPropertyValue(n).trim();}
function fit(c){var d=window.devicePixelRatio||1,w=c.clientWidth,h=c.clientHeight;if(c.width!==Math.round(w*d)||c.height!==Math.round(h*d)){c.width=Math.round(w*d);c.height=Math.round(h*d);}var g=c.getContext("2d");g.setTransform(d,0,0,d,0,0);return {g:g,w:w,h:h};}
function read(){return {v:+$("v").value,a:+$("ang").value,h:+$("h").value,u:+$("u").value,d:$("drag").checked,tg:+$("tgt").value,w:+$("wind").value,l:userL!==null?userL:($("loss").checked?0.15:0),s:+$("rpm").value};}
function update(){
  var p=read();
  $("vo").textContent=p.v.toFixed(1)+" m/s";$("rpmo").textContent=p.s+" rpm";$("ango").textContent=p.a.toFixed(1)+"°";
  $("ho").textContent=p.h.toFixed(2)+" m";$("uo").textContent=p.u.toFixed(1)+" m/s";
  $("wind").disabled=!p.d;var cur=sim(p.v,p.a,p.h,p.u,p.d,p.w,p.l,p.s),calm=sim(p.v,p.a,p.h,p.u,p.d,0,p.l,p.s),scan=[],bi=0,i,a;
  for(i=0;i<=180;i++){a=i*0.5;var r=sim(p.v,a,p.h,p.u,p.d,p.w,p.l,p.s).range;scan.push(r);if(r>scan[bi])bi=i;}
  var oa=bi*0.5,opt=sim(p.v,oa,p.h,p.u,p.d,p.w,p.l,p.s);
  S={p:p,cur:cur,opt:opt,oa:oa,scan:scan};
  $("r1").textContent=cur.range.toFixed(1)+" m";
  $("r2").textContent=cur.t.toFixed(2)+" 초";
  $("r3").textContent=cur.mh.toFixed(1)+" m";
  $("r4").textContent=oa.toFixed(1)+"°";
  $("r5").textContent=opt.range.toFixed(1)+" m";
  $("r6").textContent=(opt.range-cur.range).toFixed(1)+" m";var dw=cur.range-calm.range,ds=cur.range-sim(p.v,p.a,p.h,p.u,p.d,p.w,p.l,0).range;$("r8").textContent=(ds>=0?"+":"")+ds.toFixed(1)+" m";renderSens(p,cur);$("r7").textContent=(dw>=0?"+":"")+dw.toFixed(1)+" m";$("windo").textContent=(p.w>0?"뒷바람 ":p.w<0?"맞바람 ":"")+Math.abs(p.w).toFixed(1);
  var sols=[];
  for(i=1;i<scan.length;i++){var d0=scan[i-1]-p.tg,d1=scan[i]-p.tg;if(d0===0)sols.push((i-1)*0.5);else if(d0*d1<0)sols.push((i-1)*0.5+0.5*d0/(d0-d1));}
  var el=$("tres");
  if(!sols.length)el.textContent="이 속도로는 "+p.tg+"m에 닿지 않아요. 최대 "+opt.range.toFixed(1)+"m입니다.";
  else{var lo=sols[0],hi=sols[sols.length-1];el.textContent=lo===hi||sols.length===1?p.tg+"m 지점: "+lo.toFixed(1)+"°":p.tg+"m 지점: 낮게 "+lo.toFixed(1)+"° (빠르고 낮은 공), 높게 "+hi.toFixed(1)+"° (느리고 높은 공)";}
  draw(null);drawChart();
}
function draw(ball){
  var c=$("main"),o=fit(c),g=o.g,W=o.w,H=o.h,ml=34,mb=30,mt=12,mr=16;
  var xm=Math.max(40,Math.ceil(Math.max(S.cur.range,S.opt.range)*1.06/5)*5);
  var ym=Math.max(6,Math.max(S.cur.mh,S.opt.mh)*1.12);
  var sc=Math.min((W-ml-mr)/xm,(H-mb-mt)/ym),gy=H-mb;
  function X(x){return ml+x*sc;}function Y(y){return gy-y*sc;}
  g.clearRect(0,0,W,H);g.fillStyle=css("--sky");g.fillRect(0,0,W,H);
  g.fillStyle=css("--grass");g.fillRect(0,gy,W,H-gy);
  g.strokeStyle=css("--chalk");g.fillStyle=css("--chalk");g.font="12px sans-serif";g.textAlign="center";g.lineWidth=1;
  var step=xm>60?10:5;
  for(var m=0;m<=xm;m+=step){g.globalAlpha=.9;g.beginPath();g.moveTo(X(m),gy);g.lineTo(X(m),gy+6);g.stroke();g.fillText(m+"m",X(m),gy+20);g.globalAlpha=.12;g.beginPath();g.moveTo(X(m),mt);g.lineTo(X(m),gy);g.stroke();}
  g.globalAlpha=1;
  function path(r,col,dash){g.beginPath();g.setLineDash(dash);g.strokeStyle=col;g.lineWidth=2.5;r.pts.forEach(function(q,i){var px=X(q[0]),py=Y(q[1]);if(i)g.lineTo(px,py);else g.moveTo(px,py);});g.stroke();g.setLineDash([]);}
  if(Math.abs(S.oa-S.p.a)>0.3)path(S.opt,css("--opt"),[7,5]);
  path(S.cur,css("--cur"),[]);
  g.strokeStyle=css("--ink");g.lineWidth=3;g.beginPath();g.moveTo(X(0),gy);g.lineTo(X(0),Y(S.p.h));g.stroke();
  g.fillStyle=css("--cur");g.beginPath();g.arc(X(S.cur.range),gy,5,0,7);g.fill();
  if(ball){g.fillStyle="#fff";g.strokeStyle=css("--ink");g.lineWidth=2;g.beginPath();g.arc(X(ball[0]),Y(ball[1])-6,7,0,7);g.fill();g.stroke();}
}
function drawChart(){
  var c=$("chart"),o=fit(c),g=o.g,W=o.w,H=o.h,ml=8,mb=18,mt=8,mr=8,sc=S.scan,mx=Math.max.apply(null,sc)*1.08||1;
  g.clearRect(0,0,W,H);
  function X(a){return ml+a/90*(W-ml-mr);}function Y(r){return H-mb-r/mx*(H-mb-mt);}
  g.strokeStyle=css("--line");g.fillStyle=css("--mute");g.font="11px sans-serif";g.textAlign="center";g.lineWidth=1;
  for(var a=0;a<=90;a+=15){g.beginPath();g.moveTo(X(a),mt);g.lineTo(X(a),H-mb);g.stroke();g.fillText(a+"°",X(a),H-4);}
  g.beginPath();g.strokeStyle=css("--ink");g.lineWidth=2;sc.forEach(function(r,i){var px=X(i*0.5),py=Y(r);if(i)g.lineTo(px,py);else g.moveTo(px,py);});g.stroke();
  function dot(a,r,col){g.fillStyle=col;g.beginPath();g.arc(X(a),Y(r),5,0,7);g.fill();}
  dot(S.oa,S.opt.range,css("--opt"));dot(S.p.a,S.cur.range,css("--cur"));
}
function throwBall(){
  var pts=S.cur.pts,t0=null,dt=0.004;
  if(window.matchMedia("(prefers-reduced-motion: reduce)").matches){draw(pts[pts.length-1]);return;}
  var id=anim={};
  function f(ts){if(anim!==id)return;if(t0===null)t0=ts;var i=Math.floor((ts-t0)/1000/dt);
    if(i>=pts.length-1){draw(pts[pts.length-1]);return;}draw(pts[i]);requestAnimationFrame(f);}
  requestAnimationFrame(f);
}
function bestR(v,h,drag,l){var m=0;for(var a=4;a<=70;a+=3){var r=sim(v,a,h,0,drag,0,l).range;if(r>m)m=r;}return m;}
function calib(){userL=null;$("fres").textContent="";var ht=+$("ht").value,D=+$("dist").value,drag=$("drag").checked,l=$("loss").checked?0.15:0,h=Math.min(2.8,Math.max(1.5,ht/100*1.25)),lo=3,hi=60;
 for(var i=0;i<22;i++){var m=(lo+hi)/2;if(bestR(m,h,drag,l)<D)lo=m;else hi=m;}
 $("h").value=h;$("v").value=Math.min(40,(lo+hi)/2);update();$("ang").value=S.oa;update();}
["v","ang","h","u","rpm","wind","tgt"].forEach(function(id){$(id).addEventListener("input",function(){anim=null;update();});});
["ht","dist","drag","loss"].forEach(function(id){$(id).addEventListener("input",function(){anim=null;calib();});});
$("throw").addEventListener("click",throwBall);
$("best").addEventListener("click",function(){$("ang").value=S.oa;anim=null;update();});
window.addEventListener("resize",function(){draw(null);drawChart();});
function addRow(a,d){var r=document.createElement("div");r.className="mr";r.innerHTML='<input type="number" class="ma" min="5" max="85" step="1" placeholder="각도" value="'+(a||"")+'"> ° <input type="number" class="md" min="1" max="80" step="0.1" placeholder="비거리" value="'+(d||"")+'"> m';$("mrows").appendChild(r);}
function fm(x){return (x>=0?"+":"")+x.toFixed(1);}
function renderSens(p,cur){
 var it=[["던지는 속도 ±1 m/s",function(d){return sim(p.v+d,p.a,p.h,p.u,p.d,p.w,p.l,p.s).range;}],["각도 ±3°",function(d){return sim(p.v,p.a+3*d,p.h,p.u,p.d,p.w,p.l,p.s).range;}],["릴리스 높이 ±0.1 m",function(d){return sim(p.v,p.a,p.h+0.1*d,p.u,p.d,p.w,p.l,p.s).range;}],["백스핀 ±30 rpm",function(d){return sim(p.v,p.a,p.h,p.u,p.d,p.w,p.l,Math.max(0,p.s+30*d)).range;}],["바람 ±2 m/s",function(d){return sim(p.v,p.a,p.h,p.u,p.d,p.w+2*d,p.l,p.s).range;}]];
 var rows=it.map(function(t){return [t[0],t[1](-1)-cur.range,t[1](1)-cur.range];}),mx=0.01;
 rows.forEach(function(r){mx=Math.max(mx,Math.abs(r[1]),Math.abs(r[2]));});
 rows.sort(function(a,b){return Math.max(Math.abs(b[1]),Math.abs(b[2]))-Math.max(Math.abs(a[1]),Math.abs(a[2]));});
 function bar(v,col){var w=Math.abs(v)/mx*50;return '<b class="sbar" style="left:'+(v>=0?50:50-w)+'%;width:'+w+'%;background:'+col+'"></b>';}
 var h="";
 rows.forEach(function(r){h+='<div class="srow"><span>'+r[0]+'</span><div class="strack"><i class="sc"></i>'+bar(r[1],"var(--opt)")+bar(r[2],"var(--cur)")+'</div><span>'+fm(r[1])+" / "+fm(r[2])+" m</span></div>";});
 $("sens").innerHTML=h+'<p class="hint">비거리에 가장 큰 영향을 주는 것은 "'+rows[0][0]+'"이에요. (각 줄의 숫자는 내렸을 때 / 올렸을 때)</p>';
}
function optA(rpm){var b=0,br=0;for(var a=20;a<=60;a+=0.5){var r=sim(18,a,2.3,0,true,0,0,rpm).range;if(r>br){br=r;b=a;}}return [b,br];}
function renderVal(){
 var rows=[[0,"약 40°"],[120,"약 35°"],[240,"—"]],h='<table class="vt"><tr><th>백스핀</th><th>논문</th><th>이 시뮬레이터</th><th>최대 비거리</th></tr>';
 rows.forEach(function(r){var o=optA(r[0]);h+='<tr><td>'+r[0]+' rpm ('+(r[0]/60)+'회전/초)</td><td>'+r[1]+'</td><td>'+o[0].toFixed(1)+'°</td><td>'+o[1].toFixed(1)+' m</td></tr>';});
 $("val").innerHTML=h+'</table>';
}
renderVal();
[20,30,40,50].forEach(function(a){addRow(a,"");});
$("addrow").addEventListener("click",function(){addRow("","");});
$("fit").addEventListener("click",function(){
 var rows=[].slice.call(document.querySelectorAll(".mr")).map(function(r){return [+r.querySelector(".ma").value,+r.querySelector(".md").value];}).filter(function(x){return x[0]>0&&x[1]>0;});
 var el=$("fres"),angs={};rows.forEach(function(x){angs[x[0]]=1;});
 if(rows.length<3||Object.keys(angs).length<3){el.textContent="서로 다른 각도로 던진 기록이 3개 이상 필요해요.";return;}
 var p=read(),best=null,v,c,i,a;
 for(v=6;v<=40;v+=0.25)for(c=0;c<=0.4;c+=0.02){var e=0;for(i=0;i<rows.length;i++){var d=sim(v,rows[i][0],p.h,0,p.d,0,c,p.s).range-rows[i][1];e+=d*d;}if(!best||e<best.e)best={e:e,v:v,c:c};}
 var rms=Math.sqrt(best.e/rows.length),oa=0,or=0;
 for(a=5;a<=60;a+=0.5){var r=sim(best.v,a,p.h,0,p.d,0,best.c,p.s).range;if(r>or){or=r;oa=a;}}
 userL=best.c;$("v").value=best.v;$("ang").value=oa;update();
 el.innerHTML="내 기록에 맞춘 값: 수평 투척 속도 "+best.v.toFixed(1)+" m/s, 90°에서 힘 감소 "+Math.round(best.c*100)+"%, 평균 오차 "+rms.toFixed(1)+" m.<br><b>내 최적 각도는 약 "+oa.toFixed(1)+"°, 예상 비거리 "+or.toFixed(1)+" m</b>예요. 위 그래프에도 반영했어요."+(rms>2?"<br>기록과 모델의 차이가 커요. 각도와 비거리를 다시 확인해 보세요.":"");
});
calib();
update();
})();
