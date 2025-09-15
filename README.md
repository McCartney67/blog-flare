<!doctype html>
<html lang="pt-BR">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width,initial-scale=1" />
  <title>Calças e Modas — estilo Orkut retrô com imagens</title>
  <style>
    body {margin:0;font-family:Tahoma,Verdana,Arial,sans-serif;background:#dfe3ee;color:#1d2129;}
    .wrap{max-width:960px;margin:0 auto;padding:20px;}
    header.top{background:linear-gradient(to right,#4e69a2,#3b5998);border:1px solid #ccc;border-radius:4px;box-shadow:inset 0 1px #fff,0 2px 4px rgba(0,0,0,0.3);padding:10px;display:flex;align-items:center;gap:12px;color:white;}
    .logo{width:60px;height:60px;border-radius:4px;overflow:hidden;border:1px solid #999;}
    .logo img{width:100%;height:100%;object-fit:cover;}
    .title-block h1{margin:0;font-size:22px;font-weight:bold;}
    .title-block p{margin:2px 0;font-size:13px;color:#e0e0e0;}
    .title-block .small{font-size:12px;color:#ddd;}
    .main{display:grid;grid-template-columns:2fr 1fr;gap:12px;margin-top:14px;}
    .post{background:#fff;border:1px solid #ccc;border-radius:4px;box-shadow:0 2px 4px rgba(0,0,0,0.1);margin-bottom:12px;padding:12px;}
    .post h2{margin:8px 0;font-size:16px;border-bottom:1px solid #eee;padding-bottom:4px;}
    .post p{font-size:14px;line-height:1.4;}
    .post-img{max-width:100%;border-radius:4px;margin:6px 0;border:1px solid #ccc;}
    .meta{display:flex;gap:8px;align-items:center;font-size:12px;color:#555;margin-bottom:6px;}
    .avatar{width:40px;height:40px;border-radius:4px;overflow:hidden;border:1px solid #ccc;}
    .avatar img{width:100%;height:100%;object-fit:cover;}
    .controls{margin-top:8px;display:flex;gap:6px;}
    .btn{border:1px solid #999;background:#f5f6f7;font-size:12px;padding:4px 8px;cursor:pointer;border-radius:3px;}
    .btn:hover{background:#e9ebee;}
    .comments{margin-top:8px;}
    .comment{background:#f5f6f7;border:1px solid #ddd;border-radius:3px;padding:6px;font-size:12px;margin-bottom:4px;}
    .side .card{background:#fff;border:1px solid #ccc;border-radius:4px;margin-bottom:10px;padding:10px;font-size:13px;}
    footer.note{margin-top:14px;text-align:center;font-size:12px;color:#666;}
  </style>
</head>
<body>
  <div class="wrap">
    <header class="top">
      <div class="logo"><img src="https://placekitten.com/80/80" alt="Logo"></div>
      <div class="title-block">
        <h1 id="titleDisplay">Calças e Modas</h1>
        <p id="subtitle">Blog pessoal com cara de recado — atualizando tendências e memórias</p>
        <div class="small">Autor: <strong id="authorDisplay">Gabriel Gustava da Silva</strong> · <span id="likesCount">0</span> ❤ · <span id="commentsCount">0</span> 💬</div>
      </div>
    </header>

    <div class="main">
      <section id="postsColumn"></section>
      <aside class="side">
        <div class="card">
          <h4>Estatísticas</h4>
          Curtidas totais: <span id="likesCountSide">0</span><br>
          Comentários totais: <span id="commentsCountSide">0</span>
        </div>
        <div class="card">
          <h4>Editar blog</h4>
          <input type="text" id="editTitle" placeholder="Título do blog"><br>
          <input type="text" id="editAuthor" placeholder="Autor"><br>
          <small>Two-way binding ativo</small>
        </div>
        <div class="card">
          <h4>Comunidades</h4>
          <div>#vintage #flare #moda70s</div>
        </div>
      </aside>
    </div>

    <footer class="note">Layout retrô com imagens nos posts e avatares.</footer>
  </div>

  <script>
    document.addEventListener('DOMContentLoaded',()=>{
      const state={
        blogTitle:'Calças e Modas',
        blogAuthor:'Gabriel Gustava da Silva',
        posts:[
          {id:1,title:'A calça flare está na moda (revival)',author:'Gabriel Gustava da Silva',date:'15/09/2025',text:'As calças flare voltaram...',image:'https://placekitten.com/400/200',avatar:'https://i.pravatar.cc/40?u=1',likes:124,liked:false,saved:false,comments:['Amei!','Perfeitas com salto.']},
          {id:2,title:'Como usar flare: do trabalho à balada',author:'Mariana Costa',date:'10/09/2025',text:'Dicas práticas...',image:'https://placekitten.com/401/200',avatar:'https://i.pravatar.cc/40?u=2',likes:87,liked:false,saved:false,comments:['Ótimas dicas!']},
          {id:3,title:'Flare e sustentabilidade',author:'Lucas Ribeiro',date:'01/09/2025',text:'Garimpo e upcycling...',image:'https://placekitten.com/402/200',avatar:'https://i.pravatar.cc/40?u=3',likes:63,liked:false,saved:false,comments:['Apoiado!']},
          {id:4,title:'Modelagens modernas',author:'Renata Lima',date:'20/08/2025',text:'Do jeans à alfaiataria...',image:'https://placekitten.com/403/200',avatar:'https://i.pravatar.cc/40?u=4',likes:49,liked:false,saved:false,comments:['Boa explicação.']}
        ]
      };
      const $=id=>document.getElementById(id);
      function render(){
        $('titleDisplay').innerText=state.blogTitle;
        $('authorDisplay').innerText=state.blogAuthor;
        $('likesCount').innerText=state.posts.reduce((a,b)=>a+b.likes,0);
        $('commentsCount').innerText=state.posts.reduce((a,b)=>a+b.comments.length,0);
        $('likesCountSide').innerText=$('likesCount').innerText;
        $('commentsCountSide').innerText=$('commentsCount').innerText;

        const postsCol=$('postsColumn'); postsCol.innerHTML='';
        state.posts.forEach(p=>{
          const div=document.createElement('div');div.className='post';
          div.innerHTML=`<div class="meta"><div class="avatar"><img src="${p.avatar}" alt="avatar"></div><div>${p.author} · ${p.date}</div></div>
          <h2>${p.title}</h2>
          <img class="post-img" src="${p.image}" alt="imagem do post">
          <p>${p.text}</p>
          <div class="controls">
            <button class="btn" data-action="like" data-id="${p.id}">❤ Curtir (${p.likes})</button>
            <button class="btn" data-action="save" data-id="${p.id}">${p.saved?'✔ Salvo':'💾 Salvar'}</button>
          </div>
          <div class="comments" id="comments-${p.id}"></div>
          <input type="text" id="newComment-${p.id}" placeholder="Escreva um comentário...">
          <button class="btn" data-action="addComment" data-id="${p.id}">Enviar</button>`;
          postsCol.appendChild(div);
          const cDiv=$('comments-'+p.id);
          p.comments.forEach(c=>{const el=document.createElement('div');el.className='comment';el.innerText=c;cDiv.appendChild(el)});
        });
      }
      document.addEventListener('click',e=>{
        const btn=e.target.closest('button[data-action]');if(!btn) return;
        const id=+btn.dataset.id;const post=state.posts.find(p=>p.id===id);
        if(btn.dataset.action==='like'){post.liked=!post.liked;post.likes+=post.liked?1:-1;}
        if(btn.dataset.action==='save'){post.saved=true;}
        if(btn.dataset.action==='addComment'){
          const inp=$('newComment-'+id);if(inp.value.trim()){post.comments.push(inp.value.trim());inp.value='';}
        }
        render();
      });
      $('editTitle').addEventListener('input',e=>{state.blogTitle=e.target.value||'Calças e Modas';render()});
      $('editAuthor').addEventListener('input',e=>{state.blogAuthor=e.target.value||'Gabriel Gustava da Silva';render()});
      render();
    });
  </script>
</body>
</html>
