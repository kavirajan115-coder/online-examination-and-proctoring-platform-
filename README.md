 online-examination-and-proctoring-platform


online-examination-proctoring
online-examination-proctoring/.gitignore
node_modules/
.env
.env.*
!.env.example
dist/
.DS_Store
coverage/
*.log
online-examination-proctoring/backend/.env.example
PORT=5000
DATABASE_URL=postgresql://postgres:YOUR_PASSWORD@localhost:5432/online_exam
JWT_SECRET=replace-this-with-a-long-random-secret-at-least-32-characters
CLIENT_ORIGIN=http://localhost:5173
ADMIN_NAME=Project Admin
ADMIN_EMAIL=admin@example.com
ADMIN_PASSWORD=ChangeThisAdminPassword123!
online-examination-proctoring/backend/package.json
{
  "name": "online-exam-backend",
  "version": "1.0.0",
  "private": true,
  "main": "src/server.js",
  "scripts": {
    "dev": "nodemon src/server.js",
    "start": "node src/server.js",
    "create-admin": "node scripts/createAdmin.js"
  },
  "dependencies": {
    "bcryptjs": "^2.4.3",
    "cors": "^2.8.5",
    "dotenv": "^16.4.5",
    "express": "^4.21.2",
    "express-rate-limit": "^7.5.0",
    "helmet": "^8.0.0",
    "jsonwebtoken": "^9.0.2",
    "pg": "^8.13.1"
  },
  "devDependencies": { "nodemon": "^3.1.7" }
}
online-examination-proctoring/backend/scripts/createAdmin.js
require('dotenv').config();
const bcrypt = require('bcryptjs');
const db = require('../src/config/db');

(async () => {
  try {
    const { ADMIN_NAME, ADMIN_EMAIL, ADMIN_PASSWORD } = process.env;
    if (!ADMIN_NAME || !ADMIN_EMAIL || !ADMIN_PASSWORD || ADMIN_PASSWORD.length < 12) {
      throw new Error('Set ADMIN_NAME, ADMIN_EMAIL and an ADMIN_PASSWORD of at least 12 characters in .env');
    }
    const hash = await bcrypt.hash(ADMIN_PASSWORD, 12);
    await db.query(
      `INSERT INTO users(name,email,password_hash,role) VALUES($1,$2,$3,'admin')
       ON CONFLICT(email) DO NOTHING`,
      [ADMIN_NAME, ADMIN_EMAIL.toLowerCase(), hash]
    );
    console.log('Admin seed completed. If the email existed already, its password was not changed.');
  } catch (e) { console.error(e.message); process.exitCode = 1; }
  finally { await db.end(); }
})();
online-examination-proctoring/backend/src/config/db.js
const { Pool } = require('pg');

const pool = new Pool(
  process.env.DATABASE_URL
    ? { connectionString: process.env.DATABASE_URL }
    : {
        host: process.env.DB_HOST,
        port: process.env.DB_PORT || 5432,
        user: process.env.DB_USER,
        password: process.env.DB_PASSWORD,
        database: process.env.DB_NAME
      }
);

pool.on('error', (error) => {
  console.error('Unexpected PostgreSQL pool error:', error.message);
});

module.exports = pool;
online-examination-proctoring/backend/src/middleware/auth.js
const jwt = require('jsonwebtoken');

function authenticate(req, res, next) {
  const header = req.headers.authorization || '';
  const token = header.startsWith('Bearer ') ? header.slice(7) : null;
  if (!token) return res.status(401).json({ message: 'Please sign in.' });

  try {
    req.user = jwt.verify(token, process.env.JWT_SECRET);
    next();
  } catch {
    return res.status(401).json({ message: 'Session expired. Please sign in again.' });
  }
}

function requireRole(role) {
  return (req, res, next) => {
    if (req.user?.role !== role) return res.status(403).json({ message: 'You do not have permission.' });
    next();
  };
}

module.exports = { authenticate, requireRole };
online-examination-proctoring/backend/src/routes/analytics.js
const router = require('express').Router();
const db = require('../config/db');
const { authenticate, requireRole } = require('../middleware/auth');
router.get('/', authenticate, requireRole('admin'), async (req,res,next) => {
  try {
    const [users, exams, attempts, recent] = await Promise.all([
      db.query("SELECT COUNT(*)::int AS count FROM users WHERE role='student'"),
      db.query("SELECT COUNT(*)::int AS count FROM exams"),
      db.query("SELECT COUNT(*)::int AS count, COALESCE(AVG(score::numeric/NULLIF(total_marks,0)*100),0)::numeric(5,1) AS average FROM attempts WHERE status IN ('submitted','expired')"),
      db.query(`SELECT e.title,COUNT(a.id)::int AS attempts,
        COALESCE(ROUND(AVG(a.score::numeric/NULLIF(a.total_marks,0)*100),1),0) AS average
        FROM exams e LEFT JOIN attempts a ON a.exam_id=e.id AND a.status IN ('submitted','expired')
        GROUP BY e.id ORDER BY e.created_at DESC LIMIT 6`)
    ]);
    res.json({students:users.rows[0].count,exams:exams.rows[0].count,attempts:attempts.rows[0].count,average:Number(attempts.rows[0].average),recent:recent.rows});
  } catch(e) { next(e); }
});
module.exports = router;
online-examination-proctoring/backend/src/routes/attempts.js
const router = require('express').Router();
const db = require('../config/db');
const { authenticate, requireRole } = require('../middleware/auth');
router.use(authenticate, requireRole('student'));

router.post('/:examId/start', async (req, res, next) => {
  const client = await db.connect();
  try {
    await client.query('BEGIN');
    const exam = await client.query('SELECT * FROM exams WHERE id=$1 AND is_published=true', [req.params.examId]);
    if (!exam.rowCount) { await client.query('ROLLBACK'); return res.status(404).json({message:'Exam not found.'}); }
    const questions = await client.query('SELECT id FROM questions WHERE exam_id=$1', [req.params.examId]);
    if (!questions.rowCount) { await client.query('ROLLBACK'); return res.status(400).json({message:'This exam has no questions yet.'}); }
    const active = await client.query(
      `SELECT id,deadline_at FROM attempts WHERE student_id=$1 AND exam_id=$2 AND status='in_progress'`,
      [req.user.id, req.params.examId]);
    if (active.rowCount) {
      await client.query('COMMIT');
      return res.json({ attempt_id: active.rows[0].id, deadline_at: active.rows[0].deadline_at });
    }
    const inserted = await client.query(
      `INSERT INTO attempts(student_id,exam_id,deadline_at)
       VALUES($1,$2,NOW()+($3 || ' minutes')::interval) RETURNING id,deadline_at`,
      [req.user.id, req.params.examId, exam.rows[0].duration_minutes]);
    await client.query('COMMIT');
    res.status(201).json({ attempt_id: inserted.rows[0].id, deadline_at: inserted.rows[0].deadline_at });
  } catch(e) { await client.query('ROLLBACK'); next(e); }
  finally { client.release(); }
});

router.post('/:attemptId/events', async (req, res, next) => {
  try {
    const { event_type, details = '' } = req.body;
    const owned = await db.query(`SELECT id FROM attempts WHERE id=$1 AND student_id=$2 AND status='in_progress'`, [req.params.attemptId, req.user.id]);
    if (!owned.rowCount) return res.status(404).json({message:'Active attempt not found.'});
    const allowed = ['camera_unavailable','camera_stopped','tab_hidden','fullscreen_exited'];
    if (!allowed.includes(event_type)) return res.status(400).json({message:'Unsupported event.'});
    await db.query('INSERT INTO proctoring_events(attempt_id,event_type,details) VALUES($1,$2,$3)',
      [req.params.attemptId,event_type,String(details).slice(0,300)]);
    res.status(201).json({message:'Event recorded.'});
  } catch(e) { next(e); }
});

router.post('/:attemptId/submit', async (req, res, next) => {
  const client = await db.connect();
  try {
    await client.query('BEGIN');
    const attemptResult = await client.query(
      `SELECT a.*,e.id AS exam_id FROM attempts a JOIN exams e ON e.id=a.exam_id
       WHERE a.id=$1 AND a.student_id=$2 FOR UPDATE`, [req.params.attemptId, req.user.id]);
    if (!attemptResult.rowCount) { await client.query('ROLLBACK'); return res.status(404).json({message:'Attempt not found.'}); }
    const attempt = attemptResult.rows[0];
    if (attempt.status !== 'in_progress') { await client.query('ROLLBACK'); return res.status(409).json({message:'This attempt has already been submitted.'}); }
    const answers = req.body.answers && typeof req.body.answers === 'object' ? req.body.answers : {};
    const questions = await client.query('SELECT id,correct_answer,marks FROM questions WHERE exam_id=$1', [attempt.exam_id]);
    let score = 0, total = 0;
    for (const q of questions.rows) {
      total += q.marks;
      const selected = ['A','B','C','D'].includes(answers[q.id]) ? answers[q.id] : null;
      const correct = selected === q.correct_answer;
      const awarded = correct ? q.marks : 0;
      score += awarded;
      await client.query(
        `INSERT INTO answers(attempt_id,question_id,selected_answer,is_correct,marks_awarded)
         VALUES($1,$2,$3,$4,$5) ON CONFLICT(attempt_id,question_id)
         DO UPDATE SET selected_answer=EXCLUDED.selected_answer,is_correct=EXCLUDED.is_correct,marks_awarded=EXCLUDED.marks_awarded`,
        [attempt.id,q.id,selected,correct,awarded]);
    }
    const expired = new Date() > new Date(attempt.deadline_at);
    await client.query(
      `UPDATE attempts SET score=$1,total_marks=$2,submitted_at=NOW(),status=$3 WHERE id=$4`,
      [score,total,expired ? 'expired' : 'submitted',attempt.id]);
    await client.query('COMMIT');
    res.json({message:'Exam submitted and evaluated.',score,total_marks:total,percentage: total ? Math.round(score/total*100) : 0});
  } catch(e) { await client.query('ROLLBACK'); next(e); }
  finally { client.release(); }
});

module.exports = router;
online-examination-proctoring/backend/src/routes/auth.js
const router = require('express').Router();
const bcrypt = require('bcryptjs');
const jwt = require('jsonwebtoken');
const db = require('../config/db');

router.post('/register', async (req, res, next) => {
  try {
    const { name, email, password } = req.body;
    if (!name?.trim() || !email?.trim() || !/^\S+@\S+\.\S+$/.test(email) || !password || password.length < 8) {
      return res.status(400).json({ message: 'Enter a name, valid email and password (at least 8 characters).' });
    }
    const hash = await bcrypt.hash(password, 12);
    const result = await db.query(
      `INSERT INTO users(name,email,password_hash,role)
       VALUES($1,$2,$3,'student') RETURNING id,name,email,role`,
      [name.trim(), email.trim().toLowerCase(), hash]
    );
    res.status(201).json({ user: result.rows[0] });
  } catch (error) {
    if (error.code === '23505') return res.status(409).json({ message: 'That email is already registered.' });
    next(error);
  }
});

router.post('/login', async (req, res, next) => {
  try {
    const { email, password } = req.body;
    const result = await db.query('SELECT * FROM users WHERE email=$1', [(email || '').toLowerCase()]);
    const user = result.rows[0];
    if (!user || !(await bcrypt.compare(password || '', user.password_hash))) {
      return res.status(401).json({ message: 'Invalid email or password.' });
    }
    const token = jwt.sign({ id: user.id, role: user.role, name: user.name }, process.env.JWT_SECRET, { expiresIn: '8h' });
    res.json({ token, user: { id: user.id, name: user.name, email: user.email, role: user.role } });
  } catch (error) { next(error); }
});

module.exports = router;
online-examination-proctoring/backend/src/routes/exams.js
const router = require('express').Router();
const db = require('../config/db');
const { authenticate, requireRole } = require('../middleware/auth');

router.use(authenticate);

router.get('/', async (req, res, next) => {
  try {
    const result = await db.query(`
      SELECT e.id,e.title,e.description,e.duration_minutes,e.is_published,e.created_at,
      COUNT(q.id)::int AS question_count, COALESCE(SUM(q.marks),0)::int AS total_marks
      FROM exams e LEFT JOIN questions q ON q.exam_id=e.id
      ${req.user.role === 'student' ? 'WHERE e.is_published=true' : ''}
      GROUP BY e.id ORDER BY e.created_at DESC`);
    res.json(result.rows);
  } catch (e) { next(e); }
});

router.post('/', requireRole('admin'), async (req, res, next) => {
  try {
    const { title, description = '', duration_minutes } = req.body;
    const duration = Number(duration_minutes);
    if (!title?.trim() || !Number.isInteger(duration) || duration < 1 || duration > 300)
      return res.status(400).json({ message: 'Provide a title and duration from 1 to 300 minutes.' });
    const result = await db.query(
      'INSERT INTO exams(title,description,duration_minutes,created_by) VALUES($1,$2,$3,$4) RETURNING *',
      [title.trim(), description, duration, req.user.id]);
    res.status(201).json(result.rows[0]);
  } catch (e) { next(e); }
});

router.post('/:id/questions', requireRole('admin'), async (req, res, next) => {
  try {
    const { question_text, option_a, option_b, option_c, option_d, correct_answer, marks = 1 } = req.body;
    if (![question_text,option_a,option_b,option_c,option_d].every(v => typeof v === 'string' && v.trim()) ||
        !['A','B','C','D'].includes(correct_answer) || !Number.isInteger(Number(marks)) || Number(marks) < 1)
      return res.status(400).json({ message: 'Complete all question fields and choose a valid correct answer.' });
    const result = await db.query(
      `INSERT INTO questions(exam_id,question_text,option_a,option_b,option_c,option_d,correct_answer,marks)
       VALUES($1,$2,$3,$4,$5,$6,$7,$8) RETURNING id,exam_id,question_text,option_a,option_b,option_c,option_d,marks`,
      [req.params.id,question_text.trim(),option_a.trim(),option_b.trim(),option_c.trim(),option_d.trim(),correct_answer,Number(marks)]);
    res.status(201).json(result.rows[0]);
  } catch (e) { next(e); }
});

router.get('/:id/questions', async (req, res, next) => {
  try {
    const result = await db.query(
      `SELECT id,exam_id,question_text,option_a,option_b,option_c,option_d,marks
       FROM questions WHERE exam_id=$1 ORDER BY id`, [req.params.id]);
    res.json(result.rows);
  } catch (e) { next(e); }
});

module.exports = router;
online-examination-proctoring/backend/src/routes/results.js
const router = require('express').Router();
const db = require('../config/db');
const { authenticate, requireRole } = require('../middleware/auth');
router.get('/me', authenticate, requireRole('student'), async (req,res,next) => {
  try {
    const result = await db.query(
      `SELECT a.id,a.score,a.total_marks,a.status,a.started_at,a.submitted_at,e.title
       FROM attempts a JOIN exams e ON e.id=a.exam_id
       WHERE a.student_id=$1 AND a.status IN ('submitted','expired')
       ORDER BY a.submitted_at DESC`, [req.user.id]);
    res.json(result.rows);
  } catch(e) { next(e); }
});
module.exports = router;
online-examination-proctoring/backend/src/server.js
require('dotenv').config();
const express = require('express');
const cors = require('cors');
const helmet = require('helmet');
const rateLimit = require('express-rate-limit');
const db = require('./config/db');

const app = express();
app.use(helmet());
app.use(cors({ origin: process.env.CLIENT_ORIGIN || 'http://localhost:5173' }));
app.use(express.json({ limit: '100kb' }));
app.use('/api/auth', rateLimit({ windowMs: 15*60*1000, limit: 100 }), require('./routes/auth'));
app.use('/api/exams', require('./routes/exams'));
app.use('/api/attempts', require('./routes/attempts'));
app.use('/api/results', require('./routes/results'));
app.use('/api/analytics', require('./routes/analytics'));

app.get('/api/health', async (req,res) => {
  try { await db.query('SELECT 1'); res.json({status:'ok',database:'connected'}); }
  catch { res.status(503).json({status:'error',database:'unavailable'}); }
});
app.use((err,req,res,next) => {
  console.error(err);
  res.status(500).json({message:'Something went wrong. Please try again.'});
});
const port = process.env.PORT || 5000;
app.listen(port, () => console.log(`API listening on http://localhost:${port}`));
online-examination-proctoring/database/schema.sql
CREATE TABLE IF NOT EXISTS users (
  id BIGSERIAL PRIMARY KEY,
  name VARCHAR(100) NOT NULL,
  email VARCHAR(255) NOT NULL UNIQUE,
  password_hash TEXT NOT NULL,
  role VARCHAR(20) NOT NULL DEFAULT 'student' CHECK (role IN ('admin','student')),
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE IF NOT EXISTS exams (
  id BIGSERIAL PRIMARY KEY,
  title VARCHAR(180) NOT NULL,
  description TEXT DEFAULT '',
  duration_minutes INTEGER NOT NULL CHECK (duration_minutes BETWEEN 1 AND 300),
  is_published BOOLEAN NOT NULL DEFAULT TRUE,
  created_by BIGINT REFERENCES users(id),
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE IF NOT EXISTS questions (
  id BIGSERIAL PRIMARY KEY,
  exam_id BIGINT NOT NULL REFERENCES exams(id) ON DELETE CASCADE,
  question_text TEXT NOT NULL,
  option_a TEXT NOT NULL,
  option_b TEXT NOT NULL,
  option_c TEXT NOT NULL,
  option_d TEXT NOT NULL,
  correct_answer CHAR(1) NOT NULL CHECK (correct_answer IN ('A','B','C','D')),
  marks INTEGER NOT NULL DEFAULT 1 CHECK (marks > 0),
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE IF NOT EXISTS attempts (
  id BIGSERIAL PRIMARY KEY,
  student_id BIGINT NOT NULL REFERENCES users(id),
  exam_id BIGINT NOT NULL REFERENCES exams(id),
  started_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  deadline_at TIMESTAMPTZ NOT NULL,
  submitted_at TIMESTAMPTZ,
  status VARCHAR(20) NOT NULL DEFAULT 'in_progress' CHECK (status IN ('in_progress','submitted','expired')),
  score INTEGER,
  total_marks INTEGER,
  UNIQUE(student_id, exam_id, started_at)
);

CREATE TABLE IF NOT EXISTS answers (
  id BIGSERIAL PRIMARY KEY,
  attempt_id BIGINT NOT NULL REFERENCES attempts(id) ON DELETE CASCADE,
  question_id BIGINT NOT NULL REFERENCES questions(id) ON DELETE CASCADE,
  selected_answer CHAR(1) CHECK (selected_answer IN ('A','B','C','D')),
  is_correct BOOLEAN NOT NULL DEFAULT FALSE,
  marks_awarded INTEGER NOT NULL DEFAULT 0,
  UNIQUE(attempt_id, question_id)
);

CREATE TABLE IF NOT EXISTS proctoring_events (
  id BIGSERIAL PRIMARY KEY,
  attempt_id BIGINT NOT NULL REFERENCES attempts(id) ON DELETE CASCADE,
  event_type VARCHAR(60) NOT NULL,
  details TEXT DEFAULT '',
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE INDEX IF NOT EXISTS idx_attempts_student ON attempts(student_id);
CREATE INDEX IF NOT EXISTS idx_attempts_exam ON attempts(exam_id);
CREATE INDEX IF NOT EXISTS idx_questions_exam ON questions(exam_id);
online-examination-proctoring/frontend/.env.example
VITE_API_URL=http://localhost:5000/api
online-examination-proctoring/frontend/index.html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <meta name="theme-color" content="#f5f7fb" />
    <meta name="description" content="Online Examination and Proctoring Platform" />
    <title>Examly — Online Examination</title>
  </head>
  <body><div id="root"></div><script type="module" src="/src/main.jsx"></script></body>
</html>
online-examination-proctoring/frontend/package.json
{
  "name": "online-exam-frontend",
  "version": "1.0.0",
  "private": true,
  "type": "module",
  "scripts": { "dev": "vite --host 0.0.0.0", "build": "vite build", "preview": "vite preview" },
  "dependencies": {
    "axios": "^1.7.9",
    "lucide-react": "^0.468.0",
    "react": "^18.3.1",
    "react-dom": "^18.3.1",
    "react-router-dom": "^6.28.1"
  },
  "devDependencies": { "@vitejs/plugin-react": "^4.3.4", "vite": "^6.0.5" }
}
online-examination-proctoring/frontend/src/App.jsx
import { useEffect, useState } from 'react';
import { Routes, Route, Navigate, Link, useNavigate } from 'react-router-dom';
import { BookOpen, LayoutDashboard, LogOut, ShieldCheck, BarChart3, ClipboardList } from 'lucide-react';
import api from './api';
import ExamPage from './pages/ExamPage';

function AuthPage({ onLogin }) {
  const [mode,setMode]=useState('login');
  const [form,setForm]=useState({name:'',email:'',password:''});
  const [error,setError]=useState('');
  const [busy,setBusy]=useState(false);
  const nav=useNavigate();
  const change=e=>setForm({...form,[e.target.name]:e.target.value});
  async function submit(e){
    e.preventDefault(); setError(''); setBusy(true);
    try {
      if(mode==='register') await api.post('/auth/register',form);
      const {data}=await api.post('/auth/login',{email:form.email,password:form.password});
      localStorage.setItem('exam_token',data.token); onLogin(data.user); nav('/');
    } catch(err){setError(err.response?.data?.message || 'Unable to connect to the server.');}
    finally{setBusy(false);}
  }
  return <div className="auth-shell"><div className="auth-art"><div className="brand light"><span className="brand-icon"><ShieldCheck/></span> Examly</div><div><span className="eyebrow light-text">SMARTER ASSESSMENTS</span><h1>Exams that fit<br/>the future.</h1><p>A focused, secure space to learn, assess and grow.</p></div><div className="art-footer">Online Examination & Proctoring Platform</div></div><div className="auth-panel"><div className="auth-card"><div className="brand"><span className="brand-icon"><ShieldCheck/></span> Examly</div><span className="eyebrow">{mode==='login'?'WELCOME BACK':'GET STARTED'}</span><h2>{mode==='login'?'Sign in to your account':'Create your account'}</h2><p className="muted">Enter your details to continue to your workspace.</p><form onSubmit={submit} className="form-stack">{mode==='register'&&<label>Full name<input name="name" value={form.name} onChange={change} required placeholder="Your name"/></label>}<label>Email address<input type="email" name="email" value={form.email} onChange={change} required placeholder="you@example.com"/></label><label>Password<input type="password" name="password" value={form.password} onChange={change} required minLength="8" placeholder="At least 8 characters"/></label>{error&&<div className="alert error">{error}</div>}<button className="btn primary full" disabled={busy}>{busy?'Please wait…':mode==='login'?'Sign in':'Create account'}</button></form><p className="switch-auth">{mode==='login'?"Don't have an account?":"Already registered?"} <button className="text-btn" onClick={()=>{setMode(mode==='login'?'register':'login');setError('')}}>{mode==='login'?'Create account':'Sign in'}</button></p><p className="tiny muted">By continuing, you agree to follow your institution's examination and privacy policies.</p></div></div></div>
}

function Layout({user,onLogout,children}){
 const nav=user.role==='admin'?[['/','Overview',LayoutDashboard],['/manage','Manage exams',ClipboardList]]:[['/','My dashboard',LayoutDashboard],['/results','My results',BarChart3]];
 return <div className="app-shell"><aside className="sidebar"><Link to="/" className="brand"><span className="brand-icon"><ShieldCheck/></span> Examly</Link><div className="side-label">WORKSPACE</div>{nav.map(([to,label,Icon])=><Link key={to} to={to} className="nav-link"><Icon size={18}/>{label}</Link>)}<div className="sidebar-bottom"><div className="user-mini"><div className="avatar">{user.name?.[0]?.toUpperCase()}</div><div><b>{user.name}</b><small>{user.role}</small></div></div><button className="nav-link logout" onClick={onLogout}><LogOut size={18}/>Sign out</button></div></aside><main className="main-area"><header className="topbar"><div><span className="muted">Workspace / </span><b>{user.role==='admin'?'Administrator':'Student'}</b></div><div className="top-user"><span className="status-dot"/> Workspace active <div className="avatar small">{user.name?.[0]?.toUpperCase()}</div></div></header><div className="page-content">{children}</div></main></div>
}

function Dashboard({user}){
 const [exams,setExams]=useState([]),[analytics,setAnalytics]=useState(null),[error,setError]=useState('');
 const [results,setResults]=useState([]);
 const [loading,setLoading]=useState(true);
 const load=async()=>{try{if(user.role==='admin'){const [e,a]=await Promise.all([api.get('/exams'),api.get('/analytics')]);setExams(e.data);setAnalytics(a.data);}else{const [e,r]=await Promise.all([api.get('/exams'),api.get('/results/me')]);setExams(e.data);setResults(r.data);}}catch(e){setError(e.response?.data?.message||'Could not load dashboard.');}finally{setLoading(false)}};
 useEffect(()=>{load()},[]);
 return <><div className="page-heading"><div><span className="eyebrow">OVERVIEW</span><h1>{user.role==='admin'?'Dashboard':'Your learning space'}</h1><p className="muted">Welcome back, {user.name}. Here's what's happening today.</p></div>{user.role==='admin'&&<Link className="btn primary" to="/manage">+ Create exam</Link>}</div>{error&&<div className="alert error">{error}</div>}{loading?<div className="panel">Loading your workspace…</div>:user.role==='admin'?<><div className="stat-grid"><Stat icon={<BookOpen/>} label="Total exams" value={analytics?.exams??0} tone="blue"/><Stat icon={<ClipboardList/>} label="Student accounts" value={analytics?.students??0} tone="violet"/><Stat icon={<BarChart3/>} label="Completed attempts" value={analytics?.attempts??0} tone="green"/><Stat icon={<ShieldCheck/>} label="Average score" value={`${analytics?.average??0}%`} tone="orange"/></div><div className="section-title"><div><h2>Recent examinations</h2><p className="muted">Overview of exams in your platform</p></div><Link to="/manage" className="text-btn">Manage exams →</Link></div><div className="panel table-wrap"><table><thead><tr><th>Exam</th><th>Questions</th><th>Duration</th><th>Status</th></tr></thead><tbody>{exams.map(x=><tr key={x.id}><td><b>{x.title}</b><small>{x.description}</small></td><td>{x.question_count}</td><td>{x.duration_minutes} min</td><td><span className="pill success">Published</span></td></tr>)}{!exams.length&&<tr><td colSpan="4" className="empty">No exams yet. Create your first exam.</td></tr>}</tbody></table></div></>:<><div className="welcome-card"><div><span className="eyebrow light-text">READY WHEN YOU ARE</span><h2>Make every attempt count.</h2><p>Review the instructions before starting an examination. Your progress is saved when you submit.</p></div><div className="welcome-icon"><BookOpen size={48}/></div></div><div className="section-title"><div><h2>Available examinations</h2><p className="muted">Choose an exam when you're ready to begin.</p></div></div><div className="exam-grid">{exams.map(x=><div className="exam-card" key={x.id}><div className="exam-card-icon"><BookOpen/></div><span className="pill success">Available</span><h3>{x.title}</h3><p className="muted">{x.description||'Test your knowledge with this assessment.'}</p><div className="exam-meta"><span>◷ {x.duration_minutes} minutes</span><span>▤ {x.question_count} questions</span></div><Link className="btn primary full" to={`/exam/${x.id}`}>View exam & start</Link></div>)}{!exams.length&&<div className="panel empty">No published exams are available right now.</div>}</div><div className="section-title"><div><h2>Recent results</h2><p className="muted">Your completed assessments</p></div><Link to="/results" className="text-btn">View all →</Link></div><ResultsTable rows={results.slice(0,4)}/></>}</>;
}
function Stat({icon,label,value,tone}){return <div className="stat-card"><div className={`stat-icon ${tone}`}>{icon}</div><div><span className="muted">{label}</span><strong>{value}</strong></div></div>}
function ResultsTable({rows}){return <div className="panel table-wrap"><table><thead><tr><th>Examination</th><th>Score</th><th>Percentage</th><th>Submitted</th></tr></thead><tbody>{rows.map(r=><tr key={r.id}><td><b>{r.title}</b></td><td>{r.score}/{r.total_marks}</td><td><span className="pill success">{r.total_marks?Math.round(r.score/r.total_marks*100):0}%</span></td><td>{r.submitted_at?new Date(r.submitted_at).toLocaleDateString():'—'}</td></tr>)}{!rows.length&&<tr><td colSpan="4" className="empty">No completed exams yet.</td></tr>}</tbody></table></div>}
function Manage({}) {
 const [exams,setExams]=useState([]),[form,setForm]=useState({title:'',description:'',duration_minutes:30}),[q,setQ]=useState({question_text:'',option_a:'',option_b:'',option_c:'',option_d:'',correct_answer:'A',marks:1}),[selected,setSelected]=useState(''),[msg,setMsg]=useState(''),[err,setErr]=useState('');
 const load=()=>api.get('/exams').then(r=>setExams(r.data)).catch(e=>setErr(e.response?.data?.message||'Unable to load exams.'));
 useEffect(()=>{load()},[]);
 async function create(e){e.preventDefault();setErr('');setMsg('');try{const r=await api.post('/exams',form);setSelected(String(r.data.id));setMsg('Exam created. Add questions below.');setForm({title:'',description:'',duration_minutes:30});load();}catch(e){setErr(e.response?.data?.message||'Could not create exam.');}}
 async function addQuestion(e){e.preventDefault();setErr('');try{await api.post(`/exams/${selected}/questions`,q);setMsg('Question added successfully.');setQ({question_text:'',option_a:'',option_b:'',option_c:'',option_d:'',correct_answer:'A',marks:1});load();}catch(e){setErr(e.response?.data?.message||'Could not add question.');}}
 return <><div className="page-heading"><div><span className="eyebrow">EXAM MANAGEMENT</span><h1>Manage examinations</h1><p className="muted">Create assessments and build your question bank.</p></div></div>{msg&&<div className="alert success-alert">{msg}</div>}{err&&<div className="alert error">{err}</div>}<div className="manage-grid"><section className="panel"><div className="panel-heading"><div><h2>Create an exam</h2><p className="muted">Set up a new assessment</p></div><span className="step-number">01</span></div><form className="form-stack" onSubmit={create}><label>Exam title<input required value={form.title} onChange={e=>setForm({...form,title:e.target.value})} placeholder="e.g. JavaScript Fundamentals"/></label><label>Description<textarea rows="3" value={form.description} onChange={e=>setForm({...form,description:e.target.value})} placeholder="Brief exam description"/></label><label>Duration (minutes)<input type="number" min="1" max="300" required value={form.duration_minutes} onChange={e=>setForm({...form,duration_minutes:e.target.value})}/></label><button className="btn primary">Create examination</button></form></section><section className="panel"><div className="panel-heading"><div><h2>Add a question</h2><p className="muted">Add a multiple-choice question</p></div><span className="step-number">02</span></div><form className="form-stack" onSubmit={addQuestion}><label>Select examination<select required value={selected} onChange={e=>setSelected(e.target.value)}><option value="">Choose an exam</option>{exams.map(x=><option key={x.id} value={x.id}>{x.title}</option>)}</select></label><label>Question<textarea rows="2" required value={q.question_text} onChange={e=>setQ({...q,question_text:e.target.value})} placeholder="Enter your question"/></label><div className="two-col">{['a','b','c','d'].map(k=><label key={k}>Option {k.toUpperCase()}<input required value={q[`option_${k}`]} onChange={e=>setQ({...q,[`option_${k}`]:e.target.value})} placeholder={`Option ${k.toUpperCase()}`}/></label>)}</div><div className="two-col"><label>Correct answer<select value={q.correct_answer} onChange={e=>setQ({...q,correct_answer:e.target.value})}>{['A','B','C','D'].map(x=><option key={x}>{x}</option>)}</select></label><label>Marks<input type="number" min="1" value={q.marks} onChange={e=>setQ({...q,marks:e.target.value})}/></label></div><button className="btn primary" disabled={!selected}>Add question</button></form></section></div><div className="section-title"><div><h2>Your examinations</h2><p className="muted">All assessments created in this workspace</p></div></div><div className="panel table-wrap"><table><thead><tr><th>Title</th><th>Questions</th><th>Marks</th><th>Duration</th></tr></thead><tbody>{exams.map(x=><tr key={x.id}><td><b>{x.title}</b><small>{x.description}</small></td><td>{x.question_count}</td><td>{x.total_marks}</td><td>{x.duration_minutes} min</td></tr>)}{!exams.length&&<tr><td colSpan="4" className="empty">Create your first examination above.</td></tr>}</tbody></table></div></>;
}
function ResultsPage(){const [rows,setRows]=useState([]);const [err,setErr]=useState('');useEffect(()=>{api.get('/results/me').then(r=>setRows(r.data)).catch(e=>setErr(e.response?.data?.message||'Unable to load results.'))},[]);return <><div className="page-heading"><div><span className="eyebrow">PERFORMANCE</span><h1>My results</h1><p className="muted">Track your completed examination attempts.</p></div></div>{err&&<div className="alert error">{err}</div>}<ResultsTable rows={rows}/></>}
export default function App(){
 const [user,setUser]=useState(()=>{try{return JSON.parse(localStorage.getItem('exam_user'))}catch{return null}});
 useEffect(()=>{if(user)localStorage.setItem('exam_user',JSON.stringify(user));else localStorage.removeItem('exam_user')},[user]);
 function logout(){localStorage.removeItem('exam_token');setUser(null)}
 if(!user)return <AuthPage onLogin={setUser}/>;
 return <Layout user={user} onLogout={logout}><Routes><Route path="/" element={<Dashboard user={user}/>}/><Route path="/manage" element={user.role==='admin'?<Manage/>:<Navigate to="/"/>}/><Route path="/results" element={user.role==='student'?<ResultsPage/>:<Navigate to="/"/>}/><Route path="/exam/:id" element={user.role==='student'?<ExamPage/>:<Navigate to="/"/>}/><Route path="*" element={<Navigate to="/"/>}/></Routes></Layout>;
}
online-examination-proctoring/frontend/src/api.js
import axios from 'axios';

const api = axios.create({ baseURL: import.meta.env.VITE_API_URL || 'http://localhost:5000/api' });
api.interceptors.request.use((config) => {
  const token = localStorage.getItem('exam_token');
  if (token) config.headers.Authorization = `Bearer ${token}`;
  return config;
});
export default api;
online-examination-proctoring/frontend/src/main.jsx
import React from 'react';
import ReactDOM from 'react-dom/client';
import { BrowserRouter } from 'react-router-dom';
import App from './App';
import './styles.css';

ReactDOM.createRoot(document.getElementById('root')).render(
  <React.StrictMode><BrowserRouter><App /></BrowserRouter></React.StrictMode>
);
online-examination-proctoring/frontend/src/pages/ExamPage.jsx
import { useEffect, useRef, useState } from 'react';
import { useNavigate, useParams } from 'react-router-dom';
import { Camera, Clock3, ShieldCheck, AlertTriangle } from 'lucide-react';
import api from '../api';

export default function ExamPage(){
 const {id}=useParams(),nav=useNavigate(),videoRef=useRef(null),streamRef=useRef(null),answersRef=useRef({});
 const [exam,setExam]=useState(null),[questions,setQuestions]=useState([]),[attempt,setAttempt]=useState(null),[answers,setAnswers]=useState({});
 const [seconds,setSeconds]=useState(null),[camera,setCamera]=useState('pending'),[error,setError]=useState(''),[submitting,setSubmitting]=useState(false),[result,setResult]=useState(null);
 const logEvent=async(type,details='')=>{if(attempt)try{await api.post(`/attempts/${attempt.attempt_id}/events`,{event_type:type,details})}catch{}};
 useEffect(()=>{answersRef.current=answers},[answers]);
 useEffect(()=>{
   let active=true;
   async function init(){try{
     const [ex,q]=await Promise.all([api.get('/exams'),api.get(`/exams/${id}/questions`)]);
     if(!active)return;
     const found=ex.data.find(x=>String(x.id)===String(id));if(!found)throw new Error('Exam not found.');
     if(!q.data.length)throw new Error('This exam does not have questions yet.');
     setExam(found);setQuestions(q.data);
     const a=await api.post(`/attempts/${id}/start`);
     if(!active)return;setAttempt(a.data);
     const update=()=>setSeconds(Math.max(0,Math.floor((new Date(a.data.deadline_at).getTime()-Date.now())/1000)));
     update();const timer=setInterval(update,1000);
     try{const stream=await navigator.mediaDevices.getUserMedia({video:true,audio:false});if(!active){stream.getTracks().forEach(t=>t.stop());return;}streamRef.current=stream;if(videoRef.current)videoRef.current.srcObject=stream;setCamera('on');}
     catch{setCamera('off');await api.post(`/attempts/${a.data.attempt_id}/events`,{event_type:'camera_unavailable',details:'Camera permission was not granted or no camera was available.'}).catch(()=>{});}
     return ()=>clearInterval(timer);
   }catch(e){setError(e.response?.data?.message||e.message||'Unable to start exam.');}}
   let cleanup;init().then(fn=>{cleanup=fn});
   const onVisibility=()=>{if(document.hidden&&attempt)logEvent('tab_hidden','Exam tab became hidden.');};
   document.addEventListener('visibilitychange',onVisibility);
   return ()=>{active=false;document.removeEventListener('visibilitychange',onVisibility);cleanup?.();streamRef.current?.getTracks().forEach(t=>t.stop());};
 },[id]);
 useEffect(()=>{if(seconds===0&&attempt&&!result)submit()},[seconds,attempt]);
 async function submit(){if(submitting||result||!attempt)return;setSubmitting(true);setError('');try{const r=await api.post(`/attempts/${attempt.attempt_id}/submit`,{answers:answersRef.current});setResult(r.data);streamRef.current?.getTracks().forEach(t=>t.stop());}catch(e){setError(e.response?.data?.message||'Submission failed. Please retry.');}finally{setSubmitting(false)}}
 function choose(qid,value){setAnswers(prev=>({...prev,[qid]:value}));}
 if(error&&!exam)return <div className="panel"><div className="alert error">{error}</div><button className="btn secondary" onClick={()=>nav('/')}>Back to dashboard</button></div>;
 if(!exam||!attempt)return <div className="panel">Preparing your examination…</div>;
 if(result)return <div className="result-hero panel"><div className="result-check"><ShieldCheck size={36}/></div><span className="eyebrow">EXAM SUBMITTED</span><h1>Well done!</h1><p className="muted">Your answers have been evaluated automatically.</p><div className="score-big">{result.score}<span> / {result.total_marks}</span></div><div className="score-label">Your score · {result.percentage}%</div><button className="btn primary" onClick={()=>nav('/results')}>View all results</button></div>;
 return <div className="exam-layout"><div className="exam-main"><div className="exam-top"><div><span className="eyebrow">LIVE ASSESSMENT</span><h1>{exam.title}</h1><p className="muted">{questions.length} questions · {exam.duration_minutes} minutes</p></div><div className="timer"><Clock3/><div><small>TIME REMAINING</small><b>{seconds===null?'--:--':`${String(Math.floor(seconds/60)).padStart(2,'0')}:${String(seconds%60).padStart(2,'0')}`}</b></div></div></div><div className="alert info"><AlertTriangle size={17}/> Your answers are submitted when you press Submit exam. The server enforces the exam deadline.</div>{questions.map((q,i)=><section className="question-card panel" key={q.id}><div className="question-number">QUESTION {String(i+1).padStart(2,'0')} <span>{q.marks} {q.marks===1?'mark':'marks'}</span></div><h3>{q.question_text}</h3><div className="options">{['a','b','c','d'].map((letter)=>{const val=letter.toUpperCase();return <label className={`option ${answers[q.id]===val?'selected':''}`} key={letter}><input type="radio" name={`q-${q.id}`} checked={answers[q.id]===val} onChange={()=>choose(q.id,val)}/><span className="option-letter">{val}</span>{q[`option_${letter}`]}</label>})}</div></section>)}<div className="submit-row"><span className="muted">{Object.keys(answers).length} of {questions.length} answered</span><button className="btn primary" onClick={submit} disabled={submitting}>{submitting?'Submitting…':'Submit exam'}</button></div></div><aside className="exam-aside"><div className="panel camera-panel"><div className="camera-heading"><Camera size={18}/><b>Proctoring preview</b></div><div className="camera-view">{camera==='on'?<video ref={videoRef} autoPlay muted playsInline/>:<div className="camera-placeholder"><Camera size={28}/><span>{camera==='pending'?'Requesting camera…':'Camera unavailable'}</span></div>}</div><div className={`camera-status ${camera==='on'?'good':'warn'}`}><span className="status-dot"/>{camera==='on'?'Camera active':camera==='pending'?'Checking camera':'Camera not active'}</div><p className="tiny muted">This demo displays a local webcam preview and logs limited browser events. It does not record or transmit video.</p></div><div className="panel instruction-panel"><h3><ShieldCheck size={17}/> Exam guidelines</h3><ul><li>Stay on this examination page.</li><li>Keep your device camera available if required by your institution.</li><li>Read each question carefully.</li><li>Submit before the timer ends.</li></ul></div></aside></div>;
}
online-examination-proctoring/frontend/src/styles.css
@import url('https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Manrope:wght@400;500;600;700;800&display=swap');
:root{font-family:'DM Sans',sans-serif;color:#172033;background:#f5f7fb;font-synthesis:none;text-rendering:optimizeLegibility}*{box-sizing:border-box}body{margin:0;min-width:320px}button,input,textarea,select{font:inherit}button,a{-webkit-tap-highlight-color:transparent}a{text-decoration:none;color:inherit}.brand{display:flex;align-items:center;gap:10px;font:800 22px Manrope,sans-serif;color:#172033}.brand-icon{width:36px;height:36px;display:grid;place-items:center;background:#e9efff;color:#4969d9;border-radius:11px}.brand-icon svg{width:21px}.app-shell{min-height:100vh}.sidebar{position:fixed;inset:0 auto 0 0;width:246px;background:#fff;border-right:1px solid #e9edf4;padding:28px 18px;display:flex;flex-direction:column;z-index:3}.sidebar .brand{padding:0 10px 44px}.side-label,.eyebrow{font-size:10px;font-weight:700;letter-spacing:1.5px;color:#8a94a8}.side-label{padding:0 12px 12px}.nav-link{display:flex;align-items:center;gap:12px;padding:12px;border-radius:10px;color:#69758b;font-size:14px;font-weight:600;margin:2px 0}.nav-link:hover,.nav-link.active{background:#eff3ff;color:#4263d8}.sidebar-bottom{margin-top:auto}.user-mini{display:flex;align-items:center;gap:10px;padding:14px 8px;border-top:1px solid #edf0f5}.user-mini b,.user-mini small{display:block}.user-mini b{font-size:13px}.user-mini small{font-size:11px;color:#8a94a8;margin-top:3px;text-transform:capitalize}.avatar{width:34px;height:34px;border-radius:50%;background:#e8edff;color:#4966d3;display:grid;place-items:center;font-weight:700}.avatar.small{width:30px;height:30px}.logout{background:none;border:0;width:100%;cursor:pointer;text-align:left}.main-area{margin-left:246px;min-height:100vh}.topbar{height:70px;background:#fff;border-bottom:1px solid #e9edf4;display:flex;align-items:center;justify-content:space-between;padding:0 42px;font-size:13px}.top-user{display:flex;align-items:center;gap:9px;color:#778198;font-size:12px}.status-dot{width:7px;height:7px;background:#2bb982;border-radius:50%;display:inline-block}.page-content{max-width:1440px;padding:36px 42px 60px;margin:auto}.page-heading{display:flex;align-items:center;justify-content:space-between;gap:20px;margin-bottom:30px}.page-heading h1,.exam-top h1{font:800 30px Manrope,sans-serif;margin:7px 0}.page-heading p{margin:0;font-size:14px}.muted{color:#8993a7}.btn{border:0;border-radius:9px;padding:11px 17px;font-weight:700;font-size:13px;cursor:pointer;display:inline-flex;align-items:center;justify-content:center;gap:8px;transition:.2s}.btn:disabled{opacity:.55;cursor:not-allowed}.primary{background:#4968dc;color:#fff;box-shadow:0 5px 12px #4968dc26}.primary:hover{background:#3655c6;transform:translateY(-1px)}.secondary{background:#edf1fa;color:#33415d}.full{width:100%}.text-btn{border:0;background:none;color:#4968dc;font-weight:700;cursor:pointer;font-size:13px}.stat-grid{display:grid;grid-template-columns:repeat(4,1fr);gap:16px;margin-bottom:34px}.stat-card,.panel,.exam-card{background:#fff;border:1px solid #e9edf4;border-radius:14px;box-shadow:0 3px 12px #1b2b4a05}.stat-card{padding:19px;display:flex;align-items:center;gap:14px}.stat-icon{width:43px;height:43px;border-radius:12px;display:grid;place-items:center}.stat-icon.blue{background:#edf2ff;color:#5470db}.stat-icon.violet{background:#f2edff;color:#8660d4}.stat-icon.green{background:#e8f8f1;color:#25a875}.stat-icon.orange{background:#fff3e8;color:#d68b43}.stat-card span{font-size:11px;display:block}.stat-card strong{display:block;font:800 23px Manrope;margin-top:4px}.section-title{display:flex;align-items:center;justify-content:space-between;margin:28px 0 14px}.section-title h2,.panel h2{font:700 18px Manrope;margin:0 0 5px}.section-title p,.panel-heading p{font-size:12px;margin:0}.panel{padding:22px}.table-wrap{padding:4px 18px;overflow-x:auto}table{width:100%;border-collapse:collapse;text-align:left;font-size:13px;min-width:550px}th{font-size:10px;letter-spacing:.8px;color:#98a1b1;text-transform:uppercase;font-weight:700}td,th{padding:16px 12px;border-bottom:1px solid #eff1f5}tbody tr:last-child td{border-bottom:0}td small{display:block;color:#929bad;font-size:11px;margin-top:4px}.pill{display:inline-flex;border-radius:20px;padding:5px 9px;font-size:10px;font-weight:700}.pill.success{background:#e9f8f1;color:#21966a}.empty{text-align:center;color:#929bad;padding:28px}.welcome-card{background:linear-gradient(115deg,#3e59c6,#647de8);color:white;border-radius:16px;padding:30px 34px;display:flex;justify-content:space-between;align-items:center;margin-bottom:30px;overflow:hidden}.welcome-card h2{font:800 25px Manrope;margin:8px 0}.welcome-card p{color:#e2e8ff;font-size:13px;max-width:480px;margin:0}.welcome-icon{width:95px;height:95px;border:1px solid #ffffff40;border-radius:26px;display:grid;place-items:center;background:#ffffff14}.light-text{color:#d8e0ff}.exam-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:16px}.exam-card{padding:20px}.exam-card-icon{width:42px;height:42px;border-radius:12px;background:#edf2ff;color:#5470db;display:grid;place-items:center;margin-bottom:14px}.exam-card h3{font:700 16px Manrope;margin:13px 0 6px}.exam-card p{font-size:12px;min-height:34px}.exam-meta{display:flex;justify-content:space-between;border-top:1px solid #eff1f5;padding:13px 0;margin:15px 0;color:#788399;font-size:11px}.auth-shell{min-height:100vh;display:grid;grid-template-columns:1fr 1fr;background:#fff}.auth-art{background:linear-gradient(145deg,#253e9f,#5976e8);color:white;padding:48px 9%;display:flex;flex-direction:column;justify-content:space-between;min-height:100vh}.brand.light{color:white}.brand.light .brand-icon{background:#ffffff20;color:white}.auth-art h1{font:800 clamp(38px,5vw,64px) Manrope;line-height:1.1;margin:14px 0}.auth-art p{color:#dce4ff;font-size:16px;max-width:380px}.art-footer{color:#d3dcff;font-size:11px}.auth-panel{display:grid;place-items:center;padding:35px}.auth-card{width:min(100%,390px)}.auth-card>.brand{margin-bottom:54px}.auth-card h2{font:800 28px Manrope;margin:9px 0}.auth-card>.muted{font-size:13px;margin-bottom:28px}.form-stack{display:flex;flex-direction:column;gap:15px}.form-stack label{display:flex;flex-direction:column;gap:7px;color:#4f5a70;font-size:12px;font-weight:700}.form-stack input,.form-stack textarea,.form-stack select{width:100%;border:1px solid #e0e5ee;border-radius:8px;padding:11px 12px;outline:none;color:#27334a;background:#fff;font-size:13px}.form-stack input:focus,.form-stack textarea:focus,.form-stack select:focus{border-color:#6d85e8;box-shadow:0 0 0 3px #4968dc16}.switch-auth{text-align:center;font-size:12px;color:#788399;margin:22px 0}.tiny{font-size:10px;line-height:1.6}.alert{border-radius:9px;padding:11px 13px;font-size:12px;display:flex;align-items:center;gap:8px;margin:12px 0}.error{background:#fff0ef;color:#bf4b42}.success-alert{background:#eaf8f1;color:#25885f}.info{background:#f0f4ff;color:#5369b3}.manage-grid{display:grid;grid-template-columns:1fr 1.3fr;gap:18px}.panel-heading{display:flex;justify-content:space-between;align-items:flex-start;margin-bottom:20px}.step-number{font:800 18px Manrope;color:#d8deed}.two-col{display:grid;grid-template-columns:1fr 1fr;gap:12px}.exam-layout{display:grid;grid-template-columns:minmax(0,1fr) 280px;gap:20px;align-items:start}.exam-top{display:flex;justify-content:space-between;align-items:center;margin-bottom:20px}.exam-top h1{font-size:25px}.exam-top p{font-size:12px;margin:0}.timer{background:#fff;border:1px solid #e8edf5;border-radius:12px;padding:10px 14px;display:flex;gap:10px;align-items:center;color:#4968dc}.timer small,.timer b{display:block}.timer small{font-size:9px;color:#929bad;letter-spacing:.7px}.timer b{font:800 18px Manrope;color:#26334d}.question-card{margin:14px 0}.question-number{font-size:10px;letter-spacing:1px;color:#71809a;font-weight:700}.question-number span{float:right;color:#8993a7}.question-card h3{font:700 16px Manrope;line-height:1.5;margin:14px 0 18px}.options{display:grid;grid-template-columns:1fr 1fr;gap:10px}.option{border:1px solid #e5e9f1;border-radius:9px;padding:11px;display:flex;align-items:center;gap:10px;font-size:12px;cursor:pointer}.option.selected{border-color:#6b82e6;background:#f2f5ff}.option input{accent-color:#4968dc}.option-letter{width:25px;height:25px;border-radius:7px;background:#f0f2f7;display:grid;place-items:center;font-weight:700;color:#65718a}.submit-row{display:flex;justify-content:space-between;align-items:center;padding:18px 0}.submit-row .muted{font-size:12px}.exam-aside{position:sticky;top:18px}.camera-heading{display:flex;align-items:center;gap:8px;font-size:13px;margin-bottom:14px}.camera-view{background:#151c2c;border-radius:10px;aspect-ratio:4/3;overflow:hidden;display:grid;place-items:center}.camera-view video{width:100%;height:100%;object-fit:cover}.camera-placeholder{color:#9da9bf;display:grid;justify-items:center;gap:8px;font-size:11px}.camera-status{display:flex;align-items:center;gap:7px;font-size:11px;font-weight:700;margin:12px 0}.camera-status.warn .status-dot{background:#e4a348}.camera-status.good{color:#24996c}.camera-status.warn{color:#b67a2e}.instruction-panel{margin-top:14px}.instruction-panel h3{display:flex;align-items:center;gap:7px;font:700 13px Manrope}.instruction-panel ul{padding-left:17px;color:#788399;font-size:11px;line-height:2}.result-hero{max-width:560px;margin:40px auto;text-align:center;padding:45px}.result-check{width:65px;height:65px;border-radius:50%;display:grid;place-items:center;margin:0 auto 20px;background:#e8f8f1;color:#26a575}.result-hero h1{font:800 30px Manrope;margin:10px}.result-hero p{font-size:13px}.score-big{font:800 54px Manrope;color:#4968dc;margin-top:24px}.score-big span{font-size:24px;color:#98a2b4}.score-label{font-size:12px;color:#7e899d;margin-bottom:25px}
@media(max-width:1050px){.stat-grid{grid-template-columns:repeat(2,1fr)}.exam-grid{grid-template-columns:repeat(2,1fr)}.manage-grid{grid-template-columns:1fr}.exam-layout{grid-template-columns:1fr 250px}}
@media(max-width:760px){.sidebar{position:static;width:auto;height:auto;padding:12px 16px;display:flex;flex-direction:row;align-items:center;gap:12px;border-right:0;border-bottom:1px solid #e9edf4}.sidebar .brand{padding:0;font-size:18px}.side-label,.sidebar-bottom{display:none}.sidebar .nav-link{font-size:0;padding:10px}.sidebar .nav-link svg{width:19px;height:19px}.main-area{margin:0}.topbar{height:55px;padding:0 18px}.page-content{padding:24px 17px 45px}.page-heading h1{font-size:25px}.stat-grid{gap:10px}.stat-card{padding:13px;gap:9px}.stat-card strong{font-size:19px}.exam-grid{grid-template-columns:1fr}.exam-layout{grid-template-columns:1fr}.exam-aside{position:static;grid-row:1}.camera-view{max-height:180px}.options{grid-template-columns:1fr}.auth-shell{grid-template-columns:1fr}.auth-art{display:none}.auth-panel{min-height:100vh;padding:25px}.auth-card>.brand{margin-bottom:40px}.welcome-card{padding:23px}.welcome-icon{display:none}.two-col{grid-template-columns:1fr}.exam-top{align-items:flex-start;gap:8px;flex-direction:column}.timer{align-self:flex-end}.result-hero{padding:30px 18px}.top-user{font-size:0}.top-user .status-dot{font-size:initial}}
enterprise-crm-system
enterprise-crm-system/.gitignore
node_modules/
.env
.env.*
!.env.example
dist/
*.log
enterprise-crm-system/backend/.env.example
PORT=5001
MONGODB_URI=mongodb://127.0.0.1:27017/enterprise_crm
JWT_SECRET=replace-with-a-long-random-secret
CLIENT_ORIGIN=http://localhost:5173
ADMIN_NAME=CRM Administrator
ADMIN_EMAIL=admin@example.com
ADMIN_PASSWORD=ChangeThisPassword123!
enterprise-crm-system/backend/package.json
{"name":"enterprise-crm-api","version":"1.0.0","private":true,"scripts":{"dev":"nodemon src/server.js","start":"node src/server.js","seed":"node scripts/seed.js"},"dependencies":{"bcryptjs":"^2.4.3","cors":"^2.8.5","dotenv":"^16.4.5","express":"^4.21.2","express-rate-limit":"^7.5.0","helmet":"^8.0.0","jsonwebtoken":"^9.0.2","mongoose":"^8.9.5"},"devDependencies":{"nodemon":"^3.1.7"}}
enterprise-crm-system/backend/scripts/seed.js
require('dotenv').config();
const mongoose=require('mongoose'),bcrypt=require('bcryptjs');
const User=require('../src/models/User');
(async()=>{try{
 await mongoose.connect(process.env.MONGODB_URI);
 const {ADMIN_NAME,ADMIN_EMAIL,ADMIN_PASSWORD}=process.env;
 if(!ADMIN_NAME||!ADMIN_EMAIL||!ADMIN_PASSWORD||ADMIN_PASSWORD.length<12)throw new Error('Set admin credentials in .env; password must be at least 12 characters.');
 await User.updateOne({email:ADMIN_EMAIL.toLowerCase()},{$setOnInsert:{name:ADMIN_NAME,email:ADMIN_EMAIL.toLowerCase(),passwordHash:await bcrypt.hash(ADMIN_PASSWORD,12),role:'admin'}},{upsert:true});
 console.log('Admin seed completed. Existing admin passwords are not changed.');
 }catch(e){console.error(e.message);process.exitCode=1;}finally{await mongoose.disconnect();}
})();
enterprise-crm-system/backend/src/middleware/auth.js
const jwt=require('jsonwebtoken');
const User=require('../models/User');
async function auth(req,res,next){
 try{
  const token=(req.headers.authorization||'').replace(/^Bearer\s+/,'');
  if(!token)return res.status(401).json({message:'Please sign in.'});
  const payload=jwt.verify(token,process.env.JWT_SECRET);
  const user=await User.findById(payload.id).select('-passwordHash');
  if(!user)return res.status(401).json({message:'Account not found.'});
  req.user=user;next();
 }catch(e){res.status(401).json({message:'Session expired. Please sign in again.'});}
}
function admin(req,res,next){if(req.user.role!=='admin')return res.status(403).json({message:'Admin access required.'});next();}
module.exports={auth,admin};
enterprise-crm-system/backend/src/models/Activity.js
const mongoose=require('mongoose');
const schema=new mongoose.Schema({
  lead:{type:mongoose.Schema.Types.ObjectId,ref:'Lead',required:true},
  user:{type:mongoose.Schema.Types.ObjectId,ref:'User',required:true},
  type:{type:String,enum:['Note','Call','Email','Meeting'],default:'Note'},
  description:{type:String,required:true,trim:true,maxlength:1000}
},{timestamps:true});
module.exports=mongoose.model('Activity',schema);
enterprise-crm-system/backend/src/models/Lead.js
const mongoose = require('mongoose');
const leadSchema = new mongoose.Schema({
  name:{type:String,required:true,trim:true},
  company:{type:String,default:'',trim:true},
  email:{type:String,default:'',lowercase:true,trim:true},
  phone:{type:String,default:''},
  source:{type:String,default:'Website'},
  status:{type:String,enum:['New','Contacted','Qualified','Proposal','Won','Lost'],default:'New'},
  value:{type:Number,min:0,default:0},
  assignedTo:{type:mongoose.Schema.Types.ObjectId,ref:'User'},
  createdBy:{type:mongoose.Schema.Types.ObjectId,ref:'User',required:true}
},{timestamps:true});
module.exports=mongoose.model('Lead',leadSchema);
enterprise-crm-system/backend/src/models/User.js
const mongoose = require('mongoose');
const userSchema = new mongoose.Schema({
  name:{type:String,required:true,trim:true,maxlength:100},
  email:{type:String,required:true,unique:true,lowercase:true,trim:true},
  passwordHash:{type:String,required:true},
  role:{type:String,enum:['admin','sales'],default:'sales'}
},{timestamps:true});
module.exports=mongoose.model('User',userSchema);
enterprise-crm-system/backend/src/routes/auth.js
const router=require('express').Router();
const bcrypt=require('bcryptjs'),jwt=require('jsonwebtoken');
const User=require('../models/User');
router.post('/register',async(req,res,next)=>{
 try{
  const {name,email,password}=req.body;
  if(!name?.trim()||!/^\S+@\S+\.\S+$/.test(email||'')||!password||password.length<8)
   return res.status(400).json({message:'Enter a name, valid email and password (8+ characters).'});
  const user=await User.create({name,email,passwordHash:await bcrypt.hash(password,12),role:'sales'});
  res.status(201).json({message:'Account created. Please sign in.'});
 }catch(e){if(e.code===11000)return res.status(409).json({message:'Email already registered.'});next(e);}
});
router.post('/login',async(req,res,next)=>{
 try{
  const user=await User.findOne({email:(req.body.email||'').toLowerCase()});
  if(!user||!(await bcrypt.compare(req.body.password||'',user.passwordHash)))return res.status(401).json({message:'Invalid email or password.'});
  const token=jwt.sign({id:user._id},process.env.JWT_SECRET,{expiresIn:'8h'});
  res.json({token,user:{id:user._id,name:user.name,email:user.email,role:user.role}});
 }catch(e){next(e);}
});
module.exports=router;
enterprise-crm-system/backend/src/routes/dashboard.js
const router=require('express').Router();
const Lead=require('../models/Lead');
const {auth}=require('../middleware/auth');
router.get('/',auth,async(req,res,next)=>{
 try{
  const [total,stages,value,latest]=await Promise.all([
   Lead.countDocuments(),
   Lead.aggregate([{$group:{_id:'$status',count:{$sum:1}}}]),
   Lead.aggregate([{$group:{_id:null,total:{$sum:'$value'}}}]),
   Lead.find().sort({createdAt:-1}).limit(6).select('name company status value createdAt')
  ]);
  res.json({total,stages:Object.fromEntries(stages.map(s=>[s._id,s.count])),pipelineValue:value[0]?.total||0,latest});
 }catch(e){next(e);}
});
module.exports=router;
enterprise-crm-system/backend/src/routes/leads.js
const router=require('express').Router();
const Lead=require('../models/Lead'),Activity=require('../models/Activity');
const {auth,admin}=require('../middleware/auth');
router.use(auth);
router.get('/',async(req,res,next)=>{
 try{
  const filter={};
  if(req.query.status&&req.query.status!=='All')filter.status=req.query.status;
  if(req.query.q){const re=new RegExp(req.query.q.replace(/[.*+?^${}()|[\]\\]/g,'\\$&'),'i');filter.$or=[{name:re},{company:re},{email:re}];}
  const leads=await Lead.find(filter).populate('assignedTo','name').sort({updatedAt:-1}).limit(300);
  res.json(leads);
 }catch(e){next(e);}
});
router.post('/',async(req,res,next)=>{
 try{
  const {name,company,email,phone,source,status,value}=req.body;
  if(!name?.trim())return res.status(400).json({message:'Lead name is required.'});
  const lead=await Lead.create({name,company,email,phone,source,status,value:Number(value)||0,createdBy:req.user._id,assignedTo:req.user._id});
  res.status(201).json(lead);
 }catch(e){next(e);}
});
router.patch('/:id',async(req,res,next)=>{
 try{
  const allowed=['name','company','email','phone','source','status','value'];
  const updates={};allowed.forEach(k=>{if(req.body[k]!==undefined)updates[k]=req.body[k];});
  if(updates.value!==undefined)updates.value=Math.max(0,Number(updates.value)||0);
  const lead=await Lead.findByIdAndUpdate(req.params.id,updates,{new:true,runValidators:true}).populate('assignedTo','name');
  if(!lead)return res.status(404).json({message:'Lead not found.'});
  res.json(lead);
 }catch(e){next(e);}
});
router.delete('/:id',admin,async(req,res,next)=>{
 try{const lead=await Lead.findByIdAndDelete(req.params.id);if(!lead)return res.status(404).json({message:'Lead not found.'});await Activity.deleteMany({lead:lead._id});res.json({message:'Lead deleted.'});}catch(e){next(e);}
});
router.get('/:id/activities',async(req,res,next)=>{
 try{const lead=await Lead.findById(req.params.id);if(!lead)return res.status(404).json({message:'Lead not found.'});res.json(await Activity.find({lead:lead._id}).populate('user','name').sort({createdAt:-1}));}catch(e){next(e);}
});
router.post('/:id/activities',async(req,res,next)=>{
 try{const {description,type='Note'}=req.body;if(!description?.trim())return res.status(400).json({message:'Activity description is required.'});const lead=await Lead.findById(req.params.id);if(!lead)return res.status(404).json({message:'Lead not found.'});const activity=await Activity.create({lead:lead._id,user:req.user._id,description,type});res.status(201).json(activity);}catch(e){next(e);}
});
module.exports=router;
enterprise-crm-system/backend/src/server.js
require('dotenv').config();
const express=require('express'),mongoose=require('mongoose'),cors=require('cors'),helmet=require('helmet'),rateLimit=require('express-rate-limit');
const app=express();
app.use(helmet());
app.use(cors({origin:process.env.CLIENT_ORIGIN||'http://localhost:5173'}));
app.use(express.json({limit:'100kb'}));
app.use('/api/auth',rateLimit({windowMs:15*60*1000,limit:100}),require('./routes/auth'));
app.use('/api/leads',require('./routes/leads'));
app.use('/api/dashboard',require('./routes/dashboard'));
app.get('/api/health',(req,res)=>res.json({status:'ok'}));
app.use((err,req,res,next)=>{console.error(err);res.status(500).json({message:'Something went wrong. Please try again.'});});
const port=process.env.PORT||5001;
mongoose.connect(process.env.MONGODB_URI).then(()=>app.listen(port,()=>console.log(`CRM API running on http://localhost:${port}`))).catch(e=>{console.error('MongoDB connection failed:',e.message);process.exit(1);});
enterprise-crm-system/frontend/.env.example
VITE_API_URL=http://localhost:5001/api
enterprise-crm-system/frontend/index.html
<!doctype html><html lang="en"><head><meta charset="UTF-8"/><meta name="viewport" content="width=device-width,initial-scale=1.0"/><title>Northstar CRM</title></head><body><div id="root"></div><script type="module" src="/src/main.jsx"></script></body></html>
enterprise-crm-system/frontend/package.json
{"name":"enterprise-crm-ui","version":"1.0.0","private":true,"type":"module","scripts":{"dev":"vite --host 0.0.0.0","build":"vite build","preview":"vite preview"},"dependencies":{"axios":"^1.7.9","lucide-react":"^0.468.0","react":"^18.3.1","react-dom":"^18.3.1","react-router-dom":"^6.28.1"},"devDependencies":{"@vitejs/plugin-react":"^4.3.4","vite":"^6.0.5"}}
enterprise-crm-system/frontend/src/App.jsx
import {useEffect,useState} from 'react';
import {Routes,Route,Link,Navigate,useNavigate} from 'react-router-dom';
import {LayoutDashboard,Users,KanbanSquare,LogOut,Search,Plus,Building2,TrendingUp,UserRound,Activity,Mail,Phone,CalendarDays} from 'lucide-react';
import api from './api';

function Auth({onLogin}){
 const [mode,setMode]=useState('login'),[form,setForm]=useState({name:'',email:'',password:''}),[error,setError]=useState('');
 const nav=useNavigate();
 async function submit(e){e.preventDefault();setError('');try{if(mode==='register')await api.post('/auth/register',form);const {data}=await api.post('/auth/login',form);localStorage.setItem('crm_token',data.token);localStorage.setItem('crm_user',JSON.stringify(data.user));onLogin(data.user);nav('/');}catch(e){setError(e.response?.data?.message||'Could not connect to CRM server.');}}
 return <div className="auth"><div className="auth-brand"><div className="logo">N</div><span>northstar<span className="thin"> CRM</span></span></div><div className="auth-card"><span className="overline">CUSTOMER RELATIONSHIP MANAGEMENT</span><h1>{mode==='login'?'Welcome back':'Create your workspace'}</h1><p>Manage relationships. Move opportunities forward.</p><form onSubmit={submit}>{mode==='register'&&<label>Full name<input required value={form.name} onChange={e=>setForm({...form,name:e.target.value})}/></label>}<label>Work email<input type="email" required value={form.email} onChange={e=>setForm({...form,email:e.target.value})} placeholder="you@company.com"/></label><label>Password<input type="password" minLength="8" required value={form.password} onChange={e=>setForm({...form,password:e.target.value})}/></label>{error&&<div className="error">{error}</div>}<button className="primary wide">{mode==='login'?'Sign in':'Create account'}</button></form><div className="auth-switch">{mode==='login'?"New to Northstar?":"Already have an account?"} <button onClick={()=>setMode(mode==='login'?'register':'login')}>{mode==='login'?'Create account':'Sign in'}</button></div></div><small className="auth-foot">A clear view of every customer relationship.</small></div>;
}
function Shell({user,logout,children}){return <div className="shell"><aside className="sidebar"><Link to="/" className="wordmark"><span className="logo">N</span> northstar</Link><div className="nav-caption">WORKSPACE</div><Link className="nav-item" to="/"><LayoutDashboard/>Overview</Link><Link className="nav-item" to="/leads"><Users/>Leads & customers</Link><Link className="nav-item" to="/pipeline"><KanbanSquare/>Sales pipeline</Link><div className="side-bottom"><div className="profile"><div className="avatar">{user.name?.[0]}</div><div><b>{user.name}</b><small>{user.role}</small></div></div><button className="nav-item" onClick={logout}><LogOut/>Sign out</button></div></aside><main className="main"><header className="top"><span>Workspace <b>/ {user.role==='admin'?'Administrator':'Sales team'}</b></span><div className="top-right"><span className="online"/> All systems operational <div className="avatar">{user.name?.[0]}</div></div></header><div className="content">{children}</div></main></div>}
function Dashboard(){const [data,setData]=useState(null),[error,setError]=useState('');useEffect(()=>{api.get('/dashboard').then(r=>setData(r.data)).catch(e=>setError(e.response?.data?.message||'Could not load metrics.'))},[]);const stages=['New','Contacted','Qualified','Proposal','Won','Lost'];return <><div className="heading"><div><span className="overline">YOUR BUSINESS AT A GLANCE</span><h1>Overview</h1><p>Track your relationships and sales performance.</p></div><Link to="/leads" className="primary button"><Plus size={17}/> Add a lead</Link></div>{error&&<div className="error">{error}</div>}<div className="metrics"><Metric icon={<Users/>} label="Total leads" value={data?.total??'—'} tone="blue"/><Metric icon={<TrendingUp/>} label="Pipeline value" value={`$${Number(data?.pipelineValue||0).toLocaleString()}`} tone="green"/><Metric icon={<Building2/>} label="Won deals" value={data?.stages?.Won||0} tone="purple"/><Metric icon={<Activity/>} label="Open opportunities" value={['New','Contacted','Qualified','Proposal'].reduce((n,k)=>n+(data?.stages?.[k]||0),0)} tone="orange"/></div><div className="dashboard-grid"><section className="card"><div className="card-title"><div><h2>Sales pipeline</h2><p>Lead distribution by deal stage</p></div><Link to="/pipeline">View pipeline →</Link></div><div className="stage-list">{stages.map((s,i)=><div className="stage" key={s}><span>{s}</span><div className="bar"><i style={{width:`${Math.min(100,(data?.stages?.[s]||0)/Math.max(1,data?.total||1)*100)}%`}}/></div><b>{data?.stages?.[s]||0}</b></div>)}</div></section><section className="card"><div className="card-title"><div><h2>Quick insights</h2><p>Keep your pipeline moving</p></div></div><div className="insight"><div className="insight-icon"><TrendingUp/></div><div><b>Build momentum</b><p>Follow up with qualified leads to move them toward a proposal.</p></div></div><div className="insight"><div className="insight-icon violet"><Activity/></div><div><b>Keep records current</b><p>Log calls, meetings and notes to maintain useful customer context.</p></div></div></section></div><section className="card recent"><div className="card-title"><div><h2>Recently added leads</h2><p>The latest records in your CRM</p></div><Link to="/leads">View all leads →</Link></div><LeadTable rows={data?.latest||[]}/></section></>}
function Metric({icon,label,value,tone}){return <div className="metric"><div className={`metric-icon ${tone}`}>{icon}</div><div><span>{label}</span><strong>{value}</strong></div></div>}
function LeadTable({rows}){return <div className="table-scroll"><table><thead><tr><th>CONTACT</th><th>COMPANY</th><th>STAGE</th><th>DEAL VALUE</th></tr></thead><tbody>{rows.map(l=><tr key={l._id}><td><b>{l.name}</b></td><td>{l.company||'—'}</td><td><Stage value={l.status}/></td><td>${Number(l.value||0).toLocaleString()}</td></tr>)}{!rows.length&&<tr><td colSpan="4" className="empty">No leads yet. Add your first lead.</td></tr>}</tbody></table></div>}
function Stage({value}){return <span className={`stage-pill ${value?.toLowerCase()}`}>{value}</span>}
function Leads(){const [rows,setRows]=useState([]),[q,setQ]=useState(''),[status,setStatus]=useState('All'),[show,setShow]=useState(false),[form,setForm]=useState({name:'',company:'',email:'',phone:'',source:'Website',value:0}),[error,setError]=useState(''),[activities,setActivities]=useState({});const load=()=>api.get('/leads',{params:{q,status}}).then(r=>setRows(r.data)).catch(e=>setError(e.response?.data?.message||'Unable to load leads.'));useEffect(()=>{load()},[q,status]);async function create(e){e.preventDefault();try{await api.post('/leads',form);setShow(false);setForm({name:'',company:'',email:'',phone:'',source:'Website',value:0});load();}catch(e){setError(e.response?.data?.message||'Could not save lead.');}}async function update(id,s){await api.patch(`/leads/${id}`,{status:s});load();}async function addNote(id){const description=activities[id];if(!description?.trim())return;await api.post(`/leads/${id}/activities`,{description,type:'Note'});setActivities({...activities,[id]:''});alert('Activity note saved.');}return <><div className="heading"><div><span className="overline">RELATIONSHIP MANAGEMENT</span><h1>Leads & customers</h1><p>Organise contacts and keep every opportunity moving.</p></div><button className="primary button" onClick={()=>setShow(!show)}><Plus size={17}/> Add lead</button></div>{error&&<div className="error">{error}</div>}{show&&<form className="card lead-form" onSubmit={create}><h2>New lead</h2><div className="form-grid">{[['name','Contact name'],['company','Company'],['email','Email'],['phone','Phone'],['source','Source'],['value','Deal value ($)']].map(([k,label])=><label key={k}>{label}<input required={k==='name'} type={k==='value'?'number':'text'} value={form[k]} onChange={e=>setForm({...form,[k]:e.target.value})}/></label>)}</div><button className="primary button">Save lead</button></form>}<div className="toolbar"><div className="search"><Search/><input placeholder="Search name, company or email…" value={q} onChange={e=>setQ(e.target.value)}/></div><select value={status} onChange={e=>setStatus(e.target.value)}>{['All','New','Contacted','Qualified','Proposal','Won','Lost'].map(s=><option>{s}</option>)}</select></div><section className="card"><LeadTable rows={rows}/></section><section className="card activity-card"><h2>Quick activity log</h2><p>Add a note to a lead to keep track of your conversations.</p>{rows.slice(0,5).map(l=><div className="activity-row" key={l._id}><b>{l.name}</b><input placeholder="Add a call summary or follow-up note…" value={activities[l._id]||''} onChange={e=>setActivities({...activities,[l._id]:e.target.value})}/><button className="outline" onClick={()=>addNote(l._id)}>Save note</button></div>)}</section></>}
function Pipeline(){const [rows,setRows]=useState([]),[err,setErr]=useState('');useEffect(()=>{api.get('/leads').then(r=>setRows(r.data)).catch(e=>setErr(e.message))},[]);const stages=['New','Contacted','Qualified','Proposal','Won','Lost'];async function move(id,status){try{await api.patch(`/leads/${id}`,{status});setRows(rows.map(x=>x._id===id?{...x,status}:x));}catch(e){setErr('Unable to update deal stage.')}}return <><div className="heading"><div><span className="overline">DEAL TRACKING</span><h1>Sales pipeline</h1><p>Move opportunities through each stage of your sales process.</p></div><Link className="primary button" to="/leads"><Plus size={17}/> Add lead</Link></div>{err&&<div className="error">{err}</div>}<div className="kanban">{stages.map(s=><div className="kanban-col" key={s}><div className="kanban-head"><b>{s}</b><span>{rows.filter(r=>r.status===s).length}</span></div>{rows.filter(r=>r.status===s).map(l=><div className="deal" key={l._id}><b>{l.name}</b><small>{l.company}</small><strong>${Number(l.value||0).toLocaleString()}</strong><select value={l.status} onChange={e=>move(l._id,e.target.value)}>{stages.map(x=><option>{x}</option>)}</select></div>)}</div>)}</div></>}
export default function App(){const [user,setUser]=useState(()=>{try{return JSON.parse(localStorage.getItem('crm_user'))}catch{return null}});function logout(){localStorage.clear();setUser(null)}if(!user)return <Auth onLogin={setUser}/>;return <Shell user={user} logout={logout}><Routes><Route path="/" element={<Dashboard/>}/><Route path="/leads" element={<Leads/>}/><Route path="/pipeline" element={<Pipeline/>}/><Route path="*" element={<Navigate to="/"/>}/></Routes></Shell>}
enterprise-crm-system/frontend/src/api.js
import axios from 'axios';
const api=axios.create({baseURL:import.meta.env.VITE_API_URL||'http://localhost:5001/api'});
api.interceptors.request.use(c=>{const t=localStorage.getItem('crm_token');if(t)c.headers.Authorization=`Bearer ${t}`;return c;});
export default api;
enterprise-crm-system/frontend/src/main.jsx
import React from 'react';import{createRoot}from'react-dom/client';import{BrowserRouter}from'react-router-dom';import App from'./App';import'./style.css';
createRoot(document.getElementById('root')).render(<React.StrictMode><BrowserRouter><App/></BrowserRouter></React.StrictMode>);
enterprise-crm-system/frontend/src/style.css
@import url('https://fonts.googleapis.com/css2?family=DM+Sans:wght@400;500;600;700&family=Manrope:wght@400;500;600;700;800&display=swap');
:root{font-family:'DM Sans',sans-serif;color:#1e293b;background:#f6f8fc;font-synthesis:none}*{box-sizing:border-box}body{margin:0;min-width:320px}button,input,select{font:inherit}a{text-decoration:none;color:inherit}.shell{min-height:100vh}.sidebar{position:fixed;inset:0 auto 0 0;width:245px;background:#fff;border-right:1px solid #e8edf4;padding:27px 17px;display:flex;flex-direction:column}.wordmark{display:flex;align-items:center;gap:10px;font:800 20px Manrope;padding:0 8px 48px}.logo{width:35px;height:35px;background:#243d76;color:white;border-radius:10px;display:inline-grid;place-items:center;font:800 18px Manrope}.nav-caption,.overline{font-size:10px;letter-spacing:1.4px;color:#98a2b4;font-weight:700}.nav-caption{padding:0 12px 12px}.nav-item{border:0;background:transparent;display:flex;align-items:center;gap:12px;padding:12px;border-radius:9px;color:#718096;font-size:13px;font-weight:600;cursor:pointer;margin:2px 0}.nav-item svg{width:18px;height:18px}.nav-item:hover{background:#eff3fa;color:#2e4b86}.side-bottom{margin-top:auto}.profile{display:flex;align-items:center;gap:10px;border-top:1px solid #edf0f5;padding:16px 7px}.profile b,.profile small{display:block}.profile b{font-size:12px}.profile small{font-size:10px;color:#98a2b4;text-transform:capitalize;margin-top:3px}.avatar{width:32px;height:32px;border-radius:50%;display:grid;place-items:center;background:#e7edfa;color:#38568d;font-weight:700}.main{margin-left:245px;min-height:100vh}.top{height:68px;background:#fff;border-bottom:1px solid #e8edf4;display:flex;align-items:center;justify-content:space-between;padding:0 38px;font-size:12px;color:#8792a5}.top b{color:#39465e}.top-right{display:flex;align-items:center;gap:9px}.online{width:7px;height:7px;background:#31b887;border-radius:50%}.content{padding:34px 38px 55px;max-width:1500px;margin:auto}.heading{display:flex;justify-content:space-between;align-items:center;margin-bottom:27px;gap:15px}.heading h1{font:800 29px Manrope;margin:7px 0}.heading p,.card-title p{font-size:12px;color:#8b96a9;margin:0}.button{display:inline-flex;align-items:center;gap:7px;padding:11px 15px;border-radius:8px;font-size:12px;font-weight:700;border:0;cursor:pointer}.primary{background:#29477f;color:white}.primary:hover{background:#1e386b}.wide{width:100%;margin-top:6px}.metrics{display:grid;grid-template-columns:repeat(4,1fr);gap:14px;margin-bottom:22px}.metric{background:#fff;border:1px solid #e9edf3;border-radius:12px;padding:18px;display:flex;align-items:center;gap:13px}.metric-icon{width:42px;height:42px;border-radius:11px;display:grid;place-items:center}.metric-icon svg{width:20px}.blue{background:#edf2fc;color:#4266aa}.green{background:#e9f7f0;color:#2a9a6d}.purple{background:#f2edfc;color:#8967c0}.orange{background:#fff3e7;color:#cb8a3c}.metric span{display:block;font-size:11px;color:#8994a6}.metric strong{display:block;font:800 22px Manrope;margin-top:4px}.dashboard-grid{display:grid;grid-template-columns:1.3fr 1fr;gap:16px}.card{background:#fff;border:1px solid #e9edf3;border-radius:12px;padding:20px;margin-bottom:17px}.card-title{display:flex;align-items:center;justify-content:space-between;margin-bottom:20px}.card-title h2,.card h2{font:700 16px Manrope;margin:0 0 5px}.card-title a{font-size:11px;font-weight:700;color:#4769a8}.stage-list{display:grid;gap:17px}.stage{display:grid;grid-template-columns:85px 1fr 22px;align-items:center;gap:10px;font-size:11px;color:#657187}.stage b{text-align:right;color:#35435c}.bar{height:7px;border-radius:10px;background:#eff2f7;overflow:hidden}.bar i{display:block;height:100%;background:#5a79bb;border-radius:10px}.insight{display:flex;gap:12px;margin:20px 0}.insight-icon{width:34px;height:34px;border-radius:9px;background:#edf3fc;color:#4266aa;display:grid;place-items:center;flex:none}.insight-icon svg{width:17px}.insight-icon.violet{background:#f2edfc;color:#8967c0}.insight b{font-size:12px}.insight p{font-size:11px;color:#8a95a7;line-height:1.6;margin:4px 0}.recent{margin-top:17px}.table-scroll{overflow-x:auto}table{width:100%;border-collapse:collapse;min-width:520px;text-align:left;font-size:12px}th{font-size:9px;letter-spacing:1px;color:#9aa4b4}td,th{padding:14px 10px;border-bottom:1px solid #eff1f5}tbody tr:last-child td{border-bottom:0}td b{font-size:12px}.empty{text-align:center;color:#98a2b4;padding:25px}.stage-pill{display:inline-block;padding:5px 8px;border-radius:20px;background:#edf2fc;color:#4568a8;font-size:10px;font-weight:700}.stage-pill.won{background:#e9f7f0;color:#25875f}.stage-pill.lost{background:#fff0ef;color:#bd665e}.stage-pill.proposal{background:#f3edfc;color:#805bb7}.toolbar{display:flex;gap:10px;margin-bottom:15px}.search{display:flex;align-items:center;gap:9px;flex:1;background:#fff;border:1px solid #e7ebf2;border-radius:8px;padding:0 11px}.search svg{width:16px;color:#9aa4b4}.search input{border:0;outline:0;width:100%;padding:11px 0;font-size:12px}.toolbar select,.deal select{border:1px solid #e7ebf2;border-radius:8px;padding:10px;background:#fff;color:#58657a;font-size:12px}.lead-form h2{margin-bottom:17px}.form-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:13px;margin-bottom:16px}.form-grid label,.auth-card label{display:grid;gap:6px;font-size:11px;font-weight:700;color:#59657a}.form-grid input,.auth-card input{padding:10px;border:1px solid #e0e6ef;border-radius:7px;outline:none;font-size:12px}.form-grid input:focus,.auth-card input:focus{border-color:#6884bc}.activity-card>p{font-size:11px;color:#929cad}.activity-row{display:flex;align-items:center;gap:10px;padding:10px 0;border-top:1px solid #eff1f5}.activity-row b{width:110px;font-size:11px}.activity-row input{flex:1;min-width:80px;padding:9px;border:1px solid #e5e9f0;border-radius:7px;font-size:11px}.outline{background:#fff;border:1px solid #dfe5ee;border-radius:7px;padding:8px 10px;font-size:10px;cursor:pointer}.kanban{display:grid;grid-template-columns:repeat(6,minmax(160px,1fr));gap:11px;overflow-x:auto;align-items:start}.kanban-col{background:#edf1f7;border-radius:10px;padding:10px;min-height:280px}.kanban-head{display:flex;justify-content:space-between;font-size:11px;padding:5px 3px 12px}.kanban-head span{background:#fff;border-radius:20px;padding:2px 7px;color:#78849a}.deal{background:#fff;border:1px solid #e7ebf1;border-radius:8px;padding:11px;margin-bottom:8px;display:grid;gap:8px}.deal b{font-size:11px}.deal small{font-size:10px;color:#98a2b4}.deal strong{font-size:12px;color:#395b9a}.deal select{padding:7px;font-size:10px}.auth{min-height:100vh;display:flex;flex-direction:column;align-items:center;justify-content:center;background:linear-gradient(135deg,#f3f6fb,#e9eff9);padding:25px}.auth-brand{display:flex;align-items:center;gap:10px;font:800 22px Manrope;margin-bottom:30px;color:#243d76}.thin{font-weight:400;color:#8090a9}.auth-card{width:min(100%,410px);background:#fff;border:1px solid #e7ebf2;border-radius:15px;padding:34px;box-shadow:0 15px 45px #263c6410}.auth-card h1{font:800 25px Manrope;margin:9px 0}.auth-card>p{font-size:12px;color:#8b96a9;margin-bottom:24px}.auth-card form{display:grid;gap:15px}.auth-card input{width:100%;margin-top:2px}.auth-switch{text-align:center;color:#8490a3;font-size:11px;margin-top:22px}.auth-switch button{border:0;background:none;color:#35568f;font-weight:700;cursor:pointer}.auth-foot{margin-top:24px;color:#98a2b4;font-size:10px}.error{background:#fff0ef;color:#b84c45;padding:10px;border-radius:7px;font-size:11px;margin:10px 0}
@media(max-width:1050px){.metrics{grid-template-columns:repeat(2,1fr)}.dashboard-grid{grid-template-columns:1fr}.form-grid{grid-template-columns:repeat(2,1fr)}}
@media(max-width:700px){.sidebar{position:static;width:auto;height:auto;flex-direction:row;padding:10px;align-items:center}.wordmark{padding:0;font-size:0}.wordmark .logo{font-size:18px}.nav-caption,.side-bottom{display:none}.nav-item{font-size:0;padding:10px}.nav-item svg{width:19px}.main{margin:0}.top{height:54px;padding:0 14px}.top-right{font-size:0}.content{padding:23px 14px}.heading h1{font-size:24px}.metrics{gap:8px}.metric{padding:12px;gap:8px}.metric strong{font-size:18px}.metric span{font-size:10px}.form-grid{grid-template-columns:1fr}.activity-row{flex-wrap:wrap}.activity-row b{width:100%}.activity-row input{flex:1}.toolbar{flex-wrap:wrap}.toolbar select{width:100%}.auth-card{padding:25px}}
