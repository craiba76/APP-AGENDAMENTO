<!doctype html>
<html lang="pt-BR">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1" />
  <title>BelezaClick – Agendamento simples (Firebase)</title>
  <script src="https://cdn.tailwindcss.com"></script>
</head>
<body class="min-h-screen bg-gray-50">
  <div class="max-w-6xl mx-auto p-4 md:p-8 space-y-6">
    <div class="bg-white rounded-2xl shadow p-2 flex gap-2">
      <button id="tabSiteBtn" class="flex-1 px-4 py-3 rounded-xl bg-pink-600 text-white">Site de Agendamento</button>
      <button id="tabAdminBtn" class="flex-1 px-4 py-3 rounded-xl bg-gray-100">Painel Admin</button>
    </div>
    <div id="app" class="space-y-6"></div>
    <footer class="text-center text-sm text-gray-500">
      BelezaClick — agendamentos em tempo real (Firebase)
    </footer>
  </div>

  <script type="module">
    import { initializeApp } from "https://www.gstatic.com/firebasejs/9.23.0/firebase-app.js";
    import {
      getFirestore, collection, doc, getDocs, setDoc, query, where, orderBy,
      updateDoc, deleteDoc, runTransaction
    } from "https://www.gstatic.com/firebasejs/9.23.0/firebase-firestore.js";
    import { getAuth, signInWithEmailAndPassword, createUserWithEmailAndPassword, onAuthStateChanged, signOut } from "https://www.gstatic.com/firebasejs/9.23.0/firebase-auth.js";
    import { getStorage, ref as storageRef, uploadBytes, getDownloadURL } from "https://www.gstatic.com/firebasejs/9.23.0/firebase-storage.js";

    const firebaseConfig = {
      apiKey: "SUA_API_KEY",
      authDomain: "SEU_PROJETO.firebaseapp.com",
      projectId: "SEU_PROJETO",
      storageBucket: "SEU_PROJETO.appspot.com",
      messagingSenderId: "SENDER_ID",
      appId: "APP_ID",
    };

    const app = initializeApp(firebaseConfig);
    const db = getFirestore(app);
    const auth = getAuth(app);
    const storage = getStorage(app);

    const SLOTS = ["09:00", "11:30", "14:00", "16:30"];
    function toISODate(d){return `${d.getFullYear()}-${String(d.getMonth()+1).padStart(2,'0')}-${String(d.getDate()).padStart(2,'0')}`;}
    function isMonToSat(d){return d.getDay()>=1 && d.getDay()<=6;}
    function nextWorkdays(count=14){const out=[];const d=new Date();for(let i=0;out.length<count;i++){const x=new Date(d);x.setDate(d.getDate()+i);if(isMonToSat(x)) out.push(toISODate(x));}return out;}

    let currentTab='site';
    const $app=document.getElementById('app');
    document.getElementById('tabSiteBtn').addEventListener('click',()=>{currentTab='site';paint();});
    document.getElementById('tabAdminBtn').addEventListener('click',()=>{currentTab='admin';paint();});
    onAuthStateChanged(auth,()=>{if(currentTab==='admin')paint();});

    // ===== Seed inicial (serviços + admin) =====
    async function seedInitialData(){
      // cria admin padrão
      try{await createUserWithEmailAndPassword(auth,"admin@teste.com","123456");}catch(e){}
      // cria serviços se não existir nenhum
      const snap=await getDocs(collection(db,'servicos'));
      if(snap.empty){
        const defaults=[
          {nome:"Volume 5D Brasileiro", preco:150, imagem:"URL_DA_IMAGEM_BRASILEIRO", ativo:true},
          {nome:"Volume 5D Marrom", preco:160, imagem:"URL_DA_IMAGEM_MARROM", ativo:true},
          {nome:"Volume 5D Preto", preco:170, imagem:"URL_DA_IMAGEM_PRETO", ativo:true},
          {nome:"Volume Brasileiro", preco:180, imagem:"URL_DA_IMAGEM_VOLUME_BR", ativo:true}
        ];
        for(const s of defaults){
          const ref=doc(collection(db,'servicos'));
          await setDoc(ref,{...s, criadoEm:new Date().toISOString()});
        }
      }
    }
    seedInitialData();

    async function paint(){ if(currentTab==='site') return renderSite(); return renderAdmin(); }

    // ===== Site Cliente =====
    async function renderSite(){
      const qy=query(collection(db,'servicos'),where('ativo','==',true),orderBy('nome'));
      const snap=await getDocs(qy);
      const servicos=snap.docs.map(d=>({id:d.id,...d.data()}));
      const dias=nextWorkdays(12);
      $app.innerHTML=`<div class="text-center"><h1 class="text-3xl font-bold text-pink-700">💖 Agendamento</h1><p class="text-gray-600">Escolha o serviço</p></div><div id="services" class="grid gap-5 md:grid-cols-3"></div><div id="step2" class="hidden"><h3>Dias</h3><div id="days" class="flex flex-wrap gap-2"></div></div><div id="step3" class="hidden"><h3>Horários</h3><div id="hours" class="flex flex-wrap gap-2"></div></div><div id="step4" class="hidden bg-white p-4 rounded-2xl shadow space-y-3"><h3>Finalize</h3><input id="nomeInp" class="border rounded-xl p-3" placeholder="Seu nome"/><input id="telInp" class="border rounded-xl p-3" placeholder="Seu telefone"/><div id="resumo"></div><button id="confirmBtn" class="px-4 py-2 bg-emerald-600 text-white rounded-2xl">Confirmar</button><span id="statusMsg"></span></div>`;
      const $services=document.getElementById('services');
      let chosenService=null,chosenDay='',chosenHour='';
      $services.innerHTML=servicos.map(s=>`<div class="bg-white p-4 rounded-2xl shadow"><img src="${s.imagem}" class="w-full h-44 object-cover rounded-xl"/><h3 class="font-semibold">${s.nome}</h3><p>${s.preco?`R$ ${s.preco}`:''}</p><button class="selectService bg-pink-600 text-white px-3 py-2 rounded-2xl mt-2">Selecionar</button></div>`).join('');
      $services.querySelectorAll('.selectService').forEach((btn,i)=>btn.addEventListener('click',()=>{chosenService=servicos[i];document.getElementById('step2').classList.remove('hidden');document.getElementById('step3').classList.add('hidden');document.getElementById('step4').classList.add('hidden');document.getElementById('days').innerHTML=dias.map(d=>`<button class="chooseDay px-3 py-2 bg-gray-200 rounded-xl" data-day="${d}">${new Date(d).toLocaleDateString('pt-BR',{weekday:'short',day:'2-digit'})}</button>`).join('');bindDays();}));
      function bindDays(){document.querySelectorAll('.chooseDay').forEach(btn=>btn.addEventListener('click',async()=>{chosenDay=btn.dataset.day;const busy=new Set((await getDocs(query(collection(db,'agendamentos'),where('dia','==',chosenDay)))).docs.map(x=>x.data().hora));const free=SLOTS.filter(h=>!busy.has(h));document.getElementById('step3').classList.remove('hidden');document.getElementById('hours').innerHTML=free.map(h=>`<button class="chooseHour px-3 py-2 bg-gray-200 rounded-xl" data-hour="${h}">${h}</button>`).join('');bindHours();}));}
      function bindHours(){document.querySelectorAll('.chooseHour').forEach(btn=>btn.addEventListener('click',()=>{chosenHour=btn.dataset.hour;document.getElementById('step4').classList.remove('hidden');document.getElementById('resumo').innerHTML=`<p>${chosenService.nome} - ${chosenDay} ${chosenHour}</p>`;}));}
      document.getElementById('confirmBtn').addEventListener('click',async()=>{const nome=document.getElementById('nomeInp').value.trim();const tel=document.getElementById('telInp').value.trim();if(!chosenService||!chosenDay||!chosenHour||!nome||!tel){document.getElementById('statusMsg').textContent='Preencha tudo';return;}const ref=doc(db,'agendamentos',`${chosenDay}_${chosenHour}`);try{await runTransaction(db,async(tx)=>{const snap=await tx.get(ref);if(snap.exists()) throw new Error('Já reservado');tx.set(ref,{servicoId:chosenService.id,servicoNome:chosenService.nome,preco:chosenService.preco??null,dia:chosenDay,hora:chosenHour,nome,telefone:tel,status:'pendente',criadoEm:new Date().toISOString()});});document.getElementById('statusMsg').textContent='✅ Reservado';}catch(e){document.getElementById('statusMsg').textContent=e.message;}});
    }

    // ===== Painel Admin =====
    function adminLoginView(){$app.innerHTML=`<div class="max-w-sm mx-auto bg-white p-6 rounded-2xl shadow"><h2 class="text-xl mb-4">Entrar</h2><form id="loginForm" class="space-y-3"><input id="email" class="border p-3 w-full rounded-xl" placeholder="E-mail"/><input id="senha" type="password" class="border p-3 w-full rounded-xl" placeholder="Senha"/><p id="erro" class="text-red-600"></p><button class="bg-emerald-600 text-white px-4 py-2 w-full rounded-2xl">Entrar</button></form></div>`;document.getElementById('loginForm').addEventListener('submit',async e=>{e.preventDefault();try{await signInWithEmailAndPassword(auth,document.getElementById('email').value.trim(),document.getElementById('senha').value.trim());}catch(err){document.getElementById('erro').textContent='Falha no login';}});}
    async function renderAdmin(){if(!auth.currentUser){adminLoginView();return;}$app.innerHTML=`<div class="flex justify-between items-center"><h2 class="text-2xl">Painel</h2><button id="logoutBtn" class="px-4 py-2 bg-gray-800 text-white rounded-xl">Sair</button></div><div class="bg-white p-2 rounded-2xl shadow flex gap-2"><button id="tabAgBtn" class="flex-1 bg-pink-600 text-white px-4 py-2 rounded-xl">Agendamentos</button><button id="tabSrvBtn" class="flex-1 bg-gray-100 px-4 py-2 rounded-xl">Serviços</button></div><div id="adminContent"></div>`;document.getElementById('logoutBtn').addEventListener('click',()=>signOut(auth));let tab='ag';async function paintAdmin(){if(tab==='ag'){const snap=await getDocs(query(collection(db,'agendamentos'),orderBy('dia'),orderBy('hora')));const items=snap.docs.map(d=>({id:d.id,...d.data()}));document.getElementById('adminContent').innerHTML=`<table class="min-w-full"><thead><tr class="bg-pink-600 text-white"><th class="p-2">Serviço</th><th class="p-2">Data</th><th class="p-2">Hora</th><th class="p-2">Cliente</th><th class="p-2">Status</th><th class="p-2">Ações</th></tr></thead><tbody>${items.map(a=>`<tr><td class="p-2">${a.servicoNome}</td><td>${a.dia}</td><td>${a.hora}</td><td>${a.nome}</td><td>${a.status}</td><td>${a.status!=='confirmado'?`<button data-id='${a.id}' class='conf px-2 bg-emerald-600 text-white rounded'>Conf</button>`:''}<button data-id='${a.id}' class='del px-2 bg-rose-600 text-white rounded'>Del</button></td></tr>`).join('')}</tbody></table>`;document.querySelectorAll('.conf').forEach(b=>b.addEventListener('click',async()=>{await updateDoc(doc(db,'agendamentos',b.dataset.id),{status:'confirmado'});paintAdmin();}));document.querySelectorAll('.del').forEach(b=>b.addEventListener('click',async()=>{await deleteDoc(doc(db,'agendamentos',b.dataset.id));paintAdmin();}));}else{const snap=await getDocs(query(collection(db,'servicos'),orderBy('nome')));const items=snap.docs.map(d=>({id:d.id,...d.data()}));document.getElementById('adminContent').innerHTML=`<div>${items.map(s=>`<div class='bg-white shadow p-3 rounded-2xl mb-2'><img src='${s.imagem}' class='w-full h-32 object-cover rounded'/><input class='nameEdit border p-1 w-full my-1' data-id='${s.id}' value='${s.nome}'/><input class='priceEdit border p-1 w-full my-1' data-id='${s.id}' value='${s.preco??''}' placeholder='Preço'/><label><input type='checkbox' class='activeToggle' data-id='${s.id}' ${s.ativo?'checked':''}/> Ativo</label><button class='delSrv bg-rose-600 text-white px-2 rounded ml-2' data-id='${s.id}'>Excluir</button></div>`).join('')}</div>`;document.querySelectorAll('.nameEdit').forEach(inp=>inp.addEventListener('change',()=>updateDoc(doc(db,'servicos',inp.dataset.id),{nome:inp.value})));document.querySelectorAll('.priceEdit').forEach(inp=>inp.addEventListener('change',()=>updateDoc(doc(db,'servicos',inp.dataset.id),{preco:inp.value===''?null:Number(inp.value)})));document.querySelectorAll('.activeToggle').forEach(chk=>chk.addEventListener('change',()=>updateDoc(doc(db,'servicos',chk.dataset.id),{ativo:chk.checked})));document.querySelectorAll('.delSrv').forEach(btn=>btn.addEventListener('click',async()=>{await deleteDoc(doc(db,'servicos',btn.dataset.id));paintAdmin();}));}}
      paintAdmin();document.getElementById('tabAgBtn').addEventListener('click',()=>{tab='ag';paintAdmin();});document.getElementById('tabSrvBtn').addEventListener('click',()=>{tab='srv';paintAdmin();});}

    paint();
  </script>
</body>
</html>
