<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Mini Running Game</title>
  <style>
    body { margin: 0; overflow: hidden; background: linear-gradient(#7ecbff, #ffffff); font-family: sans-serif; }
    canvas { background: #a7f3a7; display: block; }
    #score { position: absolute; top: 10px; left: 10px; background: rgba(255,255,255,0.7); padding: 10px 20px; border-radius: 10px; font-size: 20px; font-weight: bold; }
  </style>
</head>
<body>
  <div id="score">Score: 0</div>
  <canvas id="game" width="800" height="400"></canvas>

  <script>
    const canvas = document.getElementById('game');
    const ctx = canvas.getContext('2d');

    // Characters including SJ_DRAGON
    const characters = ['pushpa', 'rocky', 'bahubali', 'jawan', 'SJ_DRAGON'];
    let characterSkin = 'pushpa';

    let player = { x: 50, y: 300, width: 40, height: 40, dy: 0, lane: 1, jumping: false };
    let lanes = [260, 300, 340];
    let gravity = 0.5;

    let obstacles = [], coins = [], powerUps = [];
    let score = 0;
    let shield = false, shieldTime = 0;

    // Spawn obstacles, coins, power-ups
    setInterval(()=>obstacles.push({x:800, y:360-Math.random()*30-20, width:Math.random()*30+20, height:Math.random()*30+20}), 1500);
    setInterval(()=>coins.push({x:800, lane: Math.floor(Math.random()*3), size:15}), 1200);
    setInterval(()=>powerUps.push({x:800, lane:Math.floor(Math.random()*3), size:20, type:'shield'}), 5000);

    function draw(){
      ctx.clearRect(0,0,800,400);
      
      // Player color by character
      const colors = { pushpa:'#d84315', rocky:'#212121', bahubali:'#795548', jawan:'#1976d2', SJ_DRAGON:'#ff00ff'};
      player.y = lanes[player.lane];
      ctx.fillStyle = shield ? '#00eaff' : colors[characterSkin];
      ctx.fillRect(player.x, player.y, player.width, player.height);

      // Obstacles
      ctx.fillStyle = '#ffb347';
      obstacles.forEach((o,i)=>{ o.x-=5; ctx.fillRect(o.x,o.y,o.width,o.height); if(o.x+o.width<0) obstacles.splice(i,1); if(player.x<o.x+o.width && player.x+player.width>o.x && player.y<o.y+o.height && player.y+player.height>o.y){alert('Game Over! Score: '+score); location.reload();} });
      
      // Coins
      ctx.fillStyle = 'yellow';
      coins.forEach((c,i)=>{ c.x-=6; let y=lanes[c.lane]; ctx.beginPath(); ctx.arc(c.x,y+10,c.size,0,Math.PI*2); ctx.fill(); if(c.x<-20) coins.splice(i,1); if(c.x<player.x+player.width && c.x+c.size>player.x && y<player.y+player.height && y+20>player.y){score+=50; coins.splice(i,1);} });
      
      // Power-ups
      ctx.fillStyle = 'cyan';
      powerUps.forEach((p,i)=>{ p.x-=6; let y=lanes[p.lane]; ctx.fillRect(p.x,y,p.size,p.size); if(p.x<-20) powerUps.splice(i,1); if(p.x<player.x+player.width && p.x+p.size>player.x && y<player.y+player.height && y+20>player.y){shield=true; shieldTime=Date.now(); powerUps.splice(i,1);} });

      // Shield timeout
      if(shield && Date.now()-shieldTime>4000) shield=false;

      // Score
      score++;
      document.getElementById('score').innerText = 'Score: '+score;
      requestAnimationFrame(draw);
    }

    // Controls
    window.addEventListener('keydown', e=>{ if(e.code==='Space' && !player.jumping){player.dy=-10;player.jumping=true;} if(e.code==='ArrowUp' && player.lane>0) player.lane--; if(e.code==='ArrowDown' && player.lane<2) player.lane++; });

    canvas.addEventListener('touchstart',e=>{ touchStartY=e.touches[0].clientY; });
    canvas.addEventListener('touchend',e=>{ touchEndY=e.changedTouches[0].clientY; if(touchStartY>touchEndY+30 && player.lane>0) player.lane--; if(touchStartY<touchEndY-30 && player.lane<2) player.lane++; });

    draw();
  </script>
</body>
</html>
