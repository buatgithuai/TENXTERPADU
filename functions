ONESIGNAL_APP_ID=a6368a91-6eb0-4025-9430-bf6dadb20a75
/* =====================================================================
   TENX APPAREL — Pengirim Push Notifikasi (OneSignal via Median.co)
   Deploy:  firebase deploy --only functions
   Butuh paket Firebase Blaze. Secret & parameter (ditanya saat deploy):
     ONESIGNAL_APP_ID   : App ID OneSignal (OneSignal → Settings → Keys & IDs)
     ONESIGNAL_REST_KEY : REST API Key (secret)  ->  firebase functions:secrets:set ONESIGNAL_REST_KEY
   ===================================================================== */
const { setGlobalOptions } = require('firebase-functions/v2');
const { onDocumentCreated, onDocumentWritten, onDocumentUpdated } = require('firebase-functions/v2/firestore');
const { onSchedule } = require('firebase-functions/v2/scheduler');
const { defineSecret, defineString } = require('firebase-functions/params');
const admin = require('firebase-admin');
admin.initializeApp();
const db = admin.firestore();

/* Samakan dengan lokasi database Firestore (Firebase Console → Firestore → lokasi). */
const REGION = 'asia-southeast2';
setGlobalOptions({ region: REGION, maxInstances: 5 });

const OS_KEY = defineSecret('ONESIGNAL_REST_KEY');
const OS_APP = defineString('ONESIGNAL_APP_ID');

/* ---------- ATURAN PENERIMA (silakan diubah) ---------- */
const ATURAN = {
  orderBaru:      { roles: ['owner', 'karyawan'] },   // project / pesanan baru
  statusBerubah:  { roles: ['owner'] },               // + desainer/produksi yg ditugaskan + reseller pemilik pesanan
  pembayaran:     { roles: ['owner'] },
  pendaftaran:    { roles: ['owner'] },
  ringkasanPagi:  { roles: ['owner'], jam: '0 8 * * *' } // tiap hari 08:00 WIB
};

const STATUS_LABEL = {
  menunggu_pembayaran: 'Menunggu Pembayaran', baru: 'Baru / Belum Dikerjakan',
  diproses_desainer: 'Diproses Desainer', desain_selesai: 'Desain Selesai',
  diproses_produksi: 'Diproses Produksi', selesai: 'Selesai'
};
const normName = n => String(n || '').toLowerCase().replace(/\(reseller\)/g, '').replace(/[^a-z0-9]+/g, ' ').trim();
const rp = n => 'Rp ' + Math.round(Number(n) || 0).toLocaleString('id-ID');
const pcsOf = p => (p.ukuran || []).reduce((a, u) => a + (Number(u.qty) || 0), 0);

/* ---------- kirim ke OneSignal ----------
   to: { roles:[], names:[], uids:[], rkeys:[] }  -> digabung dengan OR
   exclude: uid pengirim (tidak ikut menerima) */
async function send({ title, body, to = {}, exclude = '', data = {} }) {
  const groups = [];
  (to.roles || []).forEach(v => v && groups.push(['role', v]));
  (to.names || []).forEach(v => normName(v) && groups.push(['nama', normName(v)]));
  (to.uids || []).forEach(v => v && groups.push(['uid', v]));
  (to.rkeys || []).forEach(v => v && groups.push(['rkey', v]));
  const seen = new Set(), uniq = groups.filter(g => { const k = g.join('='); if (seen.has(k)) return false; seen.add(k); return true; });
  if (!uniq.length) return null;
  const filters = [];
  uniq.forEach(([key, value], i) => {
    if (i) filters.push({ operator: 'OR' });
    filters.push({ field: 'tag', key, relation: '=', value: String(value) });
    if (exclude) filters.push({ field: 'tag', key: 'uid', relation: '!=', value: exclude });
  });
  const res = await fetch('https://api.onesignal.com/notifications?c=push', {
    method: 'POST',
    headers: { 'Content-Type': 'application/json', Authorization: 'Key ' + OS_KEY.value() },
    body: JSON.stringify({
      app_id: OS_APP.value(), target_channel: 'push', filters,
      headings: { en: String(title).slice(0, 120) }, contents: { en: String(body).slice(0, 900) },
      data, android_group: 'tenx'
    })
  });
  const out = await res.json().catch(() => ({}));
  if (!res.ok || out.errors) console.warn('OneSignal', res.status, JSON.stringify(out));
  return out;
}
const opts = { secrets: [OS_KEY] };

/* ---------- 1. Project: baru, ganti status, penugasan ---------- */
exports.pushProject = onDocumentWritten({ ...opts, document: 'projects/{id}' }, async (ev) => {
  const before = ev.data.before.exists ? ev.data.before.data() : null;
  const after = ev.data.after.exists ? ev.data.after.data() : null;
  if (!after) return;
  const editedNow = !before || before.lastEditAt !== after.lastEditAt;
  const exclude = editedNow ? (after.lastEditBy || '') : '';
  const nama = after.namaKlien || after.id, d = { type: 'project', id: after.id };
  const jobs = [];

  if (!before) {
    const viaR = after.via === 'Reseller';
    jobs.push(send({
      title: viaR ? 'Pesanan reseller baru' + (after.invNo ? ' #' + after.invNo : '') : 'Order baru masuk',
      body: nama + ' · ' + pcsOf(after) + ' pcs' + (after.deadline ? ' · deadline ' + after.deadline : ''),
      to: ATURAN.orderBaru, exclude: viaR ? '' : exclude, data: d
    }));
  } else if (before.status !== after.status) {
    const lbl = STATUS_LABEL[after.status] || after.status;
    jobs.push(send({ title: 'Status: ' + lbl, body: nama + ' · ' + pcsOf(after) + ' pcs', to: ATURAN.statusBerubah, exclude, data: d }));
    const tim = [];
    if (after.status === 'diproses_desainer') tim.push(after.namaDesainer);
    if (after.status === 'desain_selesai' || after.status === 'diproses_produksi') tim.push(after.namaProduksi);
    if (tim.filter(Boolean).length) jobs.push(send({ title: 'Ada pekerjaan untukmu', body: nama + ' — ' + lbl, to: { names: tim }, exclude, data: d }));
    if (after.resellerKey) jobs.push(send({
      title: 'Update pesanan' + (after.invNo ? ' #' + after.invNo : ''),
      body: after.status === 'selesai' ? 'Pesanan Anda sudah selesai.' : 'Status pesanan: ' + lbl,
      to: { rkeys: [after.resellerKey] }, data: d
    }));
  }
  if (before) {
    if (after.namaDesainer && normName(after.namaDesainer) !== normName(before.namaDesainer))
      jobs.push(send({ title: 'Kamu ditugaskan desain', body: nama + (after.deadline ? ' · deadline ' + after.deadline : ''), to: { names: [after.namaDesainer] }, exclude, data: d }));
    if (after.namaProduksi && normName(after.namaProduksi) !== normName(before.namaProduksi))
      jobs.push(send({ title: 'Kamu ditugaskan produksi', body: nama + ' · ' + pcsOf(after) + ' pcs' + (after.deadline ? ' · deadline ' + after.deadline : ''), to: { names: [after.namaProduksi] }, exclude, data: d }));
  }
  await Promise.all(jobs);
});

/* ---------- 2. Pembayaran masuk ---------- */
exports.pushPayment = onDocumentUpdated({ ...opts, document: 'invoices/{no}' }, async (ev) => {
  const b = ev.data.before.data(), a = ev.data.after.data();
  const naik = (Number(a.totalDibayar) || 0) - (Number(b.totalDibayar) || 0);
  if (naik <= 0) return;
  const sisa = (Number(a.total) || 0) - (Number(a.totalDibayar) || 0);
  await send({
    title: 'Pembayaran masuk ' + rp(naik),
    body: 'Nota #' + (a.invNo || ev.params.no) + ' ' + (a.custName || '') + (sisa > 0 ? ' · sisa ' + rp(sisa) : ' · LUNAS'),
    to: ATURAN.pembayaran, data: { type: 'invoice', id: String(a.invNo || ev.params.no) }
  });
});

/* ---------- 3. Pendaftaran / minta kode akses ---------- */
exports.pushAuthRequest = onDocumentWritten({ ...opts, document: 'authRequests/{id}' }, async (ev) => {
  const a = ev.data.after.exists ? ev.data.after.data() : null;
  const b = ev.data.before.exists ? ev.data.before.data() : null;
  if (!a || a.status !== 'baru' || (b && b.status === 'baru' && b.createdAt === a.createdAt)) return;
  await send({
    title: a.resend ? 'Minta kirim ulang kode akses' : 'Pendaftaran reseller baru',
    body: (a.nama || '-') + ' · ' + (a.wa || ''), to: ATURAN.pendaftaran, data: { type: 'auth' }
  });
});

/* ---------- 4. Pesanan reseller diterima admin ---------- */
exports.pushResellerOrder = onDocumentUpdated({ ...opts, document: 'resellerOrders/{id}' }, async (ev) => {
  const b = ev.data.before.data(), a = ev.data.after.data();
  if (a.status === b.status || a.status !== 'diterima' || !a.resellerKey) return;
  await send({ title: 'Pesanan diterima', body: 'Nota #' + (a.invNo || '') + ' sudah diterima admin dan masuk antrean.', to: { rkeys: [a.resellerKey] } });
});

/* ---------- 5. Antrean manual (tes & pengumuman dari aplikasi) ---------- */
exports.sendQueuedPush = onDocumentCreated({ ...opts, document: 'pushQueue/{id}' }, async (ev) => {
  const q = ev.data.data();
  if (!q || q.status !== 'baru') return;
  try {
    const out = await send({ title: q.title || 'TENX', body: q.body || '', to: q.to || {}, exclude: q.excludeSender ? (q.by || '') : '' });
    await ev.data.ref.update({ status: 'terkirim', sentAt: Date.now(), result: out ? (out.id || JSON.stringify(out.errors || '')) : 'tanpa penerima' });
  } catch (e) {
    await ev.data.ref.update({ status: 'gagal', error: String(e.message || e) });
  }
});

/* ---------- 6. Ringkasan pengingat tiap pagi ---------- */
exports.pushRingkasanPagi = onSchedule({ ...opts, schedule: ATURAN.ringkasanPagi.jam, timeZone: 'Asia/Jakarta' }, async () => {
  const cfgDoc = await db.collection('bizSettings').doc('config').get();
  const c = cfgDoc.exists ? cfgDoc.data() : {};
  const hariDl = Number(c.remDeadlineHari ?? 3);
  const now = new Date(new Date().toLocaleString('en-US', { timeZone: 'Asia/Jakarta' }));
  const today = new Date(now.getFullYear(), now.getMonth(), now.getDate());

  const [ps, inv] = await Promise.all([db.collection('projects').get(), db.collection('invoices').get()]);
  let telat = 0, dekat = 0; const contoh = [];
  ps.forEach(d => {
    const p = d.data(); if (!p.deadline || p.status === 'selesai') return;
    const dt = new Date(String(p.deadline).slice(0, 10) + 'T00:00:00'); if (isNaN(dt)) return;
    const dl = Math.round((dt - today) / 864e5);
    if (dl < 0) telat++; else if (dl <= hariDl) dekat++; else return;
    if (contoh.length < 3) contoh.push((p.namaKlien || p.id) + (dl < 0 ? ' (telat ' + -dl + ' hr)' : dl === 0 ? ' (hari ini)' : ' (H-' + dl + ')'));
  });
  let nPiutang = 0, totPiutang = 0;
  inv.forEach(d => { const i = d.data(); const s = (Number(i.total) || 0) - (Number(i.totalDibayar) || 0); if (s > 0) { nPiutang++; totPiutang += s; } });
  if (!telat && !dekat && !nPiutang) return;
  const baris = [];
  if (telat || dekat) baris.push(telat + ' telat, ' + dekat + ' deadline ≤ H-' + hariDl + (contoh.length ? ': ' + contoh.join(', ') : ''));
  if (nPiutang) baris.push(nPiutang + ' nota belum lunas · ' + rp(totPiutang));
  await send({ title: 'Pengingat pagi TENX', body: baris.join('\n'), to: ATURAN.ringkasanPagi, data: { type: 'digest' } });
});
{
  "name": "tenx-push",
  "private": true,
  "main": "index.js",
  "engines": { "node": "20" },
  "dependencies": {
    "firebase-admin": "^12.6.0",
    "firebase-functions": "^6.1.0"
  }
}
