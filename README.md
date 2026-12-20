# 歴史の復習（古代〜中世）

拓真の歴史（教科書 p.22〜51、p.62〜87）を復習するための学習アプリです。
美咲の「中学歴史」アプリの動く図・ゲームを流用し、拓真の教科書の順番と太字、ワーク（p.30〜45）の問題の形に合わせて、「地理の復習」と同じ形に作り直しました。

## 入っているもの

| ファイル | 内容 |
|---|---|
| `index.html` | アプリ本体（これ1つで動きます） |
| `icon.png` | ホーム画面用のアイコン |
| `.nojekyll` | GitHub Pages 用 |

## 公開のしかた（GitHub Pages）

1. GitHub で新しいリポジトリを作る
2. このフォルダの中身をすべてアップロードする
3. Settings → Pages → Branch を `main` / `(root)` にして保存する

教科書やワークの写真・問題文は入っていません（問題はすべて作り直したものです）。

## ステージ（20こ。1日1ステージで20日）

| 章 | ステージ | 教科書 | ワーク |
|---|---|---|---|
| A 文明のおこり | 人類の出現と古代文明／中国・ギリシャ・ローマと宗教 | p.22〜31 | — |
| B 日本の成り立ち | 縄文時代と弥生時代／古墳と大和政権 | p.32〜37 | — |
| C 律令国家へ | 聖徳太子と飛鳥文化／大化の改新と律令国家 | p.38〜43 | — |
| D 貴族の世の中 | 奈良の都と天平文化／平安京・摂関政治・国風文化 | p.44〜51 | — |
| E 武家政治の始まり | 武士の登場／院政と平氏／鎌倉幕府と執権政治／暮らし・文化・新しい仏教 | p.62〜71 | p.30〜33 |
| F ユーラシアの動きと武家政治の変化 | モンゴル帝国／元寇／南北朝と室町幕府／日明貿易・朝鮮と倭寇／琉球とアイヌ | p.72〜81 | p.36〜39 |
| G 民衆の成長と下剋上 | 産業と自治／応仁の乱と戦国大名／室町文化 | p.82〜87 | p.40〜41 |

A〜C（教科書 p.43 まで）は、ワークを解かず、教科書の内容の把握だけにしてあります（「ワークで力だめし」は出ません）。そのかわり、「なぜ？」（動かす → つなぐ → 紙に1文）と週末のプリント（語句＋「なぜ」の文を書く）は、ほかのステージと同じように入っています。D（p.44〜51）はワークの写真がなかったので、ページ番号が入っていません。

## 1ステージの進め方（地理と同じ）

1. 場面カードと名前（最初に、できごとやしくみをカードで読む → それぞれの名前を見る → 名前をかくして、カードから名前をえらぶ）
2. 見る・さわる（動く図、地図、3D）
3. ゲーム（なかま分け、並べかえ、地図タップ、漢字えらび など）
4. 問題4問（残りは「もっと問題をやる」）
5. なぜ？（動かす → 原因から結果までをつなぐ → いい例・悪い例 → 別の場面 → 紙に1文）
6. ワークで力だめし（紙。週末にまとめてもよい。まちがえた数を記録。ステージクリアの条件には入れていません）

「なぜ？」の問いは、中世ではワークの「〜の語句を使って書きなさい」の問題と同じ内容にしてあります。
週末のプリント（語句＋「なぜ」の文）、写真採点、記録、保護者モード、計画ページは「地理の復習」と同じです。

## スプレッドシートへの記録

記録先：Googleドライブ「拓真 学習記録」フォルダの **拓真 歴史 学習記録**

| シート | 中身 |
|---|---|
| 学習記録 | アプリから1行ずつ入る（日時・アプリ・ステージ・区分・項目・結果・受信日時・送信ID） |
| 日報 | 日ごとの記録の数、やったステージ、クリアしたステージ、問題の1回目の正解、なぜ？（紙に1文）、プリントの○×と×の語、ワーク |
| ステージ別 | ステージごとの記録の数、最後に取り組んだ日時、問題の1回目の正解、クリア、ワーク（最新） |
| 復習リスト | ×・△・ワークのまちがいを、回数の多い順に |

### 設定のしかた（1回だけ）

記録は、社会のアプリと同じスプレッドシート「拓真 社会記録」にたまります。送り先のURLと合言葉は、社会アプリと同じものを index.html に入れてあります。

1. 拓真 社会記録を開き、拡張機能 → Apps Script
2. 中身を全部消して、下のコード（`社会記録_AppsScript_v3.gs` と同じ）を貼り付けて保存
3. デプロイ → **デプロイを管理** → いまのデプロイの鉛筆マーク → バージョン「新バージョン」→ デプロイ（「新しいデプロイ」にするとURLが変わり、社会アプリも歴史アプリも届かなくなります）
4. 関数の選択で `setupDailyReport` を選んで ▶ を一度押す（ためしのメールが1通届く。毎晩21時の「拓真 社会 定期報告」に歴史の欄が入る）

- 歴史の記録は「歴史の記録」シートの下に足していきます（上書きしません）。同じ記録が2回届いても、送信IDで見分けて1回だけ入ります
- 「歴史 日報」「歴史 ステージ別」「歴史 復習リスト」は式で自動集計されます
- 社会アプリの記録（単元まとめ・問題ごと・解答の記録・受信ログ）のあつかいは今までどおりです
- 通信できないときの記録は端末にためて、次につながったときに送ります。保護者モードの間は送りません
- 「写真で見る」は Wikipedia から写真を読みこみます。通信できないときは出ません

```js
// 拓真 社会記録 — 社会学習サポートの記録の受け口
// スプレッドシート「拓真 社会記録」の 拡張機能 → Apps Script に貼り付けて使う
// v2：毎晩21時ごろ、その日の取り組みをメールで報告（setupDailyReport を一度だけ実行）
// v3：歴史の復習アプリの記録も受け取る（「歴史の記録」シートに1行ずつ足す。メールにも歴史の欄を入れる）
//     「歴史 日報」「歴史 ステージ別」「歴史 復習リスト」は式で自動集計されるので、さわらなくてよい

const KEY = 'OkTNqCQ7kItkQjwV';            // アプリと同じ合言葉
const SHEETS = ['単元まとめ', '問題ごと', '解答の記録'];
const LOG_SHEET = '受信ログ';
const REKISHI_APP = '歴史の復習';
const REKISHI_SHEET = '歴史の記録';
const REKISHI_TOTAL = 20;   // 歴史アプリのステージ数

function doPost(e) {
  const lock = LockService.getScriptLock();
  lock.waitLock(20000);
  try {
    const d = JSON.parse(e.postData.contents);
    if (d.key === KEY && d.app === REKISHI_APP) return out_(saveRekishi_(d));
    if (d.key !== KEY || d.app !== 'shakai') return out_({ ok: false, error: 'key' });
    const ss = SpreadsheetApp.getActive();
    const props = PropertiesService.getScriptProperties();
    const best = Number(props.getProperty('bestScore') || 0);
    const score = Number(d.score || 0);
    // 記録が少ない端末（リセットした端末・お試しの端末）からは上書きしない
    const apply = score >= best;
    if (apply) {
      SHEETS.forEach(name => {
        const rows = (d.sheets || {})[name];
        if (!rows || !rows.length) return;
        const sh = ss.getSheetByName(name) || ss.insertSheet(name);
        sh.clearContents();
        const w = Math.max.apply(null, rows.map(r => r.length));
        const vals = rows.map(r => { const a = r.slice(); while (a.length < w) a.push(''); return a.map(v => v === null || v === undefined ? '' : v); });
        sh.getRange(1, 1, vals.length, w).setValues(vals);
        sh.setFrozenRows(1);
      });
      props.setProperty('bestScore', String(score));
    }
    let log = ss.getSheetByName(LOG_SHEET);
    if (!log) { log = ss.insertSheet(LOG_SHEET); log.appendRow(['受け取った日時', '端末', '正解した回数', '反映']); log.setFrozenRows(1); }
    log.appendRow([new Date(), d.device || '', score, apply ? '反映した' : '反映しない（記録が少ない端末）']);
    return out_({ ok: true, applied: apply });
  } catch (err) {
    return out_({ ok: false, error: String(err) });
  } finally {
    lock.releaseLock();
  }
}

// 歴史の復習：届いた行を「歴史の記録」の下に足す（上書きしない）。同じ送信IDは1回だけ
function saveRekishi_(d) {
  const ss = SpreadsheetApp.getActive();
  let sh = ss.getSheetByName(REKISHI_SHEET);
  if (!sh) { sh = ss.insertSheet(REKISHI_SHEET); sh.appendRow(['日時', 'アプリ', 'ステージ', '区分', '項目', '結果', '受信日時', '送信ID']); sh.setFrozenRows(1); }
  const last = sh.getLastRow();
  const seen = new Set();
  if (last > 1) {
    const start = Math.max(2, last - 2999);
    sh.getRange(start, 8, last - start + 1, 1).getValues().forEach(function (r) { if (r[0]) seen.add(String(r[0])); });
  }
  const now = new Date();
  const add = [];
  (d.rows || []).forEach(function (r) {
    const id = String(r[6] || ('x' + now.getTime() + Math.random().toString(36).slice(2, 7)));
    if (seen.has(id)) return;
    seen.add(id);
    add.push([toDate_(r[0]) || r[0], r[1], r[2], r[3], r[4], r[5], now, id]);
  });
  if (add.length) sh.getRange(sh.getLastRow() + 1, 1, add.length, 8).setValues(add);
  return { ok: true, added: add.length };
}

// ブラウザでURLを開いたときの動作確認用
function doGet() {
  return out_({ ok: true, message: '社会学習サポート・歴史の復習の記録受け口は動いています' });
}

// 記録をリセットしたいときだけ手動で実行（比べる基準の正解数を0に戻す）
function resetBest() {
  PropertiesService.getScriptProperties().deleteProperty('bestScore');
}

function out_(obj) {
  return ContentService.createTextOutput(JSON.stringify(obj)).setMimeType(ContentService.MimeType.JSON);
}


/* =========================================================
 * 毎晩の定期報告（メール）
 * 使い方：関数の選択で setupDailyReport を選んで ▶ を一度だけ押し、許可する。
 *        その場でためしに1通届き、以後は毎晩21時ごろに届く。
 * ========================================================= */
const REPORT_TO = '';      // 空ならこのスプレッドシートの持ち主に送る。ちひろさんにも送るときは 'a@example.com,b@example.com' のように書く
const REPORT_HOUR = 21;
const TZ = 'Asia/Tokyo';
const FAST_SEC = 4;

function setupDailyReport() {
  ScriptApp.getProjectTriggers().forEach(function (t) { if (t.getHandlerFunction() === 'dailyReport') ScriptApp.deleteTrigger(t); });
  ScriptApp.newTrigger('dailyReport').timeBased().everyDays(1).atHour(REPORT_HOUR).inTimezone(TZ).create();
  dailyReport();
}

function toDate_(v) {
  if (v instanceof Date) return v;
  const m = String(v).match(/(\d{4})\/(\d{1,2})\/(\d{1,2})\s+(\d{1,2}):(\d{2}):?(\d{2})?/);
  return m ? new Date(+m[1], +m[2] - 1, +m[3], +m[4], +m[5], +(m[6] || 0)) : null;
}

function dailyReport() {
  const ss = SpreadsheetApp.getActive();
  const now = new Date(), today = Utilities.formatDate(now, TZ, 'yyyy-MM-dd'), md = Utilities.formatDate(now, TZ, 'M/d');
  const sh = ss.getSheetByName('解答の記録');
  const all = sh && sh.getLastRow() > 1 ? sh.getRange(2, 1, sh.getLastRow() - 1, sh.getLastColumn()).getValues() : [];
  const rows = all.filter(function (r) { const d = toDate_(r[0]); return d && Utilities.formatDate(d, TZ, 'yyyy-MM-dd') === today; });
  const to = REPORT_TO || Session.getEffectiveUser().getEmail();
  const url = ss.getUrl();
  const h = rekishiReport_(ss, today);
  if (!rows.length) {
    const sub = '拓真 社会 定期報告 ' + md + (h.n ? '（歴史 ' + h.short + '）' : '（記録なし）');
    MailApp.sendEmail(to, sub, '今日は社会アプリの記録がまだありません。\n\n' + h.lines.join('\n') + '\n\nスプレッドシート：' + url);
    log_(ss, [now, 0, '', '', '', '', h.n ? '' : '記録なし', h.n]);
    return;
  }
  // 列：日時0 分野1 単元2 番号3 問題4 選んだ答え5 正誤6 自信7 秒数8 ヒント9 やり方10 つまずき11
  const ok = rows.filter(function (r) { return r[6] === '正解'; });
  const kan = rows.filter(function (r) { return r[7] === '勘'; });
  const fast = rows.filter(function (r) { return r[8] !== '' && Number(r[8]) < FAST_SEC; });
  const sure = rows.filter(function (r) { return r[7] === 'わかる'; });
  const sureOk = sure.filter(function (r) { return r[6] === '正解'; });
  const secs = rows.map(function (r) { return Number(r[8]); }).filter(function (v) { return v > 0; });
  const avg = secs.length ? Math.round(secs.reduce(function (a, b) { return a + b; }, 0) / secs.length * 10) / 10 : '';
  const wrote = rows.filter(function (r) { return String(r[10]).indexOf('苦手:書く') === 0 || String(r[10]).indexOf('苦手:自分で丸つけ') === 0; });
  const wroteOk = wrote.filter(function (r) { return r[6] === '正解'; });
  const pct = function (a, b) { return b ? Math.round(a / b * 100) + '%' : '―'; };

  // 問題ごとの最後の結果（今日の分）
  const last = {};
  rows.forEach(function (r) { last[r[3]] = r; });
  const notFixed = Object.keys(last).map(function (k) { return last[k]; }).filter(function (r) { return r[6] !== '正解'; });

  // 今日「できた」になった問題（問題ごとシート）
  const qs = ss.getSheetByName('問題ごと');
  const qv = qs && qs.getLastRow() > 1 ? qs.getRange(2, 1, qs.getLastRow() - 1, qs.getLastColumn()).getValues() : [];
  const lastCol = qv.length ? qv[0].length - 1 : 0;
  const grad = qv.filter(function (r) { return String(r[4]).indexOf('できた') === 0 && fmtMd_(r[lastCol]) === md && last[r[0]]; });
  const weakLeft = qv.filter(function (r) { return r[4] && r[4] !== 'まだ' && String(r[4]).indexOf('できた') !== 0; }).length;

  // 単元ごと
  const units = {};
  rows.forEach(function (r) { const k = r[1] + '｜' + r[2]; units[k] = units[k] || [0, 0]; units[k][0]++; if (r[6] === '正解') units[k][1]++; });
  const reasons = {};
  rows.forEach(function (r) { if (r[11]) reasons[r[11]] = (reasons[r[11]] || 0) + 1; });

  const subject = '拓真 社会 定期報告 ' + md + '（' + rows.length + '問・正解率 ' + pct(ok.length, rows.length) + '・勘/速すぎ ' + (kan.length + fast.length) + '回）';
  const L = [];
  L.push('■ 今日の取り組み');
  L.push('答えた数：' + rows.length + '問　正解：' + ok.length + '問（' + pct(ok.length, rows.length) + '）' + (avg !== '' ? '　1問あたり平均 ' + avg + '秒' : ''));
  L.push('');
  L.push('■ あてずっぽうの目安');
  L.push('「勘」と答えた：' + kan.length + '回　' + FAST_SEC + '秒未満で答えた：' + fast.length + '回');
  L.push('「わかる」と答えたときの正解率：' + pct(sureOk.length, sure.length) + '（' + sure.length + '問中 ' + sureOk.length + '問）');
  if (sure.length && sureOk.length / sure.length < 0.7) L.push('→ 「わかる」なのにまちがいが多めです。自信のつけ方を一緒に見直すとよさそうです。');
  L.push('');
  L.push('■ 苦手を直す');
  L.push('書いて答えた：' + wrote.length + '回（正解 ' + wroteOk.length + '回）');
  L.push('今日「できた」になった問題：' + grad.length + '問' + (grad.length ? '' : ''));
  grad.slice(0, 10).forEach(function (r) { L.push('　✓ ' + r[3]); });
  L.push('まだ「できた」になっていない問題：' + weakLeft + '問');
  L.push('');
  L.push('■ 今日まちがえたまま終わった問題（' + notFixed.length + '問）');
  if (!notFixed.length) L.push('　なし。まちがえた問題は、その日のうちに全部正解できました。');
  notFixed.slice(0, 15).forEach(function (r) { L.push('　× ' + r[4] + '（選んだ答え：' + (r[5] || '書いて答えた') + (r[7] ? '・自信：' + r[7] : '') + '）'); });
  L.push('');
  L.push('■ 単元ごと（今日）');
  Object.keys(units).forEach(function (k) { L.push('　' + k + '：' + units[k][1] + ' / ' + units[k][0]); });
  if (Object.keys(reasons).length) {
    L.push('');
    L.push('■ 本人が選んだ「迷った理由」');
    Object.keys(reasons).forEach(function (k) { L.push('　' + k + '：' + reasons[k] + '回'); });
  }
  L.push('');
  h.lines.forEach(function (x) { L.push(x); });
  L.push('');
  L.push('スプレッドシート：' + url);
  MailApp.sendEmail(to, subject + (h.n ? '／歴史 ' + h.short : ''), L.join('\n'));
  log_(ss, [now, rows.length, ok.length, kan.length, fast.length, grad.length, notFixed.length, h.n]);
}

// 歴史の復習：その日の分をメール用にまとめる
function rekishiReport_(ss, today) {
  const sh = ss.getSheetByName(REKISHI_SHEET);
  const all = sh && sh.getLastRow() > 1 ? sh.getRange(2, 1, sh.getLastRow() - 1, 6).getValues() : [];
  // 列：日時0 アプリ1 ステージ2 区分3 項目4 結果5
  const rows = all.filter(function (r) { const d = toDate_(r[0]); return d && Utilities.formatDate(d, TZ, 'yyyy-MM-dd') === today; });
  const st = function (s) { return String(s).replace(/^歴史:?/, ''); };
  const uniq = function (a) { return a.filter(function (x, i) { return a.indexOf(x) === i; }); };
  const of = function (kind) { return rows.filter(function (r) { return r[3] === kind; }); };
  const good = function (rs) { return rs.filter(function (r) { return String(r[5]).charAt(0) === '○'; }).length; };
  const cleared = {};
  all.forEach(function (r) { if (r[3] === 'ステージ' && r[5] === '完了') cleared[r[2]] = 1; });
  const total = Object.keys(cleared).length;
  const L = ['■ 歴史の復習'];
  if (!rows.length) {
    L.push('今日の記録はありません（ここまでにクリアしたステージ：' + total + ' / ' + REKISHI_TOTAL + '）');
    return { n: 0, short: '', lines: L };
  }
  const stages = uniq(rows.map(function (r) { return st(r[2]); }).filter(function (s) { return s; }));
  const clearedToday = uniq(of('ステージ').filter(function (r) { return r[5] === '完了'; }).map(function (r) { return st(r[2]); }));
  const q = of('問題'), qOk = good(q), qNg = q.filter(function (r) { return r[5] === '×'; });
  const paper = of('なぜ（紙に1文）');
  const pr = rows.filter(function (r) { return String(r[3]).indexOf('プリント') === 0; });
  const prNg = pr.filter(function (r) { return r[5] === '×'; });
  const work = of('ワーク');
  L.push('やったステージ：' + (stages.join('、') || 'なし'));
  L.push('クリアしたステージ：' + (clearedToday.join('、') || 'なし') + '（ここまで ' + total + ' / ' + REKISHI_TOTAL + '）');
  L.push('問題（1回目で正解）：' + qOk + ' / ' + q.length + '問');
  qNg.slice(0, 15).forEach(function (r) { L.push('　× ' + r[4] + '（' + st(r[2]) + '）'); });
  [['つなぐ', 'なぜ（つなぐ）'], ['いい例・悪い例', 'なぜ（いい例・悪い例）'], ['別の場面に当てはめる', 'なぜ（当てはめる）'], ['紙に1文', 'なぜ（紙に1文）']].forEach(function (w) {
    const rs = of(w[1]); if (rs.length) L.push('なぜ？ ' + w[0] + '：' + good(rs) + ' / ' + rs.length);
  });
  paper.filter(function (r) { return String(r[5]).charAt(0) !== '○'; }).forEach(function (r) { L.push('　△ 紙に1文で、使う言葉が足りなかった：' + r[4] + '（' + r[5] + '）'); });
  if (pr.length) L.push('プリント：' + good(pr) + ' / ' + pr.length + (prNg.length ? '　×の語：' + prNg.map(function (r) { return r[4]; }).join('、') : ''));
  work.forEach(function (r) { L.push('ワーク ' + st(r[2]) + '：' + r[5]); });
  return { n: rows.length, short: '問題 ' + qOk + '/' + q.length + '・紙に1文 ' + good(paper) + '/' + paper.length, lines: L };
}

function fmtMd_(v) {
  if (v instanceof Date) return Utilities.formatDate(v, TZ, 'M/d');
  return String(v);
}

function log_(ss, row) {
  let sh = ss.getSheetByName('日報');
  if (!sh) { sh = ss.insertSheet('日報'); sh.appendRow(['送った日時', '答えた数', '正解', '勘', '速すぎ', 'できたになった', 'まちがえたまま', '歴史の記録の数']); sh.setFrozenRows(1); }
  if (!sh.getRange(1, 8).getValue()) sh.getRange(1, 8).setValue('歴史の記録の数');
  sh.appendRow(row);
}```

## 使っているもの

- d3-array / d3-geo（ISC License）、topojson-client（ISC License）、Natural Earth（パブリックドメイン）
