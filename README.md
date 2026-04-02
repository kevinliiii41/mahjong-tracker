import React, { useState, useEffect, useRef } from 'react';
import { Trophy, History, PlusCircle, Trash2, Users, Download, Undo2, CheckCircle2, UserPlus, X } from 'lucide-react';
import { initializeApp } from 'firebase/app';
import { getAuth, signInAnonymously, onAuthStateChanged, signInWithCustomToken } from 'firebase/auth';
import { getFirestore, doc, setDoc, onSnapshot } from 'firebase/firestore';

const firebaseConfig = typeof __firebase_config !== 'undefined' ? JSON.parse(__firebase_config) : null;
const appId = typeof __app_id !== 'undefined' ? __app_id : 'mahjong-tracker-default';

// 簡單嘅顏色生成器，等每個玩家有唔同顏色嘅頭像
const getAvatarColor = (name) => {
  const colors = [
    'bg-blue-500', 'bg-emerald-500', 'bg-rose-500', 'bg-amber-500', 
    'bg-purple-500', 'bg-pink-500', 'bg-indigo-500', 'bg-orange-500'
  ];
  let hash = 0;
  for (let i = 0; i < name.length; i++) {
    hash = name.charCodeAt(i) + ((hash << 5) - hash);
  }
  return colors[Math.abs(hash) % colors.length];
};

const App = () => {
  const [user, setUser] = useState(null);
  const [sessions, setSessions] = useState([]);
  const [players, setPlayers] = useState(['玩家A', '玩家B', '玩家C', '玩家D']);
  const [showSuccess, setShowSuccess] = useState(false);
  const [historyStack, setHistoryStack] = useState([]);

  const [newSession, setNewSession] = useState({
    date: new Date().toISOString().split('T')[0],
    scores: {}
  });

  useEffect(() => {
    setNewSession(prev => {
      const updatedScores = { ...prev.scores };
      players.forEach(p => {
        if (updatedScores[p] === undefined) {
          updatedScores[p] = 0;
        }
      });
      return { ...prev, scores: updatedScores };
    });
  }, [players]);

  useEffect(() => {
    if (!firebaseConfig) {
      const savedSessions = localStorage.getItem('mahjong_sessions');
      const savedPlayers = localStorage.getItem('mahjong_players');
      if (savedSessions) setSessions(JSON.parse(savedSessions));
      if (savedPlayers) setPlayers(JSON.parse(savedPlayers));
      return;
    }

    const app = initializeApp(firebaseConfig);
    const auth = getAuth(app);
    const db = getFirestore(app);

    const initAuth = async () => {
      try {
        if (typeof __initial_auth_token !== 'undefined' && __initial_auth_token) {
          await signInWithCustomToken(auth, __initial_auth_token);
        } else {
          await signInAnonymously(auth);
        }
      } catch (err) {
        console.error("Firebase Auth 失敗", err);
      }
    };
    
    initAuth();

    let unsubData = null;
    const unsubscribeAuth = onAuthStateChanged(auth, (currentUser) => {
      setUser(currentUser);
      if (currentUser) {
        const publicDataRef = doc(db, 'artifacts', appId, 'public', 'mainData');
        unsubData = onSnapshot(publicDataRef, (docSnap) => {
          if (docSnap.exists()) {
            const data = docSnap.data();
            if (data.sessions) setSessions(data.sessions);
            if (data.players) setPlayers(data.players);
          }
        }, (err) => {
          console.error("Firestore 監聽錯誤:", err);
        });
      }
    });

    return () => {
      unsubscribeAuth();
      if (unsubData) unsubData();
    };
  }, []);

  const saveData = async (newSessions, newPlayers, shouldRecordHistory = true) => {
    if (shouldRecordHistory) {
      setHistoryStack(prev => [...prev, { sessions: [...sessions], players: [...players] }].slice(-10));
    }
    
    setSessions(newSessions);
    setPlayers(newPlayers);
    localStorage.setItem('mahjong_sessions', JSON.stringify(newSessions));
    localStorage.setItem('mahjong_players', JSON.stringify(newPlayers));

    if (!user || !firebaseConfig) return;
    const db = getFirestore();
    try {
      await setDoc(doc(db, 'artifacts', appId, 'public', 'mainData'), {
        sessions: newSessions,
        players: newPlayers,
        lastUpdated: new Date().toISOString()
      });
    } catch (err) {
      console.error("雲端更新失敗:", err);
    }
  };

  const handleUndo = () => {
    if (historyStack.length === 0) return;
    const lastState = historyStack[historyStack.length - 1];
    const newStack = historyStack.slice(0, -1);
    setHistoryStack(newStack);
    saveData(lastState.sessions, lastState.players, false);
  };

  const handleScoreChange = (player, val) => {
    setNewSession(prev => ({
      ...prev,
      scores: { ...prev.scores, [player]: parseInt(val) || 0 }
    }));
  };

  const addSession = () => {
    const relevantScores = {};
    players.forEach(p => {
      relevantScores[p] = newSession.scores[p] || 0;
    });

    const total = Object.values(relevantScores).reduce((a, b) => a + b, 0);
    if (total !== 0) {
      if (!window.confirm(`分數總和係 ${total}，唔係 0 喎！確定要強行存檔？`)) return;
    }

    const sessionToSave = { ...newSession, scores: relevantScores };
    const updatedSessions = [sessionToSave, ...sessions];
    saveData(updatedSessions, players);
    
    setShowSuccess(true);
    setTimeout(() => setShowSuccess(false), 2000);
    
    const resetScores = {};
    players.forEach(p => { resetScores[p] = 0; });
    setNewSession({
      date: new Date().toISOString().split('T')[0],
      scores: resetScores
    });
  };

  const deleteSession = (index) => {
    if (!window.confirm("確定要刪除呢場紀錄？")) return;
    const updated = sessions.filter((_, i) => i !== index);
    saveData(updated, players);
  };

  const addPlayer = () => {
    const newName = `新玩家 ${players.length + 1}`;
    const newPlayers = [...players, newName];
    saveData(sessions, newPlayers);
  };

  const removePlayer = (index) => {
    if (players.length <= 1) return;
    if (!window.confirm("刪除玩家會影響舊有戰績顯示，確定？")) return;
    const newPlayers = players.filter((_, i) => i !== index);
    saveData(sessions, newPlayers);
  };

  const exportToCSV = () => {
    if (sessions.length === 0) return;
    let csvContent = "\uFEFF日期," + players.join(",") + "\n";
    sessions.forEach(s => {
      const row = [s.date, ...players.map(p => s.scores[p] || 0)];
      csvContent += row.join(",") + "\n";
    });
    const blob = new Blob([csvContent], { type: 'text/csv;charset=utf-8;' });
    const link = document.createElement("a");
    link.href = URL.createObjectURL(blob);
    link.setAttribute("download", `雀神戰績_${new Date().toLocaleDateString()}.csv`);
    link.click();
  };

  const stats = players.map(player => {
    const totalWinLoss = sessions.reduce((sum, s) => sum + (s.scores[player] || 0), 0);
    const winCount = sessions.filter(s => (s.scores[player] || 0) > 0).length;
    return { name: player, total: totalWinLoss, wins: winCount };
  }).sort((a, b) => b.total - a.total);

  return (
    <div className="min-h-screen bg-slate-50 p-4 md:p-8 font-sans text-slate-900">
      <div className="max-w-4xl mx-auto">
        <header className="mb-8 flex flex-col md:flex-row justify-between items-center gap-4">
          <div className="text-center md:text-left">
            <h1 className="text-3xl font-bold text-emerald-800 flex items-center justify-center md:justify-start gap-2 italic tracking-tight">
              <Trophy className="text-yellow-500" /> 年度雀神排行榜
            </h1>
            <p className="text-slate-400 text-xs mt-1 font-bold">
              {user ? '🟢 雲端同步已開啟' : '⚪️ 本地存檔模式'}
            </p>
          </div>
          <div className="flex gap-2">
            {historyStack.length > 0 && (
              <button 
                onClick={handleUndo}
                className="flex items-center gap-2 bg-white border-2 border-amber-200 px-4 py-2.5 rounded-2xl text-sm font-black text-amber-600 hover:bg-amber-50 transition shadow-sm active:scale-95 animate-in slide-in-from-right-4"
              >
                <Undo2 size={18} /> 復原上一步
              </button>
            )}
            <button 
              onClick={exportToCSV}
              className="flex items-center gap-2 bg-slate-900 px-5 py-2.5 rounded-2xl text-sm font-bold text-white hover:bg-black transition shadow-lg active:scale-95"
            >
              <Download size={18} /> 匯出 Excel
            </button>
          </div>
        </header>

        {/* 總結算排行榜 */}
        <div className="grid grid-cols-2 md:grid-cols-4 gap-4 mb-8">
          {stats.map((s, idx) => (
            <div key={s.name} className={`p-5 rounded-3xl shadow-sm border-b-4 bg-white transition-all hover:shadow-md ${
              s.total >= 0 ? 'border-emerald-500' : 'border-rose-400'
            }`}>
              <div className="flex justify-between items-start mb-1">
                <span className="text-[10px] font-black text-slate-300 uppercase tracking-widest">{idx === 0 ? '🏆 榜首' : `#${idx + 1}`}</span>
              </div>
              <h3 className="text-lg font-bold text-slate-800 truncate">{s.name}</h3>
              <p className={`text-2xl font-black mt-1 ${s.total >= 0 ? 'text-emerald-600' : 'text-rose-500'}`}>
                {s.total > 0 ? `+${s.total}` : s.total}
              </p>
              <div className="mt-3 flex items-center gap-2">
                 <div className="text-[9px] font-bold px-2 py-0.5 bg-slate-100 rounded-full text-slate-500 uppercase">勝場: {s.wins}</div>
              </div>
            </div>
          ))}
        </div>

        <div className="grid grid-cols-1 lg:grid-cols-3 gap-8">
          {/* 入數區 */}
          <div className="lg:col-span-1 bg-white p-6 rounded-[2rem] shadow-xl shadow-slate-200/40 h-fit border border-slate-100 relative overflow-hidden">
            {showSuccess && (
              <div className="absolute inset-0 bg-emerald-600/95 flex flex-col items-center justify-center text-white z-10">
                <CheckCircle2 size={56} className="mb-2 animate-bounce" />
                <span className="font-black text-lg text-center px-4">紀錄成功！<br/><span className="text-sm font-normal opacity-80">可隨時「復原」</span></span>
              </div>
            )}
            <h2 className="text-xl font-black mb-6 flex items-center gap-2 text-slate-800">
              <PlusCircle size={24} className="text-blue-500" /> 快速入數
            </h2>
            <div className="space-y-4">
              <div className="bg-slate-50 p-4 rounded-2xl border border-slate-100">
                <label className="text-[10px] font-black text-slate-400 uppercase tracking-tighter">對局日期</label>
                <input 
                  type="date" 
                  className="w-full bg-transparent border-none text-base font-bold focus:ring-0 outline-none text-slate-700"
                  value={newSession.date || ''}
                  onChange={e => setNewSession({...newSession, date: e.target.value})}
                />
              </div>
              <div className="space-y-2">
                {players.map(p => (
                  <div key={p} className="flex items-center gap-3 bg-slate-50 p-3 rounded-2xl border border-slate-100 group focus-within:bg-blue-50/30 transition-all">
                    {/* 新增玩家頭像 / 視覺標識 */}
                    <div className={`w-10 h-10 rounded-full ${getAvatarColor(p)} flex items-center justify-center text-white font-black shadow-sm shrink-0`}>
                      {p.charAt(0)}
                    </div>
                    <div className="flex-1 min-w-0">
                      <div className="text-[10px] font-black text-slate-400 uppercase leading-none mb-1">玩家</div>
                      <div className="text-sm font-bold text-slate-700 truncate">{p}</div>
                    </div>
                    <input 
                      type="number" 
                      placeholder="0"
                      className="w-24 bg-transparent border-none text-right font-black text-lg text-slate-800 focus:ring-0 outline-none"
                      value={newSession.scores[p] === 0 ? '' : (newSession.scores[p] || '')}
                      onChange={e => handleScoreChange(p, e.target.value)}
                    />
                  </div>
                ))}
              </div>
              <div className="pt-4 border-t border-slate-50">
                <div className="flex justify-between text-xs font-black mb-3 px-1">
                  <span className="text-slate-400 uppercase tracking-widest">當前結算</span>
                  <span className={`text-sm font-mono ${Object.values(newSession.scores).reduce((a,b)=>a+b,0) === 0 ? 'text-emerald-500' : 'text-rose-500'}`}>
                    {Object.values(newSession.scores).reduce((a,b)=>a+b,0) > 0 ? '+' : ''}{Object.values(newSession.scores).reduce((a,b)=>a+b,0)}
                  </span>
                </div>
                <button 
                  onClick={addSession}
                  className="w-full bg-slate-900 hover:bg-black text-white font-black py-4 rounded-2xl shadow-lg transition-all active:scale-95"
                >
                  確認存檔
                </button>
              </div>
            </div>
          </div>

          {/* 戰績紀錄區 */}
          <div className="lg:col-span-2 bg-white p-6 rounded-[2rem] shadow-xl shadow-slate-200/40 border border-slate-100">
            <h2 className="text-xl font-black mb-6 flex items-center gap-2 text-slate-800">
              <History size={24} className="text-purple-500" /> 戰績歷史
            </h2>
            <div className="overflow-x-auto">
              <table className="w-full min-w-[450px]">
                <thead>
                  <tr className="text-left text-[10px] text-slate-400 border-b border-slate-50 uppercase tracking-widest">
                    <th className="pb-4 font-black">日期</th>
                    {players.map(p => <th key={p} className="pb-4 font-black text-right px-2">{p}</th>)}
                    <th className="pb-4"></th>
                  </tr>
                </thead>
                <tbody className="divide-y divide-slate-50">
                  {sessions.length === 0 ? (
                    <tr>
                      <td colSpan={players.length + 2} className="py-20 text-center text-slate-300 font-bold italic">
                        仲未有數據，今晚開返場？
                      </td>
                    </tr>
                  ) : (
                    sessions.map((s, idx) => (
                      <tr key={idx} className="group hover:bg-slate-50/50 transition-colors">
                        <td className="py-5 text-[10px] text-slate-400 font-mono font-bold uppercase">{s.date}</td>
                        {players.map(p => (
                          <td key={p} className={`py-5 text-sm font-black text-right px-2 ${s.scores[p] >= 0 ? (s.scores[p] === 0 ? 'text-slate-300' : 'text-emerald-600') : 'text-rose-500'}`}>
                            {s.scores[p] > 0 ? `+${s.scores[p]}` : (s.scores[p] === 0 ? '-' : s.scores[p])}
                          </td>
                        ))}
                        <td className="py-5 text-right">
                          <button onClick={() => deleteSession(idx)} className="text-slate-200 hover:text-rose-500 transition-colors opacity-0 group-hover:opacity-100 p-2">
                            <Trash2 size={16} />
                          </button>
                        </td>
                      </tr>
                    ))
                  )}
                </tbody>
              </table>
            </div>
          </div>
        </div>

        {/* 成員編輯 */}
        <div className="mt-8 bg-white p-7 rounded-[2rem] shadow-sm border border-slate-100">
          <div className="flex flex-col md:flex-row items-center justify-between gap-6">
            <div className="flex items-center gap-3 text-slate-800">
              <div className="p-2 bg-blue-50 rounded-xl text-blue-600">
                <Users size={20} />
              </div>
              <div>
                <h3 className="text-sm font-black uppercase tracking-wider">班底管理</h3>
                <p className="text-[10px] text-slate-400 font-bold italic">修改名稱或人數後，亦可「復原」</p>
              </div>
            </div>
            
            <div className="flex flex-wrap justify-center gap-2">
              {players.map((p, i) => (
                <div key={i} className="flex items-center bg-slate-50 border border-slate-200 rounded-xl pr-1 group">
                  <input 
                    className="bg-transparent border-none text-xs px-3 py-2 w-20 text-center font-bold text-slate-700 outline-none focus:text-blue-600"
                    value={p || ''}
                    onChange={e => {
                      const newPlayers = [...players];
                      newPlayers[i] = e.target.value;
                      saveData(sessions, newPlayers);
                    }}
                  />
                  <button onClick={() => removePlayer(i)} className="p-1 text-slate-300 hover:text-rose-500 opacity-0 group-hover:opacity-100">
                    <X size={12} />
                  </button>
                </div>
              ))}
              <button 
                onClick={addPlayer}
                className="flex items-center gap-1 bg-blue-50 text-blue-600 px-4 py-2 rounded-xl text-xs font-black hover:bg-blue-100 transition active:scale-95"
              >
                <UserPlus size={14} /> 新增
              </button>
            </div>
          </div>
        </div>
      </div>
    </div>
  );
};

export default App;
