[배점_조합_생성기_fixed.html](https://github.com/user-attachments/files/23147138/_._._fixed.html)
<!DOCTYPE html>
<html lang="ko">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>배점 조합 생성기 (2·3·4·5점)</title>
  <style>
    :root{ --bg:#f6f7f8; --panel:#fff; --border:#e5e7eb; --text:#111; --muted:#6b7280; --btn:#111827; --btn-text:#fff; }
    *{box-sizing:border-box}
    html,body{margin:0;padding:0}
    body{font-family:-apple-system,BlinkMacSystemFont,"Segoe UI",Roboto,"Noto Sans KR",Arial,"Apple SD Gothic Neo","Malgun Gothic",sans-serif; background:var(--bg); color:var(--text); font-size:18px; line-height:1.6}
    .wrap{max-width:980px;margin:32px auto;padding:20px}
    .card{background:var(--panel);border:1px solid var(--border);border-radius:14px;padding:22px}
    h1{font-size:28px;margin:0 0 12px}
    p.desc{margin:0 0 18px;color:var(--muted);font-size:17px}
    .grid{display:grid;grid-template-columns:1fr 1fr;gap:16px}
    .field{display:flex;flex-direction:column;gap:8px}
    label{font-size:18px;color:#1f2937}
    input[type="number"], select{width:100%;padding:10px 12px;border:1px solid var(--border);border-radius:8px;background:#fff;font-size:16px;font-variant-numeric:tabular-nums;font-feature-settings:"tnum" 1}
    .row{display:flex;gap:10px;flex-wrap:wrap;align-items:center}
    .between{display:flex;justify-content:space-between;align-items:center;gap:10px}
    button{appearance:none;border:0;border-radius:10px;padding:10px 14px;background:var(--btn);color:var(--btn-text);font-weight:700;cursor:pointer;font-size:15px;height:38px;display:flex;align-items:center;justify-content:center}
    button.ghost{background:#eef0f3;color:#111;border:1px solid var(--border);font-weight:600}
    .btn-sm{padding:6px 10px;font-size:13px;height:32px;border-radius:8px}
    .muted{color:var(--muted);font-size:16px}
    .spacer{height:16px}
    table{width:100%;border-collapse:collapse;font-variant-numeric:tabular-nums;font-feature-settings:"tnum" 1;table-layout:fixed}
    th,td{padding:12px 10px;border-bottom:1px solid var(--border);text-align:center;font-size:16px;vertical-align:middle}
    thead th{font-size:16px;color:#374151}
    tbody tr:hover{background:#fafafa}
    .stats{display:flex;gap:16px;flex-wrap:wrap;align-items:center;margin:8px 0 0}
    .footer{margin-top:12px;display:flex;justify-content:space-between;align-items:center}
    .error{color:#b91c1c;font-weight:700}
    .section-title{font-size:16px;color:#374151;margin:8px 0}
    .divider{height:1px;background:var(--border);margin:14px 0}
    .right{margin-left:auto}

    /* Filters */
    .filters{display:grid;grid-template-columns:auto auto auto auto 1fr;gap:10px;align-items:center}
    .filters label{display:flex;align-items:center;gap:8px;margin:0;white-space:nowrap}
    .filters select,.filters input{height:38px}

    .nowrap{white-space:nowrap;word-break:keep-all}

    /* Conditions: pt | type | count | delete */
    .cond-row{display:grid;grid-template-columns:88px 180px auto 70px;gap:8px;align-items:center;margin-top:8px}
    .cond-pt{width:88px}
    .cond-type-wrap{display:flex;gap:8px;align-items:center}
    .cond-type-wrap label{display:flex;align-items:center;gap:4px;font-size:14px}
    .cond-count{width:110px;min-width:90px;height:36px;padding:4px 10px;font-size:14px;line-height:1.25;box-sizing:border-box}
    .cond-count option{font-size:14px}
    .cnt-label{font-size:14px;color:#374151;white-space:nowrap}
    .cond-count-wrap{display:flex;align-items:center;gap:6px}
    .cond-del{height:34px;font-size:13px;display:flex;align-items:center;justify-content:center}
    @supports (-webkit-touch-callout: none) {
      .cond-count{padding-right:24px;}
    }
  </style>
</head>
<body>
  <div class="wrap">
    <!-- HOME -->
    <div class="card" id="homeView">
      <h1>배점 조합 생성기 (2·3·4·5점)</h1>
      <p class="desc">문항 수와 총점, 사용할 배점(2/3/4/5)을 선택하면 조건을 만족하는 모든 조합을 계산합니다.</p>

      <div class="grid">
        <div class="field">
          <label for="qCount">문항 수</label>
          <input id="qCount" type="number" min="1" step="1" placeholder="예: 25" />
        </div>
        <div class="field">
          <label for="totalScore">총점</label>
          <div class="row">
            <input id="totalScore" type="number" min="1" step="1" placeholder="예: 100" style="flex:1" />
            <button type="button" class="ghost" data-quick="100">100</button>
            <button type="button" class="ghost" data-quick="60">60</button>
          </div>
        </div>
      </div>

      <div class="spacer"></div>

      <div class="field">
        <label>사용할 배점 선택</label>
        <div class="row" id="pointsRow" style="font-size:18px">
          <label class="row" style="gap:8px"><input type="checkbox" class="pt" value="2"> 2점</label>
          <label class="row" style="gap:8px"><input type="checkbox" class="pt" value="3" checked> 3점</label>
          <label class="row" style="gap:8px"><input type="checkbox" class="pt" value="4" checked> 4점</label>
          <label class="row" style="gap:8px"><input type="checkbox" class="pt" value="5" checked> 5점</label>
        </div>
      </div>

      <div class="spacer"></div>

      <div class="field">
        <div class="between">
          <label>추가 조건 (선택)</label>
          <div class="row">
            <button type="button" id="addCondBtn" class="ghost btn-sm">조건 추가</button>
            <button type="button" id="clearCondBtn" class="ghost btn-sm">조건 모두 삭제</button>
          </div>
        </div>
        <div id="condList">
          <div class="cond-row">
            <select class="cond-pt">
              <option value="2">2점</option>
              <option value="3">3점</option>
              <option value="4">4점</option>
              <option value="5" selected>5점</option>
            </select>
            <div class="cond-type-wrap">
              <label><input type="checkbox" class="cond-minchk"> 최소 ≥</label>
              <label><input type="checkbox" class="cond-eqchk"> 정확히 =</label>
            </div>
            <div class="cond-count-wrap"><span class="cnt-label">개수</span><select class="cond-count"></select></div>
            <button type="button" class="ghost btn-sm cond-del">삭제</button>
          </div>
        </div>
      </div>

      <div class="spacer"></div>

      <div class="row">
        <button type="button" id="runBtn">계산</button>
        <button type="button" id="resetBtn" class="ghost">초기화</button>
        <span id="status" class="muted"></span>
      </div>
    </div>

    <!-- RESULT -->
    <div class="card" id="resultView" style="display:none">
      <div class="row" style="align-items:center">
        <h1 style="margin:0">결과</h1>
        <span class="muted right" id="summaryText"></span>
      </div>

      <div class="section-title">필터(특정 배점의 개수로 좁혀보기)</div>
      <div class="filters">
        <label class="nowrap">배점
          <select id="filterPoint"></select>
        </label>
        <label class="nowrap">개수
          <input id="filterCount" type="number" min="0" step="1" value="0" />
        </label>
        <button type="button" id="applyFilterBtn" class="ghost">필터 적용</button>
        <button type="button" id="clearFilterBtn2" class="ghost">필터 해제</button>
        <span class="muted" id="filterStatus"></span>
      </div>

      <div class="divider"></div>

      <div class="row">
        <button type="button" id="homeBtn">처음으로</button>
        <button type="button" id="csvBtn" class="ghost" disabled>CSV로 저장</button>
        <span id="status2" class="muted"></span>
      </div>

      <div class="spacer"></div>

      <div id="resultArea">
        <table id="resultTable" hidden>
          <thead>
            <tr id="theadRow"></tr>
          </thead>
          <tbody></tbody>
        </table>
        <p id="emptyMsg" class="muted">아직 계산하지 않았습니다.</p>
      </div>

      <div class="footer">
        <div class="stats" id="statsBar" hidden>
          <span class="stat"><b id="comboCount">0</b>개 조합</span>
          <span class="stat" id="sortHint">정렬: 높은 배점 많은 순</span>
        </div>
        <span class="muted">ⓘ 배점 후보는 선택한 값만 사용</span>
      </div>
    </div>
  </div>

  <script>
  document.addEventListener('DOMContentLoaded', function(){
    var $ = function(sel, el){ return (el||document).querySelector(sel); };
    var $$ = function(sel, el){ return Array.prototype.slice.call((el||document).querySelectorAll(sel)); };

    // ===== Helpers =====
    function getMaxCount(){ var q=$('#qCount'); var N=parseInt(q&&q.value,10); return (isFinite(N)&&N>0)?N:50; }
    function buildCountOptions(selectEl, def){ if(!selectEl) return; var max=getMaxCount(); var html=''; for(var i=0;i<=max;i++){ html+='<option value="'+i+'"'+(i===def?' selected':'')+'>'+i+'</option>'; } selectEl.innerHTML=html; }
    function bindExclusive(row){ var minC=row.querySelector('.cond-minchk'); var eqC=row.querySelector('.cond-eqchk'); function toggle(e){ if(e.target===minC && minC.checked) eqC.checked=false; if(e.target===eqC && eqC.checked) minC.checked=false; } minC.addEventListener('change',toggle); eqC.addEventListener('change',toggle); }

    // ===== Conditions UI =====
    function initRow(row){
      buildCountOptions(row.querySelector('.cond-count'), 1);
      bindExclusive(row);
      var del=row.querySelector('.cond-del');
      if(del){
        del.addEventListener('click', function(e){
          e.preventDefault();
          row.remove();
          if(!$('#condList').children.length){ addConditionRow(5,1); }
        });
      }
    }
    function addConditionRow(pt,cnt){
      if(pt==null)pt=5; if(cnt==null)cnt=1;
      var row=document.createElement('div');
      row.className='cond-row';
      row.innerHTML='        <select class="cond-pt">          <option value="2">2점</option>          <option value="3">3점</option>          <option value="4">4점</option>          <option value="5">5점</option>        </select>        <div class="cond-type-wrap">          <label><input type="checkbox" class="cond-minchk"> 최소 ≥</label>          <label><input type="checkbox" class="cond-eqchk"> 정확히 =</label>        </div>        <div class="cond-count-wrap"><span class="cnt-label">개수</span><select class="cond-count"></select></div>        <button type="button" class="ghost btn-sm cond-del">삭제</button>';
      row.querySelector('.cond-pt').value=String(pt);
      $('#condList').appendChild(row);
      initRow(row);
      buildCountOptions(row.querySelector('.cond-count'), cnt);
    }

    // Initialize existing default row in HTML
    $$('#condList .cond-row').forEach(initRow);

    // Buttons: add/clear
    $('#addCondBtn').addEventListener('click', function(e){ e.preventDefault(); addConditionRow(); });
    $('#clearCondBtn').addEventListener('click', function(e){ e.preventDefault(); $('#condList').innerHTML=''; addConditionRow(5,1); });

    // Update count selects when question count changes
    $('#qCount').addEventListener('input', function(){ $$('.cond-count').forEach(function(sel){ var cur=parseInt(sel.value,10)||1; buildCountOptions(sel, Math.min(cur, getMaxCount())); }); });

    // Quick fill total score
    $$('button[data-quick]').forEach(function(btn){ btn.addEventListener('click', function(e){ e.preventDefault(); var v=btn.getAttribute('data-quick'); var input=$('#totalScore'); if(input){ input.value=v; var ev=document.createEvent('Event'); ev.initEvent('input',true,true); input.dispatchEvent(ev);} }); });

    // ===== Result logic =====
    var homeView=$('#homeView'); var resultView=$('#resultView');

    function readConditions(){
      var rows=$$('.cond-row'); var minMap={2:0,3:0,4:0,5:0}; var exactMap={2:null,3:null,4:null,5:null};
      rows.forEach(function(r){
        var pt=parseInt(r.querySelector('.cond-pt').value,10);
        var count=parseInt(r.querySelector('.cond-count').value,10)||0;
        var isMin=r.querySelector('.cond-minchk').checked;
        var isEq=r.querySelector('.cond-eqchk').checked;
        if(!isMin && !isEq) return;
        if(isEq){ exactMap[pt]=count; } else if(isMin){ minMap[pt]=Math.max(minMap[pt],count); }
      });
      for(var p=2;p<=5;p++){ if(exactMap[p]!==null) minMap[p]=Math.max(minMap[p],exactMap[p]); }
      return {minMap:minMap, exactMap:exactMap};
    }

    function solveGeneral(N,T,points,minMap,exactMap){
      var pts=points.slice().sort(function(a,b){return b-a;});
      var solutions=[];
      var minPt=Math.min.apply(null,pts), maxPt=Math.max.apply(null,pts);
      var cur=new Array(pts.length).fill(0);

      function requiredRemainingQ(){
        var req=0;
        for(var k=0;k<pts.length;k++){
          var ex=exactMap[pts[k]];
          if(ex!==null) req+=Math.max(0,ex-cur[k]);
          else req+=Math.max(0,(minMap[pts[k]]||0)-cur[k]);
        }
        return req;
      }

      function dfs(i,usedQ,usedS){
        if(i===pts.length-1){
          var remainingQ=N-usedQ;
          var remainingS=T-usedS;
          if(remainingQ<0) return;
          if(remainingQ*pts[i]===remainingS){
            cur[i]=remainingQ;
            for(var k=0;k<pts.length;k++){
              if(cur[k]<(minMap[pts[k]]||0)) return;
              var ex=exactMap[pts[k]];
              if(ex!==null && cur[k]!==ex) return;
            }
            solutions.push(cur.slice());
          }
          return;
        }
        var p=pts[i];
        var maxCount=N-usedQ;
        for(var cnt=0; cnt<=maxCount; cnt++){
          cur[i]=cnt;
          var nUsedQ=usedQ+cnt;
          var nUsedS=usedS+cnt*p;
          var remQ=N-nUsedQ;
          var remS=T-nUsedS;
          if(remQ<0) break;
          if(remS<remQ*minPt) continue;
          if(remS>remQ*maxPt) continue;
          var exHere=exactMap[p];
          if(exHere!==null && cnt>exHere) continue;
          if(requiredRemainingQ()>remQ) continue;
          dfs(i+1,nUsedQ,nUsedS);
        }
      }
      dfs(0,0,0);

      var idxMap={2:pts.indexOf(2),3:pts.indexOf(3),4:pts.indexOf(4),5:pts.indexOf(5)};
      var normalized=solutions.map(function(arr){
        return {a:idxMap[2]!==-1?arr[idxMap[2]]:0, b:idxMap[3]!==-1?arr[idxMap[3]]:0, c:idxMap[4]!==-1?arr[idxMap[4]]:0, d:idxMap[5]!==-1?arr[idxMap[5]]:0};
      });
      var sortKeys=pts;
      normalized.sort(function(x,y){
        function f(o,pt){return pt===5?o.d:pt===4?o.c:pt===3?o.b:o.a;}
        for(var si=0;si<sortKeys.length;si++){
          var pt=sortKeys[si];
          var diff=f(y,pt)-f(x,pt);
          if(diff) return diff;
        }
        return 0;
      });
      return normalized;
    }

    function buildHeader(selected){
      var thead=$('#theadRow'); var cols=['#'];
      if(selected.indexOf(2)>-1) cols.push('2점 개수');
      if(selected.indexOf(3)>-1) cols.push('3점 개수');
      if(selected.indexOf(4)>-1) cols.push('4점 개수');
      if(selected.indexOf(5)>-1) cols.push('5점 개수');
      cols.push('문항 합계','점수 합계');
      thead.innerHTML=cols.map(function(t){return '<th class="nowrap">'+t+'</th>';}).join('');
      return cols;
    }
    function render(solutions, selected){
      var table=$('#resultTable'); var tbody=$('#resultTable tbody'); var empty=$('#emptyMsg');
      tbody.innerHTML='';
      if(!solutions.length){
        table.hidden=true; empty.textContent='조건을 만족하는 경우의 수가 없습니다.';
        $('#csvBtn').disabled=true; $('#statsBar').hidden=true; return;
      }
      buildHeader(selected);
      solutions.forEach(function(s,i){
        var score=2*s.a+3*s.b+4*s.c+5*s.d;
        var parts=['<td>'+(i+1)+'</td>'];
        if(selected.indexOf(2)>-1) parts.push('<td>'+s.a+'</td>');
        if(selected.indexOf(3)>-1) parts.push('<td>'+s.b+'</td>');
        if(selected.indexOf(4)>-1) parts.push('<td>'+s.c+'</td>');
        if(selected.indexOf(5)>-1) parts.push('<td>'+s.d+'</td>');
        parts.push('<td>'+(s.a+s.b+s.c+s.d)+'</td>','<td>'+score+'</td>');
        var tr=document.createElement('tr');
        tr.innerHTML=parts.join('');
        tbody.appendChild(tr);
      });
      $('#comboCount').textContent=String(solutions.length);
      $('#statsBar').hidden=false; table.hidden=false; empty.textContent='';
      $('#csvBtn').disabled=false;
    }

    var lastSolutions=[]; var lastSelected=[3,4,5];
    function applyFilter(){
      if(!lastSolutions.length) return;
      var pt=parseInt($('#filterPoint').value,10); var cnt=parseInt($('#filterCount').value,10);
      function pick(s){ return pt===2?s.a:pt===3?s.b:pt===4?s.c:s.d; }
      var filtered=lastSolutions.filter(function(s){ return pick(s)===cnt; });
      render(filtered,lastSelected);
      $('#filterStatus').textContent=pt+'점이 '+cnt+'개인 조합만 보기 ('+filtered.length+'개)';
      $('#status2').textContent=filtered.length?'':'해당 조건의 조합이 없습니다.';
    }
    function clearFilter(){ render(lastSolutions,lastSelected); $('#filterStatus').textContent='필터 해제됨'; $('#status2').textContent=''; }

    $('#applyFilterBtn').addEventListener('click', function(e){ e.preventDefault(); applyFilter(); });
    $('#clearFilterBtn2').addEventListener('click', function(e){ e.preventDefault(); clearFilter(); });

    // CSV export
    $('#csvBtn').addEventListener('click', function(e){
      e.preventDefault();
      var headerCells=Array.prototype.map.call($('#theadRow').children, function(th){return th.textContent.trim();});
      var rows=[headerCells];
      $$('#resultTable tbody tr').forEach(function(tr){
        var cells=Array.prototype.map.call(tr.children, function(td){return td.textContent.trim();});
        rows.push(cells);
      });
      var csv=rows.map(function(r){
        return r.map(function(s){return (/[,"\n]/.test(s)?'"'+s.replace(/"/g,'""')+'"':s);}).join(',');
      }).join('\n');
      var blob=new Blob([csv],{type:'text/csv;charset=utf-8;'});
      var url=URL.createObjectURL(blob);
      var a=document.createElement('a'); a.href=url; a.download='배점_조합.csv'; a.click(); URL.revokeObjectURL(url);
    });

    // Navigation
    $('#homeBtn') && $('#homeBtn').addEventListener('click', function(e){ e.preventDefault(); $('#homeView').style.display='block'; $('#resultView').style.display='none'; window.scrollTo(0,0); });
    $('#resetBtn').addEventListener('click', function(e){ e.preventDefault(); resetAll(); });
    function resetAll(){
      $('#qCount').value=''; $('#totalScore').value='';
      $$('.pt').forEach(function(cb){ cb.checked=(cb.value!=='2'); });
      $('#status').textContent=''; lastSolutions=[]; lastSelected=[3,4,5];
      $('#resultTable tbody').innerHTML=''; $('#theadRow').innerHTML='';
      $('#resultTable').hidden=true; $('#emptyMsg').textContent='아직 계산하지 않았습니다.';
      $('#csvBtn').disabled=true; $('#statsBar').hidden=true; $('#filterStatus').textContent='';
      $('#filterCount').value=0; $('#filterPoint').innerHTML=''; $('#summaryText').textContent='';
      $('#condList').innerHTML='        <div class="cond-row">          <select class="cond-pt">            <option value="2">2점</option>            <option value="3">3점</option>            <option value="4">4점</option>            <option value="5" selected>5점</option>          </select>          <div class="cond-type-wrap">            <label><input type="checkbox" class="cond-minchk"> 최소 ≥</label>            <label><input type="checkbox" class="cond-eqchk"> 정확히 =</label>          </div>          <div class="cond-count-wrap"><span class="cnt-label">개수</span><select class="cond-count"></select></div>          <button type="button" class="ghost btn-sm cond-del">삭제</button>        </div>';
      $$('#condList .cond-row').forEach(initRow);
    }

    // Run
    $('#runBtn').addEventListener('click', function(e){
      e.preventDefault();
      var N=parseInt($('#qCount').value,10); var T=parseInt($('#totalScore').value,10); var status=$('#status');
      if(!isFinite(N)||N<=0){ status.innerHTML='<span class="error">문항 수를 올바르게 입력해 주세요.</span>'; return; }
      if(!isFinite(T)||T<=0){ status.innerHTML='<span class="error">총점을 올바르게 입력해 주세요.</span>'; return; }
      var selected=$$('.pt').filter(function(cb){return cb.checked;}).map(function(cb){return parseInt(cb.value,10);}).sort(function(a,b){return a-b;});
      if(!selected.length){ status.innerHTML='<span class="error">배점을 최소 1개 이상 선택해 주세요.</span>'; return; }
      var c=readConditions();
      for(var p=2;p<=5;p++){ if(((c.minMap[p]>0)||(c.exactMap[p]!==null)) && selected.indexOf(p)===-1){ status.innerHTML='<span class="error">조건에 '+p+'점이 포함되어 있지만 선택한 배점에 '+p+'점이 없습니다.</span>'; return; } }
      var minPossible=Math.min.apply(null,selected)*N; var maxPossible=Math.max.apply(null,selected)*N; if(T<minPossible||T>maxPossible){ status.innerHTML='<span class="error">불가능한 총점입니다. (가능 범위: '+minPossible+' ~ '+maxPossible+')</span>'; return; }
      var lowerBoundSum=selected.reduce(function(acc,p){return acc+(c.exactMap[p]!==null?c.exactMap[p]:(c.minMap[p]||0));},0); if(lowerBoundSum>N){ status.innerHTML='<span class="error">조건의 합계('+lowerBoundSum+')가 문항 수('+N+')를 초과합니다.</span>'; return; }
      status.textContent='계산 중…';
      var sols=solveGeneral(N,T,selected,c.minMap,c.exactMap); lastSolutions=sols; lastSelected=selected;
      $('#filterPoint').innerHTML=selected.map(function(p){return '<option value="'+p+'">'+p+'점</option>';}).join(''); $('#filterCount').value=0;
      $('#homeView').style.display='none'; $('#resultView').style.display='block';
      var condPieces=[]; selected.forEach(function(p){ if(c.exactMap[p]!==null){condPieces.push(p+'점='+c.exactMap[p]);} else if(c.minMap[p]){condPieces.push(p+'점≥'+c.minMap[p]);} });
      $('#summaryText').textContent='문항 '+N+'개, 총점 '+T+'점, 사용 배점: '+selected.join('·')+'점'+(condPieces.length?' — 조건: '+condPieces.join(', '):'');
      $('#status2').textContent=sols.length+'개 조합을 찾았습니다.'; render(sols,selected); window.scrollTo(0,0);
    });
  });
  </script>
</body>
</html>
