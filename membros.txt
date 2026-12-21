/* membros.js — aba Membros: cadastro e ajuste das pessoas da caixinha.
   Um membro com cota 0 é "só membro" (participa das rifas, não paga a caixinha); com 1 ou mais, é cotista.
   Os dados são os mesmos de S.cxs[].pess, então tudo que muda aqui aparece na aba Caixinha e vice-versa. */
(function () {
  'use strict';
  var CX = window.CX, u = CX.u, esc = u.esc, num = u.num, ui = CX.ui, V = CX.vault, K = CX.cx, A = CX.app, ic = ui.icon, view = CX.v, ACT = CX.act;
  function S() { return A.S; }
  function cx() { return CX.curCx(S()); }
  function find(id) { return cx().pess.find(function (p) { return p.id === id; }); }
  function plural(n, a, b) { return n + ' ' + (n === 1 ? a : b); }
  function guard(fn) { return V.hasVault() ? A.confirmPin('Confirme com o PIN').then(function (ok) { if (ok) return fn(); }) : fn(); }
  var MAX_MEMBROS = 500;

  view.mb = function () {
    var c = cx(), cot = K.cotistas(c), total = K.cotas(c);
    var rows = c.pess.slice().sort(function (a, b) { return a.nome.localeCompare(b.nome, 'pt-BR'); }).map(function (p) {
      var sub = [p.apelido ? '“' + esc(p.apelido) + '”' : '', esc(p.tel || 'sem WhatsApp')].filter(Boolean).join(' · ');
      return '<div class="pe" data-nm="' + esc((p.nome + ' ' + p.apelido).toLowerCase()) + '"><div class="grow"><button class="nm" type="button" data-a="mb-edit" data-id="' + esc(p.id) + '">' + esc(p.nome) + '</button><div class="sb">' + sub + '</div></div>' +
        '<div class="rf-step"><button class="ibtn" type="button" data-a="mb-c" data-id="' + esc(p.id) + '" data-d="-1" aria-label="Menos uma cota para ' + esc(p.nome) + '"' + (p.cotas <= 0 ? ' disabled' : '') + '>−</button>' +
        '<div class="mb-c" role="status" aria-label="' + plural(p.cotas, 'cota', 'cotas') + '"><b>' + p.cotas + '</b><small>' + (p.cotas === 1 ? 'cota' : 'cotas') + '</small></div>' +
        '<button class="ibtn" type="button" data-a="mb-c" data-id="' + esc(p.id) + '" data-d="1" aria-label="Mais uma cota para ' + esc(p.nome) + '">+</button></div></div>';
    }).join('');
    return view.picker(c) + '<div class="row sp"><h2 class="fd rf-title">Membros</h2><button class="btn sm" type="button" data-a="mb-add">' + ic('plus', 's') + 'Novo membro</button></div>' +
      '<div class="stats"><div class="stat"><b>' + c.pess.length + '</b><span>membros</span></div><div class="stat"><b>' + cot.length + '</b><span>na caixinha</span></div><div class="stat w"><b>' + total + '</b><span>cotas no total</span></div></div>' +
      (c.pess.length ? '<div class="card"><label for="mbSearch">Buscar membro</label><input id="mbSearch" type="search" autocomplete="off" maxlength="60" placeholder="Nome ou apelido">' +
        '<p class="note sm-top">Toque no nome para editar. Use − e + para ajustar as cotas. Cota 0 = só membro (participa das rifas, não paga a caixinha).</p><div id="mbList">' + rows + '</div><p class="note" id="mbNone" hidden>Nenhum membro encontrado.</p></div>'
        : '<div class="card empty"><div class="fd">Nenhum membro ainda</div><p>Cadastre um por um ou importe a lista inteira de uma vez (arquivo CSV, Excel ou lista colada).</p></div>') +
      '<div class="row"><button class="btn grow" type="button" data-a="mb-add">' + ic('plus', 's') + 'Novo membro</button><button class="btn g grow" type="button" data-a="mb-bulk">' + ic('up2', 's') + 'Importar lista</button></div>';
  };
  view.mbInput = function (e) {
    var t = e.target; if (!t || t.id !== 'mbSearch') return; var q = t.value.trim().toLowerCase(), n = 0;
    document.querySelectorAll('#mbList .pe').forEach(function (row) { var hide = !!q && row.getAttribute('data-nm').indexOf(q) < 0; row.hidden = hide; if (!hide) n++; });
    var none = document.getElementById('mbNone'); if (none) none.hidden = n > 0;
  };

  /* mês em que a pessoa entra: o mês que está aberto na caixinha (os anteriores não contam para ela) */
  function desdeAgora() { var s = A.S; return s.ano + '-' + u.p2(s.mes + 1); }
  var fields = function (p) {
    return [{ l: 'Nome', k: 'n', v: p ? p.nome : '', max: 60 }, { l: 'Apelido (opcional)', k: 'a', v: p ? p.apelido : '', max: 30 }, { l: 'WhatsApp com DDD (opcional)', k: 't', t: 'tel', m: 'tel', v: p ? p.tel : '', max: 24 },
      { l: 'Quantidade de cotas', k: 'c', t: 'number', m: 'numeric', v: p ? p.cotas : '1', max: 4, h: '0 = só membro, sem cota na caixinha.' }];
  };
  var chk = function (v) { var c = Math.floor(num(v.c)); return !v.n ? 'Informe o nome.' : (v.c === '' || c < 0 || c > 1000) ? 'As cotas vão de 0 a 1000.' : ''; };

  ACT['mb-add'] = async function () {
    var c = cx(); if (c.pess.length >= MAX_MEMBROS) return ui.toast('Limite de ' + MAX_MEMBROS + ' membros por caixinha.');
    var r = await ui.dialog({ title: 'Novo membro', fields: fields(null), actions: [{ l: 'Adicionar', k: 'ok' }, { l: 'Cancelar', k: null, c: 'g' }], check: chk });
    if (!r) return; c.pess.push({ id: u.uid(), nome: r.v.n, apelido: r.v.a, cotas: u.sint(num(r.v.c), 0, 1000, 1), tel: r.v.t, desde: desdeAgora() }); A.save(); ui.toast(r.v.n + ' adicionado');
  };
  ACT['mb-edit'] = async function (b) {
    var c = cx(), p = find(b.getAttribute('data-id')); if (!p) return;
    var r = await ui.dialog({ title: 'Editar membro', fields: fields(p), actions: [{ l: 'Salvar', k: 'ok' }, { l: 'Remover membro', k: 'del', c: 'd', nv: true }, { l: 'Cancelar', k: null, c: 'g' }], check: chk });
    if (!r) return;
    if (r.act === 'del') {
      if (!await ui.confirm({ title: 'Remover ' + p.nome + '?', msg: 'Os pagamentos dele na caixinha também serão apagados, e os totais dos meses anteriores deixam de contar o que ele pagou. O nome continua nos históricos das rifas. Se só quer tirar das cobranças, zere as cotas dele em vez de remover.', yes: 'Remover', danger: true, no: 'Voltar' })) return;
      return guard(function () {
        c.pess = c.pess.filter(function (x) { return x.id !== p.id; });
        [c.pag, c.mul].forEach(function (o) { Object.keys(o).forEach(function (k) { if (k.indexOf(p.id + '|') === 0) delete o[k]; }); });
        A.save(); ui.toast('Membro removido');
      });
    }
    var nc = u.sint(num(r.v.c), 0, 1000, 1);
    if (nc !== p.cotas && hasPast(c, p) && !await ui.confirm({ title: 'Mudar as cotas de ' + p.nome + '?', msg: 'A mudança vale para todos os meses, inclusive os já pagos: os totais antigos serão recalculados com ' + plural(nc, 'cota', 'cotas') + '.', yes: 'Mudar cotas', no: 'Voltar' })) return;
    p.nome = r.v.n; p.apelido = r.v.a; p.tel = r.v.t; p.cotas = nc; A.save();
  };
  function hasPast(c, p) { return Object.keys(c.pag).some(function (k) { return k.indexOf(p.id + '|') === 0; }); }
  ACT['mb-c'] = function (b) {
    var p = find(b.getAttribute('data-id')); if (!p) return; p.cotas = Math.max(0, Math.min(1000, p.cotas + (+b.getAttribute('data-d') || 0))); A.save();
  };
  /* Importar cotistas: arquivo (CSV, Excel .xlsx) ou lista colada, com prévia antes de gravar.
     A leitura fica em core.js (CX.imp); aqui só a tela e a gravação. */
  var ACEITA = '.csv,.txt,.tsv,.xlsx,.xls,text/csv,text/plain,text/tab-separated-values,application/vnd.openxmlformats-officedocument.spreadsheetml.sheet,application/vnd.ms-excel';
  var EXEMPLO = '10 – Ana Souza\n5 – Carlos Lima\n2 – Maria Rocha';
  function erroArquivo(e) {
    var m = e && e.message;
    return m === 'xls-antigo' ? 'Esse arquivo é do Excel antigo (.xls). No Excel, use Salvar como → Pasta de Trabalho (.xlsx) ou CSV e tente de novo.'
      : m === 'sem-zip' ? 'Este aparelho não consegue abrir .xlsx. Salve a planilha como CSV e tente de novo.'
        : m === 'formato' ? 'Esse tipo de arquivo eu não leio. Use CSV ou Excel (.xlsx).'
          : m === 'grande' ? 'A planilha é grande demais para importar.'
            : 'Não consegui ler esse arquivo. Tente salvar como CSV ou cole a lista.';
  }
  ACT['mb-bulk'] = function () {
    var c = cx(), I = CX.imp, st = { passo: 'in', txt: '', def: '1', origem: '', res: null, proprio: false, atualizar: false, erro: '' };
    function plano() { return I.plano(c, st.res, { proprio: st.proprio, max: MAX_MEMBROS }); }
    function linhaPe(nome, sub, tag, cls) { return '<div class="pe"><div class="grow"><div class="nm">' + esc(nome) + '</div>' + (sub ? '<div class="sb">' + sub + '</div>' : '') + '</div>' + (tag ? '<span class="tag' + (cls ? ' ' + cls : '') + '">' + esc(tag) + '</span>' : '') + '</div>'; }
    function bloco(titulo, corpo, n) { return n ? '<h4 class="imp-h">' + esc(titulo) + ' <span class="mu">(' + n + ')</span></h4><div class="imp-lst">' + corpo + '</div>' : ''; }
    function telaIn() {
      return '<p class="msg">Cadastre todos de uma vez: escolha um arquivo (CSV ou Excel) ou cole a lista, uma pessoa por linha.</p>' +
        '<label class="btn g imp-file">' + ic('up2', 's') + 'Escolher arquivo (CSV ou Excel)<input type="file" class="sr" data-f="arq" accept="' + ACEITA + '"></label>' +
        '<p class="hint">Na planilha, use as colunas Nome, Cotas e WhatsApp (o cabeçalho é opcional), ou uma coluna só com “10 – Nome”. Lê a primeira aba.</p>' +
        '<label for="impTxt">Ou cole a lista</label><textarea id="impTxt" data-f="txt" rows="8" maxlength="60000" placeholder="' + esc(EXEMPLO) + '">' + esc(st.txt) + '</textarea>' +
        '<span class="hint">Entendo “10 – Nome”, “Nome – 10”, “Nome; cotas; WhatsApp” ou só o nome. Hífen ou travessão, tanto faz.</span>' +
        '<label for="impDef">Cotas de quem vier sem número</label><input id="impDef" data-f="def" type="number" inputmode="numeric" min="0" max="1000" value="' + esc(st.def) + '"><span class="hint">Use 0 para cadastrar só como membro.</span>' +
        '<div class="field-err" role="alert">' + esc(st.erro) + '</div>' +
        '<div class="acts"><button type="button" class="btn" data-p="prev">Ver prévia</button><button type="button" class="btn g" data-p="x">Cancelar</button></div>';
    }
    function telaPrev() {
      var pl = plano(), n = pl.novos.length, muda = pl.existentes.filter(function (e) { return e.muda; }), avisos = pl.erros.length + pl.repetidos.length + pl.excedentes.length + pl.existentes.length;
      var atual = st.atualizar ? muda.length : 0, tot = n + atual;
      var novos = pl.novos.map(function (x) { return linhaPe(x.nome, x.tel ? esc(x.tel) : '', x.semCota ? plural(x.cotas, 'cota', 'cotas') + ' (padrão)' : plural(x.cotas, 'cota', 'cotas'), x.semCota ? 'mu' : ''); }).join('');
      var exist = pl.existentes.map(function (e) { return linhaPe(e.item.nome, e.muda ? 'Hoje com ' + plural(e.p.cotas, 'cota', 'cotas') + ', na lista ' + e.item.cotas + (st.atualizar ? '. Vai ficar com ' + e.item.cotas + '.' : '. Fica como está.') : 'Já tem ' + plural(e.p.cotas, 'cota', 'cotas') + '. Fica como está.', 'já existe', 'wn'); }).join('');
      var rep = pl.repetidos.map(function (r) { return linhaPe(r.item.nome, 'Linha ' + r.item.n + ' repete a linha ' + r.primeiro + '. Só a primeira entra.', 'repetido', 'wn'); }).join('');
      var err = pl.erros.map(function (e) { return linhaPe('Linha ' + e.n + ': ' + e.txt, esc(e.motivo), 'não lida', 'lt'); }).join('');
      var exc = pl.excedentes.map(function (x) { return linhaPe(x.nome, 'A caixinha já chegou ao limite de ' + MAX_MEMBROS + ' membros.', 'fora', 'lt'); }).join('');
      return '<p class="msg">' + esc(st.origem) + '. Confira antes de gravar: nada muda até você tocar em Importar.</p>' +
        '<div class="stats"><div class="stat"><b>' + n + '</b><span>novos</span></div><div class="stat"><b>' + pl.cotasNovas + '</b><span>cotas novas</span></div><div class="stat' + (avisos ? ' w' : '') + '"><b>' + avisos + '</b><span>' + (avisos === 1 ? 'aviso' : 'avisos') + '</span></div></div>' +
        '<label for="impProp">Nomes</label><select id="impProp" data-f="prop"><option value="0"' + (st.proprio ? '' : ' selected') + '>Como vieram na lista</option><option value="1"' + (st.proprio ? ' selected' : '') + '>Só as iniciais maiúsculas (Ana Souza)</option></select>' +
        (muda.length ? '<label for="impAtu">Quem já está na caixinha com outra quantidade de cotas</label><select id="impAtu" data-f="atu"><option value="0"' + (st.atualizar ? '' : ' selected') + '>Deixar como está</option><option value="1"' + (st.atualizar ? ' selected' : '') + '>Atualizar as cotas (' + muda.length + ')</option></select>' +
          (st.atualizar ? '<span class="hint">A mudança vale para todos os meses, inclusive os já pagos.</span>' : '') : '') +
        bloco('Linhas que não deu para ler', err, pl.erros.length) + bloco('Já estão na caixinha', exist, pl.existentes.length) + bloco('Repetidos na lista', rep, pl.repetidos.length) + bloco('Acima do limite', exc, pl.excedentes.length) +
        bloco('Vão entrar', novos, n) + (!tot ? '<p class="note sm-top">Nenhum cotista novo para importar.</p>' : '') +
        '<div class="acts"><button type="button" class="btn" data-p="ok"' + (tot ? '' : ' disabled') + '>' + (n ? 'Importar ' + plural(n, 'cotista', 'cotistas') : 'Atualizar ' + plural(atual, 'cotista', 'cotistas')) + (n && atual ? ' e atualizar ' + atual : '') + '</button><button type="button" class="btn g" data-p="back">Voltar e corrigir</button><button type="button" class="btn t" data-p="x">Cancelar</button></div>';
    }
    function gravar(api) {
      var pl = plano(), add = [], antes = [];
      if (st.atualizar) pl.existentes.forEach(function (e) { if (e.muda) { antes.push({ p: e.p, c: e.p.cotas }); e.p.cotas = e.item.cotas; } });
      pl.novos.forEach(function (x) { var p = { id: u.uid(), nome: x.nome, apelido: x.apelido || '', cotas: x.cotas, tel: x.tel, desde: desdeAgora() }; c.pess.push(p); add.push(p.id); });
      api.close(); A.save();
      ui.toast((add.length ? plural(add.length, 'cotista importado', 'cotistas importados') : '') + (add.length && antes.length ? ' · ' : '') + (antes.length ? plural(antes.length, 'cotista atualizado', 'cotistas atualizados') : ''), {
        undo: function () {
          var ids = Object.create(null); add.forEach(function (id) { ids[id] = 1; });
          c.pess = c.pess.filter(function (p) { return !ids[p.id]; }); antes.forEach(function (a) { a.p.cotas = a.c; }); A.save(); ui.toast('Importação desfeita');
        }
      });
    }
    function prevDe(res, origem, api) {
      if (!res.itens.length && !res.erros.length) { st.erro = 'Não achei nenhum nome nessa lista.'; return api.draw(); }
      st.res = res; st.origem = origem; st.passo = 'prev'; st.erro = ''; st.atualizar = false; api.draw();
    }
    function defOk() { var d = u.sint(num(st.def), 0, 1000, 1); return st.def === '' || num(st.def) < 0 || num(st.def) > 1000 ? null : d; }
    ui.panel({
      title: 'Importar cotistas', wide: true,
      render: function () { return st.passo === 'in' ? telaIn() : telaPrev(); },
      onInput: function (t) { if (t.dataset.f === 'txt') st.txt = t.value; else if (t.dataset.f === 'def') st.def = t.value; },
      onChange: async function (t, api) {
        var f = t.dataset.f;
        if (f === 'prop') { st.proprio = t.value === '1'; return api.draw(); }
        if (f === 'atu') { st.atualizar = t.value === '1'; return api.draw(); }
        if (f !== 'arq') return;
        var file = t.files && t.files[0]; t.value = ''; if (!file) return;
        var d = defOk(); if (d == null) { st.erro = 'As cotas vão de 0 a 1000.'; return api.draw(); }
        if (file.size > 5e6) { st.erro = 'Arquivo grande demais (máximo 5 MB).'; return api.draw(); }
        try { prevDe(await I.arquivo(new Uint8Array(await file.arrayBuffer()), file.name, d), 'Arquivo ' + file.name, api); } catch (e) { st.erro = erroArquivo(e); api.draw(); }
      },
      onAct: function (k, b, api) {
        if (k === 'x') return api.close();
        if (k === 'back') { st.passo = 'in'; return api.draw(); }
        if (k === 'ok') return gravar(api);
        if (k === 'prev') {
          var d = defOk(); if (d == null) { st.erro = 'As cotas vão de 0 a 1000.'; return api.draw(); }
          if (!st.txt.trim()) { st.erro = 'Cole a lista ou escolha um arquivo.'; return api.draw(); }
          prevDe(I.texto(st.txt, d), 'Lista colada', api);
        }
      }
    });
  };
})();
