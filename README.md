// src/routes/index.tsx
import { createFileRoute } from "@tanstack/react-router";
import { useEffect, useState } from "react";
import { AnimatePresence, motion } from "framer-motion";
import { ChevronLeft, ChevronRight, Lock, Plus, Trash2, X, LogOut, BookOpen, Settings, Moon, Sun } from "lucide-react";
import coverAsset from "@/assets/cover.png.asset.json";

export const Route = createFileRoute("/")({
  component: Index,
});

const ADMIN_EMAIL = "saif.hasanal3li@gmail.com";
const ADMIN_PASSWORD = "Saif123321saif";
const STORAGE_KEY = "tareeq-aldayaa-chapters";
const AUTH_KEY = "tareeq-aldayaa-admin";
const THEME_KEY = "tareeq-aldayaa-theme";

type Chapter = { id: string; number: string; title: string; content: string };

function loadChapters(): Chapter[] {
  if (typeof window === "undefined") return [];
  try {
    const raw = localStorage.getItem(STORAGE_KEY);
    if (raw) return JSON.parse(raw);
  } catch {}
  return [];
}

function Index() {
  const [chapters, setChapters] = useState<Chapter[]>([]);
  const [index, setIndex] = useState(-1);
  const [direction, setDirection] = useState(1);
  const [showLogin, setShowLogin] = useState(false);
  const [isAdmin, setIsAdmin] = useState(false);
  const [showAdmin, setShowAdmin] = useState(false);
  const [theme, setTheme] = useState<"dark" | "light">("dark");

  useEffect(() => {
    setChapters(loadChapters());
    setIsAdmin(localStorage.getItem(AUTH_KEY) === "1");
    const saved = (localStorage.getItem(THEME_KEY) as "dark" | "light" | null) ?? "dark";
    setTheme(saved);
  }, []);

  useEffect(() => {
    const root = document.documentElement;
    if (theme === "light") root.classList.add("light");
    else root.classList.remove("light");
    localStorage.setItem(THEME_KEY, theme);
  }, [theme]);

  const toggleTheme = () => setTheme((t) => (t === "dark" ? "light" : "dark"));

  const saveChapters = (next: Chapter[]) => {
    setChapters(next);
    localStorage.setItem(STORAGE_KEY, JSON.stringify(next));
  };

  const goNext = () => {
    if (index < chapters.length - 1) { setDirection(1); setIndex(index + 1); }
  };
  const goPrev = () => {
    if (index > -1) { setDirection(-1); setIndex(index - 1); }
  };

  const current = index >= 0 ? chapters[index] : null;

  return (
    <div className="relative min-h-screen overflow-hidden bg-background text-foreground">
      <AnimatePresence mode="wait" custom={direction}>
        {index === -1 ? (
          <motion.section
            key="cover"
            initial={{ opacity: 0, scale: 1.05 }}
            animate={{ opacity: 1, scale: 1 }}
            exit={{ opacity: 0, scale: 0.98 }}
            transition={{ duration: 0.7, ease: [0.22, 1, 0.36, 1] }}
            className="relative flex min-h-screen flex-col items-center justify-end"
          >
            <img src={coverAsset.url} alt="طريق الضياع" className="absolute inset-0 h-full w-full object-cover" />
            <div className="absolute inset-0 bg-gradient-to-b from-background/20 via-background/10 to-background/80" />
            <div className="relative z-10 mb-24 flex flex-col items-center gap-6 px-6 text-center">
              <button
                onClick={goNext}
                disabled={chapters.length === 0}
                className="group inline-flex items-center gap-3 rounded-full bg-primary px-8 py-4 text-lg font-bold text-primary-foreground shadow-2xl shadow-primary/30 transition hover:scale-105 disabled:cursor-not-allowed disabled:opacity-40"
              >
                <BookOpen className="h-5 w-5" />
                {chapters.length === 0 ? "لا توجد فصول بعد" : "ابدأ القراءة"}
              </button>
            </div>
          </motion.section>
        ) : (
          <motion.section
            key={current?.id ?? index}
            custom={direction}
            initial={{ opacity: 0, x: direction * 60 }}
            animate={{ opacity: 1, x: 0 }}
            exit={{ opacity: 0, x: direction * -60 }}
            transition={{ duration: 0.5, ease: [0.22, 1, 0.36, 1] }}
            className="mx-auto flex min-h-screen max-w-2xl flex-col px-6 py-16"
          >
            <div className="mb-8 text-center">
              <p className="text-sm tracking-widest text-primary/80">الفصل {current?.number}</p>
              <h1 className="font-serif-ar mt-2 text-3xl font-bold text-primary md:text-4xl">{current?.title}</h1>
              <div className="mx-auto mt-4 h-px w-16 bg-primary/40" />
            </div>
            <article className="font-serif-ar whitespace-pre-wrap text-lg leading-loose text-foreground/90 md:text-xl">
              {current?.content}
            </article>
            <div className="mt-12 flex items-center justify-between gap-4 pb-16">
              <button onClick={goPrev} className="inline-flex items-center gap-2 rounded-full border border-border bg-card/60 px-5 py-3 text-sm font-medium backdrop-blur transition hover:bg-card">
                <ChevronRight className="h-4 w-4" />
                السابق
              </button>
              <span className="text-xs text-muted-foreground">{index + 1} / {chapters.length}</span>
              <button onClick={goNext} disabled={index >= chapters.length - 1} className="inline-flex items-center gap-2 rounded-full bg-primary px-5 py-3 text-sm font-bold text-primary-foreground transition hover:scale-105 disabled:opacity-40">
                التالي
                <ChevronLeft className="h-4 w-4" />
              </button>
            </div>
          </motion.section>
        )}
      </AnimatePresence>

      {index === -1 && (isAdmin ? (
        <div className="fixed bottom-4 left-4 z-50 flex items-center gap-2">
          <button aria-label="theme" onClick={toggleTheme} className="rounded-full border border-border bg-card/80 p-2.5 text-foreground shadow-lg backdrop-blur transition hover:bg-card">
            {theme === "dark" ? <Sun className="h-4 w-4" /> : <Moon className="h-4 w-4" />}
          </button>
          <button aria-label="admin-panel" onClick={() => setShowAdmin(true)} className="inline-flex items-center gap-2 rounded-full bg-primary px-4 py-2.5 text-xs font-bold text-primary-foreground shadow-lg transition hover:scale-105">
            <Settings className="h-4 w-4" />
            لوحة الأدمن
          </button>
        </div>
      ) : (
        <button aria-label="admin" onClick={() => setShowLogin(true)} className="fixed bottom-3 left-1/2 z-50 -translate-x-1/2 rounded-full bg-primary/30 p-1.5 transition hover:bg-primary/70">
          <span className="block h-2 w-2 rounded-full bg-primary" />
        </button>
      ))}

      <AnimatePresence>
        {showLogin && (
          <LoginModal
            onClose={() => setShowLogin(false)}
            onSuccess={() => {
              localStorage.setItem(AUTH_KEY, "1");
              setIsAdmin(true);
              setShowLogin(false);
              setShowAdmin(true);
            }}
          />
        )}
        {showAdmin && isAdmin && (
          <AdminPanel
            chapters={chapters}
            onSave={saveChapters}
            onClose={() => setShowAdmin(false)}
            onLogout={() => {
              localStorage.removeItem(AUTH_KEY);
              setIsAdmin(false);
              setShowAdmin(false);
            }}
          />
        )}
      </AnimatePresence>
    </div>
  );
}

function LoginModal({ onClose, onSuccess }: { onClose: () => void; onSuccess: () => void }) {
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");
  const [error, setError] = useState("");

  const submit = (e: React.FormEvent) => {
    e.preventDefault();
    if (email.trim() === ADMIN_EMAIL && password === ADMIN_PASSWORD) onSuccess();
    else setError("بيانات الدخول غير صحيحة");
  };

  return (
    <motion.div initial={{ opacity: 0 }} animate={{ opacity: 1 }} exit={{ opacity: 0 }} className="fixed inset-0 z-[60] flex items-center justify-center bg-background/80 p-4 backdrop-blur">
      <motion.form onSubmit={submit} initial={{ y: 20, opacity: 0 }} animate={{ y: 0, opacity: 1 }} exit={{ y: 20, opacity: 0 }} className="w-full max-w-sm rounded-2xl border border-border bg-card p-6 shadow-2xl">
        <div className="mb-5 flex items-center justify-between">
          <div className="flex items-center gap-2">
            <Lock className="h-4 w-4 text-primary" />
            <h2 className="font-bold">دخول الأدمن</h2>
          </div>
          <button type="button" onClick={onClose} className="text-muted-foreground hover:text-foreground">
            <X className="h-4 w-4" />
          </button>
        </div>
        <label className="mb-3 block">
          <span className="mb-1 block text-xs text-muted-foreground">الإيميل</span>
          <input type="email" dir="ltr" value={email} onChange={(e) => setEmail(e.target.value)} className="w-full rounded-lg border border-input bg-background px-3 py-2 text-sm outline-none focus:border-primary" required />
        </label>
        <label className="mb-4 block">
          <span className="mb-1 block text-xs text-muted-foreground">كلمة السر</span>
          <input type="password" dir="ltr" value={password} onChange={(e) => setPassword(e.target.value)} className="w-full rounded-lg border border-input bg-background px-3 py-2 text-sm outline-none focus:border-primary" required />
        </label>
        {error && <p className="mb-3 text-xs text-destructive">{error}</p>}
        <button type="submit" className="w-full rounded-lg bg-primary py-2.5 text-sm font-bold text-primary-foreground transition hover:opacity-90">دخول</button>
      </motion.form>
    </motion.div>
  );
}

function AdminPanel({ chapters, onSave, onClose, onLogout }: {
  chapters: Chapter[]; onSave: (c: Chapter[]) => void; onClose: () => void; onLogout: () => void;
}) {
  const [number, setNumber] = useState("");
  const [title, setTitle] = useState("");
  const [content, setContent] = useState("");

  const add = (e: React.FormEvent) => {
    e.preventDefault();
    if (!number.trim() || !title.trim() || !content.trim()) return;
    const next: Chapter = { id: crypto.randomUUID(), number: number.trim(), title: title.trim(), content: content.trim() };
    onSave([...chapters, next]);
    setNumber(""); setTitle(""); setContent("");
  };

  const remove = (id: string) => onSave(chapters.filter((c) => c.id !== id));

  return (
    <motion.div initial={{ opacity: 0 }} animate={{ opacity: 1 }} exit={{ opacity: 0 }} className="fixed inset-0 z-[60] flex items-start justify-center overflow-y-auto bg-background/90 p-4 backdrop-blur">
      <motion.div initial={{ y: 20, opacity: 0 }} animate={{ y: 0, opacity: 1 }} exit={{ y: 20, opacity: 0 }} className="my-8 w-full max-w-2xl rounded-2xl border border-border bg-card p-6 shadow-2xl">
        <div className="mb-6 flex items-center justify-between">
          <h2 className="text-xl font-bold text-primary">لوحة الإدارة</h2>
          <div className="flex items-center gap-2">
            <button onClick={onLogout} className="inline-flex items-center gap-1 rounded-lg border border-border px-3 py-1.5 text-xs hover:bg-muted">
              <LogOut className="h-3 w-3" />
              خروج
            </button>
            <button onClick={onClose} className="text-muted-foreground hover:text-foreground">
              <X className="h-5 w-5" />
            </button>
          </div>
        </div>

        <form onSubmit={add} className="mb-8 space-y-3 rounded-xl border border-border bg-background/40 p-4">
          <div className="flex items-center gap-2 text-sm font-semibold text-primary">
            <Plus className="h-4 w-4" /> إضافة فصل جديد
          </div>
          <input placeholder="رقم الفصل" value={number} onChange={(e) => setNumber(e.target.value)} className="w-full rounded-lg border border-input bg-background px-3 py-2 text-sm outline-none focus:border-primary" />
          <input placeholder="عنوان الفصل" value={title} onChange={(e) => setTitle(e.target.value)} className="w-full rounded-lg border border-input bg-background px-3 py-2 text-sm outline-none focus:border-primary" />
          <textarea placeholder="نص الفصل..." value={content} onChange={(e) => setContent(e.target.value)} rows={10} className="w-full resize-y rounded-lg border border-input bg-background px-3 py-2 text-sm leading-loose outline-none focus:border-primary" />
          <button type="submit" className="w-full rounded-lg bg-primary py-2.5 text-sm font-bold text-primary-foreground transition hover:opacity-90">حفظ الفصل</button>
        </form>

        <div className="space-y-2">
          <h3 className="mb-2 text-sm font-semibold text-muted-foreground">الفصول ({chapters.length})</h3>
          {chapters.length === 0 && (
            <p className="rounded-lg border border-dashed border-border p-4 text-center text-sm text-muted-foreground">لا توجد فصول بعد</p>
          )}
          {chapters.map((c) => (
            <div key={c.id} className="flex items-center justify-between gap-3 rounded-lg border border-border bg-background/40 px-3 py-2">
              <div className="min-w-0">
                <p className="text-xs text-primary/80">فصل {c.number}</p>
                <p className="truncate text-sm font-medium">{c.title}</p>
              </div>
              <button onClick={() => remove(c.id)} className="rounded-md p-2 text-destructive hover:bg-destructive/10">
                <Trash2 className="h-4 w-4" />
              </button>
            </div>
          ))}
        </div>
      </motion.div>
    </motion.div>
  );
}
