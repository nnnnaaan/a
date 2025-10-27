# <!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>랜덤 자리 배치 프로그램</title>
  <style>
    :root{
      --bg:#f6f7f8; --panel:#fff; --border:#e5e7eb; --text:#111; --muted:#6b7280;
      --btn:#2d2d2d; --btn-text:#fff; --seat-border:#bdbdbd;
      --seat-size:96px;
    }
    *{box-sizing:border-box} html,body{margin:0;padding:0}
    body{font-family:-apple-system,BlinkMacSystemFont,"Segoe UI",Roboto,"Noto Sans KR",Arial,"Apple SD Gothic Neo","Malgun Gothic",sans-serif;
      background:var(--bg);color:var(--text);min-height:100vh;padding:24px;}
    .container{max-width:1280px;margin:0 auto;background:var(--panel);border:1px solid var(--border);border-radius:14px;overflow:hidden;box-shadow:0 8px 24px rgba(0,0,0,.04);}
    .header{padding:28px 24px;border-bottom:1px solid var(--border);text-align:center;}
    .header h1{margin:0;font-size:36px;font-weight:900;letter-spacing:-.3px;}
    .main-content{display:flex;justify-content:center;min-height:600px;}
    .input-section{position:fixed;left:0;top:0;width:460px;height:100vh;background:#fafafa;border-right:1px solid var(--border);
      padding:22px;z-index:999;display:none;overflow-y:auto;word-break:keep-all;}
    .input-section.show{display:block}
    .panel-reset{position:sticky;top:0;display:flex;justify-content:flex-end;padding:8px 0;background:#fafafa;z-index:2;}
    .panel-reset .reset-btn{margin:0;border:1px solid var(--btn);background:var(--btn);color:#fff;
      padding:8px 12px;border-radius:10px;font-weight:800;font-size:13px;cursor:pointer;}
    .result-section{flex:1;padding:28px;max-width:1100px;text-align:center;margin:0 auto;}
    .section-title{font-size:17px;font-weight:850;margin:12px 0;border-bottom:1px solid var(--border);padding-bottom:10px;display:flex;align-items:center;gap:8px;justify-content:center;}
    .section-title .dot{width:6px;height:6px;background:#000;border-radius:50%;display:inline-block}
    .row-flex{display:flex;gap:12px;flex-wrap:wrap;align-items:center;justify-content:center}
    .ctrl{display:flex;flex-direction:column;gap:6px;margin-bottom:10px;align-items:center}
    label.small{font-size:13px;color:#374151}
    .control{border:1px solid var(--border);border-radius:10px;padding:10px 12px;background:#fff;color:#111;min-width:92px;font-size:16px}
    .wide{min-width:120px}
    .condition-item,.row-condition-item,.fixed-item,.tri-item{display:flex;align-items:center;gap:8px;flex-wrap:wrap;padding:10px;border:1px dashed var(--border);border-radius:10px;background:#fff;margin-bottom:10px;}
    select,input[type="number"]{border:1px solid var(--border);border-radius:10px;padding:10px;font-size:16px;background:#fff;color:#111;}
    .helper{font-size:12px;color:#555;margin-top:4px}
    .add-btn,.remove-btn,.generate-btn,.home-btn,.reset-btn{border:1px solid var(--btn);background:var(--btn);color:#fff;padding:14px 24px;border-radius:12px;font-weight:850;cursor:pointer;font-size:18px;}
    .ghost{background:#fff;color:#111;border:1px dashed var(--border);} .generate-btn:disabled{opacity:.6;cursor:not-allowed}
    .toolbar{display:flex;justify-content:center;gap:16px;margin:24px 0;flex-wrap:wrap;}
    .home-settings{max-width:1000px;margin:0 auto 14px auto;border:1px solid var(--border);background:#fff;border-radius:12px;padding:18px;text-align:center;position:relative;}
    .home-reset{position:absolute;right:12px;top:12px;}
    .schematic{border:1px solid var(--border);border-radius:10px;padding:12px;background:#fff;width:100%;max-width:1000px;margin:10px auto;overflow:hidden;}
    .schematic .label{font-size:13px;color:#333;margin-bottom:8px;text-align:center;word-break:keep-all;}
    .schematic .wrap{display:flex;gap:20px;align-items:flex-start;flex-wrap:nowrap;overflow-x:auto;padding-bottom:6px;justify-content:center;}
    .schematic .g{flex:0 0 auto;display:grid;grid-template-columns:repeat(2,1fr);grid-auto-rows:minmax(28px,auto);row-gap:8px;column-gap:8px;}
    .schematic .cell{border:1px solid #d1d5db;border-radius:8px;padding:8px 10px;min-width:36px;text-align:center;font-size:14px;color:#111;background:#fff;user-select:none;}
    .schematic .cell.clickable{cursor:pointer;}
    .schematic .cell.picked{outline:2px solid #111;}
    .schematic .blank{border-color:#e5e7eb;background:#f3f4f6;color:transparent;}
    .alert{border:1px solid #e5a5a5;background:#fff5f5;color:#7a1f1f;border-radius:10px;padding:10px 12px;font-size:14px;max-width:780px;margin:8px auto 0 auto; text-align:center;word-break:keep-all;}
    .note{font-size:13px;color:#444;background:#fff;border:1px solid var(--border);padding:10px 12px;border-radius:10px;max-width:780px;margin:8px auto; text-align:center;word-break:keep-all;}

    .classroom{display:flex;gap:28px;justify-content:center;margin-top:16px;flex-wrap:wrap;position:relative;}
    .podium{position:absolute;top:-132px;left:50%;transform:translateX(-50%);width:70%;height: calc(120px / 3);background:#e5e7eb;border:1px solid #cfd6dc;border-radius:10px;
      display:flex;align-items:center;justify-content:center;font-weight:900;color:#111;font-size:22px;}
    .group{display:flex;flex-direction:column;gap:12px;width:calc(var(--seat-size)*2 + 12px); align-items:center;}
    .group-title{width:100%;text-align:center;font-weight:900;color:#222;font-size:28px;margin-bottom:6px;}
    .row{display:flex;gap:12px; width:100%; justify-content:center;}
    .row.left {justify-content:flex-start;} .row.right{justify-content:flex-end;}
    .seat{width:var(--seat-size);height:var(--seat-size);border:2px solid var(--seat-border);border-radius:12px;display:flex;align-items:center;justify-content:center;background:#fff;
      font-weight:900;font-size:34px;color:#111;letter-spacing:.2px;transition:transform .12s ease,background .12s ease;user-select:none;}
    .seat.blank{background:#f3f4f6;color:transparent;border-color:#e5e7eb;}
    .seat:hover{background:#f1f1f1;transform:translateY(-2px)}
    .placeholder{display:flex;justify-content:center;align-items:center;height:220px;color:#6b7280; text-align:center;font-size:18px;}
    .list{margin-top:18px;padding:18px;border-radius:12px;background:#fff;border:1px solid var(--border);max-width:1000px;margin-left:auto;margin-right:auto;}
    .grid{display:grid;grid-template-columns:repeat(auto-fit,minmax(180px,1fr));gap:12px;}
    .chip{display:inline-block;padding:8px 12px;border-radius:999px;background:#f3f4f6;color:#6b7280;font-size:13px}

    .condition-toggle{position:fixed;bottom:18px;left:18px;width:40px;height:40px;border:none;border-radius:50%;cursor:pointer;z-index:1001;outline:none;
      background:transparent;color:transparent;}
    body.panel-open .condition-toggle{background:#cfcfcf;color:#111;box-shadow:0 1px 4px rgba(0,0,0,.1);}
    #homeView{display:block;} #resultView{display:none;}

    @media (max-width:768px){
      .seat{width:68px;height:68px;font-size:24px}
      .group{width:calc(68px*2 + 10px)}
      .podium{width:92%; height:110px}
      .header h1{font-size:30px}
      .generate-btn,.home-btn{font-size:17px;padding:12px 18px}
    }
    .tiny-hint{font-size:11px;color:#6b7280;margin-top:2px;width:100%;text-align:center;} /* centered */
    .readable{word-break:keep-all; line-height:1.7;}
    .lock{opacity:.55; pointer-events:none;}
  


  


  


  


  


  


  
/* --- UI tweak: position podium centered between button and group titles --- */
#classroom-wrapper { padding-top: 105px !important; } /* balanced spacing */
.podium { top: -85px !important; }
.group-title { margin-top: -20px !important; }
.classroom { margin-top: 0px !important; }
/* --- end tweak --- */

  
/* --- UI tweak: home screen reset button (2/3 size, centered between lines) --- */
.home-reset {
  top: 10px;
  right: 12px;
}
.home-reset .reset-btn {
  padding: 6px 10px; /* reduced to 2/3 of original */
  font-size: 12px;
  border-radius: 8px;
  line-height: 1.1;
}
@media (max-width:768px){
  .home-reset .reset-btn {
    padding: 5px 8px;
    font-size: 11px;
  }
}
/* --- end tweak --- */

  </style>
</head>
<body>
  <div class="container">
    <div class="header"><h1>랜덤 자리 배치 프로그램</h1></div>

    <div class="main-content">
      <div class="input-section" id="inputSection">
        <div class="panel-reset">
          <button class="reset-btn" id="conditionsResetBtn" title="모든 조건 초기화">초기화</button>
        </div>

        <div class="section">
          <div class="section-title"><span class="dot"></span> 사용 전 안내</div>
          <div class="readable" style="font-size:14px;color:#444;margin-bottom:6px;text-align:center;">
            홈 화면에서 <b>자리 설정값을 먼저 입력/확인</b>한 후 아래 조건들을 사용하세요.
          </div>
          <div class="readable" style="font-size:13px;color:#444;margin-bottom:12px;text-align:center;">
            만약 <b>[자리 배치 생성]</b> 버튼이 눌리지 않거나 생성에 실패한다면 <b>조건 간 충돌</b> 가능성이 높습니다. <b>설정한 조건을 다시 확인</b>하세요.
          </div>
        </div>

        <div class="section">
          <div class="section-title"><span class="dot"></span> 떨어뜨릴 조건</div>
          <div id="conditions"></div>
          <button class="add-btn ghost" onclick="addCondition()">+ 2명 조건 추가</button>

          <div id="triConditions" style="margin-top:12px;"></div>
          <button class="add-btn ghost" onclick="addTriCondition()">+ 3명 조건 추가</button>
        </div>

        <div class="section" style="margin-top:16px;">
          <div class="section-title"><span class="dot"></span> 특정 줄 배치 조건</div>
          <div id="rowConditions"></div>
          <button class="add-btn ghost" onclick="addRowCondition()">+ 줄 조건 추가</button>
        </div>

        <div class="section" style="margin-top:16px;">
          <div class="section-title"><span class="dot"></span> 고정 배치 조건 (학생 → 자리 번호)</div>
          <div id="fixedConditions"></div>
          <button class="add-btn ghost" onclick="addFixedCondition()">+ 고정 자리 추가</button>

          <div style="margin-top:10px" class="schematic" id="seatSchematicPanel">
            <div class="label">자리 배치도 (번호 클릭으로 고정 좌석 입력)</div>
            <div class="wrap" id="schematicPanelWrap"></div>
          </div>

          <div id="capacityAlert" class="alert" style="display:none;"></div>
          <div class="note" id="ruleNote">
            (떨어뜨릴 조건(2명) 학생들은 <b>1분단</b>과 <b>마지막 분단</b>에 배치됩니다. 해당 학생들을 <b>중앙 분단 고정</b> 시 충돌하여 에러가 납니다.)
          </div>
        </div>
      </div>

      <div class="result-section">
        <div id="homeView">
          <div class="home-settings">
            <div class="home-reset">
              <button class="reset-btn" id="configResetBtn" title="자리 설정 초기화">초기화</button>
            </div>
            <div class="section-title"><span class="dot"></span> 자리 설정</div>
            <div class="row-flex">
              <div class="ctrl">
                <label class="small">학생 수</label>
                <input id="numStudents" class="control wide" type="number" min="2" max="240" placeholder="예: 27"/>
              </div>
              <div class="ctrl">
                <label class="small">분단 수</label>
                <input id="numGroups" class="control wide" type="number" min="2" max="6" placeholder="예: 3"/>
              </div>
            </div>

            <div id="perGroupRows" class="row-flex" style="margin-top:6px;"></div>
            <div id="singleControls" class="row-flex" style="margin-top:8px;"></div>
            <div id="lastGroupHelper" class="helper" style="display:none;"></div>

            <div class="schematic" id="seatSchematicHome" style="display:none;">
              <div class="label">자리 배치도</div>
              <div class="wrap" id="schematicHomeWrap"></div>
            </div>
          </div>

          <div class="toolbar">
            <button class="generate-btn" id="generateBtn" onclick="generateSeating()">자리 배치 생성</button>
          </div>
        </div>

        <div id="resultView">
          <div class="toolbar" style="margin-top:6px;">
            <button class="generate-btn" id="regenBtn" onclick="regenerateSeating()">자리 배치 생성</button>
            <button class="home-btn" id="homeBtn" onclick="navigateHome()">홈으로</button>
          </div>
          <div id="classroom-wrapper" style="position:relative;padding-top:132px;">
            <div id="classroom-display" class="placeholder">자리 배치를 생성해주세요.</div>
          </div>
        </div>

      </div>
    </div>
  </div>

  <button class="condition-toggle" id="conditionToggle" aria-label="조건 설정 열기/닫기" title="조건 설정 열기/닫기">×</button>

  <script>
    const LS_KEY='seatAppState_v24';
    let conditions=[], triConditions=[], rowConditions=[], fixedConditions=[], seatingPlan=[];
    let config={ numStudents:null, numGroups:null, rowsPerGroupArr:[], singleFlags:[], singleSides:[], autoSingleAssigned:false };
    let seats=[]; let _lastStuEl=null; let triPatternState = localStorage.getItem('triPatternState') || 'A'; let twoPatternFlip = localStorage.getItem('twoPatternFlip') || 'A';

    const el=(id)=>document.getElementById(id);

    document.addEventListener('DOMContentLoaded', ()=>{
      loadState();
      bindConfigInputs();
      buildPerGroupRowsInputs(true);
      buildSingleControls(true);
      enforceOddSingle();
      rebuildLayout();
      wireSchematicClicks();
      wireResetButtons();
      forceHomeOnLoad();
      document.body.classList.remove('panel-open');
      if(location.hash==='#result' && seatingPlan && seatingPlan.length){ displaySeating(); }
    });

    function wireResetButtons(){
      el('conditionsResetBtn')?.addEventListener('click', ()=>{
        if(!confirm('모든 조건을 초기화할까요?')) return;
        conditions=[]; triConditions=[]; rowConditions=[]; fixedConditions=[];
        el('conditions').innerHTML=''; el('triConditions').innerHTML=''; el('rowConditions').innerHTML=''; el('fixedConditions').innerHTML='';
        saveState();
      });
      el('configResetBtn')?.addEventListener('click', ()=>{
        if(!confirm('자리 설정을 초기화할까요?')) return;
        const keptStudents = config.numStudents;
        config={ numStudents: keptStudents, numGroups:null, rowsPerGroupArr:[], singleFlags:[], singleSides:[], autoSingleAssigned:false };
        seats=[];
        if(keptStudents!=null) el('numStudents').value = keptStudents;
        el('numGroups').value='';
        el('perGroupRows').innerHTML=''; el('singleControls').innerHTML='';
        el('lastGroupHelper').style.display='none';
        el('seatSchematicHome').style.display='none';
        el('schematicHomeWrap').innerHTML=''; el('schematicPanelWrap').innerHTML='';
        saveState();
      });
    }

    function forceHomeOnLoad(){ location.hash=''; switchView('home'); }
    function switchView(v){ const home=el('homeView'), result=el('resultView'); if(v==='result'){ home.style.display='none'; result.style.display='block'; } else { result.style.display='none'; home.style.display='block'; } }
    function navigateResult(){ history.pushState({view:'result'}, '', '#result'); switchView('result'); }
    function navigateHome(){ if(location.hash==='#result'){ history.back(); } else switchView('home'); }
    window.addEventListener('popstate', ()=>{ if(location.hash==='#result') switchView('result'); else switchView('home'); });

    (function(){
      const btn=el('conditionToggle'), panel=el('inputSection');
      btn.addEventListener('click', ()=>{
        const opened = panel.classList.toggle('show');
        document.body.classList.toggle('panel-open', opened);
        if(opened){ const wrap = el('schematicPanelWrap'); if(wrap) wrap.scrollLeft = 0; } else { btn.blur(); }
      });
    })();

    function bindConfigInputs(){
      el('numStudents').addEventListener('input', ()=>{ onConfigChange(); });
      el('numGroups').addEventListener('input', ()=>{ onNumGroupsChange(); });
    }
    function onNumGroupsChange(){
      const v = parseInt(el('numGroups').value,10);
      const g = Number.isFinite(v)?Math.max(2, Math.min(6, v)):null;
      const prevG = config.numGroups;
      if(g!==config.numGroups){
        config.numGroups=g;
        buildPerGroupRowsInputs(false);
        buildSingleControls(false);
        // If students are odd, move default single-seat to the LAST group only.
        const N = config.numStudents||0;
        if(N && N%2===1 && g){
          if(!Array.isArray(config.singleFlags)) config.singleFlags=[];
          config.singleFlags = Array.from({length:g}, ()=>false);
          config.singleFlags[g-1] = true; // only last
          config.autoSingleAssigned = true;
          // reflect to UI
          document.querySelectorAll('.single-flag').forEach((cb)=>{
            const gg = parseInt(cb.getAttribute('data-g'),10);
            cb.checked = (gg===g);
          });
        }
        enforceOddSingle();
      }
      onConfigChange();
    }

    function buildPerGroupRowsInputs(fromLoad){
      const G = config.numGroups || 0;
      const wrap = el('perGroupRows'); wrap.innerHTML='';
      if(!G){ saveState(); return; }
      for(let g=1; g<=G; g++){
        const val = (fromLoad && config.rowsPerGroupArr[g-1]!=null) ? config.rowsPerGroupArr[g-1] : '';
        const ctrl=document.createElement('div'); ctrl.className='ctrl';
        ctrl.innerHTML = `<label class="small">${g}분단 줄 수 (단독 자리 줄 포함)</label>
          <input class="control wide rows-input" data-g="${g}" type="number" min="1" max="12" placeholder="예: 5" value="${val}"/>`;
        wrap.appendChild(ctrl);
      }
      wrap.querySelectorAll('.rows-input').forEach(inp=>{ inp.addEventListener('input', ()=>{ onConfigChange(); }); inp.addEventListener('change', ()=>{ onConfigChange(); }); });
    }

    function buildSingleControls(fromLoad){
      const G = config.numGroups || 0;
      const wrap = el('singleControls'); wrap.innerHTML='';
      if(!G){ return; }
      if(!Array.isArray(config.singleFlags)) config.singleFlags=[];
      if(!Array.isArray(config.singleSides)) config.singleSides=[];
      while(config.singleFlags.length<G) config.singleFlags.push(false);
      while(config.singleSides.length<G) config.singleSides.push('left');
      for(let g=1; g<=G; g++){
        const checked = fromLoad ? !!config.singleFlags[g-1] : !!config.singleFlags[g-1];
        const side = (fromLoad && config.singleSides[g-1]) ? config.singleSides[g-1] : (g===1?'left':(g===G?'right':'left'));
        const ctrl=document.createElement('div'); ctrl.className='ctrl';
        ctrl.innerHTML = `<label class="small">${g}분단 단독 자리</label>
          <div class="row-flex" style="gap:8px;">
            <label style="display:inline-flex;align-items:center;gap:6px;">
              <input type="checkbox" class="single-flag" data-g="${g}" ${checked?'checked':''}/> 사용
            </label>
            <select class="control single-side" data-g="${g}">
              <option value="left" ${side==='left'?'selected':''}>왼쪽</option>
              <option value="right" ${side==='right'?'selected':''}>오른쪽</option>
            </select>
          </div>`;
        wrap.appendChild(ctrl);
      }
      wrap.querySelectorAll('.single-flag').forEach(inp=>{
        const handler=(ev)=>{
          const g = parseInt(ev.target.getAttribute('data-g'),10);
          if(g===config.numGroups){ config.autoSingleAssigned=false; }
          onConfigChange();
        };
        inp.addEventListener('input', handler);
        inp.addEventListener('change', handler);
      });
      wrap.querySelectorAll('.single-side').forEach(sel=>{
        sel.addEventListener('input', ()=>{ onConfigChange(); });
        sel.addEventListener('change', ()=>{ onConfigChange(); });
      });
    }

    function enforceOddSingle(){
      const N=config.numStudents||0, G=config.numGroups||0;
      if(!N || !G) return;
      if(N%2===1){
        if(!Array.isArray(config.singleFlags)) config.singleFlags=[];
        while(config.singleFlags.length<G) config.singleFlags.push(false);
        const active = config.singleFlags.slice(0,G);
        const hasAny = active.some(Boolean);
        const last = G;
        if(!hasAny){
          config.singleFlags[last-1]=true;
          config.autoSingleAssigned=true;
          const lastFlag = document.querySelector(`.single-flag[data-g="${last}"]`);
          if(lastFlag){ lastFlag.checked = true; }
        }else{
          const othersSelected = active.some((flag, idx)=>idx!==last-1 && flag);
          if(config.autoSingleAssigned && active[last-1] && othersSelected){
            config.singleFlags[last-1]=false;
            const lastFlag = document.querySelector(`.single-flag[data-g="${last}"]`);
            if(lastFlag){ lastFlag.checked = false; }
            config.autoSingleAssigned=false;
          }else if(!active[last-1]){
            config.autoSingleAssigned=false;
          }
        }
      }else{
        config.autoSingleAssigned=false;
      }
    }

    function onConfigChange(){
      const NS = parseInt(el('numStudents').value,10);
      config.numStudents = Number.isFinite(NS)?Math.max(2, Math.min(240, NS)):null;

      const G = config.numGroups || 0;
      const rowsArr=[];
      document.querySelectorAll('.rows-input').forEach(inp=>{
        const v = parseInt(inp.value,10);
        rowsArr.push(Number.isFinite(v)?Math.max(1, Math.min(12, v)):null);
      });
      if(G>0){
        let anyNull = rowsArr.some(v=>v===null);
        if(anyNull){
          const base = config.numStudents ? Math.max(1, Math.ceil((config.numStudents)/(2*G))) : 1;
          for(let i=0;i<G;i++){ if(rowsArr[i]===null) rowsArr[i]=base; }
        }
      }
      config.rowsPerGroupArr = rowsArr;

      const sFlags=[], sSides=[];
      document.querySelectorAll('.single-flag').forEach(inp=>{ sFlags.push(inp.checked); });
      document.querySelectorAll('.single-side').forEach(sel=>{ sSides.push(sel.value==='right'?'right':'left'); });
      config.singleFlags=sFlags.slice(0,G); config.singleSides=sSides.slice(0,G);

      enforceOddSingle(); // auto-check when odd
      updateLastGroupLimitHint();
      rebuildLayout();
      refreshStudentOptions();
      refreshSeatMax();
      updateFixedConditions();
      updateRowConditions();
      updateTriConditions();
      saveState();
    }

    function updateLastGroupLimitHint(){
      const N=config.numStudents, G=config.numGroups;
      const helper=el('lastGroupHelper');
      if(!N || !G){ helper.style.display='none'; return; }
      const inputs=[...document.querySelectorAll('.rows-input')];
      if(inputs.length!==G){ helper.style.display='none'; return; }
      const totalRows = inputs.map(inp=>{ const v=parseInt(inp.value,10); return Number.isFinite(v)?v:null; });
      if(totalRows.some(v=>v===null)){ helper.style.display='none'; return; }

      const last = G;
      const capOfGroup = (g)=>{
        const T = totalRows[g-1] || 0;
        const single = (config.singleFlags && config.singleFlags[g-1])?1:0;
        return 2*T - single;
      };
      let capOthers=0; for(let g=1; g<=G; g++){ if(g!==last) capOthers+=capOfGroup(g); }
      const needForLast = Math.max(0, N - capOthers);
      const singleLast = (config.singleFlags && config.singleFlags[last-1]) ? 1 : 0;
      let Texact = Math.ceil((needForLast + singleLast)/2); if(Texact<1) Texact=1;
      const lastInp = document.querySelector(`.rows-input[data-g="${last}"]`);
      if(lastInp){
        lastInp.setAttribute('min', String(Texact));
        lastInp.setAttribute('max', String(Texact));
        let v = parseInt(lastInp.value,10);
        if(!Number.isFinite(v) || v!=Texact){ lastInp.value = Texact; }
        if(!config.rowsPerGroupArr) config.rowsPerGroupArr=[];
        config.rowsPerGroupArr[last-1]=Texact;
      }
      helper.style.display='block';
      helper.textContent = `마지막 분단 줄 수는 학생 수에 맞춰 자동 고정됩니다 → ${Texact}줄`;

    }

    function rebuildLayout(){
      const N=config.numStudents; const homeSchematic = el('seatSchematicHome');
      const G = config.numGroups || 0;
      if(!N || !G){ seats=[]; homeSchematic.style.display='none'; renderSchematic('schematicPanelWrap'); return; }

      let totalRowsArr = (config.rowsPerGroupArr||[]).slice(0,G);
      if(totalRowsArr.length!==G){ totalRowsArr = Array.from({length:G}, ()=>1); }
      const hasSingle = (config.singleFlags||[]).slice(0,G).map(Boolean);
      const sides = (config.singleSides||[]).slice(0,G).map(v=>v==='right'?'right':'left');

      const baseRowsArr = totalRowsArr.map((T,i)=> Math.max(1, T - (hasSingle[i]?1:0)));
      const maxRows = Math.max(...baseRowsArr.map((v,i)=>v + (hasSingle[i]?1:0)));

      seats = Array.from({length:G}, (_,gi)=>{
        const rows = baseRowsArr[gi] + (hasSingle[gi]?1:0);
        return Array.from({length:rows}, ()=>[null,null]);
      });

      let pos=1;
      for(let r=0; r<maxRows; r++){
        for(let g=0; g<G; g++){
          const rowsThis = baseRowsArr[g] + (hasSingle[g]?1:0);
          if(r>=rowsThis) continue;
          const isSingle = hasSingle[g] && (r===rowsThis-1);
          if(isSingle){
            if(sides[g]==='left') seats[g][r][0]=pos++;
            else seats[g][r][1]=pos++;
          }else{
            seats[g][r][0]=pos++;
            seats[g][r][1]=pos++;
          }
        }
      }

      homeSchematic.style.display='block';
      renderSchematic('schematicHomeWrap');
      renderSchematic('schematicPanelWrap');

      const cap = seatCount();
      const alertBox = el('capacityAlert');
      if(N>cap){ alertBox.style.display='block'; alertBox.textContent = `학생 수가 좌석 수를 초과했습니다. (현재 좌석 ${cap}석) — 분단/줄 수를 늘리세요.`; }
      else { alertBox.style.display='none'; alertBox.textContent=''; }
    }

    function seatCount(){ let max=0; for(const g of seats){ for(const r of g){ max=Math.max(max, r[0]||0, r[1]||0); } } return max; }
    function renderSchematic(targetWrapId){
      const wrap = el(targetWrapId); wrap.innerHTML='';
      const N=config.numStudents||0; if(seats.length===0){ return; }
      for(let g=0; g<seats.length; g++){
        const grid=document.createElement('div'); grid.className='g';
        for(let r=0; r<seats[g].length; r++){
          const [L,R]=seats[g][r];
          const leftEl=document.createElement('div'); const rightEl=document.createElement('div');
          if(L && L<=N){ leftEl.textContent=L; leftEl.className='cell clickable'; leftEl.dataset.seat=String(L); leftEl.tabIndex=0; leftEl.title=String(L); }
          else { leftEl.className='cell blank'; leftEl.textContent=''; }
          if(R && R<=N){ rightEl.textContent=R; rightEl.className='cell clickable'; rightEl.dataset.seat=String(R); rightEl.tabIndex=0; rightEl.title=String(R); }
          else { rightEl.className='cell blank'; rightEl.textContent=''; }
          grid.appendChild(leftEl); grid.appendChild(rightEl);
        }
        wrap.appendChild(grid);
      }
    }

    function refreshStudentOptions(){
      const N=config.numStudents||0;
      const sels = document.querySelectorAll('#conditions .condition-item .c-a, #conditions .condition-item .c-b, #triConditions .tri-item .t-a, #triConditions .tri-item .t-b, #triConditions .tri-item .t-c, #rowConditions .row-condition-item .r-stu, #fixedConditions .fixed-item .f-stu');
      sels.forEach(sel=>{
        const prev = sel.value; let s='<option value="">학생 선택</option>'; for(let i=1;i<=N;i++) s+=`<option value="${i}">${i}번</option>`;
        sel.innerHTML = s; if(prev && parseInt(prev,10)<=N) sel.value = prev;
      });
    }
    function refreshSeatMax(){
      const maxSeat = seatCount();
      document.querySelectorAll('#fixedConditions .fixed-item .f-seat').forEach(inp=>{
        const prev = inp.value; inp.setAttribute('max', String(maxSeat));
        if(prev){ const v = parseInt(prev,10); if(v>=1 && v<=maxSeat) inp.value = prev; else inp.value=''; }
      });
    }

    function addCondition(){
      const c = document.getElementById('conditions'); const div = document.createElement('div'); div.className='condition-item';
      div.innerHTML = `<select class="c-a"></select><span>와(과)</span><select class="c-b"></select><span>는 떨어뜨리기</span>
        <button class="remove-btn ghost" onclick="this.parentElement.remove(); updateConditions(); saveState();">삭제</button>`;
      c.appendChild(div); refreshStudentOptions();
      div.querySelectorAll('select').forEach(s=>s.addEventListener('change', ()=>{ updateConditions(); saveState(); }));
    }
    function updateConditions(){
      const res=[]; document.querySelectorAll('#conditions .condition-item').forEach(item=>{
        const a=item.querySelector('.c-a').value, b=item.querySelector('.c-b').value; if(a && b && a!==b) res.push({student1:parseInt(a), student2:parseInt(b)});
      }); conditions=res;
    }

    function addTriCondition(){
      const c = document.getElementById('triConditions'); const div = document.createElement('div'); div.className='tri-item';
      div.innerHTML = `<div style="display:flex;flex-direction:column;gap:8px;width:100%;">
        <div style="display:flex;gap:8px;flex-wrap:wrap;align-items:center;justify-content:center;">
          <div style="display:flex;flex-direction:column;gap:2px;align-items:center;">
            <select class="t-a"></select>
            <div class="tiny-hint">1분단 창가</div>
          </div>
          <div style="display:flex;flex-direction:column;gap:2px;align-items:center;">
            <select class="t-b"></select>
            <div class="tiny-hint">2분단</div>
          </div>
          <div style="display:flex;flex-direction:column;gap:2px;align-items:center;">
            <select class="t-c"></select>
            <div class="tiny-hint">3분단 복도</div>
          </div>
          <button class="remove-btn ghost" onclick="this.closest('.tri-item').remove(); updateTriConditions(); saveState();">삭제</button>
        </div>
      </div>`;
      c.appendChild(div); refreshStudentOptions();
      div.querySelectorAll('select').forEach(s=>s.addEventListener('change', ()=>{ updateTriConditions(); saveState(); }));
    }
    function updateTriConditions(){
      const G=config.numGroups||0; const res=[];
      if(G!==3){ triConditions=[]; return; }
      document.querySelectorAll('#triConditions .tri-item').forEach(item=>{
        const a=item.querySelector('.t-a').value, b=item.querySelector('.t-b').value, c=item.querySelector('.t-c').value;
        if(a && b && c && a!==b && b!==c && a!==c) res.push({s1:parseInt(a), s2:parseInt(b), s3:parseInt(c)});
      }); triConditions=res;
    }

    function addRowCondition(rc){
      const c = document.getElementById('rowConditions'); const div = document.createElement('div'); div.className='row-condition-item';
      const maxRows = seats.length? Math.max(...seats.map(g=>g.length)) : 5;
      let checks=''; for(let r=1;r<=maxRows;r++){ checks += `<label style="display:inline-flex;align-items:center;gap:6px;margin-right:8px;">
        <input type="checkbox" class="rowcb" data-row="${r}"/><span>${r}줄</span></label>`; }
      div.innerHTML = `<select class="r-stu"></select><span>는</span>
        <div style="display:flex;flex-wrap:wrap;gap:6px;justify-content:center;">${checks}</div><span>에 배치</span>
        <button class="remove-btn ghost" onclick="this.parentElement.remove(); updateRowConditions(); saveState();">삭제</button>`;
      c.appendChild(div); refreshStudentOptions();
      const sel = div.querySelector('.r-stu'); if(rc && rc.student) sel.value=String(rc.student);
      div.querySelector('.r-stu').addEventListener('change', ()=>{ updateRowConditions(); saveState(); });
      div.querySelectorAll('.rowcb').forEach(cb=>cb.addEventListener('change', ()=>{ updateRowConditions(); saveState(); }));
      if(rc && rc.rows){ rc.rows.forEach(r=>{ const cb=div.querySelector(`.rowcb[data-row="${r}"]`); if(cb) cb.checked=true; }); }
    }
    function updateRowConditions(){
      const res=[]; document.querySelectorAll('#rowConditions .row-condition-item').forEach(item=>{
        const v=item.querySelector('.r-stu').value; if(!v) return;
        const rows=[]; item.querySelectorAll('.rowcb:checked').forEach(cb=>rows.push(parseInt(cb.dataset.row)));
        if(rows.length>0) res.push({student:parseInt(v), rows});
      }); rowConditions=res;
    }

    function addFixedCondition(returnEl=false, data){
      const c = document.getElementById('fixedConditions'); const div = document.createElement('div'); div.className='fixed-item';
      const maxSeat = seatCount(); const preSeat = data && data.seat ? data.seat : '';
      div.innerHTML = `<select class="f-stu"></select><span>→ 자리</span>
        <input type="number" class="f-seat" min="1" max="${maxSeat}" placeholder="1~${maxSeat}" style="width:100px" value="${preSeat}"/>
        <button class="remove-btn ghost" onclick="this.parentElement.remove(); updateFixedConditions(); saveState();">삭제</button>`;
      const stuSel = div.querySelector('.f-stu'); const seatInp = div.querySelector('.f-seat');
      c.appendChild(div); refreshStudentOptions();
      if(data && data.student){ stuSel.value = String(data.student); }
      const handler = ()=>{ updateFixedConditions(); saveState(); };
      stuSel.addEventListener('change', handler); stuSel.addEventListener('focus', ()=>{ _lastStuEl = stuSel; }); stuSel.addEventListener('click', ()=>{ _lastStuEl = stuSel; });
      seatInp.addEventListener('input', handler); updateFixedConditions(); return returnEl ? div : undefined;
    }
    function updateFixedConditions(){
      const maxSeat = seatCount(); const res=[];
      document.querySelectorAll('#fixedConditions .fixed-item').forEach(item=>{
        const s=item.querySelector('.f-stu').value; const seat=parseInt(item.querySelector('.f-seat').value);
        if(!s || !seat) return; if(seat>=1 && seat<=maxSeat) res.push({student:parseInt(s), seat});
      }); fixedConditions=res;
    }

    function wireSchematicClicks(){
      ['seatSchematicHome','seatSchematicPanel'].forEach(id=>{
        const root = el(id);
        root.addEventListener('click', (e)=>{
          const cell = e.target.closest('.cell.clickable'); if(!cell) return;
          handleSeatPick(cell, parseInt(cell.dataset.seat,10));
        });
        root.addEventListener('keydown', (e)=>{
          if(e.key!=='Enter' && e.key!==' ') return;
          const cell = e.target.closest('.cell.clickable'); if(!cell) return;
          e.preventDefault(); handleSeatPick(cell, parseInt(cell.dataset.seat,10));
        });
      });
    }
    function handleSeatPick(cell, seat){
      cell.classList.add('picked'); setTimeout(()=>cell.classList.remove('picked'), 220);
      let item=null; if(_lastStuEl && document.body.contains(_lastStuEl)) item=_lastStuEl.closest('.fixed-item'); else item=addFixedCondition(true);
      const seatInp=item.querySelector('.f-seat'); seatInp.value=seat; seatInp.dispatchEvent(new Event('input',{bubbles:true}));
      const stuSel=item.querySelector('.f-stu'); if(!stuSel.value){ stuSel.focus(); _lastStuEl=stuSel; } saveState();
    }

    function groupBySeatPos(seatPos){
      for(let g=0; g<seats.length; g++){ for(let r=0; r<seats[g].length; r++){ const [L,R]=seats[g][r]; if(L===seatPos || R===seatPos) return g+1; } } return null;
    }
    function rowOfSeatPos(seatPos){ for(let g=0; g<seats.length; g++){ for(let r=0; r<seats[g].length; r++){ const [L,R]=seats[g][r]; if(L===seatPos || R===seatPos){ return r+1; } } } return null; }

    function shuffle(a){ const arr=[...a]; for(let i=arr.length-1;i>0;i--){ const j=Math.floor(Math.random()*(i+1)); const tmp=arr[i]; arr[i]=arr[j]; arr[j]=tmp; } return arr; }
    function safePick(arr){ if(!Array.isArray(arr) || arr.length===0) return null; const j=Math.floor(Math.random()*arr.length); return arr[j]; }
    function moveToSeat(arr, student, target){
      if(target==null) return false;
      const cur = arr.indexOf(student);
      if(cur===-1) return false;
      if(cur===target) return true;
      const tmp = arr[target];
      arr[target]=student;
      arr[cur]=tmp;
      return true;
    }

    function validateFinal(arr){
      const N=config.numStudents||0, cap=seatCount(); if(N===0) return false;
      // must contain each 1..N exactly once
      const seen=new Array(N+1).fill(0);
      for(let i=0;i<cap;i++){ const v=arr[i]; if(v==null) continue; if(v>=1 && v<=N) seen[v]++; }
      for(let i=1;i<=N;i++){ if(seen[i]!==1) return false; }
      // fixed constraints
      for(const f of fixedConditions){ if(arr[f.seat-1]!==f.student) return false; }
      // 2명 떨어뜨리기: enforced far rows
      for(const c of conditions){
        const p1=arr.indexOf(c.student1)+1, p2=arr.indexOf(c.student2)+1;
        const g1=groupBySeatPos(p1), g2=groupBySeatPos(p2), last=seats.length;
        if(!((g1===1 && g2===last) || (g1===last && g2===1))) return false;
        const r1=rowOfSeatPos(p1), r2=rowOfSeatPos(p2);
        const lastRow1 = seats[0].length, lastRowLast=seats[last-1].length;
        const front1 = [1,2].filter(x=>x<=lastRow1);
        const backLast = [lastRowLast-1,lastRowLast].filter(x=>x>=1);
        // one is in front1 and the other in backLast
        const condA = (g1===1 && front1.includes(r1) && g2===last && backLast.includes(r2));
        const condB = (g2===1 && front1.includes(r2) && g1===last && backLast.includes(r1));
        if(!(condA || condB)) return false;
      }
      // 3명 조건
      if((config.numGroups||0)===3){
        for(const tri of triConditions){
          const {s1,s2,s3}=tri;
          const p1=arr.indexOf(s1)+1, p2=arr.indexOf(s2)+1, p3=arr.indexOf(s3)+1;
          const g1=groupBySeatPos(p1), g2=groupBySeatPos(p2), g3=groupBySeatPos(p3);
          if(!(g1===1 && g2===2 && g3===3)) return false;
          const r1=rowOfSeatPos(p1), r2=rowOfSeatPos(p2), r3=rowOfSeatPos(p3);
          const lastRow1 = seats[0].length, lastRow2=seats[1].length, lastRow3=seats[2].length;
          const front1 = [1,2].filter(x=>x<=lastRow1), back2 = [lastRow2-1,lastRow2].filter(x=>x>=1), front3 = [1,2].filter(x=>x<=lastRow3);
          const back1 = [lastRow1-1,lastRow1].filter(x=>x>=1), front2 = [1,2].filter(x=>x<=lastRow2), back3 = [lastRow3-1,lastRow3].filter(x=>x>=1);
          const patternA = (front1.includes(r1) && back2.includes(r2) && front3.includes(r3));
          const patternB = (back1.includes(r1) && front2.includes(r2) && back3.includes(r3));
          if(!(patternA || patternB)) return false;
        }
      }
      return true;
    }

    function generateSeating(){
      const btn=el('generateBtn'); btn.disabled=true; btn.textContent='배치 중...';
      setTimeout(()=>{
        try{
          if(!config.numStudents || !config.numGroups){ throw new Error('학생 수/분단 수를 입력하세요.'); }
          updateConditions(); updateRowConditions(); updateFixedConditions(); updateTriConditions();
          seatingPlan = runGenerator();
          saveState(); displaySeating(); navigateResult();
          if((config.numGroups||0)===3 && triConditions.length>0){ triPatternState = (triPatternState==='A'?'B':'A'); localStorage.setItem('triPatternState', triPatternState); }
         twoPatternFlip = (twoPatternFlip==='A'?'B':'A'); localStorage.setItem('twoPatternFlip', twoPatternFlip); }catch(e){ console.error(e); switchView('home'); el('classroom-display').innerHTML = `<div class="alert">생성 실패</div>`; }
        finally{ btn.disabled=false; btn.textContent='자리 배치 생성'; }
      }, 20);
    }
    function regenerateSeating(){
      const btn=el('regenBtn'); btn.disabled=true; btn.textContent='배치 중...';
      setTimeout(()=>{
        try{
          updateConditions(); updateRowConditions(); updateFixedConditions(); updateTriConditions();
          seatingPlan = runGenerator(); saveState(); displaySeating();
          if((config.numGroups||0)===3 && triConditions.length>0){ triPatternState = (triPatternState==='A'?'B':'A'); localStorage.setItem('triPatternState', triPatternState); }
         twoPatternFlip = (twoPatternFlip==='A'?'B':'A'); localStorage.setItem('twoPatternFlip', twoPatternFlip); }catch(e){ console.error(e); el('classroom-display').innerHTML = `<div class="alert">생성 실패</div>`; }
        finally{ btn.disabled=false; btn.textContent='자리 배치 생성'; }
      }, 20);
    }

    function runGenerator(){
      const cap = seatCount(), N=config.numStudents||0, G=config.numGroups||0;
      const alertBox = el('capacityAlert');
      if(N>cap){ alertBox.style.display='block'; alertBox.textContent = `학생 수가 좌석 수를 초과했습니다. (현재 좌석 ${cap}석) — 분단/줄 수를 늘리세요.`; throw new Error('학생 수가 좌석 수를 초과합니다.'); }
      else { alertBox.style.display='none'; alertBox.textContent=''; }

      for(const f of fixedConditions){ if(f.student<1 || f.student>N) throw new Error(`고정 자리의 학생 번호(${f.student})가 학생 수 범위를 벗어났습니다.`);
        if(f.seat<1 || f.seat>cap) throw new Error('고정 자리 범위를 벗어났습니다.'); }
      for(const c of conditions){ if(c.student1<1 || c.student2<1 || c.student1>N || c.student2>N) throw new Error('떨어뜨릴 조건 번호 확인'); }
      for(const rc of rowConditions){ if(rc.student<1 || rc.student>N) throw new Error('줄 배치 조건 번호 확인'); }
      if(G===3){ for(const tri of triConditions){ const {s1,s2,s3}=tri; if([s1,s2,s3].some(x=>x<1 || x>N)) throw new Error('3명 조건 번호 확인'); } }

      const seatSet=new Set(), stuSet=new Set();
      for(const f of fixedConditions){
        if(seatSet.has(f.seat)) throw new Error('같은 자리에 여러 학생을 고정했습니다.');
        if(stuSet.has(f.student)) throw new Error('같은 학생을 여러 자리에 고정했습니다.');
        seatSet.add(f.seat); stuSet.add(f.student);
      }

      const MAX_TRIES=1800;
      for(let t=0; t<MAX_TRIES; t++){
        let arr = new Array(cap).fill(null);
        const students = shuffle(Array.from({length:N},(_,i)=>i+1));
        for(let i=0;i<N;i++) arr[i]=students[i];

        // place fixed
        for(const f of fixedConditions){
          const target=f.seat-1;
          let cur=arr.indexOf(f.student);
          if(cur===-1){
            const prev = arr[target];
            arr[target]=f.student;
            if(prev!=null){
              let idx = arr.findIndex((x,ii)=>x===null && ii!==target);
              if(idx===-1){ idx = arr.findIndex((x,ii)=>ii!==target); }
              if(idx!==-1) arr[idx]=prev;
            }
          }else if(cur!==target){
            const tmp=arr[target]; arr[target]=arr[cur]; arr[cur]=tmp;
          }
        }

        // fill remaining nulls with missing numbers
        let next=1; for(let i=0;i<arr.length;i++){ if(arr[i]==null){ while(arr.includes(next) || next>N){ next++; if(next>N) break; } if(next<=N) arr[i]=next; } }

        const isFixedPos=(i)=>fixedConditions.some(f=>f.seat-1===i);
        const groupSlots=(g)=>{ const list=[]; for(let r=0; r<seats[g-1].length; r++){ const [L,R]=seats[g-1][r]; if(L) list.push(L-1); if(R) list.push(R-1);} return list; };
        const leftPos =(g,r)=>{ const x=seats[g-1][r][0]; return x?x-1:null; };
        const rightPos=(g,r)=>{ const x=seats[g-1][r][1]; return x?x-1:null; };

        // enforce 2-person separation front/back far
        if(G>=2){
          const usePatternA = twoPatternFlip==='A';
          for(const c of conditions){
            const s1=c.student1, s2=c.student2;
            const last=seats.length;
            const lastRow1 = seats[0].length, lastRowLast=seats[last-1].length;
            const frontRows1=[0,1].filter(x=>x<lastRow1);
            const backRowsLast=[lastRowLast-2,lastRowLast-1].filter(x=>x>=0);

            const frontCandidates=[];
            frontRows1.forEach(r=>{
              const left = leftPos(1, r);
              if(left!=null && left < N) frontCandidates.push(left);
              const right = rightPos(1, r);
              if(right!=null && right < N) frontCandidates.push(right);
            });

            const backCandidates=[];
            backRowsLast.forEach(r=>{
              const right = rightPos(last, r);
              if(right!=null && right < N) backCandidates.push(right);
              const left = leftPos(last, r);
              if(left!=null && left < N) backCandidates.push(left);
            });

            const frontTarget = safePick(frontCandidates);
            const backTarget = safePick(backCandidates);
            if(frontTarget==null || backTarget==null || isFixedPos(frontTarget) || isFixedPos(backTarget)){ arr=null; break; }

            const placements = usePatternA
              ? [[s1, frontTarget],[s2, backTarget]]
              : [[s1, backTarget],[s2, frontTarget]];

            let ok=true;
            for(const [stu, target] of placements){
              if(!moveToSeat(arr, stu, target)){ ok=false; break; }
            }
            if(!ok){ arr=null; break; }
          }
          if(!arr) continue;
        }

        // 3-person pattern (front/back toggled)
        if(G===3 && triConditions.length>0){
          for(const tri of triConditions){
            const {s1,s2,s3}=tri;
            let p1=arr.indexOf(s1), p2=arr.indexOf(s2), p3=arr.indexOf(s3);
            const last1=seats[0].length-1, last2=seats[1].length-1, last3=seats[2].length-1;
            const frontRows1=[0,1].filter(x=>x<=last1), backRows2=[last2-1,last2].filter(x=>x>=0), frontRows3=[0,1].filter(x=>x<=last3);
            const backRows1=[last1-1,last1].filter(x=>x>=0), frontRows2=[0,1].filter(x=>x<=last2), backRows3=[last3-1,last3].filter(x=>x>=0);
            let t1=null,t2=null,t3=null;
            if(triPatternState==='A'){
              t1 = leftPos(1, safePick(frontRows1));
              t2 = leftPos(2, safePick(backRows2));
              t3 = rightPos(3, safePick(frontRows3));
            }else{
              t1 = leftPos(1, safePick(backRows1));
              t2 = leftPos(2, safePick(frontRows2));
              t3 = rightPos(3, safePick(backRows3));
            }
            if([t1,t2,t3].some(v=>v==null) || fixedConditions.some(f=>[t1,t2,t3].includes(f.seat-1))){ arr=null; break; }
            const tmp1=arr[t1]; arr[t1]=s1; arr[p1]=tmp1;
            const tmp2=arr[t2]; arr[t2]=s2; arr[p2]=tmp2;
            const tmp3=arr[t3]; arr[t3]=s3; arr[p3]=tmp3;
          }
          if(!arr) continue;
        }

        // row-specific
        for(const rc of rowConditions){
          const s=rc.student;
          let cur=arr.indexOf(s);
          const curRow = rowOfSeatPos(cur+1);
          if(rc.rows.includes(curRow)) continue;
          if(fixedConditions.some(f=>f.seat-1===cur)){ arr=null; break; }
          const cands=[];
          for(let g=1; g<=seats.length; g++){
            for(const r of rc.rows){
              const row = seats[g-1][r-1];
              if(!row) continue;
              const [L,R]=row;
              if(L && !fixedConditions.some(f=>f.seat-1===L-1)) cands.push(L-1);
              if(R && !fixedConditions.some(f=>f.seat-1===R-1)) cands.push(R-1);
            }
          }
          if(cands.length===0){ arr=null; break; }
          const tIdx = safePick(cands);
          const tmp=arr[tIdx]; arr[tIdx]=s; arr[cur]=tmp;
        }
        if(!arr) continue;

        if(!validateFinal(arr)) continue;
        return arr;
      }
      throw new Error('후보 좌석이 없습니다: 조건이 서로 충돌할 수 있습니다.');
    }

    function displaySeating(){
      const elc=el('classroom-display');
      if(!seatingPlan || seatingPlan.length===0){ elc.className='placeholder'; elc.textContent='자리 배치를 생성해주세요.'; return; }
      elc.className='';
      const N=config.numStudents||0;
      const groupsHTML=[];
      for(let g=0; g<seats.length; g++){
        let h = '<div class="group"><div class="group-title">'+(g+1)+'분단</div>';
        for(let r=0; r<seats[g].length; r++){
          const [L,R]=seats[g][r];
          const presentL = !!(L && L<=N);
          const presentR = !!(R && R<=N);
          const isSingle = (presentL && !presentR) || (!presentL && presentR);
          const cls = isSingle ? (presentL ? 'row left' : 'row right') : 'row';
          h += '<div class="'+cls+'">';
          if(presentL){ const stu=seatingPlan[L-1]; if(stu) h+= seatDiv(stu); } else if(L){ h+= seatBlank(); }
          if(presentR){ const stu=seatingPlan[R-1]; if(stu) h+= seatDiv(stu); } else if(R){ h+= seatBlank(); }
          h += '</div>';
        }
        h+='</div>'; groupsHTML.push(h);
      }
      const html = '<div class="classroom"><div class="podium">교탁</div>'+groupsHTML.join('')+'</div>'+renderList();
      elc.innerHTML = html;
    }
    function seatDiv(stu){ return `<div class="seat" title="${stu}번">${stu}</div>`; }
    function seatBlank(){ return `<div class="seat blank" aria-hidden="true"></div>`; }
    function renderList(){
      const cap=seatCount(), N=config.numStudents||0;
      let h='<div class="list"><div class="section-title" style="border-bottom:none;margin:0 0 8px 0;"><span class="dot"></span> 학생 배치 목록</div><div class="grid">';
      for(let i=0;i<cap;i++){ const pos=i+1; if(pos>N) continue; const stu=seatingPlan[i]; if(!stu) continue;
        h+=`<div style="padding:12px;background:#fff;border:1px solid var(--border);border-radius:10px;"><div style="font-weight:850;font-size:16px">${stu}번</div><div class="chip" style="margin-top:6px;">자리 ${pos}번</div></div>`; }
      h+='</div></div>'; return h;
    }

    function saveState(){
      try{ const obj={config, conditions, triConditions, rowConditions, fixedConditions, seatingPlan, view:(location.hash==='#result'?'result':'home')};
        localStorage.setItem(LS_KEY, JSON.stringify(obj)); }catch(e){ console.warn('state save failed', e); }
    }
    function loadState(){
      try{
        const raw=localStorage.getItem(LS_KEY); if(!raw) return; const obj=JSON.parse(raw);
        if(obj && typeof obj==='object'){
          if(obj.config){ config = Object.assign({numStudents:null,numGroups:null,rowsPerGroupArr:[],singleFlags:[],singleSides:[], autoSingleAssigned:false}, obj.config); }
          if(config.numStudents!=null) el('numStudents').value = config.numStudents;
          if(config.numGroups!=null) el('numGroups').value = config.numGroups;
          buildPerGroupRowsInputs(true);
          buildSingleControls(true);

          conditions = Array.isArray(obj.conditions)?obj.conditions:[];
          triConditions = Array.isArray(obj.triConditions)?obj.triConditions:[];
          rowConditions = Array.isArray(obj.rowConditions)?obj.rowConditions:[];
          fixedConditions = Array.isArray(obj.fixedConditions)?obj.fixedConditions:[];
          seatingPlan = Array.isArray(obj.seatingPlan)?obj.seatingPlan:[];

          const triWrap = document.getElementById('triConditions'); triWrap.innerHTML=''; for(const tc of triConditions){ addTriCondition(); const last=triWrap.lastElementChild; if(last){ last.querySelector('.t-a').value=tc.s1; last.querySelector('.t-b').value=tc.s2; last.querySelector('.t-c').value=tc.s3; } const twoWrap = document.getElementById('conditions'); twoWrap.innerHTML=''; for(const cnd of conditions){ addCondition(); const last=twoWrap.lastElementChild; if(last){ last.querySelector('.c-a').value=cnd.student1; last.querySelector('.c-b').value=cnd.student2; } }}
          const rowWrap = document.getElementById('rowConditions'); rowWrap.innerHTML=''; for(const rc of rowConditions){ addRowCondition(rc); }
          const fixedWrap = document.getElementById('fixedConditions'); fixedWrap.innerHTML=''; for(const fc of fixedConditions){ addFixedCondition(false, fc); }
        }
      }catch(e){ console.warn('state load failed', e); }
    }
  </script>
</body>
</html>
