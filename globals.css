'use client';
import { useState } from 'react';

const QUESTIONS = [
  { id: 'goal',   text: 'Quel est ton objectif principal ?',    opts: ['Énergie & vitalité', 'Sommeil & récupération', 'Digestion & microbiote', 'Immunité & défenses', 'Beauté & éclat de la peau', 'Gestion du poids'] },
  { id: 'diet',   text: 'Ton alimentation est plutôt…',         opts: ['Omnivore', 'Végétarien·ne', 'Vegan', 'Sans gluten', 'Sans restriction particulière'] },
  { id: 'stress', text: 'Ton niveau de stress au quotidien ?',  opts: ['Faible — je suis zen', 'Modéré — ça dépend des jours', 'Élevé — je gère beaucoup', 'Très élevé — je suis souvent à bout'] },
  { id: 'sport',  text: 'Ton activité physique ?',              opts: ['Très sédentaire', '1–2 fois par semaine', '3–4 fois par semaine', 'Quotidiennement, intensément'] },
  { id: 'intol',  text: 'Tu as des intolérances ?',             opts: ['Lactose', 'Gluten', 'Fruits à coque', 'Aucune intolérance'] },
  { id: 'budget', text: 'Ton budget mensuel pour ta box ?',     opts: ['50–80 €', '80–120 €', '120–180 €', '180 € et plus'] },
];

const css = `
  @import url('https://fonts.googleapis.com/css2?family=DM+Sans:wght@300;400;500&display=swap');
  .vivo-wrap { min-height: 100vh; background: #fafaf7; display: flex; align-items: center; justify-content: center; padding: 1rem; }
  .vivo-card { background: #fff; border: 0.5px solid #e8e8e2; border-radius: 20px; width: 100%; max-width: 480px; overflow: hidden; }

  /* Landing */
  .land { text-align: center; padding: 3rem 2.5rem; }
  .logo { font-family: Georgia, serif; font-size: 52px; font-weight: 400; letter-spacing: -2px; color: #1a1a18; line-height: 1; }
  .logo-o { color: #1D9E75; }
  .tagline { font-size: 15px; color: #6b6b63; margin: 10px 0 0; font-weight: 300; line-height: 1.6; }
  .pills { display: flex; gap: 8px; flex-wrap: wrap; justify-content: center; margin: 1.5rem 0; }
  .pill { font-size: 11px; padding: 4px 12px; border: 1px solid #e8e8e2; border-radius: 20px; color: #6b6b63; }
  .btn-main { background: #1D9E75; color: #fff; border: none; font-size: 14px; font-weight: 500; padding: 14px 32px; border-radius: 40px; cursor: pointer; letter-spacing: .02em; transition: background .2s; }
  .btn-main:hover { background: #0F6E56; }
  .land-sub { font-size: 12px; color: #6b6b63; margin-top: 12px; font-weight: 300; }

  /* Quiz */
  .quiz { padding: 2rem; }
  .pbar-wrap { height: 2px; background: #e8e8e2; border-radius: 2px; margin-bottom: 1.5rem; overflow: hidden; }
  .pbar { height: 100%; background: #1D9E75; border-radius: 2px; transition: width .4s ease; }
  .q-step { font-size: 11px; color: #6b6b63; margin-bottom: .5rem; letter-spacing: .05em; }
  .q-text { font-family: Georgia, serif; font-size: 21px; font-weight: 400; line-height: 1.3; color: #1a1a18; margin-bottom: 1.5rem; }
  .opts { display: grid; gap: 8px; }
  .opt { background: #fff; border: 1px solid #e8e8e2; border-radius: 12px; padding: 12px 16px; font-size: 14px; color: #1a1a18; text-align: left; cursor: pointer; transition: all .15s; font-weight: 300; }
  .opt:hover { border-color: #1D9E75; background: #E1F5EE; color: #0F6E56; }
  .nav { display: flex; justify-content: space-between; align-items: center; margin-top: 1.2rem; }
  .btn-back { background: none; border: none; font-size: 13px; color: #6b6b63; cursor: pointer; padding: 6px 0; }

  /* Loading */
  .load { text-align: center; padding: 4rem 2rem; }
  .load-icon { font-size: 40px; display: inline-block; animation: rock 2s ease-in-out infinite; }
  @keyframes rock { 0%,100%{transform:rotate(-10deg)} 50%{transform:rotate(10deg)} }
  .load-title { font-family: Georgia, serif; font-size: 20px; color: #1a1a18; margin: 1rem 0 .5rem; }
  .load-sub { font-size: 13px; color: #6b6b63; font-weight: 300; }

  /* Results */
  .results { padding: 2rem; }
  .res-header { text-align: center; margin-bottom: 1.5rem; padding-bottom: 1.2rem; border-bottom: 1px solid #e8e8e2; }
  .box-label { font-size: 10px; letter-spacing: .12em; color: #1D9E75; text-transform: uppercase; font-weight: 500; margin-bottom: 6px; }
  .box-name { font-family: Georgia, serif; font-size: 28px; font-weight: 400; color: #1a1a18; line-height: 1.2; }
  .box-tag { font-size: 13px; color: #6b6b63; margin-top: 6px; font-weight: 300; font-style: italic; }
  .products { display: grid; gap: 8px; margin-bottom: 1.2rem; }
  .product { background: #fafaf7; border: 1px solid #e8e8e2; border-radius: 14px; padding: 12px 14px; display: flex; gap: 12px; align-items: flex-start; }
  .p-emoji { font-size: 24px; flex-shrink: 0; line-height: 1.1; }
  .p-cat { display: inline-block; font-size: 10px; padding: 2px 8px; background: #E1F5EE; color: #0F6E56; border-radius: 20px; font-weight: 500; margin-bottom: 4px; }
  .p-name { font-size: 14px; font-weight: 500; color: #1a1a18; margin-bottom: 2px; }
  .p-why { font-size: 12px; color: #6b6b63; line-height: 1.5; font-weight: 300; }
  .msg { background: #E1F5EE; border-radius: 12px; padding: 12px 14px; margin-bottom: 1.2rem; font-size: 13px; color: #0F6E56; line-height: 1.6; font-weight: 300; font-style: italic; }
  .cta { text-align: center; }
  .btn-cta { background: #1D9E75; color: #fff; border: none; font-size: 14px; font-weight: 500; padding: 14px 28px; border-radius: 40px; cursor: pointer; width: 100%; max-width: 300px; transition: background .2s; }
  .btn-cta:hover { background: #0F6E56; }
  .cta-sub { font-size: 11px; color: #6b6b63; margin-top: 8px; font-weight: 300; }
  .btn-restart { background: none; border: 1px solid #e8e8e2; font-size: 12px; color: #6b6b63; padding: 8px 18px; border-radius: 20px; cursor: pointer; margin-top: 10px; }
  .err { font-size: 13px; color: #c0392b; padding: 1rem; background: #fdf0ed; border-radius: 8px; margin: 1rem 0; }
`;

export default function Home() {
  const [screen, setScreen] = useState('land');
  const [step, setStep]     = useState(0);
  const [answers, setAnswers] = useState({});
  const [result, setResult] = useState(null);
  const [error, setError]   = useState(null);

  const q   = QUESTIONS[step];
  const pct = (step / QUESTIONS.length) * 100;

  function restart() { setScreen('land'); setStep(0); setAnswers({}); setResult(null); setError(null); }

  async function pick(val) {
    const newAns = { ...answers, [q.id]: val };
    setAnswers(newAns);
    if (step < QUESTIONS.length - 1) {
      setStep(step + 1);
    } else {
      setScreen('load');
      try {
        const res  = await fetch('/api/recommend', { method: 'POST', headers: { 'Content-Type': 'application/json' }, body: JSON.stringify(newAns) });
        const data = await res.json();
        if (data.error) throw new Error(data.error);
        setResult(data);
        setScreen('results');
      } catch (e) {
        setError('Une erreur est survenue. Réessaie dans un instant.');
        setScreen('results');
      }
    }
  }

  return (
    <>
      <style>{css}</style>
      <div className="vivo-wrap">
        <div className="vivo-card">

          {screen === 'land' && (
            <div className="land">
              <div className="logo">VIV<span className="logo-o">Ō</span></div>
              <p className="tagline">L'écosystème bio qui apprend qui tu es<br />et crée ta box sur-mesure chaque mois.</p>
              <div className="pills">
                <span className="pill">🌿 100% bio certifié</span>
                <span className="pill">🤖 Formulé par IA</span>
                <span className="pill">📦 Circuit court</span>
              </div>
              <button className="btn-main" onClick={() => setScreen('quiz')}>Créer ma box personnalisée →</button>
              <p className="land-sub">6 questions · 90 secondes · sans engagement</p>
            </div>
          )}

          {screen === 'quiz' && (
            <div className="quiz">
              <div className="pbar-wrap"><div className="pbar" style={{ width: pct + '%' }} /></div>
              <div className="q-step">Question {step + 1} sur {QUESTIONS.length}</div>
              <div className="q-text">{q.text}</div>
              <div className="opts">
                {q.opts.map(o => <button key={o} className="opt" onClick={() => pick(o)}>{o}</button>)}
              </div>
              <div className="nav">
                <button className="btn-back" style={{ visibility: step > 0 ? 'visible' : 'hidden' }} onClick={() => setStep(step - 1)}>← Retour</button>
                <span style={{ fontSize: 12, color: '#6b6b63' }}>{step + 1}/{QUESTIONS.length}</span>
              </div>
            </div>
          )}

          {screen === 'load' && (
            <div className="load">
              <span className="load-icon">🌿</span>
              <div className="load-title">L'IA formule ta box…</div>
              <div className="load-sub">Analyse de ton profil biologique en cours</div>
            </div>
          )}

          {screen === 'results' && (
            <div className="results">
              {error ? <div className="err">{error}</div> : result && (
                <>
                  <div className="res-header">
                    <div className="box-label">Ta box du mois</div>
                    <div className="box-name">{result.boxName}</div>
                    <div className="box-tag">{result.tagline}</div>
                  </div>
                  <div className="products">
                    {result.products.map((p, i) => (
                      <div key={i} className="product">
                        <div className="p-emoji">{p.emoji}</div>
                        <div>
                          <div className="p-cat">{p.category}</div>
                          <div className="p-name">{p.name}</div>
                          <div className="p-why">{p.why}</div>
                        </div>
                      </div>
                    ))}
                  </div>
                  <div className="msg">{result.personalMessage}</div>
                  <div className="cta">
                    <button className="btn-cta">Souscrire à VIVŌ — {answers.budget}/mois</button>
                    <p className="cta-sub">Sans engagement · Livraison offerte · Résiliable à tout moment</p>
                    <br />
                    <button className="btn-restart" onClick={restart}>Recommencer le quiz</button>
                  </div>
                </>
              )}
            </div>
          )}

        </div>
      </div>
    </>
  );
}
